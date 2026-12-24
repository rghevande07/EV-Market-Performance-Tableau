# EV-Market-Performance-Tableau

Data Analytics with Tableau capstone project analyzing Electric Vehicle Market Performance & Insights (SmartBridge Experiential Learning Program).

---

## Project Progress & Stage Log

### Stage 1: Data Collection & Extraction
- **Datasets:** `ev_market_train.csv` (200,000 rows) and `ev_market_test.csv` (100,000 rows) across 37 EV market attributes.
- **Data Integration:** Unified both splits inside Tableau Public 2026.3 into a single 300,000-row master data source.

### Stage 2: Data Preparation
- **Geographic Mapping:** Assigned `Country/Region` geographic role to `Manufacturing Country`.
- **Schema & Type Standardization:** Reclassified discrete attributes (`Model Year`, `Safety Rating Stars`, `Autonomous Level`, `Num Motors`, `Num Seats`, `Num Charging Ports`, `Warranty Years`) as Dimensions and hid the auto-generated `Table Name` field.
- **Currency Formatting:** Configured `Price Usd` and `Insurance Cost Usd Yearly` as standard USD currency.
- **Calculated Fields Created:**
  1. `Market Share %` — `SUM([Annual Sales Units]) / TOTAL(SUM([Annual Sales Units]))`
  2. `Clean Annual Sales` — `ZN([Annual Sales Units])`
  3. `Range Efficiency Tier` — Categorizes vehicles into Long Range (500+ km), Standard Range (300–499 km), and Short Range (<300 km)
  4. `Price Segment` — Categorizes vehicles into Luxury ($80k+), Mid-Range ($40k–$79k), and Budget (<$40k)
  5. `Total Estimated Revenue (USD)` — `SUM([Clean Annual Sales] * [Price Usd])`

### Stage 3: Data Visualizations
- Built **9 unique visualizations** in Tableau Public 2026.3 addressing stakeholder requirements (Emily Johnson, David Chen, and Dr. Sarah Williams):
  1. **KPI Summary Cards:** Total EV Sales, Estimated Revenue (USD), Average Driving Range (km), and Average Customer Rating.
  2. **Line Chart (`Sales_Trend_Line`):** Multi-year annual EV sales trend segmented by Market Region.
  3. **Horizontal Bar Chart (`Top_Manufacturers_Bar`):** Manufacturer ranking by annual sales volume and Market Share %.
  4. **Horizontal Bar Chart (`Category_Sales_Bar`):** Vehicle category sales broken down by Price Segment.
  5. **Donut Chart (`Battery_Tech_Donut`):** EV sales distribution across battery technologies (LFP, NMC, NCA, Solid-State, Sodium-Ion).
  6. **Pie Chart (`Drivetrain_Pie`):** Market share breakdown across Drivetrain configurations (AWD, RWD, FWD).
  7. **Heatmap (`Battery_Category_Heatmap`):** Average driving range (km) and customer rating across Battery Type and Vehicle Category.
  8. **Choropleth Map (`Global_Manufacturing_Map`):** Global EV manufacturing output and CO2 savings by country.
  9. **Scatter Plot (`Range_vs_Price_Scatter`):** Average vehicle price vs. driving range segmented by Range Efficiency Tier.

### Stage 4: Dashboard (`EV_Market_Dashboard`)
- **Workbook Saved:** Updated packaged/working workbook inside `02_Tableau_Workbooks/` and published to Tableau Public 2026.3.
- **Responsive Dashboard Design:** Built `EV Market Performance & Insights` combining the top KPI summary strip (`2.32B` Annual Sales, `4.09` Avg. Rating, `324 km` Avg. Range, `$117.02T` Est. Revenue), global dropdown filters (`Manufacturing Country`, `Manufacturer`, `Category`), and 6 core analytical views.
- **Visual Polish & Executive Titles:** Replaced raw worksheet names with clean titles (`Annual Sales by EV Category`, `Top Manufacturers by Market Share`, `Range & Rating by Battery Type`, `EV Sales Trend (2018–2026)`, `Market Share by Battery Type`, `Global EV Manufacturing Footprint`), refined trend line axis scaling, and formatted large currency/unit KPIs.
- **Interactive Filter Actions:** Enabled cross-filtering (`Use as Filter` and `All Using This Data Source`) so selecting any category, manufacturer, battery chemistry, or country updates the entire dashboard dynamically.

