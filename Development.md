## Build from source

Use Rust 1.90 or newer. Clone the source repository and run the following commands from its root. For a published release, select its Git tag before building. [Source repository](https://github.com/badhex/OverExile) · [Release tags](https://github.com/badhex/OverExile/tags)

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

The GTK backend uses GTK 3 and WebKitGTK 4.1. The KDE helper uses Qt 6.8 or newer, WebEngineQuick, WebChannel, LayerShellQt, and KDE GlobalAccel. For exact module and package names, see the [development guide](https://github.com/badhex/OverExile/blob/main/docs/development.md).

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

The development guide also lists the WebKit, compositor, file-picker, guide-import, and sign-in tests. These tests use separate browser profiles and display sessions. [Detailed test procedures](https://github.com/badhex/OverExile/blob/main/docs/development.md#tests)

On Linux with Xvfb, GTK 3, and WebKitGTK 4.1 available to Python, run these checks from the repository root.

```sh
xvfb-run -a /usr/bin/python3 tests/bridge-webkit.py --current-toolbar-only
xvfb-run -a /usr/bin/python3 tests/bridge-webkit.py --tooltip-only
xvfb-run -a /usr/bin/python3 tests/bridge-webkit.py --game-guides-only
```

The toolbar check covers the square switch, Config section picker, guide buttons, and click-through. The tooltip check covers node matching and confirms that the visible card leaves game input available.

The game-guide check exercises both button locations, switching guides, and showing native game tooltips through the guide. It also checks **Ctrl+K** while both buttons are visible over the passive tree.

## How the overlay works

| Component | Responsibility |
| --- | --- |
| Desktop capture | Read rendered pixels from the game window through operating-system APIs. |
| Tree matching | Map visible passives to public tree data and compare confirmed allocations with the selected build. |
| Planner bridge | Read Solved Exile’s selected build and measure the areas where the planner accepts input. |
| Desktop host | Show the planner and highlights over PoE2. Route clicks in exposed areas to the game. |
| Native guide | Write the optional `OverExile.build` file in the game’s `BuildPlanner` directory. |

The first-run graph download uses pinned public tree data and a SHA-256 integrity check. OverExile uses screen pixels and public metadata for comparison. [GGG passive tree data](https://github.com/grindinggear/poe2-skilltree-export) · [GGG Build Planner format](https://www.pathofexile.com/developer/docs/game#buildplanner)
