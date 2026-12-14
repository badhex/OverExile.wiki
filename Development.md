## Build from source

Use Rust 1.90 or newer. Clone the repository and run the build commands from its root. To reproduce a published build, check out the matching release tag first. [Source repository](https://github.com/badhex/OverExile) · [Published tags and downloads](https://github.com/badhex/OverExile/releases)

To work on an upcoming release, select its `dev/` branch. [Repository branches](https://github.com/badhex/OverExile/branches)

```sh
git clone https://github.com/badhex/OverExile.git
cd OverExile
```

### Linux

On Ubuntu, the bootstrap scripts obtain local development packages. Install a C/C++ compiler, CMake, pkg-config, and curl first.

```sh
./scripts/bootstrap-linux.sh
./scripts/build-kde-overlay.sh --bootstrap-local
./scripts/run.sh
```

The GTK backend uses GTK 3 and WebKitGTK 4.1. The KDE helper uses Qt 6.8 or newer, WebEngineQuick, WebChannel, LayerShellQt, and KDE GlobalAccel. [Development dependencies](https://github.com/badhex/OverExile/blob/main/docs/development.md)

### Package the Linux Flatpak

Install the release tools and GNOME Platform 51 from Flathub. Run the packaging and tray checks from the matching source tag. The Linux release job builds both the tarball and the Flatpak, then includes both in `SHA256SUMS`. [Dependencies and test setup](https://github.com/badhex/OverExile/blob/dev/0.5.7/docs/development.md#release-maintenance)

```sh
cargo build --release --locked --bin overexile
python3 scripts/package-release.py flatpak --version v0.5.7 --binary target/release/overexile --output dist
bash scripts/test-tray-controller.sh --flatpak dist/overexile-v0.5.7-linux-x86_64.flatpak
```

### Windows and macOS

On Windows, install the Microsoft C++ build tools and the WebView2 Evergreen Runtime. On macOS, install the Xcode command-line tools. Then build and open the standalone planner.

```sh
cargo build --locked --release
cargo run --locked --release -- --planner-only
```

## Run the checks

If you use the local Linux development packages, source `scripts/env.sh` first.

```sh
cargo test --locked --no-default-features --lib
cargo check --locked --all-targets
cargo test --locked
node --test tests/bridge.test.cjs tests/browser-import.test.cjs
python3 scripts/test-release.py
```

For the KDE native helper, run these additional checks on Linux.

```sh
./scripts/build-kde-overlay.sh
ctest --test-dir target/kde-overlay --output-on-failure
python3 native/kde-overlay/test_protocol.py
```

The development guide also lists the WebKit, compositor, file-picker, guide-import, and sign-in tests. These tests use separate browser profiles and display sessions. [Test procedures](https://github.com/badhex/OverExile/blob/main/docs/development.md#tests)

On Linux with Xvfb, GTK 3, and WebKitGTK 4.1 available to Python, run these checks from the repository root.

```sh
xvfb-run -a /usr/bin/python3 tests/bridge-webkit.py --current-toolbar-only
xvfb-run -a /usr/bin/python3 tests/bridge-webkit.py --tooltip-only
xvfb-run -a /usr/bin/python3 tests/bridge-webkit.py --game-guides-only
xvfb-run -a /usr/bin/python3 tests/bridge-webkit.py --poe1-only
xvfb-run -a /usr/bin/python3 tests/bridge-webkit.py --mobalytics-only
```

The toolbar check covers the square switch, Config section picker, guide buttons, and click-through. The tooltip check covers node matching and confirms that the visible card leaves game input available.

The game-guide check exercises both button locations, switching guides, and showing native game tooltips through the guide. It also checks **Ctrl+K** while both buttons are visible over the passive tree.

The PoE1 checks cover game selection and browser-library transfers. The Mobalytics checks exercise single-variant and full-guide imports, including progress and error messages.

## How the overlay works

| Component | Responsibility |
| --- | --- |
| Desktop capture | Take one game-window image after a manual key or mouse-button release or a burst of vertical wheel turns. Passives, Items, and Skills use the same pixels. |
| Tree matching | Map visible passives to public tree data and compare confirmed allocations with the selected build. |
| Planner bridge | Read Solved Exile’s selected build and measure the areas where the planner accepts input. |
| Desktop host | Follow the focused game when PoE1 and PoE2 are both open. Show its planner and route clicks in exposed areas to the game. |
| Native guide | Atomically update `OverExile.build` in PoE2’s watched directory with the selected passives, weapon sets, and skill gems. While waiting for the game, set the saved guide path for the single configured character or the named `--guide-character`. PoE2 draws planned passives. The desktop renderer draws off-build allocations, search matches, and Node power. |

OverExile verifies each downloaded public tree against its pinned SHA-256 digest. It supports PoE1 3.30 (revision 330) and PoE2 0.5.5 and 1.0 (revisions 5 and 100). It follows the active Solved Exile calculation, including converted and unsaved builds. [PoE1 passive tree data](https://github.com/grindinggear/skilltree-export) · [PoE2 passive tree data](https://github.com/grindinggear/poe2-skilltree-export) · [PoE2 Build Planner format](https://www.pathofexile.com/developer/docs/game#buildplanner)
