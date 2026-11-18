## 1. Introduction to Object Storage

Data can generally be classified into two categories: **Structured Data** and **Unstructured Data**.

### Structured Data

Structured data is information arranged in a predefined format, where each field follows a specific structure. Examples include:

- Customer Relationship Management (CRM) records
- Online transaction details
- Stock market data

### Unstructured Data

Unstructured data does not follow a fixed format or predefined structure. It can include different types of files, such as:

- Images
- Audio files
- Videos
- Documents
- Other file formats

Unlike structured data, unstructured files cannot always be searched by their actual content using traditional database queries. This type of information represents a significant portion of the data stored by many organizations.

Storing large amounts of unstructured data using Block Storage can become expensive. For this purpose, cloud providers offer **Object Storage**, also known as object-based storage.

Object Storage is designed to provide scalable and cost-effective storage for large volumes of data. It is commonly used for backups, archiving, and storing information that does not require frequent updates.

For example, an organization may retain old patient records for future research, even though those records are not actively used.

The main difference between Block Storage and Object Storage is how the data is maintained:

- **Block Storage:** Data is divided into fixed-size blocks.
- **Object Storage:** Data is stored as individual objects inside containers called buckets.

A **Bucket** is a logical container used to organize and store objects in OCI Object Storage.

### Cost Comparison: Block Volume vs Object Storage

The following screenshots illustrate the cost differences between a 200 GB Block Volume with Ultra High Performance and 200 GB of Object Storage using different storage tiers.

**Block Volume – 200 GB with Ultra High Performance**

<img width="1791" height="205" alt="image" src="https://github.com/user-attachments/assets/e0eb50be-9246-4a40-bb86-31485c11635e" />

**Object Storage – Archive Tier (200 GB)**

<img width="1786" height="247" alt="image" src="https://github.com/user-attachments/assets/5e5494fb-1458-4d60-977a-4039e68cf784" />

**Object Storage – Infrequent Access Tier (200 GB)**

<img width="1791" height="445" alt="image" src="https://github.com/user-attachments/assets/c03a24df-010d-45b5-976e-89ce4ec1b4c4" />

**Object Storage – Standard Tier (200 GB)**

<img width="1797" height="385" alt="image" src="https://github.com/user-attachments/assets/a108c241-e91c-4065-8364-892ad4804410" />

---

## 2. Bucket Creation

In this section, we will create a new Object Storage bucket in Oracle Cloud Infrastructure.

### Step 1: Open the Buckets Page

Navigate to the Buckets section using the following path:

```text
Navigation Menu > Storage > Object Storage & Archive Storage > Buckets
```

<img width="1165" height="488" alt="image" src="https://github.com/user-attachments/assets/1a012d58-a978-471a-bfa6-09e3023868c0" />

### Step 2: Start Bucket Creation

On the Buckets page, click **Create Bucket** to open the bucket configuration form.

<img width="997" height="349" alt="image" src="https://github.com/user-attachments/assets/64550fcf-0b83-4243-86e7-fd90c39ac9b9" />

### Step 3: Enter the Bucket Name

On the Create Bucket page, provide the following bucket name:

```text
sample-bucket
```

<img width="897" height="175" alt="image" src="https://github.com/user-attachments/assets/c24c6c9d-36d3-4a0d-96b6-20ac708bba0e" />

### Step 4: Choose the Bucket Scope

Select the required **Bucket Scope**, which determines where the bucket name must be unique.

<img width="977" height="272" alt="image" src="https://github.com/user-attachments/assets/cd09a7db-b1d1-4cca-acff-5707840c59e7" />

OCI provides the following scope options:

- **Namespace:** This is the default option. A bucket name must be unique within the owning Object Storage namespace. Another tenancy can use the same bucket name in its own namespace.

  To find your namespace, open the tenancy details and locate the **Object Storage Namespace** field.

- **Region:** With this option, the bucket name is unique within the selected region across tenancies.

### Step 5: Select the Default Storage Tier

Choose the appropriate storage tier based on how frequently you expect to access the stored objects.

<img width="1003" height="225" alt="image" src="https://github.com/user-attachments/assets/13ace1df-2d61-44d2-9da2-87857ec4dbc9" />

