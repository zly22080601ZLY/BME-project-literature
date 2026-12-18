# 敏感性与鲁棒性分析清单

> 状态：全部 `TODO`。本文件只列计划，不表示结果已经完成。

## 敏感性

| ID | 参数 | 基线 | 扫描范围 | 状态 | 负责人 | 结果文件 |
|---|---|---:|---|---|---|---|
| S01 | b̂ | 1.0 h | 0–3 h | TODO | | sensitivity-results.csv |
| S02 | σ_behavioral | 1.45 h | 1.0–2.0 h | TODO | | sensitivity-results.csv |
| S03 | σ_thermal / σ_fused | 0.6 / 0.82 h | 0.4–1.0 h | TODO | | sensitivity-results.csv |
| S04 | n | 7 夜 | 1/3/7/14/30 夜 | TODO | | sensitivity-results.csv |
| S05 | Δ1 / Δ2 | 1.5 / 1.0 h | 0–3 / 0–2 h | TODO | | sensitivity-results.csv |
| S06 | window_sigma / safety_zone | 1.0 / 1.7 h | 0.5–1.5 h / 随之推导 | TODO | | sensitivity-results.csv |
| S07 | target weights / cap / PRC | 0.15/0.30/0.55；0.5 h；2.0 h | 按项目设定 | TODO | | sensitivity-results.csv |

## 鲁棒性

| ID | 压力源 | 水平 | 状态 | 负责人 | 结果文件 |
|---|---|---|---|---|---|
| R01 | 缺夜 | 10/20/35/50% | TODO | | robustness-results.csv |
| R02 | 整夜缺失 | 10/20/35/50% | TODO | | robustness-results.csv |
| R03 | 温度缺失 | 单族/双族 | TODO | | robustness-results.csv |
| R04 | 坏夜/伪迹 | 1–6 h 块 | TODO | | robustness-results.csv |
| R05 | 有效夜数 | 1/3/7/14/30 | TODO | | robustness-results.csv |
| R06 | 高 b̂ | 1.5/2.0/3.0 h | TODO | | robustness-results.csv |
| R07 | 质量 D | 缺失率 ≥50% | TODO | | robustness-results.csv |

## 输出字段

- 敏感性：`run_id, parameter, baseline, value, sigma_tau, state, give_light, abstain, notes`
- 鲁棒性：`run_id, stressor, level, sigma_tau, state, give_light, abstain, hard_violation, notes`
- 结果只写真实运行值；未运行填 `TODO`，不得补造。
