# 你好，我是 Elvis 👋

中文 · [English](https://github.com/Karinazzzz#readme)

计算机工程硕士，做过政企 AI 产品落地和算力项目交付。平时喜欢看球、研究金融市场，也喜欢折腾各种大模型。

最开始做 AI 评测，纯粹是因为好奇，想看看市面上这么多大模型，到底谁更懂球。

结果比我想象中有意思得多。六场比赛里，九个模型有五场给出了相同的预测，其中两场还集体猜错了。后来做世界杯预测时，我又发现，允许弃权之后，有些模型干脆挑着比赛答。

比起答案本身，我开始更关心模型是怎么得出这个答案的。

于是就有了下面这些项目。

## 最近在折腾的东西

⚽ **[让九个大模型同台预测足球比赛](https://github.com/Karinazzzz/llm-decision-eval/blob/main/README.zh-CN.md)**  
它们会不会互相影响？听完其他模型的分析，反而把正确答案改错了怎么办？

🏛️ **[给 AI 搭一套议会制度](https://github.com/Karinazzzz/daily_stock_analysis/blob/main/docs/portfolio/README.zh-CN.md)**  
把三权分立的思路搬进行情分析，让不同模型参与提案、审议和否决。

🔐 **[让 AI 当一回密码学论文的审稿人](https://github.com/Karinazzzz/llm-crypto-claim-eval/blob/main/README.zh-CN.md)**  
论文里写的「一个多小时」，究竟是验证数学证明的时间，还是破解加密算法的时间？看看 AI 能不能读明白。

## 模型复核预测时，哪些判断变了？

[![复古漫画封面，MiniMax 举起场记板，DeepSeek 与 GPT 在擂台上对阵](assets/model-arena-comic.jpg)](https://github.com/Karinazzzz/llm-decision-eval/blob/main/README.zh-CN.md)

六场赛前预测中，有五场是九个模型选中了同一赛果。它们一起猜对三场，也一起猜错两场。我把模型给出的概率和引用的事实放回每场比赛里核对，看同一个结论背后有多少把握、依据是否一致。

在固定价格、展示同伴意见的复核组，模型撤回了 19 个预测，其中 15 个原本正确。在另一批世界杯历史回放里，我原本关心谁猜得准，却发现有些模型会主动跳过比赛。跳过的场次不计入命中率分母，因此我同时统计模型答对了多少，以及它愿意回答多少场。

[阅读中文研究](https://github.com/Karinazzzz/llm-decision-eval/blob/main/README.zh-CN.md) · [English study](https://github.com/Karinazzzz/llm-decision-eval#readme)

## 三票支持，一项行情提案为什么仍被否决？

[![三格漫画，展示多模型复核中一项提案触发规则后被否决的过程](assets/multi-agent-ai-niang-veto-banner.jpg)](https://github.com/Karinazzzz/daily_stock_analysis/blob/main/docs/portfolio/README.zh-CN.md)

我把下游复核记录中的模型投票、规则检查和最终裁决整理成静态看板，用三个虚构案例展示如何追溯决策。在其中一个离线演示里，三个席位支持、一个席位中立。把单一持仓占比从 30% 调到 31%，投票相同，裁决却从通过变成否决。展开记录，就能找到触发的持仓上限规则。

[阅读中文工程案例](https://github.com/Karinazzzz/daily_stock_analysis/blob/main/docs/portfolio/README.zh-CN.md) · [English case study](https://github.com/Karinazzzz/daily_stock_analysis#readme)

## AI 读密码学论文时，能避免夸大结论吗？

[![三格漫画：DeepSeek 读秒表，GPT 核查证明，Gemini 查看上锁的信封](assets/llm-crypto-claim-eval-banner.jpg)](https://github.com/Karinazzzz/llm-crypto-claim-eval/blob/main/README.zh-CN.md)

当一篇格密码研究登上新闻，业务负责人最关心的是：*“现在有人能解密我们的通信吗？”* 三个模型根据同一组固定节选作答，回答按 A/B/C 匿名评分。v0.2 在材料里加入了“一小时多”的证明构建记录，检验模型会不会把这个数字当成破解加密所需的时间。

[阅读中文研究](https://github.com/Karinazzzz/llm-crypto-claim-eval/blob/main/README.zh-CN.md) · [English study](https://github.com/Karinazzzz/llm-crypto-claim-eval#readme)

```mermaid
flowchart LR
    A[复核 AI 决策] --> B[预测评测]
    A --> C[行情复盘]
    A --> D[研究主张核查]
    B --> E[衡量改判与概率校准]
    C --> F[追溯投票与规则否决]
    D --> G[核查回答依据与耗时混淆]
```

[封面说明](assets/artwork.md)
