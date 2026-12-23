# Changelog

This file records notable changes to the seven RetroArch core profiles for Apple TV 4K and their guide.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project and [retroarch-appletv4k](https://github.com/ryanmusante/retroarch-appletv4k) share a `major.minor` release number. Neither project follows Semantic Versioning.

Documentation revisions update the guide, README or file comments without changing any profile settings. See the [changelog history](https://github.com/ryanmusante/retroarch-configs/commits/main/CHANGELOG.md) for releases before 5.4.

## [Unreleased]

## [5.8 (documentation, revised)] - 2026-12-22

The revised guide has 21 pages, down from 28. All 14 profile files are unchanged.

### Changed

- Restored the original navy and mint design and pixel gamepad artwork in both guides.
- Kept tables, warnings and procedures together and reduced unused page space.
- Updated the linked contents, subject index and source references.
- Aligned the README navigation with the companion project and labeled the fish examples.
- Updated the SHA-256 checksum for `retroarch-configs-v5.8.pdf` in the README.

### Fixed

- Moved SaveRAM protection and the **Auto Load State** check before the first game launch in the README.
- Explained how to verify a single override or edited working copies.
- Clarified when to keep shared core options and which loading switches to change.
- Clarified that Sega CD recovery requires the original backup cartridge size.
- Corrected rollback steps to preserve earlier game and folder exceptions.
- Corrected the archive count to 19 files, including `config/.gitkeep`. The placeholder is separate from the 14 profile files.

## [5.8 (documentation)][docs-2026-12-22] - 2026-12-22

### Added

- A table of the global settings that the profiles inherit, with the expected values for readers who do not use the companion’s file.
- The menu entry, profile value and core default for every core option.
- Warnings before installation for Sega CD saves and Nintendo 64 Controller Pak saves.
- An instruction to save the configuration before the backup, because RetroArch does not write settings to the file as they change.
- A table comparing Libretro’s documentation with the source code, including the default for **Remove sprite limit** in Mesen.
- What to do when RetroArch reports that run-ahead has been disabled.
- A warning that an older save state can replace a newer in-game save, and the setting that prevents it.
- Instructions for returning from the companion’s global file to an earlier one, and for updating from an earlier version of the profiles.
- Numbered sections, captions, page references and a source list with addresses in the guide.

### Changed

- Rebuilt the guide with one design and in reading order. The two examples that stood after the sources are now beside the procedures they belong to.
- Shortened the README to installation, profiles, troubleshooting and rollback. The guide holds the details.
- Reworded the comments in all 14 profile files. Each file names its version, and `FinalBurn Neo.opt` states that it must not be copied to the Apple TV.
- Updated the file checks to work in fish and Bash.

### Fixed

- Corrected an earlier note that reported `config/.gitkeep` as removed. The uploaded archive still contained it.
- Turning **Auto Load State** off now includes closing the game and saving the configuration. RetroArch reads the saved file again when a profile loads and does not save it while a profile is active.
- Sega CD recovery now closes and reopens the game. **Restart** does not apply the backup memory options.
- Removing options for one game no longer uses **Remove Game Options**, which can copy the game’s values into the core file.
- Corrected the Nintendo 64 save instructions. Cartridge and Controller Pak saves share one `.srm` file.
- The scaling example now covers 4K output, where a 240-line picture fits exactly.
- Left **Hotkey Enable** unassigned during the run-ahead test because it blocks game input.
- Clarified that **Second Instance Mode** cannot start on Apple TV.

## [5.8 (documentation)][docs-2026-12-16] - 2026-12-16

### Added

- A Mesen example that shows how overrides combine while only one options file applies.
- Recovery steps for Sega CD backup memory.
- Steps for installing the companion’s global file.
- Instructions for keeping shared core options.
- Checks for unavailable run-ahead, browser uploads saved under a second name and settings shared by games with the same file name.
- SHA-256 checksums for the 14 profile files and the guide.
- PDF/UA-1 identification in the guide.

### Changed

- The file comparison prints a confirmation only if both files match.
- The in-game save test starts without resuming a state.

### Fixed

- Explained why `FinalBurn Neo.opt` must not be installed.

## [5.8 (documentation)][docs-2026-12-06] - 2026-12-06

### Added

- A PDF guide to installation, file order, the seven profiles, checks on the device, troubleshooting and rollback.
- An installation trial that starts with one core, with a backup kept off the Apple TV, a comparison of the uploaded files and an in-game save test.
- An explanation of how RetroArch 1.22.2 combines `.cfg` overrides, selects one `.opt` file and uses core defaults for missing options.

### Changed

- Replaced overclock and run-ahead suggestions for named games with a test that applies to any game.
- Clarified comments in `Beetle PCE Fast.opt`, `FinalBurn Neo.opt` and `Mupen64Plus-Next.opt`.

### Fixed

- Corrected the description of `mupen64plus-FrameDuping`. Angrylion always duplicates frames, so the option has no effect in the Nintendo 64 profile.
- Corrected the claim that the two Angrylion threads each use one performance core. The option sets the number of threads only.
- Removed an unsupported estimate of CPU use for Mesen’s DMC popping reduction.

## [5.8] - 2026-10-29

The seven profiles contain 22 settings and 18 core options. This version was first published on GitHub on 2026-11-23.

### Added

- `run_ahead_secondary_instance = "false"` in `Beetle PCE Fast.cfg`. It keeps run-ahead in single-instance mode even if the global setting changes. A 2019 Android report describes [CD images that fail to load](https://github.com/libretro/beetle-pce-fast-libretro/issues/127) with a second instance.

## [5.7] - 2026-09-28

### Changed

- Moved `video_frame_delay_auto` above `video_threaded` in `Mupen64Plus-Next.cfg` to match the order of the companion’s file. No value changed.

## [5.6] - 2026-09-26

### Changed

- Updated the version labels to match the companion. No setting changed.

## [5.5] - 2026-09-26

Versions 5.5 and 5.6 were published together.

### Changed

- Raised the documented target from tvOS 26 to tvOS 27.

### Fixed

- Corrected the Nintendo 64 notes. GLideN64 needs an OpenGL driver and ParaLLEl-RDP needs Vulkan. RetroArch can switch to them while `driver_switch_enable` is on. ParaLLEl-RSP needs JIT.
- Matched the RDP plugin name in the README to its menu label, **Angrylion**.

## [5.4] - 2026-09-05

### Added

- A check after the first Nintendo 64 launch. The menu should show Angrylion and Cached Interpreter.
- The location of options for one game, `config/<core>/<game>.opt`, and the menu actions that undo changes.
- A note that a core’s own `.opt` file loads only while `global_core_options` is `"false"`, the RetroArch default.
- A link to the companion’s list of game folders, file extensions and BIOS names.

[Unreleased]: https://github.com/ryanmusante/retroarch-configs/compare/d369749560765f49a01a0ea91a9d0f5d7cf62237...HEAD
[5.8 (documentation, revised)]: retroarch-configs-v5.8.pdf
[docs-2026-12-22]: https://github.com/ryanmusante/retroarch-configs/compare/1410112f8a024baca1fe51a291c0d521c0609d6e...d369749560765f49a01a0ea91a9d0f5d7cf62237
[docs-2026-12-16]: https://github.com/ryanmusante/retroarch-configs/compare/fe7435986755a6187afca264f6d896368aa5f636...1410112f8a024baca1fe51a291c0d521c0609d6e
[docs-2026-12-06]: https://github.com/ryanmusante/retroarch-configs/compare/f0ac1d8008a6fc033502b2447bbac92d340fa80e...fe7435986755a6187afca264f6d896368aa5f636
[5.8]: https://github.com/ryanmusante/retroarch-configs/compare/6b0f527ffb028f5251eb1a9619bd41bb4637b3df...f0ac1d8008a6fc033502b2447bbac92d340fa80e
[5.7]: https://github.com/ryanmusante/retroarch-configs/compare/b61be948860325d6fa5d20395da6d43876dd5ed4...6b0f527ffb028f5251eb1a9619bd41bb4637b3df
[5.6]: https://github.com/ryanmusante/retroarch-configs/compare/435255f1335eca2faf14f2fa59915cae49018186...b61be948860325d6fa5d20395da6d43876dd5ed4
[5.5]: https://github.com/ryanmusante/retroarch-configs/blob/b61be948860325d6fa5d20395da6d43876dd5ed4/CHANGELOG.md?plain=1#L22-L51
[5.4]: https://github.com/ryanmusante/retroarch-configs/tree/435255f1335eca2faf14f2fa59915cae49018186
