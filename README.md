# Thailand's Fishery Trade: What Does Thailand Import and Export?

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xPTufx/thailand-imports-and-exports-of-fishery-products/blob/main/fishery_trade_analysis.ipynb)
![Python](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c)

Exploratory data analysis of **Thailand's fishery imports and exports in 2025 (B.E. 2568)**, using about 42,000 monthly trade records at HS-code level. The project cleans a messy real-world dataset and answers three business questions about *who* Thailand trades with, *what* it trades, and *when*.

> **Context and language note:** this project was built as part of the **Super AI Engineer Season 6** training program in Thailand. The notebook (code comments, markdown, and chart labels) is written in **Thai** for that reason. This README summarizes everything in English.

---

## TL;DR

Thailand acts as a **seafood refinery**. It imports raw fish (tuna, sardines, squid, salmon) and turns it into canned and processed goods (canned tuna, shrimp, fish-based pet food) that it sells to high-income markets. The result is a consistent trade surplus every month of the year.

![Net trade by HS code](images/05_net_trade_by_hs_code.png)

*Net trade (export minus import) by HS code. Green = Thailand exports more than it imports; red = Thailand imports more than it exports.*

---

## Questions and Key Findings

### 1. Where are Thailand's export markets?

| Rank | Export market | Export value (THB) |
|------|---------------|--------------------|
| 1 | United States | ~48.9 billion |
| 2 | Japan | ~33.3 billion |
| 3 | China | ~19.6 billion |

Australia, Canada, Italy, Libya, South Korea, Taiwan, and Egypt complete the top 10. On the import side, the largest sources are **China, Norway, and India**.

![Top 10 export markets](images/01_top10_export_markets.png)

**Surplus vs. deficit partners.** Thailand runs its largest surpluses with the US, Japan, Australia, Canada, and Italy. Its largest deficits are with raw-material suppliers such as Norway, India, Vietnam, Indonesia, and several Pacific island nations (Micronesia, Nauru, Vanuatu).

<p>
  <img src="images/03_trade_surplus_countries.png" width="49%" alt="Top surplus countries">
  <img src="images/04_trade_deficit_countries.png" width="49%" alt="Top deficit countries">
</p>

### 2. Which products are the core of Thai fishery trade?

- **Net exports** are almost all processed or canned goods: canned tuna, fish-based pet food, canned and breaded shrimp, surimi, and canned sardines.
- **Net imports** are almost all raw or frozen fish: frozen sardines, albacore, yellowfin and skipjack tuna, Pacific and Atlantic salmon, and squid.

The pattern points to a **raw-material-in, processed-goods-out** model. The same tuna species appear on both sides of the chart, as frozen fish coming in and canned fish going out.

### 3. Is there seasonality?

![Monthly trend](images/06_monthly_trend.png)

- Exports exceed imports in **every month** of 2025.
- Exports peak in **May** (~20.0 billion THB) and dip in **June** (~17.1 billion THB).
- Imports peak in **January** and are lowest in **August**.
- The monthly swing is fairly modest: the gap between the highest and lowest export months is about 17%. With only one year of data, I treat this as an *observed pattern*, not proof of a stable seasonal cycle (see Limitations).

---

## Data

