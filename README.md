<p align="center">
  <img src="assets/RigFlareWordmark.png" alt="RigFlare" width="760">
</p>

<p align="center">
  <a href="https://github.com/Rzeto23/RigFlare/releases/download/v0.2.0-alpha/RigFlare-0.2.0-alpha.exe"><img src="https://img.shields.io/badge/Download%20for%20Windows-7C3AED?style=for-the-badge&amp;logo=windows&amp;logoColor=white" alt="Download for Windows"></a>
  <a href="https://github.com/Rzeto23/RigFlare/releases/tag/v0.2.0-alpha"><img src="https://img.shields.io/badge/Release%20Notes-6D28D9?style=for-the-badge" alt="Release Notes"></a>
</p>

<h1 align="center">RigFlare™</h1>

<p align="center">Performance monitoring, overlays and replay tools for Windows.</p>

**Current release: [RigFlare Alpha 0.2.0](https://github.com/Rzeto23/RigFlare/releases/tag/v0.2.0-alpha)** — alpha software; hardware, game and overlay compatibility vary.

## Features

- **Performance and hardware:** real-time CPU, GPU and other hardware monitoring, plus FPS history and sessions.
- **In-game overlay:** customizable performance layouts and profiles.
- **Recording and replay:** integrated OBS-powered recording, instant replay and clipping, PC and microphone audio controls, and custom recording settings and profiles.
- **Clips:** library and management tools, video playback and editing, and Replay Analytics for available clip-associated telemetry.

## Install

1. Download the [Windows installer](https://github.com/Rzeto23/RigFlare/releases/download/v0.2.0-alpha/RigFlare-0.2.0-alpha.exe). Regular users do not need the source archives.
2. Run the installer and follow its prompts. The default installation folder is `%LOCALAPPDATA%\RigFlare`.
3. Launch RigFlare from the Start menu or the optional desktop shortcut.

The installer is **unsigned**. Its SHA-256 checksum is available in [SHA256SUMS.txt](https://github.com/Rzeto23/RigFlare/releases/download/v0.2.0-alpha/SHA256SUMS.txt).

### Windows compatibility

RigFlare targets 64-bit Windows. Windows, hardware, driver, game and capture compatibility can vary. Independent clean-machine and physical AMD validation have not been completed.

## Upgrading from Rig Pulse 0.0.85

Automatic updates are currently **disabled**, and the 0.0.85 updater cannot discover this release. Install manually; the following migration procedure has not yet been validated against the final release.

1. Exit Rig Pulse and RigFlare completely, including from the system tray.
2. Back up `%LOCALAPPDATA%\GamePerformanceOverlay` and any custom clip folders. If you used a Developer build, also back up `%LOCALAPPDATA%\RigPulse-Developer`. Verify the backups.
3. Keep the existing 0.0.85 application files. Install to `%LOCALAPPDATA%\RigFlare` only if that folder does not already contain an installation or data; otherwise, wait until a safe upgrade path is verified.
4. Start the new application and verify your settings, history, clips and custom clip locations. Keep the backup and old application files until recovery is confirmed.

The new version may migrate saved files. To return to 0.0.85, close the app and preserve current data separately before restoring the verified pre-upgrade backup. Do not assume the old version can read data modified by the new version.

## Known limitations

- Recording and audio were tested during development; the final installed recording and Replay Analytics path has not been independently verified.
- Automatic updates are disabled. Future updates require a manual download while this remains the case.
- The overlay is a separate Windows window. Borderless mode or Windows fullscreen optimizations may be needed; exclusive fullscreen or anti-cheat systems can prevent overlays or FPS capture. Follow your game's rules.
- Intel PresentMon is offered as an optional FPS capture component and can require administrator approval; RTSS is a separately installed optional fallback.
- CEF source reconstruction and a complete relinking procedure have not been verified. See the [source documentation](https://github.com/Rzeto23/RigFlare/releases/download/v0.2.0-alpha-sources/THIRD-PARTY-SOURCES.md).

## Support and releases

Report bugs or share feedback through [GitHub Issues](https://github.com/Rzeto23/RigFlare/issues). Do not include passwords, tokens, private recordings, personal information or logs containing sensitive data.

Read the [release notes](https://github.com/Rzeto23/RigFlare/releases/tag/v0.2.0-alpha) and [cumulative changelog](https://github.com/Rzeto23/RigFlare/releases/download/v0.2.0-alpha/RigFlare-0.2.0-alpha-changelog.md), or browse the [release history](https://github.com/Rzeto23/RigFlare/releases). Earlier Rig Pulse releases remain available under their original names and tags.

## Third-party licenses and sources

Notices and license texts accompany the application. Prepared source archives, build inputs, attribution and revision information are available in the separate [Third-Party Sources release](https://github.com/Rzeto23/RigFlare/releases/tag/v0.2.0-alpha-sources). The source materials are not needed to use RigFlare, and no legal certification is claimed. RigFlare application source code is not published in this repository.

---

Developed by **Rzeto**. Copyright © 2026 Rzeto. All rights reserved.
