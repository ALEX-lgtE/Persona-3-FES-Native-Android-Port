# Known issues — v0.1.0 early access

| Area | Status | Workaround / next step |
|---|---|---|
| Experimental 60 FPS | Activation failed in STEP 96; 29–30 FPS observed | Keep disabled |
| Save state / load state | Earlier tests succeeded, but mod/build compatibility and restoration are unreliable | Use original in-game memory card saves; keep backups outside app storage |
| Memory card restoration | Formatted and blank raw card import corrections implemented in build 31; full recovery validation incomplete | Retain original exported cards; do not clear app data |
| Full backup | Launcher preferences and save states are not included in raw memory card exports | Back up separately; full portable backup is not implemented |
| HD / Undub | Earlier tests succeeded; compatibility of all combinations is unverified | Import supported packages separately; restart after changes |
| External PNACH | Limited supported commands; conflicts possible | Disable incompatible patches |
| IOP optimization | Lower reported EE timing utilization in selected Inline mode, but actual thread modes not independently confirmed in latest test | Try either mode at normal game speed |
| Android 8–12 / older ARM64 | Build targets API 26 / ARMv8-A; runtime untested | Report device-specific issues |
| Mali | Existing renderer workarounds retained; physical testing pending | Try compatible system renderer; report results |

The project is a standalone Android frontend with an integrated PS2 emulation core, not a fully recompiled native game.

Report reproducible issues through [GitHub Issues](../../issues). Do not attach BIOS files, ISOs, signing keys, personal saves or unredacted private logs.
