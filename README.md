# Jabodetabek Real Estate Market Analysis

**Business Intelligence & Analytics | Universitas Brawijaya | Academic team project**

An exploratory analysis of residential property listings across Greater Jakarta (Jabodetabek), using historical 2022 listing data and an interactive Looker Studio dashboard to examine price disparities, market segments, and property characteristics.

[**Open the interactive Looker Studio dashboard**](https://datastudio.google.com/reporting/6ac08de8-21a5-4779-ba7d-578f9246c5c1) · [View the original dashboard PDF export](dashboard/dashboard-export.pdf)

## Dashboard preview

![Original Looker Studio dashboard export showing KPI cards, regional prices, price segments, top districts and price per square metre by room count](dashboard/dashboard-overview.png)

*Preview from the team's archived dashboard export; the linked live report may differ.*

## Business questions

- How do asking prices vary across cities and districts in Jabodetabek?
- Which price segment accounts for the largest share of available listings?
- How does land price per square metre vary with room count and price segment?
- What opportunities for further market research can be identified from the listing distribution?

## Dataset and tools

| Item | Description |
| --- | --- |
| Source | [Daftar Harga Rumah Jabodetabek — Kaggle](https://www.kaggle.com/datasets/nafisbarizki/daftar-harga-rumah-jabodetabek), as cited in the final team report; originally sourced from Rumah123.com |
| Period | Listings through the end of 2022 |
| Original dataset | 3,552 records, 27 variables, 9 city/region groups |
| Dashboard snapshot | 2,978 listings |
| Visualization | Looker Studio (Google Data Studio) |

## Data preparation and analytical workflow

1. Review missing values in key fields, including price, land and building area, and certificate type; the written report also lists furnishing.
2. Standardize prices in Indonesian rupiah and convert room, parking and floor counts to numeric types.
3. Derive `price_per_m2` (asking price divided by land area), `total_rooms` (bedrooms plus bathrooms), and `price_per_category` (price segment).
4. Visualize KPI cards, city-level average asking prices, segment shares, the ten highest-priced districts by average asking price, and price per square metre versus room count.
5. Interpret patterns and develop preliminary business recommendations as a team.

See [methodology and limitations](documentation/methodology.md) for the field definitions and record-count discrepancy.

## Key findings

The following figures are from the archived dashboard and team report, not a fresh computation from the raw dataset.

| Dashboard metric | Value |
| --- | ---: |
| Listings | 2,978 |
| Mean asking price | IDR 3,991,858,798 |
| Mean asking price per m² of land | IDR 18,450,863.42 |
| Most frequent certificate | SHM (Hak Milik) |
| Most frequent price segment | Middle |

| Price segment | Asking price | Share of listings |
| --- | --- | ---: |
| Affordable (Murah) | Below IDR 500 million | 9.2% |
| Middle (Menengah) | IDR 500 million–3 billion | 61.4% |
| Premium (Mahal) | Above IDR 3 billion | 29.4% |

- Central Jakarta had an average asking price close to IDR 19 billion; Depok and Bekasi averaged around IDR 1.5 billion in the team analysis.
- Middle-priced listings dominated the sample, while affordable listings were relatively scarce. This suggests an area for further affordability and demand research, not proof of unmet demand.
- The premium segment showed a local peak in average price per square metre at eight total rooms in the displayed range. This descriptive pattern warrants further investigation rather than a causal or profit-maximizing conclusion.

## Business recommendations

- Investigate affordable housing opportunities in lower-priced satellite cities such as Bekasi, Depok and Bogor, validating demand and costs before making investment decisions.
- Compare premium neighborhoods separately rather than relying only on city-level averages.
- Validate the observed room-count pattern against location, property size and sample counts before using it for product design.

## My contribution — Farrel Radya Putra

I participated in this four-member academic project and collaborated on the property market analysis. The data preparation, dashboard development and analytical findings documented here are team deliverables; this repository does not claim independent authorship of the entire project.

This project strengthened my interest in business intelligence, data visualization and communicating analytical findings for business decisions.

## Team credits

- Farrel Radya Putra
- Muhammad Syauqi Imaduddin
- Muhammad Abdul Fatah
- Andhika Gusti Al-Fahrezi

Business Intelligence and Analytics, Information Systems, Universitas Brawijaya.

## Repository contents

- `dashboard/` — original dashboard PDF export and a PNG preview.
- `documentation/methodology.md` — documented data preparation, definitions and limitations.
- `data/README.md` — source link and data availability notes.

## Limitations and data access

This analysis uses historical asking prices, not completed property transactions or current market valuations. The report documents 2,980 records after cleaning, while the presentation and dashboard show 2,978; the reason for the two-record difference has not been independently verified. The raw dataset and original cleaning files are not bundled, so the results are not independently reproducible from this repository alone. The live report's access and data-source permissions should be checked separately. No claim of causation, demand prediction or realized investment return is made.
