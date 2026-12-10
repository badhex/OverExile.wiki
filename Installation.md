Download the 0.3.2 archive for your computer and its checksum file. Place both files in an empty folder. [0.3.2 release](https://github.com/badhex/OverExile/releases/tag/v0.3.2) · [SHA256SUMS](https://github.com/badhex/OverExile/releases/download/v0.3.2/SHA256SUMS)

| Computer | 0.3.2 archive |
| --- | --- |
| Linux on an Intel or AMD 64-bit PC | [overexile-v0.3.2-linux-x86_64.tar.gz](https://github.com/badhex/OverExile/releases/download/v0.3.2/overexile-v0.3.2-linux-x86_64.tar.gz) |
| Windows on an Intel or AMD 64-bit PC | [overexile-v0.3.2-windows-x86_64.zip](https://github.com/badhex/OverExile/releases/download/v0.3.2/overexile-v0.3.2-windows-x86_64.zip) |
| macOS on Apple silicon | [overexile-v0.3.2-macos-arm64.zip](https://github.com/badhex/OverExile/releases/download/v0.3.2/overexile-v0.3.2-macos-arm64.zip) |
| macOS on an Intel Mac | [overexile-v0.3.2-macos-x86_64.zip](https://github.com/badhex/OverExile/releases/download/v0.3.2/overexile-v0.3.2-macos-x86_64.zip) |

The archives contain the app and its updater. Extract the entire archive into a writable folder dedicated to OverExile. Keep the bundled files together. Each archive includes a platform-specific `RUNTIME.md`.

## Linux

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
4. Open `OverExile.app`. If prompted, allow OverExile under **System Settings → Privacy & Security → Screen & System Audio Recording**.
5. If macOS requests a restart, quit and reopen OverExile.

The macOS bundle uses ad hoc signing and lacks Apple notarization. The Windows release lacks an Authenticode publisher signature. Windows and macOS gameplay support is experimental. The release notes list the tested platforms. [Release notes](https://github.com/badhex/OverExile/releases)

## First launch

1. Start PoE2 in windowed or borderless mode.
2. Open the game’s passive tree.
3. Select a build from **Builds**. For a first build, use **Import**.
4. For a click-through game tree, choose **Classic** in Solved Exile’s appearance settings and open **Passives**.

The version button in the planner’s upper-right bar shows which OverExile build is running. For this release it reads **OverExile v0.3.2**. For a terminal check, run the version command for your platform from the extracted folder. [Version commands](https://github.com/badhex/OverExile/wiki/Command-line)

![OverExile v0.3.2 and the adjacent reload button.](https://raw.githubusercontent.com/wiki/badhex/OverExile/images/version-032.png)

The planner needs an internet connection. OverExile downloads the public passive-tree data on first use. To edit builds with the game closed, use `--planner-only`. [Builds and imports](https://github.com/badhex/OverExile/wiki/Builds-and-imports) · [Command line](https://github.com/badhex/OverExile/wiki/Command-line)