The available storage tiers include:

- **Standard:** Suitable for frequently accessed data that needs to be retrieved quickly.
- **Archive:** Intended for data that is rarely accessed but needs to be retained for a longer period.

### Step 6: Configure Auto-Tiering

When the Standard storage tier is selected, OCI provides an option to enable **Auto-Tiering**.

Enable this option if you want OCI to automatically move objects that are accessed less frequently from Standard storage to a lower-cost storage tier.

<img width="1047" height="198" alt="image" src="https://github.com/user-attachments/assets/4c6c6b5e-f360-4b22-8ec7-ef4eb1b7c0e6" />

<img width="1055" height="202" alt="image" src="https://github.com/user-attachments/assets/d497dea3-a6d6-4000-a6bc-10eb0e7ade66" />

### Step 7: Enable Object Versioning

Enable **Object Versioning** if you want OCI to maintain different versions of an object.

Versioning helps preserve previous object versions when:

- A new object is uploaded.
- An existing object is overwritten.
- An object is deleted.

<img width="906" height="108" alt="image" src="https://github.com/user-attachments/assets/b3cd8b74-196c-4c60-90f6-adb980535823" />

### Step 8: Enable Object Events

* Enable **Emit Object Events** if you want to use OCI Events Service to trigger automation when object-related changes occur.
* As of now, we will **Disable** this option.

<img width="632" height="97" alt="image" src="https://github.com/user-attachments/assets/9d570baf-ac74-464d-a7a5-e004f6eeaaed" />

### Step 9: Configure Uncommitted Multipart Upload Cleanup

Enable **Uncommitted Multipart Uploads Cleanup** to configure automatic cleanup of incomplete multipart uploads.

Multipart uploads divide large files into smaller parts during the upload process. If an upload is not completed, the cleanup configuration can remove uncommitted uploads older than seven days.

<img width="750" height="111" alt="image" src="https://github.com/user-attachments/assets/bf63e13c-2ee8-47eb-bad5-61ce8309de28" />

### Step 10: Review Encryption Settings

Select the required **Encryption** configuration for the bucket.

<img width="1021" height="148" alt="image" src="https://github.com/user-attachments/assets/94ef6aac-ab0e-4dca-846a-3348616270e4" />

### Step 11: Create the Bucket

After reviewing all the selected settings, click **Create Bucket** at the bottom of the page.

<img width="376" height="87" alt="image" src="https://github.com/user-attachments/assets/fab54335-1b56-40d1-902d-e2505bd59ed7" />

### Step 12: Verify Bucket Creation

Once the operation is complete, the newly created bucket should appear in the Buckets list.

Our bucket name is:

```text
sample-bucket
```

<img width="1267" height="442" alt="image" src="https://github.com/user-attachments/assets/1ef11480-4d7f-492c-8b4e-f1d5eaade4e0" />

---

## 3. Uploading Objects

After creating the bucket, we can upload files into it.

### Step 1: Open the Objects Section

Open the newly created bucket and navigate to its Objects section.

```text
Bucket Details (sample-bucket) > Objects
```

<img width="1267" height="557" alt="image" src="https://github.com/user-attachments/assets/6b1e0dcf-3243-4555-b449-f35b8eac699f" />

### Step 2: Start Uploading

Click **Upload Objects** to open the upload window.

<img width="455" height="222" alt="image" src="https://github.com/user-attachments/assets/2388f9f5-bacf-4079-bc7e-7842dc09fa92" />

### Step 3: Enter an Object Name Prefix

On the Upload Objects page, you can provide an **Object Name Prefix**.

This field is optional, but it can help organize uploaded objects by adding a common prefix to their names.

<img width="935" height="247" alt="image" src="https://github.com/user-attachments/assets/33ccfa39-c908-4ac8-96dc-9bd98985e348" />

### Step 4: Select the Storage Tier

Choose the storage tier that should be used for the uploaded objects.

<img width="1003" height="245" alt="image" src="https://github.com/user-attachments/assets/b7981ca1-7279-4d01-8041-f6dac214dca2" />

The available options are:

- **Standard:** For frequently accessed objects.
- **Infrequent Access:** For objects accessed occasionally but which should remain immediately available when required.
- **Archive:** For objects that are rarely accessed and retained for long-term storage.

