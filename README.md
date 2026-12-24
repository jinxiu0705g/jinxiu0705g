# Gao Jinxiu · 北京大学计算机专业学生

我关注大模型后训练、Agent 评测和量化研究。做实验时，我习惯先找一个能手算的例子，再写测试、跑对照，看看结论在真实数据上是否还成立。

欢迎交流算法实习和科研合作机会。可以在 [GitHub Issues](https://github.com/jinxiu0705g/jinxiu0705g/issues) 留言，也可以直接在对应项目里讨论。

## 研究与工程

### [GRPO under a microscope](https://github.com/jinxiu0705g/grpo_reproduce)　·　LLM 后训练

**放宽 GRPO 裁剪上界，能多答对几道题吗？** 我在单张 A800 上用 Qwen2.5-0.5B-Instruct 跑了 12 次 GSM8K 训练。把两种损失聚合方式等权平均，上界从 1.20 放宽到 1.28 后，三个种子的测试准确率都略有下降，平均下降 **0.52 个百分点**。

[![左图为训练奖励曲线，右图为四种配置在第 150 步的测试准确率，每行三个点对应三个种子](grpo-gsm8k.png)](https://github.com/jinxiu0705g/grpo_reproduce/blob/main/llm/results/README.zh-CN.md)

在 1,319 道测试题上，模型初始准确率为 31.54%。上界 1.20、按 token 平均的配置取得最高均值 **50.97%**。与相同上界下按回答平均相比，三个种子分别净多答对 10 题、少答对 2 题、多答对 15 题。

[中文实验分析](https://github.com/jinxiu0705g/grpo_reproduce/blob/main/llm/results/README.zh-CN.md) · [训练曲线](https://github.com/jinxiu0705g/grpo_reproduce/blob/main/llm/results/training.png) · [12 组记录](https://github.com/jinxiu0705g/grpo_reproduce/tree/main/llm/results/records) · [训练代码](https://github.com/jinxiu0705g/grpo_reproduce/blob/5676e67b16c4b406a2b9b0f9d31be20c6cdcd514/llm/train.py)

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
