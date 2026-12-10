# Go Birds, No Swerves!

**Team name:** TinyEagles™

## Summary

- \_\_\_\_ \@ carenna
- *To be completed later*

## Repository Structure

| File | Description |
|------------------------------------|------------------------------------|
| `Download_crashes.html` | Main write-up |
| `Download_crashes.qmd` | Source code for the write-up |
| `Crashes_games.csv` | Information for every crash, including outside predictors such as temperature and wind |
| `hexagons_predictors.geojson` | Information for each hexagon, one row per crash from `Crashes_games.csv`, including spatial predictors such as distance to Lincoln Financial Field |

## Data

1.  **Crash data, 2011–2024:** [OpenDataPhilly](https://opendataphilly.org/datasets/crashes/)
    - Crash data dictionary: [PennDOT](https://gis.penndot.pa.gov/gishub/crashZip/Crash_Data_Dictionary_2026.pdf)
2.  **High Injury Network:** [OpenDataPhilly](https://opendataphilly.org/datasets/vision-zero-high-injury-network/)
3.  **Eagles game schedule and weather:** `nflreadr` R package and [nflverse games.csv](https://github.com/nflverse/nfldata/blob/master/data/games.csv)
4.  **Planning districts:** [City of Philadelphia ArcGIS](https://services.arcgis.com/fLeGjb7u4uXqeF9q/arcgis/rest/services/Planning_Districts/FeatureServer/0)
5.  **Liquor licenses:** Michael Fichman, MUSA 6890 City at Night datastore ([PHL_PLCB_geocoded.csv](https://github.com/mafichman/cpln_6890/blob/main/plcb_licenses/2026/PHL_PLCB_geocoded.csv))
6.  **Philadelphia city boundary:** US Census, via the `tigris` R package
7.  **Roads:** US Census, via the `tigris` R package
