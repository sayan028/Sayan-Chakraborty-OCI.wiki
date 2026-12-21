
# Budgets in Oracle Cloud Infrastructure (OCI)

---

## 1. Introduction

In Oracle Cloud Infrastructure (OCI), **Budgets** is a feature available under Cost Management that helps organisations monitor, manage, and estimate their cloud spending.

A budget can be created for a specific **compartment** or a **cost-tracking tag** by selecting the appropriate option under the Budget Scope settings.

Budgets allow users to define a spending limit for a selected period, usually on a monthly basis. During configuration, users can specify the day of the month from which budget monitoring should begin.

OCI also supports budget alerts. These alerts send customised email notifications to selected recipients whenever actual or forecasted expenditure reaches a configured threshold.

The alert threshold can be defined in two ways:

- **Percentage:** A specified percentage of the total budget.
- **Absolute Amount:** A fixed monetary value.

This helps users identify increasing cloud expenses and take necessary action before exceeding their planned budget.

## 2. Steps to Create a Budget in OCI

### Step 1: Open the Budgets Section

1. Log in to the OCI Console.
2. Open the navigation menu.
3. Navigate to:

   **Navigation Menu → Billing & Cost Management → Cost Management → Budgets**

<img width="1917" height="737" alt="image" src="https://github.com/user-attachments/assets/dec22828-ab5e-4199-83fc-57ba0d51d0f9" />

4. Click **Create Budget** to start the configuration.

<img width="1919" height="622" alt="image" src="https://github.com/user-attachments/assets/1b8b7aec-8f79-473e-a874-08e819184c10" />

### Step 2: Enter Budget Details

Provide the basic information required to create the budget:

- **Name:** Enter a suitable name to identify the budget.
- **Description:** Add a short explanation of the budget's purpose.

<img width="1052" height="280" alt="image" src="https://github.com/user-attachments/assets/587b5659-6879-49f8-986d-b3fd9b8e9f31" />

### Step 3: Select the Budget Scope

Choose the resource scope for which you want to monitor spending.

The budget can be associated with either:

- **Compartment:** Tracks expenditure for the selected compartment.
- **Cost-Tracking Tag:** Monitors expenditure associated with the selected cost-tracking tag.

Select the appropriate scope according to your requirements.

<img width="1146" height="462" alt="image" src="https://github.com/user-attachments/assets/29294ba5-f9a8-4f22-98b3-8af66c9ca0e8" />

### Step 4: Configure the Budget Schedule and Amount

Enter the budget monitoring details:

- **Schedule:** Select the period for which the budget should be monitored.
- **Budget Amount:** Specify the maximum planned spending amount. In this example, the currency is SGD.
- **Day of the Month:** Choose the date on which budget processing should begin.

<img width="1002" height="330" alt="image" src="https://github.com/user-attachments/assets/30c9d00a-cf94-4325-9ff4-688fa8be0afe" />

### Step 5: Set Up Budget Alert Rules

OCI provides an option to configure alert rules for monitoring expenditure.

This configuration is optional. You can define alert conditions based on spending thresholds so that notifications are generated when the specified limits are reached.

<img width="1167" height="511" alt="image" src="https://github.com/user-attachments/assets/22f512a2-8777-44c5-9666-749a62a39e74" />

### Step 6: Configure Email Notifications

Provide the notification details:

- **Email Recipients:** Enter the email addresses of the people who should receive budget alerts.
- **Email Message:** Add a customised message for the notification.

After entering the required information, click **Create** to complete the budget configuration.

<img width="1503" height="388" alt="image" src="https://github.com/user-attachments/assets/69f3aca1-1bec-4297-ae30-386a1d19bbef" />

<img width="1625" height="560" alt="image" src="https://github.com/user-attachments/assets/fa73df15-37bf-43a1-95c7-0bc0719756ad" />

## 3. Summary

- **Budgets:** Helps monitor and forecast cloud expenditure in OCI.
- **Budget Scope:** Defines whether spending is tracked at the compartment level or through a cost-tracking tag.
- **Budget Schedule:** Specifies the monitoring period and processing start day.
- **Budget Amount:** Sets the planned spending limit.
- **Alert Rules:** Defines the spending thresholds that trigger notifications.
- **Email Notifications:** Sends customised budget alerts to the specified recipients.

**Key Takeaway:** OCI Budgets helps users keep track of cloud expenses, monitor spending against planned limits, and receive notifications when actual or forecasted costs reach predefined thresholds.
