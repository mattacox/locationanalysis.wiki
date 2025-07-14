# 🛍️ Retail / Brand Location Analysis

This page summarizes the brand suitability modeling used to evaluate whether population growth in Oxford, NC supports new grocery, retail, or service-oriented businesses. This complements the displacement risk dashboard by linking demographic and housing change to economic development potential.

---

## 🧭 Purpose

The City of Oxford is considering **non-contiguous annexation** to grow its tax base and reach a population of 10,000 — a perceived key threshold for attracting major retail chains, eateries, and grocery stores. This analysis evaluates:

- Whether new rooftops (population) correspond with **retail potential**
- Whether amenities like grocery stores are likely to follow population growth
- How retail access interacts with **affordable housing and displacement pressures**

---

## 🧪 Methodology

We use a logistic regression model trained on census tract or block group data to predict the **suitability of an area for new store placement**, based on:

- **Demographics** (income, education, etc.)
- **Workforce access** (LEHD WAC data)
- **Retail accessibility** (existing land use and RUCA codes)
- **Housing indicators** (renter share, cost burden, vacancy)

Suitability is defined based on current store locations of known brands, then generalized to Oxford-area geographies.

Model details:

- Built in Python with `statsmodels`, `pandas`, and `scikit-learn`
- Predicts binary outcome: store presence vs absence
- Visualized using Folium and matched to local data

---

## 🔍 Key Questions Addressed

- Does population growth increase the likelihood of attracting grocery stores?
- Which areas in Oxford are most suitable for major retailers?
- How does suitability interact with **displacement risk** or **affordability stress**?

---

## 📈 Sample Findings

- Some areas with **low rent burden and high incomes** are model-predicted hotspots for retail investment, but may be **inaccessible to lower-income households**.
- Tracts with rising incomes but **low existing retail access** could benefit from targeted incentives.
- Population alone is not always sufficient — **income level, commuting patterns**, and housing tenure matter significantly in brand suitability.

---

## 📂 Data Sources

- [American Community Survey (ACS)](https://data.census.gov/)
- [LEHD Origin-Destination Employment Statistics (LODES)](https://lehd.ces.census.gov/data/)
- [USDA Food Access Atlas](https://www.ers.usda.gov/data-products/food-access-research-atlas/)
- [RUCA Codes](https://www.ers.usda.gov/data-products/rural-urban-commuting-area-codes/)
- Local Oxford planning data (zoning, permits, tax parcels)

---

## 📌 Next Steps

- Expand to include more brands (e.g., pharmacies, fast casual chains)
- Calibrate with local permit data and planned development
- Integrate with displacement dashboard to assess tradeoffs between **retail growth and housing stability**

## 🔗 Code

The full script is available here:
[run_brand_analysis.py](https://github.com/mattacox/locationanalysis/blob/main/scripts/run_brand_analysis.py)

Return to [Home](Home) | See [Methodology](Methodology) | View [Change Logs](ChangeLog)