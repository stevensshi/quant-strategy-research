# Quant strategy research

Research write-ups of systematic US equity strategies. Each report states what was tested, the
fixed criteria every version was screened against, what passed, what was rejected and why, and
what happened out of sample. The reports of 2026-12-01 follow one outline: summary, decisions
required, one row per strategy, a section per strategy (hypothesis and rules, performance, risk,
statistical confidence, variations and robustness, implementation, limitations), portfolio,
data and methodology. The momentum report follows its own outline: summary, why it might work,
exact trade rules, criteria and verdict, performance, every version tested, robustness checks,
out-of-sample reads, execution assumptions, known weaknesses.

No market data is included. Results are from backtests on licensed minute-bar data; nothing
here was traded with real money. Every result is on the compounding basis: one account starts
at $3,000,000, every position is sized in percent of the account's net asset value (NAV), and
results are given in percent (CAGR, Sharpe ratio, maximum drawdown, worst trade as a share of
NAV) with the ending NAV.

## Reports

| Report | Scope | File |
|---|---|---|
| US index-event and related flow strategies: research summary | 55 strategies and 3 portfolios of them, 422 variations, training period 2017-2024 | [`index-events/us_index_events_summary_report.html`](index-events/us_index_events_summary_report.html) |
| Month-end stock/bond rebalancing (SPY against TLT) | One rule, 13 variations run; training 2017-2024, older history 2003-2014, validation 2025, test 2026 | [`month-end-stock-bond/month_end_stock_bond_report.html`](month-end-stock-bond/month_end_stock_bond_report.html) |
| Four-strategy combined book | One account running four rules together, and each of the four; training 2017-2024, validation 2025 | [`combined-book/combined_book_report.html`](combined-book/combined_book_report.html) |
| US stock momentum book | 50 long and 50 short of 800 liquid stocks, monthly; training 2017-2024, two out-of-sample reads to October 2026, both inconclusive; exit rules on QQQ, a QQQ-core combination | [`momentum/momentum_book_report.html`](momentum/momentum_book_report.html) |

Each report is one self-contained HTML file (the first is about 2.6 MB, the others 0.2 to 0.3 MB).
GitHub shows them as source: download the repository and open the files in a browser.

## US index-event and related flow strategies

The strategies trade around index events (additions, deletions and migrations in the S&P,
Russell, Nasdaq-100 and MSCI indexes), the rebalancing flow of leveraged ETFs, and pre-market
and after-hours trading.

55 strategies were tested, and 3 portfolios of them. Status of each strategy, judged on the
variation the report shows for it:

| Status | Strategies |
|---|---|
| Passes screen | 1 |
| Below multiple-testing hurdle | 2 |
| Below minimum CAGR hurdle | 2 |
| Too few observations | 19 |
| Fails screen | 31 |
| Total | 55 |

### Screening criteria

Applied in this order to every version, on returns net of costs and borrow, over the training
period. The first rule that applies sets the verdict.

| # | Rule | Threshold | Verdict |
|---|---|---|---|
| 1 | Too few independent event dates | fewer than 30 | Too few observations |
| 2 | Net Sharpe ratio below the rejection line | below 0.7 | Fails screen |
| 3 | Net loss over the full training period | net CAGR below 0 % | Fails screen |
| 4 | Net loss over the last two years | net CAGR below 0 %, with at least 30 trades in them | Fails screen |
| 5 | Net Sharpe not above the strategy's own multiple-testing threshold SR₀ | depends on the number of versions tested and the years of data | Below multiple-testing hurdle |
| 6 | Net CAGR too small to stand alone | below 5 % a year | Below minimum CAGR hurdle |
| 7 | None of the above | | Passes screen |

SR₀ is the Sharpe ratio that the best of N versions with no true edge would be expected to
reach by chance (the benchmark of the deflated Sharpe ratio, Bailey and López de Prado 2014).
N is counted per strategy: every version of that strategy that was backtested, including
versions of the same trade tested in early exploration.

### Results

| Status | Variations (portfolios included) |
|---|---|
| Fails screen | 186 |
| Too few observations | 154 |
| Passes screen | 42 |
| Below minimum CAGR hurdle | 26 |
| Below multiple-testing hurdle | 5 |
| Passes screen (the index-event combined book) | 1 |
| Exploratory, no status | 8 |
| Total | 422 |

All 42 passing variations belong to one strategy.

### The one strategy that passed in training, and what happened next

