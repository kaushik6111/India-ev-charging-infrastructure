# India EV Charging Infrastructure & Demand Analysis (Power BI)

An end-to-end Business Intelligence project evaluating electric vehicle adoption against public charging infrastructure across Indian states to identify regional supply bottlenecks and prioritize infrastructure investment.

![Executive Overview](images/page1_executive_overview.png)

---

## Business Problem
Rapid EV adoption across India has created uneven strain on public charging networks. Urban planners and infrastructure operators need visibility into:
1. **Where demand is concentrated** by state and vehicle segment (2-Wheelers, 3-Wheelers, 4-Wheelers, Buses).
2. **Which states face critical charger deficits** based on active EV-to-charger ratios.
3. **Where data coverage gaps exist** between registered vehicle sales and crowd-sourced station registries.

---

## Data Sources
* **EV Sales by State in India (Kaggle):** State-wise, year-over-year EV registration volumes segmented by vehicle category (~3.59M+ total EVs).
* **EV Charging Stations in India (OpenChargeMap):** Public charging station locations and connector/charging point counts (1,000 stations / 2,364 charging points).

---

## Data Modeling & ETL (Power Query)
* **Data Cleaning & Standardization:** Trimmed whitespace, standardized data types, and resolved state-level naming inconsistencies (e.g., merging abbreviations and spelling variants like `Gj` → `Gujarat` and `Keraka`/`Keral` → `Kerala`) so regional aggregations reconcile cleanly.
* **Star Schema Architecture:** Built a central `Dim_State` dimension table connected via one-to-many (`1:*`) single-direction relationships to `Fact_EV_Sales` and `Fact_Charging_Stations`, preventing many-to-many ambiguity and enabling seamless cross-filtering.

![Data Model Star Schema](images/data_model_star_schema.png)

---

## Key DAX Measures
```dax
Total EVs = SUM(Fact_EV_Sales[EV_Sales_Quantity])

Total Charging Points = SUM(Fact_Charging_Stations[charging_points])

Total Stations = COUNTROWS(Fact_Charging_Stations)

EVs per Charger = DIVIDE([Total EVs], [Total Charging Points], 0)

Infrastructure Status = 
SWITCH(
    TRUE(),
    [Total EVs] > 10000 && [Total Charging Points] = 0, "Critical: Charging Desert",
    [EVs per Charger] > 1000, "High Priority Deficit",
    [EVs per Charger] > 300, "Moderate Strain",
    "Adequate Supply"
)
