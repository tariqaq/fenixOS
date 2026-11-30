# fenixOS tasks

fenixOS: an "OS of sorts" for the ESP32-2432S028R (CYD) and its Windows app. Plan: `docs/PLAN.md`. Done phases in full: `docs/legacy/tasks-history.md`.

Legend: `[x]` done, `[~]` in progress, `[!]` blocked, `[ ]` to do.

Progress rule: update this file after every step (done / in progress / blocked + notes), so a cut-off session resumes exactly here. Each phase: acceptance check, docs, stale sweep, commit + pull --rebase + push.

## Documentation clarification completed 2026-11-30

- [x] Scope: explain the firmware signing-key trust boundary, ordinary/elevated PC helper execution and the context of existing verification/measurements.
- [x] Check statements against OTA validation, helper spawning, registry and audit documentation; preserve implementation and build instructions.
- [x] Add the concise README section; review the README-only diff and verify exact default-branch content after PR #2 merged as `caf67149d09eb030981ce13dd4bc48a2d55aeb8d`.
- [x] Record completion here after the README merge, preserving published history. No code, firmware, release, license or new test result changed; no runtime tests were required for this documentation clarification.

## Done

Phase 0-2 (2026-10-29): repo setup, finding checks, v0.1 discovery and design (`ideas.md`, `DESIGN.md`, `docs/PLAN.md`).

- P0 Repo foundation
- P1 Spikes on the board
- P2 Design round 2
- P3 Link protocol
- P4 Board core
- P5 Board UI + system apps
- P6 App packages
- P7 PC app shell
- P8 PC features
- P9 First-run experience
- P10 Release v0.1.0
- P11 Connect screen in 3D
- P12 Build time
- P13 Board page mirror off by default
- P14 Stream state in sync between board and PC
- P15 The board's Stream app is the only stream switch
- P16 BSOD #2
- P17 PC app motion and polish per DESIGN.md Motion
- P18 Release v0.1.1
- P19 LED green while shut down
- P20 Release v0.1.2
- P21 Burn-in protection (board check by the user 2026-10-31: works)
- P22 Release v0.1.3
- P23 CH340 crash path while flashing
- P24 Full docs sweep
- P25 Release v0.1.4
- P26 Spikes and backups off esptool
- P27 Task manager
- P28 Release v0.1.5
- P29 RAM and flash headroom for the radios
- P30 Radios research
- P31 Flash, RAM and CPU trims, no radios yet; release v0.1.7
- P32 Radio manager
- P33 Bluetooth
- P34 Wi-Fi: PC link, internet, phone web page (Wi-Fi fallback checked in P46: board on a powerbank, the app found it on `tcp:fenixos.local`, 16:30 and 17:15 in the app log)
- P35 Design-language fixes
- P37 Known limits, open checks, docs pass
- P38 Remove Bluetooth, BLE included
- P39 App packages from flash in pieces, not whole in RAM
- P40 Link buffer trims, measured
- P41 Docs audit 1 (overnight run)
- P42 File-by-file code audit; release v0.1.13
- P43 Docs audit 2
- P44 App repo template (`fenixos-app-template.zip`); release v0.1.14
- P45 Close the gaps in P42 and P43 (every file read, docs pass 2, Hallmark pass, sim hang)
- P46 Wi-Fi link on a powerbank, stream rate per link (10 fps USB, 25 Wi-Fi)
- P47 Connect screen: the Wi-Fi run in 3D
- P48 Wi-Fi link drops during a busy stream
- P49 Template zip check
- SD card checks (spike, run 2: SD Association layout, touch on software SPI)
- P50 SD card base; release v0.1.20
- P51 Apps on the SD card, on/off, Sync with board; release v0.1.21
- P52 OTA with two slots, signed firmware; v0.1.22 (its release workflow failed, P53 step 1: no GitHub release for v0.1.22)
- P53 SD extras (files, logs, crash records, screenshots, last values, settings backup, web page, app data); release v0.1.23
- P54 Fonts from the card (CJK bitmap font); release v0.1.24
- P50-M App runtime for Morpheus (views, `show`, bindable text and icons, bound image, `screen` permission); release v0.1.25
- P51-M Text and labels for Morpheus (Latin-1, `text::fit`, label overflow, `secret` settings); release v0.1.26
- P55 Full audit (`docs/audit-2026-11.md`); release v0.1.27
- P57 Apps slide open when RAM allows, SD card noticed when pulled or put back; release v0.1.28
- P58 One-file guide for app authors (board specs and pins, PC app, `fenix` CLI, app format, PC half, manifest, dev loop), user request 2026-11-03. Corrected (2026-11-18, user: "bundle it inside the zip"): moved from `docs/app-dev-guide.md` into the template as `docs/fenixos/dev-guide.md`

