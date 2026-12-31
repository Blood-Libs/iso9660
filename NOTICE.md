# NOTICE

`iso9660` (`Blood-Libs/iso9660`) is an independent, clean-room pure Blood implementation of the
ISO 9660 / ECMA-119, Microsoft Joliet (UCS-2 / UTF-16BE), and IEEE P1281/P1282 Rock Ridge
(SUSP/RRIP) optical disc filesystem image codec, featuring zero-allocation streaming views and a
canonical round-trip image writer.

## Upstream Reference Studied

- **Project:** `ids1024/iso9660-rs` (crate `iso9660` `0.1.1`)
  - **Repository:** <https://github.com/ids1024/iso9660-rs>
  - **Commits studied:** `2e29b9150d7a75c328f67bce5fc0253f23c96f2b` (crates.io `0.1.1`) and
    `1fbe255` (`master` HEAD)
  - **Original Author:** Ian Douglas Scott (`ian@iandouglasscott.com`)
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **ECMA-119 / ISO 9660:1988** — 16-sector System Area, 2,048-byte Volume Descriptors
  (`BootRecord`, `PrimaryVolumeDescriptor`, `SupplementaryVolumeDescriptor`,
  `VolumePartitionDescriptor`, `SetTerminator`) with `"CD001"` magic and version `1`, both-endian
  (`LSB-MSB`) 16-bit and 32-bit integers with optional strict consistency verification, 17-byte
  ASCII decimal and 7-byte binary recording timestamps, Type L and Type M Path Tables, multi-sector
  Directory Records with `record_len == 0` sector-boundary skipping, file version (`;N`) and
  trailing-dot identifier normalization, and multi-extent (`FLAG_MULTI_EXTENT`) file streams.
- **Microsoft Joliet Specification** — Supplementary Volume Descriptor Escape Sequence detection
  for UCS-2 Level 1 (`%/@`), Level 2 (`%/C`), and Level 3 (`%/E`), zero-allocation UTF-16BE to
  UTF-8 transcoding (BMP + surrogate pairs), and Joliet directory/path-table reading and writing.
- **IEEE P1281 SUSP v1.12 & IEEE P1282 RRIP v1.12 (Rock Ridge)** — System Use Area iteration with
  `SP` indicator & skip-byte handling, `CE` Continuation Area traversal with cycle/depth protection,
  `ST` terminator, `NM` alternate POSIX names (single and continued), `PX` POSIX file attributes
  (`mode`, `nlink`, `uid`, `gid`, `ino`), `SL` symbolic links, and `TF` short (7B) & long (17B)
  timestamps.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
