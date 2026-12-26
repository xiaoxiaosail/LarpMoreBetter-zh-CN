# LarpMoreBetter 启动器 + 内置菜单汉化（v0.9.1）

给 [LarpMoreBetter](https://github.com/larp-more-better/larp-more-better) 做的简体中文汉化补丁与云端预编译二进制，覆盖两部分：

- **桌面启动器**（`larp-launcher.exe`）：全界面简体中文（原生安装 / 主页 / 图形 / 显示 / 控制 / 叠加层 / 实验性 / 启动 / Mods / 工具 / 成就 / 崩溃页等）；
- **游戏内 F10 设置菜单与 F9 性能 HUD**（`tools/larp_runtime.dll` / `tools/larp_runtime_znver5.dll`）：Modern（v0.8）F10 菜单与 F9 性能面板中文化；F10 的 Classic（旧版 OG）菜单使用上游官方 `locales/zh-CN.json` 翻译。

> **非官方汉化。** 与 LarpMoreBetter 作者及上游项目无关，不是官方发行版，也不包含任何游戏文件。问题请提到本仓库的 Issues，不要去上游反馈。
>
> 当前版本基于上游 **v0.9.1**（`v0.9.0` Moonshot 原生运行时架构的 hotfix 版）。v0.8.1 的旧补丁与说明保留在 [`v0.8.1/`](v0.8.1/NOTES.md)。

## 版本对照

| LarpMoreBetter 版本 | 汉化范围 | 补丁 | 说明 | 预编译产物 |
|---|---|---|---|---|
| **v0.9.1**（`v0.9.1-zh.1`） | 启动器 `larp-launcher.exe` + `tools/` 下运行时 DLL、转换器、烘焙器 | [`v0.9.1/larp-more-better-zh-0.9.1.patch`](v0.9.1/larp-more-better-zh-0.9.1.patch) · 27 文件 +4,656/−93 | [v0.9.1/NOTES.md](v0.9.1/NOTES.md) | GitHub Actions 云端编译，Release `v0.9.1-zh.1`（完整覆盖包 + 仅二进制包） |
| v0.8.1（`v0.8.1-zh.2`） | 启动器 `larp-launcher.exe` + `bin/larp.exe`、`bin/larp-znver5.exe` | [`v0.8.1/larp-more-better-zh-0.8.1.patch`](v0.8.1/larp-more-better-zh-0.8.1.patch) · 27 文件 +3,591/−96 | [v0.8.1/NOTES.md](v0.8.1/NOTES.md) | Release `v0.8.1-zh.2` |

补丁针对上游 tag `v0.9.1`（`c3f21cd4`）源码树。启动器词典 `launcher/locales/zh-CN.json` **2,525 条**（v0.8.1 的 1,496 条 + v0.9.x 新界面 1,029 条），内置菜单词典 `crates/larp-core/src/zh_text.rs` **657 条**（v0.8.1 的 612 条 + v0.9.x 新增 F10/F9 文案 45 条），均支持 `{0}` 占位符模板与 `" · "` / `"  |  "` 分段翻译。英文界面路径保持原样（不替换任何源码英文常量），可随时切回英文。

## 0.8.1 → 0.9.1 更新了什么（汉化适配视角）

v0.9.0 “Moonshot” 是一次大规模重写（上游约 1,000 个文件、+50 万行），v0.9.1 是它的 5 项回归修复 hotfix：

- **启动器全部重做**：三栏 Home + **原生安装（Native Setup）**流程（转换游戏文件、烘焙纹理包、预烘焙着色器），9 个标签页（Home / Graphics / Display / Controls / Overlay / Experimental / Launch / Mods / Tools），Mods、成就、工具、崩溃诊断页面重排；`launcher/` 约 +31,678/−5,880 行。→ 启动器新增界面文案 1,029 条已全部翻译。
- **引擎改为原生运行时架构**：不再随包发 `bin/larp.exe`/`larp-znver5.exe`，而是 `larp-convert.exe` 在你自己的游戏文件上本地生成 `larp.exe`，运行时拆成 `larp_runtime.dll`（x86-64-v3，dist Fat-LTO）+ `larp_runtime_znver5.dll`（AMD Zen 5，release-znver5 Fat-LTO）+ `larp_hal.dll`，并带 `larp-baker.exe`（纹理包烘焙）、`larp-shader-baker.exe`（着色器包烘焙）。→ 汉化打进两个 `larp_runtime*.dll`。
- **新渲染与画质选项**：DirectStorage 1.4 `.txp` 纹理包、原生 mesh multidraw、全 bindless、异步计算队列；新增 **Path Tracing**（Lite/Full）、**Standalone RTAO**、**Full-rate distant RT shadows**、**RT BVH Quality**、**Projection / Real (Default)**、**Legacy Audio Clamp**、**Sun Shadow Sharpness** 等 F10 设置。
- **F10 菜单新增 “F10 Menu Style”**：可在 **Modern (v0.8)**（原有现代菜单，硬编码英文，由本补丁 `zh_text.rs` 翻译）与 **Classic (Legacy OG)**（原版菜单，已接入上游官方 i18n，直接使用上游 `locales/zh-CN.json`）之间切换。
- **上游开始自带官方 i18n**：根目录 `locales/*.json` 10 种语言（`locales/zh-CN.json` 489 条 dotted-id 词条）供 Classic 菜单与部分 F9 行使用；但 Modern F10 菜单的标签/说明/选项仍未接 i18n，所以仍需本补丁重编运行时。
- **v0.9.0 其它要点**：着色器格式换代（旧 v0.8.x 着色器缓存不可复用，纹理包 `.txp` 可沿用；首次纹理烘焙约需 65 GB）；76 个原始引擎选项里 44 个即时生效、19 个下次帧重置生效、13 个仍需重启；8 槽音频命令环；DLSS RR Preset E 等。
- **v0.9.1 hotfix（无需重新烘焙着色器）**：① 默认关闭 `LARP_GI_STEADY` 消除车辆/运动拖影；② 默认关闭 `LARP_RR_REFLECTION_CUT` 的不透明反射裁剪消除室内白点；③ 光线重建启用时恢复 NVIDIA DLSS mip-bias 曲线，消除曲面摩尔纹并恢复纹理锐度；④ 修复非 4K 分辨率下 Streamline 帧生成的 HUD 闪烁/撕裂；⑤ 其余稳定性修复（详见上游 Release Notes）。

## 安装（v0.9.1）

先准备官方 `LarpMoreBetter-0.9.1.zip` 解压出的目录（已用官方 v0.9.1 完成过 Native Setup 的目录同样适用；`data/`、`packs/`、`lmb.toml`、mods 不用动）。

### 方式 A：完整覆盖包（推荐）

1. 备份官方目录里的 `larp-launcher.exe` 和 `tools\` 整个文件夹（改为 `.orig` 或复制一份）。
2. 把 Release 附件 **`LarpMoreBetter-0.9.1-zh-full.zip`** 解压后覆盖到官方 v0.9.1 目录（它与官方包结构相同，只替换了 `larp-launcher.exe` 与 `tools\` 下 6 个文件，并附带 `zh-CN-README.txt`）。
3. 双击 `larp-launcher.exe` 运行即可。

### 方式 B：仅替换二进制（`LarpMoreBetter-0.9.1-zh-binaries.zip`）

解压后得到 `larp-launcher.exe` 和 `tools\` 目录：把 `larp-launcher.exe` 覆盖到官方目录根，把 `tools\` 下 6 个文件覆盖到官方目录的 `tools\`：

| 文件 | 说明 |
|---|---|
| `tools\larp_runtime.dll` | x86-64-v3 运行时（Intel / AMD 非 Zen 5） |
| `tools\larp_runtime_znver5.dll` | AMD Zen 5（如 9700X、9950X）运行时，启动器按 CPU 自动选择 |
| `tools\larp_hal.dll` | 原生 HAL |
| `tools\larp-convert.exe` | 原生安装转换器（生成 `larp.exe`） |
| `tools\larp-baker.exe` | 纹理包烘焙器 |
| `tools\larp-shader-baker.exe` | 着色器包烘焙器 |

> 回滚：把备份的 `.orig` 改回原名（或还原 `tools\`）即可。
>
> **已用官方 v0.9.1 完成过 Native Setup 的旧目录**：`larp-manifest.json` 里记录了转换时 `larp_runtime.dll` 的 SHA-256，换成汉化运行时后启动器会提示 “The update changed larp_runtime.dll. Open the launcher and run setup again…”——按提示重跑一次 Native Setup（Prepare to Play）即可：纹理包按源目录校验后直接沿用，不会重新烘焙，只是重新生成 `larp.exe` 与清单。全新目录直接装汉化包则无此步骤。
>
> 本汉化不修改任何着色器源码，v0.9.1 官方已有的着色器缓存 / 纹理包可直接复用。

## 语言切换

- **默认自动跟随系统显示语言**：简体中文 Windows → 启动器、F10 菜单、F9 HUD 都是中文；英文系统 → 全英文。
- **启动器**：`--lang zh-CN` / `LARP_LANGUAGE=zh-CN` 强制中文；`--lang en` / `LARP_LANGUAGE=en` 强制英文。
- **游戏内菜单**：F10 菜单里的 `Language` 选项即时切换中文 / 英文；也可用环境变量 `LARP_LANGUAGE=zh-CN`（或 `en`）。`LARP_LANGUAGE` 对引擎内置 `larp_core::i18n` 与本补丁的 F9/F10 翻译同时生效。

## 汉化了什么 / 没汉化什么

- **启动器**：初始设置、原生安装（Native Setup）全部步骤与错误提示、主页、图形 / 显示 / 控制 / 叠加层 / 实验性 / 启动各设置页、Mods / VISE 页、成就页、工具页（快照 / 存档 / 着色器缓存 / 桌面快捷方式 / 问题反馈）、更新、健康检查、崩溃诊断页、toast / banner 与 Win32 对话框。另修复 `build.rs` 自动查找 Windows SDK `rc.exe`（普通终端自编译也有图标）。
- **游戏内 F10 菜单（Modern）**：图形 / 显示器 / 控制 / 叠加层 / 实验（及成就）标签页、简单/高级视图下的设置标签、说明（blurb）、下拉选项值、生效时机徽标、底部按钮、快捷键栏、锁定原因、重启横幅、搜索提示、toast 通知，以及 v0.9.x 新增的 F10 菜单样式、路径追踪、RTAO、RT BVH 质量、太阳阴影锐度、旧版音频限制、投影等选项的标签与说明。
- **游戏内 F9 性能面板 / HUD**：帧率与 1% 低帧行、帧生成状态行、显存 / 内存 / 提交量、分辨率 / 刷新率 / HDR 行、显存不足提示与经典 HUD 文字。
- **F10 Classic（旧版 OG）菜单**：由上游官方 `locales/zh-CN.json` 提供中文，不在本补丁词典内。
- **未汉化**：引擎/驱动底层英文报错、日志文件（`logs/`）与问题反馈包内容、命令行 CLI 输出、DLSS/FSR/XeSS/RenoDX/Reinhard 等专有名词、`200 nits` / `60 FPS` / `+1 dB` / `4096 MB` 这类纯数值单位选项、`Engine field 0x...` 这类调试字段说明保持通用写法；未命中词典的极个别新格式动态串回退英文，不影响功能。
- `lmb.toml` 键名与取值保持英文（只在显示层翻译）。

## 从源码构建

上游引擎构建方式见根目录 `CREDITS.md`，启动器见 `launcher/README.md`；全部用纯 Cargo 命令构建，Rust 版本由 `rust-toolchain.toml` 锁定为 **1.98.1**。依赖：Windows x64、Git、Rust（MSVC `x86_64-pc-windows-msvc`）、VS 2022 Build Tools（C++ x64）、Windows SDK（含 `rc.exe` 与 `dxc.exe`）。**不需要在本地装任何编译器**：本仓库的 GitHub Actions 工作流 [`.github/workflows/build-v0.9.1.yml`](.github/workflows/build-v0.9.1.yml) 会在 `windows-latest` 上自动完成全部编译、覆盖官方包并上传 Release。

```powershell
# 1. 克隆上游 v0.9.1 并套用整合补丁
git clone --depth 1 --branch v0.9.1 https://github.com/larp-more-better/larp-more-better.git larp-more-better-0.9.1
cd larp-more-better-0.9.1
git apply --whitespace=nowarn <本仓库路径>\v0.9.1\larp-more-better-zh-0.9.1.patch

# 2. 编译启动器（产物：launcher/target/x86_64-pc-windows-msvc/release/larp-launcher.exe）
cd launcher
cargo build --locked --release --target x86_64-pc-windows-msvc -p larp-launcher
cd ..

# 3. 编译运行时 larp_runtime.dll（x86-64-v3，dist Fat-LTO 配置）
$env:RUSTFLAGS = "-C target-cpu=x86-64-v3"
cargo build --profile dist --locked --target x86_64-pc-windows-msvc -p larp --lib
# 产物：target/x86_64-pc-windows-msvc/dist/larp_runtime.dll

# 4. 编译 AMD Zen 5 运行时 larp_runtime_znver5.dll（release-znver5 配置）
$env:RUSTFLAGS = "-C target-cpu=znver5"
cargo build --profile release-znver5 --locked --target x86_64-pc-windows-msvc -p larp --lib
# 产物：target/x86_64-pc-windows-msvc/release-znver5/larp_runtime.dll（改名 larp_runtime_znver5.dll）
Remove-Item Env:RUSTFLAGS

# 5. 着色器包烘焙器（产物：target/x86_64-pc-windows-msvc/release/larp-shader-baker.exe）
cargo build --locked --release --target x86_64-pc-windows-msvc -p larp-shader-baker

# 6. tools 下的三个独立工作区（各自目录内执行，产物在各自 target\release\）
cd tools\larp-convert; cargo build --locked --release; cd ..\..
cd tools\larp-baker;   cargo build --locked --release; cd ..\..   # 需先初始化子模块 vendor/libdeflate
cd tools\larp-hal;     cargo build --locked --release; cd ..\..
```

最终目录布局与官方 v0.9.1 包一致：`larp-launcher.exe` 在根目录，`larp_runtime.dll` / `larp_runtime_znver5.dll` / `larp_hal.dll` / `larp-convert.exe` / `larp-baker.exe` / `larp-shader-baker.exe` 在 `tools\` 下。

## 目录结构

```
LarpMoreBetter-zh-CN/
├─ .github/workflows/
│  └─ build-v0.9.1.yml                   GitHub Actions 云端编译（windows-latest）+ 覆盖官方包 + Release
├─ tools/
│  └─ check_catalog.py                   启动器词典校验脚本（Python 标准库，可选）
├─ v0.9.1/
│  ├─ larp-more-better-zh-0.9.1.patch    针对上游 tag v0.9.1 的整合汉化补丁（启动器 + 内置 F9/F10 菜单）
│  ├─ NOTES.md                           汉化范围、哈希、替换/回滚、未汉化项与构建记录
│  └─ RELEASE_NOTES.md                   Release 说明
├─ v0.8.1/                               上一版（v0.8.1）的补丁、说明与预览图
├─ CHANGELOG.md
├─ THIRD_PARTY_NOTICES.md
└─ LICENSE                               GPL-3.0（全文）
```

## 许可与致谢

- 本汉化补丁为 LarpMoreBetter 的衍生作品，随上游采用 **GPL-3.0**，见 [LICENSE](LICENSE)；上游版权归 [larp-more-better/larp-more-better](https://github.com/larp-more-better/larp-more-better)（含基础仓库 [larp-frontier](https://git.gtahub.st/cuddlyblanket/larp-frontier) by CuddlyBlanket）及其贡献者所有。
- 启动器汉化框架与首批词条基于社区 PR #165（作者 MCTimeRL）及 v0.8.1 汉化，本版移植到 v0.9.1 并补全新增界面 1,029 条；内置菜单汉化复用上游根目录 `locales/zh-CN.json` 的部分官方翻译文本。
- 中文字体使用 Windows 系统自带的 **微软雅黑**（`msyh.ttc` 等），不随仓库 / 二进制分发任何字体文件；可用 `LARP_UI_FONT_REGULAR` / `LARP_UI_FONT_SEMIBOLD` 指定其他字体。

---

### English summary

Unofficial Simplified Chinese localization for LarpMoreBetter **v0.9.1** (the hotfix of the v0.9.0 "Moonshot" native runtime rewrite). It patches the rebuilt Desktop Launcher (`larp-launcher.exe`, 2,525 catalog entries) and the in-game **F10 Modern menu / F9 performance HUD** inside `larp_runtime.dll` and `larp_runtime_znver5.dll` (657-entry `zh_text` table + templates, plus a system Microsoft YaHei fallback in `larp-ui`). The Classic (Legacy OG) F10 menu uses upstream's own `locales/zh-CN.json`. A GitHub Actions workflow builds all seven outputs on `windows-latest` (Rust 1.98.1, x86-64-v3 `dist` and Zen 5 `release-znver5` Fat-LTO profiles, plus `larp_hal.dll`, `larp-convert.exe`, `larp-baker.exe`, `larp-shader-baker.exe`), overlays them onto the official v0.9.1 package and publishes Release assets. Licensed under GPL-3.0, same as upstream. Not affiliated with the LarpMoreBetter project.