# fenixOS

A small operating system for the ESP32-2432S028R ("Cheap Yellow Display", 2.8" 320×240 touch screen), plus its companion app for Windows. Both share one version number.

- **Board:** C++17 on ESP-IDF v5.5.5, LVGL 9 + LovyanGFX. Boot screen, a home screen with time and date, three system apps (Settings, Session, Stream), apps installed from the PC, Wi-Fi (PC link, network time, weather, a status page at http://fenixos.local/), a microSD card (FAT32, shown in Settings › Storage: apps, firmware packages, the board's log and crash records, screenshots, app values while the PC is off, a settings backup, a status page from the card, apps' own files, Chinese, Japanese and Korean text from a font the PC app puts there; `docs/sd-card.md`, `docs/fonts.md`) and burn-in protection for the LCD.
- **PC app:** Rust + Tauri 2 + Svelte 5. Lives in the tray, finds the board over USB (or Wi-Fi at fenixos.local), installs and switches apps, mirrors the board's screen, shows the board's load live (Task manager: CPU per core, memory, storage, the link, threads), keeps the board's firmware and time in step.
- **Design:** Apple-style dark theme (`DESIGN.md`), Inter and Phosphor icons.

Status: **v0.1.31.** Plan: `docs/PLAN.md`; the SD card, OTA and Morpheus phases: `docs/plan-sd-ota.md` (all done); last audit: `docs/audit-2026-11.md`; progress: `tasks.md`.

<p>
  <img src="docs/screens/board/home.png" width="320" alt="Home screen with the time, date and app tiles">
  <img src="docs/screens/board/settings.png" width="320" alt="Settings">
  <img src="docs/screens/board/app.png" width="320" alt="An installed app showing values from the PC">
</p>

## Install

1. Download `fenixOS_<version>_x64-setup.exe` from the [latest release](https://github.com/tariqaq/fenixOS/releases/latest) and run it. It installs for your user only, so Windows does not ask for admin rights.
2. The board's USB chip is a CH340. Windows usually installs its driver by itself; if the board does not show up as a COM port, install WCH's CH341SER driver. Use a current CH341SER. Both the 2011 driver and the current one (4.0.2026.2) can crash Windows when a program reads the port with a timeout. fenixOS reads without one since v0.1.1, and flashes the board without one since v0.1.4. Do not use fenixOS v0.1.0 on Windows, and avoid other serial tools (terminals, monitors, esptool) on this board.
3. Start fenixOS. On the first run a welcome window asks you to plug in the board. A board without fenixOS gets it installed after one confirm (this erases what was on it); a board on an older fenixOS is offered the update. Then the dashboard opens.

fenixOS lives in the tray and starts with Windows if you leave that on (Settings). It keeps the board's clock and firmware in step, and updates itself from the GitHub releases (Settings > Updates). From v0.1.22 the board takes firmware updates over USB or Wi-Fi without the bootloader, and from its SD card: copy a release's `fenixOS_<version>.fwp` to the card's root and use Settings › About on the board. Packages are signed; the board refuses anything else. A board on an older firmware needs one update over USB first.

## What fenixOS does on your PC

Checked file by file in P42 and P45 (2026-11-01), with games that use kernel anti-cheat (Vanguard and similar) in mind:

- **Processes:** `fenixos.exe`, plus WebView2 only while its window is open (its 3D board scene, shown while no board is connected, draws only while the window is visible), plus the PC half of each app you switch on (none by default). It caps its own CPU with a Windows job object; it never touches other processes.
- **Not used:** process or window lists, keyboard or mouse hooks, raw input, simulated input, screen capture (by fenixOS itself; an app's PC half that declares the `screen` permission may), reading other programs' memory, DLL injection, drivers of its own, admin rights (only an app marked `elevated` asks, through UAC, each time it starts).
- **USB:** while no board is connected it lists USB serial ports once a second; a CH340 that does not answer as fenixOS is retried every 10 s. Connected, it reads the board's COM port every 2 to 10 ms and pings once a second. The only kernel driver involved is WCH's CH340 driver, which Windows installs for the board; no anti-cheat reports about it were found (searched 2026-11-01), but that is not a guarantee.
- **Network:** GitHub (update check at start, the app registry when Add app opens, downloads), Open-Meteo place search when you search, and the board itself on your LAN (TCP 7350, `fenixos.local` by mDNS every 5 s) only while no USB board is plugged in and the board was last seen with Wi-Fi on. `netsh wlan show networks` runs only when you scan for networks in Settings with the board's Wi-Fi off.
- To be sure during a match: Quit fenixOS from the tray. The board keeps running on its own (clock, apps without a PC half).

## How apps work

An app has two halves:

- **Board half:** a small package (`.fxp`) with a layout of labels, buttons, switches, sliders, bars, icons and images, and named bindings. Since v0.1.25 a layout can hold several screens (a `view` shows the one the PC picks, built only while shown), show or hide parts, change a button's text or icon, and show one picture the PC sends (album art, up to 96 × 96). Since v0.1.26 labels can end in `...` after a set number of lines or scroll one line round, and the fonts hold accented Latin letters (Latin-1). The board draws it with the system theme. Spec: `docs/packages.md`.
- **PC half (optional):** a Windows program that fenixOS starts while the app is switched on. It sets binding values ("cpu = 42") and pictures, and gets the board's taps and slider moves over named pipes. Rust apps use `crates/fenix-sdk`; the protocol is in `docs/sidecars.md`.

Apps come from the registry (`registry/`, rules in `docs/registry.md`). Adding an app installs its package on the board (on the SD card when one is in) and starts its PC half; switching it off stops the PC half and fades its tile on the board, which offers Turn on; Remove app removes both. When the board and the PC differ, the Apps page lists it under Sync with board. `tools/sample-app` is a complete example.

**Make an app:** unzip `fenixos-app-template.zip` (source: `templates/app/`) into a new repo under `github.com/tariqaq/`, open Claude Code there and describe the app. The zip holds the agent rules, a one-file developer guide (`docs/fenixos/dev-guide.md`: the board, the PC app, the `fenix` CLI, the dev loop), the format, design, PC-half and registry guides, a working starter app (board screen, Rust PC half, manifest) and the build, test and release tools.

## Security boundaries and verification

**Firmware publisher trust.** The board checks a firmware package's SHA-256, ECDSA P-256 signature and embedded version before activating it. The public key compiled into the firmware defines the trusted signer; protecting the matching private key is part of the release process. A valid signature authorizes an image from that signer and does not establish that the image is free of defects. USB reflashing and physical access need a separate security assessment. Package format, trial boot, rollback and downgrade rules are in [docs/ota.md](docs/ota.md).

**Installed apps.** An app's PC half is a Windows executable running with the user's access; an `elevated` app requests administrator rights through UAC. Review the app's source, publisher and declared permissions before installing it. The job object used for ordinary PC halves handles process cleanup; it does not provide an application security sandbox. See [registry checks and permissions](docs/registry.md) and [the PC-half protocol](docs/sidecars.md).

**Verification scope.** The [November code audit](docs/audit-2026-11.md) records the project's checks and fixes. [OTA measurements](docs/ota.md#measured-2026-11-02-com9-8-gb-card-test-builds-labelled-0122-to-0128-115-mb-image) describe a particular board, card, image and test-build setup. Treat those measurements in that context; the commands below provide the starting point for reproducing checks on another setup.

## Build from source

Versions and every command are in `docs/toolchain.md`. In short:

- Clone with submodules: `git clone --recursive https://github.com/tariqaq/fenixOS`.
- Firmware (ESP-IDF v5.5.5): `pwsh -NoProfile -File board/idf.ps1 build`, `python tools/bundle_firmware.py`, then `cargo run -q -p fenix-cli --release -- flash` with the PC app closed (not `idf.ps1 flash`: see the CH340 note above).
- PC app (Rust, Node 24, pnpm): `python tools/bundle_firmware.py`, then `cd app; pnpm install; pnpm tauri dev`.
- Board simulator (no board needed, MSVC): `pwsh board/sim/build.ps1`, then `board/sim/build/fenix_sim.exe window`. `python tools/sim_shots.py` checks every board screen against `board/sim/golden/`.
- Tests: `cargo test --workspace`; CI runs these plus the firmware build, the simulator screens and the generator checks.

## Repo layout

| Path | What |
|---|---|
| `VERSION` | The only version source (lockstep SemVer) |
| `board/` | ESP-IDF firmware project |
| `app/` | Tauri + Svelte PC app |
| `crates/` | Shared Rust crates (protocol, link, packages, SDK, flasher, dev CLI) |
| `third_party/` | serialport, patched so reads never arm the CH340 driver's crashing timeout |
| `proto/` | Link protocol spec and test vectors |
| `registry/` | Manifests of installable apps (each app lives in its own repo) |
| `templates/app/` | App repo template; `fenixos-app-template.zip` is it zipped (`tools/app_template.py`) |
| `design/` | Design tokens, font sources and the approved mock-ups (`docs/mockups.md`) |
| `tools/` | Generators and helper scripts |
| `docs/` | Plan, decisions, hardware facts, toolchain; `docs/legacy/` holds the FenixDeck PoC docs and the done-task history |
| `pics/` | Board photos and their analysis |

## Licence

MIT (`LICENSE`). Inter is under the SIL Open Font Licence; Phosphor icons are MIT.
