# Thermal Footprint of the Jebel Ali Power and Desalination Complex (Dubai)

## Project Description
The Jebel Ali Power and Desalination Complex discharges heated water into the Arabian Gulf. Because the Gulf is semi-enclosed and exchanges water slowly with the open ocean, this heated water may not disperse quickly, which could create a detectable local warm-water area (thermal plume). This project uses high-resolution satellite imagery (Landsat 8/9) to test whether such a plume can be detected, and to measure its size, shape and seasonal changes between 2022 and 2025, within a 15 km coastal radius of the complex.

## Research Questions
1. What is the spatial extent (km²) of the thermal plume exceeding the ambient baseline by more than 2°C, and how sensitive is this measurement to threshold variations?
2. How do the spatial footprint and magnitude of the thermal anomaly change seasonally (summer vs. winter)?
3. Is the Sea Surface Temperature (SST) difference between the discharge zone and matched control zones statistically significant when adjusting for wind?

**Current stage:** this stage focuses on the wind data, which will be used to test whether wind direction affects the direction in which the thermal plume spreads.

---

## 1. Data Sources

| Dataset | Description | Source | Status |
|---|---|---|---|
| Hourly wind observations | Wind direction and speed at Al Maktoum International Airport (OMDW), 2022–2025 | [Iowa Environmental Mesonet (IEM) – ASOS/METAR archive](https://mesonet.agron.iastate.edu/request/download.phtml?network=AE__ASOS) | ✅ In use |
| Landsat 8/9 thermal bands | Sea surface temperature (30 m), quality flags and dates, 2022–2025 | USGS | To be added |

### Wind data
- **Station choice:** OMDW is the closest weather station to the Jebel Ali complex (about 20 km). Dubai International (OMDB, about 32 km) is also in the raw file but is not used.
- **Main units:** wind direction in degrees (where the wind comes from), wind speed and u/v components in m/s (converted from knots), time in UTC.
- Descriptions of the **raw** columns (as downloaded) are in [`raw_data/README.md`](raw_data/README.md), and of the **clean** columns in [`clean_data/README.md`](clean_data/README.md).

### Issues discovered in the data
- **Change in reporting frequency:** hourly reports in 2022–2023, every 30 minutes from 2024.
- **One unrealistic outlier:** a wind speed of 77.75 knots caused by a corrupted report.
- **Missing values:** a few readings with no wind speed.
- **Variable winds:** readings with a speed but no direction (mostly very light winds).
- **Calm winds recorded as 0°:** misleading, since 0° means north.
- **Gust column almost always empty.**
- **Station location:** inland, about 20 km from the complex.

### How the datasets will be combined
Each Landsat scene will be matched with the wind data by **date and hour**. Landsat 8/9 pass over Dubai at about 06:30–07:00 UTC; the exact time of each scene will be checked from its metadata. Because water responds slowly to wind, the wind will also be averaged over the hours before each scene, using the u/v components (wind direction is circular and cannot be averaged directly).

---

## 2. Data Cleaning & Preprocessing
Script: `scripts/01_data_cleaning.ipynb`

| Step | What was done | Why |
|---|---|---|
| Keep one station | Kept OMDW only | Closest station to the complex |
| Remove wrong values | Removed missing speeds, speeds above 40 knots, and directions outside 0–360° | Removes the corrupted outlier; the direction check is a safeguard |
| Standardize time | Kept only readings at minute 00 (one per hour) | Gives every year the same time resolution. Only 30 hours (<0.1%) were lost |
| Calm and variable winds | Flagged both; set the direction of calm winds to NA | Calm winds have no direction; variable winds are kept for speed but excluded from direction analysis |
| Convert units | Wind speed from knots to m/s (1 knot = 0.514444 m/s) | m/s is the standard scientific unit |
| Seasons | Summer = May–October, Winter = November–April | The UAE has two main seasons; needed for Research Question 2 |
| Landsat time | Flagged readings at 06:00 and 07:00 UTC | The closest hourly readings to the Landsat overpass |
| u/v components | Computed east–west (u) and north–south (v) components. Calm winds: u = v = 0; variable winds: NA | Needed to average wind direction correctly later |
| Remove columns | Removed `gust`, `metar` and `sknt` | Almost empty, raw text, or replaced by `wind_speed_ms` |

**Output:** `clean_data/cleaned_wind_omdw_2022_2025.csv` (34,920 hourly readings, 12 columns)

---

## 3. Exploratory Data Analysis
Script: `scripts/02_explore_wind_data.ipynb`

**Wind rose at Landsat overpass time, by season** → [`results/wind_rose_landsat_time_season.png`](results/wind_rose_landsat_time_season.png)

![Wind rose at Landsat overpass time by season](results/wind_rose_landsat_time_season.png)

**What it shows:**
- **Summer:** winds come mostly from the **south** and are concentrated in one direction.
- **Winter:** winds still come mostly from the south, but are more spread out, with some winds from the **west and north-west**.
- **Wind speed** is similar in both seasons (mean ≈ 4.0 m/s).
- The "calm" percentage shown by the plot (13.1% in summer, 12% in winter) is mostly **variable** winds, since the plotting function counts any reading without a direction as calm.

**Expectation (to be tested):** in summer, southerly winds may push the plume **north, away from the coast**. In winter, westerly and north-westerly winds may push it **east or south-east, toward or along the coast**. This will be tested with the Landsat images.

---

## 4. How to Reproduce This Analysis

**Requirements:** Google Colab with the **R** runtime, and these R packages: `readr`, `dplyr`, `tidyr`, `lubridate`, `ggplot2`, `openair` (`openair` must be installed in each new Colab session).

**Steps:**
1. Copy this repository to Google Drive at `MyDrive/jebel_ali_thermal_plume` (or change the path in `setwd()` at the top of each script).
2. Open each notebook in Colab and set the runtime to **R** (Runtime → Change runtime type).
3. Mount Google Drive from the **Files** panel (Mount Drive icon). This must be done in every new session.
4. Run the notebooks **in this order**:
   1. `scripts/01_data_cleaning.ipynb` → reads `raw_data/`, writes `clean_data/`
   2. `scripts/02_explore_wind_data.ipynb` → reads `clean_data/`, writes `results/`

**To download the raw data again:** go to the IEM link above, select station OMDW (and OMDB), variables `drct`, `sknt`, `gust` and raw METAR, dates 2022-01-01 to 2026-01-01, time zone **UTC**, CSV format, and missing values as empty.

---

## Repository Structure
```
jebel_ali_thermal_plume/
├── raw_data/      # Original data exactly as downloaded (never edited)
├── clean_data/    # Cleaned data produced by 01_data_cleaning
├── scripts/       # Notebooks, numbered in the order they run
├── results/       # Figures and outputs
└── README.md      # Project overview (this file)
```

## Next Steps
1. Download and process Landsat 8/9 thermal images (2022–2025) to get sea surface temperature.
2. Identify the plume (pixels more than 2°C above the ambient baseline), and measure its area and the direction of its center from the discharge point.
3. Average the wind (u/v) over the hours before each scene and compare the wind direction with the plume direction.

## Limitations
- The wind station is about 20 km from the complex and inland, so winds over the sea may differ.
- Tides and currents also move the plume, but they are not included in this project, so part of the plume's movement will not be explained by wind.
- Seasons are defined by fixed months, although season boundaries can shift between years (e.g. a late winter).
- Salinity and ecological impacts are outside the scope of this project, since they require field measurements.
