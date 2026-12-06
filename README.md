# RetroArch core configurations for Apple TV 4K

Configuration v5.8 · Package revision 6 · 6 December 2026

Seven profiles for the third-generation Apple TV 4K. The project targets tvOS 27 and RetroArch 1.22.x. The ZIP has one `config/` folder at its root. It holds all seven frontend overrides (`.cfg`) and all seven core-options files (`.opt`) directly. The guide, README, changelog, MIT license and SHA-256 manifest sit alongside that folder.

**Start with one core.** Use a familiar, save-capable NES game and the Mesen pair. The installation walkthrough is on page 2. The checklist to use beside the TV is on page 8. [Open the 13-page guide](retroarch-configs-v5.8.pdf)

## Install the profiles

1. On the TV, close running content and leave RetroArch open. In **Settings → Directory**, note **Configuration files**, **Save Files** and **Save States**. `<Config>` below means the actual configuration directory shown there. Some guides abbreviate it to Config.
2. On a computer on the same local network, open the web address displayed by RetroArch. A WebDAV client can also connect to `http://<Apple-TV-address>:8080` on the target release. Download your current core, folder and game settings, any shared `retroarch-core-options.cfg`, and the save/state folders. Keep the backup off-device with its directory structure. Note which of the intended destination files already exist. tvOS can evict the transfer area, including saves.
3. Extract the ZIP into its own folder on the computer. Select `config/Mesen.cfg` and `config/Mesen.opt`. For automatic loading on the Apple TV, open the TV’s `<Config>` directory and open or create `Mesen` inside it. Upload the two selected files there, checking existing files as described in step 4.
4. If a target exists, keep the current file by default. To combine settings, edit a copy on the computer. Bring over the desired assignments with one active line per key, preserve unrelated entries and keep the pre-install copy. If you used a shared options file, carry over the preferences for this core even when no per-core file exists. The supplied `FinalBurn Neo.opt` contains a comment and zero settings. It can be skipped, especially on an existing setup.
5. In **Settings → Configuration**, enable **Load Override Files Automatically** and turn **Use Global Core Options File** off to use a per-core options base. Enable **Load Content-Specific Core Options Automatically** when you want folder/game `.opt` files. Record prior switch values. If an advanced switch is hidden, use **Settings → User Interface → Show Advanced Settings**. The companion disables global saving on exit. To persist an intentional change to the active global settings, use **Main Menu → Configuration File → Save Current Configuration** with content closed.
6. Load the test game with Mesen. Use a title and folder without more-specific settings for this baseline check. Confirm `Mesen.cfg` under **Quick Menu → Overrides → Active Override File** and `Mesen.opt` under **Quick Menu → Core Options → Manage Core Options → Active Options File**. In Core Options check that **Remove sprite limit** is enabled and **Reduce popping on DMC channel** is disabled.
7. Write a native in-game save to a spare slot, use **Close Content**, then launch the same game and core fresh. Disable **Auto Load State** for this test if needed and restore the preference afterward. Use the game’s own Load or Continue screen. When the file checks, gameplay and native save pass, repeat for the cores you use.

### Filenames, Apple TV destinations and assignment counts

In the ZIP, both files use the core name from the first column. In `config/`, look for `<core>.cfg` and `<core>.opt`. On the TV, automatic loading looks in the matching core folder under `<Config>`. For Mesen, the destination paths are `<Config>/Mesen/Mesen.cfg` and `<Config>/Mesen/Mesen.opt`. Keep case, spaces and extensions.

| Core name | Primary systems in this guide | Frontend `.cfg` | Options `.opt` | Listings |
| --- | --- | ---: | ---: | ---: |
| Beetle PCE Fast | PC Engine, TurboGrafx-16 and CD | 3 | 2 | p. 10 |
| FinalBurn Neo | Neo Geo and arcade, including CPS-1/2/3 | 3 | 0 | p. 10 |
| Genesis Plus GX | Genesis / Mega Drive, Sega CD, Master System | 2 | 3 | p. 10 |
| Mesen | NES and Famicom | 2 | 2 | p. 11 |
| mGBA | Game Boy, Game Boy Color and Game Boy Advance | 2 | 1 | p. 11 |
| Snes9x | Super NES and Super Famicom | 2 | 1 | p. 11 |
| Mupen64Plus-Next | Nintendo 64 | 8 | 9 | p. 12 |
| **Total** | **7 pairs** | **22** | **18** | |

## Scope and recovery

