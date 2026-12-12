# Methodology and data notes

This document summarizes the team's original Indonesian-language academic report and presentation. It is documentation of the reported workflow, not executable cleaning code.

## Source and scope

The final team report identifies the Kaggle dataset [Daftar Harga Rumah Jabodetabek](https://www.kaggle.com/datasets/nafisbarizki/daftar-harga-rumah-jabodetabek), drawn from Rumah123.com listings through 2022. The source data contains 3,552 records and 27 variables, spanning nine city/region groups.

## Preparation

The report describes deleting rows with missing values in `price_in_rp`, `land_size_m2`, `building_size_m2`, `furnishing`, and `certificate`. The presentation lists the key fields but does not mention `furnishing`. Prices were standardized to rupiah, and `bedrooms`, `bathrooms`, `carports`, `maid_bedrooms`, `maid_bathrooms`, and `floors` were converted to integer types.

| Derived field | Documented definition |
| --- | --- |
| `price_per_m2` | `price_in_rp / land_size_m2` |
| `total_rooms` | `bedrooms + bathrooms` |
| `price_per_category` | Affordable: below IDR 500 million; Middle: IDR 500 million through IDR 3 billion; Premium: above IDR 3 billion |

## Dashboard design

The archived dashboard has filters for category, city and certificate; KPI cards for listing count, mean asking price, mean price per square metre, most frequent certificate and segment; bar charts for city and district averages; a donut chart for segment distribution; and a line chart of average price per square metre across room counts by segment.

## Record-count reconciliation

- Original dataset: 3,552 records.
- Written report after cleaning: 2,980 records (about 83.9% retained).
- Presentation and archived dashboard: 2,978 records.

The difference of two records is unresolved. The dashboard values in the repository are transcribed from the archived export, not recomputed. The raw and cleaned datasets are not available in this package.

## Interpretation limits

Listing shares do not measure buyer demand, sales or absorption rates. Average prices can be sensitive to extreme observations and small group sizes. The observed association with room count does not establish causation or profitability. The analysis is historical and descriptive, and findings should not be treated as current market forecasts.
