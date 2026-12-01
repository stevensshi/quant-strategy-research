# Quant strategy research

Research write-up of a systematic US equity momentum strategy: what was tested, the fixed
criteria every version was screened against, what passed, what was rejected and why, and what
happened out of sample. The report covers the summary, why it might work, exact trade rules,
criteria and verdict, performance, every version tested, robustness checks, out-of-sample reads,
execution assumptions and known weaknesses.

No market data is included. Results are from backtests on licensed minute-bar data; nothing
here was traded with real money. Every result is on the compounding basis: one account starts
at $3,000,000, every position is sized in percent of the account's net asset value (NAV), and
results are given in percent (CAGR, Sharpe ratio, maximum drawdown, worst trade as a share of
NAV) with the ending NAV.

## Report

| Report | Scope | File |
|---|---|---|
| US stock momentum book | 50 long and 50 short of 800 liquid stocks, monthly; training 2017-2024, two out-of-sample reads to October 2026, both inconclusive; exit rules on QQQ, a QQQ-core combination | [`momentum/momentum_book_report.html`](momentum/momentum_book_report.html) |

The report is one self-contained HTML file. GitHub shows it as source: download the repository
and open the file in a browser.

## US stock momentum book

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

## How to read the report

The report opens with a summary: the out-of-sample evidence, the key figures beside SPY and QQQ
total return from the same $3,000,000, and the decisions still open. Then come the hypothesis and
rules, performance by year and month, risk, statistical confidence (t-statistic, probabilistic and
deflated Sharpe ratios, the multiple-testing threshold at each trial count, minimum track record
length), every version with its outcome, costs and capacity, and the limitations.

The "Reproducibility" section of the report refers to the private research repository that holds
the code and data pipeline.
