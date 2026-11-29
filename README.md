# Quant strategy research

Research write-ups of systematic US equity strategies. Each report states what was tested, the
fixed criteria every version was screened against, what passed, what was rejected and why, and
what happened out of sample. The later reports follow one outline: summary, why it might work,
exact trade rules with worked examples, criteria and verdict, performance, every version tested,
robustness checks, out-of-sample reads, execution assumptions, known weaknesses.

No market data is included. Results are from backtests on licensed minute-bar data; nothing
here was traded with real money.

## Reports

| Report | Scope | File |
|---|---|---|
| US index-event and related flow strategies: research summary | 60 strategies, 414 distinct versions, training period 2017-2024 | [`index-events/us_index_events_summary_report.html`](index-events/us_index_events_summary_report.html) |
| Month-end stock/bond rebalancing (SPY against TLT) | One rule, 25 versions tested; training 2017-2024, older history 2003-2014, validation 2025, test 2026 | [`month-end-stock-bond/month_end_stock_bond_report.html`](month-end-stock-bond/month_end_stock_bond_report.html) |
| Four-strategy combined book | One account running four rules together, and each of the four; training 2017-2024, validation 2025 | [`combined-book/combined_book_report.html`](combined-book/combined_book_report.html) |
| US stock momentum book | 50 long and 50 short of 800 liquid stocks, monthly; training 2017-2024, two out-of-sample reads to October 2026, both inconclusive; exit rules on QQQ, a QQQ-core combination | [`momentum/momentum_book_report.html`](momentum/momentum_book_report.html) |

Each report is one self-contained HTML file (the first is about 2.8 MB, the others 0.1 to 0.2 MB).
GitHub shows them as source: download the repository and open the files in a browser. The
overview links to the three later reports by relative path.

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

## Strategies tested after the overview (reports of 2026-11-28)

The overview was closed on 2026-11-23. Five more items were tested afterwards; the overview lists
them in its section "Strategies tested after this report". Two were rejected at the screen
(dividend pay-date reinvestment, and the quarterly reset of the S&P 500 equal-weight index).
Three have their own reports. All figures are backtests on a $3,000,000 reference account, net of
estimated costs.

### Month-end stock/bond rebalancing

Five trading days before each month-end, sell whichever of SPY (S&P 500 ETF) and TLT (20+ year
Treasury ETF) has returned more since the previous month-end and buy the other; close both at
the month-end. The idea: funds with fixed stock/bond weights rebalance around the month-end.

| Sample | Month-ends | Result |
|---|---|---|
| Training 2017-2024 | 96 | net Sharpe 0.87, $92,259 a year, t 2.53; verdict Combined book only |
| Older history 2003-2014 (daily closes) | 127 | net Sharpe 0.77, t 2.56 |
| Validation 2025 (read once) | 12 | t 0.16; label "unclear" |
| Test January-October 2026 (read once) | 10 | mean −$10,825 per month-end, t −2.17; label "stop" |

Under the decision rule written before the out-of-sample reads, the rule is closed as a
stand-alone candidate. 25 versions of the trade were tested; at that count the deflated Sharpe
ratio of the training result is 0.63. The report gives the mechanism checks (placebo calendars,
a shuffle test of the signal, which leg earns) and where they stopped holding.

### Four-strategy combined book

One account runs four rules and sizes each day's orders together: a month-end stock/bond gap
trade, a monthly rotation between risk and defensive ETFs, same-day purchases of large stocks
that gap down at the open without news, and short sales of recent IPOs before their lock-up
expires.

| | Training 2017-2024 | Validation 2025 (read once) |
|---|---|---|
| Net Sharpe ratio (marked daily) | 1.57 | 0.44 |
| Annual net profit | $296,840 | $111,316 |
| Maximum drawdown | −$309,248 (10.3 % of the account) | −$290,660 |
| Verdict or label | Passes (deflated Sharpe ratio 97.7 % at 92 versions, 97.4 % at 104) | "unclear" (t −0.11 over 45 entry dates) |

In the validation year one member, the gap-down buy, lost $179,239 a year at its own size. Each
member alone is weak: three of the four are below the multiple-testing threshold at the later
count of 104 versions. The members were chosen on the same training data that measures the
book, so the training figure is an upper estimate. Under the rule written before the read, no
test-period read follows an "unclear" label.

### US stock momentum book

At each month-end, rank the 800 most-traded US stocks by their return from twelve months ago
to one month ago; buy the top 50 and short the bottom 50, sized to a volatility budget, with a
stop on shorts and a cap on doubled winners. The report also covers a QQQ core with this book
on top, seven exit rules for an index holding, and how professional investors handle crash risk.

| Sample | Result |
|---|---|
| Training 2017-2024 | net Sharpe 0.87, $446,425 a year, maximum drawdown −$560,892 (18.7 % of the account); verdict Passes, 0.043 above the threshold for 57 versions; deflated Sharpe ratio 66.6 % at its own 26 versions (threshold 0.71); 54.8 % at 57, 52.4 % at 67 and 50.3 % at 78 versions |
| First read, 2025 | t 1.36 over 12 rebalance dates; outcome inconclusive |
| Second read, January 2025 to October 2026 | t 1.13 over 22 dates (12 of them the 2025 dates already read); the 10 new dates of 2026 gave t −0.15; outcome inconclusive |
| QQQ core 70 % + 0.75 × the book | missed its own training test (information ratio 0.39 against 0.5); $213,993 ahead of QQQ over the second read, all of it from 2025, which was seen before the combination was chosen (−$7,149 in 2026 alone); net Sharpe 0.806 against 0.866 for QQQ (0.620 against 0.838 in 2026), with a deeper maximum drawdown (−27.5 % against −24.9 %; in 2026 −19.7 % against −12.2 %) |
| Exit rules on QQQ | none taken further: on the decision series 16 of 18 rule and re-entry combinations met the first drop criterion, 1 more was dropped by the single-episode test, and the one kept (month-start stop: back in after five closes above the 200-day average) did not carry over to the other series |

Where the result is thin: one trade and the doubled winners carry most of the profit, the
short side lost money in total, at the high cost tier the verdict would be Rejected, and at a
10 % borrow fee the net Sharpe ratio falls to 0.68 and the second read's t to 0.83. On the
10 rebalance dates of 2026 the book averaged −49 basis points per date. The next step under the rules is paper
tracking; nothing was traded with real money. Earlier files of the study call the outcome
"inconclusive" by another name; the report explains the outcome words.

## How to read the report

The overview opens with the screening criteria and a glossary (event-day notation, cost tiers,
the hedge tickers, N, SR₀, the probabilistic and deflated Sharpe ratios, minimum track record
length). It then gives one row per strategy and one tear sheet per strategy: hypothesis, trade
definition, performance, per-year table, every version tested with the rule and number that
decided its verdict, and known data problems.

File paths in each report's "Reproducibility" section refer to the private research repository
that holds the code and data pipeline.
