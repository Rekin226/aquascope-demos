---
case: 07_greenbrier_flood_frequency
title: "Flood frequency on the Greenbrier River at Alderson, West Virginia"
aquascope_version: "1.7.0"
showcases:
  - flood_analysis_lp3
  - flood_analysis_gev_lmoments
data_source: "USGS NWIS annual peak flow, gauge 03183500, retrieved 2026-12-26"
runtime_minutes: 1
created: 2026-12-26
---

# Flood frequency on the Greenbrier River at Alderson, West Virginia

## The scenario

USGS gauge **03183500** drains 1,364 square miles and has an annual peak for every water year from 1896 to 2025 (130 peaks, none flagged as regulated). The three largest are January 1996 (94,000 cfs), November 1985 (90,600 cfs) and June 2016 (80,700 cfs).

## What this proves about AquaScope

- **`flood_analysis(method="lp3")`**: with the published regional skew, reproduces the USGS at-site estimates for the same years to within 0.1%.
- **`flood_analysis(method="gev_lmoments")`**: fits the GEV alternative on the same peaks with the same call.

## Results

Log-Pearson III (LP3) fitted to all 130 peaks, with the USGS West Virginia regional skew. GEV by L-moments is shown for comparison.

| Return period | LP3 (cfs) | LP3 90% interval | GEV (cfs) |
|---|---|---|---|
| 2 yr | 34,126 | 32,288 to 36,068 | 34,059 |
| 5 yr | 46,796 | 43,870 to 49,918 | 46,431 |
| 10 yr | 54,991 | 51,042 to 59,245 | 54,660 |
| 25 yr | 65,136 | 59,697 to 71,070 | 65,102 |
| 50 yr | 72,554 | 65,910 to 79,868 | 72,880 |
| **100 yr** | **79,865** | 71,955 to 88,645 | 80,628 |
| 200 yr | 87,128 | 77,896 to 97,454 | 88,374 |
| 500 yr | 96,717 | 85,652 to 109,210 | 98,635 |

![Frequency curve](outputs/flood_frequency_curve.png)

## Validation

**1. FEMA Flood Insurance Study.** All five published return periods agree within the ±10% tolerance.

| Return period | This fit, 1896 to 2025 | FEMA | Difference |
|---|---|---|---|
| 10 yr | 54,991 | 55,540 | -1.0% |
| 25 yr | 65,136 | 66,240 | -1.7% |
| 50 yr | 72,554 | 74,140 | -2.1% |
| 100 yr | 79,865 | 81,990 | -2.6% |
| 500 yr | 96,717 | 100,300 | -3.6% |

![Validation](outputs/validation.png)

Source: Greenbrier County FIS 54025CV001B, Table 9, "At USGS gage at City of Alderson" ([PDF](https://data.wvgis.wvu.edu/pub/NSF/FloodProfiles/54025CV001B.pdf)). This copy is the **preliminary** issue of 30 September 2021. The maps became effective on 5 July 2023 ([notice](https://regulations.justia.com/regulations/fedreg/2023/02/10/2023-02912.html)); the effective FIS could not be opened, so check that Table 9 is unchanged before citing it. FEMA combined a gauge analysis (Table 11 lists the record to May 2017) with regional regression equations, so an exact match is not expected.

**2. USGS at-site estimates, same years.** Refitting only 1896 to 2007 reproduces the USGS estimates at all eight return periods to within 0.1%. For example, the 100-year flood is 79,935 cfs here and 79,900 cfs published. Source: [SIR 2010-5033](https://pubs.usgs.gov/sir/2010/5033/pdf/sir2010-5033.pdf), Table 3, station 198, row Qs.

The two references are not independent of this record. They test the method, not the true flood risk.

## Method notes

- Regional skew is 0.110 with a mean-square error of 0.2174 (SIR 2010-5033, Table 1 and text). The weighted skew is -0.104.
- **Peaks are indexed by water year.** USGS peaks are one per water year (October to September), so two can share a calendar year. AquaScope releases up to 1.7.0 regroup dated input by calendar year and keep only the larger, which would leave 117 of the 130 peaks and raise the 100-year estimate from 79,865 to 81,309 cfs. The notebook labels each peak by water year, which keeps all of them in any version.
- This is an LP3 moments fit with weighted skew. AquaScope's Expected Moments Algorithm, the full Bulletin 17C procedure, gives the same estimates here because no peaks are censored.
- Two early peaks (water years 1900 and 1901) are maximum daily averages, so the true peaks were somewhat higher.

## Limits

- The four largest floods all plot above the fitted curve (see `outputs/qq_diagnostic.png`), so the fit may understate rare floods.
- The fit assumes flood risk has not changed since 1896. No trend test was run.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

Runtime: under a minute. The USGS peaks are committed in `data/`, so no download is needed.

## Outputs

See `outputs/`:

- `flood_frequency_curve.png`: LP3 with its 90% interval, observed peaks and the FEMA values.
- `qq_diagnostic.png`: observed peaks against LP3 quantiles.
- `validation.png` and `validation.csv`: differences from FEMA (figure and table) and from USGS (table).
- `return_periods.csv`: LP3 and GEV estimates with the LP3 interval.