### Step 5: Select Files from Your Computer

Choose the files you want to upload from your computer. You can select more than one file.

After selecting the required files, click **Next**.

<img width="1492" height="405" alt="image" src="https://github.com/user-attachments/assets/8bfa0fd2-5b46-443c-884a-815d939e835b" />

### Step 6: Review and Upload

Review the selected files and upload settings.

If everything is correct, click **Upload Objects**.

<img width="1197" height="472" alt="image" src="https://github.com/user-attachments/assets/c16bf74e-eb52-4292-806f-054c63869c03" />

### Step 7: Complete the Upload

Wait until the selected files have finished uploading. Once the upload process is complete, click **Close**.

<img width="1210" height="470" alt="image" src="https://github.com/user-attachments/assets/c169495b-9586-4936-b55d-786bfad2ccb8" />

### Step 8: Verify Uploaded Objects

Return to the Objects section of the bucket.

You should now be able to see the uploaded files in the object list. If you provided an object name prefix, you will also notice that the prefix appears before the object name.

<img width="1270" height="567" alt="image" src="https://github.com/user-attachments/assets/14f0517e-b4d6-4bb6-9d12-13481af2a10f" />

---

## 4. Sharing Objects

OCI provides different ways to make objects accessible to other users.

Two methods covered in this lab are:

1. Changing bucket visibility from **Private** to **Public**.
2. Creating a **Pre-Authenticated Request (PAR)**.

### Method 1: Change Bucket Visibility to Public

When a bucket is configured as Public, anonymous users who do not authenticate with OCI can access the data made publicly available through the bucket.

To change the visibility:

1. Open the bucket details page.
2. Click the **Actions** dropdown.
3. Select **Edit Visibility**.
4. Change the visibility setting to **Public**.
5. Click **Update** to save the change.

**Important:** Public visibility allows unauthenticated users to access the bucket's publicly available objects. Use this setting carefully and only when public access is intended.

---

## 5. Creating a Pre-Authenticated Request (PAR)

A Pre-Authenticated Request allows access to an Object Storage bucket or a particular object through a special URL. The URL grants the permissions selected during PAR creation without requiring the recipient to sign in to OCI.

### Step 1: Open the Management Section

Navigate to the bucket details page and select the **Management** section.

<img width="1005" height="456" alt="image" src="https://github.com/user-attachments/assets/03b5bcda-a6a2-46fe-9971-126d25fd13f2" />

### Step 2: Create a Pre-Authenticated Request

Locate and click **Create Pre-Authenticated Request**.

<img width="1005" height="456" alt="image" src="https://github.com/user-attachments/assets/a6d21622-75f6-4b57-871d-9e3cb2fb7568" />

### Step 3: Enter a Request Name

On the Create Pre-Authenticated Request page, provide a suitable name for the request.

<img width="890" height="171" alt="image" src="https://github.com/user-attachments/assets/20b9cdbf-0fbc-46b5-b502-d65ecdf7bb23" />

### Step 4: Select the Request Target

Choose the **Pre-Authenticated Request Target**.

If you select **Object** as the target, you will also need to specify the particular object for which access is being provided.

<img width="1333" height="257" alt="image" src="https://github.com/user-attachments/assets/84addf8f-be9d-42b7-a8ab-d3c63e705eb6" />

### Step 5: Configure Access Type and Expiration

Select the required **Access Type** and configure the **Expiration** date and time for the request.

<img width="888" height="235" alt="image" src="https://github.com/user-attachments/assets/430e6d0e-644b-4791-9c96-05a24e60f8e6" />

### Step 6: Create the Request

After checking the selected options, click **Create Pre-Authenticated Request**.

<img width="532" height="83" alt="image" src="https://github.com/user-attachments/assets/b21ae548-28f6-4959-9775-86c99db844d5" />

### Step 7: Copy the PAR URL

After the request is created, OCI displays the Pre-Authenticated Request details page.

Copy the **Pre-Authenticated Request URL** and save it somewhere secure. The URL is displayed at creation time and will not be shown again in the same way.

After copying it, click **Close**.

