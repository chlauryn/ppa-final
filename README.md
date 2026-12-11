# Go Birds, No Swerves!

**Team TinyEagles™** - Lauryn Chan, Carenna Thompson, Cindy Trac

**Link to .qmd writeup:** <https://chlauryn.github.io/ppa-final/download_crashes.html>

**Link to repo:** <https://github.com/chlauryn/ppa-final>

## Executive Summary

**This tool was developed to aid traffic officers, police units, and ambulances in efficiently addressing parts of Philadelphia that need them most on Eagles game days.** Currently, game day traffic help is directed around Lincoln Financial Field and the stadium district. 

While the number of crashes on Eagles Sundays is slightly lower than any other Sunday, what changes is where the crashes occur. On game days, a larger share of crashes take place mostly in Northeast and one part Southwest Philadelphia near the stadium. This suggests that the risk of crashes on game days primarily comes from people driving to and from bars, watch parties at friends and families’ homes, not from fans going to and from the stadium. 

**The tool divides the city into small areas (hexagons) about half a mile across and estimates how many crashes to expect in each one on game day.** The tool will use information the city can put in, the time of day, the weather forecast, the distance from the stadium, how many liquor licenses there are in the area, and proximity to the High Injury Network. The tool was tested using historical crash data from game days from 2011 to 2024. 

**Neighborhoods in the Northeast may benefit the most**, since the current stadium focused traffic plan (\$30 million project to improve ramps and signage in South Philadelphia near the stadium) does not address North Philadelphia. This tool is a cheap and easy way to ensure all parts of Philadelphia are being served based on need. 

**The main concern is that neighborhoods with more bars could see more police attention.** To prevent issues that may occur with heavily policed areas, implementing speed traps, street safety measures, and sobriety checkpoints could ensure people who are driving safely are not inconvenienced as much. 

**The biggest limitation in the tool is the data behind it.** Public city crash records do not always list all the information this tool needs, like time of day or exact date, requiring the team to filter out data without that information. However, in collaboration with Pennsylvania Department of Transportation and local police units more accurate unreleased data could be used in the tool.  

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

## Who Gains the Most?

The people who gain most from this tool live in neighborhoods that current investment in traffic and safety during Eagles game days do not reach. Our analysis shows that on Eagles Sundays, crashes do not pile up around the stadium, they shift toward Northeast Philadelphia where fans drive to and from bars, watch parties and friends' homes. This model would indicate where the city could send more traffic crews, better signal timing, and closer ambulances on game days. 

The City of Philadelphia gains because it can save money by putting limited staff where they are most needed. The biggest risk falls on neighborhoods with many bars, which the tool flags as higher risk and which could draw more police attention. That is why we recommend using the tool to plan signals, street safety measures, ambulance placement and sobriety checkpoints, not to stop individual drivers.

When the tool is wrong, the cost falls hardest on places the data undercounts. State records leave out minor crashes with no injury or tow truck, so blocks where fender-benders are common may look safer than they are. About half of game-day crashes had no recorded time, so the tool can misjudge whether an area's danger comes before, during or after the game, and crews could arrive at the wrong hour. It also learned from the same areas it predicts, so it is least reliable where traffic has recently changed. To catch these errors early, PennDOT should retrain the tool every season on its full crash records with exact dates and times. The City should also check each year whether the tool misses more often in some neighborhoods than in others.

## Limitations

**Traffic Data** - PennDOT does not disclose specific dates of crashes in their public car crashes dataset. Many crashes also did not include the specific time of day of the crash. This forced us to filter out data that was missing this information. Because no specific dates were included in the data set, we also were limited in which game day data we could use. We had to be sure that a crash fell on an actual game day.

**Weather Data** - We were able to source weather data from the NFL data set. However, weather information was not provided for the rest of the crashed. Since we didn't have specific dates of crashes, we could not cross reference the crashes with other datasets that had weather condition. We used mean_temp and wind to stand in for weather.

## Statement of Contribution

All team members meaningfully contributed to the idea and execution of this project.

| Team Member | Contributions |
|-------------|---------------|
| Lauryn      |               |
| Carenna     |               |
| Cindy       |               |
