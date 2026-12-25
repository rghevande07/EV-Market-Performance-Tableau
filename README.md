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
  1. **KPI Summary Cards (`KPI_Cards`):** Total EV Sales, Estimated Revenue (USD), Average Driving Range (km), and Average Customer Rating.
  2. **Line Chart (`Sales_Trend_Lines`):** Multi-year annual EV sales trend segmented by Market Region.
  3. **Horizontal Bar Chart (`Top_Manufacturers_Bar`):** Manufacturer ranking by annual sales volume and Market Share %.
  4. **Horizontal Bar Chart (`Category_Sales_Bar`):** Vehicle category sales broken down by Price Segment.
  5. **Donut Chart (`Battery_Tech_Donut`):** EV sales distribution across battery technologies (LFP, NMC, NCA, Solid-State, Sodium-Ion).
  6. **Pie Chart (`Drivetrain_Pie`):** Market share breakdown across Drivetrain configurations (AWD, RWD, FWD).
  7. **Heatmap (`Battery_Category_Heatmap`):** Average driving range (km) and customer rating across Battery Type and Vehicle Category.
  8. **Choropleth Map (`Global_Manufacturing_Map`):** Global EV manufacturing output and CO2 savings by country.
  9. **Scatter Plot (`Range_vs_Price_Scatter`):** Average vehicle price vs. driving range segmented by Range Efficiency Tier.

### Stage 4: Dashboard (`EV_Market_Dashboard`)
- **Workbook Saved:** Updated working workbook (`.twb`) inside `02_Tableau_Workbooks/` and published to Tableau Public 2026.3.
- **Responsive Dashboard Design:** Built `EV Market Performance & Insights` combining the top KPI summary strip (`2.32B` Annual Sales, `4.09` Avg. Rating, `324 km` Avg. Range, `$117.02T` Est. Revenue), global dropdown filters (`Manufacturing Country`, `Manufacturer`, `Category`), and 6 core analytical views.
- **Visual Polish & Executive Titles:** Replaced raw worksheet names with clean titles (`Annual Sales by EV Category`, `Top Manufacturers by Market Share`, `Range & Rating by Battery Type`, `EV Sales Trend (2018–2026)`, `Market Share by Battery Type`, `Global EV Manufacturing Footprint`), refined trend line axis scaling, and formatted large currency/unit KPIs.
- **Interactive Filter Actions:** Enabled cross-filtering (`Use as Filter` and `All Using This Data Source`) so selecting any category, manufacturer, battery chemistry, or country updates the entire dashboard dynamically.

### Stage 5: Data Story (`EV_Manufacturing_Story`)
- **4-Scene Narrative Structure:** Built an interactive Tableau Story examining the global EV manufacturing ecosystem:
  1. **Global EV Manufacturing Footprint:** Worldwide distribution of EV production capacity and leading manufacturing countries.
  2. **Regional Manufacturing Density:** Multi-year production trajectory and regional concentration across major automotive markets.
  3. **Emerging EV Production Hubs:** High-growth manufacturing expansion across emerging markets (India, Vietnam, South Korea).
  4. **Supply Chain & Ecosystem Overview:** Full interactive `EV_Market_Dashboard` integration linking battery chemistries (LFP, NMC, Solid-State), manufacturers, and global distribution.

### Stage 6: Performance Testing
- **Amount of Data Rendered:** Verified smooth ingestion and real-time rendering across the unified 300,000-row dataset (200,000 train + 100,000 test records across 38 fields) with sub-second visual updates.
- **Utilization of Filters:** Tested simultaneous multi-filter queries (`Manufacturing Country`, `Manufacturer`, `Category`) configured via `All Using This Data Source` alongside cross-sheet dashboard filter actions.
- **Number of Calculated Fields:** Validated 5 custom Tableau calculated fields (`Market Share %`, `Clean Annual Sales`, `Range Efficiency Tier`, `Price Segment`, `Total Estimated Revenue (USD)`).
- **Number of Visualizations / Graphs:** Verified zero rendering errors across all 9 unique worksheets, 1 responsive interactive dashboard (`EV_Market_Dashboard`), and 1 4-scene Tableau Story (`EV_Manufacturing_Story`).

### Stage 7: Web Integration (`03_Web_Integration_Flask`)
- **Published to Tableau Public:** Uploaded the complete workbook (`EV_Market_Dashboard` and `EV_Manufacturing_Story`) to Tableau Public for live cloud hosting.
- **Flask Web Application:** Built `app.py` and responsive dark-themed UI (`templates/index.html`) embedding both the interactive Dashboard and 4-scene Story via Tableau Public embed endpoints (`?:showVizHome=no&:embed=yes`).

### Stage 8: Project Demonstration & Documentation (`04_Documentation_and_Demo`)
- **Step-by-Step Documentation:** Created comprehensive end-to-end project documentation in `04_Documentation_and_Demo/Project_Documentation.md`.
- **End-to-End Video Walkthrough:** Recorded and uploaded the project demonstration covering data preparation, 9 visualizations, interactive dashboard, 4-scene story, and Flask web integration[cite: 22].
