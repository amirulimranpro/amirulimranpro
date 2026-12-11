# Hi, I'm Amirul Imran — Data Analyst & BI Developer (Malaysia)

I am transitioning from an **IT & Software Development** background into **Data Analytics and Business Intelligence**, applying software engineering discipline (version control, schema validation, relational data modelling, and reproducible ETL pipelines) to solve business problems with **SQL (MySQL 8)**, **Power BI (DAX, Power Query, PBIP/TMDL/PBIR)**, **Microsoft Excel**, and **Python (Pandas)**.

Targeting entry-level **Data Analyst**, **BI Analyst**, **Reporting Analyst**, **MIS Executive**, and **Operations Analyst** roles in Malaysia.

---

## Flagship Portfolio Projects

### 1. [Malaysia Labour Market & Salary Intelligence](https://github.com/amirulimranpro/malaysia-labour-market-analytics)
*Official Malaysian Government Open Data (`data.gov.my` / DOSM, CC BY 4.0) | Power BI (PBIP/TMDL/PBIR) · MySQL 8 · Excel · Python*
- Built a conformed Star Schema across 3 official DOSM datasets (`1,936` monthly & annual records, 2010–2026) with SHA-256 provenance and zero fabricated cleaning.
- Isolated the **Jan 2025 Census benchmark break** (`-75.0k` headcount shift with flat `3.1%` unemployment) and guarded DAX measures so state medians are never averaged and national rows never mix with the 16 states.
- **Key Findings:** Unemployment recovered from `5.3%` (May 2020) to **`3.0%`** (Oct 2026); **W.P. Kuala Lumpur (`RM 4,245`, `+41.5%`)** and **Selangor (`RM 3,245`, `+8.2%`)** hold `48.7%` of Malaysia's formal citizen workforce; **Johor** grew `+4.88%` YoY; **W.P. Putrajaya** highlights public vs. private dataset scope (`RM 4,828` SWS vs. `RM 2,700` EPF/SOCSO formal).

### 2. [Retail Sales & Profitability Intelligence](https://github.com/amirulimranpro/retail-sales-analytics)
*Public Transactional Retail Dataset (`9,993` Clean Order Lines, 2015–2018) | Power BI · MySQL 8.4 · Excel · Python*
- Audited and resolved 5 genuine source issues: UTF-8 BOM, exact business duplicate (`Row ID 3407`), `32` reused `Product ID`s via surrogate `product_key`, `438` 4-digit US ZIPs, and `11` missing Burlington VT postal codes.
- **Key Findings:** Across **`$2.30M`** revenue and **`$286.4k`** profit (`12.47%` margin), discounts above `20%` erode **`-$135.4k`** (`100%` loss rate above `40%` discount), driving Furniture's `2.49%` margin (Tables `-$17.7k`), Central Region's `7.92%` lag (Texas `-$25.7k`), and `#1` revenue customer Sean Miller's `-$1,981` net loss.

### 3. [HR Workforce & Payroll Analytics](https://github.com/amirulimranpro/hr-workforce-payroll-analytics)
*100% Synthetic Malaysian Corporate & Graduate Trainee Dataset (`280` Staff, `3,789` Monthly Payroll Cycles) | Power BI · MySQL 8.4 · Excel · Python*
- Engineered a 6-table relational HR/payroll Star Schema with explicit synthetic & non-statutory payroll disclosures, avoiding ambiguous diamond filter paths in Power BI.
- **Key Findings:** Models `208` active staff (`RM 1.46M` monthly gross / `RM 1.63M` illustrative employer cost), flags **Software Engineering** budget overrun (`>114%`), tracks 6 Graduate Trainee cohorts, and surfaces **`24` contracts expiring within 90 days**.

---

## Core Technical Stack

| Domain | Skills & Tools |
|---|---|
| **Business Intelligence** | Power BI Desktop (Free), DAX, Power Query (M), Star Schema Modelling, PBIP, TMDL, PBIR, Corporate Dashboard Design |
| **Databases & SQL** | MySQL 8.4 Community Edition, Relational DDL (`PK`/`FK`/`CHECK`), CTEs, Window Functions (`LAG`, `RANK`, `DENSE_RANK`, Running Totals) |
| **Spreadsheets** | Microsoft Excel (`SUMIFS`, `INDEX/MATCH`, `COUNTIFS`, Data Validation, Power Query, PivotTables) |
| **Automation & Engineering** | Python (`Pandas`, `NumPy`, `Requests`), Git & GitHub, Automated Data Quality & Reconciliation Testing |

---

## Contact
- **Email:** `amirulimran.pro@gmail.com`
- **LinkedIn:** `www.linkedin.com/in/amirul-imran-pro2000`
- **Location:** Malaysia
