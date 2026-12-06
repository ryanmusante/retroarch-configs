# retroarch-configs

[![version](https://img.shields.io/badge/version-5.8-blue.svg)](CHANGELOG.md)

Per-core RetroArch overrides (`.cfg`) and core options (`.opt`) for Apple TV 4K (3rd generation), tvOS 27 and RetroArch 1.22.x. Companion to [retroarch-appletv4k](https://github.com/ryanmusante/retroarch-appletv4k), which supplies the global configuration and setup guide.

## Package contents

Open [RetroArch Core Configurations v5.8](retroarch-configs-v5.8.pdf) for deployment, core profiles, override keys, per-game tuning, verification, recovery and troubleshooting. All 14 original configuration files (seven `.cfg` and seven `.opt`) are included in `config/`, with original comments, formatting and values intact. Appendices A–C (pages 8–10) reproduce all 40 assignments for reference and manual recovery.

The archive retains the original repository layout: four root documentation files and 14 configuration files in `config/`. The flat source layout is **not** the device layout. On Apple TV, place each pair under a directory named exactly after its core, for example:

```text
config/Mesen/
├── Mesen.cfg
└── Mesen.opt
```

The companion global `retroarch.cfg` is a separate project and is not included here.

## Quick start

1. Back up existing overrides, core options and game saves outside the purgeable tvOS cache.
2. Extract the ZIP and use the supplied files in `config/`. Keep exact names, case and file extensions. Use the PDF appendix only if manual recovery is needed.
3. Close loaded content and check Settings → Directory → Config. With RetroArch running, use the displayed web URL or WebDAV (port 8080) to upload each pair into `config/<core_name>/` under the configured root.
4. Ensure automatic override loading is enabled; load content; check Quick Menu → Overrides → Active Override File and Quick Menu → Core Options. For Mupen64Plus-Next, verify Angrylion and Cached Interpreter. Close content normally, reopen and verify save persistence. See page 7 for recovery and page 11 for source provenance.

## Core coverage

| Core | Tier | `.cfg` | `.opt` |
|---|---:|---:|---:|
| Beetle PCE Fast | 1 | 3 | 2 |
| FinalBurn Neo | 1 | 3 | 0 |
| Genesis Plus GX | 1 | 2 | 3 |
| Mesen | 1 | 2 | 2 |
| mGBA | 1 | 2 | 1 |
| Snes9x | 1 | 2 | 1 |
| Mupen64Plus-Next | 2 | 8 | 9 |
| **Total** | | **22** | **18** |

Tier 1 targets full speed with shaders; Tier 2 targets full speed in most titles. These are project targets, not independent device benchmarks. See the [companion systems list](https://github.com/ryanmusante/retroarch-appletv4k#systems) for ROM folders, extensions and BIOS names, and the [shader guide](https://github.com/ryanmusante/retroarch-appletv4k#shaders).

## Versioning and license

Configuration release v5.8 (2026-10-29); package revision 4 (2026-12-06). The original five-release history and documentation changes are in [CHANGELOG.md](CHANGELOG.md). The configuration version remains synchronized with the companion (`vMAJOR.MINOR`).

PDF SHA-256: `580504577b9bce950d6416cc61135fcbebdda9b27ba5b07a3a43d8bd5fbd27fa`.

MIT © 2026 Ryan Musante. See [LICENSE](LICENSE).
