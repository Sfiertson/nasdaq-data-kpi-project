# NASDAQ Stock Data Quality Project

This project collects historical stock price data from Yahoo Finance for five NASDAQ companies and assesses the dataset quality using basic descriptive statistics, visualizations, and selected data quality KPIs.

## Companies and Tickers

| Company | Ticker | Period |
|---|---|---|
| AMD | AMD | 1 year |
| NVIDIA | NVDA | 9 months |
| Apple | AAPL | 6 months |
| Amazon | AMZN | 3 months |
| Microsoft | MSFT | 1 month |

## Data Source

The data was collected using the Yahoo Finance API through the `yfinance` Python library.

## Project Files

- `main.ipynb` — Jupyter Notebook with data collection and analysis
- `data_card.md` — dataset documentation and KPI assessment
- `*_stock_data.csv` — downloaded stock datasets for each company

## Analysis Includes

- Data download from Yahoo Finance
- Closing price extraction
- Descriptive statistics
- Missing values check
- Basic visualization
- ADF test for trend/stationarity
- Latency check using dataset date range

## Libraries Used

```bash
pip install yfinance pandas matplotlib statsmodels