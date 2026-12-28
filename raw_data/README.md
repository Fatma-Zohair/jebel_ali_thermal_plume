# Raw Data

This folder contains the original data exactly as downloaded. It is never edited; all cleaning is done in `scripts/01_data_cleaning.ipynb`.

## wind_omdw_omdb_2022_2025_raw.csv

- **Source:** [Iowa Environmental Mesonet (IEM) – ASOS/METAR archive](https://mesonet.agron.iastate.edu/request/download.phtml?network=AE__ASOS)
- **Stations:** OMDW (Al Maktoum International) and OMDB (Dubai International). Only OMDW is used in the analysis.
- **Period:** 2022-01-01 to 2025-12-31
- **Time zone:** UTC

| Column | Description | Unit |
|---|---|---|
| station | Station code (ICAO) | – |
| valid | Observation time | UTC |
| lon, lat | Station location | decimal degrees |
| drct | Wind direction (where the wind comes FROM) | degrees (0–360) |
| sknt | Wind speed | knots |
| gust | Wind gust | knots |
| metar | Original METAR weather report | text |
