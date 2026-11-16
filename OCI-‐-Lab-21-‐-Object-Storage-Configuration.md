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

*[Insert Screenshot: Block Volume Cost Comparison]*

**Object Storage – Archive Tier (200 GB)**

*[Insert Screenshot: Archive Storage Cost Comparison]*

**Object Storage – Infrequent Access Tier (200 GB)**

*[Insert Screenshot: Infrequent Access Storage Cost Comparison]*

**Object Storage – Standard Tier (200 GB)**

*[Insert Screenshot: Standard Storage Cost Comparison]*

---

## 2. Bucket Creation

In this section, we will create a new Object Storage bucket in Oracle Cloud Infrastructure.

### Step 1: Open the Buckets Page

Navigate to the Buckets section using the following path:

```text
Navigation Menu > Storage > Object Storage & Archive Storage > Buckets
```

*[Insert Screenshot: OCI Navigation to Object Storage Buckets]*

### Step 2: Start Bucket Creation

On the Buckets page, click **Create Bucket** to open the bucket configuration form.

*[Insert Screenshot: Create Bucket Option]*

### Step 3: Enter the Bucket Name

On the Create Bucket page, provide the following bucket name:

```text
sample-bucket-11
```

*[Insert Screenshot: Entering Bucket Name]*

### Step 4: Choose the Bucket Scope

Select the required **Bucket Scope**, which determines where the bucket name must be unique.

*[Insert Screenshot: Bucket Scope Selection]*

OCI provides the following scope options:

- **Namespace:** This is the default option. A bucket name must be unique within the owning Object Storage namespace. Another tenancy can use the same bucket name in its own namespace.

  To find your namespace, open the tenancy details and locate the **Object Storage Namespace** field.

- **Region:** With this option, the bucket name is unique within the selected region across tenancies.

### Step 5: Select the Default Storage Tier

Choose the appropriate storage tier based on how frequently you expect to access the stored objects.

*[Insert Screenshot: Default Storage Tier Selection]*

The available storage tiers include:

- **Standard:** Suitable for frequently accessed data that needs to be retrieved quickly.
- **Archive:** Intended for data that is rarely accessed but needs to be retained for a longer period.

### Step 6: Configure Auto-Tiering

When the Standard storage tier is selected, OCI provides an option to enable **Auto-Tiering**.

Enable this option if you want OCI to automatically move objects that are accessed less frequently from Standard storage to a lower-cost storage tier.

*[Insert Screenshot: Auto-Tiering Configuration]*

*[Insert Screenshot: Auto-Tiering Enabled]*

### Step 7: Enable Object Versioning

Enable **Object Versioning** if you want OCI to maintain different versions of an object.

Versioning helps preserve previous object versions when:

- A new object is uploaded.
- An existing object is overwritten.
- An object is deleted.

*[Insert Screenshot: Object Versioning Option]*

### Step 8: Enable Object Events

Enable **Emit Object Events** if you want to use OCI Events Service to trigger automation when object-related changes occur.

*[Insert Screenshot: Emit Object Events Configuration]*

### Step 9: Configure Uncommitted Multipart Upload Cleanup

Enable **Uncommitted Multipart Uploads Cleanup** to configure automatic cleanup of incomplete multipart uploads.

Multipart uploads divide large files into smaller parts during the upload process. If an upload is not completed, the cleanup configuration can remove uncommitted uploads older than seven days.

*[Insert Screenshot: Uncommitted Multipart Upload Cleanup]*

### Step 10: Review Encryption Settings

Select the required **Encryption** configuration for the bucket.

*[Insert Screenshot: Encryption Configuration]*

### Step 11: Create the Bucket

After reviewing all the selected settings, click **Create Bucket** at the bottom of the page.

*[Insert Screenshot: Final Create Bucket Button]*

### Step 12: Verify Bucket Creation

Once the operation is complete, the newly created bucket should appear in the Buckets list.

Our bucket name is:

```text
sample-bucket-11
```

*[Insert Screenshot: Successfully Created Bucket]*

---

## 3. Uploading Objects

After creating the bucket, we can upload files into it.

### Step 1: Open the Objects Section

Open the newly created bucket and navigate to its Objects section.

