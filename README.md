# Hi, I'm Elvis 👋

English · [中文主页](https://github.com/Karinazzzz/Karinazzzz/blob/main/README.zh-CN.md)

**I'm curious about how AI makes decisions — and how those decisions go wrong.**

I have a master's degree in Computer Engineering and experience bringing AI products and computing infrastructure to enterprise customers.

In my spare time, I run experiments on AI systems. It started with nine models predicting football matches. Five times out of six, they agreed. **Twice, they were all wrong.**

I've been asking questions ever since.

**Currently exploring**

`LLM Evaluation`　`Multi-Agent Systems`　`AI Reliability`　`Decision Analysis`

**My little AI laboratory ↓**

⚽ **[The Prediction Arena](https://github.com/Karinazzzz/llm-decision-eval#readme)** — What happens when AI models influence each other?

🏛️ **[The AI Parliament](https://github.com/Karinazzzz/daily_stock_analysis#readme)** — Who gets the final say when AI agents disagree?

🔐 **[The Evidence Lab](https://github.com/Karinazzzz/llm-crypto-claim-eval#readme)** — Can AI read scientific research without overstating its findings?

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
