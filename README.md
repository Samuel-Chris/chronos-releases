# Chronos Releases

Public release downloads for **Chronos Desktop** — a dedicated desktop launcher and lean Chromium runtime optimized for 3D web games (macOS & Windows).

> **Note:** This repository hosts compiled installers and release notes only. Source code is maintained separately.
> Full documentation: [https://chronoslauncher.com/docs](https://chronoslauncher.com/docs)

## Current Release

- **Version:** `v0.1.0-beta.1` (Beta)
- **Platforms:**
  - macOS (Apple Silicon `arm64`) — `Chronos-0.1.0-beta.1-mac-arm64.dmg`
  - Windows 10/11 (`x64`) — `Chronos-0.1.0-beta.1-win-x64.exe`

Download the latest installer from the [Releases](../../releases) page.

---

## Installation

Beta builds are not yet signed with paid Apple notarization or Windows EV code-signing certificates, so your OS will show a one-time warning on first launch.

### macOS (Apple Silicon)

1. Open `Chronos-0.1.0-beta.1-mac-arm64.dmg` and drag **Chronos** into **Applications**.
2. Launch **Chronos** once. If macOS displays *"Chronos Not Opened — Apple could not verify…"*, click **Done** (do not click Move to Bin).
3. Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to *"Chronos was blocked to protect your Mac"*.
4. Confirm **Open Anyway** and authenticate with Touch ID or your password.

Alternatively, clear the quarantine attribute in Terminal:

```bash
xattr -cr /Applications/Chronos.app
```

### Windows 10 / 11 (x64)

1. Download `Chronos-0.1.0-beta.1-win-x64.exe`.
2. If Microsoft Edge warns *"Make sure you trust Chronos… before you open it"*, click the **down arrow (⌄)** next to **Delete** → **Keep** → **Show more** → **Keep anyway**.
3. Run the installer. If **Microsoft Defender SmartScreen** appears (*"Windows protected your PC"*), click **More info** → **Run anyway**.

---

## Data & Uninstalling

Uninstalling or upgrading Chronos preserves your library, settings, and game saves:
- **macOS:** `~/Library/Application Support/Chronos`
- **Windows:** `%APPDATA%\Chronos`

To completely reset Chronos, quit the app and delete that folder.

## Versioning

Chronos uses Semantic Versioning with pre-release tags for beta builds:
- Beta builds: `v0.1.0-beta.1`, `v0.1.0-beta.2`, …
- Stable releases: `v0.1.0`, `v0.2.0`, …
