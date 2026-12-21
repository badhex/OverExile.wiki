## Use the system tray

OverExile keeps a tray icon while the game is closed. On macOS, look in the menu bar. Linux requires a StatusNotifierItem tray host, such as KDE Plasma.

| Tray control | Use it to… |
| --- | --- |
| **Show / resume** | Resume a paused or collapsed overlay. Open the passive tree, PoE1 **Inventory**, or PoE2 **Inventory** or **Skills**. PoE2 **Gemcutting** uses the game’s **OverExile** filter. |
| **Pause overlay** | Hide the overlay until you resume it. |
| **Reset overlay opacity** | Restore every opacity slider to 100%, including the guides and tree highlights. |
| **Check for updates** | Check for a stable release for your platform. |
| **Automatic updates** | Save your preference for automatic checks and restarts. |
| **Install update and restart** | Apply a downloaded release and restart OverExile. Save your build first. |
| **Open release page** | Open the release downloads in your browser. |
| **Quit OverExile** | Close the desktop companion. |

## Reload the overlay

Select **↻ Reload OverExile** beside the **OverExile** version in the upper-right bar. It reopens the overlay with the same profile and realm. When a verified update is ready, the button shows an indicator and its tooltip names the new version. Selecting it installs the update. If Solved Exile asks about unsaved changes, **Stay** keeps the draft open and the update ready. **Leave** continues the restart.

