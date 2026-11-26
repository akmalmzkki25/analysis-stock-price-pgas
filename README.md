# analysis-stock-price-pgas

Modeling, simulation and optimization project that studies and simulates the share price of the Indonesian gas company with ticker `PGAS.JK` using Monte Carlo methods. Everything is in one Jupyter notebook written to run in Google Colab.

## What the notebook does

1. Downloads historical prices for `PGAS.JK` with `yfinance`: a historical window from 5 July 2021 to 5 July 2022 and an actual window from 5 July 2022 to 3 January 2023, and saves them as CSV files.
2. Plots the historical and actual closing prices.
3. Runs a basic Monte Carlo simulation of future prices from the mean and standard deviation of daily returns (200 paths over 132 trading days, plus a single-path run).
4. Estimates binomial model parameters in two ways:
   - the Cox-Ross-Rubinstein (CRR) model, using volatility estimated from log prices and an interest rate of 5.5%;
   - an empirical model, using up and down factors and an up probability taken from historical returns.
5. Simulates 200 price paths for each model, plots the paths and their average, and overlays them on the actual prices.
6. Compares both models against the actual prices using Mean Squared Error and Mean Absolute Percentage Error, and discusses the difference in the notebook text.

## Tech stack

- Python, Jupyter Notebook (Google Colab)
- yfinance, pandas-datareader
- NumPy, pandas, SciPy
- Matplotlib

## Files

- `pgas.ipynb`: data download, simulations, model comparison and error metrics

## Running it

The notebook installs `yfinance` and `pandas_datareader` in its first cell and mounts Google Drive, so the simplest route is to open it in Google Colab and run the cells in order. Price data is fetched live, so exact numbers depend on what the data provider returns.
