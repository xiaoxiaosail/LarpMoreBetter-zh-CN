# v0.9.1 汉化说明（v0.9.1-zh.1：启动器 + 内置 F9/F10 菜单）

## 基本信息

| 项目 | 值 |
|---|---|
| 上游 | `larp-more-better/larp-more-better` tag `v0.9.1`（commit `c3f21cd43be8e24455b70d22fba810e429a3ef28`，“Release v0.9.1 hotfix”，基于 v0.9.0 Moonshot） |
| 整合补丁 | `v0.9.1/larp-more-better-zh-0.9.1.patch`（337,253 B，纯 LF，SHA-256 `a527e6c0c3782dc2fd29fd3b086df2911eb1b4427ee96ef584cf56b9c7d83fd3`） |
| 改动统计 | 28 个文件，+4,661 / −93（含启动器、引擎/运行时，以及 1 处 Windows/clang-cl 构建兼容修复） |
| 启动器词典 | `launcher/locales/zh-CN.json`：2,525 条（LF 规范化 SHA-256 `f115fb2a16be7b2997867b5ab34568219275810d5e564350293c4efd31f7cac8`；v0.8.1 的 1,496 条 + v0.9.x 新界面 1,029 条） |
| 内置菜单词典 | `crates/larp-core/src/zh_text.rs`：657 条精确映射（v0.8.1 的 612 条 + v0.9.x 新增 F10/F9 文案 45 条）+ `{0}` 模板 + 分段匹配 |
| 编译方式 | **GitHub Actions 云端编译**（`.github/workflows/build-v0.9.1.yml`，`windows-latest`，Rust 1.98.1），本地不安装任何编译器 |

补丁在干净上游 `v0.9.1` worktree 上 `git apply --check --whitespace=nowarn` 通过。

## 0.8.1 → 0.9.1 上游更新对比（汉化适配）

v0.9.0 “Moonshot” 是一次大规模重写（上游约 1,009 个文件、+504k/−95k 行），v0.9.1 是其 hotfix：

| 方面 | v0.8.1 | v0.9.0 / v0.9.1 |
|---|---|---|
| 启动器 | 旧版单页 + 标签栏，`larp-launcher.exe` | 全部重做：三栏 Home + **Native Setup（原生安装）** + 9 标签（Home / Graphics / Display / Controls / Overlay / Experimental / Launch / Mods / Tools），`launcher/` 约 +31,678/−5,880 行 |
| 引擎产物 | `bin/larp.exe`（x86-64-v3）+ `bin/larp-znver5.exe`（Zen 5） | 不再随包发 `larp.exe`：由 `larp-convert.exe` 在你自己的游戏文件上本地生成；运行时为 `larp_runtime.dll`（x86-64-v3，dist Fat-LTO）+ `larp_runtime_znver5.dll`（Zen 5，release-znver5 Fat-LTO）+ `larp_hal.dll`；另有 `larp-baker.exe`（纹理包）、`larp-shader-baker.exe`（着色器包） |
| 渲染 | 托管式 D3D12 翻译层 | 原生 PC 运行时：DirectStorage 1.4 `.txp` 纹理包、原生 mesh multidraw、全 bindless、独立异步计算队列；新增 Path Tracing（Lite/Full）、Standalone RTAO、Full-rate distant RT shadows、RT BVH Quality、Projection / Real (Default)、Legacy Audio Clamp、Sun Shadow Sharpness 等 F10 设置；76 个引擎选项中 44 个即时生效、19 个下次帧重置生效、13 个仍需重启 |
| 翻译 | **无官方 i18n**（启动器由本仓库补丁接入词典；F10/F9 由 `zh_text.rs` 翻译） | **上游自带官方 i18n**：根目录 `locales/*.json` 10 种语言（`locales/zh-CN.json` 489 条 dotted-id）；F10 新增 **F10 Menu Style** 可选 **Classic (Legacy OG)**（走官方 i18n）或 **Modern (v0.8)**（仍是硬编码英文，走本补丁 `zh_text.rs`） |
| 着色器缓存 | 旧格式 | 格式换代，v0.8.x 着色器缓存不可复用（首次启动需重编）；`.txp` 纹理包可沿用；首次烘焙需 ~65 GB 空间 |
| v0.9.1 hotfix | — | 无需重烘焙着色器：① 默认关闭 `LARP_GI_STEADY` 消除车辆/运动拖影；② 默认关闭 `LARP_RR_REFLECTION_CUT` 不透明反射裁剪消除室内白点；③ RR 开启时恢复 NVIDIA DLSS mip-bias 曲线消除曲面摩尔纹并恢复纹理锐度；④ 修复非 4K 下 Streamline 帧生成 HUD 闪烁/撕裂；⑤ 其他稳定性修复 |