<img width="974" height="481" alt="image" src="https://github.com/user-attachments/assets/4a9bcd4c-37fa-4a9d-9e1a-496adf9a316b" />

### Step 8: Test the PAR URL

Paste the copied URL into a web browser.

If the request is valid and has the required permissions, the associated object should open in the browser.

<img width="1523" height="767" alt="image" src="https://github.com/user-attachments/assets/044f906a-ce6d-42ab-8f14-268acc556c07" />

**Important:** A PAR URL acts as a bearer credential. Anyone who obtains the URL may be able to use the permissions it grants until it expires or is revoked. Do not share it publicly unless that is intended.

---

## 6. Creating Lifecycle Policy Rules

Lifecycle policies help automate the management of objects stored in a bucket. They can be used to perform configured actions on objects after a specified period.

### Step 1: Open the Policies Section

From the bucket details page, navigate to the **Policies** section.

<img width="998" height="482" alt="image" src="https://github.com/user-attachments/assets/79937f5a-2746-4db5-b924-0713c2b38384" />

### Step 2: Start Creating a Lifecycle Rule

Scroll to the **Lifecycle Policy Rules** area and click **Create Rule**.

<img width="998" height="482" alt="image" src="https://github.com/user-attachments/assets/3b4162bc-c66c-4e06-a4cd-e1dcc45e3281" />

### Step 3: Check IAM Policy Permissions

While opening the Create Lifecycle Rule page, OCI may display a notification indicating that IAM policy statements are missing.

If this message appears, you may see options such as:

- **Try to Add Statements**
- **Copy Statements to Clipboard**

If the automatic option does not work, the required policy can be added manually by an administrator with the appropriate permissions.

<img width="1012" height="416" alt="image" src="https://github.com/user-attachments/assets/fd5a5280-f8ab-4515-a9bf-5f32408fe3ed" />
<img width="1512" height="611" alt="image" src="https://github.com/user-attachments/assets/2357a815-a82f-4db2-bd23-27e837ee2c1e" />

**Note:** The service principal shown above is specific to the reference environment. Check the correct Object Storage service principal and required permissions for your own tenancy and region before using a policy statement.

### Step 4: Verify the IAM Policy

After adding the required IAM policy, return to the bucket's Lifecycle Policy Rules section and try creating the rule again.

The missing-policy notification should no longer appear if the required permissions have been configured correctly.

<img width="1497" height="590" alt="image" src="https://github.com/user-attachments/assets/5016fb14-ecfd-45fb-8104-86041c7f803b" />

### Step 5: Enter the Rule Name

Provide a suitable name for the lifecycle rule.

<img width="890" height="143" alt="image" src="https://github.com/user-attachments/assets/336166fa-8784-4e89-a5b8-180f5ec17031" />

### Step 6: Select the Target

Choose the target to which the lifecycle rule should apply.

<img width="1612" height="303" alt="image" src="https://github.com/user-attachments/assets/2314d4e7-4e5e-4a3a-8101-be0be3e7ecdf" />

### Step 7: Choose the Lifecycle Action

Select the required **Lifecycle Action** from the available options.

<img width="1011" height="198" alt="image" src="https://github.com/user-attachments/assets/b2ee4bb0-f6e7-4797-a75e-c6338f75f8dd" />

### Step 8: Configure the Number of Days

Enter the required number of days for the selected lifecycle action and click **Create Rule**.

<img width="1206" height="144" alt="image" src="https://github.com/user-attachments/assets/fbbf36da-e7ba-47c4-867b-e83132902723" />

### Step 9: Manage an Existing Lifecycle Rule

If you need to modify or manage a lifecycle rule later, open its **Actions** menu (three-dot menu).

From there, select the relevant management option, such as **Edit Rule**, or use the available options to disable or delete the rule.

<img width="990" height="457" alt="image" src="https://github.com/user-attachments/assets/6121b615-3bcb-49a9-bc73-7ce493b64776" />

---

## 7. Creating Retention Rules

Retention Rules help protect objects from modification or deletion for a specified period.

When a retention rule is active, operations such as updating, overwriting, or deleting protected objects and their metadata may be restricted. Deleting the bucket can also be prevented while protected objects remain.

### Important: Object Versioning and Retention Rules

