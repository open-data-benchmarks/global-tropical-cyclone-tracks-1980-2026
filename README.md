# Global Tropical Cyclone & Typhoon Track Positions Dataset (1980–2026)

> Historical 6-hourly tropical cyclone and typhoon track coordinates and intensities since 1980 — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-304,496-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`304,496` total rows, `1.8 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/global-tropical-cyclone-tracks-1980-2026/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `global_tropical_cyclone_tracks_1980_2026.parquet` | 304,496 | 1.79 MB | [Download Parquet](https://github.com/open-data-benchmarks/global-tropical-cyclone-tracks- |

## Dataset Files & Schema Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `global_tropical_cyclone_tracks_1980_2026.parquet` | 304,496 | 1.79 MB | 风暴编号, 年份, 名称, 洋区, 时间 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/global-tropical-cyclone-tracks-1980-2026/releases/download/v2026.12/global_tropical_cyclone_tracks_1980_2026.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("global_tropical_cyclone_tracks_1980_2026.parquet")
```

## Schema Preview (`global_tropical_cyclone_tracks_1980_2026.parquet`)

| Column | Parquet Type |
| --- | --- |
| `风暴编号` | `VARCHAR` |
| `年份` | `VARCHAR` |
| `名称` | `VARCHAR` |
| `洋区` | `VARCHAR` |
| `时间` | `VARCHAR` |
| `纬度` | `VARCHAR` |
| `经度` | `VARCHAR` |
| `性质` | `VARCHAR` |
| `最大风速` | `VARCHAR` |
| `中心气压` | `VARCHAR` |
| `距陆地` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-typhoon-d&utm_source=github&utm_medium=dataset&utm_campaign=global-tropical-cyclone-tracks-1980-2026) for structured `googlemaps` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/typhoon-tracks and original public open records) and enriched with reproducible refresh tooling._
