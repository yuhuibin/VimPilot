<div align="center">

<img src="assets/icon.png" width="96" alt="瞬键 VimPilot 应用图标" />

# 瞬键 (VimPilot)

**双手不离键盘，丝滑驾驭整个 macOS。**

专为效率控打造的 macOS 原生全键盘操控工具：单键标签点击、丝滑 Vim 滚动、瞬时窗口分屏。

[English](README.md) | **简体中文**

[![平台](https://img.shields.io/badge/macOS-14%2B%20Universal-0B0D10?style=flat-square&logo=apple&logoColor=white)](https://github.com/yuhuibin/VimPilot/releases/latest)
[![技术栈](https://img.shields.io/badge/Built%20with-Pure%20Native%20Swift-F05138?style=flat-square&logo=swift&logoColor=white)](https://github.com/yuhuibin/VimPilot)
[![隐私安全](https://img.shields.io/badge/Privacy-100%25%20%E6%9C%AC%E5%9C%B0%E7%A6%BB%E7%BA%BF-9FEF00?style=flat-square&labelColor=0B0D10)](https://github.com/yuhuibin/VimPilot#%E6%A0%B8%E5%BF%83%E7%89%B9%E6%80%A7)
[![版本](https://img.shields.io/badge/Early%20Access-v0.1.0-blue?style=flat-square)](https://github.com/yuhuibin/VimPilot/releases/latest)
[![下载](https://img.shields.io/badge/Download-%E4%B8%8B%E8%BD%BD%E6%9C%80%E6%96%B0%E7%89%88-9FEF00?style=flat-square&logo=github&logoColor=0B0D10&labelColor=9FEF00)](https://github.com/yuhuibin/VimPilot/releases/latest)

</div>

<p align="center">
  <img src="assets/hero-banner.jpg" alt="瞬键 VimPilot 宣传主图" width="100%" />
</p>

> **早期内测预览版（v0.1.0）** — 瞬键（VimPilot）是一款零第三方依赖的纯原生 Swift 菜单栏效率工具。本仓库仅用于发布内测安装包、展示视觉设计并收集真实使用反馈。

---

## 为什么选择瞬键？

每天在浏览器、飞书、IDE 与系统设置之间反复伸手摸鼠标、找按钮、滚页面，会不断打断心流。瞬键把 **Vim 级的键盘掌控感** 带到整个 macOS —— 双手稳稳留在主键盘区，就能精准点击、顺畅滚动、随心分屏。

<p align="center">
  <img src="assets/feature-bento.jpg" alt="瞬键核心功能：标签点击、丝滑滚动、窗口分屏" width="100%" />
</p>

### 核心特性

- **单键标签点击**
  - 非输入焦点下直接按 `F`（或随时按 `Control-;`），瞬间为窗口按钮、链接、标签页、菜单栏以及 macOS 通知卡片浮现清晰标签。
  - **类 Vim 模式切换**：在非终端/非 IDE 输入框内按 `Esc`，或在任意应用（含终端、IDE）轻按 `⌘`，即可切入 / 退出瞬键模式。
  - **常用按钮自动学习**：同一窗口内累计点击 3 次的可识别控件，会自动学习为 `F` / `J` / `D` 单字母高频短键，无需手动配置。
  - **智能网格兜底**：遇到缺少辅助功能元数据的应用时，自动切换为简洁网格导航。
- **丝滑 Vim 滚动**
  - `J`/`K` 步进滚动、`D`/`U` 翻动 1/3 屏、`Shift-D`/`U` 翻整屏、`T`/`B` 直达顶部或底部，自带柔和减速动画。
  - `Tab` / `Shift-Tab` 在嵌套滚动区域间快速切换，仅以 `#9FEF00` 边框清晰标识，零遮挡。
  - 支持独立的**鼠标滚轮方向反转**，同时保留触控板与 Magic Mouse 原生自然滚动手势。
- **瞬时窗口分屏**
  - `Option-R` 进入分屏模式：`H`/`L`/`K`/`J` 左右上下半屏，`Y`/`O`/`U`/`I` 四角，`F` 最大化，`C` 居中。
  - 支持 `W`/`A`/`S`/`D` 微调、`Shift-H`/`L`/`K`/`J` 调尺寸、方向键/`Space` 跨显示器移动，以及 `[` / `]` 撤销与重做窗口布局。
- **本地键盘替代率统计**
  - 内置最近 7 天按小时维度的柱状对比图，直观展示瞬键与鼠标操作占比及各应用键盘替代率，帮你找出最值得优化的工作流。
- **100% 本地运行 · 隐私优先**
  - 纯原生 Swift + Apple 公共 Accessibility / CoreGraphics API 构建。
  - **无需屏幕录制权限，不截图，不联网，无任何遥测上传。**
  - 自动跳过密码框，绝不读取普通键盘输入内容。

---

## 常用快捷键速查

| 模式 | 快捷键 | 功能说明 |
| :--- | :--- | :--- |
| **标签点击** | `F`（非输入焦点）/ `Control-;` | 唤起可点击控件标签 |
| **模式切换** | 轻按 `⌘` / 输入框内 `Esc` | 进入或退出瞬键模式（`I` / `Q` 返回输入） |
| **丝滑滚动** | `J` / `K` 或 `↓` / `↑` | 向下 / 向上平滑步进滚动（`Shift` 4 倍速） |
| **翻页滚动** | `D` / `U`（`Shift-D` / `U`） | 滚动 ⅓ 屏（或整屏） |
| **直达首尾** | `T` / `B` | 跳至当前区域顶部 / 底部 |
| **切换区域** | `Tab` / `Shift-Tab` | 在多个可滚动区域间切换 |
| **窗口分屏** | `Option-R` | 进入分屏模式（`H/L/K/J` 半屏，`Y/O/U/I` 四角，`F` 全屏，`C` 居中） |
| **跨屏移动** | `←` / `→` / `↑` / `↓` / `Space` | 将当前窗口移至对应显示器（分屏模式下） |
| **布局历史** | `[` / `]` | 撤销 / 重做窗口位置与大小（分屏模式下） |

*（所有全局快捷键、标签配色、字符集、字号以及排除应用均可在「设置」中实时自定义。）*

---

## 安装指南（早期内测 v0.1.0）

### 系统要求
- **Apple Silicon 与 Intel** Mac（Universal 通用架构：`arm64` + `x86_64`）
- **macOS 14.0+**（Sonoma 及以上）

### 下载与首次启动

1. 前往 [**GitHub Releases**](https://github.com/yuhuibin/VimPilot/releases/latest) 下载最新的 **`VimPilot-v0.1.0-universal.dmg`**（或 `.zip`）。
2. 将 **`VimPilot.app`** 拖入 `/Applications`（应用程序）目录。
3. 由于当前内测版**暂未经过 Apple Developer ID 公证**，若首次打开提示“无法验证开发者”或“已损坏”，在终端执行一次以下命令即可放行：
   ```sh
   xattr -cr /Applications/VimPilot.app
   ```
4. 启动 **VimPilot** 并授予辅助功能权限：
   1. 点击菜单栏中的小熊图标。
   2. 选择「授予辅助功能权限…」，在 **系统设置 → 隐私与安全性 → 辅助功能** 中勾选 **VimPilot**。
   3. 返回菜单栏点击「重新启用」，即可在任意窗口按 `F` 或 `Control-;` 开始体验！

> 每次发布的安装包均附带 `SHA256SUMS.txt`，可随时校验文件完整性。

---

## 内测调研与反馈

欢迎在使用过程中分享你的真实体验与建议：

- **[提交使用反馈与需求建议](https://github.com/yuhuibin/VimPilot/issues/new?template=feedback.md)** — 告诉我们你最喜欢的特性、遇到的痛点或期待的新功能。
- **[反馈应用兼容性](https://github.com/yuhuibin/VimPilot/issues/new?template=app-compatibility.md)** — 如果在某款应用中标签、滚动或分屏表现不符合预期，欢迎提交报告帮助我们持续打磨。

---

## 许可协议

Copyright © 2026 yuhuibin。当前版本为**免费早期内测预览版**，仅供个人评估与体验。详情请参阅 [LICENSE](LICENSE)。
