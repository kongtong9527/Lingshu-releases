# Lingshu · iOS Installation Packages

[简体中文](README.md) · [English](README.en.md)

[![Platform](https://img.shields.io/badge/Platform-iOS%2017%2B-lightgrey.svg)](#installation)
[![Latest release](https://img.shields.io/github/v/release/kongtong9527/Lingshu-releases?display_name=tag&sort=semver)](https://github.com/kongtong9527/Lingshu-releases/releases/latest)

This repository is the **installation package page** for Lingshu on iOS. It hosts only the IPA asset,
this documentation, and UI screenshots — **no source code**.

<p align="center">
  <img src="screenshots/01-home.png" width="200" alt="Home">
  <img src="screenshots/04-detail.png" width="200" alt="Detail">
  <img src="screenshots/05-reader.png" width="200" alt="Comic reader">
  <img src="screenshots/06-player.png" width="200" alt="Video player">
</p>

> [!IMPORTANT]
> - **Unsigned IPA only**: re-sign it with AltStore / Sideloadly / ESign using your own Apple ID before installing.
> - **No bundled plugins**: after first launch, go to the Plugins tab → Repository (top right) → Add Official Example Repository, or add your own trusted plugin repository.
> - For technical study only. This project does not provide, host, review, or endorse any plugin or any site a plugin reads; users are responsible for their own use.
> - No OTA, TestFlight, enterprise signing, auto-update, or installation support.

> [!NOTE]
> Screenshots use **fictional demo data** for interface illustration only. The public build itself
> ships with no plugins; add your own repository after installation as described below.

## Download

[**Latest release**](https://github.com/kongtong9527/Lingshu-releases/releases/latest)

Each Release asset is named `Lingshu-<version>.ipa` with tag `v<version>`. Release notes list only
that version's changes; see below for installation. The SHA256 is available in the asset's `digest`
field (GitHub API).

## Features

### Custom home

The home tab is a cross-plugin aggregation page, not a fixed feed:

- Multiple home configurations you can switch at any time; long-press the Home tab to open the configuration menu.
- A carousel plus a freely arranged module stream, with 16 built-in styles: poster rail, double-row poster wall, list previews, focus banner, people row, continue-watching, rankings, and more.
- Modules can come from plugin-declared lists, explore sections, search terms, or the local watch history. Layout changes are saved immediately.

<p align="center"><img src="screenshots/01-home.png" width="260" alt="Custom home"></p>

### Plugins and content sources

Lingshu ships no content sources; every site capability comes from a `.plugin.js`:

- Add plugin repositories in the Plugins tab to get lists, categories, tag indexes, and search. Includes a dedicated Plugin Manager for repository editing, batch install/uninstall, update badges, and repository caching.
- Plugins run inside a JavaScriptCore sandbox and reach the network, storage, and decryption only through the curated `$lib` API. Both the in-app verification sheet and original webpage sheet support clearing site cookies in sync with the host CookieJar.
- The global search tab searches titles and keywords across installed plugins; the filter sheet supports inline search, Pinyin matching, and batched multi-select submission.

<p align="center"><img src="screenshots/02-plugins.png" width="260" alt="Plugins"></p>

### Detail page

- Renders mixed content blocks: articles, videos, chapters, episodes, recommendations, and tags.
- Video details provide a prominent play button, quality and episode entries; article details support long-press selection, text translation, favorites, and sharing.
- Favorites, playback position, and history are stored locally and restored on the next visit.

<p align="center"><img src="screenshots/04-detail.png" width="260" alt="Detail"></p>

### Comic reader

- Continuous chapter stream: reaching the end of a chapter seamlessly continues into the next one, with in-chapter pagination and forward/backward prefetch.
- Pinch zoom, progress slider, page count, and chapter progress capsule; reading progress is recorded per chapter and page.
- An image-translation toggle lives in the reader and can replace dialogue with translated text.

<p align="center"><img src="screenshots/05-reader.png" width="260" alt="Comic reader"></p>

### Video player

- HLS and MP4 playback with a built-in cache, quality switching, episode list, speed control, lock, and resume.
- Playback position is saved on pause, exit, and episode changes; watch history and per-episode progress roll up into the data page.

<p align="center"><img src="screenshots/06-player.png" width="260" alt="Video player"></p>

### AI plugin development

- Develop and debug `.plugin.js` plugins directly inside the app via AI chat, with Markdown rendering, streaming output, collapsible reasoning blocks, and horizontal draft code preview.
- Supports custom AI providers with `/models` capability sync, model and reasoning-effort switching, and session history with batch management.

<p align="center"><img src="screenshots/11-ai-dev.png" width="260" alt="AI plugin development"></p>

### Translation

- **Image translation**: detects and replaces comic dialogue inside the reader; the detection / recognition / translation stages can each use a local model or a cloud engine.
- **Text translation**: switch between original and translated text on detail pages and in the reader, with a per-plugin master switch.
- Cloud translation uses the unified AI providers with selectable models and reasoning effort. API keys live only in the system Keychain; translations are cached by source text and invalidated when the model or prompt changes.

<p align="center"><img src="screenshots/08-translation.png" width="260" alt="Translation settings"></p>

### Data, history, and favorites

- The Data tab summarizes all favorites and history: today / this week / this month record counts, chapter badges, activity timeline, watch heatmap, monthly top 3, and content-type distribution.
- Favorites and history are the two entries on the data page. Favorites support folders, moving, read marks, and batch editing; history aggregates episode/chapter progress per title.
- Optional blocks can be hidden. Statistics report record counts and activity only — never invented watch time.

<p align="center">
  <img src="screenshots/03-data.png" width="260" alt="Data page">
  <img src="screenshots/10-favorites.png" width="260" alt="Favorites">
</p>

### Backup and sync

- Backup files are `.lsbk` encrypted containers (AES-256-GCM), exportable to Files or through the system share sheet; large backups run asynchronously with parse and restore progress.
- Eight whitelisted backup scopes can be toggled individually: home configs, plugin repositories, installed plugins, favorites, watch history, settings, AI plugin dev data (with granular sub-scopes to keep backups compact), and plugin login state.
- WebDAV manual sync and multi-file rotation are supported; restore is pre-validated with transactional rollback, and plugin login state is excluded by default.

<p align="center"><img src="screenshots/09-backup.png" width="260" alt="Backup and sync"></p>

### Settings

Appearance, reading, playback, translation, network and security, and cache/storage all live in one place, with system / light / dark appearance, configurable image reveal animations (including progressive blur-to-sharp), and on-demand cache cleanup.

<p align="center"><img src="screenshots/07-settings.png" width="260" alt="Settings"></p>

## Installation

1. Download the latest `.ipa`.
2. Import it into a sideloading tool on your iPhone / iPad and re-sign it:
   - [AltStore](https://altstore.io/)
   - [Sideloadly](https://sideloadly.io/)
   - ESign, etc. (verify the provenance yourself)
3. Free Apple ID signatures last 7 days; paid developer accounts last 1 year. Re-sign after expiry.
4. After installing, trust your developer certificate in iOS Settings → General → VPN & Device Management.
5. Requires iOS 17.0 or later.

> [!NOTE]
> An unsigned IPA cannot be installed by tapping it in the Files app; it must be re-signed with a
> sideloading tool first.

## Plugins

The public build ships with no plugins. To add one:

1. Open the Plugins tab.
2. Top-right Repository → Add Official Example Repository (the clean examples in
   [`lingshu-plugins`](https://github.com/kongtong9527/lingshu-plugins)).
3. Or add any third-party plugin repository you trust.

Adding a repository extends your trust boundary; only add sources you trust. Plugins run inside the
app's JavaScriptCore sandbox, but **the sandbox is not a security boundary** and cannot contain
malicious code.

## Repository conventions

- **IPA only**: the git tree contains only `README.md`, `README.en.md`, `feed.json`, and the UI screenshots under
  `screenshots/`; every version's content lives in the `.ipa` asset on GitHub Releases. Source code is
  not public.
- **Unsigned**: the bundle id is the neutral `com.lingshu.ios`, with no real team ID, provisioning
  profile, or device UDID.
- **No bundled plugins**: the public build carries no `.plugin.js`; users add their own.
- **Screenshots**: fictional demo data and locally generated abstract covers only; no real site
  content or third-party assets.
- **Versioning**: matches the app's `MARKETING_VERSION`; tag `v<version>`, asset
  `Lingshu-<version>.ipa`.

## Links

- Plugins: [`kongtong9527/lingshu-plugins`](https://github.com/kongtong9527/lingshu-plugins)
- Runtime: [`kongtong9527/lingshu-runtime`](https://github.com/kongtong9527/lingshu-runtime)
- Dev console: [`kongtong9527/lingshu-devconsole`](https://github.com/kongtong9527/lingshu-devconsole)
