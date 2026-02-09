# Research 目录规范

本仓库所有研究资料必须放在：
- `research/<project>/...`

`<project>` 是同一个仓库内的“研究主题 ID”，要稳定、可长期复用。
示例：`normalization`、`rag-eval`、`query-engine`。

## 规范要求的文件

每个 project 应该有：
- `research/<project>/INDEX.md`（阶段索引，长期追加）

阶段索引条目应该能在 1 分钟内写完，只保存：
- 一行摘要（给人看）
- 指针（给 AI 回读源文件；优先 Git commit + path）

推荐的 `INDEX.md` 书写格式（可读且易解析）：

```md
### 2026-02-09 类型过滤验证通过，准确率+12%
commit: a83f2c9
- ptr: `git:a83f2c9:research/normalization/01_experiments/2026-02-09_type-filter/`
- ptr: `git:a83f2c9:research/normalization/01_experiments/2026-02-09_type-filter/notes.md`
- ptr: `git:a83f2c9:research/normalization/01_experiments/2026-02-09_type-filter/outputs/metrics.json`
```

## 建议目录结构

实验/POC 运行目录（一次运行一个目录）：
- `research/<project>/01_experiments/<YYYY-MM-DD>_<slug>/`

每次运行最小建议内容：
- `notes.md`（短笔记、关键判断、下一步）
- `outputs/`（至少一个输出文件）
- 可选：`README.md`（如何复现）

临时兜底目录（允许）：
- `research/<project>/_inbox/`

## 平常怎么用

随机性过程：
- 正常做事、正常 commit，不需要写阶段索引。

阶段性节点（保存核心进度）：
1. 确保关键产物在 `research/<project>/...` 下
2. commit 一次（这样指针可以用 `git:<commit>:<path>` 回读当时版本）
   - 如果你暂时不想 commit：也可以先保存，但指针会退化成 `file:`，并标记 `commit: uncommitted`（后续建议补一次 commit）
3. 对 AI 说：“保存阶段节点：<一句话摘要>（project=<project>）”
4. AI 会向 `research/<project>/INDEX.md` 追加一条索引（摘要 + 指针）

回忆/复盘：
- 你告诉 AI 你要复盘哪条阶段节点（日期/关键词）。
- AI 从 `INDEX.md` 读取指针，按指针读取源文件（以及当时 commit 内容），再基于来源总结复述。
