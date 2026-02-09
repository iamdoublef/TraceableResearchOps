# TRO 本地落地计划（Index-First，分阶段）

## 简要摘要
你的核心问题是：
1) 经常忘记之前研究成功/失败，导致重复从零开始
2) 没有规范导致目录熵增，长期找不到信息

本计划把 TRO 从“结构化表单记录系统”收敛成更可持续的形态：
- 阶段性节点只保存“一行摘要 + 指针（路径/当时版本）”
- 细节永远由 AI 按指针回读源文件/当时版本再复述
- 目录规范用于抑制熵增，避免研究资料乱放

## 执行成本约束（硬约束）
- 阶段性保存必须控制在 1 分钟内完成。
- 随机性提交不要求总结；只管阶段性节点（保存核心）。

## 核心机制
### 机制 A：阶段索引（给人看）
- 每个 project 有一个固定索引文件：`research/<project>/INDEX.md`
- 每次阶段性节点追加一条 Index Entry（不写细节）

Index Entry 最小格式（建议）：
- `YYYY-MM-DD | <summary> | commit:<shortsha> | ptr:<path>`

可扩展格式（当需要多个指针）：
- 第一行同上
- 追加若干 `ptr:` 行（每行一个）

### 机制 B：指针回读（给 AI 用）
指针（Pointer）不是“解释”，只是“定位入口”。优先级：
1) `git:<commit>:<path>`：最稳，路径改了也能按当时版本取回
2) `file:<relative-path>`：临时允许，但有路径腐烂风险
3) `url:<link>`：论文/文档/issue 等外部证据
4) `repo:<remote>@<commit>:<path>`：POC 在另一个仓库时使用

回读原则：
- AI 的复盘必须先按指针读文件/当时版本，再总结
- 禁止只给结论不给来源；所有结论必须引用至少 1 个指针
- RIPER 只作为“AI 复盘时的输出组织框架”，不要求你当场填写表单

### 机制 C：目录约束（抑制熵增）
研究资料只允许落在协议路径下：
- `research/<project>/...`

每次实验/POC 目录约定：
- `research/<project>/01_experiments/<YYYY-MM-DD>_<slug>/`

最小必备（建议尽量做到）：
- `notes.md`：过程/关键判断/下一步（简短即可）
- `outputs/`：至少一个输出文件（指标/日志/报告/图等）

兜底目录（避免“随手乱放”）：
- `research/<project>/_inbox/`：临时材料只能先丢这里，后续整理归位

## 让 Codex/Claude 都遵守规范（规范注入）
目标：把规范放到两边“一定会读到”的入口，且只维护一份正文。

交付物（Phase 1 实现）：
- `ops/policy.md`：唯一规范正文（目录约束 + Index Entry 规则 + 指针规则 + 回读原则）
- `AGENTS.md`：Codex CLI 自动加载，强制引用 `ops/policy.md`
- `CLAUDE.md`：Claude Code 自动加载，强制引用 `ops/policy.md`

行为要求：
- 发现不合规（研究文档乱放、缺 INDEX、缺指针）必须提醒，并给出“移动到哪里/追加哪条索引”的具体动作

## 阶段划分与目标

### Phase 1 — 规范落盘与双端注入（先让系统“能坚持”）
目标：把“阶段索引 + 指针回读 + 目录约束”写成可执行规范，并让 Codex/Claude 强制遵守。

交付物：
- `ops/policy.md`
- `AGENTS.md`
- `CLAUDE.md`
- `research/README.md`（把目录协议写清楚，便于复制到新仓库）
- 项目文件规范（新增，写入 `ops/policy.md` + `research/README.md`）
  - 研究材料允许出现的位置（必须在 `research/<project>/...`，兜底 `research/<project>/_inbox/`）
  - 阶段索引文件固定：`research/<project>/INDEX.md`
  - 实验目录固定：`research/<project>/01_experiments/<YYYY-MM-DD>_<slug>/`
  - 最小必备文件：`notes.md`、`outputs/`（可选 `README.md`）
  - 指针规范：优先 `git:<commit>:<path>`，其次 `file:`/`url:`/`repo:`
- 校验协议（新增，不要求必须是命令）
  - 把“校验清单”写进 `ops/policy.md`，模型在两类场景必须自动执行并输出结果
  - 场景 1：你说“保存阶段节点：<摘要>”时，模型先做轻量校验（目录是否合规、指针是否可生成/可回读）
  - 场景 2：你说“检查合规/检查目录是否乱/帮我看看是否符合规范”时，模型按清单扫描并给出修复建议（移动到哪里、需要补哪些文件/指针）

验收：
- 你只需要给一句“保存阶段节点：<摘要>”，模型能自动在正确位置追加 `INDEX.md`，并包含可回读指针
- 你用自然语言说“检查合规”，模型能按规范清单指出不合规项并给出明确修复动作（默认 warn，不阻断）

### Phase 2 — 最小工具（把 1 分钟闭环自动化）
目标：把“采集上下文 + 生成索引条目 + 校验目录合规”自动化，减少你手工操作。

交付物（推荐最小命令集）：
- `tro init --project <name>`：生成 `research/<project>/` 骨架（幂等，不覆盖，只补缺）
- `tro save "<summary>" --project <name>`：阶段性保存（自动采集 commit、自动发现最新实验目录、追加 Index Entry）
- `tro status --project <name>`：列出最近 N 条阶段索引（快速扫一眼）
- `tro recall "<query>" --project <name>`：按索引匹配条目，按指针回读文件后复盘输出
- `tro validate --project <name>`：检查研究材料是否乱放、INDEX 是否缺失、指针是否缺失/不可读（默认 warn 为主）

约束：
- 不做自动路由；引擎由你人工指定（沿用 `tro engine <codex|claude>` 或在配置中固定）

### Phase 3 — 可选 Git hooks（只在阶段性节点时触发）
目标：把“提醒保存阶段节点”绑到自然动作上，但不打断工作流。

交付物：
- `tools/tro/install-hooks.ps1`
- `tools/tro/hooks/post-commit`

策略：
- 仅 TTY 下提示确认
- 建议仅在 commit message 含关键字时提示（例如 `stage:`），避免每次 commit 都弹窗

## 失败模式与处理策略
- 没有 commit：仍可保存 Index Entry，但指针退化为 `file:`，并提示尽快补 commit 以保证可回读
- 指针腐烂：优先采用 `git:` 指针；`tro validate` 对 `file:` 指针只 warn
- 目录乱放：`tro validate` 给出“把哪些文件移到 research/... 的建议路径”
- POC 在别的 repo：Index Entry 必须包含 `repo:` 或 `url:` 指针，否则提示补齐

## 测试与验收场景（以可持续为第一优先级）
1) 1 分钟内完成一次阶段性保存（`tro save` 或模型直接改 `INDEX.md`）
2) 忘了时能用 `tro status` 找到条目，并用 `tro recall` 复盘出当时做了什么和证据在哪
3) 长期使用后目录不崩：`tro validate` 能持续提醒“乱放/缺索引/缺指针”

## 关键默认值
- 阶段性保存是保存核心；随机性提交不强制总结
- 索引为每项目：`research/<project>/INDEX.md`
- 指针优先 `git:<commit>:<path>`
- 校验默认 warn，不阻断；唯一可升级阻断是“阶段索引条目没有任何指针”