## 汉化实现

### 启动器

- `launcher/crates/larp-ui/src/i18n.rs`（沿用 v0.8.1 框架）：内嵌 `launcher/locales/zh-CN.json`（`include_str!`），`tr()` 在 `Painter::measure / text / wrap_lines / wrapped_height` 自动查表；`tf()` 填充 `{0}` 模板；`{name}` 命名占位符模板；`" · "` 分段翻译。
- 词典更新：v0.8.1 的 1,496 条保留（0.9.1 中仍精确/模板命中的继续生效，其余作兜底），从 v0.9.1 启动器源码（`apps/larp-launcher/src`、`crates/larp-settings-core/src`、`crates/larp-settings/src`）提取新界面字面量，新增 **1,029 条** 译文（Native Setup、新设置项说明、工具页、问题反馈、成就等），经占位符一致性校验后合并为 **2,525 条**。
- 冲突适配（v0.9.1 上游改动导致 5 处 3-way 冲突，已手工解决）：
  - `gui.rs`：`verify()` 只读原因改为 `tf("Read only · {0}", …)`；释放旧 v0.5 缓存的 toast 改为 `tf("Freed {0} from old v0.5 shader cache", …)`；“enabled/disabled” toast 走 `tr()`。
  - `gui/legacy_cache.rs`：v0.9.1 已删 `armed` 二次确认逻辑，`label()` 直接返回 `tf("Old v0.5 cache · {0}", …)` / `tf("Clean up old v0.5 shader cache · {0}", …)`。
  - `gui/mods_view.rs`：保留 v0.9.1 写法（`format!("Folder: {}  ({})", …)` + `fit(..., font::LABEL_REG)`），因 `fit()` 已改为先翻译再截断；`pill()` / `Enabled` / `Disabled` 仍走 `tr()`。
  - `gui/paint.rs`：v0.9.1 的 `fit()` 签名改为 `TypeToken` 且自带省略截断，重写为单一实现：`tr(s)` → 取前 150 字符 → 宽度够则返回，否则 `ellipsize()`；删除了 0.8.1 残留的重复 `fit()` 定义。
  - `gui.rs` 中 v0.9.1 新增的 `Read only · {e:#}`、`Freed {} from old v0.5 shader cache` 等格式串全部改为 `tf()` 模板，避免漏译。
- 其他保持不变：`main.rs` 的 `--lang` / `LARP_LANGUAGE` 解析、Win32 对话框/窗口标题 `tr()`、`build.rs` 自动查找 Windows SDK `rc.exe`（含图标、PerMonitorV2 清单、VERSIONINFO）。

### 游戏内 F10（Modern）/ F9

- `crates/larp-core/src/zh_text.rs`：在 v0.8.1 的 612 条基础上追加 **45 条** v0.9.x 新文案译文并重排（657 条）：
  - 新设置标签/选项值：`F10 Menu Style`（F10 菜单样式）、`Classic (Legacy OG)`（经典（旧版 OG））、`Modern (v0.8)`（现代（v0.8））、`Sun Shadow Sharpness`（太阳阴影锐度）、`Path Tracing`（路径追踪）、`Lite`（精简）、`Standalone RTAO`（独立 RTAO）、`Full-rate distant RT shadows`（全速率远景光追阴影）、`RT BVH Quality`（RT BVH 质量）、`Ultra+ (Tier 4)`（超高+（层级 4））、`Legacy Audio Clamp`（旧版音频限制）、`Projection`（投影）、`Real (Default)`（真实（默认））。
  - 新说明文字：上述各选项的 blurb 与 `Projection` 多行警告（“真实（默认）是推荐值…”）、`Slow storage…`、`Preset exported to presets\…`、`Hold Space / Start to peek`、`Uses more GPU time and video memory.` 等。
  - F9 新 HUD 片段：` | VRAM {0}/{1}G`、` | RAM {0}G`、`Commit  {0} GB`、`RAM {0} GB  |  Commit {1} GB`、`Commit {0} GB`、`{name} {0}×`、`{name} {0}×{1}`、`{upscaler}  |  {0}`、`Not available on this PC`。
