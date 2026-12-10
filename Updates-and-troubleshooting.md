## Use the system tray

OverExile keeps a tray icon while the game is closed. On macOS, look in the menu bar. Linux requires a StatusNotifierItem tray host, such as KDE Plasma.

| Tray control | Use it to… |
| --- | --- |
| **Show / resume** | Resume a paused or collapsed overlay. Open **Passives** for the tree, or open **Inventory** or **Skills** for its guide button. |
| **Pause overlay** | Hide the overlay until you resume it. |
| **Check for updates** | Check for a stable release for your platform. |
| **Automatic updates** | Save your preference for automatic checks and restarts. |
| **Install update and restart** | Apply a downloaded release and restart OverExile. Save your build first. |
| **Open release page** | Open the release downloads in your browser. |
| **Quit OverExile** | Close the desktop companion. |

## Reload the overlay

Select **↻ Reload OverExile** beside the **OverExile** version in the upper-right bar. It closes and reopens the overlay with the same profile and realm. If the planner asks about unsaved changes, select **Stay** to keep editing or **Leave** to continue the reload.

If **Retry** still appears after you sign in, save any planner edits and reload the overlay. Open **Builds → My builds** and select your cloud build again. [Saved build controls](https://github.com/badhex/OverExile/wiki/Builds-and-imports#open-a-saved-build)

## Install an update

A complete managed installation checks at startup and every six hours by default. The updater checks the archive against `SHA256SUMS` and the GitHub asset digest when available.

1. Save any planner edits.
2. Select **Check for updates** in the tray.
3. Once the download finishes, select **Install update and restart**. The planner also offers **OverExile update ready · restart**.
4. After the restart, check for **OverExile v0.3.2** in the planner’s upper-right bar. The command-line check prints `OverExile 0.3.2`. [Version command for each platform](https://github.com/badhex/OverExile/wiki/Command-line)

Automatic restarts wait for an idle overlay and saved planner edits. Sign-in also postpones a restart. The standalone planner requires an explicit restart. If the new app fails to start, the updater restores the previous release. If the new app runs without confirming startup, the updater retains both releases and reports the result.

For a source build, a modified installation, or an archive without an updater, download the next release manually. Extract it into a separate writable folder. Saved builds and profiles live outside the installation folder. [Installation](https://github.com/badhex/OverExile/wiki/Installation)

## Troubleshoot by symptom

| Symptom | What to check |
| --- | --- |
| **The tray icon is present, but the overlay is hidden.** | Restore the game window and select **Show / resume**. Open **Passives**, **Inventory**, or **Skills**. With `--focus-only`, focus PoE2 or OverExile. |
| **The planner opens, but there are no marks.** | Select a build, choose **Classic → Passives**, then switch to **Game tree**. Version 0.3.2 uses the public PoE2 0.5.5 graph, Solved Exile tree version 5. |
| **I see PoE2’s passive tooltip instead of the build stats.** | Focus PoE2. In **Game tree**, hover a highlighted, unallocated passive from your build or tree search. PoE2 keeps its own tooltip if OverExile cannot match the node. [Inspect an unallocated passive](https://github.com/badhex/OverExile/wiki/Feature-tour#inspect-an-unallocated-passive) |
| **The Game tree switch is missing on the updated toolbar.** | Check the OverExile version in the upper-right bar. Versions 0.3.1 and later support the updated toolbar. In **Classic**, open **Passives** and look beside **Compare**. [Install an update](#install-an-update) |
| **I cannot find the Items or Skills guide button.** | Use PoE2’s mouse-and-keyboard layout. In **Inventory**, look just below the gold total at the left edge. In **Skills**, look at the same height on the right edge. Both buttons stay visible when both panels are open. [Guide locations](https://github.com/badhex/OverExile/wiki/Feature-tour#compare-items-and-skills-in-game) |
| **I can see equipped items but cannot find the build’s spare gear.** | Expand **Stash** in the Items guide. Scroll over an item or drag the shared scrollbar to see more rows. [Equipment and Stash](https://github.com/badhex/OverExile/wiki/Feature-tour#browse-equipment-and-stash) |
| **A guide covers the place where a game tooltip normally opens.** | Hover the item or gem in PoE2. In 0.3.2 its tooltip shows through the overlapping part of either guide. [Read in-game tooltips](https://github.com/badhex/OverExile/wiki/Feature-tour#read-in-game-tooltips) |
| **Marks vanish after a large zoom or pan.** | Give OverExile time to match the visible passives again. At an extreme starting zoom, zoom out one step. |
| **A tooltip or side panel covers some highlights.** | Move the pointer or close the covering panel. OverExile clips highlights at the tooltip and HUD boundaries. |
| **My saved build is missing.** | Check **Live** versus **PTR** and the active build in **Builds**. On Linux, reconnect your build after changing between GTK and Qt. [Builds and imports](https://github.com/badhex/OverExile/wiki/Builds-and-imports) |
| **A guide URL does not load.** | Open **Import a guide** and select **?**. Use a public HTTPS link to an individual PoE2 guide or build share. [Supported links by site](https://github.com/badhex/OverExile/wiki/Builds-and-imports#guide-import-support-by-site) |
| **A PoE2 Vault build imports with an empty passive tree.** | Open **Notes** for the guide’s suggested route. PoE2 Vault publishes those recommendations as text. |
| **The guide button asks for a planner panel in Workstation.** | Open the in-game passive tree. In Workstation, select **Add panel**, then **Gear** for the Items guide or **Skills** for the Skills guide. |
| **A Windows runtime DLL is missing or macOS cannot capture the game.** | Follow your platform’s runtime or screen-recording steps. [Installation](https://github.com/badhex/OverExile/wiki/Installation) |
| **No file picker appears on KDE.** | Check the Qt Quick Controls, Dialogs, and Templates packages listed in the release’s `RUNTIME.md`. |
| **Sign-in asks whether to leave the page.** | On KDE, select **Stay** to keep the draft open or **Leave** to reload after linking the account. |
| **The update action is unavailable.** | Finish sign-in, then check the tray status. For an incomplete or modified install, download a fresh archive. |

## Report a problem

Include the OverExile version, operating system, desktop session, game patch, and steps that reproduce the problem. On Linux, include your overlay backend. Use `--inspect` to check game detection. Review any screenshot or log for private information before attaching it. [Command line](https://github.com/badhex/OverExile/wiki/Command-line) · [Bug report](https://github.com/badhex/OverExile/issues/new?template=bug_report.md)
