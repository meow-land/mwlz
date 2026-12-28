# mwLZ

A deterministic dictionary block compressor written in pure meowL (`core` only, zero external dependencies).

Both sides maintain the same 4096-node prefix trie in sync and stay inside the CPU's L1 data cache. It is not trying to beat Zstandard on ratio — it trades high-end compression away for bounded cache footprint, predictable speed, and a decoder that fits in 16 KB.

> This is **v2** (meowL, branch `meowl`). The original **v1** Rust implementation stays on branch `rust`. The v2 wire format (`"MWLZ"`, version `2`) is intentionally incompatible with v1 (`"ML"`, version `1`).

---

## Why this exists

Mainstream LZ-family compressors (LZ4, Snappy, Deflate, Zstd) encode matches as `(offset, length)` pointing backward into a sliding history window that spans tens of kilobytes to several megabytes. For anything past tiny inputs, that window lives in L2/L3 or main memory, so every lookup can miss cache.

mwLZ drops the window entirely. Both compressor and decompressor build the exact same tree, in the exact same order, as tokens flow through. A match is never "the string I saw 340 bytes ago" — it is "node #217 in the tree we both hold." No offset is ever written to the stream.

```text
Compressor state (~32 KB)              Decompressor state (16 KB)
+------------------------------+       +------------------------------+
| nodes[4096]       16 KB      |       | nodes[4096]       16 KB      |
| (4 B per Node)               |       | (4 B per Node)               |
+------------------------------+       +------------------------------+
| hash_table[8192]  16 KB      |       no hash table, no window,
| (direct-mapped, u16 slots)   |       no heap allocations
+------------------------------+
```

The whole trade-off is simple: you give up matches that a large sliding window would find, and in return the working set never has to leave L1.

---

## How it works

### The tree

Both sides start with the same 256 roots (raw byte values `0..255`) and grow up to `4096` nodes. Every node is 4 bytes (C layout is default in meowL):

```mwl
pub struct Node {
    parent_id: u16 // 0xFFFF for the 256 roots
    symbol: u8     // edge byte
    depth: u8      // exact string length at this node (1..64)
}
```

A `Node ID` is a 12-bit index into `nodes[0..4096]`. Because the encoder searches strictly before inserting `(prev_node, first_byte)`, both tables move strictly in lockstep: any valid token emitted by the compressor satisfies `0 <= node_id < node_count`.

### `depth` avoids pointer chasing

Storing the exact phrase length lets the decoder write directly into `dst` without a scratch buffer or recursion:

- `depth == 1`: write `node.symbol` directly.
- `depth == 2`: the parent is always a root whose ID equals its byte value, so write `node.parent_id as u8` and `node.symbol` without reading the parent node.
- `depth > 2`: jump straight to `dst_pos + depth` and walk `parent_id` backward into place.

### Cyclic run extension (v2: 11-bit length)

When input keeps repeating cyclically past a trie node (`src[i] == src[i - match_len]`), mwLZ folds the extension into the same token instead of emitting another one.

In v1, setting the overflow bit hardcoded the 3 low length bits to `7` and wasted them, capping extensions at `263` bytes. In v2, those 3 bits combine with the trailing `extra: u8` byte for runs up to **2055 bytes** inside the same 3-byte token:

- `overflow = 0` (2-byte token): `run_ext = run_lo` (`0..7`, free)
- `overflow = 1` (3-byte token): `run_ext = 8 + ((extra << 3) | run_lo)` (`8..2055`)

### Hash table and seed

The compressor uses a branchless direct-mapped `hash_table[8192]` (`16 KB`) with no probing loops. Compared to `4096` slots, doubling only the compressor table halves collision evictions without changing the wire format or the decompressor's 16 KB footprint.

At the start of each block, an inline FNV-1a mixer hashes up to the first 64 bytes into a private table seed. That seed is never written to the stream because hash collisions only hide lookups on the compressor side — they never change node numbering.

### Two dictionary modes

When the tree reaches `4096` nodes:

