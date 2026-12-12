# AI decision evaluation and review

English · [中文主页](https://github.com/Karinazzzz/Karinazzzz/blob/main/README.zh-CN.md)

I hold an M.S. in Computer Engineering and have worked on enterprise AI launches and computing infrastructure projects for public-sector clients. I translate customer requirements into technical proposals. In my independent projects, I trace AI decisions back to the evidence, the review process and the rules that shaped them.

[Forecasts and abstention](https://github.com/Karinazzzz/llm-decision-eval#readme) · [Decision replay](https://github.com/Karinazzzz/daily_stock_analysis#readme) · [Research claim audit](https://github.com/Karinazzzz/llm-crypto-claim-eval#readme)

## What changes when a model revises its forecast?

[![Retro comic: MiniMax raises the clapperboard as DeepSeek and GPT face off above seven contestants](assets/model-arena-comic.jpg)](https://github.com/Karinazzzz/llm-decision-eval#readme)

With peer feedback and fixed prices, models withdrew 19 picks, including 15 that would have been correct. In a separate study, in five of six events, all nine models picked the same outcome. Their unanimous pick was right three times and wrong twice. This study examines how much confidence the models assigned, which facts they relied on, and how often they changed their answers during review.

[Read the study](https://github.com/Karinazzzz/llm-decision-eval#readme) · [中文版](https://github.com/Karinazzzz/llm-decision-eval/blob/main/README.zh-CN.md)

## Tracing multi-agent review decisions

[![Three-panel comic illustrating the veto in a multi-agent review](assets/multi-agent-ai-niang-veto-banner.jpg)](https://github.com/Karinazzzz/daily_stock_analysis#readme)

A downstream market-review dashboard preserves model votes, rule checks and the final disposition of each proposal. The linked case study uses three synthetic cases to show how a reviewer can trace a veto back to its rule.

[English case study](https://github.com/Karinazzzz/daily_stock_analysis#readme) · [中文案例](https://github.com/Karinazzzz/daily_stock_analysis/blob/main/docs/portfolio/README.zh-CN.md)

## Can an AI read a cryptography paper without overclaiming?

[![Three-panel comic: DeepSeek reads a stopwatch, GPT checks the proof, and Gemini examines a locked envelope](assets/llm-crypto-claim-eval-banner.jpg)](https://github.com/Karinazzzz/llm-crypto-claim-eval#readme)

When a new lattice-cryptography note hits the news, executives ask one question: *"Can someone decrypt our communications today?"* Three models answered from frozen excerpts, with responses scored under anonymous A/B/C labels. The v0.2 control tests whether they confuse a "one-hour proof build" with cracking encryption.

[Read the study](https://github.com/Karinazzzz/llm-crypto-claim-eval#readme) · [中文版](https://github.com/Karinazzzz/llm-crypto-claim-eval/blob/main/README.zh-CN.md)

```mermaid
flowchart LR
    A[Reviewing AI decisions] --> B[Forecast evaluation]
    A --> C[Market review]
    A --> D[Research claim audit]
    B --> E[Measure revisions and calibration]
    C --> F[Trace votes and rule vetoes]
    D --> G[Audit grounding and timing traps]
```

[Cover artwork](assets/artwork.md)
