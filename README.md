<div align="center">

<img src="screenshots/00-banner.jpeg" alt="灵枢 Lingshu for iOS" width="100%">

# 灵枢 · Lingshu for iOS

**插件驱动的全能内容阅读器 — 漫画 · 视频 · 资讯 · AI 开发插件 · 图文翻译**

[简体中文](README.md) · [English](README.en.md)

[![Platform](https://img.shields.io/badge/Platform-iOS%2017%2B-111216?style=flat-square&logo=apple&logoColor=FFD400)](#安装与添加插件)
[![Latest release](https://img.shields.io/github/v/release/kongtong9527/Lingshu-releases?display_name=tag&sort=semver&style=flat-square&color=FFD400&labelColor=111216)](https://github.com/kongtong9527/Lingshu-releases/releases/latest)
[![Distribution](https://img.shields.io/badge/IPA-未签名自签-2b2d31?style=flat-square)](#安装与添加插件)
[![Plugins](https://img.shields.io/badge/内置插件-0%20个-2b2d31?style=flat-square)](#添加插件仓库)

[下载最新版](https://github.com/kongtong9527/Lingshu-releases/releases/latest) · [安装指南](#安装与添加插件) · [核心功能](#核心功能) · [本仓约定](#本仓约定) · [相关项目](#相关项目)

</div>

---

本仓是灵枢 iOS 的**安装包发布页**：仅存放 IPA 资产、使用说明、界面截图与更新元数据（`feed.json`），**不包含任何源码**。

> [!IMPORTANT]
> - **本仓仅提供未签名 IPA**：需使用 AltStore / Sideloadly / ESign 等工具，以你自己的 Apple ID 重签后安装。
> - **零内置插件**：首次打开后，在「插件」tab → 右上角「仓库」→「添加官方示例仓库」，或手动添加你信任的插件仓库。
> - **免责声明**：仅供技术学习；本项目不提供、不托管、不审核、不背书任何插件及插件访问的站点，使用者自行承担相应责任。
> - **分发边界**：不提供 OTA、TestFlight、企业签名、自动更新或任何安装支持。

> [!NOTE]
> 所有界面截图均使用**虚构演示数据**，仅作界面展示；公开包本身不内置任何插件，安装后请按下方步骤自行添加。

---

## 快速概览

| 核心能力 | 说明 |
| --- | --- |
| **自定义聚合首页** | 跨插件自由编排，内置 16 种模块样式与多套方案切换 |
| **插件生态与全局搜索** | `.plugin.js` 沙箱运行，多仓库管理，跨已装插件全局检索 |
| **漫画阅读 & 视频播放** | 连续章节流、章内分页预取；HLS / MP4 播放缓存、选集与倍速 |
| **AI 开发插件** | App 内通过 AI 对话编写与调试 `.plugin.js`，支持自定义模型与思考强度 |
| **漫画图文 & 文本翻译** | 本地模型 / 云端引擎三段管线覆盖漫画对白，详情与阅读页即时切译 |
| **数据统计与加密备份** | 收藏、历史、热力图汇总；`.lsbk` AES-256-GCM 加密备份与 WebDAV 同步 |

---

## 安装与添加插件

### 1. 下载最新 IPA

前往 [**GitHub Releases（最新版本）**](https://github.com/kongtong9527/Lingshu-releases/releases/latest) 下载 `Lingshu-<版本>.ipa`（tag 为 `v<版本>`）。Release 说明仅列该版本变更；文件 SHA256 可在 GitHub API 对应资产的 `digest` 字段中查看。

### 2. 自签安装（iOS 17.0+）

1. 将下载的 `.ipa` 导入任意自签工具重签安装：
   - [AltStore](https://altstore.io/)
   - [Sideloadly](https://sideloadly.io/)
   - ESign 等（请自行甄别工具来源）
2. 免费 Apple ID 签名有效期为 **7 天**，付费开发者账号为 **1 年**，到期需重新签名。
3. 首次安装后，在 iOS「设置 → 通用 → VPN 与设备管理」中信任你的开发者证书。

> [!NOTE]
> 未签名 IPA 不能在系统「文件」App 中直接点击安装，必须经自签工具重签。

### 3. 添加插件仓库

公开包不携带任何内容源，首次启动后：

1. 切换到「插件」tab；
2. 点击右上角「仓库」→「添加官方示例仓库」（对应 [`lingshu-plugins`](https://github.com/kongtong9527/lingshu-plugins) 干净示例）；
3. 或手动添加你信任的第三方插件仓库。

> [!CAUTION]
> 添加仓库即扩展信任边界，请仅添加可信来源。插件运行在 App 的 JavaScriptCore 沙箱内，但**沙箱不是安全边界**，无法隔离恶意代码。

---

## 核心功能

### 聚合首页与插件生态

- **自定义首页**：首页是跨插件聚合页而非固定信息流；支持多套首页方案随时切换（重按「首页」tab 打开配置菜单）；顶部轮播 + 自由编排模块流，内置横向海报栏、双排海报墙、列表预览、焦点推荐、人物、继续观看、排行榜等 16 种样式；模块可对接插件列表 / 探索分区 / 搜索词或本机观看历史，改动即时保存。
- **插件页与全局搜索**：所有站点能力均来自 `.plugin.js`，在 JavaScriptCore 沙箱内仅通过受控 `$lib` 访问网络、存储与解密能力；内置独立「插件管理」页（多仓库编辑、批量安装/卸载、更新提示、仓库缓存），应用内验证页与网站原页支持一键清除当前站点 Cookie 并同步宿主 CookieJar；原生全局搜索 tab 支持跨插件检索，筛选面板支持顶栏搜索、拼音匹配与多选统一提交。

<table>
  <tr>
    <td align="center"><img src="screenshots/01-home.png" width="260" alt="自定义首页"><br><sub>自定义首页</sub></td>
    <td align="center"><img src="screenshots/02-plugins.png" width="260" alt="插件页与内容源"><br><sub>插件页与内容源</sub></td>
  </tr>
</table>

### 详情、漫画阅读与视频播放

- **详情页**：统一渲染文章、视频、章节、剧集、推荐、标签等混合内容块；视频详情提供醒目播放入口、清晰度与选集；文章详情支持长按选中、文本翻译、收藏与分享；收藏、进度与历史均在本机持久化。
- **漫画阅读器**：连续章节流，读至章末自动衔接下一章，支持章内分页加载与前后向预取；提供双指缩放、进度滑块、页码与章节进度胶囊；阅读页内置图片翻译开关，可将对白即时替换为译文。
- **视频播放器**：支持 HLS 与 MP4，内置播放缓存、清晰度切换、选集、倍速、锁屏与进度恢复；暂停、退出、切集自动记录位置并汇总至数据页。

<table>
  <tr>
    <td align="center"><img src="screenshots/04-detail.png" width="240" alt="详情页"><br><sub>详情页</sub></td>
    <td align="center"><img src="screenshots/05-reader.png" width="240" alt="漫画阅读器"><br><sub>漫画阅读器</sub></td>
    <td align="center"><img src="screenshots/06-player.png" width="240" alt="视频播放器"><br><sub>视频播放器</sub></td>
  </tr>
</table>

### AI 开发插件与翻译

- **AI 开发插件**：在 App 内通过 AI 对话辅助编写与调试 `.plugin.js`，支持 Markdown 渲染、流式输出、思考块折叠与草稿代码横滑预览；支持自定义 AI 提供商与 `/models` 能力拉取，按需切换模型与思考强度档位，并提供会话历史与批量管理。
- **漫画图文翻译 & 文本翻译**：
  - **图片翻译**：在漫画阅读页内识别对白并覆盖译文，检测 / 识别 / 翻译三段管线可分别选择本地模型或云端引擎。
  - **文本翻译**：详情页与阅读器内可一键切换原文 / 译文，按插件独立控制开关。
  - 云端翻译统一复用 AI 提供商配置，API Key 仅存于系统 Keychain，译文按原文缓存并在模型或提示词变更时自动失效。

<table>
  <tr>
    <td align="center"><img src="screenshots/11-ai-dev.png" width="260" alt="AI 开发插件"><br><sub>AI 开发插件</sub></td>
    <td align="center"><img src="screenshots/08-translation.png" width="260" alt="翻译设置"><br><sub>翻译设置</sub></td>
  </tr>
</table>

### 数据统计、加密备份与设置

- **数据、历史与收藏**：「数据」tab 汇总全部收藏与历史，展示今日 / 本周 / 本月记录数、集章数、活跃时间轴、观看热力图、本月 TOP3 与类型分布；收藏支持文件夹管理、移动、已读标记与批量编辑，历史按内容聚合剧集 / 章节进度；统计仅反映真实记录数与活跃度，不虚构观看时长。
- **备份与同步**：采用 `.lsbk` 加密容器（AES-256-GCM），支持导出至「文件」或系统分享，大文件异步导入导出并展示解析与恢复进度；8 类白名单范围（首页配置、插件仓库、已安装插件、收藏、观看历史、设置、AI 插件开发数据及子项、插件登录态）逐项开关；支持 WebDAV 手动同步、多份轮转与恢复前预校验回滚，插件登录态默认不备份。
- **设置**：外观与显示、阅读、播放、翻译、网络与安全、缓存与存储集中管理；支持跟随系统 / 浅色 / 深色外观、图片出现动效切换（含低采样渐清）与按需清理缓存。

<table>
  <tr>
    <td align="center"><img src="screenshots/03-data.png" width="200" alt="数据页"><br><sub>数据页</sub></td>
    <td align="center"><img src="screenshots/10-favorites.png" width="200" alt="收藏页"><br><sub>收藏页</sub></td>
    <td align="center"><img src="screenshots/09-backup.png" width="200" alt="备份与同步"><br><sub>备份与同步</sub></td>
    <td align="center"><img src="screenshots/07-settings.png" width="200" alt="设置"><br><sub>设置</sub></td>
  </tr>
</table>

---

## 本仓约定

- **只发布 IPA**：git 树仅包含 `README.md`、`README.en.md`、`feed.json` 与 `screenshots/` 下的图片；各版本二进制全部位于 GitHub Releases 的 `.ipa` 资产中，源码不公开。
- **未签名与中性标识**：包标识固定为 `com.lingshu.ios`，不含真实团队 ID、描述文件或设备 UDID。
- **零内置插件**：公开包不携带任何 `.plugin.js`，由使用者按需自行添加。
- **演示截图**：仅使用虚构演示数据与本地生成素材，不含真实站点内容或第三方版权素材。
- **版本命名**：与 App 的 `MARKETING_VERSION` 一致，tag 为 `v<版本>`，资产为 `Lingshu-<版本>.ipa`。

## 相关项目

| 仓库 | 用途 |
| --- | --- |
| [`kongtong9527/lingshu-plugins`](https://github.com/kongtong9527/lingshu-plugins) | 官方示例插件仓库 |
| [`kongtong9527/lingshu-runtime`](https://github.com/kongtong9527/lingshu-runtime) | Node.js 插件沙箱运行时与 CLI |
| [`kongtong9527/lingshu-devconsole`](https://github.com/kongtong9527/lingshu-devconsole) | 插件可视化 Web 调试台 |
