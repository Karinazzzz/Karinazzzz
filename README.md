# AI decision evaluation and review

English · [中文主页](https://github.com/Karinazzzz/Karinazzzz/blob/main/README.zh-CN.md)

> **For product and risk teams** · Can we tell when AI reviewers change their minds and why a proposal was blocked?
>
> **For engineers** · Explore paired forecasts, reproducible scoring and a rule-by-rule offline decision replay.

## What changes when a model revises its forecast?

[![Retro comic: MiniMax raises the clapperboard as DeepSeek and GPT face off above seven contestants](assets/model-arena-comic.jpg)](https://github.com/Karinazzzz/llm-decision-eval#readme)

In five of six events, all nine models picked the same outcome. Their unanimous pick was right three times and wrong twice. This study examines how much confidence the models assigned, which facts they relied on, and how often they changed their answers during review.

[Read the study](https://github.com/Karinazzzz/llm-decision-eval#readme) · [中文版](https://github.com/Karinazzzz/llm-decision-eval/blob/main/README.zh-CN.md)

## Tracing multi-agent review decisions

[![Three-panel comic illustrating the veto in a multi-agent review](assets/multi-agent-ai-niang-veto-banner.jpg)](https://github.com/Karinazzzz/daily_stock_analysis#readme)

A downstream market-review dashboard preserves model votes, rule checks and the final disposition of each proposal. The linked case study uses three synthetic cases to show how a reviewer can trace a veto back to its rule.

[English case study](https://github.com/Karinazzzz/daily_stock_analysis#readme) · [中文案例](https://github.com/Karinazzzz/daily_stock_analysis/blob/main/docs/portfolio/README.zh-CN.md)

## What did “a little over an hour” actually measure?

[![Retro comic of three investigators tracing a stopwatch reading to a proof check beside a locked envelope](assets/research-claim-audit-comic.jpg)](https://github.com/Karinazzzz/llm-crypto-claim-eval#readme)

Three models read the same cryptography research excerpt. All three identified the hour as time spent building a proof project. The R8 evidence card places each response beside the source so readers can check that judgment themselves.

[中文研究](https://github.com/Karinazzzz/llm-crypto-claim-eval/blob/main/README.zh-CN.md) · [English study](https://github.com/Karinazzzz/llm-crypto-claim-eval#readme)

```mermaid
flowchart LR
    A[Reviewing AI decisions] --> B[Forecast evaluation]
    A --> C[Market review]
    B --> D[Measure revisions and accuracy]
    C --> E[Trace votes and rule vetoes]
    A --> F[Research claim audit]
    F --> G[Check model answers against source evidence]
```

[Cover artwork](assets/artwork.md)
