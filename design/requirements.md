# TRO 需求梳理（落盘版）

本文档把你的真实需求从聊天中抽取成“可执行、可验收”的需求说明，用于指导后续实现与迭代。

## 1. 背景与痛点
你在做多项目并行的研发/研究（Research + Engineering + POC），周期长、经常中断、上下文容易丢失。现有大模型缺少长期项目级记忆，你也不希望每次都从零恢复思路。

核心痛点是 4 个“断层”：
1. AI 记忆断层：模型不知道上次做到哪里。
2. 过程断层：过程散落在聊天、草稿、临时脚本，难以追溯。
3. 文件断层：代码、数据、输出、结论没有统一落盘路径。
4. 版本断层：研究结论无法定位到 Git 版本与对应文件，无法回滚/复现/交接。

## 2. 总体目标（你要做成什么）
做一套本地可执行的 Traceable ResearchOps（TRO）体系，把“研究过程”变成可追溯资产：
- 可追溯：每个结论都能指到 Evidence（脚本/配置/数据/输出/报告的路径）与 Git Anchor。
- 可复现：POC/实验具备明确的复现入口与输出目录。
- 可续接：任何项目中断后可用一条命令恢复到“上次进度 + 下一步计划”。
- 可回滚：能定位到某个 commit/tag 作为认知版本锚点，回到某个点继续研究。
- 可交接：换人或换模型也能 100% 还原当时的依据与结论。

## 3. 核心原则（必须满足）
1. 规范即代码（Policy-as-Code）：研究过程、代码过程、POC 过程都必须按规范即时落盘，尽量避免事后整理。
2. Evidence-first：任何 Insight/结论都必须绑定 Evidence 路径或外部链接。
3. Git Anchored：关键结论必须绑定 Git Anchor（repo/branch/commit/tag + files）。
4. 命令驱动：你希望“一句命令触发规范化动作”，而不是手工做表格/写报告。
5. 多引擎可切换：Codex/Claude 都要支持，按你人工选择决定本次用哪个引擎执行。

## 4. 范围与优先级

### 4.1 MVP（必须先跑起来）
1. 固定协议：RIPER-G+（Goal/Insight/Progress/Evidence/Roadmap/GitAnchor + DecisionLog/Links）。
2. 固定路径：研究、实验、输出、记录必须落到可预测的目录结构。
3. 统一入口命令：`tro ...`
4. 引擎切换：`tro engine codex|claude`，默认 Codex；切换后本次命令全程只用该引擎，不做路由。
5. 记录落盘：`checkpoint/resume/poc-report/adr/milestone` 至少能生成 Markdown + JSON 两份产物。
6. 校验与提醒：违反规范必须提示；缺规范/目录骨架也必须提示你补齐或运行 `tro init`。
7. 可选自动触发：Git hooks opt-in 安装，TTY 环境提示确认后触发（非 TTY 跳过）。

### 4.2 暂不做（后续再加）
1. 可视化 Dashboard（Excel/时间线/依赖图）。
2. 云端服务化或团队权限体系。
3. 自动路由（系统自动选 Codex 或 Claude）。

## 5. 主要使用场景（你每天怎么用）
1. 开始/继续一个项目：用 `tro resume` 读取最近记录，得到“当前进度 + 下一步”。
2. 研究过程中即时落盘：按规范把 notes、脚本、输出写到固定路径下，不等事后整理。
3. 切换/中断前：`tro checkpoint` 生成结构化记录，补齐 Evidence 与 DecisionLog。
4. POC 跑完：把 outputs 放到规范路径下，`tro poc-report` 生成报告并绑定 Git Anchor。
5. 阶段稳定：`tro milestone` 产出里程碑说明，便于后续 tag/交接/派活。

## 6. 目录与落盘规范（最小要求）
### 6.1 项目目录（按 project 隔离）
`research/<project>/`

