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
