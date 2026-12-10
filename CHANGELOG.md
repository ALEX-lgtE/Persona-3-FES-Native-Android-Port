# Changelog

## v0.1.1 — Early access (build 35)

**Status:** published in [GitHub Releases](../../releases/tag/v0.1.1) on December 10, 2026 (IST). APK size: 33.46 MiB.

### Changes
- Improved save/load state reliability and loading times; launcher save/load UI now matches the pause menu.
- Built-in 30, 45 and 60 FPS modes in System Settings, with corrected high-FPS game timing for the USA version.
- Improved FPS overlay accuracy.
- Added automatic Mali GPU detection and MaliSX2 driver import/download options for supported Vulkan devices.
- Existing users can update without uninstalling.

### Validation and limitations
- Short 60 FPS Tartarus gameplay test passed with the final V18 timing patch on Snapdragon 695 / Adreno 619; all nine added timing instructions verified in guest memory.
- Signed APK installation, V17-to-V18 archive migration and preservation of 13 existing save files verified.
- High FPS modes are USA-only; some scenes and UI animations may run faster. Use English voices for high FPS modes. Full-game regression and physical Mali testing remain pending.
- 30 FPS is recommended for low-end devices.

Corresponding source publication and firmware redistribution clearance remain outstanding. See [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md).

## v0.1.0 — Initial early access (development build 31)

**Status:** private testing baseline; public binary pending.

### Included
- Dedicated Persona-inspired Android launcher, pause menu and touch controls.
- Integrated ARM64 ARMSX2 PS2 execution core, ARMv8-A baseline, Vulkan and OpenGL.
- ISO import, graphics/audio/system settings, performance overlay, Inline/Threaded IOP options.
- USA-specific built-in patches, external PNACH import, HD texture and Japanese Undub import.
- Memory cards, save/load state controls, memory card backup/export/import/restore.

### Validation
- iQOO Z6 5G, Snapdragon 695, Adreno 619, Android 14: approximately 30 FPS in short normal gameplay tests; walking, stairs, dialogue and graphics reported working.
- Selected Inline and Threaded settings averaged 29.89 and 30.54 FPS respectively. Native thread-mode verification was inconclusive.
- Experimental 60 FPS activation failed; observed FPS remained 29–30.
- Older Android versions, Mali hardware and full-game stability remain untested.

### Limitations
See [KNOWN_ISSUES.md](KNOWN_ISSUES.md).

The public release must exclude proprietary firmware and original game files, and include corresponding source and license notices. See [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md).
