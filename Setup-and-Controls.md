In a Full Control session, **Match Viewer Window Size** temporarily changes the selected host display to a supported mode and restores it after the session. **Blank Remote Screen** and **Lock Remote Keyboard & Mouse** are separate controls. Enable each action in Host Settings before using it. Headless capture requires a compatible virtual display provider or an existing graphical session that supports a virtual screen.


System audio is off by default. Enable **Allow System Audio Forwarding** in the host settings, then select **System Audio** in the Viewer toolbar. Set playback defaults under **Tools → Options → Audio & Chat**. Linux requires a compatible desktop audio service in the active session. On macOS 14.6 or later, grant system audio recording permission and select an output device without a microphone.

Install the **Host** on the computer you want to reach and the **Viewer** on the device you will use to connect. Set a host password, then add the host's IP address or DNS name in the viewer. Allow inbound TCP port **4899** on the host firewall if you use the default port.

The first connection shows the host certificate's SHA-256 fingerprint. Confirm it with the host administrator before accepting it. DeskBolt saves the approved fingerprint locally and alerts you if it changes.

### Desktop session controls

- Select **Record Session**, choose a local .dbrec file, then select **Start Recording**. **Stop Recording** saves the indexed video and any active voice or system audio. Open the file in **Tools → Session Replay Player** to scrub the timeline, choose a display, change speed from ½× to 4×, or export that display with mixed audio as MP4 or WebM. Replay needs a compatible decoder for the video stored in the recording.
- Open **Annotate** to draw freehand marks, arrows, or rectangles, or use the fading laser pointer. **Clear Annotations** removes the marks. The host must allow desktop messages. On Linux, the overlay requires X11 or a desktop compositor that supports overlay surfaces.
- **Viewers** shows the connected operators and who has control. When the host allows only one controller, select **Request Control** and wait for that operator to select **Hand Off Control**. Host access rules still apply. Enable **Ghost Cursors** in **Viewers** to share your pointer position and see other participating operators' named pointers.
- **Cursor Sync** displays the host cursor over the remote desktop. Supported capture backends send its shape and position separately from the screen image.
- **Clipboard → Send Local Clipboard** sends text, PNG images, HTML, or a list of file paths. **Auto-sync clipboard** receives clipboard changes from the active full-control session. Set the size limit under **Options → Display & Input** or with `clipboard_max_bytes` in the host's `config.toml`.
- Drop local files on the remote desktop to upload them to the directory selected in **Files**, or to the host user's Desktop when no directory is selected. Transfer progress appears on the canvas.
- To resume an interrupted copy, reconnect and queue the same source and destination. DeskBolt verifies the retained bytes before resuming. Upload checkpoints are eligible for resume for 24 hours by default.
- In **Compare & Sync**, enter one exclusion rule per line and select **Scan folders**. Both folders use the same rules, such as `target/` to skip build directories and `*.tmp` to skip temporary files.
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

To run the host in your signed-in desktop session, set its password and start it as your user with `deskbolt-server --set-password` and `deskbolt-server --console`. This uses per-user settings and enables desktop alerts, connection approval, and a panel menu on desktops with a compatible system tray. If a host service is already running, stop it or choose another port. Screen blanking needs a desktop that supports it. The blanking overlay can also appear in the remote view.

### macOS

Open the universal disk image and drag **DeskBolt Viewer** into Applications. If you want to host connections, copy `bin/deskbolt-server` from the image to `/usr/local/bin/`.

```bash
sudo /usr/local/bin/deskbolt-server --set-password
sudo /usr/local/bin/deskbolt-server --install
```

In **System Settings → Privacy & Security**, grant the host **Screen Recording** for viewing and **Accessibility** for remote control.

For the menu bar host, run `/usr/local/bin/deskbolt-server --set-password` and `/usr/local/bin/deskbolt-server --console` from your signed-in account. This uses per-user settings and allows local connection approval and desktop alerts. If a host service is already running, stop it or choose another port. To start the host at login, enable **Start host automatically with operating system** in Host Settings. macOS can require additional permission for power actions.

### Android

Install the APK on a device with Android 8.0 or later, then open the viewer and add a host. Tap or drag with one finger to operate the pointer. Use a two-finger tap to right-click and a two-finger drag to scroll. The session toolbar has a virtual keyboard for full-control connections.

To share an Android device, open **DeskBolt Host**, enter a host password, and select **Start Sharing**. Confirm screen capture in the system dialog. For remote control, enable DeskBolt in **Accessibility Settings**. A full-control viewer can drag, long-press, scroll, type into supported fields, and use the **Device** menu for navigation and system actions. Device locking requires Android 9 or later and the host's power permission. Text and HTML clipboard sharing follows the system's clipboard access rules. On recent Android versions, reading local clipboard changes generally requires DeskBolt to have focus. Stop sharing from the host screen or its notification.

See the [developer reference](https://github.com/jakepanlilio2000/DeskBolt#developer-reference) for source builds.
