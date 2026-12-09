---
name: oss-native-audit
description: 对指定品类的开源软件进行全网深度调研与源码级架构审计（默认面向 Windows 10/11 原生桌面软件），严格剔除 Electron/Tauri/WebView2 等浏览器套壳、不活跃或假开源项目，并按 4 个技术栈梯队输出核验报告。当用户要求调研、搜寻、对比或源码审计开源软件、寻找纯原生/非 WebView/低内存桌面工具，或提供目标品类与参考仓库发起开源项目排雷时触发。
---

# OSS Native Audit

对指定品类的开源软件执行全网地毯式检索与源码级架构交叉审计，确保筛选结果零漏网、零套壳、零误判，并按技术栈原生程度分梯队输出可复查的审计报告。

## When to Use

  - 用户指定某一软件品类（如 Windows Markdown 编辑器、原生中文输入法、文件管理器、剪贴板工具等），要求深度搜寻纯原生开源软件。
  - 用户给出 1 到 3 个参考 GitHub 仓库，要求沿同一标准挖掘同类非 WebView / 低内存 / 原生桌面替代品。
  - 用户要求对候选开源项目做源码级排雷（核验是否暗藏 WebView、正式版是否切到原生架构、是否真开源、Windows 是否真实可用）。

## Steps

### 1\. 解析调研参数与默认值

从用户输入中提取以下参数；未显式指定的项直接沿用默认值，无需反复追问：

  - **目标品类**（必填）：若用户未指明品类且无参考仓库，先简短追问目标品类。
  - **参考仓库**（选填）：1 到 3 个认可的 GitHub 仓库，留空则纯按品类搜寻。
  - **目标平台**：默认 `Windows 10/11`。
  - **核心功能/细分要求**：按用户声明执行（例如仅全拼、预览区零容忍 WebView、便携免安装等）。
  - **Stars 门槛**：默认主体 >= 100 Stars，同时单列少量未满 100 Stars 但架构极佳的纯原生潜力项。
  - **活跃度门槛**：默认最近一次代码提交在近 6 个月内（严格以当前系统日期为基准计算）。
  - **Release 要求**：默认优先近 6 个月内有正式版 Release；若仅有 alpha/beta 或正式版超半年，必须明确标注。
  - **形态限制**：默认只要专注该品类的独立软件，剔除多合一套件或综合工具箱。

### 2\. 全网多维检索（避免高星套壳淹没原生精品）

跳出单一关键词局限，覆盖以下两类渠道做地毯式搜寻：

1.  **GitHub 多维检索**：结合品类关键词、Topics，并按原生语言（Rust / C / C++ / C\# / Go / Zig / Dart / Kotlin）与原生框架（Win32 / Direct2D / WGPU / GPUI / Qt Widgets / WinUI 3 / WPF / Avalonia / Slint / Flutter 等）拆分检索。
2.  **技术社区交叉挖掘**：检索 X (Twitter)、Reddit、Hacker News、V2EX 及中文独立开发者社区，补齐刚起步或未打标准 Topic 的冷门原生项目。

### 3\. 执行硬性筛选红线

对初筛候选池逐条套用以下红线，不达标即记录剔除原因：

1.  **架构零套壳**：主界面必须为原生桌面渲染或系统原生框架，严禁 Electron、Tauri/WebView2、Wails、CEF、QtWebEngine、Neutralino 等浏览器内核壳子。
      - *品类特例核查*：对 Markdown 预览、富文本或 HTML 展示等容易暗藏 WebView 的品类，必须严格区分"纯原生自绘渲染"与"仅预览区局部按需嵌入 WebView"。后者必须显式标红说明；若用户核心要求对 WebView 零容忍，则直接剔除。
2.  **真实 Windows 可用**：剔除仅支持 macOS/Linux、Windows 端仍标为"待开发/实验性"，或构建脚本实际强依赖 Unix 库（如强制 DBus / GTK）导致 Windows 不可编译的项目。
3.  **真开源合规**：剔除闭源软件、仅文档或 Release 托管仓库、因授权系统隐藏关键源码的残缺仓库，以及非商用限制协议或含商业内购 SDK 的"源码可见"项目。
4.  **独立形态与活跃度**：严格执行形态限制与活跃度门槛，以当前日期为基准精准核对最近 commit 与 Release 时间线。