- 大量 v0.9.x 新字符串其实是运行时拼接的（如 `Engine field 0x494; Game default leaves it.`、`{n} settings need a game restart to apply`、`{name} fell back to 1×{1}`），经模拟旧表模板匹配验证已被 v0.8.1 的 `{0}` 模板覆盖，无需重复添加；纯数值单位选项（`100~10000 nits`、`30~240 FPS`、`+/-1~12 dB`、`2000~12288 MB`）、按键名、色域/色调映射/超分品牌名（PsychoV、RenoDRT、Reinhard、NVIDIA NIS、DLSS RR、XeSS、DittoSR、Streaming、主机预设名等）按 v0.8.1 惯例保留通用写法。
- 其余钩子与 v0.8.1 相同：`crates/larp-ui/src/views.rs` 的 `Painter::measure / text / wrap_lines / wrapped_height` 过 `tr_text` 并加 CJK 按字断行与标点避头；`crates/larp-ui/src/text.rs` 增加系统字体回退（微软雅黑 → 等线 → 黑体 → 宋体 → Noto Sans CJK，可用 `LARP_UI_FONT_REGULAR` / `LARP_UI_FONT_SEMIBOLD` 覆盖）；`crates/larp-gpu/src/overlay/perf.rs` 的 `span()` / `right()` 与 `overlay/painted/canvas.rs` 的 `Canvas::text` 入口过 `tr_text`；`crates/larp-core/src/i18n.rs` 重导出 `tr_text`，`lib.rs` 注册 `pub mod zh_text;`。

### 语言切换

- 默认跟随 Windows 显示语言；启动器可用 `--lang zh-CN|en` 或 `LARP_LANGUAGE` 覆盖；游戏内 F10 的 `Language` 选项即时切换，`LARP_LANGUAGE` 对引擎 `larp_core::i18n` 与 `zh_text` 同时生效。

## 构建（GitHub Actions，本地零编译器）

工作流 `.github/workflows/build-v0.9.1.yml`（`workflow_dispatch` / push `main` 且改动补丁或工作流 / push tag `v0.9.1-zh*`）：

