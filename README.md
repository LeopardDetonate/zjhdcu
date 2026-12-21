> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# lianghua · Low-Frequency A-Share Quantitative Research

> A low-frequency (monthly/quarterly) A-share quantitative research toolkit for individual investors, built on `akshare`: multi-factor stock selection, regime classification, defensive ETF allocation, volatility targeting, and backtest auditing.

**⚠️ For research and learning only; not investment advice. Historical backtests have known biases; see [DISCLAIMER.md](DISCLAIMER.md) for details.**

---

## What This Project Does

- **Data layer**: `akshare` (Sina/Tencent) pulls all-A daily bars, ETF back-adjusted prices, indices, sectors, and valuations; local parquet cache.
- **Stock selection**: market-wide multi-factor (market cap, momentum, volatility, turnover, EP/ROE), monthly rebalancing, with cost/price-limit/suspension filters.
- **Regime**: CSI 300 bull/bear/sideways three-state rules (60-day return + MA120/MA20/MA60 + volatility).
- **Allocation**: fixed-weight portfolio of dividend ETF / 10-year Treasury bond ETF / gold ETF, with a 5%/60d volatility target overlay.
- **Audit**: execution basis, price adjustment, survivorship bias, ST timing, out-of-sample segmentation, parameter neighborhoods, and IF hedge costs.

## Research Conclusions (2026-10)

| Strategy | Basis | Annualized | Sharpe | Max Drawdown |
|---|---|---:|---:|---:|
| **30/50/20 + 5%/60d volatility target** (recommended core holding) | 2017-08~2026-10, quarterly, including 1.5% cash | **6.35%** | **1.35** | **4.87%** |
| 30/50/20 benchmark (no volatility target) | same as above | 6.23% | 1.21 | 7.80% |
| Bear-market defense 15/15/70 | 2020–2026, back-adjusted | 4.76% | 1.32 | 3.62% |
| choppy v2 stock selection (abandoned) | 2021–2026, after corrections | 1.83% | 0.31 | 10.71% |
| CSI 300 buy-and-hold | 2017-08~2026-10 | 2.51% | 0.15 | 38.45% |

**Most important finding**: the old stock-selection backtest had a 24.55% total return; after layer-by-layer corrections, only **10.61%** remained (1.83% annualized, -5.83% after 2024):

1. Execution basis (entry date at previous close, execution-day regime lookahead) → 13.32%;
2. Delisted stocks + ST timing (survivorship bias) → **10.61%**.

Therefore, this repository **does not recommend** using choppy v2 as a live strategy; the recommended approach is the defensive core holding of “30/50/20 + volatility target.” Full derivation:

- [量化审计_20261018.md](量化审计_20261018.md)
-
```

## 关键设计

- **执行口径 v2**：信号日收盘定市况 → 次日开盘成交 → 转出次日开盘卖；不再用执行日收盘做前视。
- **复权**：优先 `data/hist_hfq` 的后复权价（含分红/拆分）；没有则退回“送转/拆股”复权。
- **幸存者偏差**：2021+ 退市股 206 只纳入回测；信号日前 15 天无交易则剔除（防止退市后还被买入）。
- **ST 时点**：回测 `point_in_time_st: false`，不用当前 ST 名单过滤历史；实盘仍用当前名单。
- **波动率目标**：月末按 60 日实现波动把总仓位缩到 `min(1, 5%/vol)`，下限 50%。
- **成本**：佣金、印花税、滑点都写进回测。

## 已知局限

- 仓库不含数据；回测需要先下载，首次较慢。
- 后复权全量覆盖未完成（当前 406/2,873 只），其余用送转复权；分红影响约 0.2–0.4%/年。
- ST 历史名称不完整，用“回测不过滤 ST”作保守替代。
- 没有实盘交易接口（无 QMT/券商 API）；信号需手动下单。
- 回测仍有模型风险、数据风险、过拟合风险；**不要直接照抄下单**。

## 许可证

[MIT](LICENSE)。第三方依赖及许可证见 [NOTICE](NOTICE)；数据不随仓库分发，使用前请阅读 [DISCLAIMER.md](DISCLAIMER.md)。

## 致谢

- [akshare](https://github.com/akfamily/akshare)：A 股数据接口。
- 所有把回测偏差讲清楚的开源项目与文章。


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