### 6.2 实验/POC 目录（每次运行一个目录）
`research/<project>/01_experiments/<YYYY-MM-DD>_<slug>/`

最小必备：
- `notes.md`：过程记录、失败原因、否决理由、关键决策（DecisionLog）。
- `README.md`：复现入口（如何运行、依赖、输入输出、参数）。
- `outputs/`：至少一个输出文件（指标、报告、日志、可视化等）。

可选但强烈建议：
- `prompts/claude.md`、`prompts/codex.md`：本次关键提示词/指令原样落盘，便于追溯“怎么让模型做的”。

### 6.3 RIPER-G+ 记录路径
`research/<project>/06_riper_records/YYYY-MM-DD_<slug>_<shortsha>.md`
同名 `.json` 一并生成。

## 7. 规范提醒与阻断策略（行为要求）
1. 违反规范：`tro` 必须指出违反项，并给出修复建议或下一步命令。
2. 缺规范/骨架：`tro` 必须提示缺少哪些文件/目录，并建议运行 `tro init` 生成。
3. 默认不阻断：先以提醒为主，保证你能持续执行。
4. 关键规则可配置为阻断：例如记录缺必填字段、Evidence 为空、在 Git 仓库却无法生成 Git Anchor。

## 8. 引擎与模型协作要求
1. 支持 Codex 与 Claude 两种引擎。
2. 人工切换引擎后，本次命令全程使用该引擎，不做自动路由。
3. 同一套协议约束必须注入到两边的执行上下文中，避免输出风格漂移。
4. 引擎若无法执行（命令不可用、失败），必须给出可操作的错误提示与下一步建议。

## 9. Git 集成要求（可追溯的底座）
1. 记录必须包含 Git Anchor：repo/branch/commit（可选 tag）与相关文件路径。
2. `checkpoint/resume/poc-report` 等命令应自动采集 Git 信息，减少手工输入。
3. Git hooks 可选安装，触发前必须确认，且不能破坏非交互流程。

## 10. 验收标准（你用来判断“能不能执行下去”）
1. 任意一个 Insight/结论都能在 30 秒内定位到 Evidence 路径与对应 commit。
2. 中断后能用 `tro resume` 在 1 分钟内恢复上下文并继续推进。
3. POC 目录具备可复现入口，其他人能按 README 跑出同类输出。
4. 规范缺失或被违反时，系统会提醒你补齐，而不是让问题沉默积累。
5. 日常负担可控：你的主动动作集中在“按目录写文件 + 运行 tro 命令”，而不是写大量总结。

## 11. 已确定的关键决策（截至目前）
1. 命令前缀：`tro`
2. 记录格式：Markdown + JSON 并存
3. 引擎默认：Codex
4. 引擎切换方式：`tro engine <name>`，切换后本次命令只用该引擎，不做路由
5. Git hooks：opt-in + TTY confirm
6. 脚本形态：PowerShell + Bash
7. 记录成本上限：单次记录 1 分钟内完成（优先保证可持续执行）

## 12. 执行模式（新增，保证可持续）
### 12.1 TRO-Lite（默认，1 分钟闭环）
目标：把日常记录成本压到 1 分钟内，保证你能长期坚持。

最小必做：
- `Progress`：当前做到哪里（1-2 句话）
- `Roadmap`：下一步做什么（1-3 条）
- `Evidence`：至少 1 个证据引用（路径或外链）
- `Git Anchor`：自动采集为主；无 Git 时允许 unknown，但必须写原因
- `DecisionLog`：至少 1 条关键决策/否决与原因（1 句话）

允许延后：
- `Research Goal`：项目级写一次即可，日常可复用
- `Insight`：允许先写“观察/假设”，里程碑再升级为“确认的 Insight”

### 12.2 TRO-Full（里程碑/突破时）
目标：在真正有突破或要交接/发布/回滚时，写全量 RIPER-G+，提高可复现与可追溯质量。
