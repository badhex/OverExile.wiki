## Open OverExile settings

Select the **OverExile** version button in the upper-right bar to open **Config → OverExile**. From **Config**, use the control for your pane width.

| Wide pane | Narrow pane |
| --- | --- |
| Select **OverExile** immediately below **Notes** in the sidebar. | Open the **Config section** picker and choose **OverExile** immediately below **Notes**. |
| ![Config sidebar with OverExile selected below Notes.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/config-index-031.png) | ![Compact Config section picker with OverExile selected.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/config-picker-031.png) |

OverExile highlights the selected entry and its settings card. The **↻** button beside the version reopens the same profile and realm. When an update is ready, its tooltip names the version it will install. [Reload or update the overlay](https://github.com/badhex/OverExile/wiki/Updates-and-troubleshooting#reload-the-overlay)

![OverExile 0.4.5 Config card showing Needs allocation (PoE1 only), the other highlight colors, and the four passive tooltip switches.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/config-045.png)

In **0.2.1**, open **OverExile** beside **Compare**. That version uses **Allocated: Off/On** for matching passives. Version 0.2.2 adds the color editors.

## Change the highlight colors

| Field | Default | Applies to | Meaning |
| --- | --- | --- | --- |
| Needs allocation (PoE1 only) | `#00e5ff` | PoE1 planned paths | A planned passive still needs a point. |
| Incorrect allocation | `#ff3545` | Both games | A verified allocation falls outside the build. |
| Allocated | `#68b8c4` | Both games | The allocation matches the build and **Show allocated** is on. |
| Search matches | `#ff6767` | Both games | A passive matches the tree search. |

PoE2 chooses the color of its native planned-passive hints. To see them, open **Passive Skills → Build Planner** and check that **Active Build** shows **OverExile**. [PoE2 setup](https://github.com/badhex/OverExile/wiki/Feature-tour#follow-a-build-in-poe2)

1. Under **Highlight colors**, select the swatch for the mark you want to change.
2. Adjust its red, green, and blue sliders. You can also enter a six-digit hex value and press **Enter**.
3. To include matching nodes and paths on the tree, select **Show allocated**.
4. To restore all four default colors, select **Reset colors**.

![The Needs allocation (PoE1 only) swatch with its hex field and expanded red, green, and blue sliders.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/color-controls-045.png)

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

OverExile writes the selected build and stage to `OverExile.build` in PoE2’s watched `BuildPlanner` directory. Use `--build-planner PATH` to point it at another game installation. If you launch with `--no-native-guide` or OverExile cannot write the file, the desktop overlay draws the planned path using its saved color. [Command line](https://github.com/badhex/OverExile/wiki/Command-line)

PoE2 writes the per-character guide list to `[UI] active_builds` in `poe2_production_Config.ini` when it closes. While waiting for the game, OverExile sets the saved guide for the sole listed character or the one named with `--guide-character "CharacterName"`. PoE2 reads the choice on the next launch. To switch during play, use the in-game **Build Planner**.
