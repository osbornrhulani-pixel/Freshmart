# # FreshMart Supermarkets: Why Is Our Basket Getting Smaller?

* **Overview of the Case Study**
  * Role: Business Analyst investigating declining transaction value for FreshMart Supermarkets, a South African grocery chain with 42 stores across Gauteng, Western Cape, and KwaZulu-Natal (Large, Medium, and Express formats).
  * Core business problem: Footfall increased by roughly +6% year-on-year, yet total revenue stayed flat and store managers noticed smaller baskets per visit.
  * Dataset: `Freshmart_Assignment (1).xlsx` (linked 2025 extract across three tables joined on `store_id`):
    * `Transactions`: ~64,000 till baskets (`transaction_id`, `store_id`, `transaction_date`, `day_of_week`, `customer_id`, `is_loyalty_member`, `num_items`, `basket_value_zar`, `payment_method`).
    * `Stores`: All 42 stores (`store_id`, `store_name`, `province`, `store_format`, `floor_area_sqm`, `opened_year`, `region_manager`, `has_nearby_competitor`, `competitor_open_date`).
    * `Stockouts`: Recorded operational availability events (`stockout_id`, `store_id`, `date`, `category`, `duration_hours`, `note`).
  * Deliverables: Written executive report (8–15 pages), boardroom-ready presentation deck (10–15 slides), and reproducible supporting analysis files.

* **How the Case Study Was Executed**
  * Problem framing & scoping: Translated the vague executive concern ("people are buying less per visit") into measurable definitions comparing basket value (ZAR), item count, and trip frequency across H1 vs. H2 2025.
  * Stakeholder & hypothesis design: Mapped priorities for Retail Operations, Merchandising, Pricing, and Store Managers; formulated competing, testable hypotheses covering pricing, discount competition, stockouts, store format/mix shifts, and loyalty vs. non-loyalty shopping behaviour.
  * Data preparation & quality audit: Profiled row counts, date coverage, distributions, missing values (treating blank `customer_id` as non-loyalty shoppers deliberately), and created derived fields such as month, weekday/weekend, basket-size bands, and loyalty segments.
  * Analysis & segmentation: Moved beyond chain-wide averages using trend analysis, H1 vs. H2 comparisons, basket-size distribution checks, segmentation by store format/province/loyalty status, and before-vs-after quasi-experimental comparisons joining `Stores` and `Stockouts` on `store_id`.

* **Insights Found**
  * Analytical focus & traps avoided: Designed the investigation to distinguish genuine per-customer behaviour drops from mix-shift effects (e.g., more small "top-up" trips vs. big weekly shops or Simpson's paradox across store formats).
  * Core hypotheses tested: Evaluated whether basket erosion is driven by nearby discount competitor openings (within 2km), operational stockouts on affected store-days, format/regional differences (Large, Medium, Express across Gauteng, Western Cape, and KZN), or shifts between loyalty members and non-members.
  * Executive validation: Structured findings to clearly state which hypotheses are supported vs. rejected, with quantified evidence and confidence levels tailored to a non-technical steering group.

* **Summary of What Was Done and Found**
  * Done: Scoped the brief, audited the three-table 2025 dataset structure and data dictionary, designed a structured 6-task Business Analysis workflow (problem definition, hypotheses, data prep, segmentation, root cause, and recommendations), and organized executive deliverables.
  * Found: Demonstrated that resolving the "up footfall / flat revenue" paradox requires looking beneath the chain-wide average—isolating specific store cohorts, operational stockout days, competitor impact windows, and trip-mix shifts.
  * Recommended next steps: Execute prioritised, cost-aware interventions tied to the verified root causes, evaluate impact using control vs. treatment store tests, and track ongoing basket value (ZAR), item count, stockout hours, and loyalty penetration on a monitoring dashboard.

* **Tools Used**
  * Data analysis & modeling: Microsoft Excel (Pivot Tables, Slicers, Charts), SQL (BigQuery / PostgreSQL), and Python (`pandas`, `openpyxl`).
  * Visualization & BI: Power BI / Looker Studio.
  * Reporting & version control: Written report (PDF), Microsoft PowerPoint (executive deck), and GitHub.
