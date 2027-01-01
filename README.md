# FMooPiverse

FMooPiverse by **FMooP** is a performance instrument for Akai Force and MPC One Gen2. Pair ÜBEL&GEMEIN or WAHN&SINN with MewdyFX or CreaturesX8, then play one of 89 factory programs or shape it with eight context-sensitive Q-Links.

[Download B1038](https://github.com/Fmoop/FMooPiverse/releases/download/v1.0.1038/FMooPiverse-1.0.1038-mpc-sdk.zip) · [Release notes](https://github.com/Fmoop/FMooPiverse/releases/tag/v1.0.1038) · [Open MPC Catalog](https://open-mpc.github.io/p/fmoopiverse.html)

**Hardware validation is pending for B1038.** Firmware 3.11.0 is the test target on both devices. For live use, stay with the [last hardware-confirmed build, B1035](https://github.com/Fmoop/FMooPiverse/releases/tag/v1.0.1035), until you have checked your projects on the new build.

![B1038 MAIN with the ÜBEL&GEMEIN macro controls and MewdyFX](fmoopiverse.png)

## Install 1.0.1038

1. Back up your projects and the old plugin folder. Remove older copies from all scanned locations. Do not merge folders.
2. Extract the release asset ending in `-mpc-sdk.zip`, not GitHub's source archives. Copy the complete `FMooP - VST - FMooPiverse` folder to `VST2 Plugins` at the root of an SD card or USB drive. Check for `VST2 Plugins/FMooP - VST - FMooPiverse/plugin.json`.
3. Enable External Plugin Support under Preferences > Enhancements (Beta). Reconnect the drive and restart if needed. The catalog requires MPC OS 3.10.1 or later.
4. Start with low monitoring volume and an empty project. Load FMooPiverse under External Plugins. Set Q-Links to SCREEN and use Q-CTRL on MAIN to switch between synth and effects.

To roll back, close the project, power down and replace the entire plugin folder with your backup. Reopen a copy of the original project.

## Changes since B1035

MAIN now mirrors the selected synth: two rows of encoders for ÜBEL&GEMEIN B1038 or eight faders and a waveform display for WAHN&SINN B1015. Tap SYNTH for the full editor. The hardware-only package includes ARM32 and ARM64, with no MPC Desktop build. It shares identical graphics and removes unused controls.

**Program change 32 (zero-based)** now selects Floating Fifth. A complete saved Soft Pulse state retains its stored sound settings. Check any sequence that sends program changes before saving over an older project.

![B1038 MAIN with the WAHN&SINN faders and oscillator display](fmoopiverse-wahn-sinn.png)

## Build and testing

The SDK 1.2 instrument uses UID `FmPv`, 1,179 parameters and stereo output. The SDK validator and both OpenMPC package checks passed. Linux host tests do not establish performance on ARM devices.

| Device | Binary | Firmware target | B1038 device result |
| --- | --- | --- | --- |
| Akai Force | ARM32 | 3.11.0 | Pending |
| MPC One Gen2 | ARM64 | 3.11.0 | Pending |

See [release metadata and checksum](release.json), [hardware status](hardware-tests.json) and the [test checklist in German](B1038-HW-test.md). Only confirmed, version-specific results belong in [tested.json](tested.json).

## License and support

FMooPiverse is free to download and use. The plugin source is private. The [MPC SDK MIT](licenses/MPC-SDK-MIT.txt) and [Barlow OFL](licenses/Barlow-OFL.txt) notices cover their respective components, not the plugin as a whole.

[Report an issue](https://github.com/Fmoop/FMooPiverse/issues) with the build, device, firmware, program name and steps to reproduce it.
