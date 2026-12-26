# LarpMoreBetter v0.9.1 简体中文汉化（v0.9.1-zh.1）

基于上游 **v0.9.1**（v0.9.0 “Moonshot” 原生运行时架构的 hotfix 版）的简体中文汉化，汉化所需的启动器与两个运行时**由 GitHub Actions 云端从源码编译**（Rust 1.98.1，`windows-latest`），本地不安装任何编译器；上游源码未改的工具直接保留官方 v0.9.1 原版。

> **2026-12-27 修复**：Windows runner 的 `core.autocrlf=true` 检出曾把内置 Ed25519 签名的 `launcher/compat/v0.6/index.sha256` 和兼容 JSON 转成 CRLF，导致汉化启动器报 `signature error: Verification equation was not satisfied`。工作流已改为强制 LF 检出并校验；启动器已重编（`larp-launcher.exe` SHA-256 `7fb00f3b…`），两个运行时哈希不变。附件已替换为修复版。

## 附件

| 文件 | 说明 |
|---|---|
| `LarpMoreBetter-0.9.1-zh-full.zip` | 完整覆盖包：与官方 `LarpMoreBetter-0.9.1.zip` 结构相同，只把 `larp-launcher.exe`、`tools\larp_runtime.dll`、`tools\larp_runtime_znver5.dll` 替换为汉化编译版，并附带 `zh-CN-README.txt`；其余文件（含 `larp_hal.dll`、`larp-convert.exe`、`larp-baker.exe`、`larp-shader-baker.exe`）保持官方原版。 |
| `LarpMoreBetter-0.9.1-zh-binaries.zip` | 仅 3 个汉化文件：`larp-launcher.exe` + `tools\larp_runtime.dll` + `tools\larp_runtime_znver5.dll`，方便只替换这 3 个文件。 |
| `SHA256SUMS.txt` | 7 个二进制（3 个汉化 + 4 个官方未改工具）与两个 zip 的 SHA-256。 |

## 汉化内容

- **桌面启动器** `larp-launcher.exe`：全界面简体中文，词典 **2,525 条**（v0.8.1 的 1,496 条 + v0.9.x 新启动器界面 1,029 条：Native Setup 原生安装、9 标签页设置、工具页、Mods/VISE、成就、崩溃诊断、toast 与 Win32 对话框）。
- **游戏内 F10 Modern（v0.8）菜单 / F9 性能 HUD**（`larp_runtime.dll` + `larp_runtime_znver5.dll`）：内置词典 **657 条**（v0.8.1 的 612 条 + 45 条新文案：F10 菜单样式、路径追踪、独立 RTAO、全速率远景光追阴影、RT BVH 质量、太阳阴影锐度、旧版音频限制、投影/真实模式及说明、F9 新 HUD 片段等）。
- **F10 Classic（旧版 OG）菜单**：上游官方 `locales/zh-CN.json` 已接入，直接显示中文。
- **语言切换**：默认跟随 Windows 显示语言；启动器 `--lang zh-CN|en` / `LARP_LANGUAGE`；游戏内 F10 `Language` 即时切换。英文路径保持原样。

## 安装

1. 解压官方 `LarpMoreBetter-0.9.1.zip` 到任意目录（或使用你已有的官方 v0.9.1 安装目录，`data/`、`packs/`、`lmb.toml` 不用动）。
2. 备份官方的 `larp-launcher.exe` 与 `tools\` 文件夹。
3. 把 `LarpMoreBetter-0.9.1-zh-full.zip` 解压覆盖到该目录（或只把 `binaries.zip` 里的 3 个文件覆盖到对应位置）。**不要替换 `tools\larp_hal.dll` 与其它官方工具**：`larp-convert` 会校验 HAL 的固定 SHA-256，替换成不一致的构建会导致 `--readonly-text requires the matching Cut 10c HAL`。
4. 运行 `larp-launcher.exe`。不需要重新烘焙纹理包；本汉化不改着色器源码，不影响缓存键。
   - **已用官方 v0.9.1 跑过 Native Setup 的目录**：换入汉化运行时后，启动器会提示 `The update changed larp_runtime.dll. Open the launcher and run setup again…`——按提示重跑一次 Native Setup（Prepare to Play）即可，纹理包会直接沿用、不会重烘。全新目录直接装完整包则不需要。
5. 回滚：还原备份的 `larp-launcher.exe` 与 `tools\` 即可。

> v0.9.1 上游本身要求：v0.8.x 的旧着色器缓存不可复用（首次启动会重编着色器，属上游行为，与本汉化无关）；已有 `.txp` 纹理包可沿用。

## 校验与复现

- 补丁：`v0.9.1/larp-more-better-zh-0.9.1.patch`（28 文件 +4,661/−93，含 1 处 clang-cl 路径兼容修复），在干净 `v0.9.1` 上 `git apply --check` 通过。
- 工作流：`.github/workflows/build-v0.9.1.yml`，3 个汉化二进制均由 GitHub Actions 编译，详见 [v0.9.1/NOTES.md](https://github.com/xiaoxiaosail/LarpMoreBetter-zh-CN/blob/main/v0.9.1/NOTES.md)。
- 非官方汉化，与 LarpMoreBetter 作者无关；跟随上游 GPL-3.0 许可。问题请反馈到本仓库 Issues。