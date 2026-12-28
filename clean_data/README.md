# Clean Data

This folder contains the cleaned data produced by `scripts/01_data_cleaning.ipynb`. Do not edit these files by hand; re-run the script instead.

## cleaned_wind_omdw_2022_2025.csv

Hourly wind observations from Al Maktoum International Airport (OMDW), 2022–2025, one reading per hour (34,920 rows, 12 columns). All times are in UTC.

| Column | Description | Unit / values |
|---|---|---|
| `station` | Station code (ICAO) | OMDW |
| `valid` | Observation time | UTC (date-time) |
| `lon`, `lat` | Station location | decimal degrees |
| `drct` | Wind direction (where the wind comes **from**). NA for calm and variable winds | degrees (0–360) |
| `is_calm` | Calm wind (speed = 0) | TRUE / FALSE |
| `is_variable` | Wind with a speed but no fixed direction | TRUE / FALSE |
| `wind_speed_ms` | Wind speed (converted from knots) | m/s |
| `season` | Summer (May–October) or Winter (November–April) | Summer / Winter |
| `Landsat_time` | Reading at Landsat overpass time (06:00 or 07:00 UTC) | TRUE / FALSE |
| `u` | East–west wind component (positive = blowing toward the east). 0 for calm, NA for variable winds | m/s |
| `v` | North–south wind component (positive = blowing toward the north). 0 for calm, NA for variable winds | m/s |
