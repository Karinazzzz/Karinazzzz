# AI 决策评测与复核

中文 · [English](https://github.com/Karinazzzz#readme)

> **给产品和风控团队** · AI 在复核时改了哪些判断？一项提案被否决后，能查到原因吗？
>
> **给工程师** · 可以逐条对照模型的初答与复核记录，复算预测得分，也可以离线复现一条规则如何改变裁决。

## 模型复核预测时，哪些判断变了？

[![复古漫画封面，MiniMax 举起场记板，DeepSeek 与 GPT 在擂台上对阵](assets/model-arena-comic.jpg)](https://github.com/Karinazzzz/llm-decision-eval/blob/main/README.zh-CN.md)

六场赛前预测中，有五场是九个模型选中了同一赛果。它们一起猜对三场，也一起猜错两场。我把模型给出的概率和引用的事实放回每场比赛里核对，看同一个结论背后有多少把握、依据是否一致。

在另一批世界杯历史回放里，我原本关心谁猜得准，却发现有些模型会主动跳过比赛。跳过的场次不计入命中率分母，因此我同时统计模型答对了多少，以及它愿意回答多少场。

[阅读中文研究](https://github.com/Karinazzzz/llm-decision-eval/blob/main/README.zh-CN.md) · [English study](https://github.com/Karinazzzz/llm-decision-eval#readme)

## 三票支持，一项行情提案为什么仍被否决？

[![三格漫画，展示多模型复核中一项提案触发规则后被否决的过程](assets/multi-agent-ai-niang-veto-banner.jpg)](https://github.com/Karinazzzz/daily_stock_analysis/blob/main/docs/portfolio/README.zh-CN.md)

我把下游复核记录中的模型投票、规则检查和最终裁决整理成静态看板，用三个虚构案例展示如何追溯决策。在其中一个离线演示里，三个席位支持、一个席位中立。把单一持仓占比从 30% 调到 31%，投票相同，裁决却从通过变成否决。展开记录，就能找到触发的持仓上限规则。

[阅读中文工程案例](https://github.com/Karinazzzz/daily_stock_analysis/blob/main/docs/portfolio/README.zh-CN.md) · [English case study](https://github.com/Karinazzzz/daily_stock_analysis#readme)

## 论文里说的“一小时多”，计的是什么时？

[![DeepSeek 读秒表，GPT 核查证明，Gemini 查看仍上锁的信封](assets/research-claim-audit-comic.jpg)](https://github.com/Karinazzzz/llm-crypto-claim-eval/blob/main/README.zh-CN.md)

我让三个模型读同一段密码学研究材料，解释论文里“一小时多”指什么。三份回答都把证明项目的构建耗时与算法运行耗时分清了。展开 R8 证据卡，可以把模型逐字回答和论文原句放在一起核对。

[中文研究](https://github.com/Karinazzzz/llm-crypto-claim-eval/blob/main/README.zh-CN.md) · [English study](https://github.com/Karinazzzz/llm-crypto-claim-eval#readme)

```mermaid
flowchart LR
    A[复核 AI 决策] --> B[预测评测]
    A --> C[行情复盘]
    B --> D[衡量改判、覆盖率与命中率]
    C --> E[从最终裁决追溯投票与规则]
    A --> F[研究主张核查]
    F --> G[将模型回答与论文原文对照]
```

[封面说明](assets/artwork.md)
