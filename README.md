# Marine heatwaves and warming in Irish waters
![Summary](figures/5_linkedin_card.png)

A self-directed learning project analysing 32 years of satellite sea surface temperature (SST) around Ireland: how fast the sea is warming, where, and how often marine heatwaves occur.

## Question
How has SST changed around Ireland since 1993, and how often do marine heatwaves occur?

## Data
Daily gap-filled satellite SST (0.05° grid), reprocessed L4 product from the Copernicus Marine Service (SST_ATL_SST_L4_REP_OBSERVATIONS_010_026). Area: 50.5–55.5°N, 12–5°W. Period: 1993–2024.
E.U. Copernicus Marine Service Information, https://doi.org/10.48670/moi-00153

## Method
1. Area-average SST (weighted by latitude), daily.
2. Seasonal "normal" and a 90th-percentile threshold per day of year (±5-day window, 31-day smoothing).
3. A marine heatwave = 5+ days above the threshold; events separated by 2 days or fewer are merged. (Simplified version of Hobday et al., 2016.)
4. Warming trend: linear fit to yearly means, with a 95% range. Per-grid-cell trends shown as a map.

## Key results
- Area-average warming: 0.09 °C per decade, with an approximate 95% range of ±0.10 — the range includes zero, so the trend is not clearly separated from natural variability over this period. [Update if you re-run with a longer record.]
- 42 marine heatwave events; the longest lasted 72 days (from 7 Aug 2003).
- Warming is strongest in the Irish Sea and Celtic Sea and weaker along parts of the west and south-west coast.
- [Add your finding about 2007 once you have checked it.]

## Limitations
- Satellite analysis product, less reliable near the coast.
- Area-averaging hides local differences.
- 32 years is short for separating climate change from natural variability.
- Heatwave method simplified (area-average, thresholds from the same period, no adjustment for the trend). Events are counted in the year they started.
- 8 days had no data (one in each of 8 years); single-day gaps are bridged by the event-merging rule.

## Run it yourself
1. Free account at https://marine.copernicus.eu
2. `pip install -r requirements.txt`
3. Open `irish_sst_marine_heatwaves.ipynb` and run the cells in order (the first download cell has a TEST_MODE switch).

## About
Self-directed project by [Your name]. [LinkedIn link]
