# vibe-infra

> **Agent 原生的 AI 基础设施（Skills, Commands, Agents, Prompts）版本管理、按需选择与生命周期协议**
>
> **中文文档** | [English Documentation](README.md)

---

## 解决的问题

在团队协作中，分散管理的 Skills、Commands、Agents 和 Prompts 面临分发困难、全量灌入冗余、宿主环境割裂以及 Provider 维护负担过重等问题：

| 维度 | 传统方式 | vibe-infra 规范方案 |
| :--- | :--- | :--- |
| **分发与升级** | 开发者手动复制文件；上游更新时存量工程无法同步升级。 | **声明式清单与版本锁定**：`vibe.json` 声明追踪意图（默认 `latest`），`vibe.lock` 锁定精确 Tag 与 Commit，基于 Git Tag 差分升级。 |
| **Base 优先与零样板负担** | 每个 Infra 作者都要重复编写超长安装提示词，手动判断 Base 是否安装、写审计与锁文件步骤。 | **通用提示词集中 + README 驱动推荐**：通用安装/初始化/升级协议集中在 `vibe-infra`（`lifecycle/`），安装任意 Infra 自动先装 Base；Provider 只需维护好 `README.md` 与 frontmatter（高级场景才按需扩展 `lifecycle/`）。 |
| **大批量能力按需选择** | 安装或更新包含大量 Agents/Commands/Skills 的 Infra 时全盘灌入，缺少筛选体验。 | **交互式能力选择**：自动读取 frontmatter 描述、关联绑定配套 `prompts/`、结合项目技术栈给出推荐，在初次安装与后续升级新增能力时均支持交互勾选。 |
| **升级信息感知** | 升级仅看原始 Diff，容易遗漏破坏性变更、迁移指引与新增能力说明。 | **完整 Release 信息摄取**：无论单版本还是跨多版本升级，均按时间顺序完整阅读全部 GitHub Release Notes 与 Changelog，提炼变更摘要、迁移步骤与新增能力。 |
| **多宿主适配与归位** | 主流 AI 编程工具配置目录与 frontmatter 规范各异；Provider 容易把 Base 混入导出目录。 | **宿主自适应与清晰归位**：自动识别宿主（有歧义时主动询问）；`base` 始终安装至本地宿主目录（Provider 仓库亦然），保持导出资产纯净。 |
| **多源冲突** | 覆盖写入破坏本地规则，或产生多层嵌套目录。 | **平铺布局与语义融合**：同名规则由 Agent 语义合成，本地业务意图绝对优先，零机器注释污染。 |
| **注销清理** | 废弃规范时难以区分上游段落与本地修改，易误删或残留配套模板。 | **语义减法**：基于 `vibe.lock` Commit 锚点精准清理未修改资产及关联 `prompts/`，保留本地定制。 |
| **配置安全** | 引入未知规则或安装引导存在凭据窃取与静默执行隐患。 | **供应链安全前置审查**：同时审查接入资产、升级 Diff 与 Provider `lifecycle` 提示词，拦截凭据访问、破坏性命令、静默外连与提示词注入。 |

---

## 工作原理

vibe-infra 无需安装外置 CLI 二进制工具，工程内的本地 AI Agent **自身即为包管理器执行引擎**：

```mermaid
flowchart TD
    subgraph Upstream ["上游 Infra 仓库 (Git Tags)"]
        BaseInfra["seho-dev/vibe-infra (Base)<br/>通用 lifecycle/ 与 commands/"]
        ProviderInfra["任意 Provider Infra (如 my-vibe-infra)<br/>领域资产 + Tagged README（可选 lifecycle/）"]
    end

    subgraph AgentEngine ["本地 AI Agent (执行中枢)"]
        BaseFirst["1. 自动确保 Base 就绪与宿主识别"]
        Ground["2. 摄取 Tagged README、Lifecycle 提示词与完整 Release Notes"]
        Audit["3. 供应链安全前置审查"]
        Select["4. 交互式能力选择 (带描述 + 技术栈推荐)"]
        Merge["5. 扁平语义融合与配套 Prompts 自动联动"]
        Lock["6. 更新清单 (vibe.json) 与语义锁 (vibe.lock)"]
    end

    subgraph Workspace ["消费端工程 / 提供者仓库"]
        Manifest["vibe.json (role、追踪意图、includes/excludes)"]
        Lockfile["vibe.lock (锁定精确 Tag 与 Commit SHA)"]
        TargetDir["本地宿主原生目录 / 根目录导出资产"]
    end

    BaseInfra -->|"通用协议"| BaseFirst
    ProviderInfra -->|"Tag / README / 资产"| Ground
    BaseFirst --> Ground
    Ground --> Audit
    Audit --> Select
    Select --> Merge
    Merge --> Lock
    Lock --> Manifest
    Lock --> Lockfile
    Merge --> TargetDir
```

---

## 快速开始

所有详尽的 AI 执行协议均已独立沉淀在 `lifecycle/` 提示词文件中，无需在 README 中复制冗长的多步骤模板。只需向 AI 编程工具（Claude Code、OpenCode、Cursor、Antigravity、Codex 等）发送一行自然指引：

### 1. 消费端工程：初始化 Base 或直接安装任意 Infra

- **仅初始化 Base Infra**：

  ```markdown
  请严格按照 https://github.com/seho-dev/vibe-infra/blob/main/lifecycle/install.md 在当前工程初始化 vibe-infra。
  ```