If **Retry** still appears after you sign in, save any planner edits and reload the overlay. Open **Builds → My builds** and select your cloud build again. [Saved build controls](https://github.com/badhex/OverExile/wiki/Builds-and-imports#open-a-saved-build)

## Install an update

For the Linux Flatpak, quit OverExile, download the newer bundle, and install it over the previous version to retain your profile. [Flatpak installation](https://github.com/badhex/OverExile/wiki/Installation#linux-flatpak)

A complete managed archive installation checks at startup and every six hours by default. The updater checks the archive against `SHA256SUMS` and the GitHub asset digest when available.

1. Save any planner edits.
2. Select **Check for updates** in the tray.
3. Once the download finishes, select **Install update and restart** in the tray, or select the **↻** update indicator beside the planner’s OverExile version.
4. After the restart, check the version in the planner’s upper-right bar against the update you installed. To check a specific executable, run its version command. [Version command for each platform](https://github.com/badhex/OverExile/wiki/Command-line)

Automatic restarts wait for an idle overlay and saved planner edits. Sign-in also postpones a restart. The standalone planner requires an explicit restart. If the new app fails to start, the updater restores the previous release. If the new app runs without confirming startup, the updater retains both releases and reports the result.

Starting with 0.4.0, an older copy launched from another folder can open the newest compatible installation verified for your OS account. It keeps the shortcut’s profile and launch options. A separate executable built before this feature needs one in-place update to gain this behavior.

For a source build, a modified installation, or an archive without an updater, download the next release manually. Extract it into a separate writable folder. Saved builds and profiles live outside the installation folder. [Installation](https://github.com/badhex/OverExile/wiki/Installation)

## Troubleshoot by symptom

| Symptom | What to check |
| --- | --- |
| **The tray icon is present, but the overlay is hidden.** | Restore the game and select **Show / resume**. Open a supported panel. If it is already open, release a key or turn the wheel in the game to trigger a capture. With `--focus-only`, focus the game or OverExile. On macOS, check **Input Monitoring**. [First launch](https://github.com/badhex/OverExile/wiki/Installation#first-launch) |
| **The guidance card is missing or paused.** | In OverExile 0.7.6 or later, select a guide stage with main-tree passives, open **Passives** and choose **Game tree**. If the card says **Guidance paused**, choose **DPS**, **Defenses** or **Best of both** to resume. [Path guidance](https://github.com/badhex/OverExile/wiki/Feature-tour#path-guidance) |
| **The card lists more points than I see gold rings.** | OverExile numbers up to five steps at a time. Pan to bring the next branch into view and release the mouse. If the cost says **Up to**, also pan over your allocated passives so OverExile can check them. |
| **An off-build recommendation turns red after I take it.** | The switch changes the suggested route. Red still marks allocations outside your guide. Choose **On build** to stay within the selected stage. |
| **PoE2 shows no planned passives or the wrong stage.** | In Solved Exile, select a build and a stage with allocated passives. Open **Passive Skills → Build Planner** in PoE2. Set **Active Build** to **OverExile** and check the build name in its description. If you use `--build-planner PATH`, point it at the `BuildPlanner` directory watched by the running game. [PoE2 setup](https://github.com/badhex/OverExile/wiki/Feature-tour#follow-a-build-in-poe2) |
| **Changing Needs allocation has no visible effect in PoE2.** | PoE2 supplies its native guide colors. The **Needs allocation (PoE1 only)** swatch is for OverExile’s planned-path overlay. Incorrect allocations, matching allocations, and search highlights have separate colors. [Highlight colors](https://github.com/badhex/OverExile/wiki/Configuration#change-the-highlight-colors) |
| **The planner opens, but the overlay shows no marks.** | Select a build for the active game, choose **Classic → Passives**, then switch to **Game tree**. Release a key or mouse button to refresh. Supported public trees include PoE1 3.30 and PoE2 0.5.5 and 1.0. Equipped PoE1 cluster jewels add passives with no fixed public base-tree position. |
| **A spent passive still appears in the PoE2 guide.** | Enable **Hide allocated passives in the PoE2 in-game guide**, then pan to the branch and release the mouse. Connecting nodes can remain when they lead to unfinished branches in the same weapon set. [How the filter works](https://github.com/badhex/OverExile/wiki/Configuration#filter-completed-poe2-passives) |
| **Node power is missing after a passive edit or a switch back to Game tree.** | Confirm **Node power** is enabled and let Solved Exile finish calculating the chosen metric. The overlay redraws automatically using the last captured tree. If the game view has moved, finish the pan or zoom with the tree visible. [Tree controls](https://github.com/badhex/OverExile/wiki/Feature-tour#find-a-passive-or-compare-its-effect) |
| **I see the game’s passive tooltip instead of the build stats.** | Check the tooltip switch for that passive’s allocation and build membership. With the game focused, keep the native tooltip visible and release an unbound key to capture it. [Choose passive tooltips](https://github.com/badhex/OverExile/wiki/Configuration#choose-passive-tooltips) |
| **The Game tree switch is missing on the updated toolbar.** | Check the OverExile version in the upper-right bar. Versions 0.3.1 and later support the updated toolbar. In **Classic**, open **Passives** and look beside **Compare**. [Install an update](#install-an-update) |
| **I cannot find the Items or Skills guide button.** | In PoE1, open **Inventory** and look for both labels at the lower left. In PoE2’s mouse-and-keyboard layout, look below the gold total in **Inventory** or at the same height on the right edge of **Skills**. [Guide locations](https://github.com/badhex/OverExile/wiki/Feature-tour#compare-items-and-skills-in-game) |
| **I can see equipped items but cannot find the build’s spare gear.** | Expand **Stash** in the Items guide. Scroll over an item or drag the shared scrollbar to see more rows. [Equipment and Stash](https://github.com/badhex/OverExile/wiki/Feature-tour#browse-equipment-and-stash) |
| **A guide covers the place where a game tooltip normally opens.** | Hover the item or gem in PoE2. With its tooltip visible, release an unbound key to update the opening in the overlay. [Read in-game tooltips](https://github.com/badhex/OverExile/wiki/Feature-tour#read-in-game-tooltips) |
| **Trade opens the wrong league or shows “Retry trade.”** | Choose the league for the active game under **Trade → Search options → League**. Read any message beside the item’s **Trade** button and retry from the inspector. [Item trade search](https://github.com/badhex/OverExile/wiki/Feature-tour#search-for-an-item-on-trade) |
| **Marks vanish after a large zoom or pan.** | Give OverExile time to match the visible passives again. At an extreme starting zoom, zoom out one step. |
| **A tooltip covers the PoE2 passive tree controls.** | To open the planner, uncover **Passive Skills** or **Refund Passives** and release an unbound key. Once the planner is open, the weapon-set controls can keep the tree visible while a tooltip covers the title. [PoE2 tree recognition](https://github.com/badhex/OverExile/wiki/Feature-tour#poe2-paths-and-tree-recognition) |
| **My saved build is missing.** | Check that the active planner matches the game. For PoE2, also check **Live** versus **PTR**. On Linux, reconnect your build after changing between GTK and Qt. [Builds and imports](https://github.com/badhex/OverExile/wiki/Builds-and-imports) |
| **A guide URL does not load.** | Open **Import a guide** and select **?** for the active game’s supported sites. Use a public HTTPS link to an individual guide or build share. [Supported links by site](https://github.com/badhex/OverExile/wiki/Builds-and-imports#guide-import-support-by-site) |
| **A Mobalytics Conquerors of Wraeclast guide reports an unsupported tree version.** | Use OverExile 0.4.1 or later and load the guide URL again. Choose the full guide or a single variant. If it still fails, copy the visible import error before selecting **Dismiss**. [Import instructions](https://github.com/badhex/OverExile/wiki/Builds-and-imports#import-a-guide-by-url) |
| **A PoE2 Vault build imports with an empty passive tree.** | Open **Notes** for the guide’s suggested route. PoE2 Vault publishes those recommendations as text. |
| **The guide button asks for a planner panel in Workstation.** | Open the in-game passive tree. In Workstation, select **Add panel**, then **Gear** for the Items guide or **Skills** for the Skills guide. |
| **A Windows runtime DLL is missing or macOS cannot capture the game.** | Follow your platform’s runtime or screen-recording steps. [Installation](https://github.com/badhex/OverExile/wiki/Installation) |
| **No file picker appears on KDE.** | Check the Qt Quick Controls, Dialogs, and Templates packages listed in the release’s `RUNTIME.md`. |
| **Sign-in asks whether to leave the page.** | On KDE, select **Stay** to keep the draft open or **Leave** to reload after linking the account. |
| **The update action is unavailable.** | Finish sign-in, then check the tray status. For an incomplete or modified install, download a fresh archive. |

## Report a problem

Select the bug icon beside **Reload** in the version bar or choose **Config → OverExile → Report bug**. The form opens in your browser so you can review the details before submitting. To propose a change, choose **Feature Request** in the issue chooser. [Open the issue chooser](https://github.com/badhex/OverExile/issues/new/choose)

Include the OverExile version, operating system, desktop session, game patch, and steps that reproduce the problem. On Linux, include your overlay backend. Use `--inspect` to check game detection. Review any screenshot or log for private information before attaching it. [Command line](https://github.com/badhex/OverExile/wiki/Command-line) · [Bug report](https://github.com/badhex/OverExile/issues/new?template=bug_report.md)