### 4\. 强制源码级独立审计（禁止轻信 README 和 Topics）

初筛完成后，拆分多个独立审计视角（优先开启 3 个并行子代理按梯队交叉核查），通过 GitHub 工具或页面抓取直接读取每个候选仓库的构建文件、源码目录与 Release 记录（如 `Cargo.toml`、`CMakeLists.txt`、`.vcxproj`、`.csproj`、`Directory.Packages.props`、`pubspec.yaml`、`go.mod`、`build.gradle.kts`、`LICENSE` 及最新 Release 日志），逐项验真：

1.  **基础元数据**：确认仓库真实存在，核对实时 Star 数、默认分支、最新 commit 日期、最新 Release 版本号、发布日期及是否为预发布版。
2.  **真实技术栈排雷**：查杀隐藏的 `src-tauri/`、`WebView2`、`QtWebEngine`、`CefSharp`、`flutter_inappwebview` 等依赖；重点核对"最新正式版 Release"是否已切换至原生架构，防止落入"开发分支在重写原生，但已发布正式版仍是旧版 WebView"的陷阱。
3.  **源码完整度与协议**：核查是否存在未公开的私有子模块、外置本地路径依赖、闭源预编译 DLL 或缺失 `LICENSE` 文件。
4.  **品类专属实况核对**：对比 README 宣传与源码实现，如实标注关键短板（例如输入法是否依赖外部闭源引擎、编辑器预览是否暗藏 WebView、加密或同步功能是否存在缩水或互斥限制）。

### 5\. 按规定格式输出审计报告

1.  **结论先行**：开头直接给出入选总数，以及本轮源码审计抓出的关键纠偏与避坑点，不写客套话。

2.  **按技术栈原生程度分 4 个梯队用表格呈现**：
    
      - **Tier 1（现代系统级语言 + 原生/GPU 自绘）**：Rust / Zig / Go 配合 GPUI、Direct2D、WGPU、Win32 或自研渲染管线。
      - **Tier 2（经典 C/C++ 原生体系）**：Win32 / Direct2D / MFC / WTL / Qt Widgets / Qt Quick（无 WebEngine）及原生系统框架（如 TSF 等）。
      - **Tier 3（Windows 生态托管/脚本原生）**：C\# .NET（WinUI 3 / WPF / Avalonia）或 AutoHotkey 等。
      - **Tier 4（非 WebView 跨平台自绘 + 未满百星原生潜力项）**：Flutter / Compose Desktop / Slint 等非 WebView 框架，以及未满 Stars 门槛但架构极佳的纯原生新项目。
      - 统一表格列：`项目（带可点击链接） | Stars | 最新 Release | 发布日期 | 实测架构与审计备注`

3.  **精简排除记录**：按剔除原因归类列出被排除的代表性高星项目（如 WebView 套壳、超期未更新、Windows 不可用、假开源、正式版仍为旧壳等），方便复查避坑。

4.  **纯链接汇总**：文末附一份按 `1, 2, 3...` 编号排列的最终入选项目 GitHub 纯链接清单，方便直接复制。

## Gotchas

  - **绝不凭 README 或 Topics 下结论**：不少项目 README 宣称"Native"或"Rust"，实际仍使用 Tauri/WebView2 或仅在未发布的开发分支重构；必须核查依赖清单与最新正式版 Release 产物。
  - **时间线锚定**：所有"近 6 个月"的活跃度与发布判断必须严格对照当前系统日期计算，避免凭印象误判。
  - **区分局部 WebView**：对于 Markdown / HTML 预览类软件，务必检查预览组件是否引入 WebView2 / QtWebEngine，并在备注中醒目标注或按要求剔除。
  - **并行核验防漏**：候选项目较多时，优先将候选池按梯队拆分给并行子代理独立读取构建文件与 Release 记录，再由主对话汇总去重。