```text
Bucket Details (sample-bucket-11) > Objects
```

*[Insert Screenshot: Bucket Details – Objects Section]*

### Step 2: Start Uploading

Click **Upload Objects** to open the upload window.

*[Insert Screenshot: Upload Objects Button]*

### Step 3: Enter an Object Name Prefix

On the Upload Objects page, you can provide an **Object Name Prefix**.

This field is optional, but it can help organize uploaded objects by adding a common prefix to their names.

*[Insert Screenshot: Object Name Prefix Field]*

### Step 4: Select the Storage Tier

Choose the storage tier that should be used for the uploaded objects.

*[Insert Screenshot: Upload Storage Tier Selection]*

The available options are:

- **Standard:** For frequently accessed objects.
- **Infrequent Access:** For objects accessed occasionally but which should remain immediately available when required.
- **Archive:** For objects that are rarely accessed and retained for long-term storage.

### Step 5: Select Files from Your Computer

Choose the files you want to upload from your computer. You can select more than one file.

After selecting the required files, click **Next**.

*[Insert Screenshot: Selecting Files for Upload]*

*[Insert Screenshot: Selected Files]*

### Step 6: Review and Upload

Review the selected files and upload settings.

If everything is correct, click **Upload Objects**.

*[Insert Screenshot: Review Upload Details]*

### Step 7: Complete the Upload

Wait until the selected files have finished uploading. Once the upload process is complete, click **Close**.

*[Insert Screenshot: Upload Completed]*

### Step 8: Verify Uploaded Objects

Return to the Objects section of the bucket.

You should now be able to see the uploaded files in the object list. If you provided an object name prefix, you will also notice that the prefix appears before the object name.

*[Insert Screenshot: Uploaded Objects Displayed in Bucket]*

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

*[Insert Screenshot: Bucket Management Section]*

### Step 2: Create a Pre-Authenticated Request

Locate and click **Create Pre-Authenticated Request**.

*[Insert Screenshot: Create Pre-Authenticated Request Button]*

### Step 3: Enter a Request Name

On the Create Pre-Authenticated Request page, provide a suitable name for the request.

*[Insert Screenshot: PAR Name Configuration]*

### Step 4: Select the Request Target

Choose the **Pre-Authenticated Request Target**.

If you select **Object** as the target, you will also need to specify the particular object for which access is being provided.

*[Insert Screenshot: PAR Target Selection]*

### Step 5: Configure Access Type and Expiration

Select the required **Access Type** and configure the **Expiration** date and time for the request.

*[Insert Screenshot: PAR Access Type and Expiration Settings]*

### Step 6: Create the Request

After checking the selected options, click **Create Pre-Authenticated Request**.

*[Insert Screenshot: Create PAR Confirmation]*

### Step 7: Copy the PAR URL

After the request is created, OCI displays the Pre-Authenticated Request details page.

Copy the **Pre-Authenticated Request URL** and save it somewhere secure. The URL is displayed at creation time and will not be shown again in the same way.

After copying it, click **Close**.

*[Insert Screenshot: Copy Pre-Authenticated Request URL]*

### Step 8: Test the PAR URL

Paste the copied URL into a web browser.

If the request is valid and has the required permissions, the associated object should open in the browser.

*[Insert Screenshot: Object Opened Using PAR URL]*

**Important:** A PAR URL acts as a bearer credential. Anyone who obtains the URL may be able to use the permissions it grants until it expires or is revoked. Do not share it publicly unless that is intended.

---

## 6. Creating Lifecycle Policy Rules

Lifecycle policies help automate the management of objects stored in a bucket. They can be used to perform configured actions on objects after a specified period.

### Step 1: Open the Policies Section

From the bucket details page, navigate to the **Policies** section.

*[Insert Screenshot: Bucket Policies Section]*

### Step 2: Start Creating a Lifecycle Rule

Scroll to the **Lifecycle Policy Rules** area and click **Create Rule**.

*[Insert Screenshot: Create Lifecycle Rule Button]*

### Step 3: Check IAM Policy Permissions

While opening the Create Lifecycle Rule page, OCI may display a notification indicating that IAM policy statements are missing.

If this message appears, you may see options such as:

- **Try to Add Statements**
- **Copy Statements to Clipboard**

