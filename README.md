# GARCH Volatility Comparison Across Four Equity Indices

## Description

This project compares daily returns and volatility in the S&P 500, EURO STOXX 50, Nikkei 225, and FTSE 100 from 2010 to 2025. It uses separate GARCH(1,1) models for each index to study volatility patterns and evaluate volatility forecasts. The project is intended for students learning financial time-series analysis.

## Requirements

- Python 3.15 (the version used in the current project environment).
- Packages listed in `requirements.txt`: NumPy, pandas, yfinance, Matplotlib, seaborn, arch, statsmodels, SciPy, and Jupyter.
- Internet access is needed when running Module 1 to download data from Yahoo Finance.



## Installation

Run these commands from the project directory with Python 3.15 to install the required packages:

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```


## Usage

Run the notebooks in order from `notebooks/`:

1. `01_data_collection.ipynb` downloads daily data, checks `Close` against `Adj Close`, reviews dates and missing values, and creates percentage log returns using `100 × ln(P_t / P_{t-1})`.
2. `02_eda.ipynb` creates return summaries and plots, including daily log returns, return distributions, and 21-session rolling volatility.
3. `03_garch_estimation.ipynb` fits constant-mean GARCH(1,1) models with Normal and standardized Student-t errors for each index.
4. `04_diagnostics.ipynb` checks the fitted models' residuals.
5. `05_market_comparison.ipynb` compares model estimates and persistence across the four indices.
6. `06_volatility_forecasting.ipynb` evaluates forecasts against a rolling 21-session benchmark, using data through 2022 for fitting and 2023–2025 for evaluation.

Module 1 needs internet access; later notebooks use its saved processed data. For example, running Module 2 reads `data/processed/returns_pct.csv` and refreshes `outputs/tables/return_summary.csv` and the figures in `outputs/figures/`. The expected outputs are CSV tables and PNG charts; the notebook displays summaries and plots as it runs. Existing output files are provided, but rerunning earlier modules may replace them.

## Project structure

- `data/raw/` — downloaded source data from Yahoo Finance.
- `data/processed/` — cleaned price series and percentage log returns used by the analysis.
- `notebooks/` — six ordered notebooks for data collection, exploratory analysis, GARCH fitting, diagnostics, comparison, and forecasting.
- `outputs/tables/` — generated data checks, model estimates, diagnostics, and forecast metrics in CSV format.
- `outputs/figures/` — generated plots in PNG format.
- `reports/` — project handoff and progress notes.
- `requirements.txt` — Python package requirements.
- `README.md` — setup and project guide.




## Credits

Project author: Sicheng Lu.
Data: Yahoo Finance, accessed through the `yfinance` Python library.