### Stage 4: Dashboard (`EV_Market_Dashboard`)
- **Workbook Saved:** Updated packaged/working workbook inside `02_Tableau_Workbooks/` and published to Tableau Public 2026.3.
- **Responsive Dashboard Design:** Built `EV Market Performance & Insights` combining the top KPI summary strip (`2.32B` Annual Sales, `4.09` Avg. Rating, `324 km` Avg. Range, `$117.02T` Est. Revenue), global dropdown filters (`Manufacturing Country`, `Manufacturer`, `Category`), and 6 core analytical views.
- **Visual Polish & Executive Titles:** Replaced raw worksheet names with clean titles (`Annual Sales by EV Category`, `Top Manufacturers by Market Share`, `Range & Rating by Battery Type`, `EV Sales Trend (2018–2026)`, `Market Share by Battery Type`, `Global EV Manufacturing Footprint`), refined trend line axis scaling, and formatted large currency/unit KPIs.
- **Interactive Filter Actions:** Enabled cross-filtering (`Use as Filter` and `All Using This Data Source`) so selecting any category, manufacturer, battery chemistry, or country updates the entire dashboard dynamically.

### Stage 4: Dashboard (`EV_Market_Dashboard`)
- **Workbook Saved:** Updated packaged/working workbook inside `02_Tableau_Workbooks/` and published to Tableau Public 2026.3.
- **Responsive Dashboard Design:** Built `EV Market Performance & Insights` combining the top KPI summary strip (`2.32B` Annual Sales, `4.09` Avg. Rating, `324 km` Avg. Range, `$117.02T` Est. Revenue), global dropdown filters (`Manufacturing Country`, `Manufacturer`, `Category`), and 6 core analytical views.
- **Visual Polish & Executive Titles:** Replaced raw worksheet names with clean titles (`Annual Sales by EV Category`, `Top Manufacturers by Market Share`, `Range & Rating by Battery Type`, `EV Sales Trend (2018–2026)`, `Market Share by Battery Type`, `Global EV Manufacturing Footprint`), refined trend line axis scaling, and formatted large currency/unit KPIs.
- **Interactive Filter Actions:** Enabled cross-filtering (`Use as Filter` and `All Using This Data Source`) so selecting any category, manufacturer, battery chemistry, or country updates the entire dashboard dynamically.

### Stage 4: Dashboard (`EV_Market_Dashboard`)
- **Workbook Saved:** Updated packaged/working workbook inside `02_Tableau_Workbooks/` and published to Tableau Public 2026.3.
- **Responsive Dashboard Design:** Built `EV Market Performance & Insights` combining the top KPI summary strip (`2.32B` Annual Sales, `4.09` Avg. Rating, `324 km` Avg. Range, `$117.02T` Est. Revenue), global dropdown filters (`Manufacturing Country`, `Manufacturer`, `Category`), and 6 core analytical views.
- **Visual Polish & Executive Titles:** Replaced raw worksheet names with clean titles (`Annual Sales by EV Category`, `Top Manufacturers by Market Share`, `Range & Rating by Battery Type`, `EV Sales Trend (2018–2026)`, `Market Share by Battery Type`, `Global EV Manufacturing Footprint`), refined trend line axis scaling, and formatted large currency/unit KPIs.
- **Interactive Filter Actions:** Enabled cross-filtering (`Use as Filter` and `All Using This Data Source`) so selecting any category, manufacturer, battery chemistry, or country updates the entire dashboard dynamically.

### Stage 4: Dashboard (`EV_Market_Dashboard`)
- **Workbook Saved:** Updated packaged/working workbook inside `02_Tableau_Workbooks/` and published to Tableau Public 2026.3.
- **Responsive Dashboard Design:** Built `EV Market Performance & Insights` combining the top KPI summary strip (`2.32B` Annual Sales, `4.09` Avg. Rating, `324 km` Avg. Range, `$117.02T` Est. Revenue), global dropdown filters (`Manufacturing Country`, `Manufacturer`, `Category`), and 6 core analytical views.
- **Visual Polish & Executive Titles:** Replaced raw worksheet names with clean titles (`Annual Sales by EV Category`, `Top Manufacturers by Market Share`, `Range & Rating by Battery Type`, `EV Sales Trend (2018–2026)`, `Market Share by Battery Type`, `Global EV Manufacturing Footprint`), refined trend line axis scaling, and formatted large currency/unit KPIs.
- **Interactive Filter Actions:** Enabled cross-filtering (`Use as Filter` and `All Using This Data Source`) so selecting any category, manufacturer, battery chemistry, or country updates the entire dashboard dynamically.
