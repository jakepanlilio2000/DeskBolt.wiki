Install the **Host** on the computer you want to reach and the **Viewer** on the device you will use to connect. Set a host password, then add the host's IP address or DNS name in the viewer. Allow inbound TCP port **4899** on the host firewall if you use the default port.

The first connection shows the host certificate's SHA-256 fingerprint. Confirm it with the host administrator before accepting it. DeskBolt saves the approved fingerprint locally and alerts you if it changes.

### Desktop session controls

- **Cursor Sync** displays the host cursor over the remote desktop. Supported capture backends send its shape and position separately from the screen image.
- **Clipboard → Send Local Clipboard** sends text, PNG images, HTML, or a list of file paths. **Auto-sync clipboard** receives clipboard changes from the active full-control session. Set the size limit under **Options → Display & Input** or with `clipboard_max_bytes` in the host's `config.toml`.
- Drop local files on the remote desktop to upload them to the directory selected in **Files**, or to the host user's Desktop when no directory is selected. Transfer progress appears on the canvas.
- **Type Clipboard** sends clipboard text as keystrokes in full-control sessions. The default shortcut is **Ctrl+Shift+V** and the default delay is **10 ms** per character. The shortcut and delay are configurable in **Options**. For firmware consoles and nested desktops, match the target keyboard layout to US scan codes. Unicode entry depends on the target application and input backend.

### Windows

Download the x64 setup executable and select the components you need. When installing the host, set a password during setup. The installer registers and starts the host service.

The ZIP contains standalone binaries. To run the host from the archive, open PowerShell in the extracted directory.

```powershell
.\deskbolt-server.exe --set-password
.\deskbolt-server.exe --console
```

To configure a standalone installation as a service, run `.\deskbolt-server.exe --install` from an elevated PowerShell session. Use `.\deskbolt-server.exe --settings` to manage host preferences.

### Linux

Choose the x86-64 package for your distribution. Install the host and viewer packages you need.

| Distribution | Install command |
| --- | --- |
| Debian, Ubuntu, or Mint | `sudo apt install ./deskbolt-server_*.deb ./deskbolt-viewer_*.deb` |
| Fedora or RHEL | `sudo dnf install ./deskbolt-server-*.rpm ./deskbolt-viewer-*.rpm` |
| openSUSE | `sudo zypper install ./deskbolt-server-*.rpm ./deskbolt-viewer-*.rpm` |
| Arch Linux | `sudo pacman -U ./deskbolt-*.pkg.tar.zst` |

The portable archive contains both binaries in its top-level directory. The AppImage launches the viewer. Make it executable with `chmod +x` before opening it.

```bash
sudo deskbolt-server --set-password
sudo deskbolt-server --install
```

On Wayland, approve the screen-sharing prompt when DeskBolt requests access. For remote input, the host needs access to `/dev/uinput`.

### macOS

Open the universal disk image and drag **DeskBolt Viewer** into Applications. If you want to host connections, copy `bin/deskbolt-server` from the image to `/usr/local/bin/`.

```bash
sudo /usr/local/bin/deskbolt-server --set-password
sudo /usr/local/bin/deskbolt-server --install
```

In **System Settings → Privacy & Security**, grant the host **Screen Recording** for viewing and **Accessibility** for remote control.

### Android

Install the APK on a device with Android 8.0 or later, then open the viewer and add a host. Tap or drag with one finger to operate the pointer. Use a two-finger tap to right-click and a two-finger drag to scroll. The session toolbar has a virtual keyboard for full-control connections.

See the [developer reference](https://github.com/jakepanlilio2000/DeskBolt#developer-reference) for source builds.
