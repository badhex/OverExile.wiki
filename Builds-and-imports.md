Open **Builds → Import** in Solved Exile. Pick the method that matches what you have.

| Starting point | Method |
| --- | --- |
| Public Mobalytics PoE2 guide URL | Use **Import a Mobalytics guide** in OverExile 0.2.2. |
| A planner build code | Use **Paste a build**. |
| A supported build file | Use **File**. |
| Local builds in another browser profile | Export the library with the bundled browser companion. |

## Import a public Mobalytics guide

1. Open **Builds → Import → Import a Mobalytics guide**.
2. Paste the guide URL into **Guide URL**. [Example public guide](https://mobalytics.gg/poe-2/profile/p4wnyhof/builds/plant-druid-perfected)
3. Select **Load guide**.
4. Select the variant that matches your progression.
5. Select **Import as new build**.
6. Select **Save** in Solved Exile to keep the build in your library.

![Guide URL, variant selector, and Import as new build for Plant Druid Perfected.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/guide-import.png)

When the guide leaves a unique item’s base type ambiguous, look in **Notes** for its slot, name, and modifiers.

## Paste a code or choose a file

For a code, select **Paste a build**. Paste into the focused field with **Ctrl+V** or **Command+V** on macOS. Follow the planner’s import prompt.

For a file, select **File** and choose the build in the file picker. **Cancel** returns you to the import panel. Save the resulting build in Solved Exile.

## Move a browser library

OverExile can import a Firefox local build library on first launch. For another Firefox profile, use `--firefox-profile PATH --reimport`. For Chrome, Chromium, Edge, Opera, or a portable Firefox export, use the companion below.

1. Find `browser-import` in the extracted OverExile release.
2. In a Chromium-based browser, open the extensions page. Enable **Developer mode**, then choose **Load unpacked** and select `browser-import`.
3. In Firefox, use **about:debugging → This Firefox → Load Temporary Add-on** and select `browser-import/manifest.json` instead.
4. Open Solved Exile in the browser profile that contains your builds. Save the builds in its local library. [Solved Exile PoE2](https://app.solvedexile.com/poe2)
5. Open the **OverExile Local Build Export** extension. Select **Prepare build export**, then **Save build file**.
6. Save your work in OverExile and quit it from the tray.
7. Start OverExile with the exported file. On Linux, run the following from the extracted release folder.

```sh
./overexile --import-builds "$HOME/Downloads/overexile-local-builds.json"
```

The file contains your saved build codes. Keep it private. The importer preserves newer saved copies and the current selection. An export can contain up to 1,024 builds and 2 MiB of merged library data. [Browser companion instructions and platform examples](https://github.com/badhex/OverExile/blob/main/browser-import/README.md)

## Sign in to Solved Exile

Choose **Sign in** in Solved Exile settings. The provider opens in a separate window that shares the planner’s isolated profile.

On KDE, **Cancel sign-in** returns to the planner. After linking an account, **Stay** keeps the current draft open. **Leave** reloads the planner with the linked account. Some providers restrict sign-in from embedded browsers.

For a build that exists only in your account, sign in to that account in OverExile. The browser companion transfers locally saved builds.
