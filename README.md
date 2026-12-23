## Selected projects

我用小实验研究大模型训练、Agent 可靠性和量化回测。每个项目都能在本地运行，无需 GPU 或 API 密钥。

### [TraceLens](https://github.com/jinxiu0705g/TraceLens)　·　[在线体验 ↗](https://jinxiu0705g.github.io/TraceLens/)

[![TraceLens 模拟耗时。首次成功 572 毫秒，重试成功 1492 毫秒。](latency.svg)](https://jinxiu0705g.github.io/TraceLens/)

**检索成功，回答的引用就可靠吗？** 选择「引用错位」，点「运行模拟」，在时间线上对比检索返回的文档和回复的引用。也可以导入自己的 JSON 轨迹，在浏览器本地逐步检查。

[诊断逻辑](https://github.com/jinxiu0705g/TraceLens/blob/main/docs/engine.js) · [示例轨迹](https://github.com/jinxiu0705g/TraceLens/blob/main/examples/retry.json) · JavaScript

### [GRPO under a microscope](https://github.com/jinxiu0705g/grpo_reproduce)

**放宽裁剪上限，哪一步的梯度会改变？** 从两个回答的手算例子出发，用 PyTorch 验证梯度，再用 10 组配对随机种子检查微型策略训练的结果。全程可在 CPU 运行。

[目标函数](https://github.com/jinxiu0705g/grpo_reproduce/blob/main/objective.py) · [训练与对照实验](https://github.com/jinxiu0705g/grpo_reproduce/blob/main/experiment.py) · Python / PyTorch

### [Regime Lab](https://github.com/jinxiu0705g/regime-lab)

**回测决策时，宏观数据真的已经公布了吗？** 在同一组合成数据上，对比按公布时间交易、固定仓位和故意提前取数三条路径。每笔调仓都保留了当时使用的观测期和可用期。

[查看对照曲线](https://github.com/jinxiu0705g/regime-lab/blob/main/output/nav.svg) · [时间隔离测试](https://github.com/jinxiu0705g/regime-lab/blob/main/test_backtest.py) · Python
