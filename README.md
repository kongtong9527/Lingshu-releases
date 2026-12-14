# 灵枢 · Lingshu 安装包

[简体中文](README.md) · [English](README.en.md)

[![Platform](https://img.shields.io/badge/Platform-iOS%2017%2B-lightgrey.svg)](#安装)
[![Latest release](https://img.shields.io/github/v/release/kongtong9527/Lingshu-releases?display_name=tag&sort=semver)](https://github.com/kongtong9527/Lingshu-releases/releases/latest)

本仓是灵枢 iOS 的**安装包发布页**：只存放 IPA 资产、说明与界面截图，**不包含任何源码**。

<p align="center">
  <img src="screenshots/01-home.png" width="200" alt="首页">
  <img src="screenshots/04-detail.png" width="200" alt="详情页">
  <img src="screenshots/05-reader.png" width="200" alt="漫画阅读器">
  <img src="screenshots/06-player.png" width="200" alt="视频播放器">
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

每个 Release 的资产命名：`Lingshu-<版本>.ipa`，tag 为 `v<版本>`。Release 说明只列该版本的更新内容，
安装步骤见下方；SHA256 见 Release 资产的 `digest` 字段（GitHub API）。

## 功能

### 自定义首页

首页是跨插件的聚合页，不是固定的信息流：

- 支持多套首页配置，随时切换；重按「首页」tab 可打开配置菜单。
- 顶部轮播 + 可自由编排的模块流，内置横向海报栏、双排海报墙、列表预览、焦点推荐、人物、继续观看、排行榜等 16 种模块样式。
- 模块可来自插件声明的列表 / 探索分区 / 搜索词，也可以聚合本机的观看历史；布局改动即时保存。

<p align="center"><img src="screenshots/01-home.png" width="260" alt="自定义首页"></p>

### 插件页与内容源

灵枢不内置内容源，所有站点能力都来自 `.plugin.js`：

- 在「插件」tab 添加插件仓库，即可获得列表、分类、标签索引与搜索入口；内置独立「插件管理」页，支持多仓库编辑、批量安装/卸载、更新提示与仓库缓存。
- 插件在 JavaScriptCore 沙箱内运行，只通过受控的 `$lib` 接口访问网络、存储与解密能力；应用内验证页与网站原页支持一键清除当前站点 Cookie 并同步宿主 CookieJar。
- 全局搜索 tab 可以跨已装插件检索标题与关键词；筛选面板支持顶栏搜索、拼音匹配过滤与多选统一提交。

<p align="center"><img src="screenshots/02-plugins.png" width="260" alt="插件页"></p>

### 详情页

- 统一渲染文章、视频、章节、剧集、推荐、标签等混合内容块。
- 视频详情提供醒目的播放按钮、清晰度与剧集入口；文章详情支持长按选中、文本翻译、收藏与分享。
- 收藏、观看进度与历史记录都在本机持久化，重新进入可继续。

<p align="center"><img src="screenshots/04-detail.png" width="260" alt="详情页"></p>

### 漫画阅读器

- 连续章节流：读到章末自动衔接下一章，支持章内分页加载与前后向预取。
- 双指缩放、进度滑块、页码与章节进度胶囊；阅读进度按章按页记录。
- 阅读页内置图片翻译开关，可把对白即时替换为译文。

<p align="center"><img src="screenshots/05-reader.png" width="260" alt="漫画阅读器"></p>

### 视频播放器

- 支持 HLS 与 MP4，内置播放缓存、清晰度切换、选集、倍速、锁屏与进度恢复。
- 暂停、退出、切集都会保存播放位置；观看历史与分集进度自动汇总到数据页。

<p align="center"><img src="screenshots/06-player.png" width="260" alt="视频播放器"></p>

### AI 开发插件

- 应用内通过 AI 对话辅助编写与调试 `.plugin.js` 插件，支持 Markdown 渲染、流式输出、思考块折叠与草稿代码横滑预览。
- 支持自定义 AI 提供商与 `/models` 能力拉取，可按需切换模型与思考强度档位；支持会话历史记录与批量管理。

<p align="center"><img src="screenshots/11-ai-dev.png" width="260" alt="AI 开发插件"></p>

### 翻译

- **图片翻译**：在漫画阅读页内识别对白并覆盖译文，检测 / 识别 / 翻译三段管线可分别选择本地模型或云端引擎。
- **文本翻译**：详情页与阅读器内可切换原文 / 译文，按插件独立开关。
- 云端翻译统一接入 AI 提供商，支持按需选择模型与思考强度；API Key 只保存在系统 Keychain，译文按原文缓存，修改模型或提示词会自动失效。

<p align="center"><img src="screenshots/08-translation.png" width="260" alt="翻译设置"></p>

### 数据、历史与收藏

- 「数据」tab 汇总全部收藏与历史：今天 / 本周 / 本月的记录数、集章数、活跃时间轴、历史观看热力图、本月 TOP3 与类型分布。
- 收藏与历史是数据页的两个入口；收藏支持文件夹管理、移动、已读标记与批量编辑模式，历史按内容聚合剧集 / 章节进度。
- 可选模块可以按需隐藏，统计只报记录数与活跃度，不虚构观看时长。

<p align="center">
  <img src="screenshots/03-data.png" width="260" alt="数据页">
  <img src="screenshots/10-favorites.png" width="260" alt="收藏页">
</p>

### 备份与同步

- 备份文件为 `.lsbk` 加密容器（AES-256-GCM），可导出到「文件」或通过系统分享面板发送；大备份文件支持异步导入导出并展示解析与恢复进度。
- 备份范围按八类白名单逐项开关：首页配置、插件仓库、已安装插件、收藏、观看历史、设置页设置、AI 插件开发数据（可按子项细分范围以控制体积）、插件登录态。
- 支持 WebDAV 手动同步与多份轮转；恢复前会预校验并事务回滚，插件登录态默认不备份。

<p align="center"><img src="screenshots/09-backup.png" width="260" alt="备份与同步"></p>

### 设置

外观与显示、阅读、播放、翻译、网络与安全、缓存与存储集中在一处；支持跟随系统 / 浅色 / 深色外观、图片出现动效切换（含低采样渐清）与按需清理缓存。

<p align="center"><img src="screenshots/07-settings.png" width="260" alt="设置"></p>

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

- **只发布 IPA**：git 树里只有 `README.md`、`README.en.md`、`feed.json` 与 `screenshots/` 下的界面截图；每个版本的内容全部在 GitHub Releases 的 `.ipa` 资产里；源码不公开。
- **未签名**：包标识为中性的 `com.lingshu.ios`，不含真实团队 ID、描述文件或设备 UDID。
- **零内置插件**：公开包不携带任何 `.plugin.js`；插件由使用者自行添加。
- **截图**：只使用虚构演示数据与本地生成的抽象封面，不含真实站点内容或第三方素材。
- **版本号**：与 App 的 `MARKETING_VERSION` 一致；tag `v<版本>`，资产 `Lingshu-<版本>.ipa`。

## 相关

- 插件仓库：[`kongtong9527/lingshu-plugins`](https://github.com/kongtong9527/lingshu-plugins)
- 运行时：[`kongtong9527/lingshu-runtime`](https://github.com/kongtong9527/lingshu-runtime)
- 调试台：[`kongtong9527/lingshu-devconsole`](https://github.com/kongtong9527/lingshu-devconsole)
