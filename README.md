# `iso9660` — Pure Blood Zero-Alloc ISO 9660 / ECMA-119 + Joliet + Rock Ridge Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/iso9660/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/iso9660/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/iso9660@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/iso9660/](https://blood-libs.github.io/iso9660/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Media, Audio & Layout

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.148 ms | 0.152 ms | **Blood 1.03× faster** |
| WASM32 `Oz` gz | 5.4 KiB | 19.2 KiB | -72% |
| Native ELF / RSS | 153.3 KiB / 1908 KiB | 314.3 KiB / 2160 KiB | -51% ELF |
| LLVM Tests | 28/28 passed (0.91s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation optical disc filesystem image codec for **ISO 9660 / ECMA-119**,
**Microsoft Joliet (UCS-2 / UTF-16BE)**, and **IEEE P1281/P1282 Rock Ridge (SUSP/RRIP)** written
in pure **Blood `v0.0.26`**, inspired by [`ids1024/iso9660-rs`](https://github.com/ids1024/iso9660-rs)
(`iso9660 0.1.1`).

Supported standards & features:

- **Volume Descriptors (`volume.blood`):**
  - 2,048-byte logical sectors starting at LBA 16 (byte offset `32,768`), validating `"CD001"`
    magic and descriptor version `1`.
  - Full streaming of `BootRecord (0)`, `PrimaryVolumeDescriptor (1)`,
    `SupplementaryVolumeDescriptor (2)`, `VolumePartitionDescriptor (3)`, and
    `SetTerminator (255)` via zero-alloc `VolumeDescriptorIter`.
  - Automatic **Joliet** detection from SVD Escape Sequences (`%/@` Level 1, `%/C` Level 2,
    `%/E` Level 3), preferring the highest available level.
  - Both-endian (`u16_lsb_msb`, `u32_lsb_msb`) decoding with lenient (`Iso9660View.parse`) and
    strict `LSB == MSB` (`Iso9660View.parse_strict`) modes.
  - All PVD fields (`system_id`, `volume_id`, `volume_space_size`, `volume_set_size`,
    `volume_seq_number`, `logical_block_size`, `path_table_size`, Type L & M Path Table LBAs,
    34B `root_record`, `volume_set_id`, `publisher_id`, `preparer_id`, `application_id`,
    `copyright_file_id`, `abstract_file_id`, `bibliographic_file_id`, and 17-byte ASCII
    `creation_time`/`modification_time`/`expiration_time`/`effective_time`).
- **Directory Records, Multi-Extent & Path Tables (`dir.blood`):**
  - Zero-allocation `@derive(Copy)` `DirRecordView` with 7-byte `RecordingDateTime`, file flags
    (`HIDDEN`, `DIRECTORY`, `ASSOCIATED`, `RECORD`, `PROTECTION`, `MULTI_EXTENT`), `;version`
    parsing, `.` / `..` (`0x00`/`0x01`) and trailing-`.` normalization (`DirNameView`), and
    zero-alloc UTF-16BE -> UTF-8 decoding (`name_utf8_into`).
  - `DirEntryIter` cleanly crossing 2,048-byte sector boundaries (`record_len == 0` or `< 34`
    trailing bytes).
  - Zero-alloc path resolution (`lookup_path`, `lookup_path_str`, `lookup_path_joliet`,
    `lookup_path_rockridge`, `lookup_path_with`) with extra-slash normalization and Associated-file
    skipping.
  - Zero-copy single-extent file slicing (`read_file_slice`) plus full **multi-extent** file
    streaming (`file_extents`, `MultiExtentIter`, `file_total_size`, `read_multi_extent_into`,
    `read_multi_extent_vec`).
  - Zero-alloc Type L (LE) and Type M (BE) `PathTableIter` for both Primary and Joliet trees.
- **Rock Ridge SUSP / RRIP (`rockridge.blood`):**
  - Zero-allocation `SuspIter` parsing `SP` (`0xBE, 0xEF` + `bytes_skipped`), transparent `CE`
    Continuation Area traversal with cycle guard (`MAX_SUSP_CONTINUATIONS = 16`), `ST`, `ER`, `RR`.
  - Typed zero-alloc extractors for `PX` (`PosixAttr`: mode, nlink, uid, gid, optional ino),
    `NM` (`read_rockridge_name_into` across continued chunks), `SL` (`read_rockridge_symlink_into`
    with `/`, `.`, `..`, and continued components), and `TF` (`RockRidgeTimestamps`, 7B short and
    17B long forms).
- **Canonical Image Writer (`writer.blood`):**
  - `Iso9660Writer` producing canonical, sector-aligned ISO 9660 images (32 KiB System Area,
    PVD + optional Joliet Level 3 SVD + Terminator, breadth-first Type L & M Path Tables,
    sector-packed directories, regular files, and optional Rock Ridge `SP`/`PX`/`NM`/`SL` entries)
    — 100% readable by upstream Rust `iso9660 0.1.1`.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero disk/network I/O — runs identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation reads:** `Iso9660View`, `VolumeDescriptorView`, `DirRecordView`,
  `DirEntryIter`, `MultiExtentIter`, `PathTableIter`, and `SuspIter` are all `@derive(Copy)` and
  perform **0 heap allocations** — proven by `@budget(max_heap_allocs: 0)` unit tests covering
  PVD, Joliet, Rock Ridge, multi-extent, the full 290 KiB benchmark image, and the real 815 KiB
  upstream `mkisofs` `test.iso` in the Blood BIR VM.
- **Overflow-safe & fuzz-hardened:** Checked `u64` arithmetic, sector-boundary clamping, `CE`
  continuation hop limits, path-depth caps, and `std.Tape` fuzzing ensure zero traps on arbitrary
  or corrupted bytes.

## Installation

Add `iso9660` to your `package.blood`:

```blood
Package {
    name: "my_disc_reader"
    src: "."
    deps: [
        Dep { name: "iso9660", git: "https://github.com/Blood-Libs/iso9660", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc ISO 9660 / Joliet / Rock Ridge Reading

```blood
let view: iso9660.Iso9660View = iso9660.Iso9660View.parse_strict(iso_bytes)?
let _ = (view.block_size(), view.has_joliet(), view.has_rock_ridge())

// Case-insensitive ECMA-119 lookup & zero-copy file slice
if view.lookup_path_str("/docs/readme.txt")? is .Some(rec) {
    let data: [u8] = view.read_file_slice(rec)?
    let _ = data.len()
}

// Stream root directory entries with 0 heap allocations
let it: iso9660.DirEntryIter = view.read_root()?
let name_buf: [u8; 256] = [0u8; 256]
loop {
    let .Some(rec) = it.next()? else { break }
    let nlen: u64 = rec.name_utf8_into(false, mut name_buf)?
    let _ = (nlen, rec.extent_lba, rec.data_len)
}

// Joliet UTF-8 lookup & Rock Ridge POSIX attributes
if view.lookup_path_joliet(std.bytes.of_str("/Músicas/Café.txt").view_of(), false)? is .Some(jrec) {
    let _ = view.read_file_slice(jrec)?
}
if view.lookup_path_rockridge(std.bytes.of_str("/scripts/deploy.sh").view_of(), false)? is .Some(rrec) {
    if view.rockridge_px(rrec)? is .Some(px) {
        let _ = (px.permissions(), px.uid, px.gid)
    }
}
```

### Writing a Canonical Hybrid ISO 9660 + Joliet + Rock Ridge Image

```blood
let cfg: iso9660.Iso9660WriterConfig = iso9660.Iso9660WriterConfig.new("MY_DISC")
cfg.publisher_id = "BLOOD_LIBS"
cfg.enable_joliet = true
cfg.enable_rock_ridge = true

let w: iso9660.Iso9660Writer = iso9660.Iso9660Writer.new(cfg)
w.add_file("README.TXT", std.bytes.of_str("Hello ISO 9660!\n").view_of())?
w.add_file_with_mode(
    "scripts/run-build.sh",
    std.bytes.of_str("#!/bin/sh\necho ok\n").view_of(),
    iso9660.POSIX_S_IFREG | 0x1EDu32,
    1000u32,
    1000u32,
)?
w.add_symlink("scripts/latest", "./run-build.sh")?
let iso_image: Vec<u8> = w.finish()?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `IsoError`, ECMA-119 constants, checked math, both-endian decoders, slice helpers, and zero-alloc UTF-16BE <-> UTF-8 transcoders |
| `volume.blood` | `VolumeDescriptorView`, `BootRecordView`, `PartitionDescriptorView`, `VolumeDescriptorIter`, Joliet escape detection, `DecDateTime`, `RecordingDateTime`, and top-level `Iso9660View` |
| `dir.blood` | `DirRecordView`, `DirNameView`, `LookupOptions`, `DirEntryIter` (2,048B sector boundary aware), `MultiExtentIter`, and Type L / Type M `PathTableIter` |
| `rockridge.blood` | Zero-alloc SUSP/RRIP `SuspIter` (`SP`, `CE` with cycle guard, `ST`), `PosixAttr` (`PX`), `read_rockridge_name_into` (`NM`), `read_rockridge_symlink_into` (`SL`), and `RockRidgeTimestamps` (`TF`) |
| `writer.blood` | Canonical `Iso9660Writer` emitting ECMA-119 + optional Joliet Level 3 + optional Rock Ridge `SP`/`PX`/`NM`/`SL` images |
| `iso9660_tests.blood` | 21 unit & round-trip tests (PVD/SVD/Boot/Partition, strict both-endian, Joliet L1–L3 & emoji surrogates, Rock Ridge `SP`/`PX`/`NM`/`SL`/`TF`/`CE`/loops, 90-file multi-sector dir, multi-extent, Path Tables, corruption/error rejection) |
| `property_tests.blood` | 7 tests: `@budget(max_heap_allocs: 0)` proofs for PVD/Joliet/Rock Ridge/multi-extent, `std.Tape` writer round-trip properties, and zero-trap fuzzing |

## Feature Parity vs Upstream (`ids1024/iso9660-rs` `0.1.1`)

| Feature | Status | Notes |
|---|---|---|
| Primary Volume Descriptor + Boot Record + Partition + Terminator | Beyond upstream | Strict 37B/37B/37B ECMA-119 copyright/abstract/bibliographic layout; lenient & strict both-endian modes; 17B/7B timestamps without `1900 + YYYY` offset bug |
| Directory Records, Multi-Sector Dirs & Case-Insensitive Path Lookup | Full | Zero-alloc `DirEntryIter` & `lookup_path`; verified on upstream's 815 KiB `mkisofs` `test.iso` (202-entry 4-sector dir, 35,149B `GPL_3_0.TXT`) |
| Joliet SVD (UCS-2 Level 1/2/3, UTF-16BE -> UTF-8) | Beyond upstream | Not implemented in `iso9660 0.1.1`; zero-alloc `name_utf8_into` & `lookup_path_joliet` |
| Rock Ridge SUSP / RRIP (`SP`, `CE`, `NM`, `PX`, `SL`, `TF`) | Beyond upstream | Not implemented in `iso9660 0.1.1`; zero-alloc `SuspIter` with `CE` cycle protection |
| Multi-Extent Files (`FLAG_MULTI_EXTENT`) | Beyond upstream | Not implemented in `iso9660 0.1.1`; zero-alloc `MultiExtentIter` & `read_multi_extent_into` |
| Path Table Type L & Type M Iteration | Beyond upstream | Not implemented in `iso9660 0.1.1`; zero-alloc `PathTableIter` |
| Canonical ISO 9660 + Joliet + Rock Ridge Writer (`Iso9660Writer`) | Beyond upstream | `iso9660 0.1.1` is reader-only; emitted images are 100% readable by `iso9660 0.1.1` |

## Known Limitations

- **Interleaved files (`file_unit_size > 0`):** Header fields `file_unit_size` and `interleave_gap`
  are parsed and exposed on `DirRecordView`, while `read_file_slice` / `MultiExtentIter` assume
  standard non-interleaved extents (`file_unit_size == 0`).
- **Rock Ridge deep directory relocation (`CL`/`PL`/`RE`):** Raw entries are yielded by `SuspIter`
  for caller inspection; transparent virtual tree re-parenting of relocated directories is not
  performed automatically.
- **Writer inline System Use limit:** `Iso9660Writer` emits Rock Ridge `SP`/`PX`/`NM`/`SL` inline
  within the 254-byte directory record limit (covering POSIX names up to ~150 bytes); the reader
  supports arbitrary multi-hop `CE` continuations up to `MAX_SUSP_CONTINUATIONS = 16`.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `iso9660` 0.1.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`2245668852548856993`), ABBA interleaving, and `5×` liveness gates. Full harness and all 189 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 187-iso9660 Benchmark Workload (ISO 9660 / ECMA-119 Optical Disc Filesystem Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.148 ms/call | 0.152 ms/call | **Blood 1.03× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1908 KiB | 2160 KiB | -12% |
| **Native ELF binary** (stripped release) | 153.3 KiB | 314.3 KiB | -51% |
| **Release build time** (cold) | 1.6s | 5.0s | 3.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.148 ms/call | 0.156 ms/call | **Blood 1.05× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 14.1 KiB / **5.9 KiB** | 42.8 KiB / 18.0 KiB | -67% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 10.1 KiB / **5.4 KiB** | 43.3 KiB / 19.2 KiB | -72% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=28 executed=28 passed=28 failed=0 skipped=0 refused=0` (0.91s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.03× faster natively** (`0.148 ms` vs `0.152 ms`) and **Blood is 1.05× faster in WASM32** (-72% `Oz` gz), with `0 unsafe`, `caps: []`, -51% native ELF, and -12% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the MIT License (`LICENSE`). See `NOTICE.md` for upstream attributions.
