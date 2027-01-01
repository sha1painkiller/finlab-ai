# FinLab Best Practices and Anti-Patterns

This document contains critical coding patterns, anti-patterns, and best practices for developing FinLab strategies. **Following these guidelines prevents common errors, lookahead bias, and data pollution.**

## Table of Contents

1. [Code Patterns (DO THIS)](#code-patterns-do-this)
2. [Anti-Patterns (DON'T DO THIS)](#anti-patterns-dont-do-this)
3. [Preventing Future Data Pollution](#preventing-future-data-pollution)
4. [Stock Selection Patterns](#stock-selection-patterns)
5. [Backtesting Patterns](#backtesting-patterns)
6. [Error Handling](#error-handling)

---

## Code Patterns (DO THIS)

### ✅ Combine Conditions with Logical Operators

**DO:** Use `&`, `|`, `~` to combine conditions into a single position DataFrame.

```python
from finlab import data
from finlab.backtest import sim

factor1 = data.get("price:收盤價")
factor2 = data.get("monthly_revenue:當月營收")
factor3 = data.get("price_earning_ratio:本益比")

cond1 = factor1.rank(axis=1, pct=True) > 0.5
cond2 = factor2.rank(axis=1, pct=True) > 0.5

cond_intersection = cond1 & cond2
position = factor3[cond_intersection].is_smallest(5)

report = sim(position, resample="M")
```

**DON'T:** Create separate functions to generate positions (adds unnecessary complexity).

### ✅ Use `is_smallest()` or `is_largest()` for Stock Selection

**DO:** Limit to top N < 50 stocks using these methods.

```python
from finlab import data

# Select top 10 stocks by lowest P/E
pe = data.get("price_earning_ratio:本益比")
position = pe.is_smallest(10)

# Select top 15 stocks by highest momentum, where condition is met
close = data.get("etl:adj_close")
momentum = close / close.shift(20) - 1
condition = close > close.average(60)
position = momentum[condition].is_largest(15)
```

**Note:** The DataFrame used with `is_smallest()`/`is_largest()` must have **float dtype**, not bool. If you have a boolean condition, apply it as a filter first.

### ✅ Use Adjusted or Quoted Prices by Purpose

**DO:** Use adjusted prices (`etl:adj_close`, `us_price:adj_close`) for returns and trends across splits and dividends. Use quoted prices (`price:收盤價`, `us_price:close`) for price levels and trading value.

### ✅ Use Correct Technical Indicator Syntax

**DO:** Call `data.indicator()` with `adjust_price=True` for technical signals; it defaults to unadjusted prices.

```python
from finlab import data

# Correct - no OHLCV parameters
rsi = data.indicator("RSI", adjust_price=True, timeperiod=14)

# Correct - multiple return values
macd, macd_signal, macd_hist = data.indicator(
    "MACD", adjust_price=True,
    fastperiod=12,
    slowperiod=26,
    signalperiod=9
)

# Correct - Bollinger Bands
upperband, middleband, lowerband = data.indicator(
    "BBANDS", adjust_price=True,
    timeperiod=20,
    nbdevup=2.0,
    nbdevdn=2.0,
    matype=0
)
```

**DON'T:** Pass close price or OHLCV data to indicators.

```python
from finlab import data

close = data.get("price:收盤價")

# ❌ WRONG - don't pass close
rsi = data.indicator("RSI", close, timeperiod=14)  # ERROR
rsi = data.indicator("RSI", close=close, timeperiod=14)  # v2.2.7: ValueError that suggests talib.abstract per stock
```

**Keyword validation** *(v2.2.2)*: TA-Lib keywords the indicator does not accept raise `ValueError` instead of being silently ignored. Before 2.2.2, a typo such as `timperiod=14` ran with the defaults.

```python
from finlab import data

data.indicator("RSI", timperiod=14)    # ValueError: ... its parameters are: timeperiod.
data.indicator("RSI", adjusted=True)   # ValueError: ... Use `adjust_price=True` ...

rsi = data.indicator("RSI", adjust_price=True, timeperiod=14)  # adjusted prices
rsi = data.indicator("RSI", strict=True, timeperiod=14)        # v2.2.4: also rejects input selectors like price='open'
```

`strict=True` is TA-Lib only; with pandas_ta it raises `NotImplementedError`.

### ✅ Use `df.shift(1)` for Previous Values

**DO:** Use `.shift()` to access historical data.

```python
from finlab import data

close = data.get("etl:adj_close")

# Correct - get previous day's close
prev_close = close.shift(1)

# Correct - detect crossover
sma20 = close.average(20)
sma60 = close.average(60)
golden_cross = (sma20 > sma60) & (sma20.shift() < sma60.shift())
```

**DON'T:** Use `.iloc[-2]` or similar indexing (can cause lookahead bias).

```python
from finlab import data

close = data.get("etl:adj_close")

# ❌ WRONG
prev_close = close.iloc[-2]  # DON'T USE THIS
```

### ✅ Use `data.universe()` for Filtering

**DO:** Use context manager or `set_universe()` to filter stocks by market/category.

```python
from finlab import data

# Method 1: Context manager (temporary scope)
with data.universe(market='TSE_OTC', category=['水泥工業']):
    price = data.get('price:收盤價')

# Method 2: Set globally
data.set_universe(market='TSE_OTC', category='半導體', exclude_category='金融')
price = data.get('price:收盤價')

# Undo a global universe (v2.1.0); set_universe() with no filters does the same
data.reset_universe()

# Method 3: Explicit stock list (v2.2.3); combined with other filters it intersects
with data.universe(whitelist=['2330', '2317', '2454']):
    price = data.get('price:收盤價')   # columns: 2317, 2330, 2454
```

`whitelist` alone bypasses the market catalog, so delisted IDs are kept. It is a static set: it does not encode when each stock was listed.

**Point-in-time listing eligibility** *(v2.1.0)*: `data.universe` filters by the *current* catalog. To mask stocks that were not listed on each date, use `universe.membership(market)` (`'TSE'`, `'OTC'`, `'TSE_OTC'`). It returns a daily boolean frame; apply it before each cross-sectional ranking:

```python
from finlab import data
from finlab.data import universe

close = data.get('etl:adj_close')
eligible = universe.membership('TSE_OTC')
position = close.pct_change(20)[eligible].is_largest(20)
```

Eligibility is reconstructed from current listing records, not a historical vintage. Securities with incomplete listing history stay `False` for the unverified periods; `membership()` warns and lists them in `eligible.attrs['membership_missing_history']`.

### ✅ Narrow Reads with `data.get()` Keyword Options

| Option | Since | Effect |
|---|---|---|
| `start=`, `end=` | v2.0.19 | Inclusive bounds on the `date` index, applied at read time (`ValueError` if the dataset has no `date`) |
| `as_of=` | v2.2.0 | The dataset exactly as published at that time (naive values are Asia/Taipei). Paid plan; counts toward quota |
| `version=` | v2.2.0 | A specific `generation` from `data.versions(dataset)`; mutually exclusive with `as_of` |

```python
from finlab import data

q1 = data.get('price:收盤價', start='2024-01-01', end='2024-03-31')

versions = data.versions('price:收盤價')   # generation, time_created, time_replaced (UTC), size, hash
oldest = data.get('price:收盤價', as_of=versions['time_created'].iloc[0])
```

Only versions the server still retains are listed. Intraday bars *(v2.0.20)*: `data.get('tw_minute:2330', start=..., end=...)` and `tw_tick:<symbol>` return long-form after-market frames and require both dates (at most 31 calendar days).

Use `data.search('keyword', market='<code>')` to discover available datasets; `market` takes any `set_market` code from [Market Support](SKILL.md#market-support), or `'all'` to search every market. It returns a `pd.Series` of dataset names *(v2.0.16; a `list` before that)*. Use keywords in the dataset's native language (e.g. `data.search('營收', market='tw')`, `data.search('revenue', market='us')`).

Check access and metadata before downloading:

```python
from finlab import data

data.search('收盤價', details=True)  # v2.2.3: DataFrame of dataset, auth ('free'/'vip'), free_until
info = data.describe('price:收盤價')  # v2.2.5: no download
print(info['category_description'], info['layout'], info['schedule'], info['columns'])
```

`describe()` raises `KeyError` for unknown keys. Its `index_end` is the catalog's last index label (possibly a future period label), not the latest observation date.

### ✅ Reuse Validated Factors with `data.research()` *(v2.3.9)*

`data.research(keyword='', *, market=None) -> list[dict]` lists FinLab Factor Forge factors that passed review and have a downloadable history, without downloading any matrix. `keyword` matches the id, Chinese/English name, formula and summary; `''` lists all. `market` defaults to the active market; only `'tw'` has factors (other markets return `[]`).

Each dict has `id`, `name`, `name_en`, `dataset` (the exact `data.get` key, `factor_forge:<name>`), `definition` (direction and formula tree), `summary`, `family`, `signal_as_of`, `evaluated_through` and `history`. Values already include the approved direction: **larger is better**, so select with `is_largest()`.

```python
from finlab import data
from finlab.backtest import sim

factors = data.research('投信', market='tw')
print(len(factors), factors[0]['name'], factors[0]['dataset'])

signal = data.get(factors[0]['dataset'])   # daily FinlabDataFrame; VIP access required
position = signal.is_largest(20)
report = sim(position.loc['2020':], resample='M', upload=False)
```

Missing cells stay NaN. Research validation is not a return guarantee, and the published history is not proof that each value was available on that date in real time. Verify the factor out of sample before trading it.

### ✅ Always Write `report.to_html()` After `sim()`

**DO:** Treat the FinLab-generated HTML file as the actual deliverable of a backtest. Numbers in the terminal are not a substitute — the user needs to see the equity curve, drawdown, and the trade table to judge whether the strategy is worth keeping.

```python
from finlab import data
from finlab.backtest import sim

close = data.get("etl:adj_close")
position = close.pct_change(20).is_largest(10)

report = sim(position, resample="M", upload=False)
report.to_html("report.html")   # equity curve + metrics + trade list, browser-openable
stats = report.get_stats()
print(f"CAGR {stats['cagr']:.2%}  Sharpe {stats['daily_sharpe']:.2f}")
print("Open report.html to inspect the full report.")
```

When running several strategies in one session, name the files so they don't clobber each other (`momentum.html`, `value.html`). See the "`report.to_html()` — the canonical deliverable" section of [backtesting-reference.md](backtesting-reference.md) for what the file contains.

**DON'T:** End the workflow at `print(report.get_metrics())`. The user cannot inspect drawdown periods, return seasonality, or individual losing trades from a metric dump alone.

### ✅ Assign `resample` to Prevent Overtrading

**DO:** Always specify `resample` parameter in `sim()`.

```python
from finlab import data
from finlab.backtest import sim

close = data.get("etl:adj_close")
position = close.pct_change(20).is_largest(10)

# Monthly rebalancing
sim(position, resample="M")

# Weekly rebalancing
sim(position, resample="W")

# Use monthly revenue index
rev = data.get('monthly_revenue:當月營收')
sim(position, resample=rev.index)
```

**DON'T:** Omit `resample` for ranking/factor strategies. With the default `resample=None`, `sim()` rebalances on every date the position changes, so a daily-updated signal (e.g. daily rank) trades daily and overtrades.

---

## Anti-Patterns (DON'T DO THIS)

### ❌ Don't Use `==` for Float Comparisons

**Reason:** Floating point precision issues.

```python
from finlab import data

quote = data.get("price:收盤價")
# ❌ BAD
condition = (quote == 100.0)

# ✅ GOOD - use a tolerance band
condition = (quote > 99.9) & (quote < 100.1)
```

### ❌ Don't Manually Align FinLabDataFrame Frequencies

**Reason:** FinLabDataFrame aligns indices and columns automatically. When quarterly string-index data (Taiwan `fundamental_features:*`, US `us_income_statement:*` / `us_balance_sheet:*`) meets daily data through operators or boolean indexing, internal `reshape()` calls `index_str_to_date()`, then forward-fills on the combined date grid. `monthly_revenue:*` is already indexed by disclosure deadline and forward-fills the same way.

```python
from finlab import data

# Automatic PIT alignment
close = data.get("etl:adj_close")
roe = data.get("fundamental_features:ROE稅後")
position = (close > close.average(60)) & (roe > 0)
```

The same pattern applies to pure quarterly factors: calculate them on the original string index first, then combine with daily conditions directly.

<!-- us: net_income equity total_assets quote positive_equity roe roa -->
```python
from finlab import data

net_income = data.get('us_income_statement:net_income')
equity = data.get('us_balance_sheet:total_stockholders_equity')
quote = data.get('us_price:close')

total_assets = data.get('us_balance_sheet:total_assets')
roa = net_income / total_assets[total_assets > 0]
positive_equity = equity[equity > 0]
roe = net_income / positive_equity
position = (roe > 0.15) & (roa > 0.02) & (quote > 5)  # reshape() handles filing-date alignment
```

Never use `reindex()` or `reindex_like()`, including on final positions. Use `sim(position, resample=...)` for rebalance schedules and `.index_str_to_date()` only to inspect dates.

### ❌ Don't Use For Loops

**Reason:** FinLabDataFrame methods are vectorized and much faster.

```python
import pandas as pd
from finlab import data

close = data.get("etl:adj_close").loc["2024", ["2330", "2317"]]  # small slice: the loop is slow
sma60 = close.average(60)
position = pd.DataFrame(False, index=close.index, columns=close.columns)

# ❌ BAD - iterating over rows
for date in close.index:
    for stock in close.columns:
        if close.loc[date, stock] > sma60.loc[date, stock]:
            position.loc[date, stock] = True

# ✅ GOOD - vectorized operations
position = close > sma60
```

### ❌ Don't Filter 注意股/處置股/全額交割股 Unless Asked

**Reason:** These filters remove many stocks and should only be applied when explicitly requested.

```python
from finlab import data

close = data.get("etl:adj_close")

position = close > close.average(60)

# ❌ DON'T do this by default
is_regular = (
    data.get("etl:noticed_stock_filter") &
    data.get("etl:disposal_stock_filter") &
    data.get("etl:full_cash_delivery_stock_filter")
)
position = position & is_regular

# ✅ Only do this if user specifically asks to remove these stocks
```

### ❌ Don't Pass OHLCV to Technical Indicators

**Reason:** `data.indicator()` loads OHLCV internally.

```python
from finlab import data

# ❌ WRONG
close = data.get("price:收盤價")
rsi = data.indicator("RSI", close, timeperiod=14)  # ERROR

# ✅ CORRECT
rsi = data.indicator("RSI", adjust_price=True, timeperiod=14)
```

### ❌ Don't Use Boolean Indexing with Mismatched Indices

**Reason:** When extracting `.iloc[-1]` from DataFrames with different columns, the resulting Series have different indices. Boolean indexing then fails with `IndexingError`.

```python
from finlab import data

close = data.get("etl:adj_close")

pe = data.get("price_earning_ratio:本益比")
latest_pe = pe.iloc[-1]
latest_combined = (close > close.average(60)).iloc[-1]

# ❌ BAD - indices may not match
selected = latest_pe[latest_combined]  # IndexingError

# ✅ GOOD - align indices first
common = latest_combined.index.intersection(latest_pe.index)
selected = latest_pe.loc[common][latest_combined.loc[common]]
```

---

## Preventing Future Data Pollution

**Critical:** Future data pollution (lookahead bias) occurs when you use information that wouldn't have been available at the time of decision-making. This silently corrupts backtests and makes them unrealistic.

### ✅ Leave `df.index` As-Is

**DO:** Keep index intact, even if it contains strings like "2025Q1".

```python
from finlab import data

# ✅ GOOD - leave index as-is
revenue = data.get("monthly_revenue:當月營收")
# Index is the disclosure deadline: 2022-01-10 holds December 2021 revenue
# (10th of the following month, next trading day if a holiday)
# FinLabDataFrame operators align dates and stock columns automatically
position = revenue > revenue.shift(1)
```

**DON'T:** Manually assign to `df.index`.

```python
# ❌ FORBIDDEN - can corrupt shared data
df.index = new_index  # NEVER DO THIS
```

### ✅ Let FinLab Handle Alignment and Rebalancing

Use `sales_to_price = eps_sales / data.get("price:收盤價")` directly. Never use `reindex()` or `reindex_like()`, including on final positions. Set schedules through `sim(position, resample="M")` or `sim(position, resample=rev)` for revenue releases. Calculate quarterly `shift(4)` or `rolling(4)` before combining with daily prices. Do not overwrite financial indices, backfill future observations, or bypass alignment through pandas/NumPy. Inspect types and consult the dataframe reference if an operation fails.

### ✅ Use `verify_strategy()` to Auto-Detect Lookahead Bias

`verify_strategy()` automatically tests your strategy for lookahead bias by truncating data at historical dates and comparing results against a full-data run.

> **Note:** This is a diagnostic tool — it runs the full strategy multiple times and is slow. Only use it when the user explicitly asks to verify lookahead bias. Do NOT run it as part of routine strategy building. Requires finlab >= 1.5.8 (`pip install finlab --upgrade`).

```python
from finlab.verify import verify_strategy
from finlab import data
from finlab.backtest import sim

def my_strategy():
    close = data.get('etl:adj_close')
    pb = data.get('price_earning_ratio:股價淨值比')
    position = pb[close > close.average(60)].is_smallest(10)
    return sim(position, resample='M', upload=False)

result = verify_strategy(my_strategy, n_tests=5)
print(result.passed)       # True = no bias detected
print(result.summary_df)   # Per-date test results
if not result.passed:
    print(result.details)
```

**Parameters:**
- `strategy` (Callable, required): Zero-arg function returning a `Report` (output of `sim()`)
- `n_tests` (int, default=5): Number of random truncation dates to test
- `test_dates` (list[str], optional): Explicit dates (YYYY-MM-DD) to test in addition to random sample
- `verbose` (bool, default=True): Print progress and summary

**Returns:** `VerifyResult` with `.passed`, `.n_tests`, `.n_passed`, `.n_failed`, `.summary_df`, `.details`. Detected bias sets `.passed` to `False`; it does not raise.

---

## Stock Selection Patterns

### Pattern 1: Limit to Top X% of Indicator

```python
from finlab import data

close = data.get("etl:adj_close")

# Select stocks in top 30% by momentum
momentum = close / close.shift(60) - 1
top_momentum = momentum.rank(axis=1, pct=True) > 0.7
```

### Pattern 1b: Stable Percentile Ranking with `valid=`

When using `fillna()` before ranking (e.g. to compute indicators like SLOPE), the filled values inflate the rank denominator and shift all percentiles. Use `valid=` to exclude them:

```python
import talib
from finlab import data

close = data.get("etl:adj_close")
ratio = close / close.shift(5)
# fillna(1) needed for SLOPE, but those cells shouldn't count in rank
score = ratio.fillna(1).apply(lambda s: talib.LINEARREG_SLOPE(s, timeperiod=5))
pct = score.rank(axis=1, pct=True, valid=ratio.notna())
```

### Pattern 2: Limit to Top N Stocks

```python
from finlab import data

# Select top 10 stocks with lowest P/B ratio
pb = data.get("price_earning_ratio:股價淨值比")
position = pb.is_smallest(10)

# Select top 15 stocks meeting a condition
volume = data.get("price:成交股數")
liquid_stocks = volume.average(20) > 1000*1000
position = pb[liquid_stocks].is_smallest(15)
```

### Pattern 3: Entry/Exit with `hold_until()`

```python
from finlab import data

close = data.get("etl:adj_close")
pb = data.get("price_earning_ratio:股價淨值比")

# Define entry and exit signals
entries = close > close.average(20)
exits = close < close.average(60)

# Hold until exit, limit to 10 stocks, rank by negative P/B
position = entries.hold_until(
    exits,
    nstocks_limit=10,
    rank=-pb  # Negative for ascending order (low P/B preferred)
)
```

### Pattern 4: Industry Ranking

```python
from finlab import data

# Select top 20% within each industry
roe = data.get("fundamental_features:ROE稅後")
industry_top = roe.industry_rank() > 0.8
```

---

## Backtesting Patterns

### Pattern 1: Basic Backtest

```python
from finlab import data
from finlab.backtest import sim

close = data.get("etl:adj_close")
position = close.pct_change(20).is_largest(10)

sim(position, resample="M")
```

### Pattern 2: Backtest Within Date Range

See [end_date](backtesting-reference.md#end_date) for the inclusive cutoff.

```python
from finlab import data
from finlab.backtest import sim

close = data.get("etl:adj_close")
position = close.pct_change(20).is_largest(10)

sim(position.loc['2020':], resample="M", end_date='2023-12-31')
```

Without `end_date`, `sim()` infers where a sliced backtest ends from the signal spacing. `end_date` makes the cutoff explicit: prices after it are dropped before the simulation, so no bar past `end_date` is ever used.

### Pattern 3: Optuna Parameter Optimization

```python
import optuna
from finlab import data
from finlab.backtest import sim

close = data.get("etl:adj_close")

def run_strategy(params):
    """Strategy function that returns a report"""
    sma_short = close.average(params['short'])
    sma_long = close.average(params['long'])
    position = (sma_short > sma_long)
    report = sim(position, resample="M", upload=False)
    return report

def objective(trial):
    params = {
        'short': trial.suggest_int('short', 5, 30),
        'long': trial.suggest_int('long', 40, 120)
    }
    report = run_strategy(params)
    return report.metrics.sharpe_ratio()

# Optimize with n_trials <= 10
study = optuna.create_study(direction='maximize')
study.optimize(objective, n_trials=10)
print(f"Best params: {study.best_params}")
```

### Pattern 4: Evaluate Strategy Condition Coverage

```python
from finlab import data

close = data.get("etl:adj_close")

# Check how often the condition is True (on average across stocks)
condition = close > close.average(60)
coverage = condition.sum(axis=1).loc['2020':].mean()
print(f"Average stocks meeting condition: {coverage:.1f}")
```

### Pattern 5: Adjust Rebalance Frequency

```python
from finlab import data
from finlab.backtest import sim

close = data.get("etl:adj_close")
position = close.pct_change(20).is_largest(10)

# Weekly
sim(position, resample="W")

# Monthly
sim(position, resample="M")

# Quarterly
sim(position, resample="Q")

# Custom: use monthly revenue index
rev = data.get('monthly_revenue:當月營收')
sim(position, resample=rev.index)
```

### Pattern 6: Adjust Rebalance Offset

```python
from finlab import data
from finlab.backtest import sim

close = data.get("etl:adj_close")
position = close.pct_change(20).is_largest(10)

# Rebalance 7 days after each month-end
sim(position, resample="M", resample_offset="7D")

# Rebalance 30 days after each quarter-end
sim(position, resample="Q", resample_offset="30D")
```

Use fixed-day offsets: `"1W"` snaps to the next Sunday, and `"1M"` raises `ValueError` in pandas 3.

---

## Error Handling

### Error: `_ArrayMemoryError`

**Solution:** Release FinLab's in-memory data cache *(v2.2.5)*, drop your own large frames, and narrow the next read. If memory is still exhausted, restart the Python kernel or process; in FinLab Studio, use the `resetKernel` tool (it is not a Python function).

```python
from finlab import data

data.free_memory()   # clears RAM caches; disk cache and settings are kept
data.truncate_start = '2018-01-01'
with data.universe(market='TSE_OTC'):
    close = data.get('price:收盤價')
```

`free_memory()` cannot release DataFrames you still reference, and `CacheStorage` data has to be downloaded again. To limit parallel downloads, set `FINLAB_MAX_DOWNLOAD_WORKERS` *(v2.2.5, default 8)*.

### Error: `requests.exceptions.ConnectionError`

**Solution:** Transient network failure — retry with backoff. Since v2.2.1 FinLab raises `finlab.exceptions.SignedDownloadConnectionError`, a subclass of `requests.ConnectionError`, so the same `except` works on every version.

```python
import time
import requests
from finlab import data

for attempt in range(3):
    try:
        close = data.get('price:收盤價')
        break
    except requests.ConnectionError:
        if attempt == 2:
            raise
        time.sleep(2 ** attempt * 5)   # 5s, 10s
```

### Error: 用量超限 (Quota Exceeded)

**常見訊息:** `Usage exceed <N> MB/day`, `QuotaExceededError`

**解決方案:**

1. **等待重置** - UTC+8 早上 8 點會自動重置用量
2. **升級方案** - 升級可獲得更多資料用量，詳見 https://www.finlab.finance/payment
3. **減少用量** - 避免重複取得相同數據，將常用數據存入變數

*(v2.2.14)* 用量超限會拋出 `finlab.exceptions.QuotaExceededError`（同時是 `DataError` 與 `RuntimeError`）。批次腳本要在其他例外之前捕捉它並停止，不要逐檔重試：

```python
from finlab import data
from finlab.exceptions import QuotaExceededError

keys = ['price:收盤價', 'price:成交股數', 'monthly_revenue:當月營收']
frames = {}
for key in keys:
    try:
        frames[key] = data.get(key)
    except QuotaExceededError as e:
        print(f'停止：{e}')  # 08:00 UTC+8 重置後再跑
        break
```

*(v2.2.15)* 估算與記錄用量：

```python
import pandas as pd
from finlab import data

plan = data.plan_download('price:收盤價')  # 不下載；每列 full / recent / delta：size_bytes, would_download, planned_bytes, route
print(plan[['size_bytes', 'would_download', 'planned_bytes']])

with data.download_usage() as rows:       # 區塊內每次下載一列：dataset, event, payload, billed_bytes, error, quota
    data.get('price:開盤價')
print(pd.DataFrame(rows))
```

`plan_download()` 是快照估計，實際計費可能因 hash/merge fallback 而不同。

### Error: VIP 付費方案的資料集 *(v2.2.15)*

**訊息:** `<dataset> 是 VIP 付費方案的資料集，免費帳號（含試用期已結束）無法下載（Dataset is only for VIP: <dataset>）`

免費帳號 `data.get()` VIP 資料集時拋出 `RuntimeError`，訊息附訂閱連結。下載前用 `data.search('關鍵字', details=True)` 的 `auth` 欄位確認權限；找不到資料集時的相近建議也會標註「VIP 付費方案」。

### Warning: 資料曾在排程外更新 *(v2.2.10)*

**訊息:** `<dataset> 資料曾在排程外更新（<UTC 時間>），歷史值與回測結果可能改變。…可用 data.get('<dataset>', as_of='<修正前時間>') 查看修正前版本。`

上游修正了歷史值。這是 logger warning，不會中斷執行；回測結果與前次不同時先看這則訊息，用提示的 `as_of=` 重現修正前的結果（付費方案、伺服器仍保留該版本時才可用）。`financial_statement:*` 改提示 `data.get('financial_statement_versions')`。

### Debugging Tips

1. **Break down experiments into small steps**

   ```python
   from finlab import data

   # Step 1: Fetch data
   close = data.get("etl:adj_close")
   print(close.head())

   # Step 2: Create condition
   condition = close > close.average(60)
   print(condition.head())

   # Step 3: Select stocks
   quote = data.get("price:收盤價")
   position = quote[condition].is_largest(10)
   print(position.head())
   ```

2. **Inspect variable values** after each step to ensure correctness.

3. **Use print statements** to display intermediate DataFrames.

---

## Strategy Design Principles

### Principle 1: Be Systematic

- **Good:** Clearly define hypothesis, experiment setup, and evaluation criteria
- **Good:** Import optuna to systematically explore parameter space
- **Bad:** Randomly changing parameters without a clear plan

### Principle 2: Start Simple

- Begin with a baseline strategy
- Add complexity incrementally
- Test each addition separately

### Principle 3: Write Clear, Maintainable Code

- Use descriptive variable names
- Add comments where logic isn't self-evident
- Don't over-comment obvious operations

---

## Complete Pattern Examples

### Example 1: Value + Momentum + Liquidity

```python
from finlab import data
from finlab.backtest import sim

# Fetch data
close = data.get("etl:adj_close")
pb = data.get("price_earning_ratio:股價淨值比")
volume = data.get("price:成交股數")

# Create factors
value = pb.rank(axis=1, pct=True) < 0.3  # Low P/B
momentum = close.rise(20)  # Rising
liquidity = volume.average(20) > 500*1000  # Liquid

# Combine
position = value & momentum & liquidity
position = pb[position].is_smallest(10)

# Backtest
report = sim(position, resample="M", stop_loss=0.08, upload=False)
report.to_html("value_momentum.html")
print(f"Annual Return: {report.metrics.annual_return():.2%}")
print(f"Sharpe Ratio: {report.metrics.sharpe_ratio():.2f}")
print(f"Max Drawdown: {report.metrics.max_drawdown():.2%}")
```

### Example 2: Monthly Revenue Growth

```python
from finlab import data
from finlab.backtest import sim

# Fetch revenue data
rev = data.get("monthly_revenue:當月營收")
rev_growth = data.get("monthly_revenue:去年同月增減(%)")

# Revenue momentum
rev_ma3 = rev.average(3)
rev_high = (rev_ma3 / rev_ma3.rolling(12).max()) == 1

# Sustained growth
strong_growth = (rev_growth > 20).sustain(3)

# Combine
position = rev_high & strong_growth
position = rev_growth[position].is_largest(10)

# Rebalance on monthly revenue releases
report = sim(position, resample=rev, upload=False)
report.to_html("revenue_growth.html")
```

---

## See Also

- [SKILL.md](SKILL.md) - Overview and quick start
- [dataframe-reference.md](dataframe-reference.md) - FinLabDataFrame methods
- [backtesting-reference.md](backtesting-reference.md) - Complete `sim()` API
- [factor-examples.md](factor-examples.md) - 60+ complete examples
