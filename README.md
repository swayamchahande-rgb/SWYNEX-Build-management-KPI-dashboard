# SWYNEX Data Analyst Internship — Task 03: Build Management KPI Dashboard

## Project Overview
This repository delivers an interactive **Management KPI Dashboard** and reconciliation suite for the **Retail Profitability (Simulated)** project. Built from the supplied practice dataset (`retail-sales-raw.csv`, 525 raw rows cleaned to 500 valid records and 490 valid-date records from `2026-01` to `2026-05`), the dashboard allows leadership to filter performance by **Month**, **Region**, and **Category** while maintaining 100% reconciliation with Task 02.

## Deliverables Included
- **`management-kpi-dashboard.html`**: Interactive browser dashboard featuring Month, Region, and Category filters, a Reset Filters control, 4 dynamic KPI cards (Net Sales, Gross Profit, Gross Margin %, Return Rate %), interactive Plotly charts (Monthly Trend, Category Profitability & Margin, Regional Comparison), and a Task 02 Reconciliation table.
- **`management-kpi-dashboard.xlsx`**: Multi-tab Excel workbook (`KPI_Dashboard`, `Fact_Data`, `Reconciliation`) with dynamic `SUMIFS` formulas.
- **`dashboard-validation-completed.xlsx`**: Completed SWYNEX validation template reconciling unfiltered and filtered Net Sales against Task 02 (`$0.00` variance).
- **`validation-results.csv`**: Structured validation log covering Normal Input (`T01`), Empty/No-Data Filter State (`T02`), and Constraint Enforcement (`T03`).
- **`task3_kpi_dashboard.ipynb`**: Reproducible Python notebook generating all dashboard and validation outputs.

## Original-to-Output Workflow
1. **Data Standardization & Reconciliation:** Applied Task 01/02 cleaning rules to `retail-sales-raw.csv` (deduplicating `order_id`, normalizing text casing, taking absolute values for negative quantities, imputing missing prices via category medians, and isolating 10 `INVALID_DATE_NULLIFIED` rows).
2. **KPI Modeling:** Computed Net Sales and Gross Profit strictly on non-returned orders (`returned = 0`) and Return Rate across all valid orders (`USD $`, `2026-01-01` to `2026-05-31`).
3. **Interactive Dashboard & Excel Build:** Built both an interactive HTML/Plotly dashboard and a formula-driven Excel workbook with Month and Region filters.
4. **Validation & Edge-Case Testing:** Verified filter totals against Task 02 (`All = $708,180.00`, `North = $180,680.00`, `2026-05 = $151,170.00`), tested the empty filter slice (`2026-05 | West | Office`), and confirmed reset functionality.

## Key Dashboard Metrics (Valid-Date Scope: 490 Orders)
- **Net Sales:** `$708,180.00` (Reconciles to `$726,040.00` total when adding `$17,860.00` from 10 null-date orders)
- **Gross Profit:** `$250,148.50`
- **Gross Margin %:** `35.32%`
- **Return Rate %:** `7.96%`

## Assumptions, Decisions & Limitations
- **Simulated Data Scope:** All records represent synthetic practice data (`Jan–May 2026`).
- **Null-Date Exclusion:** 10 records lacking valid calendar dates are excluded from monthly trend visuals and explicitly accounted for in the Reconciliation table.
- **Zero-Denominator Handling:** Filter slices with `$0.00` Net Sales (e.g., 100% returned slices or empty filter combinations) display `N/A` for Margin % rather than division errors.
