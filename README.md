# Quant strategy research

Research write-ups of systematic US equity strategies. Each report states what was tested, the
fixed criteria every version was screened against, what passed, what was rejected and why, and
what happened out of sample.

No market data is included. Results are from backtests on licensed minute-bar data; nothing
here was traded with real money.

## Reports

| Report | Scope | File |
|---|---|---|
| US index-event and related flow strategies: research summary | 60 strategies, 414 distinct versions, training period 2017-2024 | [`index-events/us_index_events_summary_report.html`](index-events/us_index_events_summary_report.html) |

The report is one self-contained HTML file (about 2.8 MB). GitHub shows it as source: download
it and open it in a browser.

## US index-event and related flow strategies

The strategies trade around index events (additions, deletions and migrations in the S&P,
Russell, Nasdaq-100 and MSCI indexes), the rebalancing flow of leveraged ETFs, and pre-market
and after-hours trading.

| Family | Strategies tested |
|---|---|
| Index events | 30 |
| Index events, positioned before the ranking or announcement | 5 |
| Pre-market and after-hours | 20 |
| Leveraged-ETF flow | 5 |

581 backtest rows were run; 414 are distinct versions (a version rerun in a later batch counts
once). 39 further candidates were written down and not backtested.

### Screening criteria

Applied in this order to every version, on returns net of costs and borrow, over the training
period. The first rule that applies sets the verdict.

| # | Rule | Threshold | Verdict |
|---|---|---|---|
| 1 | Too few independent event dates | fewer than 30 | Case study |
| 2 | Net Sharpe ratio below the rejection line | below 0.7 | Rejected |
| 3 | Net loss over the full training period | annual net below $0 | Rejected |
| 4 | Net loss over the last two years | with at least 30 trades in them | Rejected |
| 5 | Net Sharpe not above the strategy's own multiple-testing threshold SR₀ | depends on the number of versions tested and the years of data | Below multiple-testing threshold |
| 6 | Annual net profit too small to stand alone | below $100,000 a year | Combined book only |
| 7 | None of the above | | Passes |

SR₀ is the Sharpe ratio that the best of N versions with no true edge would be expected to
reach by chance (the benchmark of the deflated Sharpe ratio, Bailey and López de Prado 2014).
N is counted per strategy: every version of that strategy that was backtested, including
versions of the same trade tested in early exploration.

### Results

| Verdict | Distinct versions |
|---|---|
| Rejected | 183 |
| Case study (fewer than 30 independent dates) | 154 |
| Passes | 50 |
| Combined book only | 18 |
| Below multiple-testing threshold | 8 |
| Passes (a combined book of the index-event strategies, judged on annual net only) | 1 |
| Total | 414 |

All 50 passing versions belong to one strategy.

### The one strategy that passed in training, and what happened next

**S&P 600-to-400 promotion short.** When S&P moves a stock from the SmallCap 600 to the MidCap
400, short the stock on the morning after the announcement (volume-weighted average price of
09:35-10:00), hold an equal dollar amount of the MidCap 400 ETF (MDY) as a hedge, and close
both at the official close of the last trading day before the change takes effect.

| | Training 2017-2024 |
|---|---|
| Trades / independent announcement dates | 111 / 94 |
| Net Sharpe ratio (exit-day booking / marked daily) | 1.39 / 1.61 |
| Annual net profit, $1,000,000 cap per trade | $212,338 |
| Maximum drawdown / worst trade | −$182,789 / −$78,723 |
| Versions tested N / threshold SR₀ / deflated Sharpe ratio | 121 / 0.92 / 98.7 % |

**Out of sample it did not hold.**

- 2025 (validation, read after the rule was fixed): 14 trades, net −$590,967, marked Sharpe
  −1.94. Three trades (KTOS, HL, MP) lost 18-28 % each after the hedge and make up 106 % of
  the loss. No trade in the eight training years had lost 10 %.
- 2026, January-October (test, read once): positive, about +$164,000 net, gross +1.93 % per
  announcement date with t = 2.02. The threshold written down before the read was t ≥ 3: not
  met.
- 2025 and 2026 together: mean −0.77 % per announcement date, t = −0.43 over 15 dates.

**Why 2025 lost.** The three stocks rose steadily through a nine-night holding period. Short
interest rose during the holds, so this was not forced covering. They had 59-112 % annualised
volatility, which with nine nights put 11-21 % of risk on each trade against 3.5 % for a typical
training trade: the rule sizes every trade by the same dollar cap, whatever the volatility or
the holding period. In the training period, stocks that had risen more before the announcement
were, if anything, better shorts (rank correlation +0.19 between the 60-day run-up and the
hedged net return); in 2025 the sign was reversed (−0.54 over 14 trades). One year of 14
trades cannot show whether the relationship changed.

**Independent recomputation.** A second script, written from the rule text and starting from
raw minute bars, reproduces the backtest: 111 of 111 trades within 0.1 percentage point, total
net $1,694,633 against $1,695,331 (the difference is the dividend method). The same audit
found that at least 16 qualifying migrations had not been traded because of errors in the
event list; with them the 127-trade book has a marked Sharpe ratio of 1.56 against 1.61. It
also found assumptions with no data behind them: every short is assumed borrowable at a
guessed 2 % a year, and the short-sale price test (Rule 201), which would have applied on 10
of the 111 entries, is ignored.

**Status.** Both out-of-sample segments are used up. Changes considered after seeing 2025
(volatility-scaled sizing, a stop-loss) can only be tested on events after October 2026. The
strategy is on paper only.

## How to read the report

The report opens with the screening criteria and a glossary (event-day notation, cost tiers,
the hedge tickers, N, SR₀, the probabilistic and deflated Sharpe ratios, minimum track record
length). It then gives one row per strategy and one tear sheet per strategy: hypothesis, trade
definition, performance, per-year table, every version tested with the rule and number that
decided its verdict, and known data problems.

File paths in the report's "Reproducibility" section refer to the private research repository
that holds the code and data pipeline.
