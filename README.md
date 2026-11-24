# 灵枢 · Lingshu 安装包

[简体中文](README.md) · [English](README.en.md)

[![Platform](https://img.shields.io/badge/Platform-iOS%2017%2B-lightgrey.svg)](#安装)
[![Latest release](https://img.shields.io/github/v/release/kongtong9527/Lingshu-releases?display_name=tag&sort=semver)](https://github.com/kongtong9527/Lingshu-releases/releases/latest)

本仓是灵枢 iOS 的**安装包发布页**：只存放 IPA 资产、说明与界面截图，**不包含任何源码**。

<p align="center">
  <img src="screenshots/01-home.png" width="200" alt="首页">
  <img src="screenshots/02-discover.png" width="200" alt="发现页">
  <img src="screenshots/03-detail.png" width="200" alt="详情页">
  <img src="screenshots/04-preferences.png" width="200" alt="设置">
</p>

> [!IMPORTANT]
> - **本仓只有未签名 IPA**：需要你用 AltStore / Sideloadly / ESign 等工具，以自己的 Apple ID 重签后安装。
> - **不内置任何插件**：首次打开后，在「插件」tab → 右上角「仓库」→「添加官方示例仓库」，或手动添加你信任的插件仓库。
> - 仅供技术学习；本项目不提供、不托管、不审核、不背书插件与插件读取的站点，使用插件的人自行承担相应责任。
> - 不提供 OTA、TestFlight、企业签名、自动更新或任何安装支持。

> [!NOTE]
> 截图为**虚构演示数据**，仅用于展示界面；公开包本身不内置插件，安装后请按下方步骤自行添加。

## 下载

[**最新版本**](https://github.com/kongtong9527/Lingshu-releases/releases/latest)

每个 Release 的资产命名：`Lingshu-<版本>.ipa`，tag 为 `v<版本>`。SHA256 写在对应的 release notes 里。

## 安装

1. 下载最新的 `.ipa`。
2. 在 iPhone / iPad 上用自签工具导入并重签：
   - [AltStore](https://altstore.io/)
   - [Sideloadly](https://sideloadly.io/)
   - ESign 等（来源自行甄别）
3. 免费 Apple ID 的签名 7 天有效；付费开发者账号 1 年有效。到期后需重新签名。
4. 首次安装后，在 iOS「设置 → 通用 → VPN 与设备管理」信任你的开发者证书。
5. 系统要求：iOS 17.0 或更新。

> [!NOTE]
> 未签名包不能直接在「文件」App 里点开安装；必须经过自签工具。

## 插件

公开包不携带任何插件。添加方式：

1. 打开「插件」tab；
2. 右上角「仓库」→「添加官方示例仓库」（对应 [`lingshu-plugins`](https://github.com/kongtong9527/lingshu-plugins) 的干净示例）；
3. 或手动添加你信任的第三方插件仓库。

添加仓库 = 扩展信任边界，请只添加可信来源。插件在 App 的 JavaScriptCore 沙箱内运行，但**沙箱不是安全边界**，不能容纳恶意代码。

## 本仓约定

- **只发布 IPA**：git 树里只有 `README.md`、`README.en.md` 与 `screenshots/` 下的界面截图；每个版本的内容全部在 GitHub Releases 的 `.ipa` 资产里；源码不公开。
- **未签名**：包标识为中性的 `com.lingshu.ios`，不含真实团队 ID、描述文件或设备 UDID。
- **零内置插件**：公开包不携带任何 `.plugin.js`；插件由使用者自行添加。
- **截图**：只使用虚构演示数据与本地生成的抽象封面，不含真实站点内容或第三方素材。
- **版本号**：与 App 的 `MARKETING_VERSION` 一致；tag `v<版本>`，资产 `Lingshu-<版本>.ipa`。

## 相关

- 插件仓库：[`kongtong9527/lingshu-plugins`](https://github.com/kongtong9527/lingshu-plugins)
- 运行时：[`kongtong9527/lingshu-runtime`](https://github.com/kongtong9527/lingshu-runtime)
- 调试台：[`kongtong9527/lingshu-devconsole`](https://github.com/kongtong9527/lingshu-devconsole)
