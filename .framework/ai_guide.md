# AI框架指南

## 用户指令

| 指令 | 动作 |
|-----|------|
| "整理文档" | 读取 `records/pending/` 新记录，生成草稿到 `records/drafts/` |
| "确认" | 读取 `records/drafts/` 草稿，归档到 `docs/` 对应分类 |

## 分类映射

| 内容类型 | 目标目录 | 文件命名 |
|---------|---------|---------|
| 决策 | docs/03_Decisions/ | D-001-xxx.md |
| Debug | docs/04_Debug/ | ERR-001-xxx.md |
| 实验结果 | docs/05_Experiments/ | E-001-xxx.md |
| 学习 | docs/06_Learning/ | L-001-xxx.md |
| 进度/完成 | docs/01_Overview.md | 追加到"当前进展" |
| 里程碑 | docs/02_Roadmap.md | 追加到"里程碑" |
| 周总结 | docs/07_Weekly/ | WEEK-YYYY-Wxx.md |

## 模板位置

- 决策：docs/03_Decisions/template.md
- Debug：docs/04_Debug/template.md
- 实验：docs/05_Experiments/template.md
- 学习：docs/06_Learning/template.md

## 索引更新

归档新记录后，更新对应目录的 index.md