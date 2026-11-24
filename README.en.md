# Lingshu · iOS Installation Packages

[简体中文](README.md) · [English](README.en.md)

[![Platform](https://img.shields.io/badge/Platform-iOS%2017%2B-lightgrey.svg)](#installation)
[![Latest release](https://img.shields.io/github/v/release/kongtong9527/Lingshu-releases?display_name=tag&sort=semver)](https://github.com/kongtong9527/Lingshu-releases/releases/latest)

This repository is the **installation package page** for Lingshu on iOS. It hosts only the IPA asset,
this documentation, and UI screenshots — **no source code**.

<p align="center">
  <img src="screenshots/01-home.png" width="200" alt="Home">
  <img src="screenshots/02-discover.png" width="200" alt="Discover">
  <img src="screenshots/03-detail.png" width="200" alt="Detail">
  <img src="screenshots/04-preferences.png" width="200" alt="Settings">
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

Each Release asset is named `Lingshu-<version>.ipa` with tag `v<version>`. The SHA256 is listed in the
corresponding release notes.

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

- **IPA only**: the git tree contains only `README.md`, `README.en.md`, and the UI screenshots under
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
