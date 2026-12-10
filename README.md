# Marine heatwaves and warming in Irish waters

![Summary](figures/5_linkedin_card.png)

A self-directed learning project analysing 43 years of satellite sea surface temperature (SST) around Ireland: how fast the sea is warming, where, and how often marine heatwaves occur.

## Question

How has sea surface temperature changed around Ireland since 1982, and how often do marine heatwaves occur?

## Data

- **Product:** Reprocessed daily gap-free SST, L4, 0.05° grid, from the Copernicus Marine Service (`SST_ATL_SST_L4_REP_OBSERVATIONS_010_026`, dataset `cmems-IFREMER-ATL-SST-L4-REP-OBS_FULL_TIME_SERIE`).
- **Area:** 50.5–55.5°N, 12–5°W (Irish Sea, Celtic Sea and the Atlantic approaches to Ireland).
- **Period:** 1 Jan 1982 – 31 Dec 2024 (15,706 days).
- **Credit:** E.U. Copernicus Marine Service Information, https://doi.org/10.48670/moi-00153

## Method

1. Average SST over the whole area for each day, weighting grid cells by cos(latitude). Gaps of up to 3 days were filled by linear interpolation.
2. For each day of the year, compute a seasonal "normal" (mean) and a heatwave threshold (90th percentile) from a ±5-day window across all years, both smoothed over 31 days.
3. A **marine heatwave** is a run of 5 or more days above the threshold. Events separated by 2 days or fewer are merged. This is a simplified version of the definition in Hobday et al. (2016).
4. **Warming trend:** a straight-line fit to the yearly average SST, with an approximate 95% range. A per-grid-cell version of the same fit gives the trend map.

## Key results

- **Warming:** 0.17 °C per decade (approximate 95% range ±0.07, about 0.10 to 0.24). Over this 43-year record the range excludes zero.
- **Heatwaves:** 61 events. The longest lasted 75 days, starting on 6 Aug 2003.
- **Strongest event:** a 64-day heatwave from 6 May to 8 Jul 2023, peaking at +2.9 °C above normal.
- **Most heatwave days in a year:** 2007, with 141 days. These came from five moderate events spread across the year (the strongest was +1.4 °C in April–May), not from one extreme event. The April–May 2007 event coincides with a spring that SMHI and KNMI described as record warm in Europe; I have not tested whether the two are linked.
- **Where it warms fastest:** the Irish Sea and Celtic Sea show the strongest warming, while parts of the south-west coast show weak or near-zero change. See the trend map in `figures/`.

## Limitations

- This is a satellite analysis product, not direct measurements, and it is less reliable close to the coast.
- Averaging over a large area hides local differences.
- 43 years is still short for separating climate change from natural variability, and a straight-line trend is a simple summary.
- The heatwave method is simplified: it uses an area average instead of each grid cell, and the "normal" and threshold are fixed over the whole period with no adjustment for the warming trend. In a warming record this makes events more likely in later years.
- In winter, temperatures vary little, so the threshold sits close to normal and modest warmth can count as an event.
- Events are counted in the year they started.
- Gaps of up to 3 days in the area average were filled by interpolation.

## Run it yourself

1. Create a free account at https://marine.copernicus.eu
2. Install the requirements: `pip install -r requirements.txt`
3. Open `irish_sst_marine_heatwaves.ipynb` (Jupyter or Google Colab) and run the cells in order. The download cell has a `TEST_MODE` switch: leave it on to fetch one month as a quick check, then turn it off for the full download (about 420 MB).
4. Do not commit the downloaded `.nc` data file or your Copernicus credentials.

## Repository contents

- `irish_sst_marine_heatwaves.ipynb`: the full analysis
- `figures/`: the figures used above
- `requirements.txt`: Python packages

## References

- Hobday, A. J., et al. (2016). A hierarchical approach to defining marine heatwaves. *Progress in Oceanography*, 141, 227–238.
- E.U. Copernicus Marine Service Information (2024). Reprocessed SST L4, European North West Shelf / Iberia-Biscay-Irish Seas. https://doi.org/10.48670/moi-00153

## About

Self-directed learning project by Chandhiny Ramachandran. Feedback and suggestions are welcome.
