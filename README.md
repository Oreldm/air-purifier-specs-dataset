---
license: cc-by-4.0
task_categories:
- tabular-classification
- tabular-regression
language:
- en
tags:
- air-purifiers
- hepa
- cadr
- indoor-air-quality
- consumer-engineering
pretty_name: True HEPA Air Purifier Verified Specifications (46 Models, 2026)
size_categories:
- n<1K
---

# True HEPA Air Purifier Verified Specifications Dataset (46 Models, 2026)

Open, reproducible engineering dataset of **46 flagship residential and commercial air purifiers** across **17 brands** maintained by **[AirPurifier-Review.com](https://airpurifier-review.com/)**. Every record contains verified manufacturer & AHAM/ENERGY STAR specifications paired with our deterministic **0–100 Spec Score**.

## Interactive Engineering Tools & Guides

- **Full Interactive Air Purifier Database:** [https://airpurifier-review.com/database/](https://airpurifier-review.com/database/)
- **Room CADR & 4.8 ACH Sizing Calculator:** [https://airpurifier-review.com/cadr-calculator/](https://airpurifier-review.com/cadr-calculator/)
- **5-Year Replacement HEPA Filter & Electricity TCO Calculator:** [https://airpurifier-review.com/tco-calculator/](https://airpurifier-review.com/tco-calculator/)
- **Air Contaminant & Feature Matcher (Smoke, Pets, VOCs, Nursery):** [https://airpurifier-review.com/purifier-finder/](https://airpurifier-review.com/purifier-finder/)
- **Spec Score Methodology (0–100 Deterministic Formula):** [https://airpurifier-review.com/methodology/spec-score/](https://airpurifier-review.com/methodology/spec-score/)
- **Flagship Guides:**
  - [Best Large-Room Air Purifiers (2026)](https://airpurifier-review.com/guides/best-large-room-air-purifiers/)
  - [Best Replacement HEPA & Carbon Filters](https://airpurifier-review.com/guides/best-replacement-hepa-filters/)
  - [Best Pet Air Purifiers for Dander & Odor](https://airpurifier-review.com/guides/best-pet-air-purifiers-for-dander-and-odor/)
  - [Best Quiet Nursery Air Purifiers](https://airpurifier-review.com/guides/best-nursery-air-purifiers/)
  - [Best Air Purifiers for VOCs, Formaldehyde & Smoke](https://airpurifier-review.com/guides/best-air-purifiers-for-vocs-formaldehyde-and-smoke-odor/)

## Top 10 Air Purifiers by Deterministic Spec Score

| Model | Brand | Spec Score | Smoke CADR | 4.8 ACH Area | Noise Floor | Annual Filters |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| [Airthings View Plus (Radon, PM2.5, CO2, VOC)](https://airpurifier-review.com/models/airthings-view-plus/) | Airthings | **99/100** | 0 CFM | 0 sq ft | 0–0 dB | 0 USD/yr |
| [AirGradient ONE (I-9PSL) Open-Source IAQ Monitor](https://airpurifier-review.com/models/airgradient-one-i9psl/) | AirGradient | **98/100** | 0 CFM | 0 sq ft | 0–0 dB | 0 USD/yr |
| [Midea Cube 50 Pint Smart Dehumidifier](https://airpurifier-review.com/models/midea-cube-50-pint-dehumidifier/) | Midea | **90/100** | 0 CFM | 4500 sq ft | 42–49 dB | 0 USD/yr |
| [Hisense 50 Pint Smart Pump Dehumidifier](https://airpurifier-review.com/models/hisense-50-pint-pump/) | Hisense | **89/100** | 0 CFM | 4500 sq ft | 46–51 dB | 0 USD/yr |
| [GE 50 Pint Smart Dehumidifier With Pump](https://airpurifier-review.com/models/ge-50-pint-smart-pump/) | GE | **89/100** | 0 CFM | 4500 sq ft | 46–52 dB | 0 USD/yr |
| [hOmeLabs 50 Pint ENERGY STAR Dehumidifier](https://airpurifier-review.com/models/homelabs-50-pint-dehumidifier/) | hOmeLabs | **88/100** | 0 CFM | 4500 sq ft | 48–52 dB | 0 USD/yr |
| [AEOCKY Large Room H13 HEPA Air Purifier](https://airpurifier-review.com/models/aeocky-large-room-hepa/) | AEOCKY | **87/100** | 340 CFM | 525 sq ft | 22–52 dB | 48 USD/yr |
| [Smart Air Blast Mini MkII](https://airpurifier-review.com/models/smart-air-blast-mini/) | Smart Air | **87/100** | 435 CFM | 674 sq ft | 28–49 dB | 85 USD/yr |
| [Qingping Air Monitor Lite (HomeKit)](https://airpurifier-review.com/models/qingping-air-monitor-lite/) | Qingping | **87/100** | 0 CFM | 0 sq ft | 0–0 dB | 0 USD/yr |
| [Levoit Core 600S](https://airpurifier-review.com/models/levoit-core-600s/) | Levoit | **86/100** | 410 CFM | 635 sq ft | 26–55 dB | 69 USD/yr |

## Quick Python Usage

```python
import pandas as pd

air = pd.read_csv("air_purifiers.csv")
# Highest verified CADR per Watt
print(air.sort_values("cadr_per_watt", ascending=False)[["name", "cadr_cfm", "watts", "cadr_per_watt", "annual_filter_cost_usd"]].head(8))
```

## License & Citation

Released under **CC BY 4.0**. If you cite this dataset in research, articles, or benchmarks, please link back to [AirPurifier-Review.com](https://airpurifier-review.com/).
