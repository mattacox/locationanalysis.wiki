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

- **Demographics** (income, education, poverty)
- **Workforce access** (LEHD WAC data)
- **Retail accessibility** (existing land use and RUCA codes)
- **Housing indicators** (renter share, cost burden, vacancy)

The model outputs a **probability score** (0–1) per area. A higher score suggests the area matches conditions where that brand typically locates.

Model details:

- Built in Python with `statsmodels`, `pandas`, and `scikit-learn`
- Predicts binary outcome: store presence vs absence
- Visualized using Folium and matched to local ACS data

---

## 🔍 Key Questions Addressed

- Does population growth increase the likelihood of attracting grocery stores?
- Which areas in Oxford are most suitable for major retailers?
- How does suitability interact with **displacement risk** or **affordability stress**?

> ⚠️ A high suitability score does **not guarantee** a store will open. It only shows where conditions are favorable based on patterns from existing brand locations.

---

## 🖥️ Usage Example

To run the model for a specific brand:

'''bash
python scripts/brandteststable.py --brand "grocery" '''

This will output a suitability map and CSV of results by census tract or block group.

📈 Sample Findings
**Areas** with low rent burden and high incomes are hotspots for retail investment but may be less accessible to lower-income residents.

**Tracts** with rising incomes but limited retail access may benefit from incentives or infrastructure improvements.

**Population** alone is not sufficient — income, employment density, and housing stress matter.

🗺️ Visual Output
The model generates an interactive map showing predicted suitability for retail brands alongside indicators of displacement risk and housing affordability.

See the full dashboard at [Home](Home)

📂 Data Sources

- **American Community Survey (ACS) 5-Year Estimates (2017–2023)**
  - Accessed via the `censusdis` Python package.
  - Indicators include: median income, rent, poverty, SNAP share, race/ethnicity, rent burden, vacancy, etc.

- **USDA Food Access Research Atlas**
  - Used for cross-referencing food access constraints.

- **LEHD LODES Origin-Destination data**
  - Commuting patterns and job centrality (future expansion).

- **RUCA Codes**

🔗 Code
The full script is available here:
[brandteststable.py](https://github.com/mattacox/locationanalysis/blob/main/scripts/brandteststable.py)

Return to [Home](Home) | See [Methodology](Methodology)   | View [Change Logs](ChangeLog)