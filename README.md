# 围手术期重度OSAS风险预测系统

基于心率变异性(HRV)及临床指标的ExtraTrees机器学习预测模型

🔗 **在线访问**: https://chensi-666111.github.io/osas-predictor/

## 功能

- 输入10项HRV及临床指标，实时预测围手术期重度OSAS风险（AHI > 15）
- 风险三级分层：低风险 / 中风险 / 高风险
- 特征重要性可视化
- ROC曲线展示
- 特征贡献分析

## 预测特征（按重要性降序）

| 特征 | 说明 |
|------|------|
| LF/HF | 低频/高频功率比 |
| pNN10 | RR间期差>10ms比例 |
| HF比 | 高频功率占比 |
| LF | 低频功率 |
| pNN40 | RR间期差>40ms比例 |
| pNN30 | RR间期差>30ms比例 |
| pNN20 | RR间期差>20ms比例 |
| VLF | 极低频功率 |
| Uric acid | 血清尿酸 |
| age | 年龄 |

## 模型

- **算法**: ExtraTreesClassifier
- **预处理**: MinMaxScaler
- **目标**: 预测围手术期重度OSAS（AHI > 15）
