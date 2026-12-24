---
title: "Tick Data"
domain: "Finance & Markets"
course: "Financial Markets"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 7 - High-Frequency Finance I"
unit: "Market Microstructure"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 7 slides; Lopez de Prado, Advances in Financial Machine Learning (2018), ch. 2"
tags: [big-data-in-finance, market-microstructure, high-frequency-data, data]
---
## Definition
**Tick data** record every event in a market (trade, quote change, order submission or cancellation) with its time stamp, price and size. The usual alternative is **bar data**: one row per fixed interval with the open, high, low and close prices (**OHLC**) and the volume.

## Properties
### Features that need care
- **Irregular spacing**: events do not arrive at equal intervals, while most [[Time Series|time series]] models assume that they do.
- **Volume of data**: one liquid stock can produce hundreds of thousands of events per day.
- **Discreteness**: prices move in multiples of the tick size.
- **Bid-ask bounce**: trade prices alternate between bid and ask, which adds negative autocorrelation (see Roll's estimator in [[Spread, Ask & bid price]]) and biases [[Realized Volatility]] at very high frequency.
- **Intraday pattern**: volume and volatility are usually high at the open and close and low around midday.
- **Cleaning**: remove errors, trades outside hours and out-of-sequence records.

### What a bar throws away
OHLC keeps four prices per interval. The order in which the high and low occurred, the sizes, the quotes and the cancellations are lost. A backtest on bars therefore cannot tell whether a limit order would have been filled.

### Alternative bars
Besides time bars, one can close a bar after a fixed number of trades (*tick bars*), shares (*volume bars*) or money (*dollar bars*). These sample more often when the market is active, and their returns tend to be closer to a normal distribution.

## Examples
Six trades aggregated into one-minute bars with `pandas`:
```python
import pandas as pd
t = pd.DataFrame({
    "time": pd.to_datetime(["09:30:01", "09:30:20", "09:30:48",
                            "09:31:05", "09:31:07", "09:31:50"], format="%H:%M:%S"),
    "price": [10.00, 10.03, 9.99, 10.02, 10.05, 10.04],
    "size": [100, 200, 300, 100, 50, 250]}).set_index("time")
bars = t["price"].resample("1min").ohlc()
bars["volume"] = t["size"].resample("1min").sum()
bars["vwap"] = (t["price"] * t["size"]).resample("1min").sum() / bars["volume"]
```
| Bar | Open | High | Low | Close | Volume | VWAP |
|---|---|---|---|---|---|---|
| 09:30 | 10.00 | 10.03 | 9.99 | 9.99 | 600 | 10.0050 |
| 09:31 | 10.02 | 10.05 | 10.02 | 10.04 | 400 | 10.0363 |

## See also
[[Limit Order Books (LOBs)]], [[Realized Volatility]], [[Volume-Weighted Average Price (VWAP)]], [[Big Data]], [[Pandas DataFrames]]