- `DictMode.Freeze`: stop inserting and treat the tree as read-only. Faster on homogeneous blocks and structured text.
- `DictMode.Reset`: drop back to the 256 roots and rebuild from scratch. Better when a single block switches between unrelated formats.

### Early-abort raw fallback

In v1, expansion was only checked against `HEADER_SIZE + src.len()`, so incompressible 256 KB blocks had to compress ~89% of the input before giving up.

In v2, after a `4096`-byte warmup (`EARLY_ABORT_WARMUP`), the compressor checks local expansion (`written_payload >= src_pos`). If the block is already losing to raw bytes, it aborts immediately and copies the input verbatim with `FLAG_RAW_FALLBACK` set.

---

## Wire format (v2)

### Header (12 bytes, 4-byte aligned)

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                   Magic ("MWLZ" = 4D 57 4C 5A)                |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Version (2)  |     Flags     |        Reserved (0x0000)      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                     Uncompressed Size (LE)                    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

| Offset | Size | Field | Notes |
| --- | ---: | --- | --- |
| `0` | `4` | Magic | `[0x4D, 0x57, 0x4C, 0x5A]` (`"MWLZ"`) |
| `4` | `1` | Version | `2` |
| `5` | `1` | Flags | bit 0: `1` = Freeze, `0` = Reset; bit 1: `1` = raw fallback; bits `2..7`: must be `0` |
| `6` | `2` | Reserved | `0x0000`; decoder rejects non-zero values |
| `8` | `4` | Uncompressed size | `u32`, little-endian |

### Payload (quantum byte-packs)

Tokens are grouped in packs of up to 8, preceded by a single control byte (LSB first):

```text
[ Control Byte: 1 B ] [ Token 0 ] [ Token 1 ] ... [ Token 7 ]
```

- bit `0` — **literal**: 1 raw byte.
- bit `1` — **dictionary hit**: 16-bit little-endian token (plus 1 byte when `O = 1`):

```text
 15  14  13  12  11  10   9   8   7   6   5   4   3   2   1   0
+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
| O |  run_lo   |                    node_id                    |
+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
```

| Bits | Field | Meaning |
| --- | --- | --- |
| `0..11` | `node_id` | `0..4095`; decoder rejects `node_id >= node_count` |
| `12..14` | `run_lo` | `0..7` free run extension when `O = 0`; low 3 bits of `(run_ext - 8)` when `O = 1` |
| `15` | `O` (overflow) | if `1`, an `extra: u8` byte follows (`run_ext = 8 + ((extra << 3) | run_lo)`, max `2055`) |

The decoder validates reserved flag bits, reserved header bytes, exact input consumption (rejecting trailing bytes on both compressed and raw blocks), exact output size, and `node_id < node_count`.

---

## Changes from v1 (branch `rust`)

| Area | v1 (Rust) | v2 (meowL) |
| --- | --- | --- |
| Header | 8 bytes, `"ML"`, version `1` | 12 bytes (4-byte aligned), `"MWLZ"`, version `2`, strict reserved fields |
| Overflow run extension | `8..263` (3 bits hardcoded to `7`) | `8..2055` (all 11 bits used) |
| Raw fallback abort | checked against total `HEADER_SIZE + src.len()` | local check `written_payload >= src_pos` after 4 KB warmup |
| Compressor hash table | `4096` slots (`8 KB`) | `8192` slots (`16 KB`) |
| Seed hash | external `mwhash` crate | inline FNV-1a mixer (no dependencies) |
| Decoder bounds | allowed `node_id == node_count`, ignored trailing bytes and reserved flags | rejects `node_id >= node_count`, trailing bytes, and non-zero reserved bits/bytes |

---

## Usage

### Add as a `paw` dependency

Declare `mwlz` in `Package.toml` (resolved through `meow-land/paw-index`):

```toml
[package]
name = "my_app"
version = "0.1.0"

[build]
type = "bin"
entry = "src/main.mwl"
root = "src"

[dependencies]
mwlz = "0.2.0"
```

You can also pin it directly by local path or git repository:

```toml
[dependencies]
mwlz = { path = "../mwlz" }
# or:
# mwlz = { git = "https://github.com/meow-land/mwlz", branch = "meowl" }
```

