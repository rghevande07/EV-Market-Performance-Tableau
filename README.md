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
