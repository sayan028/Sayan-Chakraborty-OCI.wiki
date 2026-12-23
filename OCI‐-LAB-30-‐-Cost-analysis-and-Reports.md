# Cost Analysis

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


# OCI Usage Reports and Free/Paid Services & Resources

---

# Usage Reports

## Introduction

In Oracle Cloud Infrastructure (OCI), **Cost and Usage Reports** provide detailed information about cloud resource consumption and associated costs.

These reports are generated automatically every day by OCI and are stored in an Oracle-managed Object Storage bucket.

The reports have the following characteristics:

- **Raw:** Contains detailed cost and usage information.
- **Immutable:** The generated report files cannot be modified.
- **Compressed:** Reports are provided in compressed format.
- **Downloadable:** Users can download the files for further analysis.
- **CSV Format:** Reports are available as `.csv.gz` files.

## Navigation

To access Cost and Usage Reports, follow this path:

```text
Navigation Menu
    > Billing & Cost Management
        > Cost Management
            > Cost and Usage Reports
```

<img width="1650" height="780" alt="image" src="https://github.com/user-attachments/assets/456eac84-d712-4bf6-bee0-2e3c83024dac" />

## Viewing Usage Reports

You can access specific usage reports by selecting **FOCUS Reports**.

<img width="1919" height="832" alt="image" src="https://github.com/user-attachments/assets/ea0ac12c-92b8-4cf7-8498-ba44c7955c64" />

After opening the FOCUS Reports section, you can view the available report information and select the required report.

<img width="1919" height="632" alt="image" src="https://github.com/user-attachments/assets/fcdc3615-3f67-4e99-a4cc-400744de0aab" />
<img width="1919" height="503" alt="image" src="https://github.com/user-attachments/assets/a3229e1b-88f1-4ae3-b0d8-a3c8b5581de8" />

---

# Free and Paid Services & Resources in OCI

OCI provides various cloud services and resources under different pricing categories. Some resources are available without additional charges, while others are billed based on usage, configuration, or storage consumption.

The following classification provides an overview of the Free and Paid services mentioned in this lab.

## Governance and IAM

| OCI Resource | Pricing Category |
|---|---|
| Compartments | Free |
| Identity Domains and Users/Groups | Free / Default tiers (excluding premium tiers) |
| IAM Policies | Free |
| Tags | Free |

## 2.2 Core Networking (VCN)

| OCI Resource | Pricing Category |
|---|---|
| VCNs and Subnets | Free |
| Route Tables and Security Lists | Free |
| Network Security Groups (NSGs) | Free |
| Internet Gateway | Free (outbound internet traffic charges may apply) |
| NAT Gateway | Free |
| Service Gateway | Free |
| Dynamic Routing Gateway (DRG) | Free |
| Local Peering Gateway (LPG) and Remote Peering Connection (RPC) | Free (applicable cross-region data transfer charges may apply) |

## 2.3 Compute

| OCI Resource | Pricing Category |
|---|---|
| VM Instances (AMD / Intel / ARM) | Paid |
| Windows and Red Hat OS Licensing | Paid |
| Oracle Linux and Ubuntu Linux | Free |

**Note:** When a compute instance is stopped, compute charges are not incurred. However, charges for attached boot volumes continue to apply.

## 2.4 Storage

| OCI Resource | Pricing Category |
|---|---|
| Boot Volumes and Block Volumes | Paid |
| Block Volume Backups and Clones | Paid |
| Object Storage | Paid (20 GB Always Free allowance) |
| File Storage (FSS / NFS) | Paid |

## 2.5 Security and Secrets

| OCI Resource | Pricing Category |
|---|---|
| OCI Vault (Software-Protected Keys and Secrets) | Free (subject to Always Free limits) |
| OCI Vault (HSM-Protected Keys) | Paid |
| OCI Bastion Service | Free |

**Note:** OCI Bastion provides a secure access gateway for SSH connections and port forwarding into private subnets without an additional Bastion service charge.

## 2.6 Traffic and Data Transfer

| Traffic Type | Pricing Category |
|---|---|
| Inbound Traffic | Free |
| Intra-Region / Intra-VCN Traffic | Free (within the same region) |
| Internet Outbound Traffic | First 10 TB per month free |
| Inter-Region (Cross-Region) Egress | Paid |

---

## Summary

- **Usage Reports:** OCI automatically generates daily cost and usage reports in compressed CSV format.
- **FOCUS Reports:** Provides access to specific cost and usage report information.
- **Free Resources:** Several IAM, networking, and security resources are available without additional service charges.
- **Paid Resources:** Compute, storage, operating system licensing, and certain data transfer activities may incur charges.
- **Always Free Allowances:** Some services provide limited free usage, subject to their applicable service limits.

**Key Takeaway:** OCI Cost and Usage Reports help users understand their cloud expenditure, while knowledge of Free and Paid resources helps in planning and controlling cloud infrastructure costs.