**S&P 600-to-400 promotion short.** When S&P moves a stock from the SmallCap 600 to the MidCap
400, short the stock on the morning after the announcement (volume-weighted average price of
09:35-10:00), hold an equal amount of the MidCap 400 ETF (MDY) as a hedge, and close both at
the official close of the last trading day before the change takes effect.

| | Training 2017-2024 |
|---|---|
| Trades / distinct entry dates | 111 / 95 |
| Net CAGR | 6.47 % |
| Net Sharpe ratio (daily NAV returns) | 1.61 |
| Maximum drawdown / worst trade, of NAV | −5.91 % / −2.62 % |
| Ending NAV, from $3,000,000 | $4,948,694 |
| Variations that could have been selected N / threshold SR₀ | 121 / 0.92 |
| Deflated Sharpe ratio, at the batch count of 4 trials | 96.2 % |

**Out of sample it did not hold.**

- 2025 (validation, read after the rule was fixed): 14 trades, net return −15.9 % of NAV,
  maximum drawdown −21.0 % from the running peak since the training start, t −1.36 over 5
  announcement dates. Three trades (KTOS, HL, MP) lost 18-28 % each after the hedge and make up
  106 % of the loss. No trade in the eight training years had lost 10 %.
- 2026, January-October (test, read once): positive, net return +4.2 % of NAV (maximum drawdown
  −24.7 % from the running peak since the training start), gross +1.93 % per announcement date
  with t = 2.02. The threshold written down before the read was t ≥ 3: not met.
- 2025 and 2026 together: mean −0.77 % per announcement date, t = −0.43 over 15 dates.

**Why 2025 lost.** The three stocks rose steadily through a nine-night holding period. Short
interest rose during the holds, so this was not forced covering. They had 59-112 % annualised
volatility, which with nine nights put 11-21 % of risk on each trade against 3.5 % for a typical
training trade: the rule sizes every trade by the same cap, whatever the volatility or the
holding period. In the training period, stocks that had risen more before the announcement
were, if anything, better shorts (rank correlation +0.19 between the 60-day run-up and the
hedged net return); in 2025 the sign was reversed (−0.54 over 14 trades). One year of 14
trades cannot show whether the relationship changed.

**Independent recomputation.** A second script, written from the rule text and starting from
raw minute bars, reproduced the earlier fixed-size backtest: 111 of 111 trades within 0.1
percentage point. The report marks the compounded row as not independently replicated. The same
audit found that at least 16 qualifying migrations had not been traded because of errors in the
event list; with them the 127-trade book has a marked Sharpe ratio of 1.56 against 1.61. It
also found assumptions with no data behind them: every short is assumed borrowable at a
guessed 2 % a year, and the short-sale price test (Rule 201), which would have applied on 10
of the 111 entries, is ignored.

**Status.** Both out-of-sample segments are used up. Changes considered after seeing 2025
(volatility-scaled sizing, a stop-loss) can only be tested on events after October 2026. The
strategy is on paper only; paper trading reached its 10 % drawdown stop on 2026-11-02.

## Strategies tested after the overview (reports of 2026-11-28)

The overview was closed on 2026-11-23. Five more items were tested afterwards. Two were rejected
at the screen (dividend pay-date reinvestment, and the quarterly reset of the S&P 500
equal-weight index). Three have their own reports. All figures are backtests of one account
compounded from $3,000,000 with positions sized in percent of NAV, net of estimated costs.

### Month-end stock/bond rebalancing

Five trading days before each month-end, sell whichever of SPY (S&P 500 ETF) and TLT (20+ year
Treasury ETF) has returned more since the previous month-end and buy the other; close both at
the month-end. The idea: funds with fixed stock/bond weights rebalance around the month-end.

| Sample | Month-ends | Result |
|---|---|---|
| Training 2017-2024 | 96 | net CAGR 3.06 %, net Sharpe 0.84, maximum drawdown −4.74 %, worst trade −1.48 % of NAV, ending NAV $3,816,126; t 2.53; status Below minimum CAGR hurdle |
| Older history 2003-2014 (daily closes) | 127 | net Sharpe 0.77, t 2.56 |
| Validation 2025 (read once) | 12 | net return +0.4 %, maximum drawdown −3.1 %, t 0.16; label "unclear" |
| Test January-October 2026 (read once) | 10 | net return −3.6 %, maximum drawdown −4.1 %, t −2.17; label "stop" |

