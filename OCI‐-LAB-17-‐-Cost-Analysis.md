# Cost Analysis in Oracle Cloud Infrastructure (OCI)

## Overview

Oracle Cloud Infrastructure (OCI) provides a **Cost Analysis** tool under **Cost Management** to help users monitor and understand their cloud expenditure. It displays billing information through visual charts, making it easier to review spending patterns over a selected period.

The tool offers filters to customize the report, including the date range, reporting frequency, cost or usage data, forecast information, and grouping options such as service, compartment, region, availability domain (AD), and tenancy.

## 1. Open Cost Analysis

Log in to the OCI Console and follow this navigation path:

```text
Navigation Menu → Billing & Cost Management → Cost Management → Cost Analysis
```

The Cost Analysis page will open, allowing you to configure the billing information you want to view.

## 2. Configure Cost Analysis Filters

### Start Date (UTC)

Choose the starting date for the period you want to analyze. The report will include data from the selected date onward.

*[Insert Screenshot: Start Date Selection]*

### End Date (UTC)

Set the ending date of the reporting period. Together, the start and end dates determine the time range used in the analysis.

*[Insert Screenshot: End Date Selection]*

**Note:** The dates are based on Coordinated Universal Time (UTC).

### Granularity

Select the reporting interval according to your requirements:

- **Daily:** Displays cost or usage information for individual days.
- **Monthly:** Summarizes the information by month.

Choose the option that provides the appropriate level of detail for your analysis.

*[Insert Screenshot: Granularity Options]*

### Show

Use this filter to decide which information should appear in the report:

- **Cost:** Displays expenditure associated with OCI resources.
- **Usage:** Displays resource usage information.

*[Insert Screenshot: Cost and Usage Options]*

### Show Forecast

Enable **Show Forecast** when you want to view estimated future spending alongside the available historical cost information. This can help with budgeting and planning.

*[Insert Screenshot: Show Forecast Option]*

### Grouping Dimensions

Select a grouping dimension to organize the results into meaningful categories. Depending on the available options, you can group the data by:

- **Service:** Compare expenditure across OCI services.
- **Service and Product Description:** View spending by service and its associated product description.
- **Compartment:** Analyze costs associated with different compartments.
- **Region:** Compare expenditure across OCI regions.
- **Availability Domain (AD):** Review costs grouped by availability domain.
- **Tenancy:** Examine expenditure at the tenancy level.

Grouping helps identify which areas contribute most to the overall cloud bill.

*[Insert Screenshot: Grouping Dimensions]*

### Reset

Use the **Reset** option to clear the selected filters and return the analysis settings to their default state.

*[Insert Screenshot: Reset Option]*

## 3. Analyze the Results

After configuring the required filters, review the displayed charts and cost information. Change the date range, granularity, or grouping dimension to examine spending from different perspectives.

For example, you can compare daily expenditure, review monthly trends, or identify which services and compartments account for a larger share of your cloud costs.

## Conclusion

OCI Cost Analysis helps users understand cloud expenditure by presenting billing and usage data in a visual format. By selecting suitable filters and grouping dimensions, we can monitor spending trends, estimate future costs, and make better-informed cloud budget decisions.