| | |
|---|---|
| **Source** | [thackle.or.th, Dataset 93](https://www.thackle.or.th/th/dataset/93) (the page cited in the notebook's data dictionary) |
| **Coverage** | January to December 2025 (B.E. 2568) |
| **Size** | 42,057 rows x 12 columns (raw) -> 41,917 rows x 9 columns (cleaned) |
| **Included in this repo** | [`data/import_export.csv`](data/import_export.csv) (raw, unmodified) |
| **Granularity** | Month x HS code x trading partner x trade flow (import/export) |

Key columns: `heading11` (11-digit HS code), `countryNameTH`, `weight` (kg), `quantity`, `price` (trade value in THB), `tradeflow` (1 = Import, 2 = Export), `productDetailTH`.

**A note on HS codes.** `heading11` is stored as a number in the CSV, so leading zeros are missing in the raw file (for example, `3034200000` is really `03034200000`). The notebook pads codes back to 11 digits when it displays them, and this does not affect any calculation.

**A note on units.** The source's data dictionary describes `price` as "baht x 1,000,000", but the values in the file only make sense as plain baht. After cleaning, January to June 2025 exports sum to **109.5 billion THB**, which closely matches the roughly 109.55 billion THB of fishery exports reported for the first half of 2025 by Thailand's Department of Fisheries ([Nation Thailand](https://www.nationthailand.com/business/economy/40054418)). Imports show the same agreement (78.1 vs. 77.7 billion THB). All values in this project are therefore reported in **THB**. The same applies to `weight`, which is in plain kilograms rather than the dictionary's "kg x 1,000": exports in HS chapter 16 (prepared seafood) come to about 823 thousand tonnes at roughly 152 THB/kg, the same order of magnitude as the 695 thousand tonnes and 120 billion THB reported for canned and prepared seafood exports in 2023 ([Krungsri Research](https://www.krungsri.com/en/research/industry/industry-outlook/food-beverage/processed-seafood/io/canned-seafood-2025-2027)).

The CSV is included so the analysis is reproducible. The data belongs to its original publisher; please check the source site's terms of use before reusing it.

## Data Cleaning

Issues found during exploration, and how each was handled:

| Issue | Rows affected | Action |
|---|---|---|
| `weight = 0` and `quantity = 0` but `price > 0` (value cannot be verified) | 101 (0.24%) | Removed |
| Placeholder value `"(blank)"` in product description, with no English fallback | 34 | Removed |
| Exact duplicate rows | 5 | Removed |
| Mixed data types and 25 missing values in `countryID` | 25 | Dropped the column (`countryNameTH` is used instead) |
| English country names in a Thai column (Suriname, Curacao, DR Congo) | 3 countries | Translated to Thai |
| Outdated country name (Libyan Arab Jamahiriya) | 1 country | Updated to Libya |
| `tradeflow` coded as 1/2 | all | Mapped to `Import` / `Export` |
| `ETL_DATE`, `productDetailEN` | n/a | Dropped (not needed for analysis) |

Total: **140 rows removed** (42,057 -> 41,917).

## Methods

- **Aggregation** with `groupby` and `pivot_table` by country, HS code, and month.
- **Net trade** = total export value - total import value, computed per HS code and per country.
- **Chart choices:** bar and grouped bar charts for rankings, a diverging bar chart for net trade (positive and negative on one axis), and a line chart for the monthly time series.

## Run It Yourself

**Option 1: Google Colab (easiest).** Click the *Open in Colab* badge at the top and choose *Runtime -> Run all*. No setup needed: the notebook fetches the dataset directly from this repo.

**Option 2: locally**

```bash
git clone https://github.com/xPTufx/thailand-imports-and-exports-of-fishery-products.git
cd thailand-imports-and-exports-of-fishery-products
pip install -r requirements.txt
jupyter notebook fishery_trade_analysis.ipynb
```

When run locally, the notebook reads `data/import_export.csv` from the cloned repo. Run Jupyter from the repository root so that this relative path resolves.

Notes:
- Requires **Python 3.12+** (the notebook uses f-strings with nested double quotes).
- Tested end to end with pandas 2.3 (what `requirements.txt` installs), where every output matches the saved ones. pandas 3 also runs the notebook without errors, but its dtype outputs print `str` instead of `object`.
- The notebook downloads the *Sarabun* Thai font via `wget` so that Thai chart labels render correctly. On Windows, download the font manually or remove the `!wget` line.

## Repository Structure

```
.
├── data/
│   └── import_export.csv          # raw dataset
├── fishery_trade_analysis.ipynb   # full analysis (Thai)
├── images/                        # exported charts used in this README
├── requirements.txt
└── README.md
```

## Limitations

- **Single year of data.** Seasonality conclusions are tentative, and a multi-year comparison would be needed to confirm them.
- **Explanations are hypotheses.** The notebook offers reasons for patterns (for example, pre-monsoon production or summer demand). These are plausible interpretations, not findings the dataset can prove.
- **Value only.** Net trade is based on trade value (`price`), not on volume or price per kilogram.
- **HS-code granularity.** Raw, frozen, and canned versions of the same species are separate codes, so product-level net trade mixes "same fish, different stage of processing."
- **Re-exports and transit.** Trade with some countries (especially small Pacific nations) may reflect fishing-vessel landings and re-exports rather than ordinary trade, and the dataset can't distinguish them.

## Next Steps

1. **Regulation and tariffs:** would stricter sustainability or labor standards in the US or Japan affect Thai exports more than tariff changes?
2. **Climate:** do El Nino and La Nina shift the timing or size of the monthly peaks?
3. **Supply-chain sensitivity:** how exposed is the canned-tuna industry to raw-fish price swings in key supplier regions?

These need multi-year data and external datasets (prices, climate indices).

## Author

**Tanachot Jekchatree**, [@xPTufx](https://github.com/xPTufx)

<!-- Optional: add your LinkedIn / email here. -->
