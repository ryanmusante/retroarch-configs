# Package revision 4 - 2026-12-06

Restored complete configuration distribution; configuration release remains v5.8.

- Restored all 14 original standalone configuration files at their original flat `config/` paths, byte-for-byte, including all source comments and formatting. Seven frontend overrides and seven core-option files; all 40 assignments unchanged.
- Revised README and 11-page PDF to use the included files for deployment, distinguish the archive layout from the required per-core device folders, and retain the appendices for reference and recovery.
- Retained the original license and full changelog. Omitted the stale `.gitkeep` placeholder; the companion global configuration remains separate.
- Verified source byte equality, appendix assignments, PDF page bounds, bookmarks, link targets, dual-renderer output and ZIP integrity. No physical tvOS test performed.

---

# Documentation revision 3 - 2026-12-06

Documentation-only refinement; configuration release remains v5.8.

- Expanded to 11 pages: separated source provenance from verification and recovery, added a vector override-precedence diagram, cross-links to core listings and a larger appendix code typeface.
- Added active configuration-directory verification, automatic override loading guidance, WebDAV port and a three-part acceptance test; clarified save-safe rollback and the zero-assignment FinalBurn Neo option file.
- Rechecked Libretro override, overlay and iOS/tvOS documentation. Added original ZIP SHA-256 to PDF and PDF SHA-256 to README.
- Preserved all 14 assignment listings, 40 values and original release history; license unchanged. The archive contains exactly four root files. No physical tvOS tests were performed.

---

# Documentation revision 2 - 2026-12-06

Documentation-only packaging update; configuration release remains v5.8.

- Expanded the PDF to 10 pages with three appendices containing all 14 source file listings and all 40 assignments in source order. No configuration values changed.
- Revised deployment instructions for a four-file documentation-only archive; documented the need to recreate standalone configuration files or use the original source archive.
- Added exact destination directories, backup and save-persistence guidance, PDF language and descriptive metadata, clickable contents and return navigation.
- Condensed README; retained the original five-release changelog and MIT license. Omitted standalone configs and the stale `.gitkeep` placeholder from the documentation package.
- Checked all appendix assignments against the original files, PDF navigation and page bounds; rendered all pages in MuPDF and Poppler. Physical tvOS testing was not performed.

Original source commit: `f0ac1d8008a6fc033502b2447bbac92d340fa80e`.

Original source ZIP SHA-256: `deb7e154fbda98bd9c9b0f3e7bd8f38864d1e8c940ca59059832a6cfb4e57d64`.

---

