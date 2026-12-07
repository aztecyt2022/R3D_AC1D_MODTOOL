<div align="center">
  <img src="images/icon.png" width="150" alt="R3D AC1D logo">

# R3D AC1D INSTALLER

**PS4 homebrew mod and GoldHEN plugin manager**

**Application 1.35 · Loader 1.24.18 · RDLR02027**

[Releases](https://github.com/aztecyt2022/R3D_AC1D_MODTOOL/releases) · [Installation](Install.txt) · [Report an issue](https://github.com/aztecyt2022/R3D_AC1D_MODTOOL/issues) · [YouTube](https://www.youtube.com/@AztecModding2026)
</div>

![V1.35 Add-ons interface](images/addons.jpg)

*Host-rendered preview of the actual V1.35 interface, not a console capture.*

## About

R3D AC1D INSTALLER provides a controller-driven interface for installing the bundled Black Ops I and II mods and managing existing GoldHEN plugins. Designed for offline play on a compatible jailbroken PS4; no games or jailbreak payloads are supplied. This is a binary-release and documentation repository, not the application source repository.

## Download and install

Get the PKG from [GitHub Releases](https://github.com/aztecyt2022/R3D_AC1D_MODTOOL/releases) when published. Read [Install.txt](Install.txt) before installing. Use the exact matching game update; close running games first and enable GoldHEN plugin loading. A full firmware/model compatibility matrix has not been verified. See [known limitations](docs/KNOWN-ISSUES.md).

| Game | Title ID | Game update | Included mod |
|---|---|---|---|
| Black Ops I | CUSA57547 | 1.08 / 1.09 | MP + Zombies V0.8.3 Beta |
| Black Ops II | CUSA57548 | 1.10 / 1.11 | MP V3.56B / Zombies V0.82 |

## Features

- Select one update per game; install BO1 and BO2 together.
- Enable or disable installed add-ons without reinstalling or deleting saved settings.
- Manage existing PRX/SPRX assignments in GoldHEN's native directories.
- Browse JSON, SHN and MC4 cheat files (read-only; activate through GoldHEN in-game).
- Live installation debug panel, byte verification and limited native completion notifications.
- One-time `plugins.ini` backup; no permanent PRX backups or repeated backup copies.
- 1080p interface, looping PS4 video preview, animated selection borders, music with a 36% software gain cap.
- Creator and support links inside the app.

**Patches is visible but disabled in V1.35.** L1/R1 skips the tab; no patch scanning or writes occur.

## Controls

| Input | Action |
|---|---|
| L1 / R1 | Previous / next active tab |
| D-pad Up / Down | Navigate; review completed debug log |
| D-pad Right | Toggle installed bundled add-on |
| X | Select / confirm |
| Circle | Back / cancel |
| OPTIONS | Refresh where available |
| L2 / R2 | Previous / next song |
| Square | Mute / unmute |
| Triangle | Exit when available |

## Interface

<details>
<summary>Plugin manager, cheat library and support screens</summary>

![Plugin manager](images/plugins.jpg)
![Cheat library](images/cheats.jpg)
![Creator and Support](images/support.jpg)

These are host-rendered previews with empty local libraries, not hardware test results.
</details>

## Storage

| Purpose | Path |
|---|---|
| Plugin binaries | `/data/GoldHEN/plugins/` |
| Plugin configuration | `/data/GoldHEN/plugins.ini` |
| BO1 settings | `/data/R3DAC1D/BO1/` |
| BO2 settings | `/data/R3DAC1D/BO2/` |
| One-time backup | `/data/R3DAC1D/Plugins_BKP/plugins.ini` |

See [FAQ](docs/FAQ.md) for configuration and recovery notes. Only install trusted plugins. Avoid global `[default]` assignments for game-specific plugins.

## Support & credits

- [Aztec Modding on GitHub](https://github.com/aztecyt2022)
- [Aztec Modding on YouTube](https://www.youtube.com/@AztecModding2026)
- [Changelog](CHANGELOG.md) · [Credits](CREDITS.md) · [Licensing notices](LICENSE-NOTICE.md)

Unaffiliated fan-made homebrew; not endorsed by Sony, Activision, Treyarch, GoldHEN or any music rights holder. Use with games you lawfully own and only in offline play. The application source is not distributed here. Third-party notices remain applicable.
