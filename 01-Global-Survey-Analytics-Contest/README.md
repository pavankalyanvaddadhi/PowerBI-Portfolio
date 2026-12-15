# Global Survey & Demographic Insights Dashboard (Halloween Contest 2026)

An interactive Power BI contest report analyzing respondent demographics, life-stage distributions, and fear-category trends across geographies using a structured Star Schema data model.

---

## Data Model Architecture (Star Schema)
- **Fact Table:** `FactFearSelection` (tracking respondent selections and `LifeStage`)
- **Dimension Tables:**
  - `DimCountry` (`Continent`, `Country`)
  - `DimAgeGroup` (`AgeGroup`)
  - `DimGender` (`Gender`)
  - `DimFear` (`Category`, `Fear`)
- **Calculation & Parameter Tables:**
  - `_Measures` (centralized measures including `Total Responses` and `Number of Respondents`)
  - `View By` (Field Parameter enabling dynamic visual slicing across dimensions)

---

## Report Pages & Visual Design
1. **Report Page Landscape:** Executive visual breakdown combining **Column Charts** (`AgeGroup`), **Clustered Bar Charts** (`Country`), **Donut Charts** (`Gender`), and **KPI Cards** (`Total Responses`, top `Country`).
2. **Data Preview:** Interactive exploratory layout featuring **Matrix (Pivot) Tables** and multi-attribute **Slicers** (`AgeGroup`, `Continent/Country`, `Fear Category`, and `View By` Field Parameter).
3. **Report Page Portrait & Read Me:** Alternate portrait layout and project documentation page.

---

## Screenshots
> *Add 1–2 exported dashboard screenshots into the `screenshots/` folder and link them here:*
> `![Executive Dashboard](./screenshots/overview.png)`

---

## Files
- [`Halloween Contest 2026 - Pavan_Kalyan.pbix`](./Halloween%20Contest%202026%20-%20Pavan_Kalyan.pbix)
