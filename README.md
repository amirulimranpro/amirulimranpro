# Amirul Imran

**Aspiring Data Analyst | SQL • Excel • Power BI**

Computer Science graduate and former software developer transitioning into entry-level Data Analyst, Reporting Analyst, and Business Intelligence roles in Malaysia. I work with SQL, Microsoft Excel, and Power BI to clean raw datasets, validate data quality, and build clear reports for business decisions.

---

## Core Analytical Skills

- **SQL (MySQL):** Writing queries with joins, aggregations, CTEs, and window functions to clean, validate, and summarize relational data.
- **Microsoft Excel:** Data cleaning, validation checks, `SUMIFS`, `COUNTIFS`, `VLOOKUP`, `IFERROR`, PivotTables, and Power Query.
- **Power BI Desktop:** Star Schema modelling, Power Query transformations, DAX measures, and multi-page dashboards.
- **Data Cleaning & Reporting:** Checking missing values, duplicates, unit mismatches, and metric definitions.

## Supporting Technical Skills

- **Python (Pandas):** Foundational scripting for downloading datasets, inspecting schemas, checking data quality, and exporting clean CSV files.
- **Git & GitHub:** Version control and reproducible project documentation.

---

## Portfolio Projects

### 1. [Malaysia Labour Market & Salary Analysis](https://github.com/amirulimranpro/malaysia-labour-market-analytics)
- **Overview:** Tracks national employment trends, state-level formal wages, and long-term salary changes while keeping different government survey scopes separate.
- **Dataset:** Official Department of Statistics Malaysia (DOSM) open data via `data.gov.my` (`lfs_month`, `formal_wages_state`, `wages_state`, CC BY 4.0).
- **Main Tools:** SQL (MySQL), Microsoft Excel, Power BI (DAX, Power Query), Python (Pandas — foundational)
- **Selected Verified Findings:**
  - Malaysia's unemployment rate declined from its `5.3%` peak (May 2020) to `3.0%` in October 2026 (approximately `16.89 million` employed; `71.0%` participation rate).
  - In June 2026, formal-sector median wages in W.P. Kuala Lumpur (`RM 4,245`, `41.5%` above the `RM 3,000` national median) and Selangor (`RM 3,245`, `8.2%` above the national median) led the country, while year-over-year (YoY) formal wage growth from June 2025 to June 2026 was led by W.P. Putrajaya (`+5.30%`), Johor (`+4.88%`), and W.P. Kuala Lumpur (`+4.45%`).
  - Between December 2024 and January 2025—coinciding with DOSM's transition from 2010 Census to 2020 Census population benchmarks—total labour force headcount shifted by `-75.0k` (`17.17M` to `17.09M`) while the unemployment rate stayed at `3.1%` (attributing exact shares between census re-benchmarking and monthly change requires additional decomposition metadata).
- **Repository:** [github.com/amirulimranpro/malaysia-labour-market-analytics](https://github.com/amirulimranpro/malaysia-labour-market-analytics)

![Malaysia Labour Market Overview Dashboard](https://raw.githubusercontent.com/amirulimranpro/malaysia-labour-market-analytics/main/screenshots/powerbi/page1_executive_overview.jpg)

---

### 2. [Retail Sales & Profitability Analysis](https://github.com/amirulimranpro/retail-sales-analytics)
- **Overview:** Examines four years of retail orders (`2015–2018`) to identify where sales volume and net profit diverge across categories, states, discount bands, and customer accounts.
- **Dataset:** Public Sample Superstore retail transactions (`9,993` cleaned order lines across `5,009` distinct orders).
- **Main Tools:** SQL (MySQL), Microsoft Excel, Power BI (DAX, Power Query), Python (Pandas — foundational)
- **Selected Verified Findings:**
  - Total revenue reached `$2,296,919.49` with `$286,409.08` net profit (`12.47%` margin), while `18.71%` (`1,870`) of order lines recorded net losses.
  - Higher discount bands are associated with lower profitability in the observational data: `0%` discount lines earned a `29.51%` margin (`0.00%` loss rate), whereas `>40%` discounted lines had a `-77.40%` margin (`100.00%` loss rate).
  - Furniture generated `$741.7k` in sales (`32.29%` share) but only a `2.49%` margin, with net losses concentrated in Tables (`-$17,725.48`) and Bookcases (`-$3,472.56`).
- **Repository:** [github.com/amirulimranpro/retail-sales-analytics](https://github.com/amirulimranpro/retail-sales-analytics)

![Retail Sales Overview Dashboard](https://raw.githubusercontent.com/amirulimranpro/retail-sales-analytics/main/screenshots/powerbi/page1_executive_sales.jpg)

---

### 3. [HR Workforce & Payroll Analysis](https://github.com/amirulimranpro/hr-workforce-payroll-analytics)
- **Overview:** Monitors employee headcount, graduate trainee batches, monthly payroll expenses, budget variance, and upcoming contract renewals.
- **Dataset:** 100% synthetic Malaysian workforce and graduate trainee dataset (`280` staff records, `3,789` employee-month observations across `24` monthly cycles; simplified non-statutory payroll estimates).
- **Main Tools:** SQL (MySQL), Microsoft Excel, Power BI (DAX, Power Query), Python (Pandas — foundational)
- **Selected Simulated Findings (Verified Against Synthetic CSVs & Power BI):**
  - Simulated active headcount as of December 2026 stands at `208` employees (`149` Permanent, `31` Graduate Trainees, `28` Fixed-Term Contract).
  - In the simulated December 2026 cycle, gross payroll totalled `RM 1,456,316.62` (`RM 1,628,215.62` simplified employer cost), with Software Engineering reaching `114.8%` of its simulated FY2026 budget (`RM 4,820,300.87` vs. `RM 4,200,000`).
  - In the simulated `2026-12-01` snapshot, `24` active contracts expire within 90 days (`30–89` days remaining), concentrated around a January 31, 2027 trainee cohort renewal wave (`22` contracts).
- **Repository:** [github.com/amirulimranpro/hr-workforce-payroll-analytics](https://github.com/amirulimranpro/hr-workforce-payroll-analytics)

![HR Workforce Overview Dashboard](https://raw.githubusercontent.com/amirulimranpro/hr-workforce-payroll-analytics/main/screenshots/powerbi/page1_workforce_overview.jpg)

---

## Contact

- **Email:** amirulimran.pro@gmail.com
- **LinkedIn:** [linkedin.com/in/amirul-imran-pro2000](https://www.linkedin.com/in/amirul-imran-pro2000)
- **Location:** Malaysia
