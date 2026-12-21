Open **Builds → Import** in the planner for your game. OverExile keeps PoE1 and PoE2 builds in separate libraries.

| Starting point | Method |
| --- | --- |
| Public build guide or Path of Building share for the active game | Use **Import a guide**. [Guide import support by site](#guide-import-support-by-site) |
| Mobalytics guide URL on 0.2.2 | Use **Import a Mobalytics guide** to import one variant. |
| A planner build code | Use **Paste code or link**. |
| A supported build file | Use **Upload file**. |
| Local builds in another browser profile | Export the library with the bundled browser companion. |

<a name="import-a-guide-in-030"></a>

## Import a guide by URL

1. Open **Builds → Import**. In the **0.7.7 preview**, select **Import a guide** with the **OE** icon beside **Upload file**. In older layouts, expand **Import a guide** below the import options.
2. Paste the public HTTPS link into **Guide URL**. The **?** beside the field lists the supported sites for the active game.
3. Select **Load guide**.
4. Choose what to import.

   - For all stages, select **Import full guide as one build**.
   - For one stage, choose a **Build variant**, then select **Import selected variant**.
   - If only individual variants fit, choose one and select **Import as new build**.
5. Select **Save** in Solved Exile to keep the new build.

Use the build’s loadout selector to switch between imported stages. Open **Notes** for guide text and advice for each stage.

In PoE2, the selected stage supplies the passives and weapon-set assignments for the in-game Build Planner, and the selected skill set supplies the skills and supports for the **OverExile** Gemcutting filter. Check **Active Build** if the game was open when you first exported the guide. Guides that supply a route only as text keep that advice in **Notes**. [Follow a build in PoE2](https://github.com/badhex/OverExile/wiki/Feature-tour#follow-a-build-in-poe2)

The import screen shows progress while the build opens. If prompted, choose whether to save your current build. If the import fails, read the error before selecting **Dismiss**.

![Plant Druid Perfected with options to import the full guide or the selected Act 1 variant.](https://raw.githubusercontent.com/badhex/OverExile/8b674d9c1535abe776b91e0a7af0e4806e596cdb9b4607f3edf0c386b0e430ce/docs/screenshots/overexile-build-importer.png)

Open the in-game **Items guide** or **Skills guide** to compare the selected stage with your character. [Compare items and skills in game](https://github.com/badhex/OverExile/wiki/Feature-tour#compare-items-and-skills-in-game)

For PoE2 in the **0.7.7 preview**, open [Guidance beside Notes](https://github.com/badhex/OverExile/wiki/Feature-tour#upgrade-guidance) to see which changes to your character would help most. Switching the guide loadout updates the checklist.

## Track guide updates

OverExile tracks one guide per saved build. Put its supported URL alone on the first line of **Notes**, or use **Track guide** beside **+ New**. A guide imported by URL already has that line.

The default check interval is 15 minutes while OverExile is running. To change it or select **Check now**, open **Config → OverExile → Build guide updates**. When the source changes, select **Update guide** beside **+ New**. The update keeps the saved build’s identity, loads the publisher’s new notes, and restores the URL on the first line. Full-guide imports follow all stages. A single-variant import follows that variant in the profile where you imported it.

## Guide import support by site

### Path of Exile 1 sources

| Source | Accepted link |
| --- | --- |
| **pobb.in** | A public Path of Building share for PoE1. |
| **poe.ninja** | A PoE1 Path of Building share under `/pob/`. |
| **PoE Vault** | An individual PoE1 guide article that links to a supported public Path of Building share. |
| **PoEBuilds.cc** | An individual PoE1 guide with a supported Path of Building share. |

A full PoE1 import keeps the stages, equipment sets, skill groups, and notes supplied by the author.

### Path of Exile 2 sources

**Yes** means the importer reads the data the author supplies. **Linked** means the data comes from a supported build linked on the page. **No** marks an unsupported field or source.

| Source and accepted link | Variants in one build | Items | Skills and supports | Allocated passives | Notes |
| --- | --- | --- | --- | --- | --- |
| **Mobalytics** (`mobalytics.gg`), published PoE2 profile or featured build guide | All published variants | Yes | Yes | Yes | Guide text and notes for each variant |
| **Maxroll** (`maxroll.gg`), PoE2 guide with an embedded or linked planner, or a direct planner link | Named profiles and progression steps | Yes | Yes | Yes | Planner notes and, for guide links, article text |
| **RaidDex** (`raiddex.com`), individual PoE2 build page | Published setups | Yes, including socketed items | Yes | Yes | Setup notes and leveling advice |
| **PoE2 Vault** (`poe2vault.com`), individual build page | One setup only | Equipment with a published base type | Skill groups and supports | **No** | Guide text, equipment recommendations and suggested passive routes |
| **PoE Vault** (`poe-vault.com`), PoE2 article with a supported build link | Linked builds and their loadouts | Linked | Linked | Linked | Article text and linked build notes |
| **PoEBuilds.cc**, individual `/poe2/build/…` page with a supported build link | Linked builds and their loadouts | Linked | Linked | Linked | Build title, author, links and linked build notes |
| **pobb.in**, individual Path of Building 2 share | Existing loadouts in the export | Yes | Yes | Yes | Notes in the export |
| **poe.ninja**, `/poe2/pob/…` share | Existing loadouts in the export | Yes | Yes | Yes | Notes in the export |
| **Maxroll**, `/poe2/pob/…` share | Existing loadouts in the export | Yes | Yes | Yes | Notes in the export |
| Sign-in-only pages, build directories, standalone video URLs, or sites outside this table | No | No | No | No | No |

For a PoE2 Vault build, open **Notes** to follow the suggested route. The imported build starts with an empty passive tree.

For a **PoE Vault** article with only an embedded planner, open that planner and select **Export .build**. In Solved Exile, open **Builds → Import → Paste a build → File → Open guide build** and choose the downloaded file.

Older PoE2 guides may use a gem’s former name. OverExile resolves these during import and when updating a tracked guide. For example, **Accelerated Growth II** appears as **Malignant Growth** in the Skills guide and Gemcutting.

For a Path of Building 2 share, the full import keeps the sets in the file. Multiple named passive trees can also appear in **Build variant**. Selecting one uses the gear and skill sets with matching names.

On PoEBuilds.cc, distinct linked builds keep their loadouts. The importer skips repeated share links.

If a unique item’s base is unclear in Mobalytics or RaidDex, check **Notes** for its name and modifiers.

## Import a public Mobalytics guide

In **0.2.2**, open **Builds → Import → Import a Mobalytics guide**. Paste the guide URL and select **Load guide**. Choose a variant, select **Import as new build**, then select **Save**. [Example public Mobalytics guide](https://mobalytics.gg/poe-2/profile/p4wnyhof/builds/plant-druid-perfected)

![The 0.2.2 Mobalytics importer with the Plant Druid Perfected variant selector.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/guide-import.png)

## Paste a code or choose a file

For a code, select **Paste code or link** (**Paste a build** in older layouts). Paste into the focused field with **Ctrl+V** or **Command+V** on macOS. Follow the planner’s import prompt.

For a file, select **Upload file** (**File** in older layouts) and choose the build in the file picker. **Cancel** returns you to the import panel. Save the resulting build in Solved Exile.

## Move a browser library

OverExile can import a Firefox local build library on first launch. For another Firefox profile, use `--firefox-profile PATH --reimport`. For Chrome, Chromium, Edge, Opera, or a portable Firefox export, use the companion below.

1. Find `browser-import` in the extracted OverExile release.
2. In a Chromium-based browser, open the extensions page. Enable **Developer mode**, then choose **Load unpacked** and select `browser-import`.
3. In Firefox, use **about:debugging → This Firefox → Load Temporary Add-on** and select `browser-import/manifest.json` instead.
4. Open the matching Solved Exile planner in the browser profile that contains your builds. Save the builds in its local library. [PoE1 planner](https://app.solvedexile.com/poe1) · [PoE2 planner](https://app.solvedexile.com/poe2)
5. Open the **OverExile Local Build Export** extension. Select **Prepare build export**, then **Save build file**.
6. Save your work in OverExile and quit it from the tray.
7. Start OverExile with the exported file. On Linux, run the following from the extracted release folder.

```sh
./overexile --import-builds "$HOME/Downloads/overexile-local-builds.json"
```

The file contains your saved build codes for the selected game. Keep it private. The importer preserves newer saved copies and the current selection. The merged library can contain up to 1,024 builds and 2 MiB of data. [Browser companion instructions and platform examples](https://github.com/badhex/OverExile/blob/main/browser-import/README.md)

If OverExile reports that the export belongs to the other game, focus the game that matches the export and run the command again. With both games closed, OverExile uses the game recorded in the export.

## Open a saved build

Open **Builds → My builds** and select **Open** beside the build you want. **Library** search follows the active game. To access the other library in the overlay, focus that game. The realm choices below apply to PoE2.

| What you see | What to do |
| --- | --- |
| The build stays on **Loading** | Select **Close My builds** to return to the planner. |
| An error appears beside the build | Select **Retry** to open it again or **Versions** to see its saved history. If you have a build code or file, select **Import**. |
| A realm choice appears over **My builds** | Select **Switch to 0.5 Live** to open the original Live build. Select **Open copy in 1.0 PTR** to use a copy on the test realm. |

## Sign in to Solved Exile

Choose **Sign in** in Solved Exile settings. The provider opens in a separate window that shares the planner’s isolated profile.

On KDE, **Cancel sign-in** returns to the planner. After linking an account, **Stay** keeps the current draft open. **Leave** reloads the planner with the linked account. Some providers restrict sign-in from embedded browsers.

For a build that exists only in your account, sign in to that account in OverExile. The browser companion transfers locally saved builds.
