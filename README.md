# RetroArch core configurations for Apple TV 4K

Seven RetroArch core profiles for the Apple TV 4K (3rd generation). Each profile changes a few settings for one emulator core, such as picture scaling, run-ahead, sprite limits or the way games are saved.

**[Read the guide (PDF, 28 pages)](retroarch-configs-v5.8.pdf)** · [Install](#install-one-profile) · [Core profiles](#core-profiles) · [Troubleshooting](#troubleshooting) · [Roll back](#roll-back) · [Changelog](CHANGELOG.md)

Profiles v5.8 · Guide revised December 22, 2026

The settings, menu names and file paths were checked against the source code of RetroArch 1.22.2 and of each core. They were not tested on a physical Apple TV. Check picture, sound, controls and saves on your own device before you rely on a profile.

## What is included

| Path | Contents |
| --- | --- |
| `config/` | 14 files for seven cores, with 40 assignments. Each `.cfg` file changes how RetroArch runs games with one core. Each `.opt` file sets options inside the core. |
| [`retroarch-configs-v5.8.pdf`](retroarch-configs-v5.8.pdf) | The full guide: installation, file order, every setting, tuning, recovery and sources. |
| [`CHANGELOG.md`](CHANGELOG.md), [`LICENSE`](LICENSE) | Version history and the MIT License. |

The companion project, [retroarch-appletv4k](https://github.com/ryanmusante/retroarch-appletv4k), supplies a global `retroarch.cfg` and a setup guide. It is optional.

## Requirements

- Apple TV 4K (3rd generation), [model A2737 or A2843](https://support.apple.com/en-us/101605), with [tvOS 27](https://support.apple.com/en-us/106336). The 4th-generation model A3593 is not covered.
- [RetroArch 1.22.2](https://apps.apple.com/us/app/retroarch/id6499539433?platform=tv) from the App Store. It contains all seven cores, which change only when the app is updated.
- A gamepad.
- A computer on the same trusted network, with a web browser or a WebDAV client.
- For the file checks, a command line with `unzip`, `sha256sum` and `cmp`. The commands work in fish and bash.

## Check the download

On the repository page, choose **Code → Download ZIP**. Test the archive before you extract it. For a good archive, the last line starts with `No errors detected`. If your download has another name, use that name.

```bash
unzip -t retroarch-configs-main.zip
```

After you extract it, run this in the folder that contains this README. Expect 15 lines that end in `OK`.

```bash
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
30d7cb6e5ee29b2e530cea930947cda825ec85c3337a6114cd69c0f3cbd7e2c4  retroarch-configs-v5.8.pdf
```

</details>

## Settings the profiles inherit

The profiles work with your own `retroarch.cfg` or with the companion’s. They depend on three global settings:

| Setting | Companion v5.8 | RetroArch 1.22.2 default | Effect on the profiles |
| --- | --- | --- | --- |
| `video_scale_integer` | `true` | `false` | Overscale does nothing until **Settings → Video → Scaling → Integer Scale** is on. |
| `run_ahead_frames` | `2` | `1` | The number of frames that the six 2D profiles run ahead. |
| `run_ahead_secondary_instance` | `false` | `true` | With the default, every 2D profile except Beetle PCE Fast asks for **Second Instance Mode**, which cannot start on Apple TV. |

If you keep your own file, turn **Integer Scale** on. For each 2D core except Beetle PCE Fast, also add `run_ahead_secondary_instance = "false"` to the profile’s `.cfg` file.

## Install one profile

Start with Mesen and one NES game that you know well. Choose a game with in-game saves and without settings of its own. The steps are the same for the other cores.

> [!WARNING]
> tvOS can delete RetroArch’s files, including saves and states, [without warning](https://docs.libretro.com/guides/install-ios/#tvos). RetroArch’s browser page (port 80) and WebDAV service (port 8080) have no password and no encryption. Use a trusted home network, do not forward the ports, and quit RetroArch when you finish.

### 1. Back up

1. Open RetroArch and keep it on the screen. At launch it shows a message with its address. You can also find the address under **Main Menu → Information → Network Information**. Connect a WebDAV client to `http://<Apple TV address>:8080`. RetroArch’s own folder appears as `/`.
2. If a game is open, save in a spare in-game slot. If there is none, first press the TV button once, open RetroArch again and copy the game’s `.srm` file, which RetroArch writes when it leaves the screen. Copy any `.state.auto` file you still need, because closing the game can replace it. Then choose **Quick Menu → Close Content**.
3. Choose **Main Menu → Configuration File → Save Current Configuration**. RetroArch does not write settings to the file as you change them.
4. Copy `/config/`, `/saves/`, `/states/` and `/playlists/` to a private folder on the computer. A saved `retroarch.cfg` can contain [passwords and tokens](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L1594-L1609).

The browser page can also transfer files, but not whole folders. It never replaces a file. It stores a second `Mesen.cfg` as `Mesen (1).cfg`, which RetroArch ignores.

To use the companion’s global file, [install it](https://github.com/ryanmusante/retroarch-appletv4k#install) now. It replaces your whole global configuration, turns Cloud Sync off and keeps at most ten numbered states for each game. Read [what to protect](https://github.com/ryanmusante/retroarch-appletv4k#back-up) first. To keep one shared options file, turn **Use Global Core Options File** on again. Then save the configuration once before you open a game. When a game closes, RetroArch restores only the settings that the global file lists, so without this step Overscale can stay active in a Nintendo 64 game.

### 2. Choose which files to copy

| Your core options today | Copy | Loading switches |
| --- | --- | --- |
| One file for each core (the default) | `Mesen.cfg` and `Mesen.opt` | Set all three as in step 3. |
| One shared `retroarch-core-options.cfg` that you want to keep | `Mesen.cfg` only | Turn **Load Override Files Automatically** on. Leave the other two as they are. |

For FinalBurn Neo, copy only `FinalBurn Neo.cfg`. The `.opt` file holds no options, and RetroArch does not [import your shared options](https://github.com/libretro/RetroArch/blob/v1.22.2/runloop.c#L1195-L1236) while it exists.

> [!IMPORTANT]
> `Genesis Plus GX.opt` moves Sega CD saves from shared files to one file per game. `Mupen64Plus-Next.opt` puts a Rumble Pak in every controller. Games then do not find earlier Sega CD or Controller Pak saves. These stay on disk and return when you restore the previous option. Read [Troubleshooting](#troubleshooting) before you install these two.

### 3. Set the loading switches

With no game open, go to **Settings → Configuration**. Write down the current values, because you need them to roll back. Then set the switches:

| Switch | Value |
| --- | --- |
| Load Override Files Automatically | On |
| Use Global Core Options File | Off |
| Load Content-Specific Core Options Automatically | On |

Then choose **Main Menu → Configuration File → Save Current Configuration**. RetroArch [reads the saved file again](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L4729-L4738) when it applies an override, so an unsaved change is lost when a game starts.

### 4. Copy the files

1. Create `/config/Mesen/` on the Apple TV if it does not exist.
2. If `Mesen.cfg` or `Mesen.opt` already exists there, work on a copy of it. If it already contains one of the settings, change that line. Add only the settings that are missing, because RetroArch uses the first line for a setting and ignores later ones.
3. Upload the files to `/config/Mesen/Mesen.cfg` and `/config/Mesen/Mesen.opt`.

RetroArch’s own menus show `/config/` as `~/Library/Caches/RetroArch/config`. If **Settings → Directory → Configuration files** shows another folder, use that one for the two files.

### 5. Compare before you play

Download both files into a new, empty folder, here `~/Downloads/ra-readback/`. Run this in the project folder:

```bash
cmp "config/Mesen.cfg" ~/Downloads/ra-readback/"Mesen.cfg" &&
cmp "config/Mesen.opt" ~/Downloads/ra-readback/"Mesen.opt" &&
echo "Both files match."
```

Continue only if you see `Both files match.` For another core, replace `Mesen` in all four places and keep the quotation marks. If you merged settings, compare with your merged copies. If you copied only the `.cfg` file, run `cmp` for that file alone; no output means that the files are equal.

RetroArch rewrites `Mesen.opt` when the game first closes. After that, check the values in the menu instead.

### 6. Check the profile on the Apple TV

Choose **Main Menu → Load Core**, select **Nintendo - NES / Famicom (Mesen)** and open the game with **Load Content**. A profile applies only while the game runs in its core. The app also contains other NES cores, and a playlist entry opens the core that is stored with it.

| Check | Expected result |
| --- | --- |
| **Quick Menu → Overrides → Active Override File** | `Mesen.cfg` |
| **Quick Menu → Core Options → Manage Core Options → Active Options File** | `Mesen.opt` |
| **Core Options → Video → Remove sprite limit** | ON |
| **Core Options → Audio → Reduce popping on DMC channel** | OFF |
| **Quick Menu → Latency** | **Single Instance Mode** and 2 frames with the companion. With your own file, the mode and number that you set there. |

If you kept one shared options file, skip the three rows about core options.

> [!CAUTION]
> Some cores, among them Mesen and Snes9x, keep the in-game save inside a save state. If you load an older state, the older save returns, and **Close Content** writes it over the newer file. The companion’s file prevents this. With your own file, first turn on **Settings → Saving → Don’t Overwrite SaveRAM on Loading Save State** and save the configuration.

Then test an in-game save. RetroArch does not save the configuration while a profile is active, so close the game first.

1. With no game open, turn **Settings → Saving → Auto Load State** off if it is on, and choose **Save Current Configuration**.
2. Open the game with **Load Content**. Save in a spare slot in the game and choose **Quick Menu → Close Content**.
3. Open the game again with **Load Content** and load the slot from the game’s own menu.
4. Close the game, return **Auto Load State** to its earlier value and save the configuration again.

## Core profiles

Name each folder exactly as in the first column. **Load Core** shows a longer name, with the core name in parentheses.

| Core and folder name | Systems | `.cfg` settings | `.opt` options | What the options do |
| --- | --- | ---: | ---: | --- |
| Beetle PCE Fast | PC Engine, TurboGrafx-16 and CD | 3 | 2 | CD speed 2x, no sprite limit |
| FinalBurn Neo | Neo Geo and arcade, including CPS-1/2/3 | 3 | 0 | None. Copy only the `.cfg` file. |
| Genesis Plus GX | Genesis / Mega Drive, Sega CD, Master System | 2 | 3 | No sprite limit, one Sega CD save file per game |
| Mesen | NES and Famicom | 2 | 2 | No sprite limit, unfiltered DMC sound |
| mGBA | Game Boy, Game Boy Color, Game Boy Advance | 2 | 1 | Color correction for the system of each game |
| Snes9x | Super NES and Super Famicom | 2 | 1 | Less sprite flicker |
| Mupen64Plus-Next | Nintendo 64 | 8 | 9 | Interpreter and software rendering, rumble on every controller |
| **Total** | | **22** | **18** | |

All six 2D profiles turn run-ahead on and select Overscale. The Nintendo 64 profile keeps run-ahead off, because the core does not support it, and turns the periodic writing of saves off. The guide lists every value and the default of every core option.

RetroArch reads the global, core, folder and game `.cfg` files in that order. A later file replaces only the settings that it contains. Core options come from one file only: the game’s, else the folder’s, else the core’s.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| **Active Override File** shows N/A | Check which core is running. Close the game. Turn on **Load Override Files Automatically** and save the configuration. Check the folder and file names. |
| **Manage Core Options** is missing | Close the game. Turn on **Load Content-Specific Core Options Automatically**, save the configuration and open the game again. |
| A changed setting returns to its old value | Close the game before you change it, and choose **Save Current Configuration**. RetroArch does not save the configuration while a profile is active. |
| Sprites flicker again in one Mesen game | A game or folder `.opt` replaces `Mesen.opt` completely. Close the game, then set both Mesen options in that file. |
| The game continues in the middle of a scene | A save state was loaded, so the in-game save is still untested. Close the game. Turn **Auto Load State** off, save the configuration and start the game with **Load Content**. |
| An in-game save is missing | Do not save again. Each core has its own save folder, so progress from another core does not appear. A game in an archive has another name if you open it with **Load Archive** instead of **Browse Archive** or a playlist. |
| Sega CD saves have disappeared | Do not save or format memory. The shared files, such as `scd_U.brm` and `4Mbit_cart.brm`, are still in `/saves/Genesis Plus GX/`. Set **CD System BRAM** and **CD Backup Cart BRAM** back to **Per-BIOS** and **Per-Cart**, close the game and open it again. **Restart** does not apply these options. Genesis Plus GX writes these files only when you close a game. |
| A Nintendo 64 game finds no Controller Pak | Choose **Save Game Options**, set **Core Options → Pak/Controller Options → Player 1 Pak** to **memory**, close the game and open it again. Earlier Pak data is still in the game’s `.srm` file. |
| Nintendo 64 progress is lost after a crash | The profile turns periodic saves off. After you save in a game, use **Close Content**. To keep the timer, change the line to `autosave_interval = "300"`. |
| **[Run-Ahead Unavailable]** | Expected for Nintendo 64. The other six cores support run-ahead. |
| RetroArch reports that Run-Ahead has been disabled | A save state failed. RetroArch keeps run-ahead off until you close the game. Open the game again. If the message returns, close the game and add `run_ahead_enabled = "false"` to its own file, such as `/config/Mesen/Example.cfg`. Do not use **Save Game Overrides**, because it leaves out values that equal the global file. |

## Update from an earlier version

The settings have changed once since version 5.4. Version 5.8 added `run_ahead_secondary_instance = "false"` to `Beetle PCE Fast.cfg`. Add that line if your copy does not have it. The other files differ only in comments and line order, so you do not need to copy them again. Do not replace an installed `.opt` file, because it also holds the options that you have changed since.

## Roll back

1. Copy any `.state.auto` file you need, then choose **Quick Menu → Close Content**.
2. Copy the current saves and the core’s folder to a separate place on the computer.
3. Remove the files that you installed from `/config/<core>/` and put back any files that they replaced. Also remove `.opt` files that you saved for single games while the profile was installed, because they hold its options.
4. Quit RetroArch from the tvOS app switcher and open it again.
5. The loading switches affect every core. If no other profile stays installed, set them to their earlier values and save the configuration.

Keep saves that you made after the installation.

To return from the companion’s global file to your own, close the game and replace `/config/retroarch.cfg` with your backup copy over WebDAV. If you want your earlier Favorites and History back, also copy `content_favorites.lpl` and `content_history.lpl` to `/playlists/builtin/` now. Quit RetroArch and open it again before you change or save anything. Until then the app still uses the companion’s settings, and saving would write them over the restored file.

Without `Genesis Plus GX.opt` the core reads the shared Sega CD files again. Progress made with the profile stays in files named after each game, such as `Example.brm`. To use it again, set **CD System BRAM** and **CD Backup Cart BRAM** to **Per-Game**, close the game and open it again.

After tvOS deletes RetroArch’s files, the menu can still look normal, because RetroArch restores the global configuration that it last saved. Profiles, saves and states are not part of that copy. Restore them from your backup.

## Sources

Checked on December 22, 2026. The guide lists every source with its address. Some of Libretro’s pages give option names and defaults that differ from the source code. The guide lists the differences and follows the code. The core links point to versions from November and December 2026. The names, values and defaults used here are the same in the older cores of the app.

- Libretro: [RetroArch on Apple TV](https://docs.libretro.com/guides/install-ios/#tvos), [run-ahead](https://docs.libretro.com/guides/runahead/), [FinalBurn Neo](https://docs.libretro.com/library/fbneo/), [Genesis Plus GX](https://docs.libretro.com/library/genesis_plus_gx/)
- RetroArch 1.22.2 source: [override loading](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L4577-L4759), [choice of the options file](https://github.com/libretro/RetroArch/blob/v1.22.2/runloop.c#L1083-L1240), [defaults](https://github.com/libretro/RetroArch/blob/v1.22.2/config.def.h)
- Core options: [Beetle PCE Fast](https://github.com/libretro/beetle-pce-fast-libretro/blob/2e08e70fdb558ad865b738d48ffab5b03c4716e7/libretro_core_options.h), [Genesis Plus GX](https://github.com/libretro/Genesis-Plus-GX/blob/51348f65738b0c75f4b8b4488fbc67645e3769af/libretro/libretro_core_options.h), [Mesen](https://github.com/libretro/Mesen/blob/db07fcfce64cb09e95b4c61bff39d94c457eeddb/Libretro/libretro_core_options.h), [mGBA](https://github.com/libretro/mgba/blob/1cf9aba08f86ce07e855cb255bfc254c56e24cd8/src/platform/libretro/libretro_core_options.h), [Snes9x](https://github.com/libretro/snes9x/blob/f79edacc82d318420d463403b02bd7f4c2582566/libretro/libretro_core_options.h), [Mupen64Plus-Next](https://github.com/libretro/mupen64plus-libretro-nx/blob/8623e490a8773fcb6c10f424cebbdb0ac44e88ea/libretro/libretro_core_options.h)

## License

[MIT](LICENSE). Copyright (c) 2026 Ryan Musante. RetroArch and its cores have their own licenses. This is an independent project, not affiliated with Apple or Libretro.
