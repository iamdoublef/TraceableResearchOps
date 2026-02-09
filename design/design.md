# TRO 方案设计（落盘版）

本文档描述 Traceable ResearchOps（TRO）的整体设计，用于指导实现。与 `design/requirements.md` 对齐需求，与 `design/plan.md` 对齐阶段交付。

## 1. 设计目标
- 规范即代码（Policy-as-Code）：研究过程、代码过程、POC 过程都按固定协议与路径即时落盘。
- Evidence-first：每个 Insight/结论都能指向证据（脚本/配置/数据/输出/报告的路径或外部链接）。
- Git Anchored：关键结论绑定 Git Anchor（repo/branch/commit/tag + files），可追溯/可回滚/可交接。
- 命令驱动：你日常只做少量命令与补充信息，其余由脚本完成。
- 多引擎可切换：支持 Codex/Claude，人工切换后本次命令只用该引擎，不做自动路由。

执行成本约束（新增）
- 单次日常记录必须控制在 1 分钟内完成。
- 默认采用 TRO-Lite；TRO-Full 只在里程碑/突破/交接时启用。

## 2. 非目标（本阶段不做）
- Dashboard/可视化（Excel/时间线/依赖图）不在 MVP。
- 云服务化、团队权限体系不在 MVP。
- 自动路由（系统自动选引擎）不在 MVP。

## 3. 系统边界
- 运行环境：本地仓库内执行（Windows PowerShell 为主，兼容 Bash）。
- 数据落盘：全部写入仓库内固定路径，便于 Git 管理与复制到新仓库。
- 依赖：外部只依赖本地可用的 `codex`/`claude` CLI 与 `git`。

## 4. 核心组件与文件

### 4.1 规范层（协议与约束）
- `ops/policy.md`
  - 定义 RIPER-G+ 字段与必填规则
  - Evidence 规则（至少一个可定位路径或外部链接）
  - Git Anchor 规则（在 Git 仓库中必须可读 branch/commit）
  - 路径规范（research 目录协议）
  - 校验规则等级（warn/error）和默认阻断策略

- `ops/schema/riper-g-plus.json`
  - 机器可校验的 JSON schema（必填字段、类型、枚举、格式）

- `ops/agents/codex.md`、`ops/agents/claude.md`
  - 面向不同引擎的执行约束
  - 强制输出自检清单（缺字段、Evidence 不可定位、Git Anchor 缺失、路径不合规）
  - 禁止编造指标、文件、命令结果（无法确认则标记 unknown 并提示下一步）

### 4.2 模板层（prompt 与输出模板）
- `ops/prompts/checkpoint.md`
- `ops/prompts/resume.md`
- `ops/prompts/poc-report.md`
- `ops/prompts/adr.md`

这些 prompt 不承担“策略”，策略全部放到 `ops/policy.md` 与 `ops/agents/*.md`。prompt 只负责“本次命令的任务说明与输出格式”。

### 4.3 工具层（命令入口）
- `tools/tro/tro.ps1`：主入口（PowerShell）
- `tools/tro/tro.sh`：兼容入口（Bash）
- `ops/tro.config.json`：引擎命令模板配置
- 本地状态目录：`.tro/`
  - `.tro/engine`：当前引擎（`codex` 或 `claude`）
  - `.tro/context.md`：本次命令的上下文（临时）
  - `.tro/last_project`：最近使用的 project（可选，便于默认值）

### 4.4 研究资产目录（协议路径）
- `research/<project>/`
- `research/<project>/01_experiments/<YYYY-MM-DD>_<slug>/`
  - `notes.md`：过程/决策/失败原因
  - `README.md`：复现入口（如何跑、依赖、输入输出、参数）
  - `outputs/`：输出（指标、报告、日志、图等）
  - 可选：`prompts/claude.md`、`prompts/codex.md`：本次关键指令原样落盘
- `research/<project>/06_riper_records/`：结构化记录落盘目录
- `research/README.md`：目录协议说明（项目内的“标准操作方式”）

## 5. 数据模型（RIPER-G+）

## 5A. 双模式设计（新增）
### 5A.1 TRO-Lite（默认，1 分钟闭环）
字段策略：
- `research_goal`：项目级写一次即可，日常允许复用或留空（由工具从项目配置/最近记录填充）。
- `insight`：允许写“观察/假设”，不要求事后正确；里程碑再升级为“确认的 Insight”。
- `progress`：必填，1-2 句话。
- `roadmap`：必填，1-3 条。
- `evidence`：必填，至少 1 个证据引用（路径或外链）。
- `git_anchor`：尽量自动采集；无法采集时允许 unknown，但必须写原因。
- `decision_log`：必填，至少 1 条，1 句话。
- `links`：可选，能自动补则补，补不了不阻断。

