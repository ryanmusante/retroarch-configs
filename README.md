# RetroArch core configurations for Apple TV 4K

Configuration v5.8 · Package revision 6 · 6 December 2026

Seven core profiles for the third-generation Apple TV 4K. The project targets tvOS 27 and RetroArch 1.22.x. Each pair contains a frontend override (`.cfg`) for RetroArch and an options file (`.opt`) for the emulator core.

## Package contents

The ZIP contains **18 files**.

| Location | Contents | Files |
| --- | --- | ---: |
| ZIP root | `retroarch-configs-v5.8.pdf`, `README.md`, `CHANGELOG.md`, `LICENSE` | 4 |
| `config/` | 14 configuration files for seven core profiles. Each pair sits directly in this folder. | 14 |

Start with Mesen and a familiar NES game that supports in-game saves. Page 2 walks through installation, page 8 gives the on-device checks, and page 9 covers troubleshooting and rollback. [Open the 13-page guide](retroarch-configs-v5.8.pdf)

## Install one profile

1. **Locate the active folders.** Close running content and leave RetroArch open. Confirm Mesen appears under **Load Core**. In **Settings → Directory**, record **Configuration files**, **Save Files** and **Save States**. This README uses `<Config>` for the directory shown under **Configuration files**.
2. **Back up the TV files.** From a computer on the same local network, open the web address RetroArch displays, or connect a WebDAV client to `http://<Apple-TV-address>:8080`. Download existing core, folder and game settings, any shared `retroarch-core-options.cfg`, and the save and state folders. Keep their directory structure and record which destination files already exist. tvOS can reclaim cached files, including saves.
3. **Prepare the pair on the computer.** Extract the ZIP into its own folder. If a destination file already exists, merge only the desired settings into a working copy of that file. Keep one active line per key and retain the pre-install backup. If switching from shared options, carry over the preferences you want for this core. For FinalBurn Neo, the supplied `.opt` is comment-only. Keep any populated options file already on the TV.
4. **Transfer the files.** Open or create the core folder under the TV’s `<Config>`. Upload each selected file or merged copy to its matching destination below. Before launching a game, download the uploaded files and compare them with the copies you sent. Page 12 shows a `cmp` example. RetroArch can reformat a core-options file when content closes.

   | Select from the extracted ZIP | Destination on Apple TV |
   | --- | --- |
   | `config/Mesen.cfg` | `<Config>/Mesen/Mesen.cfg` |
   | `config/Mesen.opt` | `<Config>/Mesen/Mesen.opt` |

5. **Set the loading switches.** Record the current values under **Settings → Configuration**. Enable **Load Override Files Automatically** and turn **Use Global Core Options File** off. Enable **Load Content-Specific Core Options Automatically** if you use folder or game options. To expose hidden switches, enable **Settings → User Interface → Show Advanced Settings**. The companion disables global saving on exit. To keep intended global changes, use **Main Menu → Configuration File → Save Current Configuration** with content closed.

### Verify on Apple TV

Load the test game with Mesen. Choose a game and content folder without their own overrides or options so the core pair is active.

| Check | Expected result |
| --- | --- |
| **Quick Menu → Overrides → Active Override File** | `Mesen.cfg`. Under **Quick Menu → Latency**, run-ahead is active. |
| **Quick Menu → Core Options → Manage Core Options → Active Options File** | `Mesen.opt`. In **Core Options**, **Remove sprite limit** is enabled and **Reduce popping on DMC channel** is disabled. |
| Native in-game save | Save to a spare slot and use **Close Content**. Temporarily disable **Auto Load State** if enabled. Relaunch the same game and core, then load the slot from the game’s own menu. Restore the prior auto-load setting afterward. |

Play a familiar scene and check the picture, sound and controls. Once the file, gameplay and save checks pass, repeat for the other cores you use.

## Core profiles

Use the core name exactly as printed, including case and spaces. Each ZIP pair is `config/<core>.cfg` and `config/<core>.opt`. RetroArch looks for both files in `<Config>/<core>/` on the TV. The FinalBurn Neo pair targets the standard release core. A separately built subset core reports a different core name. The counts below are settings in each file. Across the seven pairs there are 40 assignments.

