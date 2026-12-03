# Paper Draft Audit · 论文初稿审核

一套基于个人十五项标准的论文写作与初稿审核 skill，帮助定位论证、实验、公式、图表、引文与表达中的具体问题，并给出有依据的修改建议。

An agent skill for manuscript drafting and review based on a personal 15-point checklist. It identifies specific issues in arguments, experiments, equations, figures, citations, and language, and provides evidence-based revision suggestions.

## 特点 · Features

| 中文 | English |
| --- | --- |
| 支持初稿审核、写作自检和修改后复核。 | Supports draft review, checks during writing, and review after revision. |
| 逐项标记通过、需修改、不适用或材料不足。 | Marks each item as Pass, Needs revision, Not applicable, or Insufficient materials. |
| 每个问题附位置、证据、影响和修改建议，并区分严重程度。 | Reports location, evidence, impact, suggested action, and severity for each issue. |
| 保留原始结论和必要限定，不补造数据、解释或文献。 | Preserves claims and necessary qualifications without inventing data, explanations, or references. |
| 个人排版偏好可由明确的期刊模板覆盖。 | Explicit journal requirements can override personal formatting defaults. |

## 检查范围 · Checklist

| # | 中文 | English |
| --- | --- | --- |
| 01 | 公式变量首次定义 | Definitions of symbols at first use |
| 02 | 缩写首次给出全称 | Expansion of abbreviations at first use |
| 03 | 摘要中的具体应用场景 | Concrete application context in the abstract |
| 04 | 引言中的研究缺口与贡献 | Research gap and contributions in the introduction |
| 05 | 实验是否支持主张且组织清晰 | Alignment and organization of experiments |
| 06 | 结果解释、分析与适用边界 | Interpretation of results and scope of claims |
| 07 | 图形风格、可读性与图例 | Figure consistency, readability, and legends |
| 08 | 单位、量纲与数字排版 | Units, dimensions, and numerical typography |
| 09 | 多式共用编号与公式结构 | Grouped equations, numbering, and structure |
| 10 | 上下标及图文符号一致 | Consistent notation across text, equations, and figures |
| 11 | 参考文献格式与出版元数据 | Reference formatting and publication metadata |
| 12 | 引用是否支持具体论断和 gap | Support for claims and research gaps from citations |
| 13 | 标题、子图标识与图注 | Headings, subfigure labels, and captions |
| 14 | 多余连字符、套话与表达冗余 | Unnecessary hyphenation, stock phrases, and redundancy |
| 15 | 叙述时态与时间逻辑 | Verb tense and temporal consistency |

## 使用 · Usage

将整个仓库文件夹作为 `paper-draft-audit` 安装到目标应用的 skills 目录，保留 `references/` 和 `assets/` 的相对路径。具体目录与调用语法以目标应用为准。

Install the complete repository folder as `paper-draft-audit` in your agent application's skills directory. Preserve the relative paths to `references/` and `assets/`. Installation locations and invocation syntax depend on the application.

**Codex**

```text
请使用 $paper-draft-audit 按我的十五项标准审核这份论文初稿。
先审不改，逐项给出状态、位置、证据和修改建议。

Use $paper-draft-audit to review this manuscript against the 15-point checklist.
Review without editing; report status, location, evidence, and suggested revisions.
```

**Claude Code**

```text
/paper-draft-audit 审核这份论文初稿，先审不改。
/paper-draft-audit Review this manuscript without editing it.
```

规则主要使用简体中文，审核报告按用户要求的语言输出。核心清单不需要运行时依赖；原图检查、PDF/DOCX 读取和引用核验取决于目标 agent 的工具。无法核验的项目标为材料不足。

The rules are primarily written in Simplified Chinese; reports follow the user's requested language. The core checklist has no runtime dependencies. Figure inspection, PDF/DOCX reading, and citation verification depend on the target agent's tools. Unverifiable items are marked as Insufficient materials.

## 文件 · Files

```text
paper-draft-audit/
├── README.md
├── SKILL.md
├── references/personal-standards.md
├── assets/audit-report-template.md
└── agents/openai.yaml
```

- [SKILL.md](SKILL.md)：审核流程与判断规则 · Review workflow and decision rules.
- [personal-standards.md](references/personal-standards.md)：完整十五项标准 · Complete 15-point checklist.
- [audit-report-template.md](assets/audit-report-template.md)：审核报告模板 · Review report template.
- `agents/openai.yaml`：Codex 界面元数据 · Codex interface metadata.

本清单用于个人质量检查，不代表某期刊的官方审核标准或录用保证，也不通过措辞判断文本是否由 AI 生成。

This checklist supports personal quality review. It is not an official journal assessment or an acceptance guarantee, and it does not determine whether text was AI-generated from wording alone.