校验策略：
- 默认以 warn 为主，除非 `evidence` 为空可升级为 error。

### 5A.2 TRO-Full（里程碑/突破/交接）
字段策略：
- 完整 RIPER-G+ 全字段必填（按 schema）。
- Evidence 推荐采用 `git:<repo>@<commit>:<path>` 形式，降低路径腐烂风险。

校验策略：
- 关键违规可升级为 error 并阻断（字段缺失、Evidence 无法定位、Git Anchor 缺失等）。

### 5.1 必填字段（Markdown 与 JSON 同步）
- `project`
- `date`（YYYY-MM-DD）
- `research_goal`
- `insight`
- `progress`
- `evidence`（列表或文本，但必须包含至少一个可定位路径或外部链接）
- `roadmap`（列表）
- `git_anchor`
  - `repo`（可选，如果本地无法解析则 unknown）
  - `branch`
  - `commit`
  - `tag`（可选）
  - `files`（本次相关文件路径列表）
- `decision_log`（必须包含至少一条“做了什么选择/否决了什么/原因”）
- `links`（引用的历史记录、实验目录、外部链接）

### 5.2 命名与落盘规则
- 记录路径：
  - `research/<project>/06_riper_records/YYYY-MM-DD_<slug>_<shortsha>.md`
  - 同名 `.json`
- `<slug>`：
  - 从本次主题或命令参数生成
  - 仅允许 `[a-z0-9_-]`，其他字符归一化为 `_`
- `<shortsha>`：
  - 取 `git rev-parse --short HEAD`
  - 非 Git 仓库则使用 `nogit`

## 6. 命令设计（CLI 规格）

### 6.1 总体原则
- 不做自动路由，所有命令都使用当前引擎。
- 引擎切换是显式动作：`tro engine <codex|claude>`。
- `tro` 的职责是：
  - 采集事实上下文（Git、路径、最近记录、POC 输出）
  - 生成 context（写入 `.tro/context.md`）
  - 调用引擎生成草案
  - 校验输出（字段、Evidence、Git Anchor、路径合规）
  - 落盘（md + json）
  - 如违规，明确提示如何修复；关键违规可阻断

### 6.2 子命令清单与行为
- `tro engine <codex|claude>`
  - 写 `.tro/engine`
  - 输出当前引擎

- `tro init --project <name>`
  - 创建 `research/<project>/` 目录骨架
  - 初始化实验模板（例如 `01_experiments/.template/` 或提供模板文件拷贝）
  - 初始化 `research/<project>/06_riper_records/`
  - 幂等：重复执行不覆盖已有内容，只补缺

- `tro validate --project <name>`
  - 扫描是否存在 `ops/policy.md`、`ops/agents/*.md`、`ops/schema/...`
  - 扫描研究目录骨架是否存在
  - 对最近一次实验目录做最小检查：`notes.md`、`README.md`、`outputs/`
  - 输出 warn/error 列表
  - exit code：
    - 0：无 error（可有 warn）
    - 2：存在 error

- `tro checkpoint --project <name> [--slug <slug>]`
  - 采集 Git 上下文（branch/commit/diff files）
  - 发现最近一次实验目录（按时间排序）并列出相关路径
  - 拼接 context + policy + agent 约束 + prompt
  - 调用引擎生成 RIPER-G+ 记录
  - 校验并落盘

- `tro resume --project <name>`
  - 读取 `research/<project>/06_riper_records/` 最近一条记录
  - 输出续接包（当前进度、下一步 Roadmap、关键 Evidence 与路径）
  - 如无记录：明确提示先 `tro checkpoint` 或从 `tro init` 开始

- `tro poc-report --project <name> --poc-path <path>`
  - 读取 `<path>` 下的 outputs（例如 metrics.json/report.md/logs）
  - 生成 POC 报告（md + json），并写入 RIPER-G+ 记录或作为 links/evidence 引用
  - 必须包含“如何复现”与“输出位置”

- `tro adr --project <name>`
  - 用于记录关键设计/技术决策（Decision Record）
  - 输出 `docs/adr/` 或 `research/<project>/05_insights/`（具体路径在 policy 中定）

- `tro milestone --project <name>`
  - 汇总阶段性成果，输出里程碑说明（用于 annotated tag 的草稿）

### 6.3 通用参数
- `--yes`：跳过确认提示（非交互场景使用）
- `--dry-run`：只打印将执行的动作与将写入的路径，不写文件、不调用引擎
- `--no-confirm`：本次不弹确认（但仍执行写入）

## 7. 上下文采集（事实来源）
`tro` 必须尽量基于“事实”构造上下文，减少幻觉空间：
- Git：
  - branch：`git branch --show-current`
  - commit：`git rev-parse HEAD` 与 short sha
  - changed files：`git diff --name-only`（可加 `--staged`）
  - repo URL：尽量从 `git remote -v` 解析（失败则 unknown）
- 文件系统：
  - 最近一次实验目录（按 `research/<project>/01_experiments/` 下目录时间或命名排序）
  - outputs 列表与关键文件（metrics/report/log）
- 历史记录：
  - 最近一条 RIPER-G+（按文件名时间或 mtime）

上下文写入：`.tro/context.md`（便于调试和追溯）。

## 8. 校验与提醒（规范执行机制）

### 8.1 校验分级
- warn：不阻断，但必须提示用户补齐（例如缺 `prompts/codex.md` 这类可选项）
- error：默认可配置为阻断（例如缺必填字段、Evidence 为空、Git Anchor 缺失）

### 8.2 最小规则集（建议 MVP 先固定 8 条）
1. `ops/policy.md` 存在
2. `ops/agents/<engine>.md` 存在
3. `research/<project>/` 存在，否则提示 `tro init`
4. 最近实验目录存在 `notes.md`
5. 最近实验目录存在 `README.md`
6. 最近实验目录存在 `outputs/` 且至少 1 个文件
7. 记录必填字段齐全（按 schema）
8. Evidence 至少 1 个可定位路径或外链

（补充）TRO-Lite 与 TRO-Full 的规则差异必须写入 `ops/policy.md`，并由 `tro validate` 按模式选择校验等级。

### 8.3 “缺规范”的处理
如果发现规范文件/目录骨架不存在，`tro` 不应沉默失败：
- 明确指出缺失项
- 给出补齐方式：创建文件/目录或运行 `tro init`

## 9. 引擎集成设计（Codex/Claude）

### 9.1 配置驱动
`ops/tro.config.json` 提供两个引擎的命令模板：
- `codex_cmd`
- `claude_cmd`
- `policy_file`（默认 `ops/policy.md`）
- `agent_dir`（默认 `ops/agents`）
- `prompt_dir`（默认 `ops/prompts`）

### 9.2 输入方式（避免引号地狱）
建议使用临时文件传参：
- 拼接后的“最终输入”写入 `.tro/input.md`
- 引擎命令读取该文件并输出到 stdout
这样 PowerShell/Bash 两端都更稳定。

### 9.3 输出约束
- 引擎输出必须包含：
  - Markdown 版记录（人可读）
  - JSON 版记录（机器可校验）
  - 自检清单（列出缺失项与需要用户补充的事实）
- 如果引擎无法确认的事实（例如未运行命令得到的指标），必须标记 unknown，并提示你提供证据或运行步骤。

## 10. Git hooks 设计（opt-in）

### 10.1 安装与位置
- `tools/tro/install-hooks.ps1` 把 hooks 拷贝到 `.git/hooks/`
- hooks 只作为提示器，不应破坏提交/推送

### 10.2 行为
- `post-commit`：
  - 如果是 TTY：询问是否运行 `tro checkpoint`
  - 非 TTY：直接跳过
- `pre-push`：
  - 如果是 TTY：询问是否运行 `tro milestone` 或 `tro validate`
  - 非 TTY：跳过

## 11. 典型工作流（你实际怎么用）
- 开始/继续：`tro resume --project X`
- 研究进行中：按目录协议把 notes/outputs/README 落盘
- 切换/中断：`tro checkpoint --project X`
- POC 完成：`tro poc-report --project X --poc-path research/X/01_experiments/...`
- 阶段稳定：`tro milestone --project X`

## 12. 安全与信息边界
- 默认不自动上传大文件内容给模型（只提供路径清单与少量摘要），避免泄露与成本失控。
- 禁止把密钥写入 `notes.md`、context 或输出；如发现疑似密钥，`tro validate` 应提示移除或加入 `.gitignore`。
