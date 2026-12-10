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

Select a build in Solved Exile. In PoE2’s mouse-and-keyboard layout, open **Inventory**, **Skills**, or both.

| In-game panel | Where to open the guide | What you can compare |
| --- | --- | --- |
| **Inventory** | Select **Items guide** just below the gold total, at the panel’s left edge. | Equipped gear and spare items in the build’s Stash |
| **Skills** | Select **Skills guide** at the panel’s lower-right edge, level with the Items guide button. | Your socketed gems and the build’s skill and support gems |

When both panels are open, their buttons stay visible. The active guide fits between the panels in a narrow, square-cornered frame. Select the other button to switch guides. Select the active button again to close the guide.

Select a guide item or gem to inspect it. Click an empty area of the translucent frame to interact with PoE2. If only the guide buttons are visible over the passive tree, **Ctrl+K** still opens planner search.

With only **Passives** and **Inventory** open, closing **Inventory** returns the overlay to the passive tree.

### Browse equipment and Stash

The **Items guide** opens with **Stash** collapsed so the equipment can use the available height. To see spare gear, expand **Stash**. If the equipment and Stash extend beyond the window, scroll over an item or drag their shared scrollbar.

![Full-screen Path of Exile 2 with the Act 1 Items guide open, Stash collapsed, and the character’s inventory visible on the right.](https://raw.githubusercontent.com/badhex/OverExile/22591983d1d5349f03bec731d1be881b2f06873665a119ab66357e2e3ad0076d/docs/screenshots/overexile-items-guide.png)

### Compare skill groups

The Act 4 guide in this example includes **Pounce** and its **Shocking Leap** support gem. Compare the guide with your socketed skills on the left. If **Inventory** is also open, select **Items guide** on the right to switch to equipment.

![Full-screen Path of Exile 2 showing socketed skills on the left and the Act 4 Skills guide with Pounce and Tornado in the center.](https://raw.githubusercontent.com/badhex/OverExile/1747788ec53f1e01177ad216b354373df095828f927459f784eb7cac6ab260e5/docs/screenshots/overexile-skills-guide.png)

### Read in-game tooltips

Hover an item, skill gem, or support gem **in PoE2**. Its native tooltip shows through the part of either guide it overlaps. When a tooltip such as **Mana Remnants** covers most of **Skills**, OverExile looks for the title or exposed socket rows.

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
