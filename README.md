# Nakhla HR Analytics | Power BI

An HR analytics project that turns synthetic employee, attendance, leave, payroll, and performance data into an interactive Power BI report. It helps readers understand how the workforce is changing, where payroll costs are concentrated, and which attendance, hiring, and performance patterns warrant a closer look.

## Dashboard preview

![Workforce Overview](screenshots/workforce-overview.png)

<details>
<summary>View the other seven report pages</summary>

### Workforce Composition

![Workforce Composition](screenshots/workforce-composition.png)

### Attrition & Retention

![Attrition & Retention](screenshots/attrition-retention.png)

### Recruitment

![Recruitment](screenshots/recruitment.png)

### Compensation & Cost

![Compensation & Cost](screenshots/compensation-cost.png)

### Performance & Talent

![Performance & Talent](screenshots/performance-talent.png)

### Attendance & Leave

![Attendance & Leave](screenshots/attendance-leave.png)

### Learning & Development

![Learning & Development](screenshots/learning-development.png)

</details>

## Data and tools

- **Python, pandas, and Jupyter Notebook** for data profiling, cleaning, and KPI validation.
- **Power BI Desktop and DAX** for the data model, calculations, and report.
- **HTML Content, CSS, and JavaScript** for interactive charts, tooltips, and chart selections.

The source dataset contains ten CSV files covering employees, departments, sites, cities, grades, the calendar, attendance, leave requests, payroll, and performance reviews. The main reporting window runs from **November 2024 through October 2026**. Performance reviews cover the **2024 and 2025** cycles.

## Data model

| Layer | Tables | Purpose |
|---|---|---|
| Dimensions | `DimEmployee`, `DimDate`, `DimYear` | Employee attributes and time context |
| Workforce facts | `FactEmployeeMonth`, `FactEmployeeMovement` | Month-end snapshots, hires, and exits |
| Operational facts | `FactAttendance`, `FactLeaveRequest`, `FactPayroll`, `FactPerformanceReview` | Attendance records, leave requests, payroll records, and performance reviews |

`EmployeeID` connects employee records to the fact tables. Date keys support analysis by attendance date, payroll month, and other dates relevant to each fact. The preparation workflow also produced a model QA file and a relationship plan.

## Report pages

| Page | Main indicators and visuals |
|---|---|
| **Workforce Overview** | Month-end headcount, hires, leavers, net movement, period turnover, Saudization, and female representation |
| **Workforce Composition** | Saudi and non-Saudi headcount, Saudization by department, age by gender, and length of service |
| **Attrition & Retention** | Voluntary turnover, first-year exit share, recorded exit reasons, and exits by tenure |
| **Recruitment** | Completed hires, hiring by department and branch, hiring mix by grade, and 12-month retention for cohorts with sufficient follow-up |
| **Compensation & Cost** | Recorded employer payroll cost, cost per paid employee-month, compa-ratio, overtime share, and the unadjusted gender base pay gap |
| **Performance & Talent** | Average rating, share rated 4 or 5, valid rating rate, and an interactive matrix of rating changes between cycles |
| **Attendance & Leave** | Absence and lateness rates, overtime hours per paid employee-month, approved leave days, and a month-by-weekday lateness heatmap |
| **Learning & Development** | Onboarding demand by month and work group, review-based development signals, and the fields needed to calculate training KPIs |

The report uses a shared sidebar. Supported pages offer dropdown filters, chart selections, and controls to clear a chart selection or reset the page.

## Validation highlights

For **January–October 2026**, the Power BI results were checked against Python calculations and the prepared source tables.

| Indicator | Validated value |
|---|---:|
| Headcount at 31 October 2026 | 346 |
| Hires / leavers | 69 / 56 |
| Period turnover | 16.6% |
| Recorded employer payroll cost | SAR 33,461,750.07 |
| Absence rate / late arrival rate | 1.66% / 6.55% |
| Recorded days on approved leave requests | 6,296 |

Period turnover uses exits divided by average monthly headcount. Recorded employer payroll cost includes gross pay and employer GOSI. Absence uses scheduled days as its denominator, while lateness uses attended days. Three employees in the October headcount have department assignments under review.

## Download and open the report

1. Download [Nakhla HR Analytics Power BI project](Nakhla-HR-Analytics-Power-BI.zip) and extract it completely.
2. In the extracted `powerbi_model_tables` folder, open `HR_Attendance_Payroll_Model.pbip` in Power BI Desktop. Keep the report and semantic model folders beside it.
3. In Power BI Desktop, select **Transform data → Edit parameters**. Set `ModelDataFolder` to the full path of your extracted `powerbi_model_tables` folder, then select **Close & Apply** and refresh the model.
4. Start with **Workforce Overview**. Use the sidebar to switch pages, and use **Clear Chart Selection** or **Reset filters** to reset a view.

The archive includes the report definition, semantic model, nine prepared CSV tables, the HTML source TSV, the model QA and relationship plan, and all eight report screenshots.

## Data availability

The dataset does not contain applicant pipeline, training activity, engagement survey, exit interview, promotion history, or talent potential records. Recruitment focuses on completed hires. Learning & Development supports planning with available workforce data and documents what is needed to calculate training KPIs.
