# Changelog

This project uses major.minor configuration versions shared with the Apple TV companion. Numbered package and documentation revisions identify editions of the same configuration release. Each entry describes the files and checks for that edition. The format follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).

## Unreleased

## 5.8 (package revision 6) - 2026-12-06

The ZIP contains **18 files**. It includes 14 configuration files for seven core profiles, plus `retroarch-configs-v5.8.pdf`, `README.md`, `CHANGELOG.md` and `LICENSE`. All 14 configuration files match revision 5 byte for byte, including its three comment edits. All 22 frontend and 18 core-option assignments match the original v5.8 upload in source order.

### Changed

- Moved the seven `.cfg` and seven `.opt` files directly into the ZIP’s `config/` folder. RetroArch still loads each pair from its named core folder on the Apple TV.
- Updated the guide and README with the exact Mesen source and destination paths. The README now puts backup and merging before transfer and gives the expected active filenames, option values and native-save result.
- Clarified the guide’s pre-upload merge instructions and labeled the archive test as a check to run before extraction.
- Updated package verification to use `zipinfo -t` for the file count and `unzip -t` for ZIP integrity. Page 12 of the guide shows how to compare a downloaded pair with the files sent to the TV.
- Organized the changelog by release, ISO date and type of change.

### Removed

- Removed the standalone `SHA256SUMS` manifest from the ZIP.

### Fixed

- Corrected the Mesen per-game Underscale example for setups with a global scaling mode of 0. The guide shows how to preserve the explicit game override on reload and when to close content before editing a game options file.
- Updated the pinned core-options lookup reference and corrected the provenance of the revision 4 input snapshot. Restored two details from the original v5.4 and v5.5 release notes.
- Gave PDF links descriptive accessible names, corrected the tagged locations of the two scaling diagrams and connected table cells to their row and column headers.

## 5.8 (package revision 5) - 2026-12-06

Rebuilt the core guide for configuration release 5.8, originally released on 2026-10-29. All 40 assignment lines retained their original values and order. Eleven configuration files and the MIT license retained their input bytes.

### Added

- Added a SHA-256 manifest covering every other distributed file and distinguished the source archive’s digest from release verification.
- Added a one-core installation trial, off-device backup, file-level merging and a readback check before launch. The guide explains how to preserve a populated FinalBurn Neo options file.
- Added a native-save check from the game’s title screen and rollback steps for newly added, merged or replaced settings. The rollback procedure preserves newer game progress.
- Added linked contents, page-return links, core-specific bookmarks, tagged text and tables, complete file listings and primary-source references.

### Changed

