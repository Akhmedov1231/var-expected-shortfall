# Value at Risk and Expected Shortfall for AAPL

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Akhmedov1231/var-expected-shortfall/blob/main/var_expected_shortfall.ipynb)

One-day Value at Risk (VaR) and Expected Shortfall (ES) at the 95% confidence level for Apple (AAPL), estimated from one year of daily log returns with four methods.

![Historical VaR and Expected Shortfall](figures/historical_var_es.png)

## Results

| | Historical | Parametric, normal | Parametric, Student-t | Monte Carlo |
|---|---|---|---|---|
| VaR (95%) | −2.200% | −2.419% | −2.159% | −2.199% |
| Expected Shortfall | −3.005% | −2.834% | −2.966% | −2.800% |

- The returns have positive skewness (0.39) and excess kurtosis of 3.35, so their tails are fatter than normal.
- Because of the fat tails, the historical ES is larger than the normal and Monte Carlo ES, and the Student-t model gives a larger ES than the normal one.
- The Monte Carlo simulation draws from a normal distribution, so its estimates are close to the parametric normal ones.

| Parametric (normal) | Monte Carlo |
|---|---|
| ![Parametric normal](figures/parametric_normal_var_es.png) | ![Monte Carlo](figures/monte_carlo_var_es.png) |

## Methods

| Method | How VaR and ES are computed |
|---|---|
| Historical | VaR is the 5% percentile of observed returns; ES is the average of the returns below it. No distributional assumption. |
| Parametric, normal | VaR and ES from the mean and standard deviation of returns under a normal distribution. |
| Parametric, Student-t | Student-t with 6 degrees of freedom, scaled to the variance of the data, so the tails are fatter than normal. |
| Monte Carlo | 10,000 simulated one-day returns with the historical mean and volatility; VaR and ES are read from the simulated distribution. |

## Repository structure

```
var_expected_shortfall.ipynb   analysis notebook with outputs
figures/                       plots used in this README
requirements.txt               Python packages
```

## How to run

The easiest way is the **Open in Colab** button above. To run it locally:

```bash
pip install -r requirements.txt
jupyter notebook var_expected_shortfall.ipynb
```

## Known limitations

- The sample is the year before the day the notebook is run, so running it again downloads new data and gives different numbers from the table above. The final comparison cell was not executed in the saved run.
- The normal VaR is computed as −(μ − z·σ), which flips the sign of the mean return. For daily returns the mean is close to zero, so the effect on the result is small.
- The Student-t ES formula gives about 3% (relative) less than the exact ES of a variance-scaled Student-t distribution.
- Recent `yfinance` versions no longer return an `Adj Close` column by default; `yf.download(..., auto_adjust=False)` restores it.

## Author

**Eldor Akhmedov**
