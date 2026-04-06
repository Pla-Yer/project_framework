# 项目管理框架

通用项目管理模板，用于个人项目。

## 结构

```
project_framework/
├── docs/               # 整理后的文档
│   ├── 01_Overview.md  # 项目总览
│   ├── 02_Roadmap.md   # 项目路线
│   ├── 03_Decisions/   # 决策记录
│   ├── 04_Debug/       # Debug记录
│   ├── 05_Experiments/ # 实验记录
│   ├── 06_Learning/    # 经验记录
│   └── 07_Weekly/      # 周报
├── records/            # 日常记录
│   ├── pending/        # 用户记录
│   └── drafts/         # 草稿
├── src/                # 代码
└── .framework/         # AI框架指南
```

## 使用方法

1. **记录**：在 `records/pending/` 创建 `YYYY-MM-DD.md`
2. **整理**：说"整理文档"，AI生成草稿
3. **确认**：检查后说"确认"，AI归档到docs

## 复制到新项目

```bash
cp -r ~/project_framework /path/to/new_project/
```

---

基于 BEVFusion_Ascend310P 项目实践总结。