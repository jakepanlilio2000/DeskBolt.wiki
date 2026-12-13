**Latest published version** [v0.1.1-beta10](https://github.com/jakepanlilio2000/DeskBolt/releases/tag/v0.1.1-beta10) · **Workspace version** `0.1.1-beta10` · [Source 919d96e](https://github.com/jakepanlilio2000/DeskBolt/tree/919d96ec4084eb805abaebcc7da03fee5eb0a050)

Choose a version from [Releases](https://github.com/jakepanlilio2000/DeskBolt/releases). Get the installer and checksum list from that same release. These examples use [v0.1.1-beta10](https://github.com/jakepanlilio2000/DeskBolt/releases/tag/v0.1.1-beta10).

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

### Files published for v0.1.1-beta10

- [`DeskBolt-v0.1.1-beta10-SHA256SUMS.txt`](https://github.com/jakepanlilio2000/DeskBolt/releases/download/v0.1.1-beta10/DeskBolt-v0.1.1-beta10-SHA256SUMS.txt)
- [`DeskBolt-v0.1.1-beta10-android.apk`](https://github.com/jakepanlilio2000/DeskBolt/releases/download/v0.1.1-beta10/DeskBolt-v0.1.1-beta10-android.apk)
- [`DeskBolt-v0.1.1-beta10-linux-x86_64.AppImage`](https://github.com/jakepanlilio2000/DeskBolt/releases/download/v0.1.1-beta10/DeskBolt-v0.1.1-beta10-linux-x86_64.AppImage)
- [`DeskBolt-v0.1.1-beta10-linux-x86_64.tar.gz`](https://github.com/jakepanlilio2000/DeskBolt/releases/download/v0.1.1-beta10/DeskBolt-v0.1.1-beta10-linux-x86_64.tar.gz)
- [`DeskBolt-v0.1.1-beta10-macos-universal.dmg`](https://github.com/jakepanlilio2000/DeskBolt/releases/download/v0.1.1-beta10/DeskBolt-v0.1.1-beta10-macos-universal.dmg)
- [`DeskBolt-v0.1.1-beta10-windows-x64-setup.exe`](https://github.com/jakepanlilio2000/DeskBolt/releases/download/v0.1.1-beta10/DeskBolt-v0.1.1-beta10-windows-x64-setup.exe)
- [`DeskBolt-v0.1.1-beta10-windows-x64.zip`](https://github.com/jakepanlilio2000/DeskBolt/releases/download/v0.1.1-beta10/DeskBolt-v0.1.1-beta10-windows-x64.zip)
- [`deskbolt-0.1.1_beta10-1-x86_64.pkg.tar.zst`](https://github.com/jakepanlilio2000/DeskBolt/releases/download/v0.1.1-beta10/deskbolt-0.1.1_beta10-1-x86_64.pkg.tar.zst)
- [`deskbolt-server-0.1.1-beta10-1.x86_64.rpm`](https://github.com/jakepanlilio2000/DeskBolt/releases/download/v0.1.1-beta10/deskbolt-server-0.1.1-beta10-1.x86_64.rpm)
- [`deskbolt-server_0.1.1-beta10_amd64.deb`](https://github.com/jakepanlilio2000/DeskBolt/releases/download/v0.1.1-beta10/deskbolt-server_0.1.1-beta10_amd64.deb)
- [`deskbolt-viewer-0.1.1-beta10-1.x86_64.rpm`](https://github.com/jakepanlilio2000/DeskBolt/releases/download/v0.1.1-beta10/deskbolt-viewer-0.1.1-beta10-1.x86_64.rpm)
- [`deskbolt-viewer_0.1.1-beta10_amd64.deb`](https://github.com/jakepanlilio2000/DeskBolt/releases/download/v0.1.1-beta10/deskbolt-viewer_0.1.1-beta10_amd64.deb)

## Verify the file

Find the exact filename in the release's `SHA256SUMS.txt`. Compare all 64 hexadecimal characters against the local result. Case does not matter. A match confirms your copy matches the listed file. Also check the source of the checksum list.

**Windows** · Run in PowerShell from the download directory.

```powershell
Get-FileHash -Algorithm SHA256 .\DeskBolt-v0.1.1-beta10-windows-x64.zip
```

**Linux**

```sh
sha256sum DeskBolt-v0.1.1-beta10-linux-x86_64.tar.gz
```

**macOS**

```sh
shasum -a 256 DeskBolt-v0.1.1-beta10-macos-universal.dmg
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

## Recent changes

- **In development** · chore(repo): keep workspace tooling and planning notes local ([a713612](https://github.com/jakepanlilio2000/DeskBolt/commit/a713612))
- feat(wiki): render all 17 guides from versioned sources and release assets ([1d52270](https://github.com/jakepanlilio2000/DeskBolt/commit/1d52270))
- ci(release): ship and audit the package builder on desktop platforms ([5c94564](https://github.com/jakepanlilio2000/DeskBolt/commit/5c94564))
