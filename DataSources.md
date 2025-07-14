# 📂 Data Sources

This dashboard integrates several public datasets to track economic, demographic, and housing changes in Oxford, NC at the Census block group level from 2017 to 2023.

---

## 🏛 U.S. Census Bureau – American Community Survey (ACS)

**Source:** [American Community Survey 5-Year Estimates](https://www.census.gov/programs-surveys/acs)

- **Years Used:** 2017–2023  
- **Geography:** Census Block Groups (Granville County, NC)  
- **Tables Accessed via [`censusdis`](https://github.com/DSAC-US/censusdis):**
  - **B25070:** Gross Rent as a Percentage of Household Income
  - **B25064:** Median Gross Rent
  - **B19013:** Median Household Income
  - **B25003:** Tenure (Owner vs. Renter)
  - **B11016:** Households Receiving SNAP
  - **B01001:** Age Distribution (Senior Share)
  - **B25002:** Vacancy Status
  - **B03002:** Race and Hispanic Origin

> Learn how these tables were processed in the [Methodology](Methodology) page.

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
- **Purpose:** Provides spatial geometries for Census Block Groups in North Carolina (FIPS = 37)

---

## 🧰 Tools & Libraries

- **`censusdis`:** For downloading ACS data and joining with geometries  
  [GitHub Repo](https://github.com/DSAC-US/censusdis)
- **`folium`:** For interactive mapping with Leaflet  
  [Folium Docs](https://python-visualization.github.io/folium/)
- **`Leaflet.TimeDimension`:** Enables animated time-series maps  
  [TimeDimension Plugin](https://github.com/socib/Leaflet.TimeDimension)

> Dashboard implementation details are described in [Methodology](Methodology).  
> See also: [Change Logs](Change%20Log)

---

## 📝 Locally Informed Context

Additional insights were gathered through:

- Interviews with local planners and housing advocates
- Review of local development and construction trends
- Observations on ownership patterns, zoning, and permits in Oxford

These inputs help interpret data shifts and inform [Case Studies](Case%20Studies) on displacement, affordability, and demographic change.

---
