# Stock Price Forecasting Using Prophet

Can a tuned Prophet model beat simple baselines at forecasting Indian stock prices one week ahead?

**Short answer: no.** Prophet was worse than a naive "last close" forecast on all four stocks.

## Results

Walk-forward test, Jul–Dec 2024, 5-trading-day horizon, 125 forecasts per stock.

| Stock | Naive MAPE | Prophet MAPE | Prophet MAE ÷ naive MAE |
|---|---|---|---|
| Adani Green Energy | 3.81% | 8.28% | 2.16 |
| Adani Energy Solutions | 4.56% | 5.74% | 1.20 |
| Reliance Infra | 5.78% | 10.12% | 1.76 |
| Bajaj Electricals | 2.06% | 6.65% | 3.19 |

Drift and ARIMA(1,1,1) baselines landed within about 10% of naive. No model beat naive by a meaningful margin, which is consistent with short-horizon prices behaving close to a random walk.

![MAE relative to naive](notebook/images/mae_vs_naive.png)

## Method

- **Data:** daily adjusted closes, Jan 2020 – Dec 2024, via yfinance (2 BSE and 2 NSE stocks).
- **Validation:** expanding-window walk-forward, with a new forecast origin every 5 trading days.
- **Prophet:** fit on log prices; hyperparameters tuned on a separate validation window, and the test window evaluated once.
- **Baselines:** naive, drift, ARIMA(1,1,1).
- **Metrics:** MAPE, MAE, RMSE, directional accuracy, and MAE relative to naive.

## Run it

```
pip install -r requirements.txt
jupyter notebook notebook/stock_forecasting_walk_forward.ipynb
```

The first run downloads the data (cached to `notebook/data/`) and takes a few minutes.

## Repo layout

```
notebook/   current notebook, plus results/, images/, data/
archive/    v1 (single train/test split, no baselines)
```

## Iteration log

- **v1 (`archive/`):** one train/test split scored on 7 forecast days per stock, with no baseline. Prophet looked accurate (MAPE 3–4% on three stocks), but the sample was tiny and nothing was compared against.
- **v2 (current):** walk-forward validation, separate tuning window, and baselines. This showed that v1's results did not hold up against a naive forecast.

## Limitations

25 overlapping forecast origins per stock, one test window, price history only, and event-driven shocks in the test period (for example, the Adani group selloff in late November 2024). Details are in the notebook.

## License

See [LICENSE](LICENSE).
