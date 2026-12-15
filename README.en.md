<div align="center">

<img src="screenshots/01-overview.jpg" alt="Lingshu for iOS Overview" width="100%">

# Lingshu · iOS Releases

**A native, fluid, extensible plugin-driven iOS client — Comics · Videos · Articles in one app**

[简体中文](README.md) · [English](README.en.md)

[![Platform](https://img.shields.io/badge/Platform-iOS%2017%2B-111216?style=flat-square&logo=apple&logoColor=F59E0B)](#installation--plugins)
[![Latest release](https://img.shields.io/github/v/release/kongtong9527/Lingshu-releases?display_name=tag&sort=semver&style=flat-square&color=F59E0B&labelColor=111216)](https://github.com/kongtong9527/Lingshu-releases/releases/latest)
[![Free](https://img.shields.io/badge/Price-Free%20Forever-2b2d31?style=flat-square)](#installation--plugins)
[![Distribution](https://img.shields.io/badge/IPA-Unsigned%20Sideload-2b2d31?style=flat-square)](#installation--plugins)
[![Telegram](https://img.shields.io/badge/Telegram-Official%20Group-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/+bOS52PuDLp01OWY1)

[Latest Release](https://github.com/kongtong9527/Lingshu-releases/releases/latest) · [Highlights](#highlights) · [Installation](#installation--plugins) · [Community](#community) · [Conventions](#repository-conventions) · [Related Repos](#related-repositories)

</div>

---

Tired of juggling multiple apps? **Lingshu** is a native iOS plugin-driven content client crafted with SwiftUI and UIKit for comics, videos, and articles in one place. **Free forever**, with zero bundled plugins — add trusted repositories or build new plugins directly on your phone with built-in AI.

This repository is the **installation package page** for Lingshu on iOS. It hosts only IPA assets, documentation, showcase visuals, and the update feed (`feed.json`) — **no source code**.

> [!IMPORTANT]
> - **Unsigned IPA only**: re-sign it with AltStore / Sideloadly / ESign using your own Apple ID before installing.
> - **Zero bundled plugins**: on first launch, go to **Plugins** → **Repository** (top right) → **Add Official Example Repository**, add your own trusted repository, or create plugins with built-in AI.
> - **Disclaimer**: for technical study only. This project does not provide, host, review, or endorse any plugin or any site a plugin reads; users are responsible for their own use.
> - **Distribution boundary**: no OTA, TestFlight, enterprise signing, auto-update, or installation support.

> [!NOTE]
> All showcase visuals use demonstration data for interface illustration only. The public build ships with zero bundled plugins.

---

## At a Glance

| Feature | Summary |
| --- | --- |
| **Real-Time & Offline AI Translation** | Mix-and-match Detection / OCR / Translation pipeline with Core ML + MLX offline models & cloud multimodal LLMs; seamless vertical comic typesetting plus full-page list/detail translation |
| **Card DSL Native Layout** | Declarative photo grids, 2-column waterfalls, social feeds, and quick-action bars rendered natively at 60fps via UIKit |
| **Parallel Cross-Plugin Global Search** | iOS 26 floating search bar querying all installed plugins concurrently with per-source grouping, filtering, and 4 instant view modes |
| **Custom Home & Native Media** | Switchable home profiles + 16 module styles + Liquid Glass finish; continuous comic chapters with descrambling and HLS playback caching |
| **In-App AI Plugin Builder** | Paste a URL on iPhone to sniff, code `.plugin.js`, sandbox-test, and install in one tap — paired with open-source runtime & Web DevConsole |
| **Full Ownership of Your Data** | Activity timeline, watch heatmap, multi-folder favorites, `.lsbk` AES-256-GCM backups with transactional rollback, and scheduled multi-version WebDAV sync |

---

## Highlights

### 1. Real-Time Comic Translation + On-Device Offline Models

- **3-Stage Mix-and-Match Pipeline**: independently configure Detection, OCR, and Translation using Apple native engines, **Core ML + MLX on-device offline models** (`ComicTextDetector`, `hayai-ocr`, `Manga-OCR`, `PaddleOCR-VL`, `Hy-MT2`, `TranslateGemma`, downloaded on demand with zero API cost and no uploads), or cloud multimodal models (API keys stay strictly in Keychain).
- **Seamless Typesetting**: vertical-to-vertical layout, automatic paper/ink color sampling, smart filtering of SFX and watermarks, and one-tap original/translated toggle.
- **Full-Page List & Detail Translation**: translate entire list and detail pages on the fly with on-device Apple Translation or cloud LLMs, switching cleanly between original and translated text.

<img src="screenshots/02-comic-translate.jpg" alt="Real-Time AI Comic Translation" width="100%">

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/07-offline-translate.jpg" alt="On-Device Offline AI Translation Pipeline" width="100%"><br>
      <sub>On-Device Model Library · 3-Stage Mix-and-Match Pipeline</sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/06-list-translate.jpg" alt="Full-Page List AI Translation" width="100%"><br>
      <sub>Full-Page List & Detail Translation · Instant Toggle</sub>
    </td>
  </tr>
</table>

---

### 2. Card DSL Native Layout — Every Source Looks Its Best

Plugins compose multi-image grids, two-column waterfalls, community feeds, author headers, and inline action bars (follow, like) declaratively via Card DSL, rendered smoothly at **60fps with native UIKit** for both poster walls and editorial/social streams.

<img src="screenshots/05-card-dsl.jpg" alt="Card DSL Native Layout" width="100%">

---

### 3. Parallel Cross-Plugin Global Search

Built for the **iOS 26 native floating search bar**, querying all installed plugins in parallel and grouping results by source in real time. Filter by source and switch between **4 result layouts** (Poster Row / Poster Wall / Full-Width List / Spotlight Banner) without reloading — your search state stays intact when navigating back.

<img src="screenshots/08-global-search.jpg" alt="Cross-Plugin Global Search" width="100%">

---

### 4. Custom Home + Polished Native Reader & Player

- **Custom Home Profiles**: create and switch between multiple home layouts with **16 native module styles**, adaptive-color hero carousels, and drag-to-reorder feeds combining charts, updates, and continue-watching across plugins.
- **SwiftUI & Liquid Glass Craft**: fluid transitions and tactile native iOS polish throughout.
- **Comic Reader**: seamless cross-chapter continuous scroll, progressive reveal, automatic decoding of encrypted/scrambled images, pinch zoom, and chapter progress capsule.
- **Video Player**: HLS stream-while-caching, multi-quality switching, seek thumbnails, auto-next episodes, speed control, and resume playback.

<img src="screenshots/04-custom-home.jpg" alt="Custom Home" width="100%">

---

### 5. In-App AI Plugin Builder — Extend Any Site From Your Phone

- **Zero Desktop Setup**: connect an AI model (OpenAI / Claude / Gemini native protocols), share a URL, and let Lingshu inspect requests, write `.plugin.js`, run sandbox self-tests, preview in isolation, and install in one tap.
- **Open-Source Tooling**: backed by the open-source runtime [`lingshu-runtime`](https://github.com/kongtong9527/lingshu-runtime) and visual Web DevConsole [`lingshu-devconsole`](https://github.com/kongtong9527/lingshu-devconsole).

<img src="screenshots/03-ai-plugin-dev.jpg" alt="In-App AI Plugin Builder" width="100%">

---

### 6. Your Data Stays in Your Hands

- **Data Center**: watch heatmap, activity timeline, and multi-folder favorites analytics with batch management — reflecting real local counts and activity only.
- **Encrypted Backup & Sync**: `.lsbk` encrypted archives (AES-256-GCM) supporting merge/overwrite modes, pre-validated transactional rollback, and per-category toggles across 8 scopes (plugin login state excluded by default), plus **scheduled multi-version WebDAV sync**.

---

## Installation & Plugins

### 1. Download the Latest IPA

Download `Lingshu-<version>.ipa` (tag `v<version>`) from [**GitHub Releases (Latest)**](https://github.com/kongtong9527/Lingshu-releases/releases/latest). Release notes cover only that version's changes; the asset SHA256 is available in the `digest` field via the GitHub API.

### 2. Sideload & Re-sign (iOS 17.0+)

1. Import the `.ipa` into a sideloading tool and re-sign it with your Apple ID:
   - [AltStore](https://altstore.io/)
   - [Sideloadly](https://sideloadly.io/)
   - ESign, etc. (verify provenance yourself)
2. Free Apple ID signatures last **7 days**; paid developer accounts last **1 year**. Re-sign after expiry.
3. After installing, trust your developer certificate in **Settings → General → VPN & Device Management**.

> [!NOTE]
> An unsigned IPA cannot be installed by tapping it in the Files app; it must be re-signed through a sideloading tool first.

### 3. Add a Plugin Repository or Build Your Own

The public build ships with zero plugins. On first launch:

1. Open the **Plugins** tab.
2. Tap **Repository** (top right) → **Add Official Example Repository** (clean examples from [`lingshu-plugins`](https://github.com/kongtong9527/lingshu-plugins)), or add any third-party repository you trust.
3. Or open **AI Plugin Dev** directly in the app and provide a URL to generate and install your own plugin.

> [!CAUTION]
> Adding a repository extends your trust boundary — only add sources you trust. Plugins run inside the app's JavaScriptCore sandbox, but **the sandbox is not a security boundary** and cannot contain malicious code.

---

## Community

Lingshu is free forever. Join the official community for feedback, plugin development discussions, and feature requests:

- **Official Telegram Group**: [Join the Telegram Group](https://t.me/+bOS52PuDLp01OWY1)

---

## Repository Conventions

- **IPA only**: the git tree contains only `README.md`, `README.en.md`, `feed.json`, and images under `screenshots/`. Binary assets live exclusively on GitHub Releases; source code is not public.
- **Unsigned & neutral bundle ID**: fixed to `com.lingshu.ios`, with no real team ID, provisioning profile, or device UDID.
- **Zero bundled plugins**: no `.plugin.js` files ship inside the public package.
- **Showcase visuals**: demonstration data only, with no bundled third-party site assets.
- **Versioning**: matches the app's `MARKETING_VERSION`, with tag `v<version>` and asset `Lingshu-<version>.ipa`.

## Related Repositories

| Repository | Purpose |
| --- | --- |
| [`kongtong9527/lingshu-plugins`](https://github.com/kongtong9527/lingshu-plugins) | Official example plugin repository |
| [`kongtong9527/lingshu-runtime`](https://github.com/kongtong9527/lingshu-runtime) | Node.js plugin sandbox runtime & CLI |
| [`kongtong9527/lingshu-devconsole`](https://github.com/kongtong9527/lingshu-devconsole) | Visual web debugging console for plugins |
