📂 Data Sources
This dashboard integrates several public datasets to track economic, demographic, and housing changes in Oxford, NC at the Census block group level from 2017 to 2023.

🏛 U.S. Census Bureau – American Community Survey (ACS)
Source: American Community Survey 5-Year Estimates

Years Used: 2017–2023

Geography: Census Block Groups (Granville County, NC)

Tables Accessed via censusdis:

B25070: Gross Rent as a Percentage of Household Income

B25064: Median Gross Rent

B19013: Median Household Income

B25003: Tenure (Owner vs. Renter)

B11016: Households Receiving SNAP

B01001: Age Distribution (Senior Share)

B25002: Vacancy Status

B03002: Race and Hispanic Origin

🌽 USDA – Food Access Research Atlas
Source: USDA Food Access Research Atlas

Geography: Census Tracts

Year: 2019

Variables Used:

LATracts_half: Low-access at 0.5 miles

LA1and10: Low-access for urban/rural distinction

LAPOP1_10: Total population with limited food access

🗺 Census Bureau – TIGER/Line Shapefiles
Source: TIGER/Line Shapefiles

File Used: tl_2024_37_bg.shp

Purpose: Provides the spatial geometries for Census Block Groups in North Carolina (FIPS = 37)

🧰 Tools & Libraries
censusdis: For downloading ACS data and joining with geometries
GitHub Repo

folium: For interactive mapping with Leaflet
Folium Docs

Leaflet.TimeDimension: Enables year-by-year animation on maps
TimeDimension Plugin

📝 Locally Informed Context
Notes on property ownership patterns, landlord types, construction booms, and local tenant demographics were informed through:

Interviews with local planners and housing advocates

Qualitative analysis of local development patterns

Observation of zoning and permit trends from Oxford and Granville County planning documents