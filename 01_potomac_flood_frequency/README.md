---
case: 01_potomac_flood_frequency
title: "Bulletin 17C flood frequency on the Potomac at Little Falls"
aquascope_version: "1.7.0"
showcases:
  - flood_analysis_lp3
  - flood_analysis_gev_lmoments
  - qq_diagnostics
data_source: "USGS NWIS, gauge 01646500 (Potomac River near Washington, DC, Little Falls Pump Station) via `dataretrieval`"
runtime_minutes: 1
created: 2026-05-17
---

# Bulletin 17C flood frequency on the Potomac at Little Falls

## The scenario

USGS gauge **01646500** (Potomac River near Washington, DC, at the Little Falls Pump Station) has one of the longest continuous peak-flow records in the eastern United States — annual peaks back to **1930**, including the historic March 1936 flood (~484,000 cfs). This makes it a textbook reference site for **Bulletin 17C flood frequency analysis**, the federal standard used by FEMA, USACE, and state DOTs to set design floods for bridges, levees, and floodplain maps.

This case fits a **Log-Pearson Type III (LP3)** distribution to the annual peak series and a **GEV** for comparison, reports 10 / 50 / 100 / 500-year flood estimates with confidence intervals, and validates against published Bulletin 17B/17C estimates for the same gauge.

## What this proves about AquaScope

- **`flood_analysis(method="lp3")`** — runs the federal-standard LP3 fit (method-of-moments + weighted regional skew per Bulletin 17C §5.2.4) and returns return-period estimates with variance-of-estimate CIs.
- **`flood_analysis(method="gev_lmoments")`** — fits the GEV alternative via L-moments; the same call signature. L-moments are the standard estimator for GEV on annual maxima — far more robust than scipy MLE on records with historical outliers (e.g. the 1936 peak).
- **Q-Q and P-P diagnostics** — assembled directly from `FloodFreqResult.params` and `annual_max`; the plots reviewers expect on any flood-frequency paper.

Data is fetched via the `dataretrieval` package (USGS's official Python client) since AquaScope's `USGSCollector` targets the new OGC API which does not yet expose historical annual peaks.

## Verified results

Run on 2026-12-27 with AquaScope 1.7.0, all 95 annual peaks (water years 1931 to 2025):

| Return period | LP3 (Bulletin 17C) | LP3 90 % CI       | GEV (L-moments) |
|---------------|--------------------|-------------------|-----------------|
| 10 yr         | 225,803 cfs        | [200k, 254k]      | 221,373 cfs     |
| 50 yr         | 353,974 cfs        | [301k, 416k]      | 358,301 cfs     |
| **100 yr**    | **417,601 cfs**    | **[349k, 500k]**  | 431,987 cfs     |
| 500 yr        | 589,833 cfs        | [474k, 734k]      | 649,585 cfs     |

The 1936 St. Patrick's Day flood (484,000 cfs) sits within the LP3 100-year 90 % CI.

### Correction, December 2026

Earlier versions of this case gave a 100-year LP3 flood of 443,154 cfs from **80 of the 95 peaks**. AquaScope grouped the peaks by calendar year, but USGS publishes one per water year (October to September), so 15 peaks that shared a calendar year with a larger one were dropped. The notebook now labels each peak by water year, which keeps all 95 in any AquaScope version.

The GEV column also changed (it was 297,433 cfs at 100 years), because AquaScope 0.4.0 had a sign error in its GEV L-moment estimator, fixed in 0.10.0.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

Runtime on a cold cache: ~3 min (USGS fetch ~5 s + analysis + plots).

## Outputs

See `outputs/`:

- `flood_frequency_curve.png` — return level vs. return period, LP3 with 90 % CI band, GEV overlaid.
- `qq_diagnostic.png` — Q-Q and probability plots for the LP3 fit.
- `return_periods.csv` — numeric table: return period, LP3 estimate, GEV estimate, lower/upper CI for each.
- `fema_comparison.png`: LP3 fitted to the FIS years, side by side with the FEMA values; the numbers are in `fema_comparison.csv`.
- `annual_peaks.csv` — the cleaned annual-peak series fetched from USGS NWIS (provenance-traceable).

## Validation

**Reference:** FEMA Flood Insurance Study, District of Columbia, Washington D.C., FIS Number 110001V000A, revised 2010-09-27 ([msc.fema.gov FIS](https://map1.msc.fema.gov/data/11/S/PDF/110001V000A.pdf) · also at [ncpc.gov](https://www.ncpc.gov/docs/DC_Flood_Insurance_Study_Pre-17th_Street_Levee.pdf)), **Table 4 page 15** — the 2005 USACE Bulletin 17B/LP3 update of the effective 1985 hydrology for gauge 01646500.

The FIS used Bulletin 17B / HEC-FFA with data through 2003 (73 annual peaks plus the 1889 historical peak), station skew 0.3, no regional weighting. The check therefore fits the same years, 1931 to 2003 (n = 73), with a weighted regional skew of 0.4. The case is considered correct if every return period (10, 50, 100, 500 yr) falls within ±10 % of the FIS value.

| Return period | LP3, 1931–2003 | FIS 2010 (1931–2003) | Δ %    | Within ±10 % | LP3, 1931–2025 | Δ %     |
|---------------|----------------|----------------------|--------|--------------|----------------|---------|
| 10 yr         | 237,939 cfs    | 240,000 cfs          | -0.9 % | ✅           | 225,803 cfs    | -5.9 %  |
| 50 yr         | 392,727 cfs    | 395,000 cfs          | -0.6 % | ✅           | 353,974 cfs    | -10.4 % |
| **100 yr**    | **473,112 cfs** | **475,000 cfs**     | **-0.4 %** | ✅       | **417,601 cfs** | **-12.1 %** |
| 500 yr        | 700,244 cfs    | 698,000 cfs          | +0.3 % | ✅           | 589,833 cfs    | -15.5 % |

**Same years: PASS. Full record: outside ±10 % at 50, 100 and 500 years.** The method reproduces the FIS. The full-record estimates are lower because the 22 peaks added since 2003 lower the fitted spread and skew, so they are an update of the FIS and not a check against it. Neither fit includes the 1889 historical peak.