| Core name | Primary systems in this guide | Frontend assignments | Core-option assignments | PDF page |
| --- | --- | ---: | ---: | ---: |
| Beetle PCE Fast | PC Engine, TurboGrafx-16 and CD | 3 | 2 | p. 10 |
| FinalBurn Neo | Neo Geo and arcade, including CPS-1/2/3 | 3 | 0 | p. 10 |
| Genesis Plus GX | Genesis / Mega Drive, Sega CD, Master System | 2 | 3 | p. 10 |
| Mesen | NES and Famicom | 2 | 2 | p. 11 |
| mGBA | Game Boy, Game Boy Color and Game Boy Advance | 2 | 1 | p. 11 |
| Snes9x | Super NES and Super Famicom | 2 | 1 | p. 11 |
| Mupen64Plus-Next | Nintendo 64 | 8 | 9 | p. 12 |
| **Total** | **7 pairs** | **22** | **18** | |

## How RetroArch chooses settings

- Frontend `.cfg` values apply in order from the global configuration through core, content-directory and game overrides. When several files set the same key, the last value wins. When saving overrides from the menu, RetroArch 1.22.2 can omit a value that matches the global setting. For the Mesen example on page 3, close content and back up any existing game override. Create or edit `<Config>/Mesen/Example.cfg` and set `video_scale_integer_scaling = "0"`. With integer scaling on, reload `Example.nes` and confirm **Underscale**. Keep a copy of the edited file. [Override writer in 1.22.2](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L5766-L5847)
- With per-core options and content-specific loading enabled, RetroArch 1.22.2 checks for a game `.opt`, then a folder `.opt`, then the core `.opt`. With content-specific loading off, it uses the core options base. The selected file supplies the option values. For a new exception, use **Manage Core Options → Save Game Options** to capture the current settings before changing one. Use the menu to edit an active game’s options. Close content before editing its file on the computer, since RetroArch can write its in-memory values back on close.
- The optional v5.8 companion global file establishes Metal, integer scaling, a two-frame run-ahead count and other inherited values. The core files can be used with an existing global configuration. The guide identifies where that changes the result. [Companion project](https://github.com/ryanmusante/retroarch-appletv4k)

## Save data and rollback

- For Sega CD, a switch from shared to per-game backup RAM can make an existing save appear missing. Keep the save directory, restore the previous system/cart BRAM mode and reopen the title before writing new data.
- For Nintendo 64, check Cached Interpreter, Angrylion and CXD4 after reloading. All four ports start with rumble paks. Use a game options file to select memory for titles that require Controller Pak storage.
- To undo a profile install, close content and preserve the current files. Move newly added files out of the active folder. Restore your pre-install copy for any replaced or merged file and the previous values of global loading switches you changed. Keep newer game progress and unrelated folder/game overrides. Restore saves separately when recovering lost data.

## Verify the download

From the directory containing the ZIP, run these read-only checks on Linux.

```fish
zipinfo -t retroarch-configs-v5.8-r6.zip
unzip -t retroarch-configs-v5.8-r6.zip
```

The first command reports 18 files. The second tests each member’s CRC and should report no errors.

### What was verified

- All 14 configuration files match revision 5 byte for byte, including line endings and comments.
- All 22 frontend assignments and 18 core-option assignments match the original v5.8 upload in source order. Revision 5 edited comments in `Beetle PCE Fast.opt`, `FinalBurn Neo.opt` and `Mupen64Plus-Next.opt`. The pinned upstream definitions cover each assigned core option.
- The tagged English PDF includes linked contents, return links, bookmarks for each core and the complete assignment listings on pages 10–12.
- The release audit covered the package and upstream source. Physical Apple TV transfer, gameplay performance and save persistence require the on-device checks on page 8.

The uploaded revision 4 repository snapshot used for the audit had SHA-256 `072f36660f7c1b2ea53b81fac0bf80734c8cb097617a981306f4c2bce9c0ed54`. Earlier release hashes are recorded in the [changelog](CHANGELOG.md).

## Sources

The PDF links its references at the relevant instructions. Source-file links below pin the revisions inspected for this edition. The user-guide links track Libretro’s documentation.

| Subject | Primary references |
| --- | --- |
| Apple TV transfer and cache | [tvOS transfer, cache and JIT](https://docs.libretro.com/guides/install-ios/#tvos) |
| Global setup and project files | [Companion v5.8 global file](https://github.com/ryanmusante/retroarch-appletv4k/blob/32b97c4afd2acd4e4f1ae9e8414ce6c23d2b3255/retroarch.cfg) · [Configuration project](https://github.com/ryanmusante/retroarch-configs) |
| File scope, configuration and menus | [Overrides and file precedence](https://docs.libretro.com/guides/overrides/) · [Core-option lookup in 1.22.2](https://github.com/libretro/RetroArch/blob/v1.22.2/runloop.c#L1083-L1240) · [Frontend keys and override loading](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c) · [RetroArch 1.22.2 defaults](https://github.com/libretro/RetroArch/blob/v1.22.2/config.def.h) · [English menu labels in 1.22.2](https://github.com/libretro/RetroArch/blob/v1.22.2/intl/msg_hash_us.h) |
| Latency and shaders | [Run-ahead and frame advance](https://docs.libretro.com/guides/runahead/) · [Shader presets and scope](https://docs.libretro.com/guides/shaders/) · [Slang and supported video drivers](https://docs.libretro.com/shader/introduction/) |
| PC Engine | [Beetle PCE Fast](https://github.com/libretro/beetle-pce-fast-libretro/blob/2e08e70fdb558ad865b738d48ffab5b03c4716e7/libretro_core_options.h) · [PC Engine CD firmware and media](https://docs.libretro.com/library/beetle_pce_fast/) |
| Arcade and Neo Geo | [FinalBurn Neo](https://github.com/libretro/FBNeo/blob/74126b8545b2ac860b42d50f970828dca43e6444/src/burner/libretro/README.md) · [Arcade sets, parents and BIOS](https://docs.libretro.com/library/fbneo/) |
| Sega | [Genesis Plus GX](https://github.com/libretro/Genesis-Plus-GX/blob/51348f65738b0c75f4b8b4488fbc67645e3769af/libretro/libretro_core_options.h) |
| NES | [Mesen](https://github.com/libretro/Mesen/blob/db07fcfce64cb09e95b4c61bff39d94c457eeddb/Libretro/libretro_core_options.h) |
| Game Boy and Advance | [mGBA](https://github.com/libretro/mgba/blob/1cf9aba08f86ce07e855cb255bfc254c56e24cd8/src/platform/libretro/libretro_core_options.h) · [mGBA color-model selection](https://github.com/libretro/mgba/blob/1cf9aba08f86ce07e855cb255bfc254c56e24cd8/src/platform/libretro/libretro.c#L375-L448) |
| Super NES | [Snes9x](https://github.com/libretro/snes9x/blob/f79edacc82d318420d463403b02bd7f4c2582566/libretro/libretro_core_options.h) |
| Nintendo 64 | [Mupen64Plus-Next](https://github.com/libretro/mupen64plus-libretro-nx/blob/8623e490a8773fcb6c10f424cebbdb0ac44e88ea/libretro/libretro_core_options.h) · [tvOS core build](https://github.com/libretro/mupen64plus-libretro-nx/blob/8623e490a8773fcb6c10f424cebbdb0ac44e88ea/Makefile#L480-L501) · [Angrylion frame handling](https://github.com/libretro/mupen64plus-libretro-nx/blob/8623e490a8773fcb6c10f424cebbdb0ac44e88ea/libretro/libretro.c#L1484-L1491) · [Apple JIT fallback](https://github.com/libretro/mupen64plus-libretro-nx/blob/8623e490a8773fcb6c10f424cebbdb0ac44e88ea/libretro/libretro.c#L996-L1016) |

MIT © 2026 Ryan Musante. [License](LICENSE)
