# S&P500 Temporal Segmentation

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>
  <img src="https://img.shields.io/badge/status-60%25%20complete-yellow?style=for-the-badge"/>
</p>

Quantitative temporal segmentation of the **S&P500** from 2000 to present — using clustering algorithms to identify distinct market periods based on return and volatility regimes, and mapping them against major macroeconomic events.

---

## Overview

The S&P500 does not behave uniformly over time. Different periods exhibit fundamentally different characteristics — high returns with low volatility, low returns with extreme volatility, or prolonged sideways movement. Identifying and classifying these periods provides a quantitative foundation for portfolio management, risk assessment, and strategy calibration.

This project applies unsupervised clustering to segment the S&P500 timeline into statistically distinct market regimes — combining return and volatility signals to produce a data-driven classification of market history since 2000.

---

## What this project does

**Feature engineering**
- Rolling return calculations at multiple horizons
- Rolling volatility estimates (standard deviation, realized volatility)
- Derived indicators from price (momentum, trend strength, drawdown from peak)

**Temporal segmentation via clustering**
- Applies clustering algorithms (K-Means, with DBSCAN as alternative) to return and volatility features
- Identifies statistically distinct market periods
- Labels each trading day with its corresponding market regime

**Analysis & visualization**
- S&P500 price series with segment classification overlaid
- Return and volatility distribution by segment
- Segment duration and frequency statistics
- Mapping of segments against major macroeconomic events (dot-com crash, 2008 GFC, COVID, etc.)

---

## Market segments

The core segmentation is built on two axes:

| Axis | Description |
|---|---|
| **Returns** | Average return level during the period (positive / neutral / negative) |
| **Volatility** | Realized volatility level (low / medium / high) |

The combination of these two axes produces segments such as:
- High return / low volatility — bull market conditions
- Negative return / high volatility — crisis or correction periods
- Low return / high volatility — uncertain or transitional markets
- Low return / low volatility — sideways / consolidation periods

---

## Roadmap

- **HMM extension** — apply Hidden Markov Models for probabilistic regime classification
- **Economic cycle mapping** — align segments with NBER expansion/recession dates
- **Drawdown regimes** — classify periods by depth of drawdown from all-time highs
- **Trend vs. mean-reversion** — identify whether each segment favors momentum or contrarian strategies
- **Cross-asset validation** — compare S&P500 segments with other indices and asset classes
- **Connection with GGAL analysis** — study how Argentine market regimes correlate with US market segments

---

## Key context: S&P500 from 2000

The dataset starts at the peak of the dot-com bubble — one of the most significant market tops in history — and covers more than two decades including:

- **2000–2002** dot-com crash
- **2008–2009** Global Financial Crisis
- **2020** COVID crash and recovery
- **2022** rate hike cycle and bear market

This makes the dataset an exceptionally rich testing ground for regime classification under diverse macroeconomic conditions.

---

## Results & outputs

- 📊 **Interactive Bloomberg-style charts** (Plotly):
  - S&P500 candlestick chart with segment labels overlaid
  - Return and volatility scatter plot by segment
  - Segment timeline and transition chart
- 📋 **Summary tables:**
  - Segment statistics (mean return, volatility, duration, frequency)
  - Event mapping table

---

## Tech stack

| Tool | Purpose |
|---|---|
| `Python` | Core language |
| `scikit-learn` | Clustering algorithms (K-Means, DBSCAN) |
| `pandas` / `NumPy` | Data manipulation and feature engineering |
| `statsmodels` | Statistical analysis |
| `scipy` | Distance metrics and statistical tests |
| `yfinance` | Historical price data |
| `Plotly` | Interactive visualizations |
| `Jupyter Notebook` | Development and presentation environment |

---

## Project structure

```
sp500-temporal-segmentation/
│
├── notebooks/
│   └── sp500_temporal_segmentation.ipynb  # Main analysis notebook
│
├── src/
│   └── (core Python modules and helper functions)
│
├── data/
│   └── (auto-downloaded via yfinance)
│
├── images/
│   └── (exported chart previews)
│
└── README.md
```

---

## How to run

```bash
# Clone the repository
git clone https://github.com/JonatanSiracusa/sp500-temporal-segmentation.git
cd sp500-temporal-segmentation

# Install dependencies
pip install -r requirements.txt

# Launch the notebook
jupyter notebook notebooks/sp500_temporal_segmentation.ipynb
```

---

## Related projects

This project is part of a broader quantitative analysis suite:

- [Quantitative Market Regimes](https://github.com/JonatanSiracusa/quantitative-market-regimes) — similar approach applied to GGAL with HMM
- [Market Risk — VaR & GARCH](https://github.com/JonatanSiracusa/market-risk-var-garch)

---

## Status

🟡 **60% complete** — core clustering and segmentation functional. Extended regime analysis and event mapping in progress.

---

## Author

**Jonatan Siracusa**
[LinkedIn](https://www.linkedin.com/in/ajsiracusa) · [GitHub](https://github.com/JonatanSiracusa) · [Medium](https://jonatansiracusa.medium.com)
