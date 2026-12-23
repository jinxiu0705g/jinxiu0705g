# Gao Jinxiu · 北京大学计算机专业学生

我关注大模型后训练、Agent 评测和量化研究。做实验时，我习惯先找一个能手算的例子，再写测试、跑对照，看看结论在真实数据上是否还成立。

欢迎交流算法实习和科研合作机会。可以在 [GitHub Issues](https://github.com/jinxiu0705g/jinxiu0705g/issues) 留言，也可以直接在对应项目里讨论。

## 研究与工程

### [GRPO under a microscope](https://github.com/jinxiu0705g/grpo_reproduce)　·　LLM 后训练

**放宽裁剪上限，哪些 token 的梯度会改变？** 概率比为 1.24 时，一个最小例子中的损失梯度从 0 变为 −0.62。把同一个目标函数用在 Qwen2.5-0.5B-Instruct 与 GSM8K 上，比较两种裁剪上界、两种损失聚合方式和三个配对种子。完整实验结果待汇总。

[梯度对照](https://github.com/jinxiu0705g/grpo_reproduce/blob/main/README.zh-CN.md) · [单卡实验方案](https://github.com/jinxiu0705g/grpo_reproduce/tree/main/llm) · [训练代码](https://github.com/jinxiu0705g/grpo_reproduce/blob/main/llm/train.py)

### [TraceLens](https://github.com/jinxiu0705g/TraceLens)　·　Agent 评测

**工具报错，任务一定失败吗？** 我分析了 τ-bench 的 200 条航空客服历史轨迹。36 条含有工具报错，其中 9 条最终成功。在线调试台能导入 OpenTelemetry JSON，回放并行调用，检查重试和引用错位。

[回放并行示例 ↗](https://jinxiu0705g.github.io/TraceLens/#parallel) · [失败统计](https://github.com/jinxiu0705g/TraceLens#error-signals-on-real-trajectories) · [OTLP 适配器](https://github.com/jinxiu0705g/TraceLens/blob/main/docs/otel.js)

### [ML Code From Scratch](https://github.com/jinxiu0705g/ml-code-from-scratch)　·　算法实现

**分块计算注意力，如何保证输出和梯度不变？** 29 道 PyTorch 手写题、49 项测试，从 Softmax、KL 散度和 Top-k 采样，到 RoPE、GQA、分块注意力和策略优化。每题可以生成一份留空练习。

[逐题索引](https://github.com/jinxiu0705g/ml-code-from-scratch#exercise-index) · [中文练习指南](https://github.com/jinxiu0705g/ml-code-from-scratch/blob/main/README.zh-CN.md) · [分块注意力](https://github.com/jinxiu0705g/ml-code-from-scratch/blob/main/attention.py)

### [Regime Lab](https://github.com/jinxiu0705g/regime-lab)　·　量化研究

**如果只替换后来修订的数字，过去的决策会改变几次？** 用 36 个月末的 ALFRED 失业率快照重建当时可见的信息。在 35 个持有区间中，6 期的目标仓位随数据修订而改变。

[仓位对照图](https://github.com/jinxiu0705g/regime-lab/blob/main/output/revisions.svg) · [逐期审计表](https://github.com/jinxiu0705g/regime-lab/blob/main/output/vintages.csv) · [复现代码](https://github.com/jinxiu0705g/regime-lab/blob/main/vintages.py)

## 个人作品

<img src="birds.svg" align="right" width="105" alt="坐在同一根树枝上的两只小鸟">

- [和好局 · HeHao](https://github.com/jinxiu0705g/HeHao)　把争执中的行为和表达分开看，帮双方写一句可以说出口的话。[在线调停室 ↗](https://jinxiu0705g.github.io/HeHao/)
- [Growth Prompts](https://github.com/jinxiu0705g/growth-prompts)　从澄清需求、每日学习到科研选题和论文证据审查。[在线提示词库 ↗](https://jinxiu0705g.github.io/growth-prompts/)
