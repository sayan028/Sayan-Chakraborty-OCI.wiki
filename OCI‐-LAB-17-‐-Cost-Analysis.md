# Cost Analysis in Oracle Cloud Infrastructure (OCI)

## Overview

Oracle Cloud Infrastructure (OCI) provides a **Cost Analysis** tool under **Cost Management** to help users monitor and understand their cloud expenditure. It displays billing information through visual charts, making it easier to review spending patterns over a selected period.

The tool offers filters to customize the report, including the date range, reporting frequency, cost or usage data, forecast information, and grouping options such as service, compartment, region, availability domain (AD), and tenancy.

## 1. Open Cost Analysis

Log in to the OCI Console and follow this navigation path:

```text
Navigation Menu → Billing & Cost Management → Cost Management → Cost Analysis
```
<img width="1102" height="481" alt="image" src="https://github.com/user-attachments/assets/9845641e-7c84-4865-a9fe-50c9e65bdb36" />

The Cost Analysis page will open, allowing you to configure the billing information you want to view.

## 2. Configure Cost Analysis Filters

### Start Date (UTC)

Choose the starting date for the period you want to analyze. The report will include data from the selected date onward.

<img width="1177" height="497" alt="image" src="https://github.com/user-attachments/assets/d3f0b5ff-811e-42d7-a3ee-552b4676bf32" />

### End Date (UTC)

Set the ending date of the reporting period. Together, the start and end dates determine the time range used in the analysis.

<img width="1262" height="491" alt="image" src="https://github.com/user-attachments/assets/cc04b4db-e7fc-4473-b1b5-3a57ca9ca779" />

**Note:** The dates are based on Coordinated Universal Time (UTC).

### Granularity

Select the reporting interval according to your requirements:

- **Daily:** Displays cost or usage information for individual days.
- **Monthly:** Summarizes the information by month.

Choose the option that provides the appropriate level of detail for your analysis.

<img width="1368" height="523" alt="image" src="https://github.com/user-attachments/assets/1bfffa95-42fe-4f09-803a-fe854ec2e5e9" />
<img width="1378" height="265" alt="image" src="https://github.com/user-attachments/assets/9e8783c7-09b6-47ec-9708-3bd80b01890e" />

### Show

Use this filter to decide which information should appear in the report:

- **Cost:** Displays expenditure associated with OCI resources.
<img width="1376" height="516" alt="image" src="https://github.com/user-attachments/assets/3617b926-1a4d-4f33-a3b0-4ba98979b021" />

- **Usage:** Displays resource usage information.
<img width="1365" height="522" alt="image" src="https://github.com/user-attachments/assets/15ebd9a2-74e7-48a3-b42b-56f3df551e23" />

### Show Forecast

Enable **Show Forecast** when you want to view estimated future spending alongside the available historical cost information. This can help with budgeting and planning.

<img width="818" height="297" alt="image" src="https://github.com/user-attachments/assets/b851ecd8-285f-490a-96d8-0538c8a11326" />

### Grouping Dimensions

Select a grouping dimension to organize the results into meaningful categories. Depending on the available options, you can group the data by:

- **Service:** Compare expenditure across OCI services.
- **Service and Product Description:** View spending by service and its associated product description.
- **Compartment:** Analyze costs associated with different compartments.
- **Region:** Compare expenditure across OCI regions.
- **Availability Domain (AD):** Review costs grouped by availability domain.
- **Tenancy:** Examine expenditure at the tenancy level.

Grouping helps identify which areas contribute most to the overall cloud bill.

<img width="758" height="522" alt="image" src="https://github.com/user-attachments/assets/d54c426c-1d62-421b-b072-587137acf21a" />
<img width="1335" height="446" alt="image" src="https://github.com/user-attachments/assets/0a88eff4-9063-40cd-8703-9e46e822928a" />
<img width="756" height="408" alt="image" src="https://github.com/user-attachments/assets/ebaf0366-66a0-4114-bee4-ec31bc4d9177" />
<img width="748" height="375" alt="image" src="https://github.com/user-attachments/assets/b6abfe19-6cfe-4ec5-bdd4-bf56f840673d" />
<img width="747" height="430" alt="image" src="https://github.com/user-attachments/assets/e641de04-034c-41ea-a662-ae568007a64d" />
<img width="785" height="621" alt="image" src="https://github.com/user-attachments/assets/1ce2e152-c0bb-4d73-909c-f4c6acb27b88" />

### Reset

Use the **Reset** option to clear the selected filters and return the analysis settings to their default state.

<img width="766" height="382" alt="image" src="https://github.com/user-attachments/assets/3f2971dc-728b-4abc-bbe4-09c2f0a148b5" />

## 3. Analyze the Results

After configuring the required filters, review the displayed charts and cost information. Change the date range, granularity, or grouping dimension to examine spending from different perspectives.

For example, you can compare daily expenditure, review monthly trends, or identify which services and compartments account for a larger share of your cloud costs.

## Conclusion

OCI Cost Analysis helps users understand cloud expenditure by presenting billing and usage data in a visual format. By selecting suitable filters and grouping dimensions, we can monitor spending trends, estimate future costs, and make better-informed cloud budget decisions.

