<p align="center">
  <img src="assets/RigFlareWordmark.png" alt="RigFlare" width="760">
</p>

<p align="center">
  <a href="https://github.com/Rzeto23/RigFlare/releases/download/v0.2.8-alpha/RigFlare-0.2.8-alpha.exe"><img src="https://img.shields.io/badge/Download%20for%20Windows-7C3AED?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows"></a>
  <a href="https://github.com/Rzeto23/RigFlare/releases/tag/v0.2.8-alpha"><img src="https://img.shields.io/badge/Release%20Notes-6D28D9?style=for-the-badge" alt="Release Notes"></a>
</p>

<h1 align="center">RigFlare™</h1>

<p align="center">Performance monitoring, in-game overlays and replay tools for Windows.</p>

**Current preview: [RigFlare 0.2.8-alpha](https://github.com/Rzeto23/RigFlare/releases/tag/v0.2.8-alpha)** — alpha software. Hardware, games, Windows settings and capture compatibility can vary.

## Features

- **Performance and hardware:** real-time CPU, GPU and hardware monitoring, FPS history and session views.
- **In-game overlay:** native layouts, custom profiles and configurable appearance.
- **OBS recording and replay:** replay recording, instant replay, clipping, PC and microphone audio controls, and recording profiles.
- **Clips:** library management, playback, editing and Replay Analytics for available telemetry.
- **Local-first settings:** user preferences and replay data remain on the user's computer.

## Download and install

1. Download [RigFlare-0.2.8-alpha.exe](https://github.com/Rzeto23/RigFlare/releases/download/v0.2.8-alpha/RigFlare-0.2.8-alpha.exe).
2. Verify its SHA-256 checksum against [SHA256SUMS.txt](https://github.com/Rzeto23/RigFlare/releases/download/v0.2.8-alpha/SHA256SUMS.txt).
3. Run the installer and approve the Windows prompts.
4. Start RigFlare from the Start menu or desktop shortcut.

RigFlare targets 64-bit Windows and installs for the current user under `%LOCALAPPDATA%\RigFlare`.

> **Signing status:** The installer is not Windows Authenticode-signed. RigFlare's application updater verifies the separate RSA signature included with public installer releases.

## Automatic updates

Registered installations check for updates at startup and every 12 hours.

- The 0.2.1 and 0.2.4 updaters discovered and verified 0.2.8 test assets in an
  isolated fixture. Installation, restart and recovery remain unverified.
- RigFlare shows the release changelog before installing.
- Installation requires your approval.
- The downloaded installer is verified against RigFlare's RSA public key.
- A copy of the previous application installation is retained; it does not
  back up settings, sessions or clips.

Save any replay, stop recording and back up your data before updating.
Interrupted updates may need recovery; see the
[release notes and recovery guidance](https://github.com/Rzeto23/RigFlare/releases/tag/v0.2.8-alpha).

If a future release is not offered automatically, download it manually from [GitHub Releases](https://github.com/Rzeto23/RigFlare/releases).

## Upgrade from earlier 0.2.x releases

1. Stop recordings and close RigFlare and OBS, including from the system tray.
2. Back up your settings, session history, clips and custom clip folders.
3. Run the 0.2.8-alpha preview installer.
4. Launch RigFlare and verify your settings and clips.

The installer targets the existing public installation. Existing saved data is
normally stored at:

`%LOCALAPPDATA%\GamePerformanceOverlay\Saved Data`

Data preservation during the 0.2.8 upgrade has not been validated. Keep a
recent backup until your installation is verified.

## Upgrading from Rig Pulse 0.0.85

There is **no automatic migration** from 0.0.85.

1. Exit Rig Pulse completely.
2. Back up `%LOCALAPPDATA%\GamePerformanceOverlay` and any custom clip folders.
3. Keep the existing 0.0.85 installation and files until the new installation is verified.
4. Download and run the 0.2.8-alpha preview installer.
5. Verify settings, history and clips before removing the legacy installation.

The legacy 0.0.85 updater cannot discover 0.2.x releases. Do not delete the backup or old installation until the new version has been confirmed working.

## Windows compatibility

RigFlare requires 64-bit Windows. FPS, hardware readings, recording and overlay behavior may vary by GPU, driver, game, capture mode and anti-cheat software. Follow your game's rules and use the overlay mode supported by that game.

Intel PresentMon is optional and may require administrator approval. RTSS may be used as a separate optional FPS fallback when available.

## Support

Contact **Rzeto, Founder & Developer**, at [rigflare.contact@gmail.com](mailto:rigflare.contact@gmail.com).
Report bugs or suggest features through [GitHub Issues](https://github.com/Rzeto23/RigFlare/issues).
The About & Legal page provides these links and an optional
application-version and build-channel prefill for bug reports. GitHub's bug
form requires a version even when prefill is off. Review reports
before submitting; the application does not automatically attach logs or
personal information. Do not include passwords, tokens, private recordings,
personal data or logs containing sensitive information.

## License and third-party notices

Notices and license texts accompany RigFlare and are available from the application.

Previously published [third-party source materials and notices](https://github.com/Rzeto23/RigFlare/releases/tag/v0.2.0-alpha-sources) include OBS 33.0.3 and FFmpeg 9.0.1-ntr2 source candidates and document their limitations. The PawnIO modules in the examined LibreHardwareMonitor 0.9.6 candidate matched [PawnIO.Modules 0.2.2](https://github.com/namazso/PawnIO.Modules/tree/e12a858d952461ee2e919897cacbff7f905fe370).

RigFlare application source code is not published in this repository. Third-party components remain subject to their respective licenses and source obligations.

---

Developed by **Rzeto**. Copyright © 2026–2027 Rzeto. All rights reserved.
