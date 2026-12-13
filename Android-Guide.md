**Latest published version** [v0.1.1-beta10](https://github.com/jakepanlilio2000/DeskBolt/releases/tag/v0.1.1-beta10) · **Workspace version** `0.1.1-beta10` · [Source c1369ae](https://github.com/jakepanlilio2000/DeskBolt/tree/c1369ae6c307c694523ca1d0ed5f1e71b201c00f)

Download [`DeskBolt-v0.1.1-beta10-android.apk`](https://github.com/jakepanlilio2000/DeskBolt/releases/download/v0.1.1-beta10/DeskBolt-v0.1.1-beta10-android.apk) from [v0.1.1-beta10](https://github.com/jakepanlilio2000/DeskBolt/releases/tag/v0.1.1-beta10).

The Android app includes the viewer and host. It supports Android 8.0 or newer and includes `arm64-v8a` and `x86_64` libraries. Check the guest architecture when using an emulator. The desktop CPU alone does not identify the guest.

## Install or update

1. Choose a release that includes an APK. Get the APK and checksum list from that same release.
2. Verify the APK, then open it on the intended device or emulator instance.
3. Check that the app opens and that existing saved connections are still present before changing anything.

### Three different fingerprints

| Value | What it identifies |
| --- | --- |
| File SHA-256 | One exact APK download. It changes when the file changes. |
| Signing certificate SHA-256 | The identity signing the app. This matters for updates. |
| Host certificate SHA-256 | The computer you connect to. This is separate from app signing. |

The **v0.1.1-beta10 APK file** SHA-256 is

```text
aea6f72add93f631af01f41d5cfdb349cd62937255558703970bb13fc5fa2a49
```

For comparison, the **historical v0.1.1-beta7 and v0.1.1-beta9** packages shared this signing certificate SHA-256. Verify the signer of a new build separately.

```text
A2:D1:38:44:8E:E2:ED:D8:ED:CE:71:78:2A:AC:4F:40:77:F4:17:AA:BD:F0:D8:9D:1B:7D:C1:C8:64:1A:58:94
```

### “App already exists” or error −7

A conflicting installation can have the same application ID, `com.stacksync.deskbolt`, with a different signing certificate. The dialog alone cannot establish which build is installed. Android checks [update compatibility](https://developer.android.com/google/play/app-updates), including signing identity and version.

- Confirm the emulator instance and the version and source of the installed app. Check whether the new package is older.
- Keep the existing app installed if you need its data. Try the signed APK on a spare device or fresh emulator instance first.
- For an in-place update, obtain a compatible signed build. If replacing an incompatible installation, **back up your saved connections and settings first**. Uninstalling removes local app data.
- Root access is unnecessary for a normal installation. Leave package signature checks enabled.

## Control a desktop

Connect in **Full Control**. Switch modes on the floating bar.

| Gesture | Direct Touch | Virtual Trackpad |
| --- | --- | --- |
| Tap | Click the touched location | Click at the pointer |
| Slide one finger | Drag directly | Move the pointer relative to its current position |
| Tap twice, hold and move | Begin a drag | Drag from the pointer position |
| Two-finger tap | Right-click | Right-click at the pointer |
| Two-finger drag | Scroll | Scroll |

Use **Ctrl**, **Alt**, **Win**, **Tab**, **Esc** or **F1–F12** for keys missing from the on-screen keyboard. **Virtual Keyboard** opens typing controls. If a physical key appears held, release it, switch away from the session and return. Test modifiers in an empty document.

## Share this device

Open **DeskBolt Host**, set a password and choose **Start Sharing**. Confirm the screen-capture prompt. For remote control, the device owner must enable DeskBolt in **Accessibility Settings**.

A permitted viewer can use **Device** navigation, drag, long-press and type in supported fields. Some apps restrict capture or input. Bring DeskBolt to the foreground when testing clipboard changes. Stop sharing from the host screen or notification and check that the viewer disconnects.

**Related** · [First connection](https://github.com/jakepanlilio2000/DeskBolt/wiki/First-Connection) · [Desktop workspace](https://github.com/jakepanlilio2000/DeskBolt/wiki/Desktop-Workspace)

## Recent changes

- **In development** · feat(android): show connection details and configure attended sharing ([c1369ae](https://github.com/jakepanlilio2000/DeskBolt/commit/c1369ae))
- feat(wiki): render all 17 guides from versioned sources and release assets ([1d52270](https://github.com/jakepanlilio2000/DeskBolt/commit/1d52270))
- fix(viewer): separate two-finger taps from scrolling per session ([2695ac2](https://github.com/jakepanlilio2000/DeskBolt/commit/2695ac2))
