# RetroArch core configurations for Apple TV 4K

**[Open the 15-page guide](retroarch-configs-v5.8.pdf)** · [Install one profile](#install-one-profile) · [Core profiles](#core-profiles) · [Recovery](#recovery) · [Changelog](CHANGELOG.md)

Profile v5.8 · Guide revised 16 December 2026

These seven profiles adjust graphics, timing, audio and saves on the third-generation Apple TV 4K. The companion [retroarch-appletv4k v5.8](https://github.com/ryanmusante/retroarch-appletv4k) supplies the optional global `retroarch.cfg` and setup guide.

**When using both projects,** back up the TV, install the companion’s global file, fully quit and relaunch RetroArch, then test Mesen. Skip `Mesen.opt` if keeping shared options. Keep the two project folders separate. If you keep your own global file, [check which settings the profiles inherit](#optional-global-configuration).

**[high]** The 14 files contain 22 frontend assignments (`.cfg`) across nine settings and 18 core options (`.opt`). Menu labels follow the English [RetroArch 1.22.2 source](#sources). The guide targets [tvOS 27](https://support.apple.com/en-us/150146).

**[medium]** Each profile requires its matching core. Check **Load Core** on the TV. The published code and local file checks cannot establish how a specific game will perform on your device. This review did not include a physical Apple TV.

[Run-ahead availability](#when-run-ahead-is-unavailable) · [Verify the files](#integrity)

> **Back up first.** tvOS can reclaim RetroArch’s cache, including saves and states, without warning. Keep a tested copy off the TV. Use only a trusted local network for file transfers.

## Two worked examples

| If you notice | Check first | PDF page |
| --- | --- | --- |
| A Mesen game has the expected scaling but sprite flicker returns. | [Trace the folder and game overrides](#mesen-example), then identify the one active options file. | 14 |
| A Sega CD game appears to have lost progress. | [Match the backup memory filenames](#sega-cd-save-filenames) to the original mode, region and cartridge size before saving. | 15 |

## Install one profile

Use a familiar NES game with native saves. Choose a title and content folder that have no custom overrides or options. [Verify the downloaded files](#integrity) before merging or uploading anything.

### Protect the current setup

1. **Connect privately.** Keep RetroArch in the foreground. On a computer, open the displayed browser address or use [WebDAV](https://docs.libretro.com/guides/install-ios/#tvos) at `http://<Apple-TV-address>:8080`. Keep these unencrypted services off the public internet.
2. **Protect open games.** Copy any needed `.state.auto` to the computer before closing. The companion enables automatic state saving, so closing can replace that file. Save progress in a spare in-game slot. If no safe slot is available, preserve the existing save off-device first. Choose **Quick Menu → Close Content** and wait for writes to finish.
3. **Check paths.** Confirm Mesen is installed. Under **Settings → Directory**, record **Configuration files**, **Save Files** and **Save States**. Here `<Config>` means the displayed **Configuration files** path.
4. **Back up.** Copy `retroarch.cfg`, any shared `retroarch-core-options.cfg`, core, folder and game settings, saves and states to a private folder. Preserve paths, verify the copies and record which destinations were absent. A personal configuration may include [credentials and tokens](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L1594-L1609).

### Choose the global settings

**Keeping your current global file?** Skip to [Transfer the Mesen files](#transfer-the-mesen-files).

**Installing the companion?** Record the [three loading switches](#set-the-loading-switches) first. The companion omits all three keys. The [1.22.2 defaults](https://github.com/libretro/RetroArch/blob/v1.22.2/config.def.h#L910-L914) enable overrides and game-specific options and disable shared mode. If you use a custom `core_options_path`, preserve the [shared file at that path](https://github.com/libretro/RetroArch/blob/v1.22.2/runloop.c#L1206-L1236).

Copy Favorites and History first. The supplied global profile limits each list to ten entries and disables cloud sync. Turn off **Settings → Configuration → Save Configuration on Quit** so the running session cannot overwrite the upload. Follow the [global installation steps](https://github.com/ryanmusante/retroarch-appletv4k#install) to upload `retroarch.cfg`. Download it again and compare it byte for byte. Fully quit and relaunch before using **Save Current Configuration**. Check XMB, Gray Dark, **L3 + R3** and the three directory paths. Back up any newly selected destinations. Restore the switches you intend to keep and save the configuration with content closed before opening any game.

### Transfer the Mesen files

**If you use shared core options,** decide whether to switch before uploading. [Use Global Core Options File](https://github.com/libretro/RetroArch/blob/v1.22.2/intl/msg_hash_us.h#L4828-L4834) affects every core. Turning it off can activate existing per-core files for other systems. To keep shared options, confirm the switch is on, transfer and compare only `Mesen.cfg`, and skip the `Mesen.opt` checks below. Game and folder options can still take priority when enabled.

With content closed, create the named core folder if needed. The project’s `config/` holds all seven pairs side by side. Check the destinations for the files you selected before transferring anything.

| File in the project | Destination on Apple TV |
| --- | --- |
| `config/Mesen.cfg` | `<Config>/Mesen/Mesen.cfg` |
| `config/Mesen.opt` | `<Config>/Mesen/Mesen.opt` |

If a destination exists, merge the desired settings into a working copy, one line per key. Keep unrelated values and any preferences you want from shared options. Transfer each file separately.

> **Check the exact remote name.** The [browser uploader](https://github.com/libretro/RetroArch/blob/v1.22.2/pkg/apple/WebServer/GCDWebUploader/GCDWebUploader.m#L206-L221) can create `Mesen (1).opt` beside the original. RetroArch still looks for `Mesen.opt` in per-core mode. After backing up, use [WebDAV](https://github.com/libretro/RetroArch/blob/v1.22.2/pkg/apple/WebServer/GCDWebDAVServer/GCDWebDAVServer.m#L213-L252) to replace the intended file. Download each file you transferred from its exact destination and [compare the copies](#compare-before-launch) before opening a game.

For **FinalBurn Neo**, install only the `.cfg`. Keep any existing options file. The supplied `FinalBurn Neo.opt` contains only a comment. Its presence can prevent [initialization from shared options](https://github.com/libretro/RetroArch/blob/v1.22.2/runloop.c#L1195-L1236).

### Set the loading switches

Under **Settings → Configuration**, record the previous values before applying this trial. The table assumes the **full pair**. If you kept shared options and installed only `Mesen.cfg`, enable the first switch and leave the other two unchanged. If the switches are hidden, enable **Settings → User Interface → Show Advanced Settings**.

| Configuration switch | Trial value | Why it matters |
| --- | --- | --- |
| Load Override Files Automatically | On | Applies the frontend override when content opens. |
| Use Global Core Options File | Off | Uses a per-core base options file. |
| Load Content-Specific Core Options Automatically | On | Enables game and folder lookup and exposes **Manage Core Options** at the top level in 1.22.2. |

The companion disables saving on exit. To retain intentional global changes, use **Main Menu → Configuration File → Save Current Configuration** with content closed and the intended global file active.

### Compare before launch

Download the files you transferred from the TV into a new, empty folder. This example uses `~/Downloads/ra-readback/`. An older download with the same name can give a misleading match. Run the check from the project folder. If you merged settings, first confirm that the working copies contain the intended assignments. Compare against the exact copies you uploaded. The following examples use fish and `cmp` from GNU Diffutils on Linux.

```fish
cmp config/Mesen.cfg ~/Downloads/ra-readback/Mesen.cfg
and cmp config/Mesen.opt ~/Downloads/ra-readback/Mesen.opt
and echo 'Both Mesen files match'
```

For the full pair, stop if the confirmation is missing. For `Mesen.cfg` alone, run just the first line, then `echo $status`. Only a result of `0` confirms a match. If a check fails, verify filenames, paths and transfer completion before launching. After a game closes, RetroArch may rewrite the options file. Check effective values in the menu after use.

**Nintendo 64 example (page 12).** For a separate trial with Mupen64Plus-Next, download both files from `<Config>/Mupen64Plus-Next/`. Start with a fresh local comparison folder. Use the same checks as for Mesen.

```fish
cmp config/Mupen64Plus-Next.cfg ~/Downloads/ra-readback/Mupen64Plus-Next.cfg
and cmp config/Mupen64Plus-Next.opt ~/Downloads/ra-readback/Mupen64Plus-Next.opt
and echo "Both files match."
```

Look for `Both files match.` If the message is missing, recheck the transfer before opening the game. If you kept shared options, compare only the `.cfg` as above.

### Verify on Apple TV

Load the test game with Mesen. Page 8 covers the full pair. If you kept shared options, skip the `Mesen.opt` check and leave content-specific loading as it was.

| Check | Expected result |
| --- | --- |
| **Quick Menu → Overrides → Active Override File** | `Mesen.cfg`. A more specific override may appear if the test folder or game has its own file. |
| **Quick Menu → Core Options → Manage Core Options → Active Options File** | `Mesen.opt`. In **Core Options**, **Remove sprite limit** is enabled and **Reduce popping on DMC channel** is disabled. If the management menu is missing, recheck the third switch above and return to the top level with content loaded. |
| **Quick Menu → Latency → Run-Ahead** | With the companion, expect **Single Instance Mode** and two frames. This shows the requested mode. [Check support](#when-run-ahead-is-unavailable) and test offline. Turn off **Hide Run-Ahead Warnings** while the mode is active. Restore the warning setting before disabling the mode. |
| Native save | Save to a spare in-game slot and use **Close Content**. Temporarily turn off **Settings → Saving → Auto Load State** if enabled. Start the same game and core [without resuming a state](#test-a-native-save), then load the slot from the title screen. Restore the previous setting. |

Check a familiar scene for cropped edges, skipped animation and audio crackle. Use the frame-advance test on page 7 to assess the game’s internal delay. Record the game, core build and results before installing another profile.

## Core profiles

Use the exact core name, including case and spaces. Transfer `config/<core>.cfg` to `<Config>/<core>/`. Add `config/<core>.opt` to that folder only if you use per-core options and the file contains settings. If you keep shared options, transfer only the `.cfg` for each core. Always skip the comment-only `FinalBurn Neo.opt`.

The standard FinalBurn Neo core uses the name below. Subset and debug builds can report different names. Pages 10–12 reproduce all 40 assignments in file order.

| Core name | Primary systems in this guide | Frontend assignments | Core-option assignments | PDF page |
| --- | --- | ---: | ---: | ---: |
| Beetle PCE Fast | PC Engine, TurboGrafx-16 and CD | 3 | 2 | p. 10 |
| FinalBurn Neo | Neo Geo and arcade, including CPS-1/2/3 | 3 | 0 | p. 10 |
| Genesis Plus GX | Genesis / Mega Drive, Sega CD, Master System | 2 | 3 | p. 10 |
| Mesen | NES and Famicom | 2 | 2 | p. 11 |
| mGBA | Game Boy, Game Boy Color and Game Boy Advance | 2 | 1 | p. 11 |
| Snes9x | Super NES and Super Famicom | 2 | 1 | p. 11 |
| Mupen64Plus-Next | Nintendo 64 | 8 | 9 | p. 12 |
| **Total** | **7 pairs** | **22** | **18** | pp. 10–12 |

### When run-ahead is unavailable

RetroArch 1.22.2 normally [checks for deterministic save states](https://github.com/libretro/RetroArch/blob/v1.22.2/core_info.c#L2863-L2877) before showing the [run-ahead controls](https://github.com/libretro/RetroArch/blob/v1.22.2/menu/menu_displaylist.c#L10663-L10714). The [Libretro metadata](https://github.com/libretro/libretro-core-info/tree/949b1ff9db5ff6790e78c874c6a16dbe5cf3bb21) lists deterministic support for the six 2D cores. [Mupen64Plus-Next](https://github.com/libretro/libretro-core-info/blob/949b1ff9db5ff6790e78c874c6a16dbe5cf3bb21/mupen64plus_next_libretro.info#L21-L22) lists serialized states. Seeing **Run-Ahead Unavailable** with Nintendo 64 is consistent with that distinction. Keep run-ahead off for this profile.

Check **Main Menu → Information → Core Information** on your installed build. Enable [**Settings → User Interface → Show Advanced Settings**](https://github.com/libretro/RetroArch/blob/v1.22.2/menu/menu_setting.c#L16533-L16570). In 1.22.2, the [warning switch](https://github.com/libretro/RetroArch/blob/v1.22.2/menu/menu_displaylist.c#L10663-L10694) appears only after you select a run-ahead or preemptive frames mode. For a supported 2D core, compare a familiar scene with run-ahead off before accepting the two frames inherited from the companion. Page 7 explains [Libretro’s frame-advance test](https://docs.libretro.com/guides/runahead/). If the first movement appears after one advance, leave run-ahead off.

## How settings interact

**Beetle PCE Fast.** The [media guide](https://docs.libretro.com/library/beetle_pce_fast/) uses shorter names for CD speed and sprite limits. Keep the keys on page 10. The [core’s option definitions](https://github.com/libretro/beetle-pce-fast-libretro/blob/2e08e70fdb558ad865b738d48ffab5b03c4716e7/libretro_core_options.h#L588-L634) use `pce_fast_cdspeed` (default 1×) and [`pce_fast_nospritelimit`](https://github.com/libretro/beetle-pce-fast-libretro/blob/2e08e70fdb558ad865b738d48ffab5b03c4716e7/libretro_core_options.h#L764-L776) (default disabled). This profile requests 2× and removes the limit. It leaves CD image caching unset.

- **Frontend overrides.** RetroArch starts with the global configuration and applies core, content-folder and game overrides in that order. Later files replace only matching keys. The active filename alone cannot identify every contributing file. Keep frontend keys in `.cfg` and core options in `.opt`. Controller remaps and shader presets use separate save actions.
- **One options file.** With the trial switches above, RetroArch checks for a game `.opt`, then a folder `.opt`, then the core `.opt`. A short game file can drop other choices because missing keys normally use core defaults. Turning off content-specific loading bypasses game and folder files. A missing core file can be initialized from shared options.
- **Avoid name collisions.** Core, folder and game settings share one directory per core. Under Mesen, `Original/Example.nes`, `Patched/Example.nes` and a content directory named `Example` can all resolve to [`Example.cfg`](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L4612-L4635) and [`Example.opt`](https://github.com/libretro/RetroArch/blob/v1.22.2/runloop.c#L1083-L1180). Check which games use a file before editing or removing it. Give new test copies distinct filenames before first launch. Preserve existing save names and paths.
- **One-game scaling.** Close content and back up the existing game override. For `Example.nes`, create or edit `<Config>/Mesen/Example.cfg` with `video_scale_integer_scaling = "0"`. With integer scaling enabled, reload and check **Settings → Video → Scaling → Integer Scale Scaling → Underscale**. Saving overrides from the menu can omit a value that matches the global setting. Retain the explicit line in a backup.
- **One-game options.** Back up the settings first. With the intended values active, use **Quick Menu → Core Options → Manage Core Options → Save Game Options** for a new exception. Confirm `Example.opt`, then change the desired value. Edit existing game options in the menu. Close content before editing files externally to avoid overwriting changes on close.

<a id="mesen-example"></a>

### Trace a Mesen settings conflict

Consider `Library/Example.nes` with integer scaling enabled and the [trial switches](#set-the-loading-switches). The three files below are in `<Config>/Mesen/`.

| Frontend file | What it changes | Result so far |
| --- | --- | --- |
| `Mesen.cfg` | Requests Overscale and enables run-ahead. | Overscale, run-ahead on |
| `Library.cfg` | Disables run-ahead. | Overscale, run-ahead off |
| `Example.cfg` | Chooses Underscale. | Underscale, run-ahead off |

Now check **Active Options File**. If `Example.opt` contains only the DMC reduction setting, **Remove sprite limit** returns to [Mesen’s disabled default](https://github.com/libretro/Mesen/blob/db07fcfce64cb09e95b4c61bff39d94c457eeddb/Libretro/libretro_core_options.h#L212-L224). Back up the file and set both preferences in that game’s options. A second game in `Library` without its own files should still use Overscale with run-ahead off.

### Optional global configuration

The [Apple TV guide](https://github.com/ryanmusante/retroarch-appletv4k) covers global setup, supported media and firmware. Its v5.8 baseline enables Metal and integer scaling. Run-ahead starts off with two frames specified, secondary instance off, preemptive frames off and warnings hidden. Page 6 lists all nine distinct frontend keys.

| Effect on the 22 frontend assignments | Count | Detail |
| --- | ---: | --- |
| Change an explicit global value | 8 | Six 2D profiles request run-ahead. Nintendo 64 disables automatic frame delay and changes the periodic SaveRAM interval from 300 seconds to 0. |
| Add a key absent from the global file | 6 | Each 2D profile adds `video_scale_integer_scaling = "1"` for overscale. RetroArch 1.22.2 [defaults to 0](https://github.com/libretro/RetroArch/blob/v1.22.2/config.def.h#L532) for underscale. |
| Repeat a global value | 8 | Nintendo 64 repeats six values. Beetle PCE Fast keeps the second instance off. FinalBurn Neo keeps rewind off. |

With that default, **14 assignments change a value** and eight repeat it. Custom setups can differ. The 18 emulator options use a separate store.

## Recovery

### Test a native save

1. With content closed, record **Auto Load State** and switch it off. Start the original file through **Load Content**. A [playlist entry can request a state separately](https://github.com/libretro/RetroArch/blob/v1.22.2/runloop.c#L4310-L4367).
2. If a scene resumes, check `savestate_auto_load` in the global file and active overrides. [Loading overrides rereads the saved configuration](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L4727-L4740). A temporary menu change can revert.
3. If needed, preserve the game’s states off-device. With content closed, move only that game’s states out of the active folder temporarily. Leave the native save in place. Start again and load the slot from the game’s own menu.
4. After the test, close content. Keep any new automatic state separately before restoring older files and the prior Auto Load State preference.

### Common problems

| Symptom | First action |
| --- | --- |
| Unexpected file or settings | Check the exact active directory and filename, hidden `.txt` suffixes, nested folders, loading switches and game or folder exceptions. |
| PC Engine CD fails to start | Confirm the selected CD BIOS, usually `syscard3.pce`, and referenced tracks. Test 1× CD speed and disabled run-ahead separately. |
| FinalBurn Neo reports missing data | Match the archive to the installed core’s DAT. A split clone needs its parent. For Neo Geo, check `<System/BIOS>/fbneo/neogeo.zip`. |
| Sega CD saves appear missing | Preserve old and current files. Check the [BRAM mode and cart size](#sega-cd-save-filenames) before writing a new save. |
| Nintendo 64 title needs a Controller Pak | The profile uses rumble on all ports. Set the relevant player to **memory** in the game options, then reload the game. Save to a spare slot, close content and [test the Pak save](#test-a-native-save) from the game’s own menu. Check Cached Interpreter, Angrylion and CXD4. The periodic SaveRAM interval is 0, so close content normally and copy important progress off the TV. |

For one new game exception, the **Remove Game Overrides** or **Remove Game Options** menu action deletes the associated file. Back up first. To restore an older custom file, close content before copying it back. **Reset Core Options** loads core defaults and cannot recover a custom file.

To roll back one core, copy any needed automatic state before closing content. After closing, keep a separate copy of the latest saves and settings. Move only newly installed files out of the active folder. Restore pre-install copies of merged or replaced files, then restore global switches you changed. Keep newer progress and unrelated settings. After a cache purge, recover missing files from your external backup and repeat the save test on page 8.

### Sega CD save filenames

Genesis Plus GX uses [different filenames](https://github.com/libretro/Genesis-Plus-GX/blob/51348f65738b0c75f4b8b4488fbc67645e3769af/libretro/libretro.c#L1380-L1497) for shared and per-game memory. Both BRAM options in this profile request **Per-Game**. Cartridge size is unspecified. The first two examples use a US disc named `Example.cue` and the [default 4 Mbit cartridge](https://github.com/libretro/Genesis-Plus-GX/blob/51348f65738b0c75f4b8b4488fbc67645e3769af/libretro/libretro_core_options.h#L165-L211).

| Memory | Shared file | Per-game file |
| --- | --- | --- |
| Internal system BRAM | `scd_U.brm` for Per-BIOS | `Example.brm` |
| 4 Mbit backup cartridge | `4Mbit_cart.brm` for Per-Cart | `Example_4Mbit_cart.brm` |
| 2 Mbit backup cartridge | `2Mbit_cart.brm` for Per-Cart | `Example_2Mbit_cart.brm` |

Shared system memory uses `scd_E.brm` for Europe and `scd_J.brm` for Japan. Cartridge names follow size. A shared file can hold progress from multiple games.

**When to copy the files.** Genesis Plus GX [checks for changed, formatted BRAM](https://github.com/libretro/Genesis-Plus-GX/blob/51348f65738b0c75f4b8b4488fbc67645e3769af/libretro/libretro.c#L1135-L1183) when [unloading the game](https://github.com/libretro/Genesis-Plus-GX/blob/51348f65738b0c75f4b8b4488fbc67645e3769af/libretro/libretro.c#L3702-L3743). The companion’s 300-second SaveRAM timer cannot confirm a `.brm` write. If the game is open, preserve any needed automatic state and existing `.brm` files first. Use **Close Content**, wait for writes to finish and back up the whole save folder separately.

Restore the previous BRAM modes and cartridge size, then restart the core. Open the original launch file through **Load Content** and [test the native save](#test-a-native-save) before writing anything new.

## Integrity

The project contains **18 files**. The PDF, README, changelog and license sit beside `config/`, which contains seven `.cfg` and seven `.opt` files. Before extracting a ZIP, replace `archive.zip` with the actual download name.

```fish
unzip -t "archive.zip"
```

A successful archive test checks stored CRCs. From the folder containing this README, use fish and GNU Coreutils on Linux to verify the 14 shipped profile files and the PDF before merging settings. Expect 15 successful checks. Stop if a file fails or if the list is incomplete. These hashes detect differences from the supplied list. They cannot establish the origin of an archive.

```fish
set -l checks (string match --regex '^[0-9a-f]{64}  .+$' < README.md)
test (count $checks) -eq 15
and printf '%s\n' $checks | sha256sum --check --strict -
```

<details>
<summary>SHA-256 for the 14 profile files and revised guide</summary>

```text
b5ed55a59f0104f55f742b9f041a83f05225af485ff3f79f6b21d671dbd1da6a  config/Beetle PCE Fast.cfg
b203cebd5ae41283b011688fbc9d1df861da38f429175b80c1089f6f981f24b7  config/Beetle PCE Fast.opt
f5d9b6a830a930895657212ea1f4be610cea9dd723da98f7b947ed116bcf7184  config/FinalBurn Neo.cfg
2fe36676892e4d52d383308e90b4d95dcbd664199a86cc378099aeec26244fb7  config/FinalBurn Neo.opt
fed551610729ac217e84f453b0dfb7c9af96bb415611ad591301f96de541a548  config/Genesis Plus GX.cfg
62d5fc8956c8697e6bd053e2bf87e48271bba25a1384a7fb4b9118829dde1203  config/Genesis Plus GX.opt
d575bb86fb1fe25741950cf9f2a83a7db84813d5d6d0a933c603507f002a013e  config/Mesen.cfg
9d16644bd48ad643c5aacf064532a5728c3b1cdddaa0ee7ad7616f18262fdd83  config/Mesen.opt
a2326f4fb647af41a192dd6738cb4d123280e47223f95aa3adaed3e3c940b877  config/Mupen64Plus-Next.cfg
f425b8090c2e3e129bf66f9ca22077073716e86acb9c292ff0423b22556bd986  config/Mupen64Plus-Next.opt
6b32ba5de09969a52da858e2952e802634e0ad52e80c4a1047af4bcb10051c73  config/Snes9x.cfg
0a934d9165002ec9cb24abacc53b1a2ed78b4cf90843ea91845e8621c95bb126  config/Snes9x.opt
2d44814d370e1c5ff9f241317dbb3f71e462d7aecc07c2dde97c6fb3ffb4b3ef  config/mGBA.cfg
88bd42359c00646b76082da8a1e82e6b46bb38440ce2aa40891c8ae385feffce  config/mGBA.opt
ad701debc6ce33ad8e9b1f1ec4e676d654a8d2deca7c91b3e19601644882f9c2  retroarch-configs-v5.8.pdf
```

</details>

All 14 configuration files match [the audited Git snapshot](https://github.com/ryanmusante/retroarch-configs/tree/fe7435986755a6187afca264f6d896368aa5f636/config) byte for byte. All 40 assignments match the [original v5.8 configuration snapshot](https://github.com/ryanmusante/retroarch-configs/tree/f0ac1d8008a6fc033502b2447bbac92d340fa80e/config) in source order. Three option files received comment edits. The [changelog](CHANGELOG.md) distinguishes historical archive hashes from these file checks.

## Sources

These code links pin the versions used for this guide. The Libretro guides and Apple listing can change. The 1.22.2 code documents menu conditions and file selection. The run-ahead guide dates to 2020. Use it for the frame-count method and the pinned code for runtime behavior.

| Subject | Primary references |
| --- | --- |
| Apple TV transfer and cache | [Apple TV app listing](https://apps.apple.com/us/app/retroarch/id6499539433?platform=tv) · [tvOS transfer, cache and JIT](https://docs.libretro.com/guides/install-ios/#tvos) |
| Global setup and project files | [Companion v5.8 global file](https://github.com/ryanmusante/retroarch-appletv4k/blob/73b0b231ef6ec2d3ee5059d01d77e2ccd9c7beb2/retroarch.cfg) · [Configuration project](https://github.com/ryanmusante/retroarch-configs) |
| File scope, configuration and menus | [Overrides and file precedence](https://docs.libretro.com/guides/overrides/) · [Core-option lookup in 1.22.2](https://github.com/libretro/RetroArch/blob/v1.22.2/runloop.c#L1083-L1240) · [Frontend keys and override loading](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c) · [RetroArch 1.22.2 defaults](https://github.com/libretro/RetroArch/blob/v1.22.2/config.def.h) · [English menu labels in 1.22.2](https://github.com/libretro/RetroArch/blob/v1.22.2/intl/msg_hash_us.h) |
| Menu checks | [Manage Core Options visibility](https://github.com/libretro/RetroArch/blob/v1.22.2/menu/menu_displaylist.c#L14196-L14209) · [Active options with content loaded](https://github.com/libretro/RetroArch/blob/v1.22.2/menu/menu_displaylist.c#L1442-L1468) · [Active override filename](https://github.com/libretro/RetroArch/blob/v1.22.2/menu/cbs/menu_cbs_get_value.c#L160-L175) |
| File names and writing | [Core, folder and game paths](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L4612-L4724) · [Override writer](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L5766-L5847) · [Create game options](https://github.com/libretro/RetroArch/blob/v1.22.2/runloop.c#L4978-L5033) |
| Run-ahead checks | [Menu conditions](https://github.com/libretro/RetroArch/blob/v1.22.2/menu/menu_displaylist.c#L10663-L10694) · [Runtime conditions](https://github.com/libretro/RetroArch/blob/v1.22.2/runloop.c#L7381-L7405) · [Save-state failure handling](https://github.com/libretro/RetroArch/blob/v1.22.2/runahead.c#L1153-L1176) |
| Latency and shaders | [Run-ahead and frame advance](https://docs.libretro.com/guides/runahead/) · [Shader presets and scope](https://docs.libretro.com/guides/shaders/) · [Slang and supported video drivers](https://docs.libretro.com/shader/introduction/) |
| PC Engine | [Beetle PCE Fast](https://github.com/libretro/beetle-pce-fast-libretro/blob/2e08e70fdb558ad865b738d48ffab5b03c4716e7/libretro_core_options.h) · [PC Engine CD firmware and media](https://docs.libretro.com/library/beetle_pce_fast/) |
| Arcade and Neo Geo | [FinalBurn Neo](https://github.com/libretro/FBNeo/blob/74126b8545b2ac860b42d50f970828dca43e6444/src/burner/libretro/README.md) · [Arcade sets, parents and BIOS](https://docs.libretro.com/library/fbneo/) |
| Sega | [Genesis Plus GX](https://github.com/libretro/Genesis-Plus-GX/blob/51348f65738b0c75f4b8b4488fbc67645e3769af/libretro/libretro_core_options.h) |
| NES | [Mesen](https://github.com/libretro/Mesen/blob/db07fcfce64cb09e95b4c61bff39d94c457eeddb/Libretro/libretro_core_options.h) |
| Game Boy and Advance | [mGBA](https://github.com/libretro/mgba/blob/1cf9aba08f86ce07e855cb255bfc254c56e24cd8/src/platform/libretro/libretro_core_options.h) · [mGBA color-model selection](https://github.com/libretro/mgba/blob/1cf9aba08f86ce07e855cb255bfc254c56e24cd8/src/platform/libretro/libretro.c#L375-L448) |
| Super NES | [Snes9x](https://github.com/libretro/snes9x/blob/f79edacc82d318420d463403b02bd7f4c2582566/libretro/libretro_core_options.h) |
| Nintendo 64 | [Mupen64Plus-Next](https://github.com/libretro/mupen64plus-libretro-nx/blob/8623e490a8773fcb6c10f424cebbdb0ac44e88ea/libretro/libretro_core_options.h) · [Default option prefix](https://github.com/libretro/mupen64plus-libretro-nx/blob/8623e490a8773fcb6c10f424cebbdb0ac44e88ea/custom/mupen64plus-next_common.h#L169-L172) · [tvOS core build](https://github.com/libretro/mupen64plus-libretro-nx/blob/8623e490a8773fcb6c10f424cebbdb0ac44e88ea/Makefile#L480-L501) · [Angrylion frame handling](https://github.com/libretro/mupen64plus-libretro-nx/blob/8623e490a8773fcb6c10f424cebbdb0ac44e88ea/libretro/libretro.c#L1484-L1491) · [Apple JIT fallback](https://github.com/libretro/mupen64plus-libretro-nx/blob/8623e490a8773fcb6c10f424cebbdb0ac44e88ea/libretro/libretro.c#L996-L1016) |

MIT © 2026 Ryan Musante. [License](LICENSE)
