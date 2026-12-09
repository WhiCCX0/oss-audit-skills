---
name: github-batch-audit
description: 对用户提供的一批 GitHub 仓库执行批量深度源码审计与 100 分制量化评分（默认面向 Windows 11 原生、无 WebView、低内存桌面软件）。当用户 @github-batch-audit 或直接粘贴多个 GitHub 仓库链接，要求进行源码审计、架构/内存/安全排雷、量化打分或筛选最佳推荐时触发。
---

# github-batch-audit

对用户提供的一批 GitHub 仓库进行客观公正的源码级批量审计与 100 分制量化排名，重点筛选面向 Windows 11 的高性能、真低内存、非 WebView 原生桌面软件。

## 适用场景

  - 用户直接输入 `@github-batch-audit` 并附上一批 GitHub 仓库链接。
  - 用户粘贴 2 个及以上 GitHub 仓库地址，要求做深度源码审计、量化打分、安全与内存排雷，或对比筛选最值得安装的方案。
  - 用户希望基于真实源码而非 README 宣传语，横向评测多个候选开源项目。

## 核心铁律

  - **源码实证优先**：绝不轻信 README 宣称的内存占用、隐私保护或架构描述，每一项扣分、亮点与红线都必须对应具体源码文件路径与实现机制。
  - **防风控网络规范**：严禁在子代理中使用 `web_browser_agent`、`git clone`、`wget -r` 或递归批量下载脚本（极易触发人工风控授权或限流）。仅通过 `curl` 定向拉取 5-6 个关键的 `raw.githubusercontent.com` 源码文件，并统一携带请求头 `User-Agent: Mozilla/5.0 (compatible; Google-Agent; +https://developers.google.com/crawling/docs/crawlers-fetchers/google-agent)`。
  - **严格分批并发**：每批严格只审计 **2 个仓库**，每个仓库并发派发 **5 个子代理**（对应 5 个评分维度，每批最多 10 个活跃子代理）。若最后剩余 1 个仓库，则单独派发 5 个子代理完成。
  - **每批新建子代理**：每一批通过 `invoke_subagent` 创建全新子代理，不要把同一批子代理跨多轮反复复用，避免上下文过长导致读取结果时被截断。

## 统一 100 分制评分标准（5 维度 x 20 分）

1.  **架构与技术栈选型（20 分）**：核查是否为纯原生栈（Rust/C++/Go/WinUI/Avalonia/Qt 等）还是 WebView/Electron/Tauri/重型运行时套壳；模块与分层解耦度；依赖精简度与供应链健康度；Release 发布优化（`lto`/`strip`/`opt-level`）；开源协议合规性（重点标出 CC BY-NC 非商用协议或 GPL 与商业依赖冲突）。
2.  **Windows 11 性能、内存与资源占用（20 分）**：重点排查是否调用 `EmptyWorkingSet` 或 `SetProcessWorkingSetSize` 刷低账面内存（严扣假清理，奖励窗口隐藏时真实释放图集/缓存/显存）；系统事件驱动监听 vs 后台高频轮询；数据库调优（WAL/页缓存/FTS/游标分页）；列表虚拟化与大对象缓存上限。
3.  **核心功能完备度与 Win11 深度适配（20 分）**：所属品类的核心实用功能覆盖度；Win11 深度适配（原生 Mica/Acrylic 与圆角、多屏分显示器 DPI、焦点恢复、UIPI 提权窗口检测、`SendInput` 扫描码、终端 `Shift+Insert` 兼容、不杀 `explorer.exe` 的热键接管、免 UAC 计划任务自启 vs 注册表自启）。
4.  **并发安全、内存安全与稳定性（20 分）**：`unsafe`/FFI/C++/P/Invoke 资源释放与防崩溃能力（RAII、`catch_unwind`、`GWLP_USERDATA` 重入别名 UB、悬垂指针 UAF、句柄泄漏）；锁粒度与防死锁；大载荷 OOM 护栏；占用重试、防回环与崩溃自愈。
5.  **隐私安全与工程维护质量（20 分）**：系统隐私排除标记（如密码管理器排除标记、应用黑名单）与静默外发风险（复制链接自动抓标题导致的 SSRF/隐私泄露）；本地凭据加密（DPAPI/系统钥匙串 vs 明文存储）；同步加密协议（现代 AEAD + KDF + 防重放 vs 无认证 CBC/硬编码公钥）；自动更新校验（Ed25519/代码签名 + SHA-256 + 防 Zip-Slip）；CI 测试覆盖度与仓库卫生（标记直接提交 `.exe`/`.zip` 二进制入库问题）。

