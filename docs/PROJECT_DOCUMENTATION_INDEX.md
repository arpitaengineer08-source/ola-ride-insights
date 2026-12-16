# Project Documentation Index

This page is the starting point for understanding the OLA Ride Insights project. It links the implementation, analytical evidence, metric definitions and reproducibility resources without duplicating their contents.

## Start here

| Review goal | Resource |
|---|---|
| Understand the project, setup steps, app pages and capabilities | [Project README](../README.md) |
| Understand how KPIs are defined and interpreted | [Analytics metric definitions](./ANALYTICS_METRIC_DEFINITIONS.md) |
| Review cleaning decisions, validation checks and data limitations | [Data quality report](./DATA_QUALITY_REPORT.md) |
| Read the key findings and business implications | [Analytical insights](./INSIGHTS.md) |
| Understand the SQL questions and query rationale | [SQL notes](./SQL_NOTES.md) |
| Inspect the exact database structure | [SQL directory](../sql/) |
| Review automated checks | [Tests](../tests/) and [Python CI workflow](../.github/workflows/python-ci.yml) |
| Explore the Power BI deliverables | [Power BI build guide](../powerbi/POWERBI_BUILD_GUIDE.md) |

## Suggested review paths

### For a Data Analyst / BI reviewer

1. Start with the [README](../README.md) for scope, dataset context and dashboard capabilities.
2. Read [INSIGHTS.md](./INSIGHTS.md) to understand the business questions and findings.
3. Check [ANALYTICS_METRIC_DEFINITIONS.md](./ANALYTICS_METRIC_DEFINITIONS.md) before comparing KPIs.
4. Review the [Power BI build guide](../powerbi/POWERBI_BUILD_GUIDE.md) for reporting deliverables.

### For a technical reviewer

1. Follow the README setup instructions to reproduce the environment.
2. Inspect the [SQL notes](./SQL_NOTES.md) and [SQL scripts](../sql/).
3. Review the [data quality report](./DATA_QUALITY_REPORT.md).
4. Run the test suite using `pytest`; the GitHub Actions workflow also runs the project's automated checks for pushes and pull requests.

## Interpretation guardrails

- Distinguish **Success** from **Is_Completed**; the README defines these separately.
- Treat booking value on cancelled rides as intended fare, not realised revenue.
- Consult the metric definitions before interpreting cancellation, completion or revenue measures.
- Use the data-quality report to understand validation decisions and dataset limitations.

---

*Documentation navigation only. This index does not change application code, source data, analytical outputs or model behaviour.*
