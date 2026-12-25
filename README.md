# Nakhla HR Analytics | Power BI

An HR analytics project that turns synthetic employee, attendance, leave, payroll, and performance data into an interactive Power BI report. It helps readers understand how the workforce is changing, where payroll costs are concentrated, and which attendance, hiring, and performance patterns warrant a closer look.

##Dashboard preview

<img width="1152" height="718" alt="Screenshot 2026-12-25 165740" src="https://github.com/user-attachments/assets/f51da08d-0bcb-4555-8da6-db50934a2311" />
<img width="1148" height="717" alt="Screenshot 2026-12-25 165753" src="https://github.com/user-attachments/assets/15194bad-3f42-49da-987d-84c8d2f5b948" />
<img width="1151" height="720" alt="Screenshot 2026-12-25 165908" src="https://github.com/user-attachments/assets/1a5d815d-9e87-471f-99c9-e27360ed7587" />
<img width="1151" height="718" alt="Screenshot 2026-12-25 165858" src="https://github.com/user-attachments/assets/a475ce30-6971-408f-957a-c551f88f5c4a" />
<img width="1152" height="717" alt="Screenshot 2026-12-25 165920" src="https://github.com/user-attachments/assets/6cab75f6-5d88-42aa-aa2e-d8dc8c83c534" />
<img width="1153" height="717" alt="Screenshot 2026-12-25 165843" src="https://github.com/user-attachments/assets/b511dcb0-71d9-4f9a-b88d-f9e398f2f88c" />
<img width="1152" height="721" alt="Screenshot 2026-12-25 165827" src="https://github.com/user-attachments/assets/a71df259-d8ad-4008-ae73-db23bc9c9447" />
<img width="1150" height="717" alt="Screenshot 2026-12-25 165808" src="https://github.com/user-attachments/assets/8653d193-9770-4975-9e2e-6771a19d3aa4" />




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

## Project files and usage

The `powerbi_model_tables` project folder contains:

```text
powerbi_model_tables/
├── HR_Attendance_Payroll_Model.pbip
├── HR_Attendance_Payroll_Model.pbix
├── HR_Attendance_Payroll_Model.Report/
├── HR_Attendance_Payroll_Model.SemanticModel/
├── Dim*.csv and Fact*.csv
├── ModelQA.csv
└── ModelRelationshipPlan.csv
```

1. Download the repository and keep the project files, report folder, semantic model folder, and CSVs together.
2. Open `HR_Attendance_Payroll_Model.pbip` in Power BI Desktop. Use this entry point for the reviewed report.
3. If **Refresh** fails because the queries reference the original machine, update the CSV source paths in Power Query to point to your local `powerbi_model_tables` folder. Then select **Close & Apply** and refresh.
4. Open **Workforce Overview** and use the sidebar to explore the report. Try selecting a bar or chart segment, then use **Clear Chart Selection** where available.

## Data availability

The dataset does not contain applicant pipeline, training activity, engagement survey, exit interview, promotion history, or talent potential records. Recruitment focuses on completed hires. Learning & Development supports planning with available workforce data and documents what is needed to calculate training KPIs.

The exact GitHub file inventory and the version of the bundled `.pbix` were not verified. The reviewed version was opened from the `.pbip` project in Power BI Desktop.
