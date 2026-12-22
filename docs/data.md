# Dataset

## Overview

The project uses historical hourly electricity load data published
by the Brazilian National Electric System Operator (ONS).

The dataset describes the electricity load of the four subsystems
of the Brazilian interconnected power system (SIN).

- Source: ONS Open Data Portal
- Frequency: Hourly
- Format: CSV
- License: Creative Commons Attribution
- Period: 2020-01-01 to 2026-12-20
- Total records: 244,416

## Data Dictionary

| Column | Data Type | Description |
|---|---|---|
| `id_subsistema` | String | Subsystem identifier |
| `nom_subsistema` | String | Subsystem name |
| `din_instante` | Datetime | Reference timestamp |
| `val_cargaenergiahomwmed` | Float | Average electricity load in MW |

## Subsystems

| Identifier | Subsystem | Records |
|---|---|---:|
| N | North | 61,104 |
| NE | Northeast | 61,104 |
| S | South | 61,104 |
| SE | Southeast/Central-West | 61,104 |

## Data Availability

| Year | Records |
|---|---:|
| 2020 | 35,136 |
| 2021 | 35,040 |
| 2022 | 35,040 |
| 2023 | 35,040 |
| 2024 | 35,136 |
| 2025 | 35,040 |
| 2026 | 33,984 |
| **Total** | **244,416** |

The 2026 dataset is incomplete, covering records through
December 20, 2026, at 23:00.

## Data Acquisition

The original CSV files are stored in `data/raw/`.

Run the following commands from the project root to download them:

```bash
mkdir -p data/raw

for year in {2020..2026}; do
  curl -fL \
    "https://ons-aws-prod-opendata.s3.amazonaws.com/dataset/curva-carga-ho/CURVA_CARGA_${year}.csv" \
    -o "data/raw/CURVA_CARGA_${year}.csv"
done
```

The source files may be updated by the ONS after publication.
Record counts and date ranges refer to the local dataset inspected
on December 22, 2026.

## Data Characteristics

- Each observation represents the electricity load of a subsystem
  at a specific hour.
- Each subsystem forms a univariate time series.
- Historical CSV files use `SUDESTE` as the name for subsystem SE,
  while the 2026 file uses `SUDESTE/CENTRO-OESTE`.
- The subsystem identifier remains consistent across all files.

## Exploratory Data Analysis

The following aspects will be investigated during the exploratory
data analysis:

- Missing values and timestamps.
- Duplicate records.
- Data consistency across years and subsystems.
- Electricity load distributions.
- Temporal trends and seasonality.
- Outliers and anomalies.
- Autocorrelation and lag relationships.

## References

- [ONS Open Data - Hourly Load Curve](https://dados.ons.org.br/dataset/curva-carga)
- [Official Data Dictionary](https://ons-aws-prod-opendata.s3.amazonaws.com/dataset/curva-carga-ho/DicionarioDados_CurvaCarga.pdf)