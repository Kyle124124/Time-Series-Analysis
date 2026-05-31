# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

An educational collection of Jupyter notebooks covering time series analysis techniques, from foundational concepts through classical statistical models, multivariate analysis, anomaly detection, and financial applications. There is no package structure, build system, or test framework — all code lives in self-contained notebooks.

## Running Notebooks

```bash
# Install dependencies (Python 3.7+)
pip install pandas numpy matplotlib statsmodels scipy arch yfinance pandas-datareader google-auth-oauthlib google-api-python-client

# Launch Jupyter
jupyter notebook
# or
jupyter lab
```

All notebooks must be run from the repository root — data files are loaded with relative paths like `pd.read_csv('catfish.csv', ...)`.

## Notebook Organization

The notebooks follow a logical learning progression:

1. **Foundations** — `Time Series Data.ipynb` → `Time Series Data Preprocessing.ipynb` → `Augmented Dickey-Fuller Test.ipynb` → `STL Decomposition.ipynb`
2. **Univariate models** — `MA Model.ipynb` → `ARMA Model.ipynb` → `SARIMA Model.ipynb` → `GARCH Model.ipynb`
3. **Multivariate models** — `VAR Model.ipynb` → `Granger Causality.ipynb`
4. **Applied** — `Anomaly Detection.ipynb` → `Model Selection.ipynb` → `Stock Forecasting.ipynb` → `GARCH Stock Modeling.ipynb` → `Investing.ipynb`
5. **Misc** — `Multi Arm Bandit.ipynb`, `Gmail API Tutorial.ipynb`, `Google Vision API.ipynb`

## Data Files

| File | Used by |
|------|---------|
| `catfish.csv` | ARMA, SARIMA, ADF Test, STL Decomposition, Model Selection, Anomaly Detection |
| `ice_cream.csv` | Time Series Data, Preprocessing |
| `ice_cream_vs_heater.csv` | VAR Model, Granger Causality |
| `ice_cream_interest.csv` | VAR Model |
| `original_series.csv` | Undo Stationary Transformations |
| `series_tickers.p` | Investing (pickled list of NASDAQ tickers) |

Stock data notebooks (`GARCH Stock Modeling.ipynb`, `Stock Forecasting.ipynb`, `Investing.ipynb`) fetch live data via `yfinance` or `pandas_datareader` — they require internet access and may need date ranges updated as market data APIs evolve.

## Common Patterns

**Date parsing** — most notebooks define a local parser and pass it to `read_csv`:
```python
parser = lambda x: datetime.strptime(x, '%Y-%m-%d')
df = pd.read_csv('catfish.csv', parse_dates=[0], index_col=0, squeeze=True, date_parser=parser)
```

**Standard imports** — virtually every notebook uses:
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from pandas.plotting import register_matplotlib_converters
register_matplotlib_converters()
```

**Stationarity** — before fitting any ARMA/SARIMA/VAR model, the ADF test (`statsmodels.tsa.stattools.adfuller`) is used to verify stationarity; differencing is applied if needed.

**ACF/PACF plots** — used throughout to determine AR and MA orders:
```python
from statsmodels.graphics.tsaplots import plot_acf, plot_pacf
plot_acf(series, lags=...)
plot_pacf(series, lags=...)
```

## Key API Notes

- `statsmodels.tsa.arima_model.ARMA` (used in ARMA Model, Model Selection) is **deprecated** in newer statsmodels — the replacement is `statsmodels.tsa.arima.model.ARIMA`.
- `squeeze=True` in `read_csv` is deprecated in pandas ≥ 1.4; use `.squeeze('columns')` after loading if you encounter warnings.
- `pandas_datareader` Stooq/FRED endpoints may require an API key or may be unreliable; `yfinance` is more stable for stock data.
