## Open OverExile settings

Select the **OverExile** version button in the upper-right bar to open **Config → OverExile**. From **Config**, use the control for your pane width.

| Wide pane | Narrow pane |
| --- | --- |
| Select **OverExile** immediately below **Notes** in the sidebar. | Open the **Config section** picker and choose **OverExile** immediately below **Notes**. |
| ![Config sidebar with OverExile selected below Notes.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/config-index-031.png) | ![Compact Config section picker with OverExile selected.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/config-picker-031.png) |

OverExile highlights the selected entry and its settings card. The **↻** button beside the version reopens the same profile and realm. When an update is ready, its tooltip names the version it will install. [Reload or update the overlay](https://github.com/badhex/OverExile/wiki/Updates-and-troubleshooting#reload-the-overlay)

![OverExile 0.4.1 Config card with four highlight colors and four Solved Exile node tooltip switches.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/config-041.png)

In **0.2.1**, open **OverExile** beside **Compare**. That version uses **Allocated: Off/On** for matching passives. Version 0.2.2 adds the color editors.

## Change the highlight colors

| Field | Default | Meaning |
| --- | --- | --- |
| Needs allocation | `#00e5ff` | A planned passive or path still needs allocation. |
| Incorrect allocation | `#ff3545` | A verified allocation falls outside the build. |
| Allocated | `#68b8c4` | A verified allocation matches the build. |
| Search matches | `#ff6767` | A passive matches the tree search. |

1. Under **Highlight colors**, select the swatch for the mark you want to change.
2. Adjust its red, green, and blue sliders. You can also enter a six-digit hex value and press **Enter**.
3. To include matching nodes and paths on the tree, select **Show allocated**.
4. To restore all four default colors, select **Reset colors**.

![Red, Green, and Blue sliders expanded for the Needs allocation swatch.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/color-controls.png)

OverExile saves the colors and **Show allocated** in the planner profile.

## Choose passive tooltips

Open **Config → OverExile → Solved Exile node tooltips** in the planner for the game you want to change. Turn a switch on to show Solved Exile’s build comparison when you hover a matching passive. Turn it off to keep the in-game tooltip. The four switches are saved separately for PoE1 and PoE2.

| Switch | Default |
| --- | --- |
| Allocated in build | On |
| Unallocated outside build | Off |
| Unallocated in build | On |
| Allocated outside build | On |

## Choose the planner layout

Use Solved Exile’s **Classic** appearance and the **Passives** tab for a click-through game tree. **Atlas**, **Workstation**, and **Nostalgia** use the full planner. The toolbar switch changes between **Game tree** and **Planner** in Classic.

## Control visibility

The overlay normally stays visible over the game after focus moves to another monitor. On KDE Wayland, other applications and the system tray can cover it.

In fullscreen, opening or browsing the **Items guide** or **Skills guide** keeps PoE2 in focus and the desktop dock hidden. To type in a guide, click its text field.

| Desired behavior | Setting |
| --- | --- |
| Hide the overlay while you use another application | Launch with `--focus-only`. |
| Keep the overlay off until you need it | Select **Pause overlay** in the tray. Select **Show / resume** to bring it back. |
| Start each session hidden | Launch with `--start-paused`. |
| Edit a build in a normal window | Launch with `--planner-only`. |

## Realm, profile, and native guide

PoE1 and PoE2 have separate build libraries. In PoE2, **Live** and **PTR** keep separate planner state. OverExile remembers the last selected PoE2 realm. Use `--planner-realm live` or `--planner-realm ptr` to choose the starting PoE2 realm.

OverExile keeps its web profile in the operating system’s local application data directory. Use `--data-dir PATH` to choose another directory. On Linux, the Qt and GTK backends keep separate browser stores.

OverExile can write `OverExile.build` to PoE2’s `BuildPlanner` directory. Use `--build-planner PATH` to specify that directory. Use `--no-native-guide` for desktop comparison alone. [Command line](https://github.com/badhex/OverExile/wiki/Command-line)