Releases: v0.1.0 (P10) to v0.1.31 (P61); tags on GitHub (v0.1.22 has a tag but no release). Detail of P45 to P55: the history file.

## Open (needs the user)

Tests and checks the overnight run could not do (2026-11-02); none blocks use:

- [x] Card pulled, or no card, with an SD app open (P51): failed at first (nothing noticed it), fixed in P57, user-tested 2026-11-03
- [ ] Board Settings › About "Update to vX" from a `.fwp` copied to the card's root on a PC (P52; the PC app can write only `fonts/ data/ web/`)
- [ ] Power cut during a firmware copy (P52; the old slot stays the boot slot until the copy is checked)
- [ ] Status light during a firmware update: dim blue, and dim red after a failed one (P55 B4; built, not seen on the board yet)
- [ ] Apps › Sync with board clicked through in the installed app (P51; cargo tests cover the diff), and a `secret` setting typed, saved and cleared (P51-M)
- [ ] App RAM with the radio off (P50-M step 5 measured Wi-Fi mode only; USB-only has ~100 KB more)
- [ ] Copy `%USERPROFILE%\Documents\fenixOS-keys\` (signing and updater keys) to offline storage such as a USB stick; never a cloud folder

## Now

- Overnight run (user /goal, 2026-11-02 night): P51 to P55 done (detail in the history file), then P56 below. Builds may use all cores (`FENIX_CORES=16`). Choices made for the user: `docs/decisions.md` "2026-11-02: overnight run"
- [x] P56 Docs sweep: every current `.md` (root, `docs/` except `legacy/`, `vendor/`, `tempcrashlogs/`; `proto/`, `board/`, `app/`, `tools/`, `registry/`, `templates/`) checked against the code; stale facts fixed with Corrected notes; tasks.md Done list trimmed into the history file. History docs (`docs/POC-WRITEUP.md` if marked, `docs/legacy/`) stay frozen
  - [x] 1. Scripted checks over every current `.md`: paths that do not exist, message ids in `proto/spec.md` against `fenix-proto`, constants named in docs (sizes, baud, caps) against the code, old version strings
    - Done: spec ids match Rust and C++; no missing path (the few hits are marked history or card paths); stale: PLAN status v0.1.19, board-info current state v0.1.22 and v0.1.12 numbers, README "next" pointer (fixed in steps 2, 3)
  - [x] 2. Root and small docs read whole: `README.md`, `DESIGN.md`, `AGENTS.md`, `ideas.md`, `pics/ANALYSIS.md`, `app/src-tauri/resources/firmware/README.md`, `third_party/serialport/NOTES.md` and `PATCH.md`
    - Done: README status line and a missing comma, DESIGN.md built-in icons (34, not 20), ideas.md on/off and SD flow (Corrected P51), pics/ANALYSIS.md touch on software SPI; the rest current
  - [x] 3. `docs/` read whole: `PLAN.md`, `board-info.md`, `decisions.md`, `packages.md`, `ota.md`, `plan-sd-ota.md`, `sd-card.md`, `fonts.md`, `sidecars.md`, `registry.md`, `toolchain.md`, `tooling.md`, `mockups.md`, `requests/morpheus.md`, `audit-2026-11.md`
    - Done: PLAN (status v0.1.27, P50 to P55 in the follow-ups, Corrected notes: touch on software SPI, app open, baud 921600, BIND_IMAGE, package caps, switch off and Sync, heap), board-info current state and numbers (v0.1.27: 1,290,192 B image, 52.9 KB free on Home in Wi-Fi mode), decisions (Corrected notes on reconcile and motion, rows for P50-M, P51-M and the P55 kept findings), packages (offline values; template copy too), ota (v0.1.27 size, shared sender), plan-sd-ota (status all done, three kept packages, P50-M status), toolchain (CLI commands, sim verbs, 42 goldens, template pins, rustfmt gotcha), mockups (screens added without artboards), Morpheus (v0.1.27 note). Found: `docs/screens/board/` 5 screens behind the goldens; synced, and `tools/sim_shots.py --update` now writes both (audit T1). sd-card, fonts, sidecars, registry, tooling current
  - [x] 4. `proto/spec.md` and `templates/app` docs (AGENTS, README, `docs/fenixos/*`) read whole against the code; zip regenerated if the template changes
    - Done: message ids and bodies match both codecs; spec session step 2 said `APP_LIST_REQ` and an automatic reconcile (now `APP_INDEX` and Sync). Template: offline values and card-out states in app-format, `screen` permission in pc-half, zip regenerated (corrected: the step 3 commit b800e3e changed app-format.md without the zip, so CI's template check failed on b800e3e and 0c1f9bf; green again from 08e8b08). `apps.rs` image pacing comment said 120 x 120 (cap 96)
  - [x] 5. `tasks.md`: P45 to P55 detail moved verbatim into `docs/legacy/tasks-history.md`, one line each left under Done; Releases line; Open list (tests that need the user)
    - Done: P45 to P55 blocks moved verbatim to the history file (header updated), one line each under Done, Releases line to v0.1.27, Open list of the hardware and hand checks left, P36 Later items done marked; pointers in plan-sd-ota, decisions and Morpheus doc now name the history file
  - [x] 6. All checks, commit, push
    - Done (2026-11-02): version, tokens, registry, template, licenses checks ok; `cargo test --workspace` 0 failed; `sim_shots.py --no-build --update` rewrote identical goldens and the docs copy, then 42 screens match

- [x] P57 App open slide and SD pull detection (user, 2026-11-02, testing with the sample app: "why is sample app launching with a simple fade"; "removing sdcard did nothing")
  - [x] 1. Installed apps slide like Settings and Stream when RAM allows (user pick): slide when free heap minus the app's RAM estimate leaves a margin, else the P50-M fade-from-black guard; the pop back matches. Measure heap low point of a slide with the sample app and with `tools/view-app`
    - Done (dev build, flashed over USB): `slide_fits` in `app_pkg.cpp` (free heap > built × 160 B + 28 KB; `fpkg::Package::built` from the reader). Sample (15 elements, on the card): "app open: slide (52476 B free)", lowest heap 39.6 KB over two opens and closes in Wi-Fi mode. view-app not measured (20 elements, slides the same way); the fade path stays for big layouts. Sim 42/42, pkg host test passes
  - [x] 2. A pulled card is noticed with an app open: periodic card status check while mounted (user allowed a read-only look at the IDF sdspi driver in `C:\Espressif` for its locking); open SD app returns Home, tile faded with the badge
    - Built: `sd_tick` (link task, every 2 s, CMD13 under a mutex shared with the probe task, made on first use since a HELLO can probe before `sd_start`). IDF check: `sdspi_host_do_transaction` holds `spi_device_acquire_bus` for each whole command, so CMD13 cannot split another task's transfer. User test 1 (2026-11-02): pull noticed, app went Home, tile faded with the badge; but a card put back was not mounted until the tile was tapped (only a mounted card was checked). Fix: with no card, `sd_tick` tries a mount every 3 s while `store_card_missing()` (no polling for a board without card apps); a failed mount logs once per state with its time. Flashed; user test 2 (2026-11-03): "yes works". The first failed mount after a good one is now logged with its time (lines written while the card is out are lost with the card, so the PC log keeps it); not measured yet
  - [x] 3. Sim shots, docs (DESIGN.md Motion, packages.md, sd-card.md, decisions, board-info), tests, build, flash, user check; release when it holds
    - Done (2026-11-03): docs (DESIGN.md Motion, packages, spec, decisions, PLAN, Morpheus note, board-info, toolchain), template pinned to v0.1.28 and zip; checks ok, cargo test 0 failed, pkg host test, svelte-check 0/0, sim 42/42 (P57 step 1). v0.1.28: firmware 0x13b150, signed `fenixOS_0.1.28.fwp` (1260 KB), installer built and installed (/S), board flashed (`fenix hello`: v0.1.28). Tagged

- [~] P59 Wired sensors: two DHT22 on CN1 (IO22, IO27) for the `io.github.tariqaq.sensors` app (request: `docs/requests/fenixos-sensor-support.md`; user, 2026-11-18: "first confirm if u can get readings from sensor then implement the firmware side as requested"). Wired by the user with the 3D guide (sensor A on IO27, B on IO22, 3.3 V and GND through the white breadboard). Choices: the full design (no fallback), "Turned off on host PC" keeps no live readings, `fenix sensors fake` is a normal command whose values live in RAM only
  - [x] 1. Spike `board/spikes/dht`: RMT RX on IO22 and IO27, start pulse by GPIO, decode 40 bits, checksum; print both sensors every 2.5 s on the UART console. Uses fenixOS's partition table (NVS and the apps partition stay). Flash with `fenix flash`, read with `tools/serial_read.py`, then flash fenixOS back. Record readings, timings and failures in `docs/board-info.md`
    - Done (2026-11-18): 24 of 24 reads valid; A (IO27) 24.2 °C 66 %RH, B (IO22) 24.7 °C 64 %RH; bit highs 0 <= 27 us, 1 >= 70 us. fenixOS v0.1.28 flashed back. Board on COM12 now. `docs/board-info.md` "DHT22 sensors on CN1"
  - [x] 2. Firmware driver `fenix_sys/sensors.cpp`: RMT channels per declared pin, read every 2 s staggered 1 s, ok / error / missing after 3 bad reads, pins configured only while an installed app declares them, read while the app is open or its PC half runs on a connected PC; cost in `fenix sysinfo`
    - Built: `sensors.cpp` task (core 0, priority 3, 3 KB stack): pins set up only while declared or watched, slot per second, ok / missing / error after 3 bad reads, fake readings per pin. Firmware 0x13d2c0 (+8.5 KB, RMT driver). Board check pending (step 8)
  - [x] 3. Package format: `[[sensor]] kind pin bind` in `app.toml`; `fenix-pkg` checks (kind dht22, pin 22 or 27, once per app, unique bind prefix, `min_fenixos` 0.1.29) and `inspect`; Rust writer and reader, C++ reader; generated bindings `<b>_temp _temp_text _hum _hum_text _ok _state` count toward 64
    - Done: header byte 9 = sensor count, table after the assets (kind:u8 pin:u8 bind:u16); an older reader sees trailing bytes. Compiler adds the six bindings after the layout's and refuses layout bindings under a sensor prefix that the board never sets. Fixture `tools/sensor-app` (io.github.tariqaq.sensortest). cargo tests (9) and the C++ host test pass
  - [x] 4. Board side: the board sets the generated bindings itself; live layout while the PC is away for apps with sensors; store keeps each app's sensor list (index), pin clash refused at install
    - Built: `set_value` shared by BIND_SET and sensor readings (sensor values not saved to the card, set only on change); store keeps `AppMeta::sensors` (nibbles; sd.idx colour top byte), install refuses a pin clash of kinds; offline sensor apps show the layout live under "PC not connected" (OFF, NOT_HERE, STARTING keep their screens: no readings shown there, decision). Sim: 4 new screens (app_sensors_reading, app_sensors, app_sensors_missing, app_sensors_offline)
  - [x] 5. Link: `SENSOR` frame board to PC (spec, Rust, C++, vectors); PC app routes it to the app's PC half as pipe `sensor`; `fenix-sdk` `Message::Sensor`, `SensorState`, `app.sensors()`
    - Done: SENSOR routed to each switched-on app with the `sensors` permission whose package declares the pin (pipe `sensor`, `bind` its own prefix, `at` PC time); `fenix-sdk` `Message::Sensor`, `SensorState`, `SensorReading`, `App::sensors()`. Deviation from the request: one SENSOR per pin, not per app (the PC knows each app's pins from its package)
  - [x] 6. PC app and registry: `sensors` permission (`tools/registry.py` PERMISSIONS and PERMISSION_SINCE, template `app.py`), install refuses a package with `[[sensor]]` and no permission, app page lists the pins
    - Done: `sensors` permission (registry.rs, tools/registry.py, template app.py; PERMISSION_SINCE 0.1.29), install refuses a package with sensors and no permission, Apps › app shows "Sensors: DHT22 on IO22, ..." and the permission row (thermometer)
  - [x] 7. CLI: `fenix sensors [s]`, `fenix sensors fake <pin> <temp> <hum> | missing | error | off`; `fenix sysinfo` shows the sensor task
    - Done: `fenix sensors [s]` (SENSOR_WATCH both pins) and `fenix sensors fake <pin> <temp> <hum> | missing | error | off`; sysinfo lists the `sensors` task by itself. Board test (dev 0.1.29, COM12): 12 of 12 reads ok (IO22 21.3 °C 70.8 %, IO27 21.2 °C 73.6 %); sensortest app open shows both live; fake missing on IO27 shows "Not connected"; task 0.1% CPU, 1396 B stack free of 3072. Heap at hello 47,752 B (v0.1.28: 55,328 B, both 5 s after a flash; not a like-for-like measure)
  - [~] 8. Docs (board-info CN1, packages, sidecars, registry, spec, dev-guide and template copies), sim screens, tests, build, flash, user check with both sensors, release v0.1.29
    - Docs done: board-info (CN1 pins, firmware results, cost), pics/ANALYSIS note, packages (Sensors section, format byte 9 and table, AppMeta 124 B, sd.idx), spec (0x7_), sidecars, registry, toolchain, README/PLAN status, template copies (dev-guide, app-format, pc-half, registry, AGENTS; pins to v0.1.29), zip regenerated. Cost A/B on the board: 3.8 KB heap (49.2 vs 53.0 KB on Home). Checks: version, tokens, registry, template, licenses ok; cargo test 0 failed; svelte-check 0/0; sim 46/46; pkg and proto host tests pass. Release (2026-11-18): firmware 0x13d290, signed `fenixOS_0.1.29.fwp` (1268 KB), installer built and installed (/S), board flashed (`fenix sensors`: both ok), tagged v0.1.29. Left: user check (unplug a sensor: "Not connected" within ~6 s and back; readings stay live with the PC app quit)

- [x] P60 Sensor state for mixed failures (user, 2026-11-18, from a ChatGPT code review: "fix it"): v0.1.29 labelled 3 failures in a row by the last one alone (bad, bad, none = missing; the label could flip per read). Now missing only when the last 3 reads got no answer, else error (`sensors.cpp` `none_run`); spec and packages.md corrected. Release v0.1.30, built locally, board flashed, app installed; GitHub builds at its own pace
  - Not tested on hardware: needs a flaky sensor; both sensors read ok after the flash

- [x] P61 Sensor read time and app web pages (user, 2026-11-18: "proceed with the request", `docs/requests/fenixos-sensor-web.md`)
  - [x] 1. `<b>_time`: `fenix-pkg` (generated from min_fenixos 0.1.31, refused below; inspect lists 7), C++ reader (6 required + `_time`), `sensors.cpp` (HH:MM:SS of each good read, seq moves every good read), `app_pkg.cpp`. Tests: Rust `sensor_time_binding`, C++ `read_sensors`
  - [x] 2. `/sensors.json` + 10 s watch (`sensors_web_poll`, `sensors_declared`; `AppMeta::sbind` from `fpkg::read_sensors`)
  - [x] 3. `/apps/<id>/` (only `data/<id>/web/`, installed ids, 301 without slash), `/apps.json`, links on the built-in page; httpd stack 3 -> 4 KB (3 KB left 224 B)
  - [x] 4. Fixture `tools/sensor-app` shows `_time` (min 0.1.31), 4 sensor goldens updated (46)
  - [x] 5. Board test (Wi-Fi via hotspot): endpoints, path rules (count.txt, .., %, \, unknown id 404), reads stop 10-11 s after polling, remove = 404; heap 25.6 KB low with app open + 3 pollers + Wi-Fi link (criterion 7 asked > 35.9 KB: not met, documented). Fixture removed from the board after
  - [x] 6. Docs (packages, sd-card, sidecars, board-info, request status, template copies, zip), v0.1.31 release built locally, flashed, installed; tag pushed, GitHub builds at its own pace
  - Not built (optional in the request): PC app URL hint, `fenix_sdk::web_url`, `fenix web`, `<b>_age`

- [ ] P36 Later
  - [ ] On-board Wi-Fi password entry (the scan list comes in P34; needs LVGL keyboard and textarea, which P31 turns off: more flash)
  - [x] Phone Web Bluetooth page: dropped, P38 removed Bluetooth (needs BLE on the board)
  - [x] OTA over Wi-Fi after the SD card: done in P52 (two 1.81 MB slots, 256 KB flash app store)
  - [x] With the SD card (user, 2026-11-01): CJK fonts (P54), text beyond Latin-1 (P51-M), app screens built only when shown (P50-M)
  - Not planned: both radios at once (P29: ~40 KB free), LCD SPI at 80 MHz (garbles the panel, P10), fps caps for RAM (no gain), A2DP and HID (user)

## Decisions (current; superseded ones in the history file)

- 2026-11-02: **No OneDrive, no cloud folders** (user: "DONT WANT ONEDRIVE AGAIN"). Never check, use, enable or suggest OneDrive or any cloud sync for backups or files. Backups stay local (`%USERPROFILE%\Documents\fenixOS-keys\`, a USB stick).

- 2026-10-31: **Builds may use all cores** (user, after gaming: "u can go back to using all cores threads and testing pc app normally grabbing focus"): `FENIX_CORES=16` with `tools/capped.ps1`, one build at a time; the PC app may be opened and focused for tests. Supersedes the 4-core limit the same evening.
- 2026-10-30: **Releases are the agent's job** (user: "handle all the versioning changes, release pushes urself"; 2026-10-29: "i permit u at all times"). Flow: bump VERSION, build locally (firmware and app), install the app (`/S`) and flash the board with `fenix flash`, then push the tag; GitHub builds at its own pace.
- 2026-10-29: **Versions:** ESP-IDF v5.5.5, LovyanGFX 1.2.35; CH340 driver updated to 4.0.2026.2 (3.3.2011.11 blue-screened the PC). See `docs/board-info.md` "Version status".
