# Changelog

All notable changes to `iso9660` (`Blood-Libs/iso9660`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy, Both-Endian & UTF-16BE Utilities (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `IsoError` covering volume descriptors, strict
    both-endian mismatches, directory/path-table framing, SUSP/CE continuation loops, multi-extent
    validation, UTF-16BE decoding, and writer constraints.
  - Checked `u64` arithmetic, `read_u16_lsb_msb` / `read_u32_lsb_msb` with optional `LSB == MSB`
    validation, zero-alloc ASCII/slice comparison helpers, and zero-alloc `utf16be_to_utf8_into` /
    `utf16be_utf8_len` (BMP + surrogate pairs) plus `encode_utf8_to_utf16be`.
- **Volume Descriptors & Image Handle (`volume.blood`):**
  - `VolumeDescriptorIter` streaming Boot Record (0), Primary (1), Supplementary (2), Volume
    Partition (3), and Set Terminator (255) descriptors from LBA 16 (`32,768`B) with `"CD001"`
    magic and version `1` verification.
  - Automatic Joliet UCS-2 Level 1/2/3 (`%/@`, `%/C`, `%/E`) detection (`detect_joliet_escape`,
    selecting the highest Joliet level when multiple SVDs are present).
  - Full 17-byte `DecDateTime` (`parse`, `parse_strict`) and 7-byte `RecordingDateTime` parsers.
  - Zero-allocation `@derive(Copy)` `Iso9660View` (`parse`, `parse_strict`, `parse_with`) with
    `read_root`, `read_joliet_root`, `read_dir`, `lookup_path`, `lookup_path_str`,
    `lookup_path_joliet`, `lookup_path_rockridge`, `read_file_slice`, `file_extents`,
    `file_total_size`, `read_multi_extent_into`, `read_multi_extent_vec`, and `path_table_l` /
    `path_table_m` / `joliet_path_table_l` / `joliet_path_table_m`.
- **Directory Records, Multi-Extent & Path Tables (`dir.blood`):**
  - Zero-allocation `@derive(Copy)` `DirRecordView` with ECMA-119 file flags (`HIDDEN`, `DIRECTORY`,
    `ASSOCIATED`, `RECORD`, `PROTECTION`, `MULTI_EXTENT`), `;version` parsing, trailing-`.` and
    `.`/`..` normalization (`DirNameView`), and zero-alloc `name_utf8_into` (ISO 9660 & Joliet).
  - `DirEntryIter` advancing cleanly across 2,048-byte sector boundaries (`record_len == 0` or
    `< 34` bytes remaining).
  - `MultiExtentIter` streaming multi-extent regular files and `PathTableIter` decoding Type L (LE)
    and Type M (BE) Path Tables.
- **Rock Ridge SUSP / RRIP (`rockridge.blood`):**
  - Zero-allocation `SuspIter` handling `SP` (check bytes `0xBE, 0xEF` + `bytes_skipped`),
    transparent `CE` Continuation Area chaining with cycle guard (`MAX_SUSP_CONTINUATIONS = 16`),
    and `ST` terminators.
  - Typed extractors for `PX` (`PosixAttr`: mode/nlink/uid/gid/ino), `NM` (`read_rockridge_name_into`
    across continued chunks), `SL` (`read_rockridge_symlink_into` with root/`.`/`..`/continued
    components), and `TF` (`RockRidgeTimestamps`, both 7B short and 17B long forms).
- **Canonical Image Writer (`writer.blood`):**
  - `Iso9660Writer` emitting spec-compliant 2,048-byte sector-aligned ISO 9660 / ECMA-119 images
    with 32 KiB System Area, PVD + optional Joliet Level 3 SVD + Terminator, breadth-first Type L
    & M Path Tables, sector-packed directories, regular files, and optional Rock Ridge
    `SP`/`PX`/`NM`/`SL` metadata — verified readable by both `Iso9660View.parse_strict` and
    upstream Rust `iso9660 0.1.1`.
- **Verification Suite (`iso9660_tests.blood`, `property_tests.blood`):**
  - 28 tests covering PVD/SVD/Boot/Partition descriptors, strict vs lenient both-endian checks,
    Joliet Level 1–3 & surrogate pairs, Rock Ridge `SP`/`PX`/`NM`/`SL`/`TF`/`CE` + `CE` loop
    rejection, 90-file multi-sector directories, multi-extent files, Path Table L/M consistency,
    `@budget(max_heap_allocs: 0)` proofs across every reader path, `std.Tape` round-trip property
    tests, and zero-trap fuzzing.
