## Compare your character with a build

Open the PoE2 passive tree and select your build in Solved Exile. In **Game tree**, your normal game controls pan, zoom, and allocate passives. The planner’s visible controls accept clicks.

![Live PoE2 passive tree with cyan planned paths, red differences, and Solved Exile’s DPS Node power inspector.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/passive-tree.png)

The cyan paths lead to passives your build still needs. The colored dots and percentage labels show the selected **Node power** calculation.

| Default mark | What it tells you |
| --- | --- |
| Cyan node or path | The selected build calls for this allocation. |
| Red node or path | OverExile detected an allocation outside the selected build. |
| Muted cyan | The allocation matches the build. Enable **Show allocated** to see it. |
| Coral ring | The passive matches your tree search. |

### Where highlights appear

In 0.3.1, highlights follow the edges of the resource globes, flasks, and skill bars. Paths stay visible through the Life, Energy Shield, Mana, and Spirit labels. At the upper right, highlights reach the edges of the passive point counters, weapon-set rows, and search controls.

OverExile leaves uncertain positions unmarked. A tooltip or an open panel can cover part of the tree. The comparison uses the exposed area.

## Inspect an unallocated passive

1. Select your build in Solved Exile.
2. In PoE2, open **Passives** and switch to **Game tree**.
3. With PoE2 in focus, hover an unallocated passive highlighted by your build or a tree search.
4. To allocate the passive, click the node in PoE2 as usual.

When OverExile matches the passive, Solved Exile’s tooltip shows its effect on your build. **This node** shows the change from the passive alone. If the card shows **With the path**, that estimate includes the points needed to reach the passive. If OverExile cannot match the node, PoE2’s own tooltip stays visible.

![Attack Speed tooltip comparing the effect of the single passive with the effect of its three-point path.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/passive-node-card-031.png)

## Compare items and skills in game

Select a build in Solved Exile. Use PoE2’s mouse-and-keyboard layout to open either guide.

| In-game panel | Where to open the guide | What you can compare |
| --- | --- | --- |
| **Inventory** | Select **Items guide** at the left edge, just above the first backpack row. | Equipped gear and the items in your build |
| **Skills** | Select **Skills guide** just above the first skill row. | Your socketed gems and the skill and support links in your build |

The guide opens near the middle of the game window. Select an item or gem in the guide to inspect it. Click through a transparent area to interact with PoE2. Select the guide button again to close it.

You can hover over an inventory item and keep the guide visible. OverExile checks several parts of the equipment area and backpack grid while the tooltip is open.

When several game panels are open, OverExile follows the one you opened last. For example, open **Passives**, then **Inventory**, to see the **Items guide** button. Close **Inventory** to return to **Passives**.

The examples below show gear and gems from the level 84 loadout of *Plant Druid Perfected*.

![Items guide with equipped gear on the left and stash items from several stages on the right.](https://raw.githubusercontent.com/badhex/OverExile/8b674d9c1535abe776b91e0a7af0e4806e596cdb9b4607f3edf0c386b0e430ce/docs/screenshots/overexile-items-guide.png)

![Skills guide with groups for Reap and Thunderstorm and their support gems.](https://raw.githubusercontent.com/badhex/OverExile/8b674d9c1535abe776b91e0a7af0e4806e596cdb9b4607f3edf0c386b0e430ce/docs/screenshots/overexile-skills-guide.png)

## Switch to the full planner

Use the square switch beside **Compare** on the Classic toolbar. The overlay starts on **Game tree**. Turn the switch off for **Planner** to edit the build, view **Items** and **Skills**, or inspect **Calcs**.

![The Game tree switch on the Solved Exile toolbar.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/tree-switch.png)

Select the switch again to return to the game tree. The game keeps its camera position and allocations.

## Find a passive or compare its effect

- Enter a name or stat in **Search nodes** to highlight tree matches.
- Open **Node power** and choose **DPS**, **Defence**, or **Both** to see Solved Exile’s calculation.
- Press **Ctrl+K** for the planner search palette while the expanded overlay or game has focus.

## Bring in a guide

Open **Builds → Import → Import a guide**. Paste a public PoE2 guide URL and select **Load guide**. You can keep all published stages in one build or import a single variant. The **?** beside **Guide URL** lists supported sites. [Import instructions and support by site](https://github.com/badhex/OverExile/wiki/Builds-and-imports#guide-import-support-by-site)
