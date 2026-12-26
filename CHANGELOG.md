# Changelog

## 0.9.1-zh.1 — 2026-12-27

- **移植汉化到上游 v0.9.1**（v0.9.0 “Moonshot” 原生运行时架构 + hotfix），补丁 `v0.9.1/larp-more-better-zh-0.9.1.patch`（28 文件 +4,661/−93，在干净 `v0.9.1` 上 `git apply --check` 通过）。
- **启动器**：v0.8.1 的 i18n 框架与 1,496 条词典移植到重做后的启动器（三栏 Home、Native Setup 原生安装、9 标签页），新增 **1,029 条** 译文，共 **2,525 条**；手工解决 5 处 3-way 冲突（`gui.rs` 只读原因/释放旧 v0.5 缓存 toast、`legacy_cache.rs` 去掉已删除的 armed 逻辑、`mods_view.rs` 保留 0.9.1 写法、`paint.rs` 合并重复 `fit()` 为单一“先翻译再截断”实现）。
- **游戏内 F10（Modern）/ F9**：在 `crates/larp-core/src/zh_text.rs` 追加 45 条新文案（F10 Menu Style 经典/现代、路径追踪、Lite、独立 RTAO、全速率远景光追阴影、RT BVH 质量、Ultra+ (Tier 4)、旧版音频限制、投影/真实（默认）及多行警告、太阳阴影锐度及说明、F9 新 HUD 片段等），词典 **657 条**；模拟旧表模板匹配确认 `Engine field 0x…` 等运行时拼接串已被旧模板覆盖。
- **应对上游新增官方 i18n**：根目录 `locales/zh-CN.json`（489 条，供 F10 Classic 旧版 OG 菜单）保持上游原样，不覆盖；本补丁的 `launcher/locales/zh-CN.json` 与之无关。
- **改为 GitHub Actions 云端编译**（`.github/workflows/build-v0.9.1.yml`，`windows-latest`，Rust 1.98.1）：本地不装编译器，自动编译 3 个汉化二进制 `larp-launcher.exe`、`larp_runtime.dll`（x86-64-v3 dist）、`larp_runtime_znver5.dll`（release-znver5）；上游未修改的 `larp_hal.dll`、`larp-convert.exe`、`larp-baker.exe`、`larp-shader-baker.exe` 保持官方 v0.9.1 原版（`larp-convert` 会校验 HAL 固定 SHA-256 `66b97a85…`）。覆盖官方 `LarpMoreBetter-0.9.1.zip` 生成完整覆盖包与仅二进制包，并上传 artifacts / Release（tag `v0.9.1-zh*`）。
- 补丁含 1 处 Windows/clang-cl 构建兼容修复：`crates/larp-hle/build.rs` 剥离 `Path::canonicalize()` 返回的 `\\?\` 前缀（与上游 PR #520 修法一致），避免 clang-cl 编译内置 opus 时找不到 `x86/vq_sse.h`。
- **GitHub Actions 构建成功**（run 51985886289，约 48 分钟）：3 个汉化二进制编译通过；发现工作流顺带重编的 `larp_hal.dll` 未启用 `full-sga157`、与 `larp-convert` 固定的 HAL SHA-256 不符，会导致 Native Setup 报 `--readonly-text requires the matching Cut 10c HAL`。已改为保留官方未修改工具并重新打包，产出 `LarpMoreBetter-0.9.1-zh-full.zip`（原 235,420,881 B）与 `LarpMoreBetter-0.9.1-zh-binaries.zip`（原 36,091,152 B）。
- **修复启动器签名校验失败**：Windows runner 的 `core.autocrlf=true` 检出把内置 Ed25519 签名的 `launcher/compat/v0.6/index.sha256` 与 compat JSON 转成 CRLF，启动时报 `signature error: Verification equation was not satisfied`。工作流在检出前设置 `core.autocrlf=false` 并校验 fixture 全为 LF、摘要匹配；通过 launcher-only 模式重编启动器（`7fb00f3b…`），运行时哈希不变，产出 `LarpMoreBetter-0.9.1-zh-full.zip`（237,780,242 B）与 `LarpMoreBetter-0.9.1-zh-binaries.zip`（37,304,766 B），校验值见 `v0.9.1/NOTES.md`。
- 存档：`v0.8.1/` 的补丁、说明与预览图原样保留。

## 0.8.1-zh.2 — 2026-12-25

- **新增游戏内 F10 设置菜单与 F9 性能 HUD 简体中文汉化**（此前官方包 F9/F10 显示英文）：
  - 原因：上游根目录 `larp-ui` 的 `GlyphAtlas` 只打包 Inter（无 CJK 字形），`larp-ingame-ui`（F10）的标签/说明/选项/按钮/页脚多为硬编码英文未走 `i18n`；F9 性能面板只接了少数 `perf.*` 键标签。
  - 在 `crates/larp-core/src/zh_text.rs` 新增内置菜单词典（**612 条**精确映射 + `{0}` 占位符模板匹配 + `" · "` / `"  |  "` 分段匹配，含上游根目录 `zh-CN.json` 复用的 108 条词条），由 `larp_core::i18n::language() == "zh-CN"` 统一控制（跟随系统显示语言、F10 的 `Language` 选项即时生效，或 `LARP_LANGUAGE` 环境变量）。
  - 在根目录 `crates/larp-ui` 的 `Painter`（`measure` / `text` / `wrap` / `wrapped_height`）接入翻译与 CJK 断行避头规则，并在 `crates/larp-ui/src/text.rs` 增加微软雅黑等系统中文字体的 `fontdue` 回退渲染（不打包字体文件）。
  - F9 性能面板在 `overlay/perf.rs` 的 `span`/`right` 构造函数与 `overlay/painted/canvas.rs` 的 `Canvas::text` 接入 `tr_text`。
  - 新增集成测试 `crates/larp-ingame-ui/tests/zh_menu.rs`：无头渲染中文 HUD 与 F10 5 个标签页及高级模式（1920×1080 导出 PNG），并验证中文字形无缺失、英文模式正常回退。
- **启动器部分**与 `0.8.1-zh.1` 一致（词典 1,496 条、静态 CRT、`build.rs` 自动查找 `rc.exe`），重新统一打包为“启动器 + 内置菜单”完整覆盖 zip 与单文件 exe。
- 补丁整合为一个文件：`v0.8.1/larp-more-better-zh-0.8.1.patch`（27 个文件 +3,591/−96，替换原 `larp-launcher-zh-0.8.1.patch`）。
- 引擎按上游 `CREDITS.md` 官方参数编译：
  - `bin/larp.exe`：`RUSTFLAGS="-C target-cpu=x86-64-v3"` + `cargo build --profile dist --locked --target x86_64-pc-windows-msvc -p larp`（大小与 SHA-256 见 `v0.8.1/NOTES.md`）。
  - `bin/larp-znver5.exe`：`RUSTFLAGS="-C target-cpu=znver5"` + `cargo build --profile release-znver5 --locked --target x86_64-pc-windows-msvc -p larp`。
  - 启动器：`cargo build --locked --release --target x86_64-pc-windows-msvc -p larp-launcher`（Rust 1.98.1，`+crt-static`）。

## 0.8.1-zh.1 — 2026-12-23

- 首个发布：基于上游 `v0.8.1`（`82a3657a`）的桌面启动器 `larp-launcher.exe` 简体中文汉化。
- 沿用社区 PR #165（MCTimeRL）的 i18n 框架、CJK 字体回退与首批 591 条词条，重新移植到 v0.8.1 启动器代码，并补全 v0.8.1 新增界面，词典共 1,496 条。
- 修复 `build.rs`：自动查找 Windows SDK `rc.exe`，普通 PowerShell 下 `cargo build` 也能嵌入图标、PerMonitorV2 清单与 VERSIONINFO。
