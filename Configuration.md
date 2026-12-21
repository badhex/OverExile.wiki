## Open OverExile settings

Select **Settings → OverExile** or click the **OverExile** version button in the upper-right bar. **Current character** controls [PoE2 character tracking and refresh](https://github.com/badhex/OverExile/wiki/Feature-tour#current-character-comparison). The **0.7.7 preview** uses this character for [Guidance](https://github.com/badhex/OverExile/wiki/Feature-tour#upgrade-guidance).

In the **0.7.7 preview**, **Show ascendancy card** displays the guide’s ascendancy and planned allocations when your ascendancy differs. A matching ascendancy keeps the wheel clear. Turn the setting off to hide the card for all builds.

In 0.6.x and earlier, the version button opens **Config → OverExile**. For the **Config** paths on this page, use **Settings** in 0.7.0. In the older layout, choose the control for your pane width.

| Wide pane | Narrow pane |
| --- | --- |
| Select **OverExile** immediately below **Notes** in the sidebar. | Open the **Config section** picker and choose **OverExile** immediately below **Notes**. |
| ![Config sidebar with OverExile selected below Notes.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/config-index-031.png) | ![Compact Config section picker with OverExile selected.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/config-picker-031.png) |

OverExile highlights the selected entry and its settings card. The **↻** button beside the version reopens the same profile and realm. When an update is ready, its tooltip names the version it will install. [Reload or update the overlay](https://github.com/badhex/OverExile/wiki/Updates-and-troubleshooting#reload-the-overlay)

Select **Report bug** in this section or the bug icon beside **Reload** to open the GitHub report form in your browser. [Report a problem](https://github.com/badhex/OverExile/wiki/Updates-and-troubleshooting#report-a-problem)

In **0.2.1**, open **OverExile** beside **Compare**. That version uses **Allocated: Off/On** for matching passives. Version 0.2.2 adds the color editors.

## Choose a language

OverExile 0.5.7 follows **Settings → Language** in Solved Exile. Choose the interface language to update OverExile’s controls, guide forms, and tray. The available languages are English, German, French, Spanish, Brazilian Portuguese, Russian, Japanese, Korean, Thai, Turkish, Simplified Chinese and Traditional Chinese.

Solved Exile’s game-data language controls item, gem and passive names. You can choose it independently of both the interface language and the PoE client language. Build names and guide authors’ notes keep their original text. For example, you can use French controls, English item names and a German game client. OverExile reads the game headings directly. The detector includes both Chinese scripts and the Turkish headings in PoE2.

## Adjust panel opacity

Open **Config → OverExile → Panel opacity**. To see the game through your character stats, set **Left panel** to **50%**. To dim several areas together, move **Global opacity**. Lowering it by 10 points takes panels at 55% and 74% to 45% and 64%. Each slider stops at 0% or 100%, and your profile saves the settings.

| Slider | Area it changes |
| --- | --- |
| **Left panel** | Character stats and the **Active skill** selector |
| **Right panel** | The Inspector |
| **Version bar** | The site’s version strip, including the OverExile and reload buttons when they appear there |
| **Build toolbar** | The row with the current build and its actions |
| **Section tabs** | The navigation row with **Tree**, **Items**, **Skills**, and **Config** |
| **Tree controls** | The controls over the passive tree, including node search and **Node power** |
| **Items guide**, **Skills guide**, **Guide buttons** | The gear comparison, gem comparison, and buttons that open them |
| **Game tree highlights and Node Power** | The paths, marks, and percentages OverExile draws. PoE2 sets the appearance of its native Build Planner hints. |
| **Tooltips**, **Dropdowns and menus**, **Notifications** | Planner tooltips, menus, and notices |

At **0%**, that area becomes transparent. To make everything visible again, open the OverExile system tray menu and select **Reset overlay opacity**. This returns all sliders to **100%**.

![Individual panel opacity controls with Left panel set to 70%.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/panel-opacity-048.png)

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

OverExile saves the colors and **Show allocated** in the planner profile. The numbered rings for [path guidance](https://github.com/badhex/OverExile/wiki/Feature-tour#path-guidance) stay gold regardless of these settings.

## Filter completed PoE2 passives

Enable **Config → OverExile → Hide allocated passives in the PoE2 in-game guide** to trim completed branches from `OverExile.build`. The switch defaults to **off**. Your Solved Exile build keeps its full tree and skill gems.

Open **Passive Skills** and release a key or finish a pan with the branch visible. Each unfinished branch keeps its first connection to the allocated tree. Where PoE2 already lights the path between spent nodes, the guide can omit those nodes. For a gap in the same weapon set, it keeps the endpoints needed to draw the connection. **Show allocated** controls the marks drawn by the desktop overlay. [Follow a build in PoE2](https://github.com/badhex/OverExile/wiki/Feature-tour#follow-a-build-in-poe2)

## Choose passive tooltips

Open **Config → OverExile → Solved Exile node tooltips** in the planner for the game you want to change. Turn a switch on to show Solved Exile’s build comparison when OverExile captures a matching passive’s tooltip. Turn it off to keep the in-game tooltip. The four switches are saved separately for PoE1 and PoE2. [Inspect a passive](https://github.com/badhex/OverExile/wiki/Feature-tour#inspect-an-unallocated-passive)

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

On KDE Wayland, a taskbar already covered by the fullscreen game stays covered when you click Solved Exile, including on successive clicks. Switching to another application releases that window ordering. To type in an Items or Skills guide, click its text field.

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
