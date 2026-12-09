# OSS Audit Skills

一套面向 **Windows 原生、非 WebView、低内存开源桌面软件** 的 AI Agent Skills 组合，包含两个可独立运行、也可无缝串联的源码级审计技能：

1. **`oss-native-audit`** —— **全网发掘 + 架构排雷**：按品类做地毯式检索，剔除 Electron / Tauri / WebView2 等浏览器套壳、不活跃或假开源项目，按技术栈原生程度分 4 个梯队输出核验清单。
2. **`github-batch-audit`** —— **源码级深度评测 + 100 分量化排名**：接收一批 GitHub 仓库链接，绕过 API 限流直接抓取核心源码，通过 5 维度 × 20 分体系做客观打分与避坑排雷。

---

## 为什么做这两个 Skill？（第一性原理）

挑选开源桌面软件时，传统搜索方式有两个根本缺陷：

* **信息源失真**：GitHub 高星榜单常被 Electron / Tauri 套壳软件占据，真正轻量、低内存的纯原生项目（Rust / C++ / WinUI / Qt Widgets / Zig 等）极易被淹没。
* **宣传与实现脱节**：仅看 README 或 Topics 无法识别“开发分支重写原生但正式版仍是 WebView”“调用 `EmptyWorkingSet` 制造低内存假象”“剪贴板抓取链接导致隐私外泄/SSRF”等底层雷区。

因此，这套工作流把选型拆解为两个正交阶段：**先靠架构事实做减法（广度筛选），再靠源码实证做量化（深度裁决）**。

```
[目标软件品类 / 参考仓库]
          │
          ▼
  1. oss-native-audit      ──► 全网检索 + 构建文件验真 + 4 梯队输出纯链接清单
          │
          ▼
  2. github-batch-audit    ──► 免限流拉取源码树 + 5 维度源码审计 + 100 分量化总榜
          │
          ▼
    [最终安装决策]
```

---

## 仓库结构

遵循主流 Agent Skills 目录规范，每个 Skill 独立成目录，可直接导入或复制使用：

```text
oss-audit-skills/
├── README.md
├── LICENSE
├── oss-native-audit/
│   └── SKILL.md
└── github-batch-audit/
    └── SKILL.md
```

---

## Skill 详解

### 1. `oss-native-audit`（全网原生开源项目发掘与排雷）

* **定位**：解决“有哪些真正原生、活跃、Windows 可用的开源替代品？”
* **核心机制**：
  * **多维检索**：组合 GitHub 语言/原生框架（Rust / C++ / C# / Go / Zig / Direct2D / GPUI / WinUI 3 / Qt Widgets / Avalonia 等）与技术社区（HN / Reddit / V2EX / X）交叉挖掘。
  * **硬性红线**：严禁 Electron、Tauri/WebView2、Wails、CEF、QtWebEngine 等套壳；严格核验 Windows 真实可用性、真开源协议及近 6 个月活跃度。
  * **源码级验真**：直接检查 `Cargo.toml`、`CMakeLists.txt`、`.csproj`、`LICENSE` 及最新正式版 Release，识别“分支已重写但 Release 仍是旧壳”或“预览区暗藏 WebView”。
  * **输出结构**：按技术栈分 **Tier 1 ~ Tier 4** 四梯队表格 + 高星避坑排除清单 + 末尾纯 GitHub 链接清单（可直接喂给 `github-batch-audit`）。

### 2. `github-batch-audit`（批量 GitHub 仓库源码审计与 100 分量化打分）

* **定位**：解决“这批候选仓库里，谁的工程质量最高、谁在虚标内存、谁有安全隐患？”
* **核心机制**：
  * **免限流源码拉取**：利用 GitHub 网页 JSON 接口预拉取文件树，再定向读取关键 `raw.githubusercontent.com` 源码文件，避免触发 `api.github.com` 限流与风控。
  * **源码实证铁律**：所有扣分、亮点与红线必须落实到具体文件路径与代码实现。
  * **5 维度 × 20 分 = 100 分统一评分标准**：

| 维度 | 满分 | 核心核查点 |
| :--- | :---: | :--- |
| 1. 架构与技术栈选型 | 20 | 纯原生 vs 套壳、分层解耦、依赖健康度、Release 编译优化、协议合规 |
| 2. Win11 性能与内存占用 | 20 | 查杀 `EmptyWorkingSet` 假清理、事件驱动 vs 轮询、数据库调优、列表虚拟化 |
| 3. 核心功能与 Win11 适配 | 20 | 核心功能完备度、Mica/Acrylic 圆角、分屏 DPI、UIPI、热键与自启机制 |
| 4. 并发、内存安全与稳定性 | 20 | `unsafe`/FFI/Win32 资源释放（RAII/UAF/句柄泄漏）、锁粒度、OOM 护栏与防死锁 |
| 5. 隐私安全与工程维护 | 20 | 隐私排除标记、静默外发/SSRF、凭据加密（DPAPI）、更新签名校验、CI 与仓库卫生 |

---

## 安装与使用

### 方式一：作为 Agent Skill 导入（推荐）

将本仓库中的 `oss-native-audit/` 和 `github-batch-audit/` 目录复制到你所用 AI Agent 客户端对应的 Skills 目录中，或直接导入其中的 `SKILL.md` 文件。

```bash
git clone https://github.com/WhiCCX0/oss-audit-skills.git
```

* 支持按标准 `SKILL.md`（YAML frontmatter + Markdown 指令）加载的各类 AI 助手与 Agent 平台（如 Gemini Skills、Claude Code、Codex、Cursor 等）。

### 方式二：典型使用示例

#### 第一步：发掘候选项目
```text
@oss-native-audit 帮我调研 Windows 11 下纯原生开源剪贴板管理工具，要求零 WebView、低内存、近半年活跃。
```

#### 第二步：对候选项目做源码级量化打分
把上一步输出的 GitHub 链接清单直接粘贴进来：
```text
@github-batch-audit 对下面这批仓库做源码级批量审计和 100 分量化排名：
1. https://github.com/owner1/repo1
2. https://github.com/owner2/repo2
3. https://github.com/owner3/repo3
...
```

---

## 环境与适配说明

* 两个 Skill 均支持并行子代理协作（如 `oss-native-audit` 按梯队并行核查，`github-batch-audit` 每批 2 个仓库 × 5 维度并发审计）。
* 如果当前运行环境不支持子代理或本地 Bash 执行，可将其中对应的并行调度步骤降级为主对话串行读取 GitHub 文件完成，核心筛选红线与 100 分评分维度保持不变。

---

## License

本项目基于 [MIT License](./LICENSE) 开源，欢迎自由使用、修改与二次分发。
