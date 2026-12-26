# LarpMoreBetter v0.9.1 简体中文汉化（v0.9.1-zh.1）

基于上游 **v0.9.1**（v0.9.0 “Moonshot” 原生运行时架构的 hotfix 版）的简体中文汉化，**由 GitHub Actions 云端从源码编译**（Rust 1.98.1，`windows-latest`），本地不安装任何编译器。

## 附件

| 文件 | 说明 |
|---|---|
| `LarpMoreBetter-0.9.1-zh-full.zip` | 完整覆盖包：与官方 `LarpMoreBetter-0.9.1.zip` 结构相同，已把 `larp-launcher.exe` 与 `tools\` 下 6 个文件替换为汉化编译版，并附带 `zh-CN-README.txt`。官方 v0.9.1 目录解压覆盖即可。 |
| `LarpMoreBetter-0.9.1-zh-binaries.zip` | 仅汉化二进制：`larp-launcher.exe` + `tools\`（`larp_runtime.dll`、`larp_runtime_znver5.dll`、`larp_hal.dll`、`larp-convert.exe`、`larp-baker.exe`、`larp-shader-baker.exe`），方便只替换文件或用更新/校验清单。 |
| `SHA256SUMS.txt` | 7 个二进制与两个 zip 的 SHA-256。 |

## 汉化内容

- **桌面启动器** `larp-launcher.exe`：全界面简体中文，词典 **2,525 条**（v0.8.1 的 1,496 条 + v0.9.x 新启动器界面 1,029 条：Native Setup 原生安装、9 标签页设置、工具页、Mods/VISE、成就、崩溃诊断、toast 与 Win32 对话框）。
- **游戏内 F10 Modern（v0.8）菜单 / F9 性能 HUD**（`larp_runtime.dll` + `larp_runtime_znver5.dll`）：内置词典 **657 条**（v0.8.1 的 612 条 + 45 条新文案：F10 菜单样式、路径追踪、独立 RTAO、全速率远景光追阴影、RT BVH 质量、太阳阴影锐度、旧版音频限制、投影/真实模式及说明、F9 新 HUD 片段等）。
- **F10 Classic（旧版 OG）菜单**：上游官方 `locales/zh-CN.json` 已接入，直接显示中文。
- **语言切换**：默认跟随 Windows 显示语言；启动器 `--lang zh-CN|en` / `LARP_LANGUAGE`；游戏内 F10 `Language` 即时切换。英文路径保持原样。

## 安装

1. 解压官方 `LarpMoreBetter-0.9.1.zip` 到任意目录（或使用你已有的官方 v0.9.1 安装目录，`data/`、`packs/`、`lmb.toml` 不用动）。
2. 备份官方的 `larp-launcher.exe` 与 `tools\` 文件夹。
3. 把 `LarpMoreBetter-0.9.1-zh-full.zip` 解压覆盖到该目录（或只把 `binaries.zip` 里的文件覆盖到 `larp-launcher.exe` 与 `tools\`）。
4. 运行 `larp-launcher.exe`。不需要重新烘焙纹理包；本汉化不改着色器源码，不影响缓存键。
   - **已用官方 v0.9.1 跑过 Native Setup 的目录**：换入汉化运行时后，启动器会提示 `The update changed larp_runtime.dll. Open the launcher and run setup again…`——按提示重跑一次 Native Setup（Prepare to Play）即可，纹理包会直接沿用、不会重烘。全新目录直接装完整包则不需要。
5. 回滚：还原备份的 `larp-launcher.exe` 与 `tools\` 即可。

> v0.9.1 上游本身要求：v0.8.x 的旧着色器缓存不可复用（首次启动会重编着色器，属上游行为，与本汉化无关）；已有 `.txp` 纹理包可沿用。

## 校验与复现

- 补丁：`v0.9.1/larp-more-better-zh-0.9.1.patch`（28 文件 +4,661/−93，含 1 处 clang-cl 路径兼容修复），在干净 `v0.9.1` 上 `git apply --check` 通过。
- 工作流：`.github/workflows/build-v0.9.1.yml`，全部产物均由 GitHub Actions 编译，详见 [v0.9.1/NOTES.md](https://github.com/xiaoxiaosail/LarpMoreBetter-zh-CN/blob/main/v0.9.1/NOTES.md)。
- 非官方汉化，与 LarpMoreBetter 作者无关；跟随上游 GPL-3.0 许可。问题请反馈到本仓库 Issues。