Download the package and `SHA256SUMS` from the same release. Place both files in an empty folder. The 0.5.7 Linux Flatpak is available as a preview. [Stable desktop archives](https://github.com/badhex/OverExile/releases/latest) · [Linux Flatpak preview](https://github.com/badhex/OverExile/releases/tag/v0.5.7-flatpak.2)

| Computer | Download filename ending |
| --- | --- |
| Linux Flatpak on an Intel or AMD 64-bit PC | `-linux-x86_64.flatpak` |
| Linux native archive on an Intel or AMD 64-bit PC | `-linux-x86_64.tar.gz` |
| Windows on an Intel or AMD 64-bit PC | `-windows-x86_64.zip` |
| macOS on Apple silicon | `-macos-arm64.zip` |
| macOS on an Intel Mac | `-macos-x86_64.zip` |

The archives contain the app and its updater. Extract the entire archive into a writable folder dedicated to OverExile. Keep the bundled files together. Each archive includes a platform-specific `RUNTIME.md`.

## Linux Flatpak

Download the x86-64 Flatpak and its `SHA256SUMS` into the same folder. The installer can fetch the shared GNOME runtime from Flathub on first use. [Flatpak preview](https://github.com/badhex/OverExile/releases/tag/v0.5.7-flatpak.2) · [All release downloads](https://github.com/badhex/OverExile/releases)

```sh
sha256sum --check --ignore-missing SHA256SUMS
flatpak install --user ./overexile-v0.5.7-linux-x86_64.flatpak
flatpak run io.github.badhex.OverExile
```

Use the filename for the version you downloaded. After installation, you can open **OverExile** from your application menu. Use a windowed or borderless game on X11 or Proton/XWayland. For fullscreen stacking on KDE Wayland, install the native Linux archive. On GNOME, a StatusNotifierItem-compatible tray extension displays the tray menu.

The sandbox has access to standard game settings folders for native Steam and Flatpak Steam. It can write the PoE2 `BuildPlanner/OverExile.build` file. For a custom Steam library or Wine prefix, grant the existing game settings folder and pass its BuildPlanner directory when launching. Replace the sample path with your own.

```sh
settings="/path/to/Documents/My Games/Path of Exile 2"
flatpak override --user --filesystem="$settings" io.github.badhex.OverExile
flatpak run io.github.badhex.OverExile --build-planner "$settings/BuildPlanner"
```

The Flatpak has its own profile under `~/.var/app/io.github.badhex.OverExile/data/overexile`. Quit OverExile and install the newer bundle with the same command to keep that profile. [Browser build imports and file forwarding](https://github.com/badhex/OverExile/blob/dev/0.5.7/docs/user-guide.md#linux-flatpak)

## Linux native archive

The Linux build targets Ubuntu 26.04 LTS x86-64 or a compatible newer distribution.

1. In the download folder, run the checksum command. Look for the archive’s filename followed by `OK`.

   ```sh
   sha256sum --check --ignore-missing SHA256SUMS
   ```

2. Extract the archive.

   ```sh
   tar -xzf overexile-v*-linux-x86_64.tar.gz
   cd overexile-v*-linux-x86_64/
   ```

3. Install the runtime packages listed in `RUNTIME.md`. They include GTK 3, WebKitGTK 4.1, and the Qt/KDE components for the KDE overlay.
4. Start the app from the extracted folder.

   ```sh
   ./overexile
   ```

On X11, OverExile uses GTK. On KDE Wayland, it uses the bundled `overexile-kde-host` and captures Proton game windows through XWayland. Use windowed or borderless mode for first setup.

## Windows

1. In PowerShell, run this command from the download folder.

   ```powershell
   Get-ChildItem -File 'overexile-v*-windows-x86_64.zip' | Get-FileHash -Algorithm SHA256
   ```

2. Compare the hash with the row for that ZIP in `SHA256SUMS`. Uppercase and lowercase hex digits have the same value.
3. In File Explorer, select **Extract All**.
4. If WebView2 is missing, install the [Microsoft WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
5. Open `overexile.exe` in the extracted folder. Keep `WebView2Loader.dll` and `overexile-updater.exe` beside it.

If Windows reports a missing Microsoft C++ runtime DLL, install the official x64 redistributable. [Microsoft Visual C++ Redistributables](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)

## macOS

The macOS build requires macOS 15 or newer. **Apple menu → About This Mac** shows the chip or processor.

1. In Terminal, run the checksum command from the download folder.

   ```sh
   shasum -a 256 overexile-v*-macos-*.zip
   ```

2. Compare the hash with the row for that ZIP in `SHA256SUMS`.
3. Open the ZIP in Finder. Move the complete `OverExile.app` to a writable Applications folder.
4. Open `OverExile.app`. Under **System Settings → Privacy & Security**, allow OverExile in **Screen & System Audio Recording** to capture the game window and **Input Monitoring** to detect key releases, mouse-button releases, and wheel turns in the game.
5. If macOS requests a restart, quit and reopen OverExile.

The macOS bundle uses ad hoc signing and lacks Apple notarization. The Windows release lacks an Authenticode publisher signature. The project tested gameplay on Linux with KDE. Windows and macOS gameplay support is experimental. [Platform test notes for the latest release](https://github.com/badhex/OverExile/releases/latest)

## First launch

To edit builds without live screen capture, start OverExile with `--planner-only`. [Commands for each platform](https://github.com/badhex/OverExile/wiki/Command-line#examples)

1. Start PoE1 or PoE2 in windowed or borderless mode. If both games are open, focus the one you want to use.
2. Open the game’s passive tree with your bound shortcut (default **P**) or the mouse. OverExile selects **Tree** in the matching Solved Exile planner. If the tree was already open when you launched OverExile, release an unbound key with the game’s tree title visible.
3. Select a build from **Builds**. For a first build, use **Import**.
4. For a click-through game tree, choose **Classic** in Solved Exile’s appearance settings and open **Passives**.
5. In PoE2, check that **Passive Skills → Build Planner → Active Build** shows **OverExile**. Future build and stage changes in Solved Exile update this guide automatically. [Passive guidance](https://github.com/badhex/OverExile/wiki/Feature-tour#follow-a-build-in-poe2)

The OverExile button in the planner’s upper-right bar shows the running version. You can also check it from the extracted folder with `--version`. [Version commands](https://github.com/badhex/OverExile/wiki/Command-line) · [See the version bar in game](https://github.com/badhex/OverExile/wiki/Feature-tour#compare-your-character-with-a-build)

The planner needs an internet connection. OverExile downloads the public passive-tree data for the selected game on first use. [Builds and imports](https://github.com/badhex/OverExile/wiki/Builds-and-imports)
