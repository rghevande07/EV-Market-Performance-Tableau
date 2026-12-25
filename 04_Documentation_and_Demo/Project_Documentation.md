# Project Documentation: Electric Vehicle Market Performance & Insights

**Program:** SmartBridge Experiential Learning Program — Data Analytics with Tableau  
**Author:** Rohan Ghevande  
**Tools & Technologies:** Tableau Public 2026.3, Python 3, Flask, HTML5, CSS3, Git & GitHub  

---

## 1. Problem Understanding & Objectives
The global electric vehicle (EV) industry is expanding rapidly across passenger, commercial, and two-wheeler segments. Organizations require unified business intelligence to evaluate vehicle sales, battery chemistry adoption, driving range efficiency, customer satisfaction, and geographic manufacturing concentration.

### Stakeholder Personas Addressed
1. **Emily Johnson (EV Market Strategy Director):** Evaluates top-selling vehicle categories, leading manufacturers, price segments, and customer satisfaction across regions[cite: 22].
2. **David Chen (Automotive Business Intelligence Manager):** Monitors manufacturer market share, competitive positioning, battery technology dominance, and country-level production trends[cite: 22].
3. **Dr. Sarah Williams (Sustainable Mobility Research Analyst):** Analyzes driving range improvements, battery chemistry performance, CO2 savings, and global manufacturing distribution[cite: 22].

---

## 2. System & Technical Architecture
- **Data Layer:** Unified CSV datasets (`ev_market_train.csv` and `ev_market_test.csv`) structured into a 300,000-row master dataset[cite: 22].
- **Analytics & BI Layer:** Tableau Public 2026.3 for data preparation, calculated fields, 9 analytical worksheets, 1 responsive dashboard, and 1 multi-scene story[cite: 22].
- **Cloud Hosting Layer:** Tableau Public cloud server hosting interactive views[cite: 22].
- **Web Application Layer:** Python Flask backend (`app.py`) serving a responsive HTML5/CSS3 frontend (`templates/index.html`) embedding both the Dashboard and Story[cite: 22].

---

## 3. Step-by-Step Development Procedure

### Step 1: Data Collection & Extraction
- Collected `ev_market_train.csv` (200,000 records) and `ev_market_test.csv` (100,000 records), each containing 37 attributes covering vehicle specs, battery metrics, pricing, annual sales, ratings, and sustainability indicators.
- Performed a **Union** inside Tableau Public's Data Source canvas to merge both splits into **300,000 records** and **38 fields** (including Tableau's auto-generated `Table Name` field).

### Step 2: Data Preparation & Feature Engineering
- **Geographic Mapping:** Assigned the `Country/Region` geographic role to `Manufacturing Country` for spatial mapping.
- **Dimension & Measure Reclassification:** Converted discrete numerical fields (`Model Year`, `Safety Rating Stars`, `Autonomous Level`, `Num Motors`, `Num Seats`, `Num Charging Ports`, `Warranty Years`) into Dimensions and hid `Table Name`.
- **Number & Currency Formatting:** Configured `Price Usd` and `Insurance Cost Usd Yearly` as USD currency.
- **Calculated Fields Created (5):**
  1. `Market Share %`: `SUM([Annual Sales Units]) / TOTAL(SUM([Annual Sales Units]))`
  2. `Clean Annual Sales`: `ZN([Annual Sales Units])`
  3. `Range Efficiency Tier`: Classifies vehicles into *Long Range (500+ km)*, *Standard Range (300–499 km)*, and *Short Range (<300 km)*.
  4. `Price Segment`: Classifies vehicles into *Luxury ($80k+)*, *Mid-Range ($40k–$79k)*, and *Budget (<$40k)*.
  5. `Total Estimated Revenue (USD)`: `SUM([Clean Annual Sales] * [Price Usd])`

