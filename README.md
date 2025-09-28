# Pizza Sales Dashboard

I built an interactive Power BI dashboard that turns POS and product data into clear, action-oriented insights: 1M transactions → 5M items → ₦13.10bn revenue. The report surfaces top branches, best-selling pizzas, time-of-day performance, and a troubling year-over-year trend and it recommends short, medium, and long-term actions to lift growth and efficiency.

This pizza sales dashboard was my first dashboard built in power bi when i started my career as a data analyst

---

## Project overview & objectives
Build a single, executive grade dashboard that answers the questions senior leadership and store managers most often ask:

* How healthy is overall revenue and transactions?
* Which stores and days drive revenue?
* Which pizza types should we promote or retire?
* When should we staff and run promotions?

**Measurable objectives**

* Provide a compact set of KPIs: Total Revenue, Total Quantity, Number of Transactions.
* Enable rapid root cause exploration by branch, day-of-week, period-of-day, and product.
* Make data reliable and repeatable for monthly refreshes.

---

## The data (sources & model)

**Typical sources used**

* POS / Transaction table (order lines with TransactionID, DateTime, ProductID, Qty, Price, Revenue)
* Product master (ProductID → PizzaName, Category, Cost)
* Store master (StoreID → BranchName, Region, Coordinates)
* Date table (calendar with year/month/day, day of week, period of day)

**Logical model**
I modeled this as a star schema:

* **FactSales** (TransactionID, DateKey, StoreID, ProductID, Quantity, Revenue)
* **DimDate**
* **DimStore**
* **DimProduct**

Reason: star schemas give fast, intuitive filtering and make DAX simpler and faster.

---

## Step-by-step process (exact actions I took)

### 1) Define the story & KPIs (why this matters)

I wrote a one-page brief listing the top questions stakeholders would ask and the five KPIs that must be visible at a glance. This step prevents scope creep and guides visual design.

Why it matters: Clear questions = clear metrics = a dashboard people will actually use.

### 2) Ingest and inspect raw data (Power Query)

* Connected to CSV/SQL exports of POS and product catalog.
* Checked for missing TransactionIDs, negative quantities, duplicated rows and mismatched product IDs.
* Converted date/time strings to DateTime; created `PeriodOfDay` (Morning/Afternoon/Evening) from hour.

Why it matters: Garbage in → garbage out. Fixing source issues prevents misleading insights.

### 3) Clean & transform

* Removed exact duplicates and trimmed whitespace in text fields.
* Reconciled revenue by comparing sum of line totals to finance summary (data validation).
* Standardized currency/units.

Why it matters: Establishes trust; stakeholders must be able to reconcile dashboard numbers to finance reports.

### 4) Model & measures (Power BI / DAX)

I created these core measures:

```dax
Total Revenue = SUM( FactSales[Revenue] )
Total Quantity = SUM( FactSales[Quantity] )
Number of Transactions = DISTINCTCOUNT( FactSales[TransactionID] )
Average Order Value = DIVIDE( [Total Revenue], [Number of Transactions], 0 )
Revenue YoY = CALCULATE( [Total Revenue], SAMEPERIODLASTYEAR( DimDate[Date] ) )
Running Revenue = CALCULATE( [Total Revenue], FILTER( ALLSELECTED( DimDate[Date] ), DimDate[Date] <= MAX( DimDate[Date] ) ) )
```

Why it matters: Well-named, tested measures make the report maintainable and reusable.

### 5) Visual design & storytelling

Visuals and their role:

* **Top-right KPI cards:** immediate status (Number of Transactions: 1M; Total Quantity: 5M; Total Revenue: ₦13.10bn).
* **Treemap — Revenue by Day of Week:** quickly spots which weekdays add most revenue.
* **Bar chart — Revenue by Branch:** compares performance (Ikeja ≈ ₦4.9bn; Ikoyi ≈ ₦3.3bn).
* **Line — Revenue by Trend:** shows historical trajectory and the sharp decline in 2020 (to ₦1.5bn).
* **Donut — Period of Day:** reveals when customers buy most (Afternoon ~₦5.24bn; Morning ~₦5.22bn; Evening ~₦2.64bn).
* **Top sellers (horizontal bars):** highlights product mix (Margarita ~₦2.10bn; Beef Suya ~₦2.09bn; Meatzza ~₦1.57bn).

Design principles used: top-down flow (KPIs → trends → drivers), limited color palette for readability, emphasis on labels and callouts for important numbers.

### 6) Validate & iterate with stakeholders

I walked store managers and marketing through the dashboard, captured feedback (add branch filter, drill through to transaction detail, mobile layout), and iterated.

Why it matters: Adoption relies on utility — not prettiness.

---

## Key insights (what the dashboard revealed)

* **Concentrated revenue by top branches:** Ikeja and Ikoyi are clear leaders — focus expansion or deepen promotions there.
* **Time-of-day balance:** Morning and Afternoon perform similarly and outpace Evening. Promotions and staffing could be adjusted to close the evening gap.
* **Product concentration:** A small set of pizzas (Margarita, Beef Suya, Meatzza) drives a large share of revenue prime candidates for premium upsell bundles.
* **Historical risk signal:** The sharp revenue drop to ~₦1.5bn in 2020 warrants an investigation into events (e.g., market disruptions) and resilience planning.

---

## Recommendations — roadmap (2 months → 10 years)

**Short term (0–2 years)**

* Run targeted promotions in Evening to reduce sales imbalance.
* Menu engineering: highlight top 3 sellers in digital ordering and run A/B price tests.
* Operational: right-size staff schedules to the period-of-day patterns.
* Add alerts for sudden revenue drops using Power BI data alerts.

**Medium term (2–5 years)**

* Build demand forecasting models (stores × pizzas × daypart) for inventory and staffing.
* Introduce customer segmentation and loyalty tracking (CLV, repeat purchase rate).
* Implement location analytics for expansion (geospatial overlays with catchment data).

**Long term (5–10 years)**

* Real-time order telemetry + automated replenishment with suppliers.
* AI personalization for app/website recommending pizzas based on history and context (time, weather).
* Expand to dynamic pricing and delivery optimization using routing algorithms.

**Metrics to monitor**
Revenue growth (overall & per branch), AOV, order frequency per customer, forecast accuracy, inventory stockouts, delivery on-time rate, margin per pizza.

---

## Lessons learned & next iterations

* Early validation with finance saved rework later; reconcile numbers before designing visuals.
* Bookmarks and guided narrative slices are essential — dashboards should tell one clear next step for the viewer.
* Performance matters: using a proper date table and minimizing row-level calculated columns improved responsiveness.

---

## Closing

This dashboard was more than a visual it became a decision hub for operations, marketing, and finance. If you’re interested, I can share the Power BI design checklist I used, sample DAX measures, or a one-page handout for executives that summarizes tactics and next steps.

If you want to use this for your portfolio or want a version tailored to a different business, let’s connect — I’d be happy to walk you through the PBIX and the thinking behind each visual.