Under the decision rule written before the out-of-sample reads, the rule is closed as a
stand-alone candidate. 13 variations of the trade were run; the training Sharpe ratio clears the
multiple-testing threshold at both counts the report gives (0.37 at the batch's 4 trials,
deflated Sharpe ratio 78.0 %; 0.57 at the 11 variations that could have been selected). The
report gives the mechanism checks and where they stopped holding.

### Four-strategy combined book

One account runs four rules and sizes each day's orders together: a month-end stock/bond gap
trade, a monthly rotation between risk and defensive ETFs, same-day purchases of large stocks
that gap down at the open without news, and short sales of recent IPOs before their lock-up
expires.

| | Training 2017-2024 | Validation 2025 (read once) |
|---|---|---|
| Net CAGR (validation: return over the year) | 8.70 % | +3.8 % |
| Net Sharpe ratio (daily NAV returns) | 1.38 | 0.49 |
| Maximum drawdown | −10.58 % | −9.5 % |
| Worst trade, of NAV | −2.27 % | −0.96 % |
| Ending NAV | $5,839,158 (from $3,000,000) | $6,063,743 |
| Status or label | Passes screen | "unclear" (t −0.11 over 45 entry dates) |

In the validation year one member, the gap-down buy, lost 5.8 % as an account of its own. Each
member alone is weak: two of the four fail the screen and two are below the multiple-testing
hurdle. The members were chosen on the same training data that measures the book, so the
training figure is an upper estimate. Under the rule written before the read, no test-period
read follows an "unclear" label. Paper trading of the book began on 2026-11-30.

### US stock momentum book

At each month-end, rank the 800 most-traded US stocks by their return from twelve months ago
to one month ago; buy the top 50 and short the bottom 50, sized to a volatility budget, with a
stop on shorts and a cap on doubled winners. The report also covers a QQQ core with this book
on top, seven exit rules for an index holding, and how professional investors handle crash risk.

| Sample | Result |
|---|---|
| Training 2017-2024 | net Sharpe 0.92, net CAGR 14.71 %, ending NAV $8,975,167, maximum drawdown −15.6 % from the running NAV peak; verdict Passes, 0.100 above the threshold of 0.82 for 57 versions; deflated Sharpe ratio 72.1 % at its own 26 versions (threshold 0.71); 61.0 % at 57, 58.7 % at 67 and 56.5 % at 78 versions |
| First read, 2025 | net return 18.3 %, net Sharpe 0.89; t 1.36 over 12 rebalance dates; outcome inconclusive |
| Second read, January 2025 to October 2026 | t 1.13 over 22 dates (12 of them the 2025 dates already read); the 10 new dates of 2026 gave t −0.15; outcome inconclusive |
| QQQ core 70 % + 0.75 × the book | missed its own training test (information ratio 0.36 against 0.5); 7.42 points ahead of QQQ total return over the second read, 7.11 of them from 2025, which was seen before the combination was chosen (−0.46 points in 2026 alone); net Sharpe 0.85 against 0.87 for QQQ (0.65 against 0.80 in 2026), with a deeper maximum drawdown from the running NAV peak (−24.8 % against −22.8 %; in 2026 −18.0 % against −12.0 %) |
| Exit rules on QQQ | none taken further: on the decision series 16 of 18 rule and re-entry combinations met the first drop criterion, 1 more was dropped by the single-episode test, and the one kept (month-start stop: back in after five closes above the 200-day average) did not carry over to the other series |

Where the result is thin: one trade and the doubled winners carry most of the profit, the
short side lost money in total, at the high cost tier the net Sharpe ratio falls to 0.71 and the
verdict would be Below multiple-testing threshold, and at a 10 % borrow fee the second read's t
falls to 0.83. On the 10 rebalance dates of 2026 the book averaged −49 basis points per date.
The next step under the rules is paper tracking; nothing was traded with real money. Earlier files of the study call the outcome
"inconclusive" by another name; the report explains the outcome words.

## How to read the reports

Each report of 2026-12-01 opens with a summary: the out-of-sample evidence, the key figures
beside SPY and QQQ total return from the same $3,000,000, and the decisions still open. One row
per strategy follows, then one section per strategy: hypothesis and rule, performance by year
and month, risk, statistical confidence (t-statistic, probabilistic and deflated Sharpe ratios,
the multiple-testing threshold at each trial count, minimum track record length), every
variation with its outcome, costs and capacity, and the limitations. A portfolio section and
the data, cost scenarios and method close each report, with the meaning of each status word.

The input-file list at the end of each report (and the "Reproducibility" section of the momentum
report) refers to the private research repository that holds the code and data pipeline.
