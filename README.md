<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sepaulresearch/.github/main/profile/assets/sepaul_research_logo_dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sepaulresearch/.github/main/profile/assets/sepaul_research_logo.svg">
    <img alt="Sepaul Research" src="https://raw.githubusercontent.com/sepaulresearch/.github/main/profile/assets/sepaul_research_logo.svg" width="460">
  </picture>
</p>

<h1 align="center">Empirical Market Datasets</h1>

<p align="center">
  <strong>Department of Quantitative Research &amp; Modeling</strong><br>
  <em>Multi-Timeframe Historical OHLCV &amp; S15 Microstructure Series &bull; Raw-Spread ECN/STP OTC Execution Feeds</em>
</p>

<p align="center">
  <a href="https://sepaulresearch.com"><img src="https://img.shields.io/badge/Official%20Portal-sepaulresearch.com-0066cc?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Sepaul Research Portal"></a>
  <a href="https://orcid.org/0009-0005-9817-2488"><img src="https://img.shields.io/badge/ORCID-0009--0005--9817--2488-a6ce39?style=for-the-badge&logo=orcid&logoColor=white" alt="ORCID"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey?style=for-the-badge" alt="License: CC BY-NC 4.0"></a>
</p>

---

## Overview

This repository hosts curated, broker-anonymized historical OHLCV and 15-second (`S15`) microstructure market datasets maintained by **Sepaul Research** for reproducible, non-commercial empirical finance research, non-linear dynamical systems analysis, statistical mechanics modeling, and execution-microstructure auditing.

All time series are captured from a **Raw-Spread ECN/STP OTC Feed (Zero-Spread / Commission-Based Tier)** and normalized into consistent, UTF-8 CSV schemas indexed in **UTC** (bar-opening timestamp).

---

## Dataset Inventory (`v1.1.0`)

### Packaged Files

| Path | Instrument | Format | Size | Scope |
| :--- | :--- | :--- | ---: | :--- |
| [`data/xauusd/xauusd_raw_spread_multitf.zip`](data/xauusd/xauusd_raw_spread_multitf.zip) | **XAU/USD** (Spot Gold CFD) | `.zip` (6 CSVs) | 47.22 MiB | Multi-timeframe archive (`M1`, `M5`, `M10`, `M15`, `M30`, `H1`) |
| [`data/xauusd/xauusd_raw_spread_h1.csv`](data/xauusd/xauusd_raw_spread_h1.csv) | **XAU/USD** (Spot Gold CFD) | `.csv` (raw) | 2.16 MiB | Uncompressed `H1` series for direct streaming/ingestion |
| [`data/xauusd/xauusd_raw_spread_s15_2026.zip`](data/xauusd/xauusd_raw_spread_s15_2026.zip) | **XAU/USD** (Spot Gold CFD) | `.zip` (1 CSV) | 27.93 MiB | Full 2026 `S15` microstructure + order-flow + spread series |
| [`data/btcusd/btcusd_raw_spread_m1.zip`](data/btcusd/btcusd_raw_spread_m1.zip) | **BTC/USD** (Bitcoin CFD) | `.zip` (1 CSV) | 1.65 MiB | High-frequency `M1` historical series |

### Verified Time-Series Coverage

| Instrument | Internal File | Timeframe | Bars (Rows) | Start Timestamp (UTC) | End Timestamp (UTC) |
| :--- | :--- | :---: | ---: | :--- | :--- |
| **XAU/USD** | `xauusd_m1.csv` | `M1` | 2,080,776 | `2021-01-03 23:05:00` | `2026-12-21 03:59:00` |
| **XAU/USD** | `xauusd_m5.csv` | `M5` | 416,994 | `2021-01-03 23:05:00` | `2026-12-21 03:55:00` |
| **XAU/USD** | `xauusd_m10.csv` | `M10` | 208,653 | `2021-01-03 23:00:00` | `2026-12-21 03:50:00` |
| **XAU/USD** | `xauusd_m15.csv` | `M15` | 139,101 | `2021-01-03 23:00:00` | `2026-12-21 03:45:00` |
| **XAU/USD** | `xauusd_m30.csv` | `M30` | 69,570 | `2021-01-03 23:00:00` | `2026-12-21 03:30:00` |
| **XAU/USD** | `xauusd_h1.csv` | `H1` | 34,805 | `2021-01-03 23:00:00` | `2026-12-21 03:00:00` |
| **XAU/USD** | `xauusd_s15_2026.csv` | `S15` | 1,366,763 | `2026-01-01 23:05:00` | `2026-12-21 03:59:45` |
| **BTC/USD** | `btcusd_m1.csv` | `M1` | 99,000 | `2026-07-19 10:32:00` | `2026-09-26 05:04:00` |