1. `actions/checkout` 拉取本仓库（补丁 + 文档），再拉取上游 `larp-more-better/larp-more-better@v0.9.1`（含子模块 `tools/larp-baker/vendor/libdeflate`）。
2. `git apply --whitespace=nowarn v0.9.1/larp-more-better-zh-0.9.1.patch`。
   - 补丁额外含 1 处 Windows/clang-cl 构建兼容修复：`crates/larp-hle/build.rs` 的 `build_opus()` 剥离 `Path::canonicalize()` 在 Windows 上返回的 `\\?\` 扩展路径前缀（与上游 PR #520 的修法一致），否则 clang-cl 无法解析 `third-party/opus-1.5.2` 内的相对头文件（如 `x86/vq_sse.h`）；不影响 MSVC 或其他平台。
3. 安装 Rust **1.98.1**（`x86_64-pc-windows-msvc`，与上游 `rust-toolchain.toml` 一致）。
4. 编译 3 个本地化产物（全部 `--locked`）：
   - `larp-launcher.exe`：`launcher/` 内 `cargo build --locked --release --target x86_64-pc-windows-msvc -p larp-launcher`
   - `larp_runtime.dll`：`RUSTFLAGS="-C target-cpu=x86-64-v3"` + `cargo build --profile dist --locked --target x86_64-pc-windows-msvc -p larp --lib`
   - `larp_runtime_znver5.dll`：`RUSTFLAGS="-C target-cpu=znver5"` + `cargo build --profile release-znver5 --locked --target x86_64-pc-windows-msvc -p larp --lib`（产物 `larp_runtime.dll` 改名）
   - 其余工具（`larp_hal.dll`、`larp-convert.exe`、`larp-baker.exe`、`larp-shader-baker.exe`）上游源码未改，**直接保留官方 v0.9.1 包内原版**：`larp-convert` 会校验 `larp_hal.dll` 的固定 SHA-256（`66b97a85…`，对应 `--features full-sga157` 的直接启动 HAL），自行重编若不逐字节一致会导致 `--readonly-text requires the matching Cut 10c HAL`。
5. 组装 `LarpMoreBetter-0.9.1-zh-binaries.zip`（仅 3 个本地化文件：`larp-launcher.exe` + `tools\larp_runtime.dll` + `tools\larp_runtime_znver5.dll`）。
6. 在 runner 内下载官方 `LarpMoreBetter-0.9.1.zip`（GitHub 内网，快），解压后只覆盖上述 3 个汉化文件，其余文件（含 4 个官方工具）保持官方原样，附 `zh-CN-README.txt`，重新打包为 `LarpMoreBetter-0.9.1-zh-full.zip`（记录 `official-file-list.txt` 供核对官方结构）；最后生成 7 个二进制（3 个汉化 + 4 个官方未改）与两个 zip 的 `SHA256SUMS.txt`。
7. 上传 artifacts（`LarpMoreBetter-0.9.1-zh`）；tag 构建时自动创建 Release 并上传两个 zip 与 `SHA256SUMS.txt`。

> 2026-12-27 修正：首次成功构建时工作流顺带重编了未改动的 `tools/`，其中 `larp_hal.dll` 未启用 `full-sga157`，SHA-256 与 `larp-convert` 固定值不符，导致 Native Setup 报 `--readonly-text requires the matching Cut 10c HAL`。已改为保留官方未修改工具并重新打包，工作流已同步修正。

## 构建产物（GitHub Actions 结果）

GitHub Actions 运行 [`51985886289`](https://github.com/xiaoxiaosail/LarpMoreBetter-zh-CN/actions/runs/51985886289)（`windows-latest`，约 48 分钟）编译了 3 个汉化二进制；随后的 launcher-only 运行 [`51994341543`](https://github.com/xiaoxiaosail/LarpMoreBetter-zh-CN/actions/runs/51994341543) 修复了内置签名 fixture 被 CRLF 破坏的问题并重编 `larp-launcher.exe`（约 5 分钟），两个运行时沿用哈希不变的 `629171b0…` / `426cf4de…`。发布包已按 4 个未修改工具使用官方 v0.9.1 原版的方案组装。

| 文件 | 大小（字节） | SHA-256 |
|---|---:|---|
| `LarpMoreBetter-0.9.1-zh-full.zip`（完整汉化包，官方包替换 3 个汉化文件 + `zh-CN-README.txt`） | 237,780,242 | `8856eef93389c73994adf69c1b0d20d794cb7e1bdee92a03b83941bcb21088b9` |
| `LarpMoreBetter-0.9.1-zh-binaries.zip`（仅 3 个汉化二进制） | 37,304,766 | `168d790a421bf8df133611fd3f37a17fb5e0accb20a8bfab78bb7a4a84680ea3` |

| 二进制 | 来源 | 大小（字节） | SHA-256 |
|---|---|---:|---|
| `larp-launcher.exe` | GHA 编译（汉化，LF 修复版） | 11,992,064 | `7fb00f3b9a3ae42bf1b2f7bde4a4382d3a2e752a265f8b3599210a201deacefd` |
| `tools/larp_runtime.dll` | GHA 编译（汉化） | 37,153,792 | `629171b010b727511ca2862cd22704c8ca547fc5990af06cf4fd94ce92fb48f2` |
| `tools/larp_runtime_znver5.dll` | GHA 编译（汉化） | 37,533,696 | `426cf4de86cbfc7f16734c8ec0c5092ace3fb7b00d6f26443813505548ac6a07` |
| `tools/larp_hal.dll` | 官方 v0.9.1 原版（未改，保证固定哈希） | 328,704 | `66b97a85d0c9a94ba7425bc1725d70452f388ab5f7b114b9e2599e7c243782bb` |
| `tools/larp-convert.exe` | 官方 v0.9.1 原版（未改） | 1,721,344 | `938538c598b30887859bfdf2383ccb84494529a63543f542f5f86160553db95b` |
| `tools/larp-baker.exe` | 官方 v0.9.1 原版（未改） | 3,161,600 | `c854b5ce87f943c9aaea19159ca5b63c9b219b5dfca554668d94b97446c87c41` |
| `tools/larp-shader-baker.exe` | 官方 v0.9.1 原版（未改） | 13,092,352 | `88eb3ed7b00a9e35d98893c19092c8cd1f090dee2544d3af38f4dd1c42de2f3d` |

下载后已本地复算两个 zip 的 SHA-256，与 `SHA256SUMS.txt` 一致。产物包内结构：完整包顶层为 `LarpMoreBetter-0.9.1/` 共 47 个文件（含 `zh-CN-README.txt`）；`binaries.zip` 顶层为 `larp-launcher.exe` 与 `tools/` 下 2 个运行时 DLL。

## 未汉化与已知事项

- **未汉化**：引擎/驱动底层异常英文报错（`{e:#}` / Win32 错误文本）、日志文件（`logs/`、`larp-startup.log`）、问题反馈包内容、CLI 子命令与终端输出、DLSS/FSR/XeSS/RenoDX 等品牌与模型专有名词、纯数值单位选项（nits / FPS / dB / MB）、`Engine field 0x...` 调试字段说明。未命中词典的极个别新格式动态串保留英文，不影响功能。
- F10 的 **Classic (Legacy OG)** 菜单使用上游官方 `locales/zh-CN.json`（489 条），其覆盖范围以上游为准；若切回 Classic 发现个别未译词条，属于上游官方词典范围，不是本补丁的 `zh_text.rs`（该表只作用于 Modern 菜单与 F9）。
- 启动器内“更新并重启”或重新解压官方包会覆盖回英文文件；升级上游新版本后需等本补丁重新适配。
- 上游对原生运行时的文件做了可复现构建声明；本补丁改动了 `larp-core` / `larp-ui` / `larp-gpu` 源码，因此两个 `larp_runtime*.dll` 的哈希必然与官方不同，这是汉化的预期结果；`larp_hal.dll`、`larp-convert.exe`、`larp-baker.exe`、`larp-shader-baker.exe` 源码未改，发布包中直接保留官方 v0.9.1 原版（其中 `larp_hal.dll` 的固定 SHA-256 必须为 `66b97a85…`，否则 `larp-convert --readonly-text` 会拒绝执行）。
- 与 v0.8.1 一样，本汉化不修改任何着色器源码与缓存键，不会导致额外重编着色器；v0.9.1 自身要求 v0.8.x 旧着色器缓存作废一次（上游行为，与本补丁无关）。
- **已用官方 v0.9.1 完成过 Native Setup 的旧目录**：`larp-manifest.json` 的 `output_sha256` 记录了转换时 `larp_runtime.dll` 的 SHA-256；换成本汉化的 `larp_runtime.dll` 后，`native_setup/ready.rs` 的 `check_ready_with_runtime_variant()` 会检测到哈希不一致并提示 “The update changed larp_runtime.dll. Open the launcher and run setup again to update the executable and keep the texture packs”。按提示重跑 Native Setup（Prepare to Play / 预烘焙）即可：纹理包与源目录匹配会直接沿用，不会重新烘焙；只重做转换与依赖新运行时哈希的着色器步。全新目录直接使用汉化完整包不存在此问题。
- `release-manifest.json` 保留官方原样（版本 `0.9.1`、`shader_cache_epoch` `v090-1`、组件 commit 等不变，供启动器读取版本/缓存纪元与更新校验；其中 `files` 里的 3 个被替换文件哈希仍是官方值——启动器本地运行不校验该字段，只有“在线更新下载包”才会按新包自己的 manifest 校验）。