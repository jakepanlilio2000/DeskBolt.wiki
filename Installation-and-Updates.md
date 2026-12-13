Choose a version from [Releases](https://github.com/jakepanlilio2000/DeskBolt/releases). Get the installer and checksum list from that same release. These examples use [v0.1.1-beta9](https://github.com/jakepanlilio2000/DeskBolt/releases/tag/v0.1.1-beta9), a prerelease.

## Package chooser

| System | File ending | Best fit |
| --- | --- | --- |
| Windows x64 | `windows-x64-setup.exe` | Installed host service or viewer |
| Windows x64 | `windows-x64.zip` | Portable host, viewer and package builder |
| Linux x86-64 | `.deb` or `.rpm` | Separate host and viewer packages |
| Linux x86-64 | `.pkg.tar.zst` | Arch package |
| Linux x86-64 | `linux-x86_64.tar.gz` | Extracted desktop binaries and builder |
| Linux x86-64 | `.AppImage` | Standalone viewer |
| macOS | `macos-universal.dmg` | Universal apps and command-line tools |
| Android | `android.apk` | [Viewer and attended screen sharing](https://github.com/jakepanlilio2000/DeskBolt/wiki/Android-Guide) |

See the [setup reference](https://github.com/jakepanlilio2000/DeskBolt/wiki/Setup-and-Controls) for platform-specific installation commands. The desktop package builder and the fleet command-line client are separate programs.

## Verify the file

Find the exact filename in the release's `SHA256SUMS.txt`. Compare all 64 hexadecimal characters against the local result. Case does not matter. A match confirms your copy matches the listed file. Also check the source of the checksum list.

**Windows** · Run in PowerShell from the download directory.

```powershell
Get-FileHash -Algorithm SHA256 .\DeskBolt-v0.1.1-beta9-windows-x64.zip
```

**Linux**

```sh
sha256sum DeskBolt-v0.1.1-beta9-linux-x86_64.tar.gz
```

**macOS**

```sh
shasum -a 256 DeskBolt-v0.1.1-beta9-macos-universal.dmg
```

If the values differ, stop. Check for a partial download, renamed file or mismatched version. Obtain a fresh copy before running it.

## Choose how the host runs

**Windows.** Extract the ZIP into a new folder before launching `deskbolt-server.exe` or `deskbolt-viewer.exe`. In the portable dashboard, review **Settings**, then choose **Start Sharing**. Double-click the tray icon to restore the dashboard. Right-click for **Settings**, **Disconnect All**, **Stop Sharing** and **Exit Host**. Closing the portable dashboard stops that host. The installed service has a separate lifecycle.

**Linux.** Use the signed-in desktop session when you need local approval prompts and panel controls. Approve the intended display if a screen-sharing prompt appears. Remote input needs the appropriate permissions for `/dev/uinput`. A background service and a desktop process cannot both listen on the same address and port.

**macOS.** Open the disk image and copy the apps you need. Grant **Screen Recording** for viewing and **Accessibility** for control. A system service and a signed-in menu bar host may read different settings. Check the [host directories](https://github.com/jakepanlilio2000/DeskBolt/wiki/Host-Settings-and-Access) before making changes.

## Upgrade with a recovery path

1. Note the current version, port and verified host fingerprint. Keep the previous installer and a protected backup of your settings.
2. Finish transfers, stop recordings and disconnect viewers. Make sure someone can reach the host locally.
3. Update the existing installation or extract the new version separately. Keep one listener active on the chosen port.
4. Repeat the [first connection check](https://github.com/jakepanlilio2000/DeskBolt/wiki/First-Connection) and test the functions your users need.
5. If the new version fails, record the symptom. Preserve newer data before returning to a known working installation.

**Related** · [Branded bundles](https://github.com/jakepanlilio2000/DeskBolt/wiki/Package-Builder) · [Release history](https://github.com/jakepanlilio2000/DeskBolt/wiki/Release-History)