- Frontend `.cfg` values layer in global, core, content-directory and game order. Later files win for overlapping keys. A menu-generated **Save Core Overrides** can omit hand-set keys that currently match an inherited value.
- In per-core options mode, RetroArch 1.22.2 first checks for a game `.opt`, then a folder `.opt` when content-specific loading is enabled. It uses the core `.opt` when neither applies. The selected file supplies the option values. For a new exception, use **Manage Core Options → Save Game Options** to capture the current settings before changing one.
- The optional v5.8 companion global file establishes Metal, integer scaling, a two-frame run-ahead count and other inherited values. The core files can be used with an existing global configuration. The guide identifies where that changes the result. [Companion project](https://github.com/ryanmusante/retroarch-appletv4k)
- For Sega CD, a switch from shared to per-game backup RAM can make an existing save appear missing. Keep the save directory, restore the previous system/cart BRAM mode and reopen the title before writing new data.
- For Nintendo 64, check Cached Interpreter, Angrylion and CXD4 after reloading. All four ports start with rumble paks. Use a game options file to select memory for titles that require Controller Pak storage.
- To undo a profile install, close content and preserve the current files. Move newly added files out of the active folder. Restore your pre-install copy for any replaced or merged file and the previous values of global loading switches you changed. Keep newer game progress and unrelated folder/game overrides. Restore saves separately when recovering lost data.

## Verify the package

On a Linux host, open the extracted folder containing `SHA256SUMS` and run this read-only command.

```fish
sha256sum --check SHA256SUMS
```

Expected result is `OK` for all 18 listed files. The manifest covers the other four root files and 14 config files. Compare transfer bytes before launching a core. The PDF shows a `cmp` readback example on page 12. A core-options file may expand or change formatting on clean close.

| Audit evidence | Result |
| --- | --- |
| Configuration values | All 40 assignments match the original v5.8 upload line-for-line and in order. Each registered core option was compared with its upstream definition. The FBNeo options file has zero assignments. |
| Distribution | All 14 files sit directly in `config/`, one copy each. Their bytes, including comments and line endings, match revision 5. Compared with the original upload, only comments in `Beetle PCE Fast.opt`, `FinalBurn Neo.opt` and `Mupen64Plus-Next.opt` differ. |
| Guide | Tagged English PDF, linked contents, per-page return links, core bookmarks and complete configuration listings. |
| Runtime boundary | Package and upstream source checks only. Physical Apple TV transfer, gameplay performance and native-save persistence require the on-device checks on page 8. |

The original v5.8 upload’s SHA-256 is `072f36660f7c1b2ea53b81fac0bf80734c8cb097617a981306f4c2bce9c0ed54`. The included manifest describes this revised distribution. Earlier source hashes belong to the releases identified in the [changelog](CHANGELOG.md).

## Sources

The PDF links its references at the relevant instructions. Source-file links below pin the revisions inspected for this edition. The user-guide links track Libretro’s documentation.

| Subject | Primary references |
| --- | --- |
| Apple TV transfer and cache | [tvOS transfer, cache and JIT](https://docs.libretro.com/guides/install-ios/#tvos) |
| Global setup and project files | [Companion v5.8 global file](https://github.com/ryanmusante/retroarch-appletv4k/blob/32b97c4afd2acd4e4f1ae9e8414ce6c23d2b3255/retroarch.cfg) · [Configuration project](https://github.com/ryanmusante/retroarch-configs) |
| File scope, configuration and menus | [Overrides and file precedence](https://docs.libretro.com/guides/overrides/) · [Core-option lookup in 1.22.2](https://github.com/libretro/RetroArch/blob/v1.22.2/runloop.c#L1018-L1164) · [Frontend keys and override loading](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c) · [RetroArch 1.22.2 defaults](https://github.com/libretro/RetroArch/blob/v1.22.2/config.def.h) · [English menu labels in 1.22.2](https://github.com/libretro/RetroArch/blob/v1.22.2/intl/msg_hash_us.h) |
| Latency and shaders | [Run-ahead and frame advance](https://docs.libretro.com/guides/runahead/) · [Shader presets and scope](https://docs.libretro.com/guides/shaders/) · [Slang and supported video drivers](https://docs.libretro.com/shader/introduction/) |
| PC Engine | [Beetle PCE Fast](https://github.com/libretro/beetle-pce-fast-libretro/blob/2e08e70fdb558ad865b738d48ffab5b03c4716e7/libretro_core_options.h) · [PC Engine CD firmware and media](https://docs.libretro.com/library/beetle_pce_fast/) |
| Arcade and Neo Geo | [FinalBurn Neo](https://github.com/libretro/FBNeo/blob/74126b8545b2ac860b42d50f970828dca43e6444/src/burner/libretro/README.md) · [Arcade sets, parents and BIOS](https://docs.libretro.com/library/fbneo/) |
| Sega | [Genesis Plus GX](https://github.com/libretro/Genesis-Plus-GX/blob/51348f65738b0c75f4b8b4488fbc67645e3769af/libretro/libretro_core_options.h) |
| NES | [Mesen](https://github.com/libretro/Mesen/blob/db07fcfce64cb09e95b4c61bff39d94c457eeddb/Libretro/libretro_core_options.h) |
| Game Boy and Advance | [mGBA](https://github.com/libretro/mgba/blob/1cf9aba08f86ce07e855cb255bfc254c56e24cd8/src/platform/libretro/libretro_core_options.h) · [mGBA color-model selection](https://github.com/libretro/mgba/blob/1cf9aba08f86ce07e855cb255bfc254c56e24cd8/src/platform/libretro/libretro.c#L375-L448) |
| Super NES | [Snes9x](https://github.com/libretro/snes9x/blob/f79edacc82d318420d463403b02bd7f4c2582566/libretro/libretro_core_options.h) |
| Nintendo 64 | [Mupen64Plus-Next](https://github.com/libretro/mupen64plus-libretro-nx/blob/8623e490a8773fcb6c10f424cebbdb0ac44e88ea/libretro/libretro_core_options.h) · [tvOS core build](https://github.com/libretro/mupen64plus-libretro-nx/blob/8623e490a8773fcb6c10f424cebbdb0ac44e88ea/Makefile#L480-L501) · [Angrylion frame handling](https://github.com/libretro/mupen64plus-libretro-nx/blob/8623e490a8773fcb6c10f424cebbdb0ac44e88ea/libretro/libretro.c#L1484-L1491) · [Apple JIT fallback](https://github.com/libretro/mupen64plus-libretro-nx/blob/8623e490a8773fcb6c10f424cebbdb0ac44e88ea/libretro/libretro.c#L996-L1016) |

MIT © 2026 Ryan Musante. [License](LICENSE)
