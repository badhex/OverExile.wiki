## Build from source

Use Rust 1.90 or newer. To build the published 0.4.1 version, clone its tag and run the build commands from the repository root. [0.4.1 source](https://github.com/badhex/OverExile/tree/v0.4.1)

```sh
git clone --branch v0.4.1 https://github.com/badhex/OverExile.git
cd OverExile
```

### Linux

On Ubuntu, the bootstrap scripts obtain local development packages. Install a C/C++ compiler, CMake, pkg-config, and curl first.

```sh
./scripts/bootstrap-linux.sh
./scripts/build-kde-overlay.sh --bootstrap-local
./scripts/run.sh
```

The GTK backend uses GTK 3 and WebKitGTK 4.1. The KDE helper uses Qt 6.8 or newer, WebEngineQuick, WebChannel, LayerShellQt, and KDE GlobalAccel. [0.4.1 development dependencies](https://github.com/badhex/OverExile/blob/v0.4.1/docs/development.md)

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

The development guide also lists the WebKit, compositor, file-picker, guide-import, and sign-in tests. These tests use separate browser profiles and display sessions. [0.4.1 test procedures](https://github.com/badhex/OverExile/blob/v0.4.1/docs/development.md#tests)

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
| Desktop capture | Read rendered pixels from the game window through operating-system APIs. |
| Tree matching | Map visible passives to public tree data and compare confirmed allocations with the selected build. |
| Planner bridge | Read Solved Exile’s selected build and measure the areas where the planner accepts input. |
| Desktop host | Follow the focused game when PoE1 and PoE2 are both open. Show its planner and route clicks in exposed areas to the game. |
| Native guide | Write the optional `OverExile.build` file in PoE2’s `BuildPlanner` directory. |

The first-run graph download checks the pinned public tree against its SHA-256 digest. The release pins the PoE1 3.30 tree and the PoE2 0.5.5 tree. [PoE1 passive tree data](https://github.com/grindinggear/skilltree-export) · [PoE2 passive tree data](https://github.com/grindinggear/poe2-skilltree-export) · [PoE2 Build Planner format](https://www.pathofexile.com/developer/docs/game#buildplanner)
