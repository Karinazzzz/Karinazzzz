## Probabilistic forecasting with language models

An exploratory study of nine language models forecasting the same six football matches. Scoring their full win–draw–loss distributions reveals differences that winner accuracy alone misses. Adding a sixth fixture changed which model ranked first.

[Read the study](https://github.com/Karinazzzz/llm-decision-eval#readme)

- [Forecasts and scores](https://github.com/Karinazzzz/llm-decision-eval/blob/main/outputs/积分榜.md) — Compare 54 predictions across six matches and see how the ranking changes when one match is added.
- [Historical replay](https://github.com/Karinazzzz/llm-decision-eval/blob/main/outputs/历史回放.md) — See how often models changed their picks during review, and how skipped questions and failed calls affected the results.
- [Reproduce the results](https://github.com/Karinazzzz/llm-decision-eval#reproducibility) — Recalculate the scores from archived responses using Python’s standard library.

## Tracing multi-agent review decisions

A downstream market-review dashboard preserves model votes, rule checks and the final disposition of each proposal. This excerpt uses three synthetic cases to show how a reviewer can trace a veto back to its rule.

[![Three synthetic review cases in the downstream dashboard](https://raw.githubusercontent.com/Karinazzzz/daily_stock_analysis/main/docs/portfolio/review-demo.png)](https://github.com/Karinazzzz/daily_stock_analysis#readme)

[English case study](https://github.com/Karinazzzz/daily_stock_analysis#readme) · [中文案例](https://github.com/Karinazzzz/daily_stock_analysis/blob/main/docs/portfolio/README.zh-CN.md)
