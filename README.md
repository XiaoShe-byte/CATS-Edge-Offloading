# CATS：车联网边缘计算任务卸载

CATS 研究部分车队可控、背景车辆持续竞争时的任务卸载。学生策略利用有限候选动作的教师成本记录，学习为车队任务选择卸载动作。

## 实验结果

名义条件下，主模型的平均联合成本为 0.07049，平均端到端时延为 1.756 秒，截止期超期率约为 0.066%。完整的聚合数值和区间见[结果表](results/summary.csv)。

![名义条件下 11 种方法的结果](figures/results.png)

[执行路径占比](figures/offloading-paths.png) · [模型说明](docs/model-card.md) · [合成输入](examples/sample_input.json) · [合成输出](examples/sample_output.json)

本仓库提供研究展示材料。模型实现、权重和原始数据由作者保留。