### Basic roundtrip

```mwl
from std.io import print
from mwlz.types import DictMode
from mwlz.compress import compress
from mwlz.decompress import decompress

func main() {
    const msg: str = "hello from mwLZ! hello from mwLZ! hello from mwLZ! hello from mwLZ!"
    const input = msg.as_bytes()
    var comp: [512]u8 = [0...]
    var decomp: [256]u8 = [0...]

    const c_len = compress(input, comp, DictMode.Freeze) catch {
        return
    }
    const d_len = decompress(comp[0..c_len], decomp) catch {
        return
    }
    assert(d_len == len(input))
    print(f"{len(input)}B -> {c_len}B")
}
```

### Reusing state across chunks

Allocate `CompressorState` and `DecompressorState` once and reuse them across calls to keep the tables warm in L1. Both implement `Resettable`.

> Stack note: the convenience wrappers `compress()` (~32 KB) and `decompress()` (~16 KB) allocate state on the stack. On small kernel / bare-metal stacks (8–16 KB), use `compress_with_state` and `decompress_with_state` with static or heap-backed state instead.

```mwl
from mwlz.types import DictMode
from mwlz.compress import compress_with_state, compressor_state_new
from mwlz.decompress import decompress_with_state, decompressor_state_new

func process_chunk(chunk: []u8, comp: []u8, decomp: []u8) {
    var cs = compressor_state_new()
    var ds = decompressor_state_new()

    const c_len = compress_with_state(chunk, comp, &mut cs, DictMode.Freeze)!!
    const d_len = decompress_with_state(comp[0..c_len], decomp, &mut ds)!!
    assert(d_len == len(chunk))
}
```

### Header inspection without decompressing

```mwl
from mwlz.lib import dict_mode, is_raw_fallback, uncompressed_size
from mwlz.types import DictMode

func inspect(compressed: []u8) {
    const raw_len = uncompressed_size(compressed)!!
    const raw = is_raw_fallback(compressed)!!
    const is_freeze = match dict_mode(compressed)!! {
        DictMode.Freeze => true
        DictMode.Reset => false
    }
    assert(raw_len >= 0 and (is_freeze or not raw))
}
```

### Working inside the `mwlz` repository

If you are editing tests or examples inside `mwlz/` itself, replace the `mwlz.` prefix with `root.` (for example, `from root.compress import compress`).

---

## API reference

### Constants (`src/types.mwl`)

- `MAGIC_0..MAGIC_3`: `0x4D, 0x57, 0x4C, 0x5A` (`"MWLZ"`)
- `HEADER_SIZE = 12`, `FORMAT_VERSION = 2`
- `MAX_NODES = 4096`, `ROOT_COUNT = 256`, `MAX_DEPTH = 64`
- `HASH_SIZE = 8192` (compressor only)
- `MAX_RUN_FREE = 7`, `MAX_RUN_EXT = 2055`
- `FLAG_MODE_FREEZE = 0x01`, `FLAG_RAW_FALLBACK = 0x02`, `FLAG_RESERVED_MASK = 0xFC`
- `EARLY_ABORT_WARMUP = 4096`, `MAX_INPUT_SIZE = 0xFFFFFFFF`

### Types

- `trait Resettable { func reset(&mut self) }`
- `struct Node { parent_id: u16, symbol: u8, depth: u8 }` (`4` bytes)
- `enum DictMode { Freeze, Reset }`
- `enum MwlzError { OutputBufferTooSmall, InputTooLarge, InvalidMagic, UnsupportedVersion, CorruptedHeader, CorruptedStream, InvalidNodeId }`
- `struct Header { version: u8, flags: u8, mode: DictMode, is_raw: bool, uncompressed_size: usize }`
- `struct CompressorState with Resettable` (~32 KB)
- `struct DecompressorState with Resettable` (16 KB)

### Functions

