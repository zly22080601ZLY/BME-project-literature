# 敏感性与鲁棒性分析清单

> 状态：2026-12-19 已完成方案内的敏感性第一轮、第二轮交互筛查与模拟压力测试 R01–R07（非真实实验）。详细结果见 `summary.md` 与各 CSV；本表保留最初清单口径。参数基线与扫描边界见 `paper/03-limitations.md` 第 3.2 节。

## 敏感性

| ID | 参数 | 基线 | 扫描范围 | 状态 | 负责人 | 结果文件 |
|---|---|---:|---|---|---|---|
| S01 | b̂ | 1.0 h | 0–3 h | DONE | | sensitivity-results.csv；round2 |
| S02 | σ_behavioral | 1.45 h | 1.0–2.0 h | DONE | | sensitivity-results.csv；round2 |
| S03 | σ_thermal / σ_fused | 0.6 / 0.82 h | 0.4–1.0 h | DONE | | sensitivity-results.csv；round2 未重复合成温度 |
| S04 | n | 7 夜 | 1/3/7/14/30 夜 | DONE | | sensitivity-results.csv；round2 |
| S05 | Δ1 / Δ2 | 1.5 / 1.0 h | 0–3 / 0–2 h | DONE | | sensitivity-results.csv（合成） |
| S06 | window_sigma / safety_zone | 1.0 / 1.7 h | 0.5–1.5 h / 随之推导 | DONE | | sensitivity-results.csv；round2 |
| S07 | target weights / cap / PRC | 0.15/0.30/0.55；0.5 h；2.0 h | 按项目设定 | DONE | | sensitivity-results.csv；round2 |

## 鲁棒性

| ID | 压力源 | 水平 | 状态 | 负责人 | 结果文件 |
|---|---|---|---|---|---|
| R01 | 随机缺夜 | 10/20/35/50% | DONE | | robustness-results.csv |
| R02 | 连续整夜缺失 | 10/20/35/50% | DONE | | robustness-results.csv |
| R03 | 温度缺失 | 单族/双族（合成） | DONE | | robustness-results.csv |
| R04 | 坏夜/单夜平移 | 1–6 h | DONE | | robustness-results.csv |
| R05 | 有效夜数 | 1/3/7/14/30 | DONE | | robustness-results.csv |
| R06 | 高 b̂ | 1.5/2.0/3.0 h | DONE | | robustness-results.csv |
| R07 | 质量 D | 缺失率 ≥50% | DONE | | robustness-results.csv |

## 输出字段

- 敏感性：`run_id, screen_id, case_id, parameter, baseline, value, sigma_tau, state, give_light, abstain, raw_target_h, target_h, dose_kedi_h, tau_h, mode, reason, notes`
- 鲁棒性：`run_id, screen_id, stressor, level, case_id, replicate, sigma_tau, state, give_light, abstain, hard_violation, raw_target_h, target_h, dose_kedi_h, tau_h, mode, reason, notes`
- 全部结果表共同的假设标注列：`analysis_scope`（方案内条件分析类型）、`calibration_status`（是否有外部标定）、`data_scope`（公开队列行为数据或合成热学病例；敏感性、有效夜数、缺夜等边界见列值）
- 结果只写真实运行值；未运行填 `TODO`，不得补造。
