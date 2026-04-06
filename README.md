# 项目管理框架

通用项目管理模板，用于个人项目。

## 结构

```
project_framework/
├── docs/                     # 整理后的文档
│   ├── 01_Overview.md        # 项目总览
│   ├── 02_Roadmap.md         # 项目路线
│   ├── 03_Decisions/         # 决策记录
│   │   ├── index.md
│   │   └── template.md
│   ├── 04_Debug/             # Debug记录
│   │   ├── index.md
│   │   └── template.md
│   ├── 05_Experiments/       # 实验记录
│   │   ├── index.md
│   │   └── template.md
│   ├── 06_Learning/          # 经验记录
│   │   ├── index.md
│   │   └── template.md
│   └── 07_Weekly/            # 周报
│       └── index.md
├── records/                  # 日常记录
│   ├── pending/              # 用户记录
│   ├── drafts/               # AI草稿
│   └── processed/            # 已处理（可选）
├── src/                      # 代码
└── .framework/               # AI框架指南
```

## 预设分类

| 分类 | 路径 | 说明 |
|-----|------|-----|
| 总览 | docs/01_Overview.md | 项目结构、进展、效果、下一步 |
| 路线 | docs/02_Roadmap.md | 项目时间线、里程碑 |
| 决策 | docs/03_Decisions/ | 选择与原因 |
| Debug | docs/04_Debug/ | 问题与解决方案 |
| 实验 | docs/05_Experiments/ | 参数与结果 |
| 学习 | docs/06_Learning/ | 学到的知识点 |
| 周报 | docs/07_Weekly/ | 每周总结 |

## 使用方法

### 1. 记录
在 `records/pending/` 创建 `YYYY-MM-DD.md`，随意记录今天的工作。

### 2. 整理
说"整理文档" → AI生成草稿到 `records/drafts/`

### 3. 确认
检查后说"确认" → AI归档到 `docs/` 对应分类

## 复制到新项目

```bash
cp -r ~/project_framework /path/to/new_project/
```

---

## 核心原则

**最小范围原则**：每个内容只出现在一个文档中，用引用代替复制。

详细指南见 [`.framework/ai_guide.md`](.framework/ai_guide.md)

---

基于 BEVFusion_Ascend310P 项目实践总结。