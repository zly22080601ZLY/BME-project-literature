# BME-project-literature

AD 居家光疗项目的方案、文献与十页论文写作工作区。
**只做文献、证据和论文文本；不放代码、原始数据、患者数据或 PDF 全文。**

> 状态：2026-12-19 项目方案初稿。十页论文的背景、方法（00–04）、局限性、创新点、后续改进方案与总结已有初稿；`refs.bib` 与 `evidence.md` 已填入本轮引用的文献和查找记录。
> 本文件是项目方案，不涉及受试者入组、干预实施或临床结局采集；不宣称临床有效。`validation/` 中是基于公开数据集和合成场景的假设驱动条件敏感性分析与模拟压力测试，不是真实实验结果；参数来源、基线与扫描边界见 `paper/03-limitations.md` 第 3.2 节。

## 十页论文结构

| 编号 | 文件 | 内容 | 建议篇幅 |
|---|---|---|---:|
| 1 | [paper/01-background.md](paper/01-background.md) | AD 节律紊乱背景、既往光疗、切入点 | 1.5–2 页 |
| 2 | [paper/02-methods/](paper/02-methods/) | 方法：四层架构 | 4–4.5 页 |
| 2.1 | [00-overview.md](paper/02-methods/00-overview.md) | 总体架构 | 0.3 页 |
| 2.2 | [01-sensing.md](paper/02-methods/01-sensing.md) | 感知层 | 1 页 |
| 2.3 | [02-decision.md](paper/02-methods/02-decision.md) | 决策层（含误差预算与幅度损失） | 1.5 页 |
| 2.4 | [03-caregiver.md](paper/02-methods/03-caregiver.md) | 照护者层 | 0.5 页 |
| 2.5 | [04-execution.md](paper/02-methods/04-execution.md) | 执行层 | 0.5 页 |
| 3 | [paper/03-limitations.md](paper/03-limitations.md) | 局限性、敏感性高的参数、后续临床验证 | 1–1.5 页 |
| 4 | [paper/04-innovations.md](paper/04-innovations.md) | 创新点 | 0.5 页 |
| 5 | [paper/05-future-improvements.md](paper/05-future-improvements.md) | 后续改进方案：由两轮敏感性与鲁棒性结果导出的标定、规则修订和验证方法 | 0.8–1 页 |
| 6 | [paper/06-summary.md](paper/06-summary.md) | 总结 | 0.4–0.5 页 |

实际调用顺序：**感知层 → 决策层 → 照护者层 → 执行层**。照护者确认是决策与执行之间的门，不是最后一步。

## 目录

```text
BME-project-literature/
├─ README.md
├─ refs.bib
├─ evidence.md
├─ paper/
│  ├─ 01-background.md
│  ├─ 02-methods/
│  │  ├─ 00-overview.md
│  │  ├─ 01-sensing.md
│  │  ├─ 02-decision.md
│  │  ├─ 03-caregiver.md
│  │  └─ 04-execution.md
│  ├─ 03-limitations.md
│  ├─ 04-innovations.md
│  ├─ 05-future-improvements.md
│  └─ 06-summary.md
└─ validation/
   ├─ checklist.md
   ├─ sensitivity-results.csv
   ├─ sensitivity-summary.csv
   ├─ sensitivity-results-round2.csv
   ├─ sensitivity-summary-round2.csv
   ├─ robustness-results.csv
   ├─ robustness-summary.csv
   └─ summary.md
```

## 分层

```text
来源层：refs.bib
证据层：evidence.md
写作层：paper/
验证层：validation/
```

- 来源层只存引用键，不存 PDF 全文；
- 证据层记录每篇文献的原文关键句、支持什么、不能支持什么、对应哪个章节；
- 写作层按最终十页论文的编号写正文，不再按文献主题另起章节；
- 验证层只放敏感性/鲁棒性清单和结果表；不填造数。

## 文件说明

- `refs.bib`：全部 BibTeX 引用，唯一来源。
- `evidence.md`：文献证据表；新增文献或原文摘录先更新这里。
- `paper/01-background.md`：生物背景、节律紊乱后果、既往光疗证据、方案切入点与“不宣称临床有效”的边界。
- `paper/02-methods/`：方法总览及四层。
  - `02-decision.md` 内包含 `σ_tau`、幅度损失和状态阈值；
  - 敏感性/鲁棒性扫描的详细结果写到 `validation/`，正文只引用结论和图。
- `paper/03-limitations.md`：数据、模型、系统和临床局限；参数来源、基线与扫描边界；外部标定与临床验证方向。
- `paper/04-innovations.md`：工程/决策框架创新，不写成“首次证明疗效”。
- `paper/05-future-improvements.md`：由方案内敏感性与模拟压力测试结果导出的后续改进方法、标定优先级、停止规则与分阶段验证设计。
- `paper/06-summary.md`：总结与研究边界。
- `validation/checklist.md`：方案内敏感性与模拟压力测试清单（S01–S07、R01–R07 已完成）。
- `validation/sensitivity-results.csv`、`sensitivity-results-round2.csv`：敏感性第一轮、第二轮交互明细。
- `validation/sensitivity-summary.csv`、`sensitivity-summary-round2.csv`：两轮敏感性汇总。
- `validation/robustness-results.csv`、`robustness-summary.csv`：鲁棒性逐行明细与汇总。
- `validation/summary.md`：供方案文档引用的条件分析摘要与边界声明。

## 证据标记

写作和证据表统一使用：

| 标记 | 含义 |
|---|---|
| `LIT` | 文献直接支持该表述或数值 |
| `LIT-量级` | 文献只支持方向或量级，不支持精确数值 |
| `DERIVED` | 由项目公式或规则推导 |
| `SET` | 项目设定，无外部标定 |
| `TODO` | 待查原文、待补引用或待做分析 |

## 写作约定

- 原文摘录只放短引用，并注明文献、章节/页码；
- 不把项目参数写成文献结论；
- `delay_to_bedtime=3 h` 是项目 SET 排程约束，不能写成 Brown 2022 的原始推荐；
- `Δ1/Δ2` 是 SET 先验，不是 Gradisar & Lack 2004 的直接标定值；
- 敏感性/鲁棒性只能写成“在给定假设范围内的条件结论”，不能写成临床有效；
- 实时协作在飞书或 Word Online 完成；本仓库保存每周/里程碑定稿；
- 每次提交只改少量内容，提交说明写清“改了哪一节/哪篇文献”。

## 当前状态

- [x] 建立十页论文目录结构
- [x] 建立 README、证据表模板和验证占位文件
- [x] 填充 `refs.bib`
- [x] 填充 `evidence.md`
- [x] 填写各章节正文初稿
- [x] 运行并填写敏感性结果（第一轮 + 第二轮）
- [x] 运行并填写鲁棒性结果
- [ ] 合并导出十页论文

## 合并

最终由以下文件按编号合并导出，不在仓库中维护另一份重复正文：

```text
paper/01-background.md
paper/02-methods/00-overview.md
paper/02-methods/01-sensing.md
paper/02-methods/02-decision.md
paper/02-methods/03-caregiver.md
paper/02-methods/04-execution.md
paper/03-limitations.md
paper/04-innovations.md
paper/05-future-improvements.md
paper/06-summary.md
```