| Function | Signature | Notes |
| --- | --- | --- |
| `compress` | `(src: []u8, dst: []u8, mode: DictMode) -> usize ! MwlzError` | Uses a fresh `CompressorState` |
| `compress_with_state` | `(src: []u8, dst: []u8, state: &mut CompressorState, mode: DictMode) -> usize ! MwlzError` | Reuses caller state |
| `decompress` | `(src: []u8, dst: []u8) -> usize ! MwlzError` | Uses a fresh `DecompressorState` |
| `decompress_with_state` | `(src: []u8, dst: []u8, state: &mut DecompressorState) -> usize ! MwlzError` | Reuses caller state |
| `max_compressed_size` | `(src_len: usize) -> usize` | Worst-case output buffer size |
| `parse_header` | `(src: []u8) -> Header ! MwlzError` | Validates magic, version, flags, reserved bytes |
| `write_header` | `(dst: []u8, mode: DictMode, is_raw: bool, raw_size: usize) -> void ! MwlzError` | Writes 12-byte v2 header |
| `uncompressed_size` | `(src: []u8) -> usize ! MwlzError` | Reads original size from header |
| `dict_mode` | `(src: []u8) -> DictMode ! MwlzError` | Reads `DictMode` from header |
| `is_raw_fallback` | `(src: []u8) -> bool ! MwlzError` | Checks `FLAG_RAW_FALLBACK` |

---

## Verification & benchmarks

```sh
paw check
paw test
meowc examples/bench.mwl -O3 -o /tmp/mwlz_bench && /tmp/mwlz_bench
```

`paw test` runs 9 test groups in `tests/roundtrip_tests.mwl` (ABI layout, `"MWLZ"` header, every `run_ext` boundary including `2056 -> 16` bytes, periodic patterns, dictionary saturation in both modes, random fallback, strict rejection of v1 magic / bad version / reserved flags / reserved bytes / trailing garbage / `node_id = 256`, truncation at every byte, bit-flip sweep, unaligned slices, and state reuse).

Measured with `meowc -O3` (identical compressed sizes on both Linux x86_64 and Wine PE32+):

| Dataset | Original | Compressed | Ratio | Linux (C / D) | Wine (C / D) |
| --- | ---: | ---: | ---: | ---: | ---: |
| JSON 64 KB (Freeze) | 65536 B | 11855 B | 5.52x | 177.0 / 307.9 MB/s | 179.4 / 290.0 MB/s |
| JSON 64 KB (Reset) | 65536 B | 18821 B | 3.48x | 150.6 / 241.5 MB/s | 138.6 / 224.1 MB/s |
| Code 64 KB (Freeze) | 65536 B | 16389 B | 3.99x | 191.6 / 358.4 MB/s | 177.3 / 337.2 MB/s |
| Sparse 256 KB (Freeze) | 262144 B | 549 B | 477.49x | 4729.7 / 3107.1 MB/s | 4968.9 / 3102.9 MB/s |
| Random 256 KB (Raw) | 262144 B | 262156 B | 0.99x | 2378.2 / 3443.7 MB/s | 2488.5 / 3321.5 MB/s |

Notes on reading those numbers:
- `JSON` and `Code` in `examples/bench.mwl` repeat a fixed template (no varying IDs or timestamps), so their ratios are higher than mixed real-world logs.
- `Sparse 256 KB` shows the 11-bit `run_ext` change directly (549 bytes total, up from ~94x in v1).
- `Random 256 KB` shows the early-abort raw fallback fix (~2.55 GB/s vs 137.6 MB/s in v1).
- `examples/bench.mwl` reuses one 256 KB input buffer so it stays inside the default 1 MB Windows stack.

---

## Why "square wheels"?

Every design choice here trades ratio for predictability. A real sliding window finds matches that a 4096-node trie, capped and possibly frozen, never will. At comparable settings, Zstd will usually produce smaller output.

What you get instead is a small, fixed memory footprint that fits in L1 and stays there regardless of what else is competing for L2/L3. If you need the smallest possible output, use Zstd. If you want a tiny, dependency-free, cache-bounded block codec you can read in ten minutes, that is what mwLZ is for.

---

## License

Licensed under the Apache License, Version 2.0 ([LICENSE](./LICENSE) or <http://www.apache.org/licenses/LICENSE-2.0>).
