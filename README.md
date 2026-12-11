# Value at Risk and Expected Shortfall for AAPL

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Akhmedov1231/var-expected-shortfall/blob/main/var_expected_shortfall.ipynb)

One-day Value at Risk (VaR) and Expected Shortfall (ES) at the 95% confidence level for Apple (AAPL), estimated from daily log returns for 2022–2024 with four methods.

## Methods

| Method | How VaR and ES are computed |
|---|---|
| Historical | VaR is the 5% percentile of observed returns; ES is the average of the returns below it. No distributional assumption. |
| Parametric, normal | VaR = μ − z₀.₉₅·σ; ES = μ − σ·φ(z₀.₉₅)/0.05. |
| Parametric, Student-t | Student-t with 6 degrees of freedom, scaled to the same variance as the data, so the tails are fatter than normal. |
| Monte Carlo | 10,000 simulated one-day returns with the historical mean and volatility; VaR and ES are read from the simulated distribution. |

The notebook also reports the skewness and excess kurtosis of the returns, which show how far they are from normality, and ends with a table comparing all four methods.

## Repository structure

```
var_expected_shortfall.ipynb   analysis notebook
requirements.txt               Python packages
```

## How to run

The easiest way is the **Open in Colab** button above. To run it locally:

```bash
pip install -r requirements.txt
jupyter notebook var_expected_shortfall.ipynb
```

Price data is downloaded from Yahoo Finance with `yfinance`. The sample period is fixed, and the Monte Carlo step uses a fixed random seed, so the results are reproducible.

## Author

**Eldor Akhmedov**