- Packaged each pair in `config/<core>/` to match the device layout used in this edition. The installation example identified the directory displayed on the TV and both final file paths.
- Clarified comments in `Beetle PCE Fast.opt`, `FinalBurn Neo.opt` and `Mupen64Plus-Next.opt`.
- Documented the RetroArch 1.22.2 directory and loading-switch labels, frontend override order, core-options selection order, missing-key behavior and both active-file indicators. Added a per-game example.
- Explained how to restore earlier Sega CD shared BRAM settings and reopen the core. Documented cartridge saves, Controller Pak storage and per-game memory-pak selections on N64.
- Replaced title-specific performance recipes with repeatable device checks. The guide identifies the target frontend and source snapshots. The PCE second-instance report concerned Android in 2019. The automatic frame-delay report dates to 2022. [PCE CD report](https://github.com/libretro/beetle-pce-fast-libretro/issues/127) · [Frame-delay report](https://github.com/libretro/RetroArch/issues/14201)

### Removed

- Removed `config/.gitkeep` and all 21 AppleDouble metadata entries from the supplied archive.

### Fixed

- Corrected the N64 plugin and threading guidance using the tvOS build flags and core code. Explained forced frame duplication with Angrylion and distinguished the two-thread setting from CPU affinity.
- Replaced the unmeasured Mesen CPU-saving estimate with an audible DMC test. Corrected PCE image-cache scope and documented restart and memory costs, sprite-limit trade-offs, mGBA color-build requirements and CD/arcade startup checks.
- Corrected the automatic frame-delay classification. Of 22 assignments across nine frontend keys, 14 change the documented companion baseline and eight match it. Added a worked integer-scaling example, audio-latency and SaveRAM timer details, and a one-game latency test.

**Verification.** Checked archive paths, CRCs, manifest entries and configuration assignments after extraction. Compared PDF listings by filename and source order, including the zero-assignment FBNeo options file. Checked PDF structure, links, fonts and rendered page bounds. A local installation test exercised readback, truncated transfers, custom-file preservation and rollback with newer save data. The audit covered package behavior and upstream definitions. Physical Apple TV gameplay, transfers and save persistence were untested.

## 5.8 (package revision 4) - 2026-12-06

### Added

- Restored all 14 standalone configuration files at their original flat `config/` paths. All seven frontend overrides and seven core-options files matched the original bytes, including comments, formatting and all 40 assignments.

### Changed

- Revised the README and 11-page PDF to cover deployment from the flat archive to per-core device folders. Retained the appendices for reference and recovery, the original license and the full changelog. The companion global configuration remained a separate download.

### Removed

- Omitted `config/.gitkeep` from the release ZIP. The later repository snapshot contained the same 18 files plus the placeholder and 21 AppleDouble metadata files. Revision 5 removed these extra entries from that snapshot.

**Verification.** Checked source bytes, appendix assignments, page bounds, bookmarks, link targets, rendering in two PDF engines and ZIP integrity. Physical tvOS testing was outside the audit.

## 5.8 (documentation revision 3) - 2026-12-06

### Added

- Added a vector override-precedence diagram, links to core listings, active configuration-directory checks, automatic override loading instructions, the WebDAV port and a three-part acceptance test.
- Added the original ZIP’s SHA-256 to the PDF and the PDF’s SHA-256 to the README. Rechecked Libretro’s override, overlay and iOS/tvOS documentation.

### Changed

- Expanded the guide to 11 pages, separated source provenance from verification and recovery, and enlarged the appendix code type. Clarified rollback that preserves save data and the zero-assignment FinalBurn Neo options file.

The documentation ZIP contained four root files and retained the license, release history, all 14 listings and all 40 values. No physical tvOS test was recorded.

## 5.8 (documentation revision 2) - 2026-12-06

### Added

- Expanded the guide to 10 pages with three appendices reproducing all 14 file listings and 40 assignments in source order.
- Added exact device paths, backup and save-persistence checks, PDF language and descriptive metadata, linked contents and return navigation.

### Changed

- Condensed the README and documented how to recreate the standalone files or obtain them from the original source archive. Retained the original five-release changelog and MIT license.

### Removed

- Omitted the standalone configuration files and stale `.gitkeep` from this four-file documentation edition.

**Verification.** Checked appendix assignments, PDF navigation and page bounds, and rendered the pages in MuPDF and Poppler. Physical tvOS testing was outside the audit.

**Source commit** `f0ac1d8008a6fc033502b2447bbac92d340fa80e`

**Source ZIP SHA-256** `deb7e154fbda98bd9c9b0f3e7bd8f38864d1e8c940ca59059832a6cfb4e57d64`

## 5.8 - 2026-10-29

### Changed

- Pinned `run_ahead_secondary_instance` off in `Beetle PCE Fast.cfg`. Frontend assignments rose to 22, including eight that pin inherited values. Core-option assignments totaled 18.
- Updated the README’s core table, override table and inherited-value count for the PCE setting. Corrected the file-roles description to identify saves. Updated the README badge and frontend file headers and pairing references from v5.7 to v5.8.

### Removed

- Recorded removal of the tracked `config/.gitkeep` placeholder. The v5.5 and v5.7 entries had previously reported its removal.
- Trimmed v5.3 from the five-release history, retaining v5.4–v5.8.

### Fixed

- Formatted a path in the v5.4 entry as inline code so its placeholder displays on GitHub.

## 5.7 - 2026-09-28

Audit release paired with companion v5.7. The profiles retained 21 frontend and 18 core-option assignments with the same values.

### Changed

- Moved `video_frame_delay_auto` before `video_threaded` in `Mupen64Plus-Next.cfg` to follow the global file order. Moved the section marker accordingly.
- Updated the FinalBurn Neo file headers to identify Neo Geo/Arcade, wrapped README Quick Start lines and updated the badge, frontend headers and pairing references to v5.7. Six option files matched v5.6 byte for byte.
- The companion updated configuration headers, README start-directory and Sega CD extension guidance, hotkey labels, security wording and the tvOS 11 App Store minimum. Its 74 settings retained their values.

### Removed

- Recorded removal of `config/.gitkeep` from the 14-file configuration folder. The v5.8 entry documents the later tracked-file correction.
- Trimmed v5.2 from the retained history, leaving v5.3–v5.7.

**Verification.** Checked all 18 core options, the Mupen menu labels for Angrylion and Cached Interpreter, clock choices and defaults, extensions and firmware against upstream definitions and core information. All 14 files parsed with libretro-common. Against the documented global baseline, 14 frontend assignments changed values and seven matched inherited values. At the time of the audit, Beetle PCE Fast issue #127 was open and RetroArch issue #14201 was closed.

## 5.6 - 2026-09-26

Audit release paired with companion v5.6. The 21 frontend and 18 core-option assignments retained their values.

### Changed

- Updated the README badge, rechecked its claims and advanced frontend file headers and pairing references to v5.6. The frontend file bodies and all option-file bytes matched v5.5.
- The companion updated only the headers of its 74-setting global configuration. Its README covered foreground and VLAN access, the wording for VRR and the runloop in the Tuning section, cache-purge timing, `fbneo/neogeo.zip` and the tvOS controller limit.

### Removed

- Trimmed v5.1 from the retained history, leaving v5.2–v5.6.

**Verification.** Checked core-info extensions and firmware, the Reset Core Options menu location, integer scaling modes 0/1/2 (Underscale/Overscale/Smart) and README links against the v1.22.2 sources and documentation. Beetle PCE Fast issue #127 was open during this audit.

## 5.5 - 2026-09-26

Audit release paired with companion v5.5. The 21 frontend and 18 core-option assignments retained their values.

### Changed

- Updated the README’s target from tvOS 26 to tvOS 27 and its badge to v5.5. Quick Start used the displayed Mupen menu label Angrylion alongside Cached Interpreter.
- Corrected the Mupen driver notes. GLideN64 and ParaLLEl-RDP request GL and Vulkan respectively on the companion’s Metal setup. The frontend can switch drivers when `driver_switch_enable` is enabled, the default. ParaLLEl-RSP requires JIT. Updated the matching comment in `Mupen64Plus-Next.opt`.
- Documented the reported PCE CD-loading problem with second-instance run-ahead. Updated frontend headers and pairing references to v5.5. The other six option files matched v5.4 byte for byte.
- The companion updated only its global configuration header. Its README covered lockout recovery, exact Online Updater labels, 8BitDo mode D, and the App Store minimum of tvOS 11. The companion README dropped Guest-Dr-Venom.

### Removed

- Recorded removal of `config/.gitkeep` from the 14-file configuration folder. The v5.8 entry records a later correction.
- Trimmed v5.0 from the retained history, leaving v5.1–v5.5.

**Verification.** Checked all 18 option definitions and seven core library names. The tvOS arm64 Mupen build enabled threaded Angrylion (`HAVE_THR_AL`) and low-level emulation, used Cached Interpreter by default and omitted DYNAREC. Checked hardware-renderer driver selection in `video_driver.c` for RetroArch v1.22.2. At the time, Beetle PCE Fast issue #127 was open and RetroArch issue #14201 was closed.

## 5.4 - 2026-09-05

Documentation additions paired with companion v5.4. The 21 frontend and 18 core-option assignments retained their values.

### Added

- Added a Quick Start check for the loaded Mupen64Plus-Next options. The expected RDP plugin is Angrylion and the CPU core is Cached Interpreter.
- Linked the companion systems list for ROM folders, extensions and BIOS names. Documented per-core loading with `global_core_options = "false"`, the RetroArch default when unset.
- Added the per-game options path `config/<core>/<game>.opt` and instructions for Remove Game Options, Remove Core Overrides and Reset Core Options.

### Changed

- Updated the README badge, frontend headers and pairing references to v5.4. Frontend file bodies matched the previous release. All option files matched v5.3 byte for byte. The companion updated its configuration header and pairing references while retaining all 74 global settings.

### Removed

- Trimmed v4.6 from the retained history, leaving v5.0–v5.4.

**Verification.** Checked the game-specific options path `config/<library_name>/<content basename>.opt` in `runloop.c` and `DEFAULT_GLOBAL_CORE_OPTIONS` in RetroArch v1.22.2. Confirmed the three removal and reset menu labels against `msg_hash_us.h`.
