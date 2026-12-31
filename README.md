<div align="center">

# Tominal

**为只有安卓手机、没有电脑的人打造的生产力终端。**

*A Material You Termux fork for phone-only developers — root terminal, built-in IDE, plugin system (.tomp) and beginner-friendly Git, all in Chinese MD3 design.*

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](app-src/LICENSE.md)
[![Preview](https://img.shields.io/badge/status-preview-orange.svg)](https://github.com/TomCash008/Tominal/releases)
[![Android](https://img.shields.io/badge/Android-arm64-green.svg)](https://github.com/TomCash008/Tominal/releases)

</div>

Tominal 是 [Termux](https://github.com/termux/termux-app) 的非官方 Fork。在保留完整终端能力的基础上，加入中文 Material 3 / Material You 界面、VS Code 风格代码编辑器、文件管理器、声明式插件系统和新手友好的 Git 面板，让一台手机也能当生产力设备用。

> **本软件由 Muse（Meta AI 个人智能体）辅助开发，Tom 负责产品设计与代码安全审查，无恶意行为。**

> ⚠️ **预览版说明**：当前为 v0.7.17 预览版，功能仍在快速迭代中，可能存在 Bug。建议先备份重要数据再安装；遇到问题欢迎通过应用内「反馈与支持」或 [GitHub Issues](https://github.com/TomCash008/Tominal/issues) 反馈。

## 截图

| 主终端 | 设置 |
|:---:|:---:|
| ![主终端](docs/screenshots/terminal.jpg) | ![设置](docs/screenshots/settings.jpg) |
| **IDE 编辑器** | **IDE + 悬浮终端** |
| ![IDE 编辑器](docs/screenshots/ide.jpg) | ![IDE + 悬浮终端](docs/screenshots/ide-terminal.jpg) |

## 功能

- **终端** — 完整 Termux 终端：Root 会话、分屏、多标签、符号栏、功能入口圆圈、双击返回防误退
- **代码编辑器** — VS Code 风格 IDE：语法高亮、逐字补全、实时诊断、命令搜索、大纲 / 问题面板、可最小化的悬浮集成终端
- **文件管理器** — 分类新开页面、排序 / 视图 / 隐藏文件、长按完整操作菜单、跨页粘贴、多选批量操作
- **Git 可视化面板** — 全中文大按钮（保存版本 / 上传到 GitHub / 下载更新 / 切换分支 / 查看差异），不懂 Git 也能用
- **插件系统** — `.tomp` 声明式插件包，权限分离（声明 → 确认 → 隔离 → 可撤销），无动态代码执行
- **包商店 / 字体商店** — 中文 GUI 安装常用包与编程字体
- **环境体检** — 一键检查运行环境与权限状态
- **反馈中心** — 问题报告 / 功能建议 / 一般反馈 / 快速反馈模板，自动填充版本与设备信息，一键复制到 GitHub 提交；不收集敏感标识，不自动上传日志
- **Material You** — 全应用 Monet 动态配色，深浅色自适应，中文界面

## 下载与安装

<div align="center">

### [⬇️ 下载 Tominal v0.7.17 预览版 APK](https://github.com/TomCash008/Tominal/releases/tag/v0.7.17-preview)

</div>

> ⚠️ **下载前必读**：包名目前仍为 `com.termux`，**不能与原版 Termux 共存**。如果你的手机里已经装了原版 Termux，直接安装 Tominal 会提示包冲突 / 签名不一致而安装失败。请先备份原版的 `~/` 数据，卸载原版 Termux 后再安装 Tominal。

1. 从上方链接或 [Releases](https://github.com/TomCash008/Tominal/releases) 下载最新 APK（仅 arm64）
2. 如已安装原版 Termux，先备份 `~/` 数据并卸载原版（原因见上方提示）
3. 安装后首次启动有中文引导向导，可勾选预装常用包（git / python / vim / curl / zsh 等），也可跳过，之后在包商店里再装

## 常见问题（FAQ）

### 安装失败 / 提示包冲突、签名不一致

最常见原因是手机里已有原版 Termux：两者包名同为 `com.termux`，签名不同，系统拒绝覆盖安装。先备份原版 `~/` 数据，卸载原版后再装 Tominal。其他原因：APK 下载不完整（重新下载）、系统禁止安装未知来源应用（在系统设置里允许浏览器 / 文件管理器安装应用）。

### 能和原版 Termux 共存吗？

目前不能。包名和 bootstrap 路径沿用原版，这是预览版的已知限制；改包名在规划中，但在完成前请二选一。

### 卸载原版 Termux，数据会丢吗？

会。卸载会删除原版的 `~/` 和已装的包。请先在原版里把重要文件复制到 `/sdcard/`（手机存储），装好 Tominal 后再拷回来。

### 首次启动环境初始化很慢 / 卡住怎么办？

首次启动要解压 bootstrap 并（如果你勾选了）预装常用包，需要一些时间和网络。建议连 Wi-Fi、保持应用在前台、不要中途强杀；如果长时间无进展，先检查网络和剩余存储空间，重启应用再试。初始化失败不会损坏系统，删掉应用数据重来即可（会清空 Tominal 自己的 `~/`，重要文件请先备份到 `/sdcard/`）。

### 预装包没装上 / pkg 命令报错？

多半是网络问题（软件源在海外）。换个网络或开代理后，在包商店里重新安装，或在终端执行 `pkg update` 再重试。

### 我的手机能装吗？

需要 arm64 处理器（近几年的安卓手机基本都是）。x86 模拟器和 32 位设备暂不支持。

### 遇到其他问题？

用应用内「反馈与支持」生成模板一键复制到 [GitHub Issues](https://github.com/TomCash008/Tominal/issues)，模板会自动带上版本与设备信息，方便定位。

## 反馈

- 应用内：功能入口或设置 →「反馈与支持」，选类型生成模板，一键复制
- GitHub：[提交 Issue](https://github.com/TomCash008/Tominal/issues)

不用懂 GitHub Issue 格式，模板已经帮你把开发者需要的信息列好了。

## 已知问题（预览版）

- 仅提供 arm64 构建
- 与原版 Termux 不能共存（包名相同，bootstrap 路径硬编码）
- 插件生态尚在建设中；插件发布走 GitHub PR + 自动检查 + 人工审核，不在应用内免审发布
- 部分界面在小屏 / 横屏下布局仍在优化

## 贡献

欢迎 Issue 和 PR。所有代码合并必须通过审核：

- 通过 Pull Request 提交，不要直接推送 `main`
- PR 需通过自动检查并经维护者审核批准后合并
- 插件提交同样走 PR + 自动检查 + 人工审核

## 致谢与许可证

Tominal 基于 [termux-app](https://github.com/termux/termux-app) 二次开发，感谢 Termux 项目与社区。

遵循 GPLv3；terminal-emulator / terminal-view 部分为 Apache-2.0。分发构建须提供源码，详见 [LICENSE](app-src/LICENSE.md)。
