# Changelog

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
