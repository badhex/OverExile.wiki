## Compare your character with a build

The instructions use the English panel names. OverExile also recognizes their in-game translations, including **Passive Fertigkeiten** in German PoE2 and **Passifs** in French PoE1.

Open the game’s passive tree with your bound shortcut (default **P**) or the mouse and select a build in Solved Exile. If both games are running, focus the one you want. OverExile opens **Tree** when it sees **Passive Skills** or **Refund Passives** in PoE2, or **Skills** in PoE1. Use the game’s controls to pan, zoom, or spend points. Press **Esc** to close the tree.

### Upgrade guidance

In the **0.7.7 preview**, use **Guidance** to decide what to upgrade next on your PoE2 character.

1. [Connect your character](#current-character-comparison) under **Builds → Import**. Open the guide and select the loadout you want to work toward.
2. Open **Guidance** beside **Notes** on the right. If the sidebar is closed, open the Inspector. Check the character, refresh time and target loadout. After switching characters, choose **Refresh now**.
3. Pick **DPS**, **Defenses** or **Best of both**. The highlighted **Next upgrade** has the largest estimated gain for that priority. Change the guide loadout to compare against another stage.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/badhex/OverExile/images/overexile-guidance.png" alt="Ice Shot with Best of both selected. Cultist Bow leads at +60.89% DPS. Plate Belt adds 11.13% EHP." width="380">
</p>

This Ice Shot character would gain an estimated **60.89% DPS** from switching to **Cultist Bow**. If survival matters more, swapping to **Plate Belt** would add **11.13% effective hit points** (EHP). Each estimate starts from the same character snapshot. Refresh after an upgrade to see what comes next.

| Priority | What moves a change to the top |
| --- | --- |
| **DPS** | The largest percentage increase in damage for the guide’s main skill on your character |
| **Defenses** | The largest percentage increase in EHP |
| **Best of both** | The highest average of the DPS and EHP percentage changes, including losses |

Solved Exile tests one change at a time on a copy of your character. Guidance considers equipment from the selected stage, support changes, the next gem level and reachable guide passives. Prices do not affect the order. To plan a route across several passive points, use [Path guidance](#path-guidance).

Expand **Other guide changes** to review missing skills, unmet requirements and changes with no measured gain for your priority. If Guidance cannot identify the guide skill on your character, choose **Defenses** to rank by EHP.

#### Use the checklist

- Select the diagonal arrows beside **Refresh now** to open the full-screen view. Press **Esc** or **×** to return to the same list in the sidebar.
- Mark an upgrade **Done** once you make it in game. Choose **Dismiss** if you prefer your own item or skill. Open **Done or dismissed** and select **Restore** to bring an entry back.
- OverExile keeps progress on this device for each character, saved build and loadout. Checklist actions never spend points, equip items or edit the guide.

### Path guidance

In OverExile 0.7.6 or later, open a guide in **Builds** and choose a stage. Open the passive tree (default **P**) and switch to **Game tree**. In both games, the card below **Passives** recommends a notable and names the next passive to take.

With **DPS** and **On build** selected, OverExile recommends **Coming Calamity** for this Ice Shot build. Solved Exile estimates **+15% DPS** for the full six-point route.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/badhex/OverExile/images/overexile-path-card.png" alt="Coming Calamity, 6 points left, +15% DPS. The first passive is Attribute." width="293" align="middle">
  &nbsp;
  <img src="https://raw.githubusercontent.com/wiki/badhex/OverExile/images/overexile-path-steps.png" alt="Five gold rings trace the route from 1 at the bottom through 2 and 3 to 4 and 5 on the right." width="260" align="middle">
</p>

Start at the gold **1**. In this example, the first passive is **Attribute**. OverExile numbers up to five steps at a time and updates the route as you spend points in game.

[Open the full Ice Shot tree](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/overexile-path-guidance.png)

#### Choose a priority

OverExile asks Solved Exile to estimate the gain along the shortest connected path to each eligible notable. It compares those gains **per remaining point**, including the cost of travel nodes. Shorter routes win ties.

| Choose | To favor |
| --- | --- |
| **DPS** | The largest percentage increase in damage per point. |
| **Defenses** | The largest percentage gain per point in effective health (EHP) for PoE2 or Life for PoE1. |
| **Best of both** | The average of both percentage changes per point. A loss in one stat offsets a gain in the other. If only one is measurable, OverExile uses that one. |

The card shows the **whole route’s gain**. In the example, +15% over six points averages 2.5% per point. A three-point route with +9% DPS would rank higher at 3% per point.

#### Stay on build or explore alternatives

- **On build** follows paths within your selected stage. In PoE2, **I** and **II** next to a notable identify its weapon set.
- **Off build** looks for notables outside your stage within five points of your class start or a shared passive you’ve allocated. If there are none, it compares the nearest reachable alternatives. A route can use shared travel passives from your guide. It avoids weapon-set branches and unspent keystones.

Both settings skip ascendancy wheels and PoE1 cluster jewels. Exploring **Off build** leaves your saved build and in-game guide unchanged. A passive you take outside the guide can still appear in red.

OverExile starts with **Best of both** and **On build** and remembers your choices. Select **×** to pause guidance. Choose any priority to resume.

#### Check an estimate

Solved Exile uses your guide’s gear, skills and settings. OverExile counts guide passives it has seen you allocate. **Off build** also counts observed shared passives outside the guide. Your character’s actual gain can differ.

**Up to** means some allocations are unknown. Pan across your spent passives and release the mouse. **Nearest reachable notable** means the calculator was unavailable or found no measurable gain, so OverExile shows the shortest available route. [Troubleshoot guidance](https://github.com/badhex/OverExile/wiki/Updates-and-troubleshooting#troubleshoot-by-symptom)

### Current character comparison

In PoE2, connect your Path of Exile account under **Builds → Import**. Select a guide and a skill. In the **Skill DPS** panel, **Current** shows your character’s displayed value minus the guide’s displayed value.

![OverExile 0.7.0 over the PoE2 passive tree. Thrashing Vines shows 32,663 Skill DPS and a difference of −22,261 in Current.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/current-character-070.png)

| Stat in this example | Guide | Current difference | Character |
| --- | ---: | ---: | ---: |
| Thrashing Vines DPS | 32,663 | −22,261 | 10,402 |
| Dexterity | 20 | +23 | 43 |
| Lightning resistance | 28% | +47 points | 75% |

A green plus means the character’s number is higher. A red minus means it is lower. Percentage differences are in percentage points. Equal values and stats without a match stay blank.

Hover over a **Current** cell or focus it with the keyboard to see the total and available calculation steps. Click or press **Enter** to pin the details and **Esc** to close them. The split-panel button beside **Skill DPS** hides or restores the column.

Solved Exile calculates both sides for the same skill, skill part and weapon set. Each build supplies its own gear, gems, passives and configuration. Switch guides freely. Your character stays in **My builds → This device**.

Tracking refreshes every 15 minutes by default while PoE2 is open. To change the interval, turn off tracking or select **Refresh now**, open **Settings → OverExile → Current character**.

### Read the passive tree

| Default mark | What it tells you |
| --- | --- |
| PoE2 Build Planner highlight | PoE2 marks a passive in the selected build or stage. |
| Cyan node or path | OverExile draws a planned passive or connection in PoE1, or with the optional PoE2 fallback. |
| Red node or path | OverExile detected an allocation outside the selected build. |
| Muted cyan | The allocation matches the build. Enable **Show allocated** to see it. |
| Numbered gold ring | [Path guidance](https://github.com/badhex/OverExile/wiki/Feature-tour#path-guidance) suggests this step. Spend your next point at **1**. |
| Coral ring | The passive matches your tree search. |

### When the overlay refreshes

Release a key or mouse button in the game or overlay to refresh the guides. OverExile takes one image of the game window and uses it for Passives, Items, and Skills. A vertical wheel turn also triggers a refresh. Several quick turns share one capture after zoom settles. This is the default on every launch.

If the tree was already open when you started OverExile, or the game takes a moment to draw it, release an unbound key with the tree title visible.

When you drag the game tree, the colored marks and Node power disappear until you release the mouse. Moving the pointer to an edge of the game window also hides them while the tree pans. Move back inside and release a key or mouse button, or turn the wheel, to redraw them. The planner panels stay visible. Hovering and idle time take no game screenshots.

### Follow a build in PoE2

In the **0.7.7 preview**, expand the ascendancy wheel in **Game tree**. If your ascendancy differs from the guide’s, the **Guide ascendancy** card shows the target ascendancy and its planned allocations. When your ascendancy matches, the card stays hidden even if you spent points differently. To hide it for every build, turn off **Settings → OverExile → Show ascendancy card**.

Some ascendancies share a wheel layout. OverExile checks your recently refreshed last-played character to tell them apart. If your ascendancy could still match the guide, the card stays hidden.

1. In Solved Exile, open your build and choose the stage you want to follow.
2. Open **Passive Skills**. Select the **Build Planner** button at the upper left. If **Active Build** already shows **OverExile**, you’re ready. Otherwise, choose **OverExile** from the list. Its description names your current Solved Exile build.
3. Return to the tree to see which nodes to take. When you switch builds or stages in Solved Exile, the game reloads the same `OverExile.build` file with the new passives and weapon-set assignments. [GGG’s Build Planner documentation](https://www.pathofexile.com/developer/docs/game#buildplanner)

PoE2 saves **Active Build** per character when it exits. Leave OverExile in the tray, or start it before PoE2, to prepare the choice for the next game launch. OverExile selects its guide automatically for the sole character with a saved guide entry. For a new character or several saved characters, use `--guide-character "CharacterName"`. The in-game picker applies a change immediately during play. [Command line](https://github.com/badhex/OverExile/wiki/Command-line)

To clear spent branches from the in-game route, turn on **Hide allocated passives in the PoE2 in-game guide**. OverExile recognizes spent points under the cyan guide outline and can match shared passives across older and newer tree layouts. [Filter completed PoE2 passives](https://github.com/badhex/OverExile/wiki/Configuration#filter-completed-poe2-passives)

In PoE1, choose **Needs allocation (PoE1 only)** in Config to change the planned-path color. Off-build warnings, optional matching allocations, search rings, and Node power are available in both games. [Highlight colors](https://github.com/badhex/OverExile/wiki/Configuration#change-the-highlight-colors)

### Where highlights appear

In PoE2, highlights follow the edges of the resource globes, flasks, and skill bars. Paths stay visible through the Life, Energy Shield, Mana, and Spirit labels. At the upper right, highlights reach the edges of the passive point counters, weapon-set rows, and search controls.

OverExile leaves uncertain positions unmarked. A tooltip or an open panel can cover part of the tree. The comparison uses the exposed area.

In PoE1, the overlay recognizes allocated mastery icons. Passives added by equipped cluster jewels have no fixed location on the public base tree.

### PoE2 paths and tree recognition

- When OverExile draws the planned path in fallback mode, a connection can reach a visible planned neighbor inside the **Controlled Metamorphosis Diamond** radius.
- Around **Cooked**, **Throatseeker**, and **Efficient Casting**, red marks follow verified allocated connections through the bright background. The copper pulse on an available passive no longer produces a false red mark.
- The first capture needs the **Passive Skills** or **Refund Passives** title. Once the planner is open, other tree controls can keep it visible while a tooltip covers the title.
- The early-game layout with Skill Points, both Weapon Set rows, and Search also supports the overlay before the Ascendancy Points row appears.

## Inspect an unallocated passive

1. Select your build in Solved Exile.
2. Open the game's passive tree and switch to **Game tree**.
3. With the game in focus, hover an unallocated passive in your selected build. Once the game tooltip appears, release a key that has no binding in your setup so OverExile can identify the node in the new capture.
4. To allocate the passive, click it in the game as usual.

When OverExile matches the passive, Solved Exile’s tooltip shows its effect on your build. **This node** shows the change from the passive alone. If the card shows **With the path**, that estimate includes the points needed to reach the passive. If OverExile cannot match the node, the game’s own tooltip stays visible. You can choose which passives show planner tooltips separately for each game. [Choose passive tooltips](https://github.com/badhex/OverExile/wiki/Configuration#choose-passive-tooltips)

![Attack Speed tooltip comparing the effect of the single passive with the effect of its three-point path.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/passive-node-card-031.png)

## Compare items and skills in game

Select a build in Solved Exile. In PoE2’s mouse-and-keyboard layout, OverExile follows your bound **Inventory** and **Skills** keys (defaults **I** and **G**). If you open a panel with the mouse, keep its title visible as it opens.

| Game and panel | Where to open the guide | What you can compare |
| --- | --- | --- |
| PoE1 **Inventory** (default **I**) | At the lower-left edge, select **Items guide** for gear or **Skills guide** directly below it for gems. | Your equipment and its socketed gems alongside the build |
| PoE2 **Inventory** | Select **Items guide** just below the gold total, at the panel’s left edge. | Equipped gear and spare items in the build’s Stash |
| PoE2 **Skills** | Select **Skills guide** at the panel’s lower-right edge, level with the Items guide button. | Your socketed gems and the build’s skill and support gems |
| PoE2 **Gemcutting** | Open an Uncut Gem and select the game’s **OverExile** filter. | An Uncut Skill Gem shows the build’s active skills. An Uncut Support Gem shows their linked supports. |

In PoE2, open both panels to keep both guide buttons visible. Select either button to show its guide between the panels. Select the active button again to close it.

Select a guide item or gem to inspect it. Click an empty area of the translucent frame to interact with PoE2. If only the guide buttons are visible over the passive tree, **Ctrl+K** still opens planner search.

With only **Passives** and **Inventory** open, closing **Inventory** returns the overlay to the passive tree.

### Browse equipment and Stash

The **Items guide** opens with **Stash** collapsed so the equipment can use the available height. To see spare gear, expand **Stash**. If the equipment and Stash extend beyond the window, scroll over an item or drag their shared scrollbar.

![Full-screen Path of Exile 2 with the Act 1 Items guide open, Stash collapsed, and the character’s inventory visible on the right.](https://raw.githubusercontent.com/badhex/OverExile/22591983d1d5349f03bec731d1be881b2f06873665a119ab66357e2e3ad0076d/docs/screenshots/overexile-items-guide.png)

### Search for an item on trade

1. Select an item in Solved Exile’s **Items** tab or in the in-game **Items guide**.
2. In the item inspector, select **Trade** beside **Copy**. The official trade site opens in your browser with **In-Person or Instant Buyout** selected for the active game.
3. To search a particular league, choose it in Solved Exile under **Trade → Search options → League**, then open the item’s **Trade** button again. With no league selected, OverExile looks up the current softcore challenge league on poe.ninja.

Unique items use their name and available base type. Other items use their base, rarity, and matching implicit or explicit modifiers. A single positive roll becomes a minimum, so a ring with **+40 to maximum Life** also finds rings with a higher roll. You can refine the filters on the trade site.

![The item inspector for a rare Gold Ring with life and fire resistance, showing Trade beside Copy.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/item-trade-048.png)

### Compare skill groups

In **Skills → Skills guide**, scroll down to see each skill group in planner order. Long group names wrap. In PoE2 **Gemcutting**, the native **OverExile** filter follows the skill set selected in Solved Exile. Switch skill sets in the planner to change which gems the game offers for that build stage.

The Act 4 guide in this example includes **Pounce** and its **Shocking Leap** support gem. Compare the guide with your socketed skills on the left. If **Inventory** is also open, select **Items guide** on the right to switch to equipment.

![Full-screen Path of Exile 2 showing socketed skills on the left and the Act 4 Skills guide with Pounce and Tornado in the center.](https://raw.githubusercontent.com/badhex/OverExile/1747788ec53f1e01177ad216b354373df095828f927459f784eb7cac6ab260e5/docs/screenshots/overexile-skills-guide.png)

### Read in-game tooltips

Hover an item, skill gem, or support gem **in PoE2** to open its native tooltip. If a guide covers the tooltip, keep the pointer there and release an unbound key. OverExile uses that capture to clear the overlapping part of the guide. A visible **Skills** title or exposed socket rows can identify the panel even under a large tooltip such as **Mana Remnants**.

## Switch to the full planner

Use the square switch beside **Compare** on the Classic toolbar. The overlay starts on **Game tree**. Turn the switch off for **Planner** to edit the build, view **Items** and **Skills**, or inspect **Calcs**.

![The Game tree switch on the Solved Exile toolbar.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/tree-switch.png)

Select the switch again to return to the game tree. If **Node power** is enabled, its overlay redraws from the last captured game view as soon as Solved Exile’s calculation is ready.

## Find a passive or compare its effect

![PoE2’s passive tree with red off-build marks and green DPS Node power percentages.](https://raw.githubusercontent.com/badhex/OverExile/main/assets/overexile-live-node-power.png)

- Enter a name or stat in **Search nodes** to highlight tree matches. In PoE1 the search moves to the right edge when you collapse the sidebar. In PoE2 it leaves room for the game’s controls.
- Open **Node power** and choose **DPS**, **Defence**, or **Both** to see Solved Exile’s calculation. Editing a passive updates the marks when the calculation finishes. OverExile can recenter the hidden planner tree if its camera loses the nodes visible in-game.
- Open **Active skill** in the left panel to change which skill you’re inspecting. The center stays transparent and open to game clicks while you choose.
- Press **Ctrl+K** for the planner search palette while the expanded overlay or game has focus.

## Bring in a guide

Open **Builds → Import → Import a guide**. Paste a public guide or Path of Building share for the active game and select **Load guide**. You can keep all published stages in one build or import a single variant. The **?** beside **Guide URL** lists supported sites for that game. [Import instructions and support by site](https://github.com/badhex/OverExile/wiki/Builds-and-imports#guide-import-support-by-site)
