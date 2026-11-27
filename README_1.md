# Number of documents per planning application in London

How many documents a typical London planning application involves, comparing small schemes (1–9 homes) with slightly larger ones (10–25 homes).

Original chart: https://datawrapper.dwcdn.net/gcTf7/5/
Published by: Britain Remade

## Files

| File | What it is |
|---|---|
| `data/documents-per-application.csv` | Chart-ready data, one row per scheme size |

## Data dictionary

| Column | Description |
|---|---|
| `Homes in scheme` | Size band of the application: 1–9 homes or 10–25 homes |
| `Median` | Median number of documents per application |
| `Mean` | Mean (average) number of documents per application |
| `90th percentile` | Number of documents that 90% of applications fall at or below, showing the heavier end of the range |

All values are rounded to whole documents.

## Definitions and method

- **Underlying data:** Serac Technologies planning data, London decisions.
- **Time periods differ by band:**
  - 1–9 homes: decisions from July 2024 to October 2026
  - 10–25 homes: decisions from 2018 to October 2026
- **Reading the figures:** the mean is above the median in both bands, so a minority of applications have many more documents than is typical. The 90th percentile shows how heavy those cases get.

## Chart specification

| | |
|---|---|
| Title | Number of documents per planning application in London, by number of homes in the scheme |
| Subtitle | None |
| Chart type | Grouped horizontal bar chart: two groups (1–9 homes, 10–25 homes), three bars each |
| Bar order within each group | Median, Mean, 90th percentile (top to bottom) |
| Colour | One colour per measure (Median, Mean, 90th percentile), with a legend above the chart |
| Labels | Value shown on each bar. No value axis or gridlines |
| Source line | Chart: Britain Remade • Source: Serac planning data, London decisions (1–9 homes: Jul 2024–Oct 2026; 10–25 homes: 2018–Oct 2026). |

Use your own colours and fonts. Please keep the three measures visually distinct and in the same order in both groups.

## Source and permissions

Data supplied by [Serac Technologies](https://seractech.co.uk) and republished with their permission. Please credit **Serac Technologies** as the data source and **Britain Remade** for the chart.

## Contact

If you have any queries about data or need anything else to upload to website: Fin McCarron, fmccarron@britainremade.co.uk
