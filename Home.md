# 🏠 Oxford, NC Economic Development Dashboard (2017–2023)

This interactive dashboard visualizes demographic, housing, and economic change across Census block groups in **Oxford, North Carolina** from 2017 to 2023, using data from the **American Community Survey (ACS)**, the **USDA Food Access Atlas**, and locally informed annotations.

The dashboard highlights areas of potential displacement risk, tracks rent burden, poverty, racial/ethnic change, and housing stress, and provides a year-by-year animated interface for community planning and analysis.

---

## 📊 Key Indicators Tracked

Each block group is scored annually on:

- **Displacement Risk Index** (composite of indicators below)
- Median Household Income  
- Median Gross Rent  
- Rent Burden (% paying ≥30% of income toward rent)  
- Poverty Rate  
- SNAP Participation (% of households receiving SNAP)  
- Renter Share (% of households that rent)  
- Senior Share (% of population 65+)  
- Vacancy Rate (inverted for risk score)  
- Race/Ethnicity (% Black, Latino, White)  

---

## 🧪 Methodological Notes

- Data pulled using [`censusdis`](https://github.com/DSAC-US/censusdis) from ACS 5-Year Estimates (2017–2023)  
- Risk scores are normalized using MinMax scaling across all block groups in **Granville County**  
- Composite index assigns weights to emphasize certain risks (e.g., rent burden ×2)  
- Race/ethnicity changes tracked to identify demographic displacement  
- Dashboard built with **Folium**, using **Leaflet.TimeDimension** to animate change  

➡️ See full [Methodology](Methodology) →

---

## 🔍 Use the Dashboard To:

- Identify neighborhoods at high risk of residential displacement  
- Understand changes in rent pressure, poverty, and affordability over time  
- Inform housing, zoning, and anti-displacement policies  
- Explore localized changes (e.g., Black renters displaced, Latino influx, new construction)  

---

## 📈 Sample Findings

- **Tract 370779703002** saw median income rise from $36K to $104K and Black share fall from 46% to 5% between 2017–2023  
- **Tract 370779704003** saw rising income and rent but flat rent burden, likely due to new apartment construction with out-of-town Black landlords  
- **Tract 370779704001** experienced steady rent increases with stable poverty, but shifting racial composition and rising rent burden  

➡️ See [Change Logs](ChangeLog) →

---

## 📂 Related Pages

- [Methodology](Methodology)  
- [Data Sources](DataSources)  
- [Change Logs](ChangeLog)
- [Retail / Brand Analysis](BrandAnalysis)  
- [Case Studies](CaseStudies)  

---
