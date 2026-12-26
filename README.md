---
license: cc-by-4.0
task_categories:
- tabular-classification
- tabular-regression
language:
- en
tags:
- air-purifiers
- water-filtration
- indoor-air-quality
- reverse-osmosis
- nsf-ansi
- pfas
- consumer-engineering
pretty_name: Air Purifier & Water Filtration Verified Specifications (2026)
size_categories:
- n<1K
---

# Air Purifier & Home Water Filtration Verified Specifications Dataset (2026)

Open, reproducible engineering dataset of **56 flagship home air purifiers (30) and water filtration systems (26)** maintained by **[AirPurifier-Review.com](https://airpurifier-review.com/)**. Every record contains verified manufacturer & certification-body specifications (AHAM Verifide, ENERGY STAR, NSF/ANSI 42/53/58/401, IAPMO, WQA) paired with our deterministic **0–100 Spec Score**.

## Interactive Engineering Tools & Guides

- **Full Interactive Spec Database:** [https://airpurifier-review.com/database/](https://airpurifier-review.com/database/)
- **Room CADR & 4.8 ACH Sizing Calculator:** [https://airpurifier-review.com/cadr-calculator/](https://airpurifier-review.com/cadr-calculator/)
- **5-Year Replacement Filter & Electricity TCO Calculator:** [https://airpurifier-review.com/tco-calculator/](https://airpurifier-review.com/tco-calculator/)
- **Water Contaminant & NSF/ANSI Matcher (PFAS, Lead, Fluoride, Scale):** [https://airpurifier-review.com/water-finder/](https://airpurifier-review.com/water-finder/)
- **Spec Score Methodology (0–100 Deterministic Formula):** [https://airpurifier-review.com/methodology/spec-score/](https://airpurifier-review.com/methodology/spec-score/)
- **Top Buying & TCO Guides:**
  - [Best Large-Room Air Purifiers (2026)](https://airpurifier-review.com/guides/best-large-room-air-purifiers/)
  - [Best Under-Sink Reverse Osmosis Systems (2026)](https://airpurifier-review.com/guides/best-under-sink-reverse-osmosis-systems/)
  - [Best Replacement HEPA & Carbon Filters](https://airpurifier-review.com/guides/best-replacement-hepa-filters/)
  - [Best PFAS & Lead Water Filters for Baby Formula](https://airpurifier-review.com/guides/best-pfas-lead-water-filters-for-babies/)

## Files Included

| File | Description | Rows |
| :--- | :--- | :---: |
| `air_water_specs.csv` | Unified flat table of all air purifiers and water filters with Spec Scores | 56 |
| `air_purifiers.csv` | Air purifier specs (CADR CFM, 4.8 ACH sq ft, HEPA grade, carbon, dB, watts, CADR/W, annual filter cost) | 30 |
| `water_filters.csv` | Water filtration specs (NSF/ANSI 42/53/58/401/PFAS, GPD/GPM, pure-to-drain ratio, lifespan, annual filter cost) | 26 |
| `air_water_specs.json` | Nested JSON export including per-criterion Spec Score breakdowns and full manufacturer spec tables | 56 |
| `eda_air_water_specs.ipynb` | Ready-to-run Python exploratory data analysis notebook (CADR/W, 5-year TCO, PFAS certification coverage) | — |

## Top Air Purifiers by Deterministic Spec Score

| Model | Brand | Spec Score | Smoke CADR | 4.8 ACH Area | Noise Floor | Annual Filters |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| [AEOCKY Large Room H13 HEPA Air Purifier](https://airpurifier-review.com/models/aeocky-large-room-hepa/) | AEOCKY | **87/100** | 340 CFM | 525 sq ft | 22–52 dB | 48 USD/yr |
| [Levoit Core 600S](https://airpurifier-review.com/models/levoit-core-600s/) | Levoit | **86/100** | 410 CFM | 635 sq ft | 26–55 dB | 69 USD/yr |
| [Coway Airmega ProX](https://airpurifier-review.com/models/coway-airmega-prox/) | Coway | **85/100** | 568 CFM | 880 sq ft | 23–46 dB | 175 USD/yr |
| [IQAir Atem X](https://airpurifier-review.com/models/iqair-atem-x/) | IQAir | **84/100** | 450 CFM | 695 sq ft | 22–55 dB | 165 USD/yr |
| [Blueair Blue Pure 211i Max](https://airpurifier-review.com/models/blueair-blue-pure-211i-max/) | Blueair | **83/100** | 410 CFM | 635 sq ft | 23–53 dB | 85 USD/yr |
| [Dreame AirPursue PM20](https://airpurifier-review.com/models/dreame-airpursue-pm20/) | Dreame | **83/100** | 355 CFM | 550 sq ft | 24–54 dB | 79 USD/yr |
| [Dyson Purifier Big+Quiet Formaldehyde BP03](https://airpurifier-review.com/models/dyson-purifier-big-quiet-bp03/) | Dyson | **83/100** | 350 CFM | 540 sq ft | 26–56 dB | 65 USD/yr |
| [Coway Airmega 400](https://airpurifier-review.com/models/coway-airmega-400/) | Coway | **81/100** | 350 CFM | 540 sq ft | 22–52 dB | 119 USD/yr |

## Top Water Filtration Systems by Deterministic Spec Score

| Model | Brand | Spec Score | Flow Rate | Pure-to-Drain Ratio | Annual Filters |
| :--- | :--- | :---: | :---: | :--- | :---: |
| [Waterdrop G3P800](https://airpurifier-review.com/models/waterdrop-g3p800/) | Waterdrop | **90/100** | 800 GPD | 3:1 pure to drain | 135 USD/yr |
| [Waterdrop G3P600](https://airpurifier-review.com/models/waterdrop-g3p600/) | Waterdrop | **88/100** | 600 GPD | 2:1 pure to drain | 125 USD/yr |
| [Cobectal Under-Sink Direct-Connect Water Filter](https://airpurifier-review.com/models/cobectal-under-sink-filter/) | Cobectal | **85/100** | 1.6 GPM | Zero waste (100% filtered) | 38 USD/yr |
| [AquaTru Classic Countertop RO](https://airpurifier-review.com/models/aquatru-classic-countertop-ro/) | AquaTru | **85/100** | 90 GPD | 3:1 pure to drain | 95 USD/yr |
| [AquaTru Carafe Glass Countertop RO](https://airpurifier-review.com/models/aquatru-carafe-countertop-ro/) | AquaTru | **84/100** | 75 GPD | 3:1 pure to drain | 92 USD/yr |
| [Waterdrop G2P600 Tankless RO](https://airpurifier-review.com/models/waterdrop-g2p600/) | Waterdrop | **81/100** | 600 GPD | 2:1 pure to drain | 98 USD/yr |
| [NU Aqua Efficiency Series 600GPD Tankless RO](https://airpurifier-review.com/models/nu-aqua-efficiency-600gpd/) | NU Aqua | **79/100** | 600 GPD | 2:1 pure to drain | 115 USD/yr |
| [Waterdrop X12 Alkaline Mineral Tankless RO](https://airpurifier-review.com/models/waterdrop-x12/) | Waterdrop | **79/100** | 1200 GPD | 3:1 pure to drain | 155 USD/yr |

## Quick Python Usage

```python
import pandas as pd

air = pd.read_csv("air_purifiers.csv")
water = pd.read_csv("water_filters.csv")

# Best air purifiers by CADR per Watt
print(air.sort_values("cadr_per_watt", ascending=False)[["name", "cadr_cfm", "watts", "cadr_per_watt", "annual_filter_cost_usd"]].head(5))

# Water filters targeting both PFAS and Fluoride
pfas_fluoride = water[water["contaminants"].str.contains("PFAS") & water["contaminants"].str.contains("Fluoride")]
print(pfas_fluoride[["name", "spec_score", "waste_ratio", "annual_filter_cost_usd"]])
```

## License & Citation

Released under **CC BY 4.0**. If you cite this dataset in research, articles, or benchmarks, please link back to [AirPurifier-Review.com](https://airpurifier-review.com/).