### Step 3: Data Visualizations (9 Unique Worksheets)
1. **KPI Summary Cards (`KPI_Cards`):** Displays cumulative Annual Sales (`2.32B`), Average Customer Rating (`4.09/5`), Average Driving Range (`324 km`), and Total Estimated Revenue (`$117.02T`).
2. **Line Chart (`Sales_Trend_Lines`):** Tracks annual EV sales growth across model years (2018–2026) segmented by Market Region.
3. **Horizontal Bar Chart (`Top_Manufacturers_Bar`):** Ranks leading EV manufacturers by annual sales volume and Market Share %.
4. **Horizontal Bar Chart (`Category_Sales_Bar`):** Compares EV sales volume across vehicle categories segmented by Price Segment.
5. **Donut Chart (`Battery_Tech_Donut`):** Visualizes market share across battery technologies (*NMC, LFP, NCA, Solid-State, Sodium-Ion*).
6. **Pie Chart (`Drivetrain_Pie`):** Shows vehicle distribution across drivetrain types (*AWD, RWD, FWD*).
7. **Heatmap (`Battery_Category_Heatmap`):** Cross-tabulates Battery Type vs. Vehicle Category colored by average driving range and customer rating.
8. **Choropleth Map (`Global_Manufacturing_Map`):** Maps global manufacturing output and CO2 savings by country.
9. **Scatter Plot (`Range_vs_Price_Scatter`):** Evaluates vehicle price vs. driving range across Range Efficiency Tiers.

### Step 4: Responsive Interactive Dashboard (`EV_Market_Dashboard`)
- Combined the KPI summary strip, global dropdown slicers (`Manufacturing Country`, `Manufacturer`, `Category`), and 6 analytical charts into a responsive executive dashboard.
- Configured **All Using This Data Source** filter scope and cross-sheet **Filter Actions** (`Use as Filter`) for real-time interactive exploration.

### Step 5: Data Story (`EV_Manufacturing_Story`)
- Structured a **4-scene narrative** examining the global EV manufacturing ecosystem:
  - **Scene 1 — Global EV Manufacturing Footprint:** Worldwide production distribution across leading countries.
  - **Scene 2 — Regional Manufacturing Density:** Multi-year production growth across key automotive regions.
  - **Scene 3 — Emerging EV Production Hubs:** High-growth expansion in emerging manufacturing nations (India, Vietnam, South Korea).
  - **Scene 4 — Supply Chain & Ecosystem Overview:** Full interactive dashboard integration connecting battery chemistries, manufacturers, and global distribution.

### Step 6: Performance Testing
- **Amount of Data Rendered:** Verified smooth ingestion and sub-second rendering across 300,000 rows and 38 fields.
- **Utilization of Filters:** Validated multi-filter responsiveness (`Manufacturing Country`, `Manufacturer`, `Category`) with zero lag.
- **Calculated Fields & Visuals:** Confirmed accuracy across all 5 calculated fields, 9 worksheets, 1 dashboard, and 1 4-scene story.

### Step 7: Web Integration with Flask (`03_Web_Integration_Flask`)
- Published the complete workbook to Tableau Public and embedded both `EV_Market_Dashboard` and `EV_Manufacturing_Story` inside a responsive dark-mode web application built with Python Flask (`app.py`) and HTML/CSS (`templates/index.html`)[cite: 22].

---

## 4. Key Analytical Findings & Conclusion
- **Sustained Market Growth:** Annual EV sales demonstrate consistent upward momentum from 2018 through 2026 across all major global regions.
- **Battery Chemistry Leadership:** **NMC** and **LFP** batteries command the largest share of commercial EV production, balancing energy density and cost-effectiveness, while **Solid-State** leads premium long-range models.
- **Consumer Satisfaction & Performance:** An average customer rating of **4.09/5** alongside an average range of **324 km** confirms strong consumer confidence across both urban commuter vehicles and long-range segments.
- **Global Manufacturing Diversification:** Alongside established manufacturing leaders, emerging hubs in Asia-Pacific are rapidly scaling capacity and strengthening global EV supply chains.