- **直接安装任意第三方 Vibe Infra（即使当前工程从未接入过 vibe-infra）**：

  ```markdown
  请严格按照 https://github.com/seho-dev/vibe-infra/blob/main/lifecycle/install.md 将 <目标-infra-仓库地址> 安装到当前工程。
  ```

  > 安装任意第三方 Infra 时，协议会自动优先补齐 `base`、执行供应链安全审查、读取目标 Tag 的 `README.md` 与资产 frontmatter 展示带描述与技术栈推荐的能力清单、平铺融合选中资产及配套 `prompts/`，并在报告中只读探测 README 推荐的配套工具及附上对应 Tag 的 `README.md` 链接。

### 2. 提供者仓库：初始化并制作你自己的 Infra

将一个仓库初始化为合规的 Vibe Infra 提供者仓库（`role: "provider"`）：

```markdown
请严格按照 https://github.com/seho-dev/vibe-infra/blob/main/lifecycle/init-provider.md 将当前仓库初始化为 vibe-infra 提供者仓库。
```

> `base` 工具链会干净地安装在你的本地宿主目录中，仓库根目录的 `skills/`、`commands/`、`agents/`、`prompts/` 仅存放你对外分发的资产，并可按需一键接入自动化 GitHub Release CI（`.github/workflows/release.yml` 与 `.releaserc.json`）。

### 3. 日常指令速查

初始化完成后，工程原生支持以下生命周期指令：

| 指令 | 核心动作 | 典型场景 |
| :--- | :--- | :--- |
| **`/vibe-add [url]@[tag]`** | 确保 Base ➔ 认知与审计 ➔ 交互选择能力 ➔ 扁平融合 ➔ 记录 Lock | 引入新 Infra（默认声明 `latest` 意图，亦支持 `@<tag>` 锁定），或对已安装 Infra 重新调整启用的能力项。 |
| **`/vibe-sync [name]`** | 优先同步 Base ➔ 完整阅读 Release Notes ➔ 审计 ➔ 勾选新增能力 ➔ 语义合并 | 升级全部（或指定）依赖；完整阅读单/跨版本 Release 信息，并在上游新增能力时交由用户选择。 |
| **`/vibe-remove [name]`** | 安全校验 ➔ 锚定 Commit 基线 ➔ 语义减法（含配套 Prompts） | 安全注销指定依赖，精准清理未修改资产并保留本地定制。 |

---

## 核心规范与生命周期协议

- **[prompts/shared-concepts.md](prompts/shared-concepts.md)**：全部核心公理与协议的单一事实源：
  - **清单准入与角色分离**：`vibe.json`（`consumer` / `provider`）、`latest` 意图与 `vibe.lock` 快照分离，以及可选 `lifecycle` 声明。
  - **Base 优先与 README 主动透出**：通用协议归 `vibe-infra` 维护；AI 自动从目标 Tagged `README.md` 与 frontmatter 推导技术栈建议、只读探测推荐配套工具并在报告中附带 README 链接（高级编排才按需扩展 `lifecycle/`）。
  - **能力发现与交互选择**：按能力单元分组（`skills/`、`commands/`、`agents/`）、提取 frontmatter 描述、自动绑定配套 `prompts/`、基于项目技术栈推荐，并通过 `includes`/`excludes` 持久化选择。
  - **完整 Release 信息摄取**：无论单版本还是跨多版本升级，完整时序阅读全部 Release Notes 与 Changelog，精准识别破坏性变更、迁移步骤、重命名、废弃项与新增能力。
  - **宿主识别与纯净归位**：`base` 始终归位本地宿主目录；平铺自然 Markdown、零机器标记、本地业务意图绝对优先。
  - **供应链安全审计与语义减法**：接入资产、升级 Diff 与 `lifecycle` 提示词均强制前置审计；基于基线 Commit 安全卸载。
- **[lifecycle/install.md](lifecycle/install.md)**：通用消费端初始化与直接安装任意第三方 Infra 的执行协议。
- **[lifecycle/init-provider.md](lifecycle/init-provider.md)**：Provider 仓库初始化、资产描述规范与自动化发版 CI 配置协议。

---

## 推荐的 Vibe Infra

基于 vibe-infra 规范构建的参考基础设施仓库：

- [seho-dev/my-vibe-infra](https://github.com/seho-dev/my-vibe-infra) — 零样板示范 Provider 仓库，提供 `best-practices`、`pragmatic-interaction-design`、`refactor`、`/code-review`、`/change-report`、`doc`/`test` 专属 Agent，完全依托 `README.md` 与 frontmatter 驱动能力选择与 `codegraph` 工具推荐。

---

## 目录结构

```text
vibe-infra/
├── .github/
│   └── workflows/
│       └── release.yml          # GitHub Release 自动发布工作流
├── .releaserc.json              # 语义化发布规则配置
├── commands/
│   ├── vibe-add.md              # /vibe-add 管道定义（分发至宿主目录）
│   ├── vibe-sync.md             # /vibe-sync 管道定义（分发至宿主目录）
│   └── vibe-remove.md           # /vibe-remove 管道定义（分发至宿主目录）
├── lifecycle/
│   ├── install.md               # 通用消费端初始化与第三方 Infra 直装提示词
│   └── init-provider.md         # Provider 仓库初始化提示词
├── prompts/
│   └── shared-concepts.md       # 规范核心公理与详细协议（分发至宿主目录）
├── schema.json                  # vibe.json 校验 Schema
├── lockfile.schema.json         # vibe.lock 校验 Schema
├── vibe.json                    # Base Infra 声明清单 (role: provider)
├── LICENSE                      # MIT 开源协议
├── README.md                    # 英文文档
└── README.zh-CN.md              # 中文文档（本文档）
```

---

## 许可证

[MIT](LICENSE) © 2026 seho-dev
