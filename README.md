# BeatS-P500
Automated Market Analysis: S&amp;P 500 Relative Outperformance Tool
# S&P 500 Relative Outperformance Tracker

This Python utility automates the process of identifying S&P 500 components that are significantly outperforming the broader market (proxied by the SPY ETF) over a trailing 2-month window.

## Features

- **Live Component Scraping**: Scrapes the current list of S&P 500 companies directly from Wikipedia.
- **Batch Market Data**: Pulls historical pricing data efficiently in chunks using the `yfinance` API.
- **Relative Performance Calculation**: Compares each stock's 2-month return against the SPY baseline.
- **Custom Alpha Filter**: Filters for stocks generating greater than **+5% excess return (alpha)** compared to the benchmark.
- **Automated Output**: Saves the curated list of outperformers to `sp500_outperformers_gt5pct_last2m.csv` for downstream analysis.

## Requirements

Ensure you have the required libraries installed:

```bash
pip install yfinance pandas lxml python-dateutil requests

Usage
Simply run the Python script to fetch the latest data, compute relative performance, and output the results:

# Run the main analysis script
# (Generates 'sp500_outperformers_gt5pct_last2m.csv')
Output Schema
The resulting CSV file (sp500_outperformers_gt5pct_last2m.csv) contains the following fields:

symbol: The official ticker symbol on the exchange.
yf: The Yahoo Finance compatible ticker symbol.
company: The name of the company.
ret_2m: The raw return of the asset over the trailing 2-month window.
excess_vs_spy: The raw excess return (Alpha) relative to the SPY benchmark over the same period.