> **Note:** `data/xauusd/xauusd_raw_spread_h1.csv` is byte-equivalent (LF-normalized) to `xauusd_h1.csv` inside `xauusd_raw_spread_multitf.zip`.

---

## Feed Classification & Methodological Notes

- **Venue & Feed Typology:** **Raw-Spread ECN/STP OTC Feed (Zero-Spread / Commission-Based Tier)**. Quotes originate from an aggregated over-the-counter (OTC) CFD liquidity stream rather than a centralized exchange order book (CLOB).
- **Timestamp Standard:** Bar-opening timestamps formatted as `YYYY-MM-DD HH:MM:SS` in **UTC**.
- **Quoted Spread Regime:** Because the underlying account tier operates on a commission-based raw-spread structure, quoted top-of-book spreads are frequently narrow or piecewise-constant by price level (with tail widening during rollover/news shocks). **Researchers modeling net PnL or execution friction must explicitly add per-lot round-turn commissions and realistic slippage.**
- **Volume & Order-Flow Semantics:** On OTC/CFD ECN feeds, centralized exchange traded volume is unavailable (`real_volume = 0`). Activity is proxied by `tick_volume`. The 2026 `S15` archive additionally provides Lee-Ready tick-rule signed counts (`buy_ticks`, `sell_ticks`), normalized order-flow imbalance (`dom_delta`), and intrabar spread quantiles (`spread_mean`, `spread_p90`) aggregated directly from raw Bid/Ask quotes.

---

## Schemas & Data Dictionary

### Standard OHLCV CSVs (`M1`–`H1`)

```text
time,open,high,low,close,tick_volume,spread,real_volume
```

### 2026 Microstructure `S15` CSV (`xauusd_s15_2026`)

```text
time,open,high,low,close,tick_volume,buy_ticks,sell_ticks,dom_delta,spread_mean,spread_p90
```

| Column | Type | Unit / Semantics |
| :--- | :--- | :--- |
| `time` | `datetime` | Bar open timestamp in UTC (`YYYY-MM-DD HH:MM:SS`). |
| `open, high, low, close` | `float64` | Bid OHLC prices (quote currency: USD). |
| `tick_volume` | `int64` | Discrete quote-update (tick) count inside the bar. |
| `spread` (`M1`–`H1`) | `int64` | Recorded bar spread in minimal price points (0.001 USD). |
| `buy_ticks, sell_ticks` (`S15`) | `int64` | Tick-rule signed uptick/downtick counts. |
| `dom_delta` (`S15`) | `float64` | `(buy_ticks - sell_ticks) / tick_volume` in `[-1, +1]`. |
| `spread_mean, spread_p90` (`S15`) | `float64` | Mean and 90th-percentile Bid-Ask spread in USD points. |
| `real_volume` (`M1`–`H1`) | `int64` | Exchange traded volume (`0` on OTC/CFD feeds). |

---

## Integrity Verification (SHA-256)

Every released artifact is anchored in [`CHECKSUMS.sha256`](CHECKSUMS.sha256):

```bash
sha256sum -c CHECKSUMS.sha256
```

---

## Citation

```bibtex
@dataset{sepaul_research_market_datasets_2026,
  author       = {Sepaul, Mikael Bradford S. R.},
  title        = {Sepaul Research Empirical Market Datasets (Raw-Spread ECN/STP OTC Feeds)},
  year         = {2026},
  version      = {1.1.0},
  publisher    = {Sepaul Research},
  url          = {https://github.com/sepaulresearch/market-datasets}
}
```

---

## License

This dataset collection is released under the **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)** license. See [`LICENSE`](LICENSE) for full terms.

> **Scope & Release Policy:** This repository provides static historical snapshots only on an ad-hoc schedule for non-commercial empirical research. Sepaul Research does not offer ongoing live feeds, real-time updates, or commercial redistribution licenses.

<p align="center">
  <sub>&copy; 2026 Sepaul Research &middot; Department of Quantitative Research &amp; Modeling &middot; Brasília, DF, Brazil</sub>
</p>