If Object Versioning is enabled on the bucket (`BucketVersioningEnabled`), the reference lab indicates that a retention rule cannot be created in that state.

To proceed, open the bucket details page and use the **Suspend** option for Object Versioning. If required, versioning can be enabled again from the same section.

<img width="1052" height="486" alt="image" src="https://github.com/user-attachments/assets/3698a813-4320-4d5a-bfe7-7fac7a61a78e" />

<img width="1045" height="514" alt="image" src="https://github.com/user-attachments/assets/e398dcf6-8e7d-4e85-8561-b5ef5a6a5165" />

### Step 1: Open the Policies Section

Go to the bucket details page and select **Policies**.

<img width="1005" height="502" alt="image" src="https://github.com/user-attachments/assets/06a12c0f-6c42-4865-aeda-cd92fd1e87c2" />

### Step 2: Locate Retention Rules

Scroll down to the **Retention Rules** section and click **Create Rule**.

<img width="1005" height="502" alt="image" src="https://github.com/user-attachments/assets/27e2d21c-dfc0-41a1-a773-4c410acc5aa0" />

### Step 3: Enter the Retention Rule Name

On the Create Retention Rule page, enter a suitable name for the rule.

<img width="896" height="175" alt="image" src="https://github.com/user-attachments/assets/b9e55b31-c68d-4eff-ae80-fed5b8d74c85" />

### Step 4: Select the Retention Rule Type

Choose the required **Retention Rule Type**.

<img width="1588" height="190" alt="image" src="https://github.com/user-attachments/assets/b62ea3a0-b02f-4ca0-b0a2-2554a57873c3" />

OCI provides the following types:

- **Time-bound:** Prevents object modification for the retention period specified during configuration.
- **Indefinite:** Keeps objects protected from modification until the retention rule is deleted.

### Step 5: Configure the Retention Duration

If you select **Time-bound**, specify the required retention duration using the available Days or Years option.

<img width="1035" height="311" alt="image" src="https://github.com/user-attachments/assets/29f179f2-925c-4789-9171-74feee962c0a" />

### Step 6: Understand Retention Rule Lock

Be very careful before enabling **Retention Rule Lock**.

Once a retention rule is locked, its configuration becomes highly restrictive. The retention duration can only be increased, and the locked rule cannot simply be removed through the normal rule-management process.

The reference lab highlights that removing a locked rule may require deleting the bucket. However, a bucket must be empty before it can be deleted. Protected objects may remain undeletable until their retention period expires.

Therefore, carefully review the retention settings before locking a rule.

<img width="1017" height="128" alt="image" src="https://github.com/user-attachments/assets/8472e17e-e8f7-4a4c-b6f4-b7a9644eaf7c" />

### Step 7: Create the Retention Rule

After reviewing the rule type, duration, and lock settings, click **Create Rule**.

<img width="1210" height="490" alt="image" src="https://github.com/user-attachments/assets/b2642764-34eb-41c4-9b0e-6b2c154e32b7" />
<img width="1277" height="377" alt="image" src="https://github.com/user-attachments/assets/70e94d18-47f5-4313-9428-cc65de281ccd" />

---

## 8. Conclusion

In this lab, we explored the Object Storage capabilities available in Oracle Cloud Infrastructure and performed several practical configurations.

The key activities covered were:

1. Understanding the difference between Structured Data and Unstructured Data.
2. Comparing Block Volume and Object Storage costs.
3. Creating an Object Storage bucket named `sample-bucket-11`.
4. Selecting bucket scope and storage tier.
5. Configuring Auto-Tiering, Object Versioning, Emit Object Events, and multipart upload cleanup.
6. Uploading objects and organizing them with an object name prefix.
7. Understanding public bucket visibility and Pre-Authenticated Requests.
8. Creating lifecycle policy rules to automate object management.
9. Configuring retention rules to protect objects from modification or deletion.

**Key Learning:** OCI Object Storage provides a scalable way to store and manage unstructured data. Features such as storage tiers, versioning, lifecycle policies, PARs, and retention rules help manage storage costs, access, and data protection.

**Important:** Always review bucket visibility, PAR permissions and expiration, lifecycle actions, and retention settings carefully before applying them to production data.