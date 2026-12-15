<div align="center">

<img src="screenshots/01-overview.jpg" alt="灵枢 Lingshu for iOS 总览" width="100%">

# 灵枢 · Lingshu for iOS

**原生丝滑、高颜值、可自由扩展的 iOS 插件化内容客户端 — 一站看漫画、追视频、刷图文**

[简体中文](README.md) · [English](README.en.md)

[![Platform](https://img.shields.io/badge/Platform-iOS%2017%2B-111216?style=flat-square&logo=apple&logoColor=F59E0B)](#安装与添加插件)
[![Latest release](https://img.shields.io/github/v/release/kongtong9527/Lingshu-releases?display_name=tag&sort=semver&style=flat-square&color=F59E0B&labelColor=111216)](https://github.com/kongtong9527/Lingshu-releases/releases/latest)
[![Free](https://img.shields.io/badge/价格-永久免费-2b2d31?style=flat-square)](#安装与添加插件)
[![Distribution](https://img.shields.io/badge/IPA-未签名自签-2b2d31?style=flat-square)](#安装与添加插件)
[![Telegram](https://img.shields.io/badge/Telegram-官方交流群-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/+bOS52PuDLp01OWY1)

[下载最新版](https://github.com/kongtong9527/Lingshu-releases/releases/latest) · [核心亮点](#核心亮点) · [安装与添加插件](#安装与添加插件) · [反馈与交流](#反馈与交流) · [本仓约定](#本仓约定) · [相关项目](#相关项目)

</div>

---

厌倦了在多个 App 间来回切换？**灵枢（Lingshu）** 是一款基于 SwiftUI 与 UIKit 深度打磨的原生 iOS 插件化内容客户端，让你在一个应用里看漫画、追视频、刷图文。**永久免费**，零内置插件，支持自行添加插件仓库或直接在手机内用 AI 编写插件。

本仓是灵枢 iOS 的**安装包发布页**：仅存放 IPA 资产、使用说明、宣传图与更新元数据（`feed.json`），**不包含任何源码**。

> [!IMPORTANT]
> - **仅提供未签名 IPA**：需使用 AltStore / Sideloadly / ESign 等工具，以你自己的 Apple ID 重签后安装。
> - **零内置插件**：首次打开后，可在「插件」tab → 右上角「仓库」→「添加官方示例仓库」，手动添加可信仓库，或直接使用内置 AI 编写插件。
> - **免责声明**：仅供技术学习；本项目不提供、不托管、不审核、不背书任何插件及插件访问的站点，使用者自行承担相应责任。
> - **分发边界**：不提供 OTA、TestFlight、企业签名、自动更新或任何安装支持。

> [!NOTE]
> 所有宣传图均采用演示数据，仅作界面与功能展示；公开安装包不内置任何插件。

---

## 一览

| 核心特性 | 亮点 |
| --- | --- |
| **AI 漫画与整页实时翻译** | 检测 / OCR / 翻译三段混搭管线，支持 Core ML + MLX 端侧离线模型与云端多模态模型，竖排无痕嵌字，列表与详情整页秒译 |
| **卡片 DSL 原生排版** | 声明式组合多图宫格、双列瀑布流、社区动态与快捷操作栏，UIKit 60fps 原生渲染，一源一貌 |
| **跨插件并行全局搜索** | 适配 iOS 26 原生悬浮搜索栏，并发检索全部已装插件，按源分组与 4 种结果视图无刷新切换 |
| **自定义首页与原生视听** | 多套首页方案 + 16 种模块样式 + 液态玻璃质感；漫画跨章连读解码，视频 HLS 边播边缓存 |
| **手机端内置 AI 写插件** | 发个网址自动抓包分析、写脚本、沙箱自测并一键安装，配套开源运行时与 Web 调试台 |
| **数据统计与加密备份** | 观看热力图、活跃时间轴、多文件夹收藏；`.lsbk` AES-256-GCM 加密备份与 WebDAV 多版本定时同步 |

---

## 核心亮点

### 1. AI 漫画实时翻译 + 端侧离线模型，生肉直接啃

- **三段引擎自由混搭**：内置「区域检测 / 文字识别（OCR）/ 翻译」三段独立管线，支持 Apple 原生、**Core ML + MLX 端侧离线模型**（`ComicTextDetector`、`hayai-ocr`、`Manga-OCR`、`PaddleOCR-VL`、`Hy-MT2`、`TranslateGemma` 等按需下载，零 API 费用免上传），也可接入云端多模态模型（API Key 仅存于系统 Keychain）。
- **无痕嵌字体验**：竖排原文竖排译、自动取样纸色与字色无痕嵌字、智能过滤拟声词与水印，阅读页一键秒切原文 / 译文。
- **整页实时翻译**：列表页与详情页同样支持整页实时翻译（端侧 Apple 翻译 / 云端大模型），外语源站秒变中文浏览，原文译文无损切换。

<img src="screenshots/02-comic-translate.jpg" alt="漫画 AI 实时翻译" width="100%">

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/07-offline-translate.jpg" alt="端侧离线 AI 翻译与三段管线" width="100%"><br>
      <sub>端侧离线模型库 · 三段引擎自由混搭</sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/06-list-translate.jpg" alt="列表整页 AI 翻译" width="100%"><br>
      <sub>列表与详情整页实时翻译 · 原文译文一键切换</sub>
    </td>
  </tr>
</table>

---

### 2. 卡片 DSL 原生排版，一源一貌不千篇一律

插件可通过声明式卡片 DSL 自由组合多图宫格、双列瀑布流、社区动态流、作者头像与快捷操作栏（关注、点赞直调），由原生 **UIKit 60fps** 流畅渲染，同时兼顾影视海报墙与社区图文流。

<img src="screenshots/05-card-dsl.jpg" alt="卡片 DSL 原生排版" width="100%">

---

### 3. 跨插件并行全局搜索，一次输入全站直达

适配 **iOS 26 原生悬浮搜索栏**，并发检索所有已装插件并按源分组实时呈现；支持按源筛选与 **4 种结果视图**（海报栏 / 海报墙 / 全宽列表 / 焦点横幅）无刷新切换，切页返回仍完整保留搜索现场。

<img src="screenshots/08-global-search.jpg" alt="跨插件并行全局搜索" width="100%">

---

### 4. 自定义首页 + 原生视听打磨

- **多方案自定义首页**：支持多套首页方案随时切换与 **16 种原生模块样式**，主题取色轮播、自由拖拽排序，自由聚合各插件热榜、更新与在看进度。
- **液态玻璃原生质感**：基于 SwiftUI 与液态玻璃质感深度打磨。
- **漫画阅读器**：跨章连续滚动、章内分页与前后预取、渐进显示、加密/打乱图自动解码、双指缩放与进度胶囊。
- **视频播放器**：HLS 边播边缓存、多档清晰度、进度缩略图、选集连播、倍速与断点续播。

<img src="screenshots/04-custom-home.jpg" alt="自定义首页" width="100%">

---

### 5. 手机端内置 AI 写插件，零门槛扩展新站点

- **手机端闭环开发**：无需电脑配置环境，接入 AI 模型（支持 OpenAI / Claude / Gemini 原生协议），发个网址即可自动抓包分析页面、编写 `.plugin.js` 脚本、沙箱自测、隔离试运行并一键安装生效。
- **桌面开发者工具链**：同时配套开源运行时 [`lingshu-runtime`](https://github.com/kongtong9527/lingshu-runtime) 与可视化 Web 调试台 [`lingshu-devconsole`](https://github.com/kongtong9527/lingshu-devconsole)。

<img src="screenshots/03-ai-plugin-dev.jpg" alt="手机端内置 AI 写插件" width="100%">

---

### 6. 数据完全掌握在自己手里

- **数据中心**：提供观看热力图、活跃时间轴、多文件夹收藏统计与批量编辑；所有统计均基于本机真实记录数与活跃度，不虚构观看时长。
- **加密备份与多版本同步**：采用 `.lsbk` 加密容器（AES-256-GCM），支持合并 / 覆盖模式与恢复前预校验事务回滚，8 类数据范围逐项开关（插件登录态默认不备份）；支持 **WebDAV 多版本定时同步**，换机与容灾无忧。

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

### 3. 添加插件仓库或自建插件

公开包不携带任何内容源，首次启动后：

1. 切换到「插件」tab；
2. 点击右上角「仓库」→「添加官方示例仓库」（对应 [`lingshu-plugins`](https://github.com/kongtong9527/lingshu-plugins) 干净示例），或手动添加你信任的第三方插件仓库；
3. 也可直接进入「AI 开发插件」，发个网址让 AI 帮你编写并安装专属插件。

> [!CAUTION]
> 添加仓库即扩展信任边界，请仅添加可信来源。插件运行在 App 的 JavaScriptCore 沙箱内，但**沙箱不是安全边界**，无法隔离恶意代码。

---

## 反馈与交流

灵枢永久免费，欢迎加入官方社群反馈问题、分享插件开发经验或提出功能建议：

- **Telegram 官方群**：[点击加入交流群](https://t.me/+bOS52PuDLp01OWY1)

---

## 本仓约定

- **只发布 IPA**：git 树仅包含 `README.md`、`README.en.md`、`feed.json` 与 `screenshots/` 下的图片；各版本二进制全部位于 GitHub Releases 的 `.ipa` 资产中，源码不公开。
- **未签名与中性标识**：包标识固定为 `com.lingshu.ios`，不含真实团队 ID、描述文件或设备 UDID。
- **零内置插件**：公开包不携带任何 `.plugin.js`，由使用者按需自行添加或编写。
- **演示素材**：宣传图仅作界面与功能展示，不含真实站点捆绑资源。
- **版本命名**：与 App 的 `MARKETING_VERSION` 一致，tag 为 `v<版本>`，资产为 `Lingshu-<版本>.ipa`。

## 相关项目

| 仓库 | 用途 |
| --- | --- |
| [`kongtong9527/lingshu-plugins`](https://github.com/kongtong9527/lingshu-plugins) | 官方示例插件仓库 |
| [`kongtong9527/lingshu-runtime`](https://github.com/kongtong9527/lingshu-runtime) | Node.js 插件沙箱运行时与 CLI |
| [`kongtong9527/lingshu-devconsole`](https://github.com/kongtong9527/lingshu-devconsole) | 插件可视化 Web 调试台 |
