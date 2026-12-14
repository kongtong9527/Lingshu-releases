<div align="center">

<img src="screenshots/00-banner.jpeg" alt="Lingshu for iOS" width="100%">

# Lingshu · iOS Releases

**Plugin-driven all-in-one content reader — Comics · Videos · News · AI Plugin Dev · Translation**

[简体中文](README.md) · [English](README.en.md)

[![Platform](https://img.shields.io/badge/Platform-iOS%2017%2B-111216?style=flat-square&logo=apple&logoColor=FFD400)](#installation--plugins)
[![Latest release](https://img.shields.io/github/v/release/kongtong9527/Lingshu-releases?display_name=tag&sort=semver&style=flat-square&color=FFD400&labelColor=111216)](https://github.com/kongtong9527/Lingshu-releases/releases/latest)
[![Distribution](https://img.shields.io/badge/IPA-Unsigned%20Sideload-2b2d31?style=flat-square)](#installation--plugins)
[![Plugins](https://img.shields.io/badge/Bundled%20Plugins-0-2b2d31?style=flat-square)](#3-add-a-plugin-repository)

[Latest Release](https://github.com/kongtong9527/Lingshu-releases/releases/latest) · [Installation](#installation--plugins) · [Features](#features) · [Conventions](#repository-conventions) · [Related Repos](#related-repositories)

</div>

---

This repository is the **installation package page** for Lingshu on iOS. It hosts only the IPA assets, documentation, UI screenshots, and update feed (`feed.json`) — **no source code**.

> [!IMPORTANT]
> - **Unsigned IPA only**: re-sign it with AltStore / Sideloadly / ESign using your own Apple ID before installing.
> - **No bundled plugins**: after first launch, go to the Plugins tab → Repository (top right) → Add Official Example Repository, or add your own trusted plugin repository.
> - **Disclaimer**: for technical study only. This project does not provide, host, review, or endorse any plugin or any site a plugin reads; users are responsible for their own use.
> - **Distribution boundary**: no OTA, TestFlight, enterprise signing, auto-update, or installation support.

> [!NOTE]
> All screenshots use **fictional demo data** for interface illustration only. The public build ships with no plugins; add your own repository after installation as described below.

---

## Highlights

| Capability | Summary |
| --- | --- |
| **Custom Aggregated Home** | Cross-plugin layout with 16 module styles and switchable home profiles |
| **Plugin Ecosystem & Global Search** | Sandboxed `.plugin.js` runtime, multi-repo manager, and cross-plugin search |
| **Comic Reader & Video Player** | Continuous chapter stream with prefetch; HLS / MP4 playback cache, episodes & speed |
| **AI Plugin Development** | Build and debug `.plugin.js` via in-app AI chat with custom providers & reasoning levels |
| **Image & Text Translation** | Local/cloud 3-stage comic dialogue translation plus per-plugin text translation |
| **Stats & Encrypted Backup** | Favorites, history, heatmaps, `.lsbk` AES-256-GCM backups, and WebDAV sync |

---

## Installation & Plugins

### 1. Download the Latest IPA

Download `Lingshu-<version>.ipa` (tag `v<version>`) from [**GitHub Releases (Latest)**](https://github.com/kongtong9527/Lingshu-releases/releases/latest). Release notes cover only that version's changes; the asset SHA256 is available in the `digest` field via the GitHub API.

### 2. Sideload & Re-sign (iOS 17.0+)

1. Import the `.ipa` into a sideloading tool on your iPhone / iPad and re-sign it:
   - [AltStore](https://altstore.io/)
   - [Sideloadly](https://sideloadly.io/)
   - ESign, etc. (verify provenance yourself)
2. Free Apple ID signatures last **7 days**; paid developer accounts last **1 year**. Re-sign after expiry.
3. After installing, trust your developer certificate in iOS Settings → General → VPN & Device Management.

> [!NOTE]
> An unsigned IPA cannot be installed by tapping it in the Files app; it must be re-signed through a sideloading tool first.

### 3. Add a Plugin Repository

The public build ships with zero plugins. On first launch:

1. Open the **Plugins** tab.
2. Tap **Repository** (top right) → **Add Official Example Repository** (clean examples from [`lingshu-plugins`](https://github.com/kongtong9527/lingshu-plugins)).
3. Or manually add any third-party plugin repository you trust.

> [!CAUTION]
> Adding a repository extends your trust boundary — only add sources you trust. Plugins run inside the app's JavaScriptCore sandbox, but **the sandbox is not a security boundary** and cannot contain malicious code.

---

## Features

### Custom Home & Plugin Ecosystem

- **Custom Home**: A cross-plugin aggregation page rather than a fixed feed. Switch between multiple home configurations at any time (long-press the Home tab); arrange a top carousel and module stream using 16 built-in styles (poster rail, double-row wall, list previews, focus banner, people row, continue-watching, rankings, etc.) fed by plugin lists, explore sections, search terms, or local watch history.
- **Plugins & Global Search**: Every site capability comes from `.plugin.js` running in a JavaScriptCore sandbox with curated `$lib` APIs. Includes a dedicated Plugin Manager (multi-repo editing, batch install/uninstall, update badges, repo caching) and one-tap site cookie clearing synced with the host CookieJar. Native global search queries across installed plugins, with inline filter search, Pinyin matching, and batched multi-select.

<table>
  <tr>
    <td align="center"><img src="screenshots/01-home.png" width="260" alt="Custom home"><br><sub>Custom Home</sub></td>
    <td align="center"><img src="screenshots/02-plugins.png" width="260" alt="Plugins"><br><sub>Plugins & Sources</sub></td>
  </tr>
</table>

### Detail, Comic Reader & Video Player

- **Detail Page**: Renders mixed content blocks — articles, videos, chapters, episodes, recommendations, and tags. Video details highlight playback, quality, and episodes; article details support text selection, translation, favorites, and sharing.
- **Comic Reader**: Continuous chapter stream that seamlessly advances to the next chapter, with in-chapter pagination and forward/backward prefetch, pinch zoom, progress slider, chapter capsule, and a built-in image-translation toggle.
- **Video Player**: HLS and MP4 playback with built-in playback cache, quality switching, episode picker, speed control, lock, and resume. Playback position is saved on pause, exit, and episode changes.

<table>
  <tr>
    <td align="center"><img src="screenshots/04-detail.png" width="240" alt="Detail"><br><sub>Detail Page</sub></td>
    <td align="center"><img src="screenshots/05-reader.png" width="240" alt="Comic reader"><br><sub>Comic Reader</sub></td>
    <td align="center"><img src="screenshots/06-player.png" width="240" alt="Video player"><br><sub>Video Player</sub></td>
  </tr>
</table>

### AI Plugin Development & Translation

- **AI Plugin Development**: Write and debug `.plugin.js` directly in the app via AI chat with Markdown rendering, streaming output, collapsible reasoning blocks, and horizontal draft code preview. Supports custom AI providers with `/models` sync, model and reasoning-effort switching, and session history management.
- **Image & Text Translation**:
  - **Image translation**: Detects and overlays translated dialogue inside the comic reader; detection, recognition, and translation stages can each use a local model or a cloud engine.
  - **Text translation**: Toggle original/translated text on detail pages and in the reader, with per-plugin switches.
  - Cloud translation shares unified AI providers; API keys stay strictly in the system Keychain, and translations are cached by source text with automatic invalidation on model/prompt changes.

<table>
  <tr>
    <td align="center"><img src="screenshots/11-ai-dev.png" width="260" alt="AI plugin development"><br><sub>AI Plugin Dev</sub></td>
    <td align="center"><img src="screenshots/08-translation.png" width="260" alt="Translation settings"><br><sub>Translation</sub></td>
  </tr>
</table>

### Data, Encrypted Backup & Settings

- **Data, History & Favorites**: Summarizes favorites and history with daily/weekly/monthly counts, chapter badges, activity timeline, watch heatmap, monthly top 3, and type breakdown. Favorites support folders, moving, read marks, and batch editing; statistics report real counts and activity only — never invented watch time.
- **Backup & Sync**: `.lsbk` encrypted containers (AES-256-GCM) exportable to Files or via the share sheet, with async progress for large backups. Eight whitelisted scopes (home configs, plugin repos, installed plugins, favorites, history, settings, AI plugin dev data with sub-scopes, and plugin login state) are individually toggleable. Supports WebDAV manual sync, multi-file rotation, and pre-validated transactional restore; plugin login state is excluded by default.
- **Settings**: Unified appearance (system / light / dark), reading, playback, translation, network/security, image reveal animations (including progressive blur-to-sharp), and on-demand cache cleanup.

<table>
  <tr>
    <td align="center"><img src="screenshots/03-data.png" width="200" alt="Data page"><br><sub>Data</sub></td>
    <td align="center"><img src="screenshots/10-favorites.png" width="200" alt="Favorites"><br><sub>Favorites</sub></td>
    <td align="center"><img src="screenshots/09-backup.png" width="200" alt="Backup and sync"><br><sub>Backup & Sync</sub></td>
    <td align="center"><img src="screenshots/07-settings.png" width="200" alt="Settings"><br><sub>Settings</sub></td>
  </tr>
</table>

---

## Repository Conventions

- **IPA only**: the git tree contains only `README.md`, `README.en.md`, `feed.json`, and images under `screenshots/`. Binary assets live exclusively on GitHub Releases; source code is not public.
- **Unsigned & neutral bundle ID**: fixed to `com.lingshu.ios`, with no real team ID, provisioning profile, or device UDID.
- **Zero bundled plugins**: no `.plugin.js` files ship inside the public package.
- **Screenshots**: fictional demo data and locally generated assets only.
- **Versioning**: matches the app's `MARKETING_VERSION`, with tag `v<version>` and asset `Lingshu-<version>.ipa`.

## Related Repositories

| Repository | Purpose |
| --- | --- |
| [`kongtong9527/lingshu-plugins`](https://github.com/kongtong9527/lingshu-plugins) | Official example plugin repository |
| [`kongtong9527/lingshu-runtime`](https://github.com/kongtong9527/lingshu-runtime) | Node.js plugin sandbox runtime & CLI |
| [`kongtong9527/lingshu-devconsole`](https://github.com/kongtong9527/lingshu-devconsole) | Visual web debugging console for plugins |