# 5.8 - 2026-10-29

  - v5.8: pin run_ahead_secondary_instance off in Beetle PCE Fast.cfg; cfg
    22 keys (8 drift-guards), opt 18.
  - config/.gitkeep: remove it from git; v5.5 and v5.7 recorded the removal
    but left the file tracked.
  - README.md: core table, guard count and override table carry the PCE
    guard; File roles lists saves, not input; badge 5.7 -> 5.8.
  - config/*.cfg: header and paired stamps v5.7 -> v5.8.
  - CHANGELOG.md: trim v5.3 per 5-release retention; keep v5.4-v5.8; put a
    v5.4 path in backticks, where GitHub hid a placeholder.


# 5.7 - 2026-09-28

  - v5.7: audit release. No key added, removed, or revalued; cfg 21,
    opt 18. Lockstep with companion retroarch-appletv4k v5.7.
  - config/Mupen64Plus-Next.cfg: video_frame_delay_auto now precedes
    video_threaded, the retroarch.cfg order; section marker follows.
    Values unchanged.
  - config/FinalBurn Neo.cfg, config/FinalBurn Neo.opt: header reads
    Neo Geo/Arcade like the other multi-system headers; key lines
    unchanged.
  - config/.gitkeep: deleted; config/ holds the 14 files.
  - README.md: Quick Start steps wrapped to the prose width. Badge 5.6 ->
    5.7.
  - Verified: 18 .opt keys and values against each core's
    libretro_core_options.h; Mupen labels RDP Plugin = Angrylion, CPU
    Core = Cached Interpreter; Overclocking values and defaults;
    extensions and firmware against libretro-core-info; all 14 files load
    through libretro-common config_file.c as the listed keys, and merged
    over retroarch.cfg 14 keys flip and 7 keep the inherited value, as
    the override table states; beetle-pce-fast-libretro#127 open,
    RetroArch #14201 closed.
  - config/*.cfg: header + paired stamps v5.6 -> v5.7; other bodies
    unchanged.
  - config/*.opt: 6 byte-identical to v5.6.
  - Companion v5.7: retroarch.cfg header + paired stamps, header target
    (tvOS 27, RetroArch v1.22.x); 74 keys unchanged; README Start
    Directory label, segacd/ File Extensions, hotkey bind labels,
    Troubleshooting links, security wording, App Store floor tvOS 11.
  - CHANGELOG.md: trim v5.2 per 5-release retention; retained entries are
    now v5.3-v5.7.


# 5.6 - 2026-09-26

  - v5.6: deep-scan release. No key added, removed, or revalued; cfg 21,
    opt 18. Lockstep with companion retroarch-appletv4k v5.6.
  - README.md: badge 5.5 -> 5.6; every claim re-verified, no content
    change.
  - Verified: supported extensions and firmware names of all 7 cores
    against libretro-core-info; Reset Core Options sits under Manage Core
    Options (menu_displaylist.c @v1.22.2); integer scaling 0 / 1 / 2 =
    Underscale / Overscale / Smart; all README links resolve;
    beetle-pce-fast-libretro#127 open.
  - config/*.cfg: header + paired stamps v5.5 -> v5.6; bodies unchanged.
  - config/*.opt: byte-identical to v5.5.
  - Companion v5.6: retroarch.cfg header + paired stamps; 74 keys
    unchanged; README foreground / VLAN server note, Tuning
    vrr_runloop_enable wording, cache-purge timing, tvOS controller
    limits, fbneo/neogeo.zip.
  - CHANGELOG.md: trim v5.1 per 5-release retention; retained entries are
    now v5.2-v5.6.


# 5.5 - 2026-09-26

  - v5.5: currency release against upstream core sources and tvOS 27. No
    key added, removed, or revalued; cfg 21, opt 18. Lockstep with
    companion retroarch-appletv4k v5.5.
  - README.md: intro target tvOS 26 -> 27; Quick Start step 3 shows the
    Mupen RDP Plugin value label Angrylion (as displayed, like Cached
    Interpreter); Core table Mupen row - GLideN64 and ParaLLEl-RDP force a
    GL / Vulkan driver in place of the companion's metal driver
    (driver_switch_enable, default on) and ParaLLEl-RSP needs JIT,
    replacing "inactive under metal"; Beetle row - the second-instance
    mode hangs loading CD images. Badge 5.4 -> 5.5.
  - config/Mupen64Plus-Next.opt: header note corrected likewise; key lines
    byte-identical.
  - config/.gitkeep: removed; config/ holds all 14 files.
  - Verified: all 18 .opt keys and values in each core's upstream
    libretro_core_options.h; 7 library_name strings match the directory
    names; tvos-arm64 Mupen build has HAVE_THR_AL, LLE and no DYNAREC
    (cached_interpreter default); HW-render driver forcing in
    video_driver.c @v1.22.2; beetle-pce-fast-libretro#127 open, RetroArch
    #14201 closed.
  - config/*.cfg: header + paired stamps v5.4 -> v5.5; bodies unchanged.
  - config/*.opt: other 6 byte-identical to v5.4.
  - Companion v5.5: retroarch.cfg header + paired stamps, target tvOS 27;
    74 keys unchanged; README lockout-recovery row, exact Online Updater
    labels, 8BitDo mode D, Guest-Dr-Venom dropped.
  - CHANGELOG.md: trim v5.0 per 5-release retention; retained entries are
    now v5.1-v5.5.


# 5.4 - 2026-09-05

  - v5.4: completeness release - additions only. No key added, removed, or
    revalued; cfg 21, opt 18. Lockstep with companion retroarch-appletv4k
    v5.4.
  - README.md: Quick Start step 3 checks the loaded .opt values (Mupen RDP
    Plugin = angrylion, CPU Core = Cached Interpreter); Cores intro links
    retroarch-appletv4k#systems for folders, extensions and BIOS names;
    Configuration notes per-core .opt loading relies on
    `global_core_options = "false"` (RetroArch default, unset globally);
    Per-Game Overrides gains the `config/<core>/<game>.opt` path and the
    removal entries (Remove Game Options, Remove Core Overrides, Reset Core
    Options). Badge 5.3 -> 5.4.
  - Verified: game-specific options path = `config/<library_name>/<content
    basename>.opt` (runloop.c @v1.22.2); DEFAULT_GLOBAL_CORE_OPTIONS false;
    menu labels and Mupen option labels against msg_hash_us.h and
    libretro_core_options.h.
  - config/*.cfg: header + paired stamps v5.3 -> v5.4; bodies unchanged.
  - config/*.opt: byte-identical to v5.3.
  - Companion v5.4: retroarch.cfg header + paired stamps only; 74 keys
    unchanged.
  - CHANGELOG.md: trim v4.6 per 5-release retention; retained entries are
    now v5.0-v5.4.
