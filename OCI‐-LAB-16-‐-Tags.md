## Overview

Tags in Oracle Cloud Infrastructure (OCI) help us classify and manage cloud resources such as compute instances, databases, block volumes, and Virtual Cloud Networks (VCNs). A tag contains a namespace, a key, and a value that can be assigned to a resource according to our requirements.

Using tags makes it easier to identify resources, organize cloud environments, track expenses, and apply consistent management practices.

## 1. Components of a Tag

### Tag Namespace

A tag namespace is a container used to group related tag definitions. It helps maintain consistency, avoid naming conflicts, and support access control.

- **Avoiding naming conflicts:** Different teams may use the same key for different purposes. For example, both HR and Finance might use a key named `Project`. Separate namespaces distinguish them as `HR.Project` and `Finance.Project`.
- **Supporting access control:** OCI Identity and Access Management (IAM) policies can use tag namespaces to control who can manage or use tag definitions.
- **Maintaining consistency:** Defined tags can restrict values to an approved list, such as `Dev`, `QA`, or `Prod`. This reduces errors caused by inconsistent entries like `Prd` or `Production`.

### Tag Key

A tag key specifies the attribute or category that we want to assign to a resource. Examples include `Environment`, `Project`, and `Department`.

### Tag Value

A tag value represents the specific information assigned to a tag key. For example, the key `Environment` could have the value `Dev` or `Test`.

## 2. Types of Tags in OCI

### Free-form Tags

Free-form tags are simple key-value pairs that can be added directly to resources. They are useful for quick labeling, temporary information, and informal resource organization.

### Defined Tags

Defined tags are created within a tag namespace before being assigned to resources. They are suitable for standardized tagging, cost allocation, security classification, and automated resource management.

## 3. Benefits and Uses of Tags

- **Cost tracking and billing:** Tags help identify spending associated with particular projects, departments, or environments, making billing reports easier to analyze.
- **IAM-based access control:** Policies can use tag conditions to control resource access. For example, access can be restricted according to an environment tag.
- **Resource organization and automation:** Resources across compartments and regions can be grouped logically. Scripts can use tags to perform bulk operations, such as shutting down temporary instances.
- **Security and compliance:** Tags help identify resources that require additional monitoring or specific security controls, supporting compliance reviews and audits.

## 4. Procedure to Create and Apply Defined Tags

### Step 1: Open Tag Namespaces

Sign in to the OCI Console and navigate to:

`Navigation Menu → Governance & Administration → Tag Namespaces`

<img width="1214" height="490" alt="image" src="https://github.com/user-attachments/assets/b11aeb77-7942-4af3-bc51-916b057b7a3e" />

### Step 2: Create a Tag Namespace

Click **Create tag namespace** to start creating a new namespace.

<img width="1006" height="313" alt="image" src="https://github.com/user-attachments/assets/ed8cd7fc-df35-46a6-9b8f-02509cd92b3f" />

### Step 3: Enter Namespace Details

Select the `root` compartment if you want the namespace to be available across the tenancy, subject to the applicable permissions. Enter the namespace name and its description, then click **Create**.

<img width="1506" height="646" alt="image" src="https://github.com/user-attachments/assets/b82ab577-e24b-4794-8425-6bcd291979f4" />

### Step 4: Open the Namespace

After the namespace has been created, click its name to open the namespace details page.

<img width="1006" height="370" alt="image" src="https://github.com/user-attachments/assets/343d4fb7-cbe7-47af-8e9e-06be53ae5ff8" />

### Step 5: Create a Tag Key Definition

Click **Create tag key definition** to define a new tag key within the selected namespace.

<img width="1014" height="469" alt="image" src="https://github.com/user-attachments/assets/411760c5-3dca-4996-accd-842218abb28a" />

### Step 6: Configure the Tag Key

Enter the required **Tag key** and its **Description**. Enable **Cost-tracking** if you intend to use this tag for cost analysis.

<img width="1210" height="536" alt="image" src="https://github.com/user-attachments/assets/3c33d4a9-6a69-47d3-b4c7-a65d60c2e23b" />

### Step 7: Select the Tag Value Type

Choose one of the available value types based on your requirements.

**Option A: A list of values**

- Select **A list of values**.
- Click **Create**.

This option allows users to select from predefined values, helping maintain consistent tagging.

<img width="1182" height="280" alt="image" src="https://github.com/user-attachments/assets/372f36ba-bbbd-4e6c-99c7-db0a18433b1f" />

**Option B: Static value**

- Select **Static value**.
- Click **Create**.

Use this option when the tag is intended to have a fixed value rather than a selectable list of values.

<img width="1233" height="222" alt="image" src="https://github.com/user-attachments/assets/9658fd35-be8f-4e7a-8cf7-51cdbc53669c" />

## 5. Apply Tags to a Resource

In this example, we will assign a defined tag to an Block Volume.

### Method 1: Using a List of Values

1. Open the required Block Volume in the OCI Console.
2. Locate the **Tags** section and click **Add**.
3. Select the appropriate **Namespace**, **Key**, and **Value**.
4. Click **Add tags** to apply the tag to the volume.

<img width="1021" height="446" alt="image" src="https://github.com/user-attachments/assets/59349291-5107-4c89-9b6b-3f49908f0f1e" />

<img width="958" height="482" alt="image" src="https://github.com/user-attachments/assets/35a2a61e-9e05-45bc-961b-c8a49a2d5dd6" />

### Method 2: Using a Static Value

1. Open the selected resource and go to its **Tags** section.
2. Click **Add**.
3. Choose the required **Namespace** and **Key**.
4. Enter the tag value manually, as supported by the selected tag definition.
5. Click **Add tags** to save the changes.

<img width="965" height="475" alt="image" src="https://github.com/user-attachments/assets/f168814b-84ed-429c-9303-2a13e54dc284" />
<img width="1022" height="508" alt="image" src="https://github.com/user-attachments/assets/3b7be6ab-a4ce-468d-8a12-c44e90d116fa" />

## Conclusion

OCI tags provide a structured way to classify cloud resources and manage them more efficiently. By creating namespaces, defining tag keys, selecting suitable value types, and applying tags to resources, we can improve resource organization, cost visibility, access management, and compliance practices.

