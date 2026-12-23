## Selected projects

我做大模型后训练和 Agent 评测，也喜欢把日常遇到的问题做成小工具。下面的项目都能在本地用 CPU 运行。

### [和好局 · HeHao](https://github.com/jinxiu0705g/HeHao)　·　[在线调停室 ↗](https://jinxiu0705g.github.io/HeHao/)

<img src="birds.svg" align="right" width="136" alt="坐在同一根树枝上的两只小鸟">

**一个人迟到了，另一个人说了重话，谁该先道歉？** 分开看事情和表达，给双方各写一句可以说出口的话。支持微信文本导入，默认在浏览器里处理，也可以在本机接入模型。

[街坊评理体验](https://jinxiu0705g.github.io/HeHao/#jury) · [调停规则](https://github.com/jinxiu0705g/HeHao/blob/main/docs/mediate.js) · JavaScript / Node.js

### [ML Code From Scratch](https://github.com/jinxiu0705g/ml-code-from-scratch)

**Top-k 在算法题和大模型解码里有什么不同？** 用小根堆处理数据流，再用词表掩码处理并列分数。28 道 PyTorch 手写练习配有 46 个测试，覆盖 Softmax、KL 散度、生成采样、注意力与后训练。

[概率与损失](https://github.com/jinxiu0705g/ml-code-from-scratch/blob/main/basics.py) · [Top-k 与采样](https://github.com/jinxiu0705g/ml-code-from-scratch/blob/main/decoding.py) · [Attention](https://github.com/jinxiu0705g/ml-code-from-scratch/blob/main/attention.py) · [RL](https://github.com/jinxiu0705g/ml-code-from-scratch/blob/main/alignment.py) · [生成练习](https://github.com/jinxiu0705g/ml-code-from-scratch/blob/main/practice.py)

### [TraceLens](https://github.com/jinxiu0705g/TraceLens)　·　[在线体验 ↗](https://jinxiu0705g.github.io/TraceLens/)

[![TraceLens 模拟耗时。首次成功 572 毫秒，重试成功 1492 毫秒。](latency.svg)](https://jinxiu0705g.github.io/TraceLens/)

**检索成功，回答的引用就可靠吗？** 选择「引用错位」，点「运行模拟」，在时间线上对比检索返回的文档和回复的引用。

[诊断逻辑](https://github.com/jinxiu0705g/TraceLens/blob/main/docs/engine.js) · [示例轨迹](https://github.com/jinxiu0705g/TraceLens/blob/main/examples/retry.json) · JavaScript

### [GRPO under a microscope](https://github.com/jinxiu0705g/grpo_reproduce)

**放宽裁剪上限，哪一步的梯度会改变？** 从两个回答的手算例子出发，用 PyTorch 验证梯度，再用 10 组配对随机种子检查微型策略训练的结果。

[目标函数](https://github.com/jinxiu0705g/grpo_reproduce/blob/main/objective.py) · [训练与对照实验](https://github.com/jinxiu0705g/grpo_reproduce/blob/main/experiment.py) · Python / PyTorch

### [Regime Lab](https://github.com/jinxiu0705g/regime-lab)

**回测决策时，宏观数据真的已经公布了吗？** 在同一组合成数据上，对比按公布时间交易、固定仓位和故意提前取数三条路径。每笔调仓都保留了当时使用的观测期和可用期。

[查看对照曲线](https://github.com/jinxiu0705g/regime-lab/blob/main/output/nav.svg) · [时间隔离测试](https://github.com/jinxiu0705g/regime-lab/blob/main/test_backtest.py) · Python
