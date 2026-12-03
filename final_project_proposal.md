# DS 422 Geocomputation – Final Project Proposal

**Name: Vlad Tomutiu**

**Date: 11/17/2026**

------------------------------------------------------------------------

Fill this out before you start on your analysis. Write your answers under each question. A few sentences is fine for most of them. Be specific, though: "I'll look at land use" is too vague, but "I'll compare sugar land change across Maui from 2001 to 2021" is better.

Download this file and add it to your DS422 Repository, then edit right in the github browser.

------------------------------------------------------------------------

## 1. My research question

What do you want to find out? Phrase it as a question. Mention the place and time period if they are relevant.

**How does access to BART, and to jobs reachable by BART, differ between lower-income and higher-income neighborhoods in the Bay Area and East Bay?**

------------------------------------------------------------------------

## 2. The dataset(s) I will use to approach my research question

List each dataset and where it comes from (agency, website, link). Note the format (shapefile, raster, CSV with coordinates, etc.) and the spatial and temporal coverage if you know it.

-   **American Community Survey (ACS) 5-year estimates: median household income and population.** U.S. Census Bureau, <https://www.census.gov/programs-surveys/acs>, accessed in R with the `tidycensus` package. Table by census tract for San Francisco, Alameda, and San Mateo counties, 2019-2023 estimates.

-   **Census tract boundaries.** U.S. Census Bureau TIGER/Line cartographic boundaries, accessed with `tidycensus`. Polygons for San Francisco, Alameda, and San Mateo counties, 2023.

-   **LEHD Origin-Destination Employment Statistics (LODES), WAC table: jobs by workplace.** U.S. Census Bureau, <https://lehd.ces.census.gov/data/>, accessed with the `lehdr` package. Table of total jobs by tract for California, 2022.

-   **BART schedule data (GTFS).** Bay Area Rapid Transit, <https://www.bart.gov/schedules/developers/gtfs>. A .zip of text tables (stations with coordinates, trips, stop times, calendar) for the whole BART system from August 10, 2026 to January 10, 2027.

------------------------------------------------------------------------

## 3. The specific geocomputation techniques I will use to answer my research question

What methods will you actually run? For example, image segmentation, spatial statistics, time series analysis etc.

-   **Spatial data preparation and joins:** cleaning census tracts, joining income and jobs data to tract polygons, and changing everything to make it in meters.

-   **Distance analysis:** measuring the distance from each tract's center to the nearest BART station.

-   **Network travel times:** turning the BART schedule into a network of stations and finding ride times between stations, finally combining them with wait times at stations as well as walking distance to decide job reachability by BART within 60 minutes.

-   **Statistical comparison:** Creating income quantiles, comparing job access across the income groups.

-   **Cartographic visualization:** an interactive leaflet map of income and BART stations, as well as other maps that show distance from each tract to the nearest BART and jobs reachable by the BART.

## 4. 3-5 peer-reviewed publications or news articles surrounding my research question

Give the link below. Add a sentence or two on why each source is relevant to your project.

1.  **Alam, M. S., & Alam, B. M. (2026). “In(equity) in accessibility to low-wage jobs by public transit in the fifteen largest cities in the United States.” *Cities*, Vol. 176.**\
    [trid.trb.org/View/2706623](https://trid.trb.org/View/2706623)\
    This article gives information on transit job access for census tracts with a cumulative-opportunity method and compares it across household income and other vulnerability factors. It includes San Jose, which is in the bay area and close to the area my research question is in.

2.  **TransitCenter Data for San Francisco and Oakland Area.**\
    <https://dashboard.transitcenter.org/map?date=20250324&period=WEDAM&opportunity=C000&tripOption=c45&autoRatio=false&affordableTrips=all&dots=none&transitLines=false#10.36/37.7713/-122.537>\
    Study that shows that Black, Asian, and other BIPOC residents have less access to jobs and services than white residents, and that the average resident can reach far more jobs by car than by transit within 45 minutes.

3.  **Pereira, R. H. M., Saraiva, M., Herszenhut, D., Braga, C. K. V., & Conway, M. W. (2021). “r5r: Rapid Realistic Routing on Multimodal Transport Networks with R5 in R.” *Findings*.**\
    [doi.org/10.32866/001c.21262](https://doi.org/10.32866/001c.21262) (package intro: [r5r vignette](https://ftp.fau.de/cran/web/packages/r5r/vignettes/r5r.html))\
    Paper that explains the use of the r5r package. It explains how to compute travel-time matrices and accessibility to opportunities from GTFS and OpenStreetMap data.

4.  **Streetsblog California (June 17, 2021). “Report: Here’s where people of color can’t access opportunity without a car.”**\
    [cal.streetsblog.org/2021/06/17/report-heres-where-people-of-color-cant-access-opportunity-without-a-car](https://cal.streetsblog.org/2021/06/17/report-heres-where-people-of-color-cant-access-opportunity-without-a-car)\
    This news article covers the TransitCenter equity findings for the Bay Area and other regions. Has some good visualizations

------------------------------------------------------------------------
