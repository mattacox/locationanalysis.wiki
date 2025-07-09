# 📂 Data Sources

This dashboard integrates several public datasets to track economic, demographic, and housing changes in Oxford, NC at the Census block group level from 2017 to 2023.

---

## 🏛 U.S. Census Bureau – American Community Survey (ACS)

**Source:** [American Community Survey 5-Year Estimates](https://www.census.gov/programs-surveys/acs)

- **Years Used:** 2017–2023  
- **Geography:** Census Block Groups (Granville County, NC)  
- **Tables Accessed via `censusdis`:**
  - **B25070:** Gross Rent as a Percentage of Household Income
  - **B25064:** Median Gross Rent
  - **B19013:** Median Household Income
  - **B25003:** Tenure (Owner vs. Renter)
  - **B11016:** Households Receiving SNAP
  - **B01001:** Age Distribution (Senior Share)
  - **B25002:** Vacancy Status
  - **B03002:** Race and Hispanic Origin

---

## 🌽 USDA – Food Access Research Atlas

**Source:** [USDA Food Access Research Atlas](https://www.ers.usda.gov/data-products/food-access-research-atlas/)

- **Geography:** Census Tracts  
- **Year:** 2019  
- **Variables Used:**
  - **LATracts_half:** Low-access at 0.5 miles
  - **LA1and10:** Low-access for urban/rural distinction
  - **LAPOP1_10:** Total population with limited food access

---

## 🗺 U.S. Census Bureau – TIGER/Line Shapefiles

**Source:** [TIGER/Line Shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html)

- **File Used:** `tl_2024_37_bg.shp`  
- **Purpose:** Provides the spatial geometries for Census Block Groups in North Carolina (FIPS = 37)

---

## 🧰 Tools & Libraries

- **`censusdis`:** For downloading ACS data and joining with geometries  
  [GitHub Repo](https://github.com/DSAC-US/censusdis)
- **`folium`:** For interactive mapping with Leaflet  
  [Folium Docs](https://python-visualization.github.io/folium/)
- **`Leaflet.TimeDimension`:** Enables year-by-year animation on maps  
  [TimeDimension Plugin](https://github.com/socib/Leaflet.TimeDimension)

---

## 📝 Locally Informed Context

- Additional insights were gathered through:
  - Interviews with local planners and housing advocates
  - Qualitative review of development and construction trends
  - Analysis of ownership patterns, zoning, and permitting data in Oxford and Granville County

These inputs contextualize quantitative change and guide interpretation of displacement risks and affordability shifts in historically Black neighborhoods and areas of rapid development.

---
