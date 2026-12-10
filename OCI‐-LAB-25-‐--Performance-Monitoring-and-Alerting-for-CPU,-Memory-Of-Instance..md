## 1. Introduction

Oracle Cloud Infrastructure (OCI) Monitoring helps administrators observe the performance and resource utilization of cloud resources, including Compute Instances.

By configuring Monitoring Alarms, we can receive notifications whenever CPU or memory utilization crosses a predefined threshold.

This helps administrators identify resource-related issues and take necessary actions before they affect the performance of applications or services.

In this lab, we will configure two alarms:

- **CPU Utilization Alarm:** A typical threshold is 75%.
- **Memory Utilization Alarm:** A typical threshold is 75%.

We will also learn how to increase the Compute Instance configuration by adjusting the number of OCPUs or the amount of memory when high utilization continues.

---

## 2. Accessing Alarm Creation

OCI provides different ways to open the alarm creation page.

### Method 1: Through Observability & Management

Follow the navigation path:

```text
OCI Console
   → Navigation Menu
   → Observability & Management
   → Monitoring
   → Alarm Definitions
   → Create Alarm
```

Select **Create Alarm** to begin configuring a new alarm.

<img width="1910" height="760" alt="image" src="https://github.com/user-attachments/assets/c2aa1906-1d0a-4731-904c-33f828a71dc0" />
<img width="1242" height="597" alt="image" src="https://github.com/user-attachments/assets/d4242ba1-7834-4eb6-8fbe-9d0276550e75" />

### Method 2: Through Compute Instance Monitoring

You can also start the alarm configuration directly from the Compute Instance details page.

Follow this navigation path:

```text
OCI Console
   → Compute
   → Instances
   → Select Instance (Example: bastion-server)
   → Monitoring
   → CPU / Memory Utilization
   → Actions
```

From the Monitoring section, use the available Actions option to initiate alarm creation for the required metric.

<img width="1872" height="767" alt="image" src="https://github.com/user-attachments/assets/d9b758a8-3883-449a-9e7f-3aeb71936ef2" />

---

## 3. Creating an Alarm for CPU Utilization

For this lab, we will configure a CPU utilization alarm with a threshold of **75%**.

This means the alarm will be triggered when CPU utilization satisfies the configured condition.

### Step 1: Enter Alarm Information

Provide the following details:

- **Alarm Name:** Enter a suitable name for identifying the alarm.
- **Alarm Summary:** Add a short description explaining the purpose of the alarm.

Example:

```text
Alarm Name: High-CPU-Utilization
Alarm Summary: Monitors CPU usage of the Compute Instance.
```

<img width="1063" height="287" alt="image" src="https://github.com/user-attachments/assets/b6df630b-23cb-4921-894d-73948efd650f" />

### Step 2: Select Creation Mode

Choose the preferred alarm creation mode.

For this lab, select:

```text
Basic Mode
```

Basic Mode provides a simplified interface for configuring alarm conditions.

<img width="1608" height="201" alt="image" src="https://github.com/user-attachments/assets/52ea15b1-a56b-402f-b2f6-8c6357cdb3de" />

### Step 3: Configure Metric Description

Under the Metric Description section, select the required values:

- **Compartment:** Select the Compute compartment containing the instance.
- **Interval:** Choose the metric evaluation interval.

These settings determine the resource scope and the time period used for evaluating the metric.

<img width="895" height="557" alt="image" src="https://github.com/user-attachments/assets/215b331d-8f27-4309-8a32-402347a5d88c" />

### Step 4: Define the Trigger Rule

Configure the trigger condition using the available fields:

| Field | Purpose |
|---|---|
| Operator | Defines how the metric is compared with the threshold |
| Value | Specifies the CPU utilization threshold |
| Trigger Delay Minutes | Defines how long the condition must persist before triggering |
| Alarm Severity | Specifies the importance level of the alarm |
| Alarm Body | Provides the notification message |

For this example, configure the threshold value as:

```text
75
```

Select the appropriate comparison operator and other required settings.

<img width="1362" height="605" alt="image" src="https://github.com/user-attachments/assets/51b8145d-beea-4923-9d11-6337167bfccc" />

### Step 5: Add Additional Trigger Rules (Optional)

If you need to monitor more than one condition, use the **Add Additional Trigger Rule** option.

After completing the required trigger configuration, click **Next**.

<img width="383" height="120" alt="image" src="https://github.com/user-attachments/assets/6eaaaa1a-561f-40fd-83d1-8a6e108ed2d5" />

### Step 6: Configure Alarm Notifications

On the Define Alarm Notifications page, locate the Destination section.

Provide the following information:

- **Destination Service:** Select the notification service.
- **Compartment:** Choose the compartment where the notification topic is available.
- **Notification Subject:** Enter a suitable subject for the alert message.

This configuration connects the alarm with the notification topic so that messages can be delivered to its subscriptions.

<img width="1455" height="571" alt="image" src="https://github.com/user-attachments/assets/5762d75e-331b-4334-a076-c8f549280d4e" />

### Step 7: Configure Message Grouping

Under the Message Grouping section, select:

```text
Group notifications across metric streams
```

This option provides alarm-level notification grouping.

When multiple metric streams trigger the alarm at the same time, OCI sends one grouped notification instead of sending a separate notification for every triggering metric stream.

<img width="551" height="266" alt="image" src="https://github.com/user-attachments/assets/469f9db9-ffd8-4fad-851a-fd033af22310" />

### Step 8: Enable the Alarm

Enable the alarm using the available option.

After enabling it, click **Next** to continue.

<img width="668" height="130" alt="image" src="https://github.com/user-attachments/assets/0cdf7fb0-c1b4-4707-b596-3667df2e2c0a" />
<img width="1883" height="82" alt="image" src="https://github.com/user-attachments/assets/efe63479-6c69-4b27-8efe-85a6bf90b381" />

### Step 9: Review and Create

Review all the configured alarm details.

Verify the metric, threshold, notification destination, and other settings.

If everything is correct, click **Create**.

<img width="1890" height="66" alt="image" src="https://github.com/user-attachments/assets/9ff5189a-46cf-4a41-847b-ae3062497cbe" />

The CPU utilization alarm is now configured.

<img width="1607" height="762" alt="image" src="https://github.com/user-attachments/assets/18a915c4-e676-45b3-90b1-a97d6a012c1f" />
<img width="1612" height="523" alt="image" src="https://github.com/user-attachments/assets/d3955fba-5420-4990-9c8c-68334a280411" />

---

## 4. Creating an Alarm for Memory Utilization

Similar to CPU monitoring, we can configure an alarm to track memory usage on a Compute Instance.

For this lab, we will use a typical memory utilization threshold of **75%**.
<img width="1897" height="772" alt="image" src="https://github.com/user-attachments/assets/c2313292-5365-4c36-9ee9-53f13aa903a5" />

### Step 1: Enter Alarm Information

Provide the alarm details:

```text
Alarm Name: High-Memory-Utilization-alert
Alarm Summary: Monitors memory usage of the Compute Instance.
```
<img width="1070" height="285" alt="image" src="https://github.com/user-attachments/assets/ce0c2cf6-910d-4929-ac12-5960602b450f" />

### Step 2: Select Creation Mode

Choose:

```text
Basic Mode
```

<img width="1632" height="193" alt="image" src="https://github.com/user-attachments/assets/fc40f7c6-148d-4046-b2e1-3fc6da23f559" />

### Step 3: Configure Metric Description

Under Metric Description, select:

- **Compartment:** Choose the compartment containing the Compute Instance.
- **Interval:** Select the required metric evaluation interval.

<img width="871" height="556" alt="image" src="https://github.com/user-attachments/assets/3d2cf5f9-1077-4dc2-b443-0a8b651797ee" />

### Step 4: Set the Memory Trigger Rule

Configure the trigger rule using the available options:

- Operator
- Value
- Trigger Delay Minutes
- Alarm Severity
- Alarm Body

For this lab, enter the threshold value:

```text
75
```

Choose the appropriate operator and configure the remaining fields.

<img width="1132" height="527" alt="image" src="https://github.com/user-attachments/assets/cba07556-7a74-4393-9b12-a41f264c9089" />

### Step 5: Add Additional Trigger Rules (Optional)

If required, use **Add Additional Trigger Rule** to include further conditions.

Once the configuration is complete, click **Next**.

<img width="383" height="120" alt="image" src="https://github.com/user-attachments/assets/adc97ca0-bd2e-4897-8bed-047e462b4383" />
<img width="1890" height="90" alt="image" src="https://github.com/user-attachments/assets/ff6045fc-69e3-4062-a36b-8e50208df5a0" />

### Step 6: Define Alarm Notifications

Under the Destination section, select:

- **Destination Service**
- **Compartment** where the notification topic is created
- **Notification Subject**

This allows the alarm to send notifications through the selected notification destination.

<img width="1042" height="582" alt="image" src="https://github.com/user-attachments/assets/c89d98a0-7b36-446e-beac-f2c35c013e08" />

### Step 7: Configure Message Grouping

Select:

```text
Group notifications across metric streams
```

This groups multiple metric-stream notifications into one alarm-level notification when the relevant conditions occur together.

<img width="551" height="266" alt="image" src="https://github.com/user-attachments/assets/e4fcc8c8-02a0-4b8f-9d61-2b682aa1596d" />

### Step 8: Enable the Alarm

Enable the alarm and click **Next**.

<img width="668" height="130" alt="image" src="https://github.com/user-attachments/assets/a71bca41-2603-4afa-bb44-9f883c38a61b" />
<img width="1883" height="82" alt="image" src="https://github.com/user-attachments/assets/fbda1fc5-36c3-4147-8fce-492c46942ac1" />

### Step 9: Review and Create

Check the configuration and confirm that the memory threshold and notification settings are correct.

Click **Create** to finish the process.

<img width="1890" height="66" alt="image" src="https://github.com/user-attachments/assets/ef7a04f7-7650-4671-bf7e-b60208d0b403" />

The memory utilization alarm has now been configured.

<img width="1616" height="767" alt="image" src="https://github.com/user-attachments/assets/236bb2b3-3231-4c99-bd53-415fa7d98583" />
<img width="1597" height="566" alt="image" src="https://github.com/user-attachments/assets/d4d538c5-80c0-455c-beca-5bd4c817add7" />

---

## 5. What to Do When High CPU or Memory Utilization Alerts Are Received?

After receiving a high-utilization notification, the first step is to examine the corresponding resource metrics.

Do not immediately increase the Compute Instance configuration without checking the actual resource usage.

Follow this approach:

1. Open the Compute Instance monitoring graphs.
2. Examine the CPU or memory utilization pattern.
3. Check whether the high usage is temporary or continues over time.
4. If utilization returns to normal, continue monitoring.
5. If high utilization persists, consider increasing the instance resources.

Depending on the requirement, we can increase:

- Number of OCPUs
- Amount of Memory

This process is performed by modifying the Compute Instance shape configuration.

---

## 6. Increasing OCPUs or Memory of a Compute Instance

When an instance continuously experiences high CPU or memory utilization, increasing its allocated resources may help improve performance.

For this lab, we will use the Compute Instance editing option to modify the configuration.

### Step 1: Open the Compute Instance

Follow this navigation path:

```text
OCI Console
   → Navigation Menu
   → Compute
   → Instances
   → Select Instance (Example: bastion-server)
   → Actions
   → More Actions
   → Edit
```

This will open the Edit Instance page.

### Step 2: Locate the Shape Configuration

Scroll down the Edit Instance page until you reach the **Shape Name** section.

Click the **Expand** button to view the available shape configuration options.

<img width="1470" height="292" alt="image" src="https://github.com/user-attachments/assets/578e6f1d-93d5-497f-b04e-93cbf0cefda1" />

### Step 3: Increase CPU or Memory

Modify the required resource allocation according to the workload.

You can adjust:

- **Number of OCPUs:** Increase the processing capacity.
- **Amount of Memory:** Allocate additional RAM to the instance.

Choose values based on the application's requirements and the supported limits of the selected Compute shape.

<img width="1425" height="582" alt="image" src="https://github.com/user-attachments/assets/b9f22055-df66-41d0-89d8-256bbdee8bae" />
<img width="1045" height="196" alt="image" src="https://github.com/user-attachments/assets/db3add5b-84f0-4364-ad5b-bf3d0d0eb857" />

### Step 4: Save the Changes

After updating the required configuration, click:

```text
Save Changes
```
<img width="402" height="83" alt="image" src="https://github.com/user-attachments/assets/75cfd741-80f4-4a21-989b-d25cc442cf3d" />

OCI may prompt you to reboot the instance to apply the updated configuration.

If the reboot confirmation appears, review the prompt and select:

```text
Reboot Instance
```

<img width="1477" height="898" alt="image" src="https://github.com/user-attachments/assets/8e3ffce7-033c-40e4-8926-76b3f5609fc5" />

**Important:** Rebooting an instance can temporarily interrupt running applications and services. Plan the change accordingly and ensure that important workloads are protected before proceeding.

---

## 7. CPU and Memory Alarm Configuration Summary

| Parameter | CPU Alarm | Memory Alarm |
|---|---|---|
| Alarm Name | High-CPU-Utilization | High-Memory-Utilization |
| Metric | CPU Utilization | Memory Utilization |
| Typical Threshold | 75% | 75% |
| Creation Mode | Basic Mode | Basic Mode |
| Notification Destination | OCI Notifications Topic | OCI Notifications Topic |
| Message Grouping | Group across metric streams | Group across metric streams |

**Note:** The 75% CPU and 75% memory values are example thresholds used in this lab. Actual thresholds should be selected according to workload requirements. Memory metrics also depend on the availability and configuration of the required monitoring metric source.

---

## 8. Lab Summary

In this lab, we learned how to monitor the performance of OCI Compute Instances and configure alarms for high resource utilization.

The activities covered include:

1. Opening the OCI Monitoring Alarm Definitions page.
2. Creating alarms through Compute Instance Monitoring.
3. Configuring a CPU utilization alarm with a 75% threshold.
4. Creating a memory utilization alarm with an 75% threshold.
5. Setting alarm trigger conditions and severity.
6. Connecting alarms to OCI Notifications topics.
7. Configuring message grouping.
8. Enabling and creating alarms.
9. Investigating high CPU and memory utilization.
10. Increasing OCPUs or memory when additional resources are required.

## 9. Learning Outcomes

After completing this lab, you should be able to:

- Monitor CPU and memory utilization of OCI Compute Instances.
- Understand the purpose of OCI Monitoring Alarms.
- Configure alarm thresholds and trigger rules.
- Connect Monitoring Alarms with OCI Notifications.
- Understand alarm-level message grouping.
- Identify instances experiencing sustained high resource utilization.
- Modify Compute Instance resources by increasing OCPUs or memory.

---
