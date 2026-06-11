# Topic Radar — releases

Public release channel for **Topic Radar**, a local-LLM research radar. This
repository hosts the signed application binaries and the auto-updater manifest
(`latest.json`); the application **source is kept in a private repository**.

## Downloads

Grab the latest build for your platform from the
[Releases](https://github.com/erikgraf/topic-radar-releases/releases/latest)
page:

- **macOS** — `Topic Radar_<version>_aarch64.dmg`
- **Windows** — `Topic Radar_<version>_x64-setup.exe` / `.msi`
- **Linux** — `.AppImage` or `.deb`

The app ships with no model weights (they are multi-GB); on first run, open
**Settings → Models** and download the required embedding model plus a
generation model.

## Installing

These builds are **signed for integrity but not yet notarized** by Apple /
Microsoft (that needs paid developer certificates), so the OS shows a one-time
warning on first launch. This is expected — here is how to open it.

### macOS

1. Open the `.dmg` and drag **Topic Radar** to **Applications**.
2. The first launch is blocked with *"Apple could not verify Topic Radar is
   free of malware."* Open it one of these ways:
   - **Right-click** the app → **Open** → **Open** again, **or**
   - **System Settings → Privacy & Security**, scroll down, click **Open
     Anyway** next to Topic Radar.
   - Terminal equivalent: `xattr -dr com.apple.quarantine "/Applications/Topic Radar.app"`
3. After opening once, it launches normally every time.

> If you ever see *"Topic Radar is damaged"* you are on an old (≤ 0.10.2)
> build — download 0.10.3 or later, which fixes the signature.

### Windows

Run the `.exe` / `.msi`. SmartScreen may say *"Windows protected your PC"* —
click **More info → Run anyway**.

### Linux

- **AppImage**: `chmod +x Topic*.AppImage` then run it.
- **deb**: `sudo dpkg -i Topic*.deb` · **rpm**: `sudo rpm -i Topic*.rpm`

## Updates

The app checks this repository's latest release and installs signed updates in
place (Settings → *Check for updates*). Updates are verified against a minisign
public key compiled into the app, so only releases signed with the matching
private key are accepted.

## How releases are built

The **Publish release** workflow checks out the private source at a given tag
over a read-only deploy key, builds macOS / Windows / Linux bundles with
[`tauri-action`](https://github.com/tauri-apps/tauri-action), signs them, and
publishes them here. Source is never exposed.
