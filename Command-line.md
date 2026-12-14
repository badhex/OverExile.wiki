For native archives, run commands from the extracted release folder. Flatpak commands work from any directory. For file paths that contain spaces, enclose the path in quotes.

| Platform | Show the installed version | Show the available flags |
| --- | --- | --- |
| Linux Flatpak | `flatpak run io.github.badhex.OverExile --version` | `flatpak run io.github.badhex.OverExile --help` |
| Linux native archive | `./overexile --version` | `./overexile --help` |
| Windows PowerShell | `.\overexile.exe --version` | `.\overexile.exe --help` |
| macOS | `./OverExile.app/Contents/MacOS/overexile --version` | `./OverExile.app/Contents/MacOS/overexile --help` |

The version command prints the installed OverExile version and exits before opening the planner.

## Examples

Open the standalone planner on Linux, Windows, or macOS. This mode skips game screen capture and works with the game closed.

```sh
./overexile --planner-only
```

In PowerShell, run `.\overexile.exe --planner-only`. On macOS, run `./OverExile.app/Contents/MacOS/overexile --planner-only` from the folder that contains the app.

Import a saved browser library from PowerShell. Quit any running OverExile session first.

```powershell
.\overexile.exe --import-builds "$HOME\Downloads\overexile-local-builds.json"
```

Inspect window detection on macOS while the game is running.

```sh
./OverExile.app/Contents/MacOS/overexile --inspect
```

Open the PoE2 PTR planner in a separate local profile on Linux.

```sh
./overexile --planner-only --planner-realm ptr --data-dir "$HOME/OverExile-PTR"
```

<a name="flags-in-022"></a>

## Launch flags

| Flag | Effect |
| --- | --- |
| `--help`, `-h` | Print the supported launch flags and exit. |
| `--version`, `-V` | Print the installed app version and exit. |
| `--planner-only` | Open the full planner in a normal window. |
| `--safe` | Accepted for existing shortcuts. Input-triggered capture is the default on every launch. A key or mouse-button release or vertical wheel turn in the game or overlay refreshes Passives, Items, and Skills. [Capture timing and tree dragging](https://github.com/badhex/OverExile/wiki/Feature-tour#when-the-overlay-refreshes) |
| `--focus-only` | Hide the overlay when both the active game and OverExile lose focus. |
| `--preview` | Use focus-independent visibility. This compatibility flag selects the normal visibility behavior. |
| `--backend auto`, `--backend qt`, `--backend gtk` | Select the Linux overlay backend. Automatic selection uses the KDE helper on supported KDE Wayland sessions. |
| `--start-paused` | Start with the overlay paused. Resume it from the tray. |
| `--no-auto-update` | Disable automatic checks and restarts for this launch. Manual checks remain available. |
| `--planner-realm live` or `--planner-realm ptr` | Choose the starting PoE2 realm. PoE1 uses its own planner. |
| `--data-dir PATH` | Use this directory for application data and the web profile. |
| `--import-builds FILE` | Merge one saved browser-companion export. |
| `--firefox-profile PATH` | Select a Firefox profile to import. Choose this or `--import-builds` for one launch. |
| `--reimport` | Refresh local saved builds from Firefox. |
| `--build-planner PATH` | Write `OverExile.build` to the specified PoE2 BuildPlanner directory. Use the folder watched by the game installation you play. |
| `--guide-character NAME` | Prepare the saved native guide selection for this PoE2 character. Use this for a new character or to target one of several saved characters. |
| `--no-native-guide` | Use overlay highlights for planned PoE2 passives and skip native file updates. |
| `--tree-data PATH` | Supply a pinned PoE2 tree export. OverExile follows the build’s calculated revision, including PoE2 0.5.5 (5) and 1.0 (100). |
| `--poe1-tree-data PATH` | Use a local copy of the pinned PoE1 passive tree (3.30, revision 330). |
| `--inspect` | Report the game target, import count, public graph status, and native guide availability, then exit. |
| `--capture PATH` | Save a diagnostic image of the detected game window, then exit. Use a PNG filename. |

In a Linux source checkout, `./scripts/run.sh` accepts the same flags. For a capture or log you plan to share publicly, remove character names and other personal details first. [Development](https://github.com/badhex/OverExile/wiki/Development) · [Troubleshooting](https://github.com/badhex/OverExile/wiki/Updates-and-troubleshooting)
