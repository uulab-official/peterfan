# PeterFan

**English** | [한국어](./README.ko.md) | [日本語](./README.ja.md) | [中文](./README.zh.md)

PeterFan is a Rust-based macOS fan controller and system monitor for people who
want both a polished menu-bar app and scriptable command-line tools.

It combines:

- a macOS menu-bar monitor with live charts and fan controls
- a CLI for automation, JSON output, diagnostics, and scripting
- a TUI dashboard for terminal-first workflows
- a small privileged daemon for persistent fan curves
- a local HTTP API for integrations

[![CI](https://github.com/uulab-official/peterfan/actions/workflows/ci.yml/badge.svg)](https://github.com/uulab-official/peterfan/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Rust](https://img.shields.io/badge/rust-1.88%2B-orange.svg)](https://www.rust-lang.org)
![Status: beta](https://img.shields.io/badge/status-beta-yellow.svg)
[![Open Source](https://img.shields.io/badge/open-source-MIT-blue.svg)](./LICENSE)

![PeterFan menu-bar dashboard and CLI diagnostics](./docs/images/peterfan-readme-overview.png)

> Status: beta. PeterFan is useful today, but fan-control behavior depends on
> Mac model and firmware. Monitoring is read-only by default; fan writes require
> an explicit administrator setup step.

## Features

| Area | Status |
| --- | --- |
| macOS menu-bar app | Twenty selectable CPU-responsive runners with distinct eight-frame cycles, including an original human run cycle and a shuffled character option; temperature/runner/both styles, popover dashboard, detail window, light/dark mode |
| CLI | `status`, `cpu`, `memory`, `disk`, `network`, `top`, `battery`, `temps`, `temps --all`, `fans`, `fan`, `doctor`, `integrity`, `serve`, `update`, and more |
| TUI | Terminal dashboard built with ratatui |
| System metrics | CPU and per-core load with Apple Silicon performance/efficiency grouping, memory, disks, network, processes, battery, load average, power, and uptime |
| macOS sensors | The menu-bar headline temperature defaults to CPU Core Average, while CPU Hottest, SMC summary/aggregate diagnostics, IOHID tdie, SSD and battery temperature, fan RPM, and the full SMC/IOHID inventory remain visible in the detailed lists |
| Fan control | Manual fan setting, profiles, editable curves, daemon-driven persistent control |
| Safety | Capability checks, RPM verification, restore-on-exit, critical-temperature override |
| Notifications | Optional CPU Core Average threshold, fan write/readback failure alerts, and signed update availability; the daemon's 90°C safety alert remains independent |
| Automation | JSON output, local HTTP API, shell completions |
| Updates | Background release checks with scheduled retries, check history in Settings and explicit installation; signed release assets are verified before replacement and relaunch |
| Integrity | Installed-app, GitHub release, offline local DMG, and complete release-directory verification for SHA-256, bundle id, Team ID, code signature, notarization, Gatekeeper, and bundled helper |
| Windows | Native tray app plus real CPU, memory, disk, network, process, and battery metrics; firmware ACPI thermal zones are shown as system temperatures when available, while CPU-core temperature and fan access remain explicitly unsupported |

Runner refinement is tracked against [measurable quality targets](docs/RUNNER_QUALITY_TARGETS.md),
including tiny-scale legibility, shared CPU cadence and a reproducible native
rendering benchmark. Synthetic measurements and local signing are reported
separately from live performance, public release and OTA delivery.

[Long-run safety and native OTA acceptance](docs/LONG_RUN_SAFETY_2026-10-24.md)
records the completed v1.32.7 one-Mac six-hour result. The optional CPU widget
is released in v1.32.8 with verified public-feed OTA on one Mac. Actual installed
widget visual/click checks and the new six-hour result are tracked separately in
[CPU widget release acceptance](docs/CPU_WIDGET_RELEASE_2026-10-24.md).

Released **v1.32.11** adds inline battery health, design and
full-charge capacity, and cycle details. Reported macOS health is kept separate
from charge and labeled estimates. Signed/notarized publication and real public
10→11 OTA are verified on one Mac. Installed battery-screen readback and the
fresh final-build six-hour observation remain pending. See the
[battery acceptance ledger](docs/BATTERY_HEALTH_RELEASE_2026-10-26.md).

Released **v1.32.10** adds independent CPU widget, runner and metric-text
visibility. Signed/notarized publication and actual public-feed 9→10 OTA are
verified on one Mac. Installed visual/click acceptance and a fresh final-build
six-hour observation remain pending. See the
[visibility release ledger](docs/MENU_ITEM_VISIBILITY_RELEASE_2026-10-26.md).

Released v1.32.9 adds **Per-core bars**, one 0–100% bar per logical CPU, with
percentage hidden on entry. See [per-core release acceptance](docs/CPU_PER_CORE_RELEASE_2026-10-25.md);
public-feed OTA is verified; installed visual/click and final-build six-hour acceptance remain pending.

## Repository Map

- `packages/cli`: CLI (`peterfan`)
- `packages/menubar`: macOS menu-bar app (`peterfan-menubar`)
- `packages/tui`: terminal UI (`peterfan-tui`)
- `packages/daemon`: root helper (`peterfand`)
- `packages/core`: shared models and metric calculations
- `packages/platform`: platform backends (`macos`, `mock`, updater utilities)
- `scripts/`: build, release, smoke-test, and signing helpers
- `docs/`: architecture notes, roadmap, release notes, and QA references

When PeterFan cannot read a real sensor, it labels data as simulated rather than
pretending the reading is real. See [docs/ROADMAP.md](./docs/ROADMAP.md) and
[docs/RESEARCH.md](./docs/RESEARCH.md) for implementation notes.

## Screens and Interfaces

The screenshot above shows the two surfaces PeterFan is built around: a quiet
menu-bar dashboard for daily use, and a scriptable `peterfan doctor` path for
debugging release, daemon, and hardware state.

Fan Control Health also provides a privacy-safe `Copy Report` action for
comparing CPU sensors and fan behavior without including hostnames, usernames,
serial numbers, IP addresses, or local file paths.

![PeterFan popover visual QA: dark/light, English/Korean](./docs/images/peterfan-popover-qa.png)

The visual QA sheet above is regenerated from
`scripts/render-popover-qa.swift` and is meant to catch dark/light and
English/Korean text-fit regressions before a release.

PeterFan ships as multiple interfaces over the same core:

- `PeterFan.app`: menu-bar app for macOS
- `peterfan`: command-line interface
- `peterfan-tui`: live terminal dashboard
- `peterfand`: root helper daemon used for persistent fan control
- `peterfan serve`: local JSON HTTP API

PeterFan is MIT-licensed open source. The menu-bar app, CLI, TUI, and daemon
source live in this repository, and the app runs without account creation,
login, or a license key.

## Install

The latest published release verified on 2026-10-27 is **v1.32.11**, including
public-feed OTA from v1.32.10 on one Mac. The new installed-build six-hour result
remains pending. Check [Releases](https://github.com/uulab-official/peterfan/releases/latest)
for published assets and [the production checklist](docs/PRODUCTION_CHECKLIST.md)
for the evidence behind each version.

Prebuilt release artifacts live on
[GitHub Releases](https://github.com/uulab-official/peterfan/releases).

| Asset | Platform | Contents |
| --- | --- | --- |
| `PeterFan-vX.Y.Z.dmg` | macOS | `PeterFan.app` and an Applications shortcut |
| `peterfan-vX.Y.Z-universal-apple-darwin.tar.gz` | macOS | CLI, TUI, daemon, menu-bar binary, and app bundle |
| `peterfan-vX.Y.Z-x86_64-pc-windows-msvc.zip` | Windows | `PeterFan.exe`, CLI/TUI, per-user installer/uninstaller, Microsoft-signed WebView2 bootstrapper, and Windows notes |

For macOS, a properly published DMG should be Developer ID signed, notarized,
and stapled. You can verify a downloaded DMG before installing:

```bash
spctl -a -vv -t open --context context:primary-signature PeterFan-vX.Y.Z.dmg
```

Expected result:

```text
accepted
source=Notarized Developer ID
```

If a release asset is rejected by Gatekeeper, prefer building from source or use
a newer signed release. Maintainers can verify release artifacts with
[scripts/check-macos-release.sh](./scripts/check-macos-release.sh).

### Windows install

Extract the Windows ZIP, then run the included per-user installer:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

PeterFan installs to `%LOCALAPPDATA%\Programs\PeterFan`, adds a Start menu
shortcut, and launches the tray app without administrator approval. The
Settings screen can enable or disable Start on login. Run `uninstall.ps1` from
the installed directory to remove the app.

Windows release assets are built by
[`.github/workflows/windows.yml`](./.github/workflows/windows.yml). The workflow
runs workspace tests, real system-metrics checks, WebView2/tray readiness,
single-instance and restart checks, and a complete install/startup/uninstall
lifecycle. The unified release workflow publishes only after both macOS and
Windows artifacts pass.

### Try the source safely

Install Rust 1.88+ and Node.js 22+; native prerequisites are listed in the
[development guide](docs/DEVELOPMENT.md). Start with the simulated CLI:

```bash
git clone https://github.com/uulab-official/peterfan.git
cd peterfan
cargo run --locked -p peterfan-cli -- --mock status
scripts/check-contributor.sh
```

These checks do not launch an app, request administrator access or write to fans.
No Apple signing credentials or npm installation is required. Linux/headless
contributors can use `scripts/check-contributor.sh --core-only`.

### Build and launch the macOS app from source

```bash
./script/build_and_run.sh --verify
```

That command builds `peterfan-menubar` and `peterfand`, assembles
`dist/PeterFan.app`, launches it without taking keyboard focus, and verifies
that exactly one process from this checkout is running. It builds before stopping
its own previous instance and refuses to stop an installed app or another
checkout; quit that instance yourself first. To install the result, move
`dist/PeterFan.app` to `/Applications`.

If you just want CLI tools:

```bash
cargo build --locked --release -p peterfan-cli -p peterfan-tui
```

## Quick Start

Build from source:

```bash
cargo build --locked --release --workspace
```

Run the CLI:

```bash
target/release/peterfan status
target/release/peterfan temps --all
target/release/peterfan doctor
target/release/peterfan integrity
target/release/peterfan integrity --latest
target/release/peterfan fans
target/release/peterfan update
target/release/peterfan --json status
```

`peterfan temps --all` prints every SMC `T*` and IOHID temperature sensor with
human-readable groups such as `CPU hotspot`, `CPU core hot sensor`, `GPU sensor`,
and `Battery sensor`, while preserving the original raw key for comparison.
The normal menu-bar headline temperature defaults to `CPU Core Average`;
`CPU Hottest` and every raw SMC/IOHID sensor remain visible in the full inventory.

Run the TUI:

```bash
target/release/peterfan-tui
```

Run the macOS menu-bar app from source:

```bash
target/release/peterfan-menubar
```

Build a local macOS app bundle:

```bash
scripts/bundle-macos.sh target/release/peterfan-menubar dist
open dist/PeterFan.app
```

If the menu-bar item is visible but its popover does not open, right-click it
and choose **Open Diagnostic Log…**. PeterFan keeps a bounded log at
`~/Library/Logs/PeterFan/menubar.log` with click routing, popover placement,
and WebView creation failures.

## Fan Control Setup

Reading metrics does not require administrator privileges. Writing fan speeds
does. For persistent fan control, install the daemon once:

```bash
target/release/peterfan install-daemon
target/release/peterfan doctor
```

After setup, menu-bar controls and CLI fan commands route through the daemon:

```bash
target/release/peterfan fan status
target/release/peterfan fan set 55
target/release/peterfan profile set gaming
```

Remove the daemon:

```bash
target/release/peterfan uninstall-daemon
```

Fan control is hardware-level. PeterFan verifies writes by reading RPM back and
restores OS control on daemon exit, but you should still use conservative curves
and keep critical-temperature protection enabled.

## Example Output

```text
PeterFan doctor
  Version:         1.x
  OS / arch:       macos / aarch64
  Metrics backend: sysinfo
  Thermal backend: macos

System metrics
  ok cpu
  ok memory
  ok disks
  ok networks
  ok processes
  ok battery

Thermal hardware
  ok read temperatures
  ok read fans
  ok control fans

Fan control readiness
  ok peterfand daemon reachable
  ok fully ready - daemon is running
```

Use `--json` with most commands when integrating with Raycast, Hammerspoon,
Stream Deck, dashboards, or scripts.

## Build Requirements

- Rust 1.88 or newer (minimum checked in CI), Node.js 22+ for repository/UI checks
- macOS 11+ for the app bundle and SMC backend
- Xcode Command Line Tools for native macOS builds and packaging
- `jq`, `gh`, and Apple Developer credentials only for official release builds

### Verify locally before publish

Run the workspace smoke test in CI-equivalent mode:

```bash
cargo build --locked --workspace
./scripts/smoke-test.sh target/debug
```

This validates:

- CLI commands under timeout / JSON schema checks
- menu-bar startup/shutdown behavior (`--mock`)
- bundled `PeterFan.app` + `peterfand` presence
- DMG packaging path + mount checks (on macOS)

Useful development commands:

```bash
cargo test --locked --workspace
cargo clippy --locked --workspace --all-targets -- -D warnings
scripts/smoke-test.sh target/release
```

Run the local menu-bar app from this checkout:

```bash
./script/build_and_run.sh          # build, bundle, and launch without stealing focus
./script/build_and_run.sh --verify # also verify exactly one PeterFan process is running
./script/build_and_run.sh --logs   # launch, then stream PeterFan logs
```

The menu-bar app checks for releases 20 seconds after launch and every six hours
after a successful check. Failed checks retry after 5 minutes, then 15 minutes,
then hourly. An overdue check runs within 30 seconds of waking from sleep.
Settings shows the latest check, last successful check and next scheduled check;
manual checks are available at any time when another update action is not running.
By default, scheduled checks only notify. Enable automatic installation in
Settings to install verified stable releases and restart PeterFan on a scheduled
check. Manual checks and pre-release discovery remain notification-only. Optional notifications
announce an installable newer release once per version/channel during that app run.
See [automatic update behavior and verification limits](docs/AUTOMATIC_UPDATES.md).

Check for updates from the CLI:

```bash
peterfan update
peterfan update --open
peterfan update --install   # verified in-place update on macOS or Windows
```

## Release Builds

Official macOS release builds are created locally so Apple signing material does
not need to live in GitHub Actions secrets.

One-time setup on a release Mac:

```bash
cp .env.example .env
scripts/setup-macos-signing.sh teams
scripts/setup-macos-signing.sh csr
scripts/setup-macos-signing.sh import /path/to/developerID_application.cer
scripts/setup-macos-signing.sh notary
```

Build, sign, notarize, staple, run the native Windows release gate, checksum,
and publish a tagged release:

```bash
scripts/release-local-macos.sh vX.Y.Z
```

The script first creates a private draft, dispatches the Windows workflow, and
publishes only after the Windows ZIP is attached. Add `--draft` to leave the
complete release private for manual review.

Verify an artifact:

```bash
scripts/check-macos-release.sh /path/to/PeterFan-vX.Y.Z.dmg
```

See [docs/MACOS_DISTRIBUTION.md](./docs/MACOS_DISTRIBUTION.md) for the full
release-machine model, including which files are public and which stay local in
Keychain, `.env`, and `private/`.
See [docs/WINDOWS_DISTRIBUTION.md](./docs/WINDOWS_DISTRIBUTION.md) for Windows
packaging, installation, CI smoke checks, and release attachment behavior.

Maintainer reminder before every version bump:

- update `CHANGELOG.md`, `Cargo.toml`, and `Cargo.lock`
- refresh README screenshots when the menu-bar or diagnostics UI changes
- run `scripts/render-readme-overview.swift`
- run `scripts/render-popover-qa.swift`
- run `scripts/check-docs.sh`
- run `cargo fmt --check`, `cargo test --locked --workspace`, and
  `cargo clippy --locked --workspace --all-targets -- -D warnings`
- run `scripts/release-local-macos.sh vX.Y.Z`; it install-tests the DMG,
  waits for the Windows workflow, verifies the Windows ZIP attachment, and
  then publishes the complete release

## Project Layout

```text
peterfan/
├── packages/
│   ├── core/        OS-agnostic types, curves, profiles, licensing
│   ├── platform/    mock, macOS hardware, Windows read-only, and system-metric backends
│   ├── cli/         peterfan command-line app
│   ├── tui/         terminal dashboard
│   ├── menubar/     macOS menu-bar / Windows tray app
│   └── daemon/      fan-control daemon
├── packaging/       launchd plists and packaging support
├── scripts/         build, install, signing, notarization, release helpers
├── docs/            architecture, roadmap, CLI, distribution notes
├── tools/           development-only utilities
└── apps/            supporting apps and experiments
```

Architecture details are in [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md).
CLI details are in [docs/CLI.md](./docs/CLI.md).

## Safety Model

PeterFan is designed around a read-first, control-second model:

- sensor reads work without elevation
- fan writes require explicit admin setup
- backends declare capabilities before UI controls are shown
- manual writes are verified by reading RPM back
- daemon fan control restores OS defaults on exit
- critical-temperature protection overrides custom curves

Some Apple Silicon Macs may ignore specific SMC fan-control writes. In those
cases PeterFan reports the failed verification instead of claiming success.

## Licensing

PeterFan source code and original artwork are free to use, fork, modify and
redistribute under MIT. External runner PNGs retain CC0; see
[third-party notices](THIRD_PARTY_NOTICES.md) and the
[per-file source inventory](assets/runner/sources.json). Dependencies retain
their respective licenses.

No PeterFan feature requires an account, login, trial, or license key.
Fan-control installation still requires local macOS privileges and is handled
by the one-time setup flow shown inside the app.

## Contributing

Use [SUPPORT](SUPPORT.md) for ordinary reports, [SECURITY](SECURITY.md) for
private vulnerability reports and the [code of conduct](CODE_OF_CONDUCT.md) for
project participation.

Contributions are welcome. Good first areas:

- new platform sensor backends
- Windows EC/WMI fan and temperature work
- UI polish for the menu-bar dashboard
- additional smoke tests and release validation
- documentation improvements

Start with [CONTRIBUTING.md](./CONTRIBUTING.md), then run:

```bash
cargo test --locked --workspace
cargo clippy --locked --workspace --all-targets -- -D warnings
```

## License

MIT. See [LICENSE](./LICENSE).
