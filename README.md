# Portfolio Optimization using Modern Portfolio Theory

## Overview
This project implements Modern Portfolio Theory (Markowitz, 1952) to find 
optimal stock portfolio allocations using Monte Carlo simulation. It analyzes 
5 stocks (AAPL, MSFT, GOOGL, AMZN, JPM) using 5 years of historical price data 
to identify the efficient frontier and two key portfolios: the maximum 
Sharpe ratio portfolio and the minimum volatility portfolio.

## Methodology
1. Downloaded daily closing prices (2019-2024) using the yfinance API
2. Calculated daily returns and annualized expected returns & covariance matrix
3. Simulated 10,000 random portfolio weight combinations
4. Calculated expected return, volatility, and Sharpe ratio for each
5. Identified the efficient frontier and two optimal portfolios

## Results

| Portfolio | Expected Return | Volatility | Sharpe Ratio |
|---|---|---|---|
| Max Sharpe Ratio | 33.96% | 28.68% | 1.1842 |
| Min Volatility | 24.16% | 25.56% | 0.9454 |

**Max Sharpe Ratio weights:** AAPL 56.27%, JPM 32.63%, AMZN 6.22%, MSFT 2.86%, GOOGL 2.02%

**Min Volatility weights:** AMZN 39.26%, MSFT 20.02%, JPM 14.12%, GOOGL 13.69%, AAPL 12.92%

## Visualization
![Efficient Frontier](efficient_frontier.png)

## Tools Used
Python, pandas, numpy, matplotlib, yfinance

## Limitations & Future Work
- Random sampling approximates but doesn't guarantee the true efficient frontier — 
  a future version could use `scipy.optimize` for exact optimization
- Assumes a 0% risk-free rate for Sharpe ratio calculation
- Historical returns don't guarantee future performance

## How to Run
1. Clone this repo
2. Install dependencies: `pip install yfinance pandas numpy matplotlib`
3. Run `portfolio_analysis.ipynb`