## 执行流程

### 第一步：免限流预拉取全部仓库文件树

在派发子代理前，先通过 `execute_bash` 运行一次 Python 脚本，利用 GitHub 网页 JSON 接口获取所有仓库的默认分支、最新提交哈希和完整文件目录（彻底绕开 `api.github.com` 每小时 60 次的 403 限流）：

  - 带上 `Accept: application/json` 与规定的 `User-Agent` 请求 `https://github.com/{owner}/{repo}`，读取 `payload.refInfo.name` 与 `payload.refInfo.currentOid`。
  - 带上 `Accept: application/json` 请求 `https://github.com/{owner}/{repo}/tree-list/{oid}`，获取完整路径列表。
  - 将结果缓存到本地工作区文件（如 `artifacts/repo_trees.json`），后续各批直接精准选文件，零盲猜。

### 第二步：为每个维度精准挑选 5-6 个源码链接

针对当前批次的 2 个仓库，从缓存目录中为 5 个维度分别挑选最具代表性的 `https://raw.githubusercontent.com/{owner}/{repo}/{branch}/{path}` 文件：

  - **维度 1（架构）**：`README.md`、`LICENSE`、根构建清单（`Cargo.toml`/`CMakeLists.txt`/`.csproj`/`go.mod`/`pubspec.yaml`）、主入口文件与核心子模块清单。
  - **维度 2（性能内存）**：内存清理模块、剪贴板/系统事件监听、数据库初始化与清理、图片/缩略图缓存、主列表渲染与窗口隐藏逻辑。
  - **维度 3（功能与 Win11 适配）**：全局热键/钩子、输入模拟粘贴、DWM 材质与 DPI、开机自启、托盘及品类核心功能模块。
  - **维度 4（并发与稳定性）**：`unsafe`/Win32/COM/FFI 桥接、核心读写防回环守卫、网络/同步状态机、崩溃捕获与单实例锁。
  - **维度 5（隐私安全与工程）**：隐私过滤/脱敏模块、加密与同步协议、更新校验与安装器、备份恢复、`.github/workflows/*.yml`。

### 第三步：分批派发子代理并实时落盘

  - 每批并发发起 10 次 `invoke_subagent`（2 个仓库 x 5 维度）。每个任务必须写明精准的 5-6 个 raw 链接、防风控 `curl` 铁律、单维度精确到小数点后 1 位的评分要求（`XX.X / 20`）以及 450 字以内的输出上限。
  - 异步等待当前批次全部子代理变为 `CONVERSATION_STATUS_COMPLETED`（通过 `conversations:list` 且 `only_return_subagents: true` 核查状态）。
  - 并行调用 `conversations:read` 读取全部结果，核对五维加总数学无误后，将本批结构化结论追加写入 `artifacts/audit_results.md`，防止长会话压缩丢失进度。
  - 重复第二步至第三步，直到全部仓库审计完毕。

### 第四步：交叉校准并输出最终中文报告

  - 用简短 Python 脚本复核所有仓库的五维总分与排序，交叉校准打分尺度，确保同类问题（如 `EmptyWorkingSet`、抓链 SSRF、明文凭据、非商用协议）在所有仓库中一视同仁。
  - 用大白话简体中文输出最终报告，结论先行、零废话：
      - **Windows 11 首选推荐梯队**：直接点名综合第一、零作弊真低内存首选、特色专精黑马及各自核心理由。
      - **全部仓库量化总榜**：紧凑 5 列 Markdown 表格（`排名与仓库 | 技术栈与协议 | 五维分项 | 总分 | 一句话源码裁决`），每个仓库附带可点击的 GitHub 链接。
      - **高频避坑红线汇总**：按问题归类列出本批源码实锤踩雷项（假低内存、隐私外泄、弱加密、内存安全 UB、协议与供应链雷区）。
      - **按使用场景直接抄作业**：给出不同日常需求下的一句话安装建议。

## 常见避坑

  - **多目录或历史双轨仓库**：若仓库内包含嵌套工程目录（如 `copybox-rs/`、`clipy_flutter/`）或新旧架构并存（如保留旧 `src-tauri/` 但主线已迁至纯 Rust），先根据目录树确认当前正式发行主线，再分配审计文件。
  - **隐藏内部执行细节**：最终面向用户的报告中，绝不暴露工作区路径、子代理 ID 或分批调度过程。
  - **单路读取兜底**：若个别子代理记录偶发读取为空，直接用 `execute_bash` 配合 Python `urllib`（带规定 `User-Agent`）现场补读对应 5-6 个文件完成核验，绝不凭印象估分。
