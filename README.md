# Persona 3 FES — Android Port Project

**Standalone Android Application | ARM64 | Vulkan | Early Access v0.1.1**

> **Release status:** v0.1.1 (build 35) has been published in [GitHub Releases](../../releases/tag/v0.1.1). The APK is 33.46 MiB. This is an early-access build with known issues. Corresponding source code and firmware redistribution clearance are still pending; see the [release checklist](RELEASE_CHECKLIST.md) and [known issues](KNOWN_ISSUES.md).

[Latest release (v0.1.1)](../../releases/tag/v0.1.1) · [All releases](../../releases) · [Report a bug](../../issues/new/choose) · [Telegram community](https://t.me/+r3z5_S51igU4ZTA9)

## Mod Highlights

The current APK includes an integrated mod manager with the following game-specific options. The primary supported game is **Persona 3 FES (USA) — SLUS-21621 / CRC 94A82AAA**.

### Built-in patches (no separate patch download required)

| Exact patch name | What it does | Current status |
| --- | --- | --- |
| **Widescreen 16:9** | Widescreen gameplay presentation | Earlier activation verified; compatibility varies |
| **Mode 480p** | Progressive-scan display patch | Earlier activation verified |
| **Controllable Party Members** | Allows direct control of party members in combat | Included; full combat validation pending |
| **Built-in high FPS patch** | Selectable 30, 45 and 60 FPS modes in System Settings | USA only; 45/60 FPS tested, full-game timing validation pending |

### Supported importable mods (separate files required)

| Mod name | What it adds | Current status |
| --- | --- | --- |
| **[Persona 3 FES HD Overhaul Project v0.14](https://drive.google.com/file/d/1D9wem_C5RuPT75CdFrelxztKgFs-Qe-5/view?usp=drivesdk)** | High-resolution texture replacements (5,419 files in the tested package) | Visible texture improvement verified in earlier testing |
| **[Persona 3 FES Undub v1.2](https://drive.google.com/file/d/1A1c0WTVWRlUIPBpNuB65QiP74CED5Lz-/view?usp=drivesdk)** | Japanese voice audio, with English/Japanese switching in the launcher | Japanese voices and combined HD texture gameplay verified in earlier testing |

The APK includes the mod controls and built-in patches, not the large HD Overhaul or Undub payloads. The latter require separately prepared compatible import packages; arbitrary original archives are not directly supported. Mod combinations and save-state compatibility are not guaranteed. See [known issues](KNOWN_ISSUES.md). All credit belongs to the original mod authors.

## About the Project

Persona 3 FES Android Port is an unofficial, game-specific project designed to bring the classic PlayStation 2 experience to modern Android devices through a dedicated standalone application.

Unlike traditional general-purpose emulator applications, this project provides a custom Persona-inspired interface, dedicated game launcher, integrated mod manager, customizable touchscreen controls and game-specific performance settings.

The application uses an ARM64 Android frontend with an embedded PS2 execution core. No separately installed emulator is required. The original PS2 game remains emulated; this project is not a complete source-level or static recompilation of Persona 3 FES.

## Features

### Dedicated Android Experience

- Standalone APK with a Persona-inspired interface.
- Dedicated game launcher.
- Original custom pause menu.
- Landscape gameplay.
- Integrated graphics, audio and system settings.
- Offline single-player gameplay.
- ISO-only game setup in the current test build; no separate BIOS picker.
- Small APK without bundled game ISO.

### Performance and Graphics

- ARM64 execution core.
- ARMv8-A baseline compilation for broader CPU compatibility.
- Vulkan and OpenGL rendering options.
- Adjustable internal rendering resolution.
- Aspect ratio and texture filtering settings.
- Inline and Threaded IOP CPU execution modes.
- Game-specific CPU configuration for Snapdragon 695.
- Real-time performance overlay displaying FPS, emulation speed, CPU/GPU timing utilization and battery temperature.
- Built-in 30, 45 and 60 FPS options in System Settings (high FPS modes require the USA version).
- Improved FPS overlay accuracy.
- Automatic Mali GPU detection and MaliSX2 driver import/download options for supported devices using Vulkan.

### Custom Touch Controls

- Persona-inspired touchscreen controls.
- Customizable button positions and sizes.
- Adjustable opacity.
- Analog sensitivity and deadzone settings.
- Full-screen camera movement through touch input.
- Optional visible right analog stick.
- Multitouch support.

### Mod Support

- Integrated game-specific mod manager.
- Built-in patches and separate mod package import.
- See [Mod Highlights](#mod-highlights) for exact names and testing status.

### Save System

- Original PS2 in-game memory card saving.
- Two virtual PS2 memory card slots.
- Save states and load states with improved loading reliability and a consistent launcher/pause-menu interface.
- Memory card backup and export.
- Memory card import and restoration.
- Automatic backup protection before memory card replacement.

The backup and restoration system is still under development.

## Performance

The application has been tested on a mid-range Android device.

| Specification | Test Device             |
| ------------- | ----------------------- |
| Device        | iQOO Z6 5G              |
| Processor     | Qualcomm Snapdragon 695 |
| GPU           | Adreno 619              |
| RAM           | 6 GB                    |
| Android       | Android 14              |

### Recorded Performance

| Measurement                 | Inline IOP | Threaded IOP |
| --------------------------- | ---------: | -----------: |
| Average gameplay FPS        |      29.89 |        30.54 |
| Average emulation speed     |    100.14% |      100.28% |
| Reported EE CPU utilization |     48.92% |       54.94% |
| Reported GPU utilization    |     13.16% |       15.29% |
| Final application PSS       | 559.69 MiB |   554.67 MiB |

These results were recorded during short gameplay tests on build 31. The thread sampler did not independently verify the actual IOP execution modes; the column labels refer to the selected settings. CPU/GPU values are core-reported timing metrics, not whole-device utilization. Performance varies depending on the device, graphics settings, location and enabled mods.

Stable 30 FPS gameplay has been observed on Snapdragon 695. Sustained performance throughout the entire game has not yet been verified.

### High FPS mode validation

Earlier integrated V17 tests on the same Snapdragon 695 device (build 34, before v0.1.1) recorded the following presentation rates:

| Selected mode | FPS overlay average | Average emulation speed |
| --- | ---: | ---: |
| 30 FPS | 29.92 | 100.00% |
| 45 FPS | 44.90 | 100.00% |
| 60 FPS | 59.86 | 100.06% |

The 45 FPS mode caps presentation at 45 FPS while using the corrected high-FPS game timing; it is not a separate 45 Hz simulation mode. The overlay measures completed/accepted presentations, not guaranteed display scanout. The final v0.1.1 includes the V18 timing correction, verified in a short 60 FPS Tartarus gameplay test. These are device-specific results, not full-game benchmarks or guaranteed performance.

## Supported Game Versions

### Recommended Version

**Shin Megami Tensei: Persona 3 FES (USA)**

- Platform: PlayStation 2
- Serial: SLUS-21621
- CRC: 94A82AAA
- Original gameplay target: 30 FPS

The USA version is recommended for the best currently tested compatibility and mod support.

The European PAL version, SLES-55354, has also been tested, but mod support is more limited.

Other regional versions have not been fully validated.

## System Requirements

| Component       | Requirement                                    |
| --------------- | ---------------------------------------------- |
| Android         | Android 8.0 or newer, targeted                 |
| CPU             | 64-bit ARM processor                           |
| GPU             | Compatible Vulkan or OpenGL GPU                |
| Recommended RAM | 6 GB or more                                   |
| Storage         | Sufficient space for the ISO and optional mods |

### GPU Compatibility

- Qualcomm Adreno: Tested on Adreno 619.
- ARM Mali / Immortalis: automatic detection and optional MaliSX2 driver import/download under Graphics Settings → Vulkan on supported devices. System drivers remain available; physical Mali testing is pending.
- Other mobile GPUs: Not fully tested.

Older Android versions and older ARM64 processors have not been fully validated.

## Installation Guide

### Step 1 — Download the APK

The v0.1.1 APK is listed in the [latest release](../../releases/tag/v0.1.1). Existing users can update without uninstalling; back up important saves first. Public redistribution clearance and corresponding source publication remain pending.

### Step 2 — Install

Open the downloaded APK and allow installation from your selected file manager or browser when Android requests permission.

### Step 3 — Prepare Game Files

For the current APK (build 35), you only need your own legally obtained Persona 3 FES PS2 ISO. The app initializes its integrated PS2 firmware automatically; there is no separate BIOS selection or configuration step.

**Public release note:** ISO-only onboarding is the intended experience. Distribution of the integrated proprietary firmware requires appropriate permission. If that permission is unavailable, a lawful firmware setup method is required before further public distribution.

### Step 4 — Import the Game

Open the application, select Import ISO and choose your Persona 3 FES ISO file.

### Step 5 — Play

Select Play Game from the main launcher.

## Recommended Settings

For Snapdragon 695 and similar mid-range devices:

| Setting             | Recommended Value |
| ------------------- | ----------------- |
| Renderer            | Vulkan            |
| Internal Resolution | 1x initially      |
| Game Speed          | 100%              |
| Frame Limiter       | Enabled           |
| IOP Execution       | Inline            |
| Gameplay FPS        | 30 FPS initially  |
| HD Textures         | Optional          |

Increase the rendering resolution gradually if performance remains stable. On the USA version, try 45 or 60 FPS in System Settings if the device can maintain normal game speed. Restart the game to apply timing changes. Use English voices for high FPS modes; Japanese Undub compatibility with these modes is not verified.

If you experience graphics problems, try the OpenGL renderer or lower the internal resolution.

## Installing Mods

1. Obtain the compatible mod files from their original creators.
2. Open Mod Manager from the launcher.
3. Import the supported mod package.
4. Enable the desired mod.
5. Restart the game.

The current importer expects specifically prepared compatible packages for HD Overhaul and Japanese Undub. Arbitrary ZIP or 7z archives may not work.

## Known Issues

This is an early-access development release, not a fully finished port.

### High FPS modes

- Built-in 45/60 FPS modes currently support the USA version only.
- Some scenes and UI animations may appear faster; full-game timing and stability are not yet verified.
- 30 FPS is recommended for low-end devices or if timing or performance issues occur.
- Japanese Undub compatibility with high FPS modes is not verified; use English voices.

### Mods

- Some mods may fail to activate.
- Certain mod combinations may conflict.
- Most custom mod functionality targets the USA version.
- Changing mods may require restarting gameplay.

### Save States and Load States

- Save states may not restore correctly after changing mods or updating the execution core.
- Older save states may lack mod compatibility metadata.
- Save states created using different regional game versions are not interchangeable.
- Save state compatibility between different builds is not guaranteed.

Regular in-game memory card saves are recommended for important game progress.

### Backup and Restoration

- Memory card restoration is still being improved.
- Memory card backups do not contain launcher settings or save states.
- Full application backup and restoration is not implemented.
- Clearing application data or uninstalling the APK may remove game progress, imported mods and settings.

Always export important backups to storage outside the application's private directory.

### Device Compatibility

- Mali GPU hardware validation is pending.
- Older ARM64 processors require further testing.
- Android 8–12 runtime compatibility remains unverified.
- Performance may vary significantly across different processors and GPU drivers.
- Full-game stability testing is incomplete.

## Development Status

- [x] Dedicated Android launcher
- [x] Custom touchscreen controls
- [x] Vulkan rendering
- [x] ARM64 execution core
- [x] Normal 30 FPS gameplay tested
- [x] HD texture support
- [x] Japanese Undub support
- [x] Memory card saving and loading
- [x] Save/load state improvements (cross-build and mod compatibility still limited)
- [x] ARMv8-A compatibility build
- [x] Inline IOP performance option
- [ ] Reliable full backup and restoration
- [ ] Reliable mod-aware save state compatibility
- [x] Built-in 30/45/60 FPS selection and high FPS gameplay tested on Snapdragon 695
- [x] MaliSX2 driver selection/import/download UI
- [ ] Physical Mali GPU validation
- [ ] Full-game stability verification

## Community & Support

Join the Telegram community for development updates, announcements and discussion.

[Join Telegram](https://t.me/+r3z5_S51igU4ZTA9)

Report bugs through [GitHub Issues](../../issues). See [KNOWN_ISSUES.md](KNOWN_ISSUES.md) before reporting.

When reporting a bug, please include:

- Device model
- Processor and GPU
- Android version
- APK version and build number
- Game region
- Graphics settings
- Enabled mods
- Screenshots or relevant error logs

## Credits

This project builds upon the work of the open-source emulation and Persona modding communities.

- [ARMSX2](https://github.com/ARMSX2/ARMSX2)
- [Persona 3 FES HD Overhaul Project](https://gamebanana.com/wips/63624)
- [Persona 3 FES Undub](https://gamebanana.com/mods/292547)
- Original patch authors, mod developers and third-party library contributors.

## License

The modified GPL-covered code is subject to the applicable GNU General Public License v3 terms. Corresponding source code, build instructions and third-party license notices must accompany public binary distribution.

Third-party mods, assets and other copyrighted materials remain subject to their respective licenses and ownership.

## Disclaimer

This is an unofficial fan-made project.

Persona 3 FES and its associated characters, trademarks, artwork, music and other intellectual property belong to their respective owners, including ATLUS and SEGA.

This project is not affiliated with, endorsed by or sponsored by ATLUS, SEGA or Sony Interactive Entertainment.

The original game ISO is not included and must be obtained legally by the user. The current build uses integrated PS2 firmware; public distribution remains subject to firmware redistribution rights.

**Made for the Persona community.**
