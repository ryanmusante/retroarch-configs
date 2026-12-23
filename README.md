# RetroArch core configurations for Apple TV 4K

**[Open the core profiles guide · PDF · 21 pages](retroarch-configs-v5.8.pdf)**

Core profiles **v5.8** · Revised December 22, 2026

Choose settings for seven emulator cores on a third-generation Apple TV 4K. Each profile controls scaling, input delay or core features such as sprite limits and save memory. **Start with one core and one game.** Keep a backup before changing any files.

[Check the download](#check-the-download) · [Back up](#1-back-up) · [Install](#install-one-profile) · [Check the profile](#6-check-the-profile-on-the-apple-tv) · [Compare cores](#core-profiles) · [Troubleshoot](#troubleshooting) · [Roll back](#roll-back) · [Changelog](CHANGELOG.md)

The guide covers the settings, menu names and file paths in RetroArch 1.22.2. It draws on the [RetroArch and core sources](#sources). No physical Apple TV was used for testing. Check picture, sound, controls and saves on your device.

## What is included

| Path | Contents |
| --- | --- |
| [`config/`](config/) | 14 profile files for seven cores. Leave the `.gitkeep` placeholder on the computer. The `.cfg` overrides set 22 RetroArch values. The `.opt` files contain 18 core options. `FinalBurn Neo.opt` is for reference only. |
| [`retroarch-configs-v5.8.pdf`](retroarch-configs-v5.8.pdf) | Installation, file order, every setting, tuning, recovery, sources and a subject index. |
| [`CHANGELOG.md`](CHANGELOG.md), [`LICENSE`](LICENSE) | Version history and the MIT License. |

The companion project, [retroarch-appletv4k](https://github.com/ryanmusante/retroarch-appletv4k), supplies a global `retroarch.cfg` and a setup guide. It is optional.

## Requirements

- Apple TV 4K (3rd generation), [model A2737 or A2843](https://support.apple.com/en-us/101605), with [tvOS 27](https://support.apple.com/en-us/106336). The 4th-generation model A3593 is not covered.
- [RetroArch 1.22.2](https://apps.apple.com/us/app/retroarch/id6499539433?platform=tv) from the App Store. It contains all seven cores, which change only when the app is updated.
- A gamepad.
- A computer on the same trusted network with a WebDAV client or browser. Use WebDAV for full backups and file replacement.
- For the examples, use fish on Linux with `unzip`, `grep`, `sha256sum` and `cmp`.

## Check the download

On GitHub, choose **Code → Download ZIP**. Before extracting the archive, run the following check with your download’s filename. The last line should start with `No errors detected`.

```fish
unzip -t retroarch-configs-main.zip
```

After you extract it, run this in the folder that contains this README. Expect 15 lines that end in `OK`.

```fish
grep -E '^[0-9a-f]{64} ' README.md | sha256sum --check
```

The checksums show whether a file differs from this list. They do not show who made the archive.

<details>
<summary>SHA-256 checksums for the 14 profile files and the guide</summary>

```text
bf6277a0da3dc66094e4034dae45797c5566f26039a05b4502f932fbbc0e0c4c  config/Beetle PCE Fast.cfg
95a9b7494d8a4a0e26e46e7e4e95d9018245d6b5421de30e4c72675e782f5ef8  config/Beetle PCE Fast.opt
ec1a11d90f2d8ed615abf4b87369a2f2810641a673f61132d9439e63b4f697d4  config/FinalBurn Neo.cfg
076be11a3dd25536459f851fbfd1f39efedda26e3b09deb57641cceb2ee24d1f  config/FinalBurn Neo.opt
1ac93cda124d96ed474560b918f69fd69003ecdbf9d7a5b3f2bd49dc54cea865  config/Genesis Plus GX.cfg
f149c660144a2b18dd837c3b0ae96cc2cedf85a4824315655160670d73247714  config/Genesis Plus GX.opt
3c1bea6413c1cf6fe286bd1ebf9ec439f20c88fe570ed42a971ca95c96e18404  config/Mesen.cfg
2b5dd3bb6d5d51f337f874a14b3b0b9ae3cef2ec5dcb21f942c5f2a1aeacd325  config/Mesen.opt
e4b5d8f697d5ba48cbdc4514f1a144a71c28619bd6cb104fc52f02c78c0dcb56  config/Mupen64Plus-Next.cfg
04e49b526c781ccf728deb92f43de4e4ad82177d890e07e5ed549b5bce6b8018  config/Mupen64Plus-Next.opt
067ea11f21d03f6fa7114e6f9811ac6743ae9a6ff9cbecd0c99d2b3aa635928f  config/Snes9x.cfg
b6f75e325c3e3d5b0378844c53ee52f17d420873cc1b244fd356f1ddea0d47f9  config/Snes9x.opt
fe457516496cec600171b6c1ce8c02ca1b5d92d909f74b71af3bd619206d61a2  config/mGBA.cfg
d0b3266db5d635a6b2c38ecb7e9dbbf1a10be04343852c6eb0edd2d4c0feb07e  config/mGBA.opt
767fbf801568cf5cf24c82865ae54ee7817ccab28261327ec0af611ebd4e477b  retroarch-configs-v5.8.pdf
```

</details>

## Settings the profiles inherit

The profiles work with your own `retroarch.cfg` or the companion’s file. Three global settings affect the result.

| Setting | Companion v5.8 | RetroArch 1.22.2 default | Effect on the profiles |
| --- | --- | --- | --- |
| `video_scale_integer` | `true` | `false` | Overscale does nothing until **Settings → Video → Scaling → Integer Scale** is on. |
| `run_ahead_frames` | `2` | `1` | The number of frames that the six 2D profiles run ahead. |
| `run_ahead_secondary_instance` | `false` | `true` | With the default, every 2D profile except Beetle PCE Fast asks for **Second Instance Mode**, which cannot start on Apple TV. |

If you keep your own global file, enable **Integer Scale** after the backup. For each 2D core except Beetle PCE Fast, set `run_ahead_secondary_instance = "false"` in a working copy of the core’s `.cfg`. Edit an existing line instead of adding a duplicate. Keep the download unchanged for checksum checks.

## Install one profile

Start with Mesen and one NES game that you know well. Choose a game with in-game saves. Neither the game nor its folder should have an override or an options file. The steps are the same for the other cores.

> [!WARNING]
> tvOS can [delete RetroArch’s files without warning](https://docs.libretro.com/guides/install-ios/#tvos), including saves and states. Keep a dated backup off the Apple TV.
>
> The [browser and WebDAV services](https://github.com/libretro/RetroArch/blob/v1.22.2/pkg/apple/WebServer/WebServer.m#L26-L64) use ports 80 and 8080 respectively. Both allow access without passwords or encryption. Use a trusted network. Never forward these ports. Keep RetroArch in the foreground during transfers. [Force-quit the app](https://support.apple.com/guide/tv/force-quit-an-app-atvb39f389ec/tvos) when you finish.

### 1. Back up

1. Open RetroArch and keep it on the screen. At launch it shows a message with its address. You can also find the address under **Main Menu → Information → Network Information**. Connect a WebDAV client to `http://<Apple TV address>:8080`. RetroArch’s own folder appears as `/`.
2. If a game is open, save in a spare in-game slot. If there is none, first press the TV button once, open RetroArch again and copy the game’s `.srm` file, which RetroArch writes when it leaves the screen. Copy any `.state.auto` file you still need, because closing the game can replace it. Then choose **Quick Menu → Close Content**.
3. Choose **Main Menu → Configuration File → Save Current Configuration**. RetroArch does not write settings to the file as you change them.
4. Copy `/config/`, `/saves/`, `/states/` and `/playlists/` to a private folder on the computer. Include any custom paths under **Settings → Directory** and the shared file named by `core_options_path`, if set. A saved `retroarch.cfg` can contain [passwords and tokens](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L1594-L1609).
5. Check that the backup contains your saves and settings. Note which profile and game files already exist. Record the three [loading switches](#3-set-the-loading-switches) **before** installing the companion.

The browser page can also transfer files, but not whole folders. It never replaces a file. It stores a second `Mesen.cfg` as `Mesen (1).cfg`, which RetroArch ignores.

**Optional global profile.** Read [what to protect](https://github.com/ryanmusante/retroarch-appletv4k#back-up) before you [install the companion’s file](https://github.com/ryanmusante/retroarch-appletv4k#install). It replaces your entire global configuration, disables Cloud Sync and limits Favorites, History and numbered states to ten entries each. The state limit applies separately to each game.

With no game open, check your folders. To keep a shared options file, turn **Use Global Core Options File** back on. Then choose **Save Current Configuration** before opening a game. When a game closes, RetroArch restores only the settings the global file lists. Skipping this step can leave Overscale active for the next core, including Nintendo 64.

### 2. Choose which files to copy

| Your core options today | Copy | Loading switches |
| --- | --- | --- |
| One file for each core (the default) | `Mesen.cfg` and `Mesen.opt` | Set all three as in step 3. |
| One shared `retroarch-core-options.cfg` that you want to keep | `Mesen.cfg` only | Turn **Load Override Files Automatically** on. Leave the other two as they are. |

For FinalBurn Neo, copy only `FinalBurn Neo.cfg`. The `.opt` file holds no options, and RetroArch does not [import your shared options](https://github.com/libretro/RetroArch/blob/v1.22.2/runloop.c#L1195-L1236) while it exists.

> [!IMPORTANT]
> **Sega CD** · `Genesis Plus GX.opt` selects per-game memory. Existing saves stay in the shared files.
>
> **Nintendo 64** · `Mupen64Plus-Next.opt` selects a Rumble Pak for each controller. Games can lose access to earlier Controller Pak saves.
>
> Read [Troubleshooting](#troubleshooting) before installing either file. Restoring your earlier options can recover access to those saves.

### 3. Set the loading switches

With no game open, go to **Settings → Configuration**. If a switch is missing, enable **Settings → User Interface → Show Advanced Settings**. Keep a record of the original values for rollback. For per-core options, use the table below. For a shared options file, follow step 2 and change only the first switch.

| Switch | Value |
| --- | --- |
| Load Override Files Automatically | On |
| Use Global Core Options File | Off |
| Load Content-Specific Core Options Automatically | On |

Then choose **Main Menu → Configuration File → Save Current Configuration**. RetroArch [reads the saved file again](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L4729-L4738) when it applies an override, so an unsaved change is lost when a game starts.

### 4. Copy the files

1. Create `/config/Mesen/` on the Apple TV if it does not exist.
2. If `Mesen.cfg` or `Mesen.opt` already exists there, work on a copy of it. If it already contains one of the settings, change that line. Add only the settings that are missing, because RetroArch uses the first line for a setting and ignores later ones.
3. Upload `Mesen.cfg` to `/config/Mesen/Mesen.cfg`. If you chose per-core options, also upload `Mesen.opt` to `/config/Mesen/Mesen.opt`. Check each filename for a hidden `.txt` extension or a numbered duplicate.

RetroArch’s own menus show `/config/` as `~/Library/Caches/RetroArch/config`. If **Settings → Directory → Configuration files** shows another folder, use that one for the two files.

### 5. Compare before you play

Download only the files you uploaded into a new, empty folder such as `~/Downloads/ra-readback/`. The example compares both unmodified files from the project folder. If you edited or merged either file, use your working copy as the first path instead.

```fish
cmp "config/Mesen.cfg" ~/Downloads/ra-readback/"Mesen.cfg" &&
cmp "config/Mesen.opt" ~/Downloads/ra-readback/"Mesen.opt" &&
echo "Both files match."
```

Expect `Both files match.` For another core, replace `Mesen` in all four places and keep the quotation marks. If you copied only the `.cfg`, use this single comparison.

```fish
cmp "config/Mesen.cfg" ~/Downloads/ra-readback/"Mesen.cfg" && echo "File matches."
```

If any comparison fails, correct the upload before playing. When using per-core options, RetroArch rewrites `Mesen.opt` at the first game close. After that, check the menu values.

### 6. Check the profile on the Apple TV

> [!CAUTION]
> An older save state can replace newer in-game progress in Mesen and Snes9x. **Close Content** can then write the older data to disk. Protect SaveRAM before you launch the test game.

1. With no game open, go to **Settings → Saving**. Record and enable **Don’t Overwrite SaveRAM on Loading Save State**. The companion enables it by default.
2. Note the current value of **Auto Load State** and turn it off. Choose **Main Menu → Configuration File → Save Current Configuration**. RetroArch cannot save global changes while a profile is active.
3. Choose **Main Menu → Load Core** and select **Nintendo - NES / Famicom (Mesen)**. Open the test game with **Load Content**. The profile applies only while its core runs. A playlist entry can request another NES core or load a state.

| Check | Expected result |
| --- | --- |
| **Quick Menu → Overrides → Active Override File** | `Mesen.cfg` |
| **Quick Menu → Core Options → Manage Core Options → Active Options File** | `Mesen.opt` |
| **Core Options → Video → Remove sprite limit** | ON |
| **Core Options → Audio → Reduce popping on DMC channel** | OFF |
| **Quick Menu → Latency** | **Single Instance Mode** and 2 frames with the companion. With your own file, the mode and number that you set there. |

If you kept one shared options file, skip the three per-core option checks. When **Manage Core Options** is visible, expect the shared filename unless a game or folder file takes precedence. Verify the active override and latency settings.

### 7. Test an in-game save

1. Save to a spare slot inside the game and choose **Quick Menu → Close Content**.
2. Reopen the same file with **Load Content**. Load your save from the game’s own menu. Resuming in the middle of a scene indicates a loaded state.
3. Close the game, restore any temporary saving preferences and save the configuration again.

## Core profiles

Name each folder exactly as in the first column. **Load Core** shows a longer name, with the core name in parentheses. It lists **Beetle PCE FAST**. Use `Beetle PCE Fast` for the folder and filenames.

| Core and folder name | Systems | `.cfg` settings | `.opt` options | What the options do |
| --- | --- | ---: | ---: | --- |
| Beetle PCE Fast | PC Engine, TurboGrafx-16 and CD | 3 | 2 | CD speed 2x, no sprite limit |
| FinalBurn Neo | Neo Geo and arcade, including CPS-1/2/3 | 3 | 0 | None. Copy only the `.cfg` file. |
| Genesis Plus GX | Genesis / Mega Drive, Sega CD, Master System | 2 | 3 | No sprite limit, separate Sega CD memory files per game |
| Mesen | NES and Famicom | 2 | 2 | No sprite limit, unfiltered DMC sound |
| mGBA | Game Boy, Game Boy Color, Game Boy Advance | 2 | 1 | Automatic Game Boy Color and Advance color correction on RGB565 builds |
| Snes9x | Super NES and Super Famicom | 2 | 1 | Less sprite flicker |
| Mupen64Plus-Next | Nintendo 64 | 8 | 9 | Interpreter and software rendering, rumble on every controller |
| **Total** | | **22** | **18** | |

All six 2D profiles turn run-ahead on and select Overscale. The Nintendo 64 profile keeps run-ahead off, because the core does not support it, and turns the periodic writing of saves off. The guide lists every value and the default of every core option.

RetroArch reads the global, core, folder and game `.cfg` files in that order. A later file replaces only the settings that it contains. RetroArch looks for a game options file first, then a folder file, then a core file. It uses the first one it finds. A shared options file takes the core’s place when enabled. A missing option takes the core default. Game and folder options require **Load Content-Specific Core Options Automatically**.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| **Active Override File** shows N/A | Check which core is running. Close the game. Turn on **Load Override Files Automatically** and save the configuration. Check the folder and file names. |
| **Manage Core Options** is missing | Close the game. Turn on **Load Content-Specific Core Options Automatically**, save the configuration and open the game again. |
| A changed setting returns to its old value | Close the game before you change it, and choose **Save Current Configuration**. RetroArch does not save the configuration while a profile is active. |
| Sprites flicker again in one Mesen game | A game or folder `.opt` replaces `Mesen.opt` completely. Close the game, then set both Mesen options in that file. |
| The game continues in the middle of a scene | A save state loaded. Check game and folder overrides for `savestate_auto_load`. Close the game. Turn **Auto Load State** off, save the configuration and start the game with **Load Content**. |
| An in-game save is missing | Do not save again. Check **Settings → Directory → Save Files**. With per-core folders enabled, progress from another core may be in its folder. A game in an archive has another name if you open it with **Load Archive** instead of **Browse Archive** or a playlist. |
| Sega CD saves have disappeared | Do not save or format memory. Back up the shared and per-game files in the save folder, usually `/saves/Genesis Plus GX/`. For shared files such as `scd_U.brm` and `4Mbit_cart.brm`, restore the original **CD Backup Cart BRAM Size**. Set **CD System BRAM** to **Per-BIOS** and **CD Backup Cart BRAM** to **Per-Cart**. Close and reopen the game. **Restart** does not apply these options. Genesis Plus GX writes these files only when you close a game. |
| A Nintendo 64 game finds no Controller Pak | Use the active game `.opt` or choose **Save Game Options** to create one. Under **Core Options → Pak/Controller Options**, set the relevant player’s Pak to **memory**. Close and reopen the game, then test its in-game save. The same `.srm` file holds cartridge saves and all four Controller Paks. Restoring an older copy replaces both. |
| Nintendo 64 progress is lost after a crash | The profile turns periodic saves off. After you save in a game, use **Close Content**. For a five-minute interval, change the existing line in `Mupen64Plus-Next.cfg` to `autosave_interval = "300"`. |
| **[Run-Ahead Unavailable]** | Expected for Nintendo 64. The six 2D profiles request run-ahead. Check that the installed core and game support save states. |
| RetroArch reports that Run-Ahead has been disabled | A save state failed. Close and reopen the game. If the message returns, close the game, back up its override if present, and set `run_ahead_enabled = "false"` in the game’s own file, such as `/config/Mesen/Example.cfg`. Do not use **Save Game Overrides**, because it leaves out values that equal the global file. |

## Update from an earlier version

The settings have changed once since version 5.4. Version 5.8 added `run_ahead_secondary_instance = "false"` to `Beetle PCE Fast.cfg`. Add that line if your copy does not have it. The other files differ only in comments and line order, so you do not need to copy them again. Do not replace an installed `.opt` file, because it also holds the options that you have changed since.

## Roll back

1. Copy any `.state.auto` file you need, then choose **Quick Menu → Close Content**.
2. Copy the current saves and the core’s folder to a separate place on the computer.
3. In `/config/<core>/`, restore each file you changed from its pre-installation backup. This includes any existing game or folder `.cfg` and `.opt` files. Move aside only files you created during the trial. Keep your newer saves.
4. Quit RetroArch from the tvOS app switcher and open it again.
5. The loading switches affect every core. If no other profile remains installed, restore their original values and save the configuration. Open a game and check both active filenames.

### Restore your earlier global configuration

1. Close the game and turn **Save Configuration on Quit** off. Restore `/config/retroarch.cfg` over WebDAV. Download it again and compare it with your backup.
2. If you want your earlier Favorites and History, copy `content_favorites.lpl` and `content_history.lpl` to `/playlists/builtin/` before relaunching.
3. Quit RetroArch from the app switcher and reopen it **before changing or saving anything**. The previous session can overwrite your restored file.
4. Check the three loading switches and choose **Save Current Configuration** with no game open.

### Recover saves and profiles

If Genesis Plus GX returns to its shared memory defaults, it reads the earlier shared Sega CD files again. Progress made with the profile stays in files named after each game, such as `Example.brm`. To use it again, set **CD System BRAM** and **CD Backup Cart BRAM** to **Per-Game**, close the game and open it again.

After tvOS deletes RetroArch’s files, the menu can still look normal, because RetroArch restores the global configuration that it last saved. Profiles, saves and states are not part of that copy. Restore them from your backup.

## Sources

The guide lists sources for the December 22, 2026 review. Where Libretro’s pages and code differ on names or defaults, the guide identifies the differences and follows the code. The core links point to source revisions from November and December 2026. The installed cores can be older. Confirm each option on the device under **Quick Menu → Core Options**.

- **Libretro** · [RetroArch on Apple TV](https://docs.libretro.com/guides/install-ios/#tvos), [run-ahead](https://docs.libretro.com/guides/runahead/), [FinalBurn Neo](https://docs.libretro.com/library/fbneo/), [Genesis Plus GX](https://docs.libretro.com/library/genesis_plus_gx/)
- **RetroArch 1.22.2** · [override loading](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L4577-L4759), [choice of the options file](https://github.com/libretro/RetroArch/blob/v1.22.2/runloop.c#L1083-L1240), [defaults](https://github.com/libretro/RetroArch/blob/v1.22.2/config.def.h)
- **Core options** · [Beetle PCE Fast](https://github.com/libretro/beetle-pce-fast-libretro/blob/2e08e70fdb558ad865b738d48ffab5b03c4716e7/libretro_core_options.h), [Genesis Plus GX](https://github.com/libretro/Genesis-Plus-GX/blob/51348f65738b0c75f4b8b4488fbc67645e3769af/libretro/libretro_core_options.h), [Mesen](https://github.com/libretro/Mesen/blob/db07fcfce64cb09e95b4c61bff39d94c457eeddb/Libretro/libretro_core_options.h), [mGBA](https://github.com/libretro/mgba/blob/1cf9aba08f86ce07e855cb255bfc254c56e24cd8/src/platform/libretro/libretro_core_options.h), [Snes9x](https://github.com/libretro/snes9x/blob/f79edacc82d318420d463403b02bd7f4c2582566/libretro/libretro_core_options.h), [Mupen64Plus-Next](https://github.com/libretro/mupen64plus-libretro-nx/blob/8623e490a8773fcb6c10f424cebbdb0ac44e88ea/libretro/libretro_core_options.h)

## License

[MIT](LICENSE). Copyright (c) 2026 Ryan Musante. RetroArch and its cores have their own licenses. This is an independent project, not affiliated with Apple or Libretro.
