OverExile brings the Solved Exile build planner into Path of Exile 1 (PoE1) and Path of Exile 2 (PoE2). Each game has its own planner and build library. This wiki covers features through version 0.5.0. [Download the latest published release](https://github.com/badhex/OverExile/releases/latest)

## Get started

1. [Install OverExile for your platform](https://github.com/badhex/OverExile/wiki/Installation).
2. Start OverExile with `--planner-only` to open the planner without live screen capture. For the live overlay, start the game and OverExile. If both games are open, focus the one you want.
3. Open **Builds** in the matching planner and select or import a build.
4. Open the game’s passive tree and choose **Game tree**. In PoE1, OverExile draws the planned path. In PoE2, check that **Build Planner → Active Build** shows **OverExile** to see the passives to take.

## New in 0.5.0

- Panel opacity lets the game show through in both Config and Game tree. Try **Left panel** at 50% to keep your stats and the game visible together. [Adjust panel opacity](https://github.com/badhex/OverExile/wiki/Configuration#adjust-panel-opacity)
- Opening the passive tree gives the game 650 ms to draw the panel before OverExile captures it. This helps the first key or mouse-button release bring up the overlay even when the tree opens slowly. [When the overlay refreshes](https://github.com/badhex/OverExile/wiki/Feature-tour#when-the-overlay-refreshes)

[0.5.0 release notes](https://github.com/badhex/OverExile/blob/8897d3de20234eeb8cced7e757a55724e5eeb3be7d42b26b9f804784a400ffab/docs/releases/v0.5.0.md)

## New in 0.4.8

- Adjust the left panel, Inspector, version bar, build toolbar, section tabs, and tree controls independently in **Config → OverExile → Panel opacity**. [Adjust panel opacity](https://github.com/badhex/OverExile/wiki/Configuration#adjust-panel-opacity)
- Select **Trade** beside **Copy** on an item in the planner or the in-game Items guide. Your browser opens the official trade search for that item and league. [Search for an item on trade](https://github.com/badhex/OverExile/wiki/Feature-tour#search-for-an-item-on-trade)
- Live overlays now refresh from a single game capture after a key or mouse-button release, or after wheel zoom settles. Hovering over a tooltip takes no screenshot. [When the overlay refreshes](https://github.com/badhex/OverExile/wiki/Feature-tour#when-the-overlay-refreshes)
- **Node power** redraws after a passive edit finishes and when you return from **Planner** to **Game tree**. Opening the left panel’s **Active skill** dropdown keeps the game visible through the center. On KDE, interacting with the planner preserves fullscreen taskbar visibility. [Tree controls](https://github.com/badhex/OverExile/wiki/Feature-tour#find-a-passive-or-compare-its-effect)
- PoE2 can recognize spent passives under its native guide highlight, including when the saved build uses an older tree layout. The guide keeps the connectors needed to reach unfinished branches. [Filter completed PoE2 passives](https://github.com/badhex/OverExile/wiki/Configuration#filter-completed-poe2-passives)

[0.4.8 release notes](https://github.com/badhex/OverExile/blob/main/docs/releases/v0.4.8.md)

## Recent releases

| Version | What changed |
| --- | --- |
| 0.4.7 | The PoE2 guide trims long spent paths and keeps the connections to unfinished branches for each weapon set. [Release notes](https://github.com/badhex/OverExile/releases/tag/v0.4.7) |
| 0.4.6 | The native **OverExile** Gemcutting filter shows the selected skill set and supports. Config adds a switch for hiding spent passives in the in-game guide. [Release notes](https://github.com/badhex/OverExile/releases/tag/v0.4.6) |
| 0.4.5 | The PoE2 Build Planner follows the build and stage selected in Solved Exile. [Release notes](https://github.com/badhex/OverExile/releases/tag/v0.4.5) |
| 0.4.4 | Open the Skills guide beside Gemcutting. Skill groups stack vertically, and long names wrap. The game tree follows converted and unsaved builds. [Release notes](https://github.com/badhex/OverExile/releases/tag/v0.4.4) |
| 0.4.3 | Introduced `--safe` for refreshing overlays on key or mouse-button release. On KDE Wayland, the app waits in the tray when displays disconnect. [Release notes](https://github.com/badhex/OverExile/releases/tag/v0.4.3) |
| 0.4.2 | Track one source guide per saved build and apply updates from the planner toolbar. [Guide updates](https://github.com/badhex/OverExile/wiki/Builds-and-imports#track-guide-updates) |

## New in 0.4.5

- Your PoE2 character can follow the build and stage selected in Solved Exile through a single native guide, **OverExile**. Switching stages updates the file, including weapon-set assignments. [Follow a build in PoE2](https://github.com/badhex/OverExile/wiki/Feature-tour#follow-a-build-in-poe2)
- **Needs allocation (PoE1 only)** identifies the planned-path color in Config. OverExile can show off-build allocations, matching allocations, search results, and Node power in both games. [Highlight colors](https://github.com/badhex/OverExile/wiki/Configuration#change-the-highlight-colors)
- OverExile recognizes the early PoE2 tree with both Weapon Set rows visible before the Ascendancy Points row appears. [Tree recognition](https://github.com/badhex/OverExile/wiki/Feature-tour#poe2-paths-and-tree-recognition)

## New in 0.4.1

- In PoE2, planned paths can cross the **Controlled Metamorphosis Diamond** radius. Red marks follow allocated connections through bright clusters. The overlay stays open when a tooltip covers the **Weapon Set** controls and the **Passive Skills** title remains visible. [PoE2 passive-tree changes](https://github.com/badhex/OverExile/wiki/Feature-tour#poe2-paths-and-tree-recognition)
- Import a Mobalytics **Conquerors of Wraeclast** guide as one build with all its stages or as a single variant. Both use the passive tree version Solved Exile expects. The importer shows progress and keeps errors visible. [Import a guide](https://github.com/badhex/OverExile/wiki/Builds-and-imports#import-a-guide-by-url)
- The **Items guide** and **Skills guide** buttons keep their labels when a guide is open. [Guide locations and full-screen examples](https://github.com/badhex/OverExile/wiki/Feature-tour#compare-items-and-skills-in-game)

For an existing installation, use **Check for updates** in the tray. [Install an update](https://github.com/badhex/OverExile/wiki/Updates-and-troubleshooting#install-an-update)

## New in 0.4.0

Version 0.4.0 added PoE1 support, including mastery highlights, gear and gem guides in **Inventory**, and PoE1 Path of Building imports. It also added four passive-tooltip settings per game and an update indicator beside the version button. [Tooltip settings](https://github.com/badhex/OverExile/wiki/Configuration#choose-passive-tooltips) · [0.4.0 release notes](https://github.com/badhex/OverExile/releases/tag/v0.4.0)

## New in 0.3.2

- Open **Skills** and **Inventory** together. Both guide buttons stay visible. Select either button to show its guide in the space between the panels. [Find the guide buttons](https://github.com/badhex/OverExile/wiki/Feature-tour#compare-items-and-skills-in-game)
- The **Items guide** opens with **Stash** collapsed. Expand it to scroll through equipped items and spare gear together. [Browse equipment and Stash](https://github.com/badhex/OverExile/wiki/Feature-tour#browse-equipment-and-stash)
- Hover an item or gem in PoE2 to read its tooltip through either guide. Clicks in the empty areas of the translucent frame reach the game. [Read in-game tooltips](https://github.com/badhex/OverExile/wiki/Feature-tour#read-in-game-tooltips)
- Browsing a guide keeps fullscreen PoE2 in focus. Click a guide text field to type into it. [Fullscreen and keyboard focus](https://github.com/badhex/OverExile/wiki/Configuration#control-visibility)

[0.3.2 downloads and release notes](https://github.com/badhex/OverExile/releases/tag/v0.3.2)

## New in 0.3.1

- Hover a highlighted, unallocated passive in **Game tree** to see how it changes your build. Click the node as usual to allocate it in PoE2. [Read a passive tooltip](https://github.com/badhex/OverExile/wiki/Feature-tour#inspect-an-unallocated-passive)
- Follow highlighted paths closer to the resource globes, flasks, skill bars, and upper-right passive-tree controls. [Where highlights appear](https://github.com/badhex/OverExile/wiki/Feature-tour#where-highlights-appear)
- Use the square **Game tree** switch beside **Compare** on Solved Exile’s updated toolbar. The **Items guide** and **Skills guide** buttons open the matching guide, and transparent space passes clicks to PoE2. [Compare gear and gems in game](https://github.com/badhex/OverExile/wiki/Feature-tour#compare-items-and-skills-in-game)
- Open **Config** and select **OverExile** below **Notes**. In a narrow pane, choose it from the section picker. [Find the settings and highlight colors](https://github.com/badhex/OverExile/wiki/Configuration#open-overexile-settings)

[0.3.1 downloads and release notes](https://github.com/badhex/OverExile/releases/tag/v0.3.1)

## New in 0.3.0

Version 0.3.0 introduced the in-game comparison guides, guide imports with loadouts, and the reload control. [0.3.0 release notes](https://github.com/badhex/OverExile/blob/main/docs/releases/v0.3.0.md)

- Compare the build’s gear or gems with your character from the game’s **Inventory** or **Skills** panel. [In-game Items and Skills guides](https://github.com/badhex/OverExile/wiki/Feature-tour#compare-items-and-skills-in-game)
- Import a full guide as one build and switch between its published stages. [Guide import support by site](https://github.com/badhex/OverExile/wiki/Builds-and-imports#guide-import-support-by-site)
- Search the Library for PoE2 builds, retry a saved build, or open a Live build from the PTR. [Open a saved build](https://github.com/badhex/OverExile/wiki/Builds-and-imports#open-a-saved-build)
- Reopen the overlay with the same profile and realm from the version bar. [Reload the overlay](https://github.com/badhex/OverExile/wiki/Updates-and-troubleshooting#reload-the-overlay)

## Find a task

| I want to… | Go to |
| --- | --- |
| Install the right archive and check its checksum | [Installation](https://github.com/badhex/OverExile/wiki/Installation) |
| Read the highlights, compare trees, or see Node power | [Feature tour](https://github.com/badhex/OverExile/wiki/Feature-tour) |
| Adjust panel opacity, change highlight colors, or switch realms | [Configuration](https://github.com/badhex/OverExile/wiki/Configuration) |
| Import a guide, a build file, or my browser library | [Builds and imports](https://github.com/badhex/OverExile/wiki/Builds-and-imports) |
| Launch the standalone planner or inspect game detection | [Command line](https://github.com/badhex/OverExile/wiki/Command-line) |
| Use the tray, install an update, or diagnose missing highlights | [Updates and troubleshooting](https://github.com/badhex/OverExile/wiki/Updates-and-troubleshooting) |
| Build from source and run the project checks | [Development](https://github.com/badhex/OverExile/wiki/Development) |
