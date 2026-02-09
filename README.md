# TRO 操作说明（Index-First）

这套流程只解决两件事：
1. 你经常忘记之前做过什么，导致重复从零开始。
2. 没有规范导致目录越来越乱，找不到信息。

核心做法是：阶段性节点只保存“一行摘要 + 指针”，细节永远由 AI 按指针回读源文件或当时的 Git 版本再复述。

## 规范入口（必读）
- 执行规范正文：`ops/policy.md`
- 研究目录协议：`research/README.md`

Codex CLI 会自动加载 `AGENTS.md`，Claude Code 会自动加载 `CLAUDE.md`，两者都被要求遵守 `ops/policy.md`。

## 术语
- `<project>`：一个稳定的研究主题 ID，用作目录名，比如 `normalization`、`rag-eval`。
- 阶段性节点：值得保存的关键点（结果确认、做出决策、切换上下文）。
- 随机性过程：日常迭代、小修小改、小试验，不强制保存摘要。
- 指针（Pointer）：定位入口，优先 `git:<commit>:<path>`，其次 `file:`、`url:`、`repo:`。

## 你平常怎么操作（1 分钟闭环，只管阶段性）

### 1）随机性过程（不强制记录）
你正常工作即可：改代码、跑脚本、看论文、随手 commit 都行，不要求写索引。

### 2）阶段性节点（保存核心进度）
目标是 1 分钟内完成一次保存。

1. 把关键产物放到规范路径（尽量做到）
路径：`research/<project>/01_experiments/<YYYY-MM-DD>_<slug>/notes.md`
路径：`research/<project>/01_experiments/<YYYY-MM-DD>_<slug>/outputs/`（至少一个输出文件）
2. 尽量做一次 `git commit`
这样指针可以用 `git:<commit>:<path>`，未来不会因为改名/移动而腐烂。
3. 对 AI 说一句话触发保存
触发语：`保存阶段节点：<一句话摘要>（project=<project>）`
4. AI 会追加一条到 `research/<project>/INDEX.md`
格式见下一节。

如果你此刻不想 commit：
- 也可以保存，但指针会退化为 `file:`，并标记 `commit: uncommitted`，后续建议补 commit。

## INDEX.md 怎么写（推荐格式）

每条阶段性节点用一个块，靠 `###` 分隔，便于长期阅读与 AI 解析。

```md
### 2026-02-09 类型过滤验证通过，准确率+12%
commit: a83f2c9
- ptr: `git:a83f2c9:research/normalization/01_experiments/2026-02-09_type-filter/`
- ptr: `git:a83f2c9:research/normalization/01_experiments/2026-02-09_type-filter/notes.md`
- ptr: `git:a83f2c9:research/normalization/01_experiments/2026-02-09_type-filter/outputs/metrics.json`
```

说明：
- `commit:` 可以是 `a83f2c9`、`uncommitted` 或 `nogit`。
- 指针统一写成 `- ptr: `，指针本体用反引号包起来。

## 忘了怎么办（回读复盘）

你只需要告诉 AI 你要复盘哪条阶段节点：
- `帮我回读 <project> 里 2026-02-09 那条阶段节点`
- `帮我回读 <project> 里 “类型过滤” 相关的阶段节点`

AI 必须做的事（按 `ops/policy.md`）：
1. 先从 `research/<project>/INDEX.md` 找到对应条目。
2. 按条目里的指针读源文件。
3. 再复述给你当时做了什么、结论是什么、证据在哪、下一步是什么。
4. 每条结论至少引用一个指针作为来源，禁止凭空编造。

## 目录越来越乱怎么办（自然语言合规检查）

你直接对 AI 说：
- `检查合规`
- `目录是不是乱了`
- `帮我看看哪些研究文件放错地方了`

AI 必须输出：
- 哪些文件不合规（不在 `research/<project>/...` 下）
- 建议移动到的目标路径（或先放进 `research/<project>/_inbox/`）
- 哪些 project 缺 `INDEX.md`、缺实验目录、缺 `notes.md/outputs/`

默认只 WARN，不阻断；唯一默认可阻断的是“阶段索引条目没有任何指针”。

## 快速开始（手工创建一个 project）

PowerShell 示例：

```powershell
$p = "normalization"
New-Item -ItemType Directory -Force -Path "research/$p/01_experiments" | Out-Null
New-Item -ItemType Directory -Force -Path "research/$p/_inbox" | Out-Null
New-Item -ItemType File -Force -Path "research/$p/INDEX.md" | Out-Null
```

然后开始你的第一次实验目录：

```powershell
$run = "research/normalization/01_experiments/2026-02-09_type-filter"
New-Item -ItemType Directory -Force -Path "$run/outputs" | Out-Null
New-Item -ItemType File -Force -Path "$run/notes.md" | Out-Null
```

## 示例参考
- `research/_example/INDEX.md`
- `research/_example/01_experiments/2026-02-09_type-filter/notes.md`
- `research/_example/01_experiments/2026-02-09_type-filter/outputs/metrics.json`
- `research/_example/_inbox/raw_notes.md`