If the automatic option does not work, the required policy can be added manually by an administrator with the appropriate permissions.

In the reference lab, the following policy statement was used:

```text
Allow service objectstorage-us-ashburn-1 to manage object-family in tenancy
```

The policy was added at the root compartment level.

*[Insert Screenshot: IAM Policy Permission Warning]*

*[Insert Screenshot: Adding the IAM Policy Statement]*

**Note:** The service principal shown above is specific to the reference environment. Check the correct Object Storage service principal and required permissions for your own tenancy and region before using a policy statement.

### Step 4: Verify the IAM Policy

After adding the required IAM policy, return to the bucket's Lifecycle Policy Rules section and try creating the rule again.

The missing-policy notification should no longer appear if the required permissions have been configured correctly.

*[Insert Screenshot: Lifecycle Rule Page After Policy Configuration]*

### Step 5: Enter the Rule Name

Provide a suitable name for the lifecycle rule.

*[Insert Screenshot: Lifecycle Rule Name]*

### Step 6: Select the Target

Choose the target to which the lifecycle rule should apply.

*[Insert Screenshot: Lifecycle Rule Target Selection]*

### Step 7: Choose the Lifecycle Action

Select the required **Lifecycle Action** from the available options.

*[Insert Screenshot: Lifecycle Action Selection]*

### Step 8: Configure the Number of Days

Enter the required number of days for the selected lifecycle action and click **Create Rule**.

*[Insert Screenshot: Number of Days and Create Rule]*

### Step 9: Manage an Existing Lifecycle Rule

If you need to modify or manage a lifecycle rule later, open its **Actions** menu (three-dot menu).

From there, select the relevant management option, such as **Edit Rule**, or use the available options to disable or delete the rule.

*[Insert Screenshot: Lifecycle Rule Actions Menu]*

---

## 7. Creating Retention Rules

Retention Rules help protect objects from modification or deletion for a specified period.

When a retention rule is active, operations such as updating, overwriting, or deleting protected objects and their metadata may be restricted. Deleting the bucket can also be prevented while protected objects remain.

### Important: Object Versioning and Retention Rules

If Object Versioning is enabled on the bucket (`BucketVersioningEnabled`), the reference lab indicates that a retention rule cannot be created in that state.

To proceed, open the bucket details page and use the **Suspend** option for Object Versioning. If required, versioning can be enabled again from the same section.

*[Insert Screenshot: Suspending Object Versioning]*

*[Insert Screenshot: Object Versioning Status]*

### Step 1: Open the Policies Section

Go to the bucket details page and select **Policies**.

*[Insert Screenshot: Bucket Policies Section]*

### Step 2: Locate Retention Rules

Scroll down to the **Retention Rules** section and click **Create Rule**.

*[Insert Screenshot: Create Retention Rule Option]*

### Step 3: Enter the Retention Rule Name

On the Create Retention Rule page, enter a suitable name for the rule.

*[Insert Screenshot: Retention Rule Name]*

### Step 4: Select the Retention Rule Type

Choose the required **Retention Rule Type**.

*[Insert Screenshot: Retention Rule Type Selection]*

OCI provides the following types:

- **Time-bound:** Prevents object modification for the retention period specified during configuration.
- **Indefinite:** Keeps objects protected from modification until the retention rule is deleted.

### Step 5: Configure the Retention Duration

If you select **Time-bound**, specify the required retention duration using the available Days or Years option.

*[Insert Screenshot: Retention Duration Configuration]*

### Step 6: Understand Retention Rule Lock

Be very careful before enabling **Retention Rule Lock**.

Once a retention rule is locked, its configuration becomes highly restrictive. The retention duration can only be increased, and the locked rule cannot simply be removed through the normal rule-management process.

The reference lab highlights that removing a locked rule may require deleting the bucket. However, a bucket must be empty before it can be deleted. Protected objects may remain undeletable until their retention period expires.

Therefore, carefully review the retention settings before locking a rule.

*[Insert Screenshot: Retention Rule Lock Configuration]*

### Step 7: Create the Retention Rule

After reviewing the rule type, duration, and lock settings, click **Create Rule**.

*[Insert Screenshot: Create Retention Rule Button]*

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