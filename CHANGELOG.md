# Changelog

This changelog follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
Core profiles share the Apple TV guide’s configuration version. Package revisions identify changes to the files distributed with each version.

## Unreleased

The 2026-12-15 corrections and 2026-12-16 expansion kept all seven v5.8 profile pairs and the MIT license unchanged.

### Added

- Expanded the [guide](retroarch-configs-v5.8.pdf) from 13 to 15 pages on 2026-12-16 without renumbering the original pages.
- Added a [Mesen example](README.md#mesen-example) on page 14 showing how three frontend overrides combine while only one options file supplies core settings.
- Added [Sega CD recovery](README.md#sega-cd-save-filenames) on page 15. The example matches backup memory files by game, region and cartridge size and explains when to copy them.
- Added checks for [run-ahead support](README.md#when-run-ahead-is-unavailable), duplicate uploads and settings shared by games with the same filename.

### Changed

- Clarified the [transfer instructions](README.md#core-profiles) on 2026-12-17. Keeping shared options means copying only the frontend override for every core.
- Added a [Nintendo 64 transfer check](README.md#compare-before-launch) that prints a confirmation only after both comparisons succeed. Updated the [PDF checksum](README.md#integrity).
- Moved backups and [loading switch checks](README.md#set-the-loading-switches) ahead of global replacement. Clarified that users must turn off **Save Configuration on Quit** before uploading and fully relaunch before saving.
- Clarified [shared options](README.md#transfer-the-mesen-files) on page 2. With shared options enabled, transfer and compare only `Mesen.cfg` and skip the `Mesen.opt` check on page 8.
- Updated the [page 8 save test](retroarch-configs-v5.8.pdf#page=8) to [start without resuming a state](README.md#test-a-native-save). Covered playlist resumes, override reloads and Controller Pak saves.
- Linked the companion’s unchanged global file at `73b0b23`. Replaced a fixed ZIP name and historical digest with a generic archive check and [current file checks](README.md#integrity).
- Added PDF/UA-1 metadata and kept file and option names together across lines.

### Removed

- Removed the tracked `config/.gitkeep` still present at `fe74359` despite earlier removal notes. The project contains 18 files.

### Fixed

- Placed the full contents list before the companion note and footer in the cover’s reading order. The printed layout is unchanged.
- Clarified the [order of the run-ahead test](README.md#when-run-ahead-is-unavailable) and when to restore the warning setting on pages 7 and 8.
- Distinguished eight changes to explicit global settings, six additions that select Overscale and eight repeated values. The N64 profile disables periodic SaveRAM writes by changing 300 seconds to 0.
- Explained why to skip the comment-only `FinalBurn Neo.opt`. Installing it can prevent initialization from shared settings.
- Matched the Beetle PCE Fast names and defaults to the core source. The profile already used the correct keys.
- Clarified when **Manage Core Options** appears and how to check run-ahead offline with warnings visible.

## 5.8 (package revision 6) - 2026-12-06

### Changed

- Moved all 14 files into the ZIP’s flat `config/` folder. The TV still uses a separate folder for each core. All 22 frontend and 18 core-option assignments retained their original values and order.
- Put backup and merging before the Mesen transfer. Added the expected filenames, menu values and in-game save result.
- Documented `zipinfo -t` for the 18-file count, `unzip -t` for archive integrity and a page 12 comparison of both downloaded files with the uploads.

### Removed

- Removed the standalone `SHA256SUMS` manifest from the ZIP.

### Fixed

- Corrected the Mesen Underscale example. Saving an override can omit an explicit 0 that matches the global mode. The guide explained how to preserve that line.
- Corrected the options lookup reference, two earlier release notes and the origin of the revision 4 input. The uploaded snapshot had SHA-256 `072f36660f7c1b2ea53b81fac0bf80734c8cb097617a981306f4c2bce9c0ed54`.
- Gave links descriptive names, corrected the placement of two tagged diagrams and associated table cells with their headers.

## 5.8 (package revision 5) - 2026-12-06

### Added

- Added a SHA-256 manifest for the distributed files, separate from the source archive digest.
- Added a one-core trial with off-device backup, file comparison before play, a native-save test and rollback that preserved newer progress.
- Added tagged tables, linked contents, seven core bookmarks, complete file listings and primary sources.

### Changed

- Packaged each pair under `config/<core>/` to mirror the TV layout. Only comments changed in `Beetle PCE Fast.opt`, `FinalBurn Neo.opt` and `Mupen64Plus-Next.opt`.
- Documented RetroArch 1.22.2 override order, options lookup, missing keys and active filenames. Covered shared Sega CD memory and per-game N64 Controller Pak settings.
- Replaced performance recipes with device tests. Identified the limits of the [2019 Android PCE report](https://github.com/libretro/beetle-pce-fast-libretro/issues/127) and [2022 frame-delay report](https://github.com/libretro/RetroArch/issues/14201). Local transfer and rollback checks did not cover physical Apple TV gameplay or save persistence.

### Removed

- Removed `config/.gitkeep` and 21 AppleDouble entries from the input archive.

### Fixed

- Clarified that Angrylion forces frame duplication and that two rendering threads do not set CPU affinity.
- Replaced an unmeasured Mesen CPU estimate with a DMC listening test. Clarified PCE caching, restart requirements, sprite limits, mGBA color support and disc and arcade startup checks.
- Corrected automatic frame-delay classification. Of 22 frontend assignments across nine keys, 14 changed the companion baseline and eight matched it.

## 5.8 (package revision 4) - 2026-12-06

### Added

- Restored all 14 standalone files in the flat `config/` folder with their original bytes and 40 assignments.

### Changed

- Updated the 11-page guide and README to map archive files to per-core folders on the TV. The global profile remained a separate download.

### Removed

- Omitted `config/.gitkeep` from the ZIP. The later input snapshot for revision 5 still contained the placeholder and 21 AppleDouble files.

## 5.8 (documentation revision 3) - 2026-12-06

### Added

- Added an override-order diagram, active directory and loading checks, the WebDAV port and a three-part acceptance test.
- Added the source ZIP digest to the guide and the PDF digest to the README.

### Changed

- Expanded the guide to 11 pages. Enlarged the 14 file listings and clarified rollback, save protection and the comment-only FinalBurn Neo options file.

## 5.8 (documentation revision 2) - 2026-12-06

### Added

- Added three appendices with all 14 file listings and 40 assignments to the 10-page guide. Included device paths, backup and save checks, linked contents and return links.
- Recorded source commit `f0ac1d8008a6fc033502b2447bbac92d340fa80e` and source ZIP SHA-256 `deb7e154fbda98bd9c9b0f3e7bd8f38864d1e8c940ca59059832a6cfb4e57d64`.

### Changed

- Explained how to recreate the standalone files or obtain them from the original archive.

### Removed

- Omitted the standalone profiles and `config/.gitkeep` from the four-file documentation ZIP.

## 5.8 - 2026-10-29

### Changed

- Set `run_ahead_secondary_instance = "false"` in `Beetle PCE Fast.cfg`. The seven profiles then contained 22 frontend assignments and 18 core options. Eight frontend assignments repeated explicit values in the global profile.
- Updated headers, pairing references and the settings tables for v5.8. The original Git upload at `f0ac1d8` was dated 2026-11-23.

### Removed

- Reported removing `config/.gitkeep` again after v5.5 and v5.7. The Unreleased entry records the tracked-file correction.
- Dropped the v5.3 entry under the five-release history policy.

### Fixed

- Corrected Markdown formatting that hid a path placeholder in the v5.4 notes.

## 5.7 - 2026-09-28

### Changed

- Moved `video_frame_delay_auto` before `video_threaded` in `Mupen64Plus-Next.cfg` to match the global order.
- Updated the FinalBurn Neo headers to identify Neo Geo and arcade use. All 14 files parsed with 21 frontend assignments and 18 core options. Fourteen frontend values changed the baseline and seven matched it.

### Removed

- Reported removing `config/.gitkeep` and dropped the v5.2 entry.

## 5.6 - 2026-09-26

### Changed

- Updated headers and companion references without changing the 21 frontend settings or 18 core options.
- Confirmed the **Reset Core Options** menu and integer scaling values 0 (Underscale), 1 (Overscale) and 2 (Smart) in RetroArch 1.22.2.

### Removed

- Dropped the v5.1 entry.

## 5.5 - 2026-09-26

### Changed

- Raised the target from tvOS 26 to 27. Matched the Angrylion and Cached Interpreter labels and documented the reported PCE CD issue with second-instance run-ahead.
- Recorded threaded Angrylion and low-level emulation in the tvOS arm64 build. It defaulted to Cached Interpreter without dynamic recompilation.

### Removed

- Reported removing `config/.gitkeep` and dropped the v5.0 entry.

### Fixed

- Corrected the `Mupen64Plus-Next.opt` driver note. GLideN64 needs GL, ParaLLEl-RDP needs Vulkan and ParaLLEl-RSP needs JIT. The frontend can switch away from Metal when `driver_switch_enable` is on.

## 5.4 - 2026-09-05

### Added

- Added a Mupen64Plus-Next check for Angrylion and Cached Interpreter. Linked the companion’s ROM folders, extensions and BIOS names.
- Documented per-core loading with `global_core_options = "false"` and per-game files at `config/<core>/<game>.opt`.
- Added instructions for **Remove Game Options**, **Remove Core Overrides** and **Reset Core Options**.

### Changed

- Updated headers and companion references while retaining all 21 frontend assignments and 18 core options.

### Removed

- Dropped the v4.6 entry.
