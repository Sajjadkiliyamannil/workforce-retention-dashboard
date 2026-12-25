# Workforce Retention Intelligence Dashboard

An Excel project that finds who leaves a company, when, and why, so retention efforts can focus on the riskiest groups.

![Dashboard](Dashboard.png)

## Key findings
- Overall attrition is **16.1%** (237 of 1,470 employees).
- Employees working overtime leave at **30.5%**, versus **10.4%** without overtime.
- First-year employees leave at **34.9%**, versus **8.1%** after 10+ years.
- Sales Representatives have the highest attrition (**39.8%**).
- A simple points-based risk scorecard separates employees well: the High-risk group leaves at **45.6%**, the Low-risk group at **5.3%**.
- The scorecard predicted about as well as a Solver logistic regression (AUC 0.772 vs 0.773), so the simpler scorecard is recommended because it is easier to explain.
- Replaying next year 1,000 times gives about **237** leavers, with a 90% range of roughly 216 to 258.
- With an assumed budget of 400,000, targeting the High- and Medium-risk groups saves about 36 leavers (net benefit about 527,700, under stated assumptions).

## What is inside the workbook
- **Dashboard**: KPI cards, 9 charts and 3 slicers (department, age band, marital status)
- **Insights**: key findings in plain language
- **Data_Clean** and **Data_Quality_Log**: cleaned data with a record of every cleaning step
- **Retention_Curve**, **Cost_of_Attrition**, **Risk_Model**, **Top20_AtRisk**
- **Monte_Carlo**: 1,000 simulated years using a Data Table
- **Budget_OptimizerGroup**: best use of a retention budget, found with Solver
- **Assumptions**: editable inputs (replacement cost, budget, effect of the programme)

## Skills shown
Data cleaning with formulas, PivotTables and PivotCharts, slicers, dashboard design, logistic regression with Solver, Monte Carlo simulation, and optimisation with Solver.

## Dataset
IBM HR Analytics Employee Attrition dataset (Kaggle): 1,470 employees, 35 columns. This is a sample dataset, so the findings are illustrative and do not describe a real company.

## Limitations
- The risk scorecard and the Solver model were tested on the same data used to build them, so accuracy on new employees would probably be lower.
- Cost and savings figures rely on assumptions (replacement cost of 50% of annual salary, 25% reduction in leaving). They can be changed on the Assumptions sheet.
- Salary currency is not stated in the dataset, so costs are shown in currency units.
- The retention curve is approximate, and small groups (such as HR, 63 employees) give unreliable rates.
- The simulation re-runs on every recalculation, so bar heights vary slightly; the shape and the range stay stable.

## How to use
Download `Workforce_Retention_Intelligence.xlsx`, open it in Excel, and start on the **Dashboard** sheet. The slicers on the left filter the overtime, tenure, job role and risk group charts.

## Author
Sajjad Kiliyamannil
