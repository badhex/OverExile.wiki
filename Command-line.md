Run commands from the extracted release folder. For file paths that contain spaces, enclose the path in quotes.

| Platform | Show the installed version | Show the available flags |
| --- | --- | --- |
| Linux | `./overexile --version` | `./overexile --help` |
| Windows PowerShell | `.\overexile.exe --version` | `.\overexile.exe --help` |
| macOS | `./OverExile.app/Contents/MacOS/overexile --version` | `./OverExile.app/Contents/MacOS/overexile --help` |

For version 0.3.1, the version command prints `OverExile 0.3.1`. It exits before opening the planner.

## Examples

Open the standalone planner on Linux, even while PoE2 is closed.

```sh
./overexile --planner-only
```

Import a saved browser library from PowerShell. Quit any running OverExile session first.

```powershell
.\overexile.exe --import-builds "$HOME\Downloads\overexile-local-builds.json"
```

Inspect window detection on macOS while the game is running.

```sh
./OverExile.app/Contents/MacOS/overexile --inspect
```

Open the PTR planner in a separate local profile on Linux.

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
| `--focus-only` | Hide the overlay when both PoE2 and OverExile lose focus. |
| `--preview` | Use focus-independent visibility. This compatibility flag selects the normal visibility behavior. |
| `--backend auto`, `--backend qt`, `--backend gtk` | Select the Linux overlay backend. Automatic selection uses the KDE helper on supported KDE Wayland sessions. |
| `--start-paused` | Start with the overlay paused. Resume it from the tray. |
| `--no-auto-update` | Disable automatic checks and restarts for this launch. Manual checks remain available. |
| `--planner-realm live` or `--planner-realm ptr` | Choose the starting Solved Exile realm. |
| `--data-dir PATH` | Use this directory for application data and the web profile. |
| `--import-builds FILE` | Merge one saved browser-companion export. |
| `--firefox-profile PATH` | Select a Firefox profile to import. Choose this or `--import-builds` for one launch. |
| `--reimport` | Refresh local saved builds from Firefox. |
| `--build-planner PATH` | Specify PoE2’s optional native guide directory. |
| `--no-native-guide` | Skip writing the native guide. Desktop comparison still works. |
| `--tree-data PATH` | Read public passive-tree metadata from the specified file. |
| `--inspect` | Report the game target, import count, public graph status, and native guide availability, then exit. |
| `--capture PATH` | Save a diagnostic image of the detected game window, then exit. Use a PNG filename. |

In a Linux source checkout, `./scripts/run.sh` accepts the same flags. For a capture or log you plan to share publicly, remove character names and other personal details first. [Development](https://github.com/badhex/OverExile/wiki/Development) · [Troubleshooting](https://github.com/badhex/OverExile/wiki/Updates-and-troubleshooting)
