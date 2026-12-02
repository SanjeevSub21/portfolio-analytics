# Nifty 500 Stock Selection & Portfolio Analytics

A Python-based project that screens the Nifty 500 using six price and
fundamental rules, builds an equal-weighted 30-stock portfolio, measures its
risk-adjusted performance against the Nifty 500 index, and validates the
selection method on genuinely unseen data with a train-test split.

## What This Project Does
- Pulls the Nifty 500 constituent list and daily price data (Oct 2023 – Oct 2026)
  for all 500 stocks plus the Nifty 500 benchmark (^CRSLDX) using yfinance
- Cleans the data, removing stocks with more than 5% missing prices
  (441 stocks remain)
- Calculates annualized return, volatility, Sharpe ratio and beta for every stock,
  and pulls financial ratios (profit margin, P/E, debt to equity)
- Screens stocks with six rules: return above the median, beta ≤ 1.2,
  Sharpe ≥ 0, profit margin ≥ 10%, P/E between 0 and 50, and debt to equity ≤ 1
- Ranks the survivors by Sharpe ratio and holds the top 30 in equal weights
- Compares the portfolio with the Nifty 500 on return, volatility, Sharpe,
  Treynor, beta, Jensen's alpha and maximum drawdown
- Builds a correlation matrix and runs a Monte Carlo simulation (50,000
  portfolios) to place the equal-weighted portfolio on the efficient frontier
- Validates the method on unseen data: stocks are selected using only
  Dec 2023 – Jun 2025 data and evaluated on Jul 2025 – Oct 2026 returns,
  avoiding the look-ahead bias of selecting and testing on the same period

## Presentation
The full findings are summarised in [Presentation.pdf](Presentation.pdf).

<!-- To show charts here: edit this README on GitHub and drag chart images into this section. -->

## Tools Used
- Python (pandas, numpy, yfinance, matplotlib, seaborn)
- Jupyter Notebook

## Key Findings

**Stock selection**
- The six rules narrowed 441 stocks to 34 (221 after return, 107 after beta,
  107 after Sharpe, 63 after profit margin, 38 after P/E and 34 after debt);
  the top 30 by Sharpe ratio formed the portfolio
- The Sharpe filter removed no stocks: every stock with an above-median return
  was already beating the 6% risk-free rate
- Federal Bank had the strongest risk-adjusted return among the selected stocks
  (Sharpe ratio: 1.09), followed by Karur Vysya Bank (1.08), Aegis Logistics
  (1.01) and Oracle Financial Services (0.94)
- Healthcare dominates the portfolio with 10 of the 30 stocks, followed by
  financial services with 6

**Full-period performance (Dec 2023 – Oct 2026)**
- ₹1,00,000 in the portfolio grew to **₹2,04,235**, versus **₹1,20,617** in
  the Nifty 500
- Annual return of 26.39% versus 7.68%, with only slightly higher volatility
  (15.28% versus 14.58%)
- Sharpe ratio of 1.33 versus 0.12, Treynor ratio of 0.23 versus 0.02, and a
  Jensen's alpha of 18.9% a year
- Beta of 0.90 and a smaller maximum drawdown (−15.77% versus −18.84%), so the
  portfolio was less sensitive to the market and fell less in its worst period

**Diversification and correlation**
- Most stock pairs had low correlations of 0.1–0.3; the highest (~0.5) were
  within the same sector, such as Lupin and Sun Pharma, SBI and Federal Bank,
  and Bajaj Auto and Hero MotoCorp
- The portfolio's volatility (15.28%) was lower than that of every one of the
  30 stocks individually (about 19% to 52%), showing the benefit of
  diversification

**Efficient frontier**
- Among 50,000 simulated weightings, the max Sharpe portfolio reached about
  33% return at 17% risk and the minimum-risk portfolio about 23% at 14% risk
- The equal-weighted portfolio (26.39% at 15.28% risk) sits between the two

**Train-test result (the key validation step)**
- To avoid look-ahead bias, stocks were re-selected with the same six rules
  using only Dec 2023 – Jun 2025 data (26 stocks passed), then tested on a
  genuinely unseen Jul 2025 – Oct 2026 period
- The market fell in the test period. The portfolio returned **−2.6%** a year
  versus **−5.7%** for the Nifty 500 (Sharpe ratio −0.60 versus −0.88): a
  modest but genuine outperformance of about **3 percentage points** a year
- The full-period alpha of 18.9% shrank sharply on unseen data, showing that
  most of the original outperformance came from look-ahead bias; the
  train-test result is the more credible measure of the method

## Limitations
- Financial ratios come from Yahoo Finance as current values, not historical
  ones, so the train-test check is fully fair on prices but not on fundamentals
- The constituent list is today's Nifty 500 (from Wikipedia), which excludes
  companies that left the index during the period (survivorship bias)
- Does not account for transaction costs, taxes, or the cost of daily
  rebalancing to equal weights
- The test period covers 16 months in a falling market, which is a limited
  window for judging long-term robustness
- The 6% risk-free rate is a constant assumption
- Past performance does not guarantee future returns


## Author
Sanjeev Subramaniam — MSc Business Analytics, MAHE Manipal
[LinkedIn](https://www.linkedin.com/in/sanjeevsubramaniam)
