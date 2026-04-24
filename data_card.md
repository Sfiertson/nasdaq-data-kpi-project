
---

### `data_card.md`

```markdown
# Data Card – NASDAQ Stock Price Dataset

## 1. Dataset Overview

This dataset contains historical stock price data for five NASDAQ-listed companies. The data was collected using the Yahoo Finance API through the Python `yfinance` library.

The main focus of this dataset is the daily closing stock price.

## 2. Source of Data

The data source is Yahoo Finance, accessed through the `yfinance` Python package.

Yahoo Finance provides historical financial market data, including open price, high price, low price, closing price, adjusted close price, and trading volume.

The data was collected automatically using Python.

## 3. Selected Companies

| Company | Ticker | Period |
|---|---|---|
| AMD | AMD | 1 year |
| NVIDIA | NVDA | 9 months |
| Apple | AAPL | 6 months |
| Amazon | AMZN | 3 months |
| Microsoft | MSFT | 1 month |

Each company uses a different time period, as required by the assignment.

## 4. Data Description

Each dataset contains historical stock data with the following fields:

- Date
- Open
- High
- Low
- Close
- Volume
- Company
- Ticker

For the main analysis, the `Close` price was used because it represents the final trading price of the stock for each trading day.

## 5. Data Collection Method

The data was downloaded using the following Python libraries:

- `yfinance`
- `pandas`
- `matplotlib`
- `statsmodels`

The data was saved into separate CSV files for each company.

## 6. KPI Assessment

### 6.1 Completeness

Completeness measures whether the dataset contains missing values.

The dataset was checked for missing values using Python. The number of missing values was calculated for each company.

Overall, the dataset has high completeness because Yahoo Finance provides structured historical market data. Any missing records are usually related to non-trading days such as weekends or holidays, which are expected in stock market datasets.

### 6.2 Latency

Latency measures how up-to-date the dataset is.

The minimum and maximum dates were checked for each dataset. The latest available date shows how recent the downloaded data is.

Since the data was collected directly from Yahoo Finance, the latency is low and the data is relatively up to date.

### 6.3 Accuracy

Accuracy measures whether the data is reliable and correct.

The dataset is considered accurate because it comes from Yahoo Finance, a widely used financial data provider. Basic visual inspection was also used to check whether the closing price movements looked realistic.

However, the data was not independently verified against another financial source, so small differences may exist.

### 6.4 Consistency

Consistency measures whether all datasets follow the same format.

All five company datasets follow the same structure and contain similar columns such as Date, Open, High, Low, Close, and Volume.

This makes the dataset consistent and easy to compare across companies.

## 7. Descriptive Statistics

Basic descriptive statistics were calculated for the closing price of each company.

The statistics include:

- Count
- Mean
- Standard deviation
- Minimum value
- Maximum value
- Quartiles

These statistics help understand the distribution and volatility of the stock prices.

## 8. Basic Visualization

Line charts were created for each company to visualize the closing stock price over time.

The visualizations help identify trends, price changes, and possible volatility in the stock price data.

## 9. Trend Analysis

The Augmented Dickey-Fuller test was used to check whether the closing price time series is stationary or has a trend.

In general:

- If p-value < 0.05, the data is likely stationary.
- If p-value > 0.05, the data is likely non-stationary and may contain a trend.

Stock price data is often non-stationary because financial markets usually change over time.

## 10. Limitations

This dataset has some limitations:

- It only includes five companies.
- Each company uses a different time period.
- The analysis focuses mainly on closing prices.
- The data was not compared with another financial data provider.
- Stock prices can be affected by market events, news, and economic conditions.

## 11. Conclusion

The dataset is complete, consistent, and suitable for basic financial analysis. It can also be used as a simple training dataset for AI or machine learning models.

Yahoo Finance provides structured and accessible data, making it useful for educational projects. However, for professional financial modeling, the data should be validated with additional sources and more advanced quality checks.