## 1. Introduction

Oracle Cloud Infrastructure (OCI) provides Object Storage to store and manage different types of data, such as documents, images, backup files, scripts, and application data.

We can upload objects to an OCI Object Storage bucket using two methods:

1. OCI Console (Web Interface)
2. OCI Command Line Interface (CLI) from a Linux Compute Instance

In this lab, we will learn how to connect an OCI Object Storage bucket with a Linux Compute Instance using the OCI CLI and API Signing Keys.

Before uploading files, we will also understand how to archive and compress files using Linux commands.

Compressing files before uploading them can reduce storage consumption and network transfer time. However, compression requires additional CPU resources and processing time.

For long-term storage, choosing an appropriate compression method can help reduce storage costs.

## 2. Understanding Archiving vs Compression

Before working with Object Storage, let's understand the difference between archiving and compression.

### A. TAR (Tape Archive)

TAR is a Linux utility used to combine multiple files and directories into a single archive file.

It does not compress files by itself.

Its main purpose is to combine multiple files while maintaining their directory structure, file permissions, and other metadata.

For example, if we have 10 different files, TAR can combine all of them into one archive.

### B. GZIP and BZIP2

GZIP and BZIP2 are compression utilities used to reduce file sizes.

Unlike TAR, these utilities perform actual data compression.

They generally operate on individual files. When used with TAR, they can compress the complete archive containing multiple files and directories.

### Difference Between TAR, GZIP and BZIP2

| Utility | Purpose |
|---|---|
| TAR | Combines multiple files and directories into one archive |
| GZIP | Compresses data with faster execution |
| BZIP2 | Compresses data with generally higher compression ratios but slower execution |

When we execute a normal TAR command, we get a single archive file. Its size is approximately the combined size of the files inside it.

When we use compression options such as `-z` or `-j`, TAR passes the archive through the respective compression utility.

## 3. Different Compression Methods

### A. GZIP Compression (-z)

GZIP is generally faster and consumes less CPU processing time compared to BZIP2.

It is suitable for:

- Regular backups.
- Files that need to be compressed quickly.
- Situations where processing time is important.
- Routine data transfers.

The resulting archive generally uses the `.tar.gz` or `.tgz` extension.

**Create a GZIP-compressed archive:**

```bash
tar -czvf destination-file_20261127.tar.gz source
```

**Extract a GZIP-compressed archive:**

```bash
tar -xzvf destination-file_20261127.tar.gz
```

### B. BZIP2 Compression (-j)

BZIP2 generally provides a better compression ratio than GZIP for many types of data.

However, it usually requires more CPU resources and takes longer to complete the compression process.

It is suitable for:

- Long-term backup storage.
- Large files where storage reduction is important.
- Situations where compression time is less important than storage efficiency.

The resulting archive generally uses the `.tar.bz2` or `.tbz2` extension.

**Create a BZIP2-compressed archive:**

```bash
tar -cjvf destination-file_20261127.tar.bz2 source
```

**Extract a BZIP2-compressed archive:**

```bash
tar -xjvf destination-file_20261127.tar.bz2
```

### TAR Command Flag Reference

| Flag | Description |
|---|---|
| -c | Create a new archive |
| -x | Extract an existing archive |
| -z | Use GZIP compression |
| -j | Use BZIP2 compression |
| -v | Display the files being processed |
| -f | Specify the archive file name |

**Important:** GZIP and BZIP2 are not always guaranteed to produce a smaller file. The compression ratio depends on the type of data. Files that are already compressed, such as JPEG images and ZIP archives, may not become significantly smaller.

## 4. Connecting OCI Object Storage with a Linux Compute Instance

Now we will configure connectivity between an OCI Object Storage bucket and a Linux Compute Instance.

For this purpose, we will use the OCI Command Line Interface (CLI).

The OCI CLI allows us to interact with OCI resources directly from the Linux terminal without accessing the OCI Console every time.

Before uploading objects, we need to install the OCI CLI and configure API authentication.

## 5. OCI CLI Installation

Before installing OCI CLI, we need Python and pip on our Linux Compute Instance.

### Step 1: Install Python 3

Connect to your Linux Compute Instance using SSH.

Execute the following command:

```bash
sudo dnf install python3
```
<img width="1527" height="815" alt="image" src="https://github.com/user-attachments/assets/208f4ec2-41fa-43a2-b1bb-29fb08f086d1" />

Python is required because the OCI CLI is built using Python.

### Step 2: Install PIP

PIP is the package management tool used to install Python packages.

Execute:

```bash
sudo dnf install python3-pip
```
<img width="1527" height="813" alt="image" src="https://github.com/user-attachments/assets/03a086e2-ca65-4c22-8f0b-35a1dbb8623e" />

### Step 3: Install OCI CLI

Once Python and pip are available, install the OCI CLI using the following command:

```bash
python3 -m pip install oci-cli --upgrade
```
<img width="1526" height="813" alt="image" src="https://github.com/user-attachments/assets/4e5e3f0d-527f-49c6-86f0-39b712e542e7" />

This command downloads and installs the latest available OCI CLI package.

If the Linux distribution restricts system-wide pip installations, use an isolated Python virtual environment or the official OCI CLI installation method instead.

### Step 4: Verify OCI CLI Installation

After completing the installation, verify whether the OCI CLI is installed successfully.

```bash
oci --version
```
<img width="470" height="70" alt="image" src="https://github.com/user-attachments/assets/86f6debd-150e-454d-9485-e85d23d36faf" />

If the installation is successful, the terminal will display the installed OCI CLI version.

## 6. Configure OCI CLI Authentication

After installing OCI CLI, the next step is to configure authentication.

OCI CLI uses API Signing Keys to authenticate a user and establish communication with OCI services.

For this configuration, we need the following information:

- User OCID
- Tenancy OCID
- OCI Region
- API Signing RSA Key Pair
- API Key Fingerprint

### Step 1: Start OCI CLI Configuration

Execute the following command:

```bash
oci setup config
```
<img width="1121" height="402" alt="image" src="https://github.com/user-attachments/assets/0f80725d-ad0e-41e7-a5c9-9e98d8fd9bdc" />

The configuration wizard will ask several questions.

First, it will ask for the location where the configuration file should be stored.

A default location will be displayed.

Press Enter to use the default location and leave it as-is.

The default configuration file location is:

```text
~/.oci/config
```

### Step 2: Find Your User OCID

The configuration wizard will ask for your User OCID.

To locate it, follow these steps:

1. Open the OCI Console.
2. Click the Profile icon in the upper-right corner.
3. Select your username or email address from the menu.
4. Open your User Profile details.
5. Locate the OCID field.
6. Copy the User OCID.

<img width="662" height="371" alt="image" src="https://github.com/user-attachments/assets/f85ad0fe-90ec-462c-a094-aac760927aaa" />

Paste the copied OCID into the terminal when requested.

### Step 3: Find Your Tenancy OCID

Next, the configuration wizard will request your Tenancy OCID.

Follow these steps:

1. Open the OCI Console.
2. Click the Profile icon.
3. Select your Tenancy name from the menu.
4. Open the Tenancy Details page.
5. Locate the OCID field.
6. Copy the Tenancy OCID.

<img width="1056" height="290" alt="image" src="https://github.com/user-attachments/assets/dddad183-4a6a-4e21-8562-e1503712b229" />

Paste the copied Tenancy OCID into the terminal.

### Step 4: Select Your OCI Region

The configuration wizard will ask you to specify your OCI region.

You can select the region by entering the corresponding number or manually typing the region identifier.

To identify your region:

1. Open the OCI Console.
2. Check the region name displayed in the navigation bar.
3. Click the region dropdown.
4. Select Manage Regions if you need to check the available regions.
5. Identify your active region.

<img width="1522" height="427" alt="image" src="https://github.com/user-attachments/assets/ceefd6bb-9382-4517-bba8-9629697e188b" />

Enter the appropriate region identifier in the configuration wizard.

### Step 5: Generate API Signing RSA Keys

The configuration wizard will now ask whether you want to generate a new API Signing RSA Key Pair.

Enter:

```text
Y
```

The wizard will ask for the location where the keys should be stored.

Press Enter to accept the default location.

It will also request a name for the key files. You can press Enter to use the default name.

Next, it will ask for a passphrase to protect your private key.

If you do not want to configure a passphrase, enter:

```text
N/A
```

If prompted again for confirmation, enter the same value.

**Security Note:** A passphrase is recommended for better protection of the private key. Never share or upload your private key to GitHub.

### Step 6: Verify the Configuration File

Once the configuration process is complete, OCI CLI creates the configuration file.

<img width="1528" height="813" alt="image" src="https://github.com/user-attachments/assets/515b40a2-6866-469d-a9d3-95ce8c24f0c5" />

To view the configuration file, execute:

```bash
cat ~/.oci/config
```
<img width="1017" height="208" alt="image" src="https://github.com/user-attachments/assets/e8a2d334-f973-4fc2-b7dc-2c061ee49596" />

The configuration file contains information similar to the following:

```ini
[DEFAULT]
user=ocid1.user.oc1..example
fingerprint=12:34:56:78:90:ab
tenancy=ocid1.tenancy.oc1..example
region=ap-mumbai-1
key_file=~/.oci/oci_api_key.pem
```

The above values are examples. Your actual configuration will contain your own OCIDs, fingerprint, region, and key location.

### Step 7: Copy the API Public Key

Now we need to obtain the generated public key.

The default public key file is:

```text
~/.oci/oci_api_key_public.pem
```
<img width="786" height="50" alt="image" src="https://github.com/user-attachments/assets/054dea91-4798-40fb-9cdb-08c075d0c337" />

Display the public key using:

```bash
cat ~/.oci/oci_api_key_public.pem
```
<img width="757" height="253" alt="image" src="https://github.com/user-attachments/assets/238ddd12-79e0-4348-8f8f-56c671ad927d" />

Copy the complete public key, including the BEGIN and END lines.

We will use this public key in the OCI Console in the next step.

**Important:** The public key can be uploaded to OCI. The private key must remain securely stored on your Compute Instance.

## 7. Register the API Public Key in OCI Console

After generating the API key pair, we need to register the public key with our OCI user account.

This step establishes trust between the OCI CLI configuration and the OCI user.

### Navigation

OCI Console → Profile → Identity Domain: Default → Users → Select Your User → API Keys.

### Step 1: Open API Keys

1. Open the OCI Console.
2. Navigate to Identity & Security.
3. Open Domains and select the appropriate identity domain.
4. Select Users.
5. Open your user account.
6. Navigate to API Keys.

<img width="1531" height="587" alt="image" src="https://github.com/user-attachments/assets/5161e756-22b4-466a-9d44-5e2b844c76fb" />

### Step 2: Add API Key

Click the **Add API Key** option.

<img width="545" height="238" alt="image" src="https://github.com/user-attachments/assets/b15f4d21-f9f9-4baf-a58b-5d7a56e0e474" />

Select:

**Paste a Public Key**

<img width="1487" height="561" alt="image" src="https://github.com/user-attachments/assets/f65de20b-8067-44cd-be35-a0446ee080ad" />

Now paste the complete public key copied from the Linux terminal.

Click Add to register the key.

<img width="1223" height="642" alt="image" src="https://github.com/user-attachments/assets/1fa6c683-5bd2-4c5a-a182-828ff9ce8063" />

### Step 3: Verify API Key Fingerprint

After adding the public key, OCI will display its fingerprint.

Compare this fingerprint with the fingerprint available in your local OCI CLI configuration file.

If both fingerprints match, the API key has been registered correctly.

Click Close after verification.

<img width="1222" height="612" alt="image" src="https://github.com/user-attachments/assets/a4ea4d99-346e-40e5-bc0f-914c7fbc549d" />

At this point, the API Signing Key authentication configuration is complete.

## 8. Verify OCI CLI Connectivity

Before transferring files, we should verify whether the OCI CLI can successfully communicate with OCI.

Execute:

```bash
oci os ns get
```

This command retrieves the Object Storage namespace associated with your tenancy.

If the command returns the namespace successfully, it indicates that the CLI authentication and service connectivity are working.

## 9. Create Files for Object Storage Testing

Now we will prepare some sample files on our Linux Compute Instance.

First, create a directory:

```bash
mkdir object-storage-lab
```
<img width="690" height="215" alt="image" src="https://github.com/user-attachments/assets/d47506c7-6a7c-48e4-854a-dcb1c97b0d33" />

Navigate inside the directory:

```bash
cd object-storage-lab
```
<img width="577" height="111" alt="image" src="https://github.com/user-attachments/assets/2007fde5-b691-4a31-b9f9-dda23c68bf4d" />

Create a sample script file:

```bash
vi test-script.sh
```
<img width="690" height="162" alt="image" src="https://github.com/user-attachments/assets/a92f0ac3-10db-400b-beea-33cc2265e752" />

Add some sample content:

```bash
#!/bin/bash

echo "OCI Object Storage Connectivity Test"
echo "Testing file upload from Linux Compute Instance"
```
<img width="770" height="238" alt="image" src="https://github.com/user-attachments/assets/94ca652c-75db-47ee-9e27-7f995dfd1bbc" />

Save the file.

We can create additional files and directories for testing the archive and compression commands.

### Create an Archive

To combine the directory contents into a single TAR archive:

```bash
tar -cvf object-storage-backup.tar object-storage-lab
```
<img width="897" height="162" alt="image" src="https://github.com/user-attachments/assets/b822edd2-f6f0-4b96-ba02-b1b6e7b7960d" />

### Compress the Archive Using GZIP

```bash
gzip object-storage-backup.tar
```

The resulting file will be:

```text
object-storage-backup.tar.gz
```
<img width="813" height="177" alt="image" src="https://github.com/user-attachments/assets/67b22465-a39d-42de-a799-4accca9a666f" />

Alternatively, we can create the compressed archive directly using:

```bash
tar -czvf object-storage-backup.tar.gz object-storage-lab
```

### Verify the File Size

Execute:

```bash
ls -lh
```
<img width="797" height="125" alt="image" src="https://github.com/user-attachments/assets/e4131263-1265-454f-8eaa-e84597ae95bd" />

This displays the file names and their sizes in a human-readable format.

## 10. Upload Objects to OCI Object Storage Bucket

Once the files are prepared, we can upload them to our Object Storage bucket using the OCI CLI.

### OCI CLI Object Upload Command

The general command syntax is:

```bash
oci os object put -bn <bucket-name> --file <object-name>
```
<img width="1158" height="267" alt="image" src="https://github.com/user-attachments/assets/5b071b72-2ba6-4ece-9bd7-1cefdf7d5371" />

Where:

- `-bn` specifies the bucket name.
- `--name` specifies the object name to be created inside the bucket.

The OCI CLI will initiate the upload process and transfer the file from the Linux Compute Instance to the specified Object Storage bucket.

### Verify the Uploaded Object

After the upload is complete, open the OCI Console.

Navigate to:

Storage → Object Storage & Archive Storage → Buckets → Select Your Bucket.

Open the Objects section.

You should now see the uploaded object listed inside the bucket.

<img width="1277" height="380" alt="image" src="https://github.com/user-attachments/assets/23482125-9e92-448f-a05f-71eb241e3973" />

We can also verify the object through the CLI:

```bash
oci os object list -bn sample-bucket
```
<img width="917" height="583" alt="image" src="https://github.com/user-attachments/assets/f8d54e22-a2ee-4715-9332-9c02b6d67047" />

If the object appears in the output, the upload has been completed successfully.

## 11. Troubleshooting – Permission Denied Error

Sometimes, while uploading an object to an OCI bucket, we may encounter an authorization or permission error.

This generally happens when the OCI user does not have sufficient IAM permissions to perform Object Storage operations.

Since we are using API Key authentication with our OCI user account, we need to ensure that the user's group has the required permissions.

### Required IAM Policy

An administrator can create a policy that grants the appropriate group permission to manage objects in a specific compartment.

Example:

```text
Allow group <group_name> to manage objects in compartment <compartment_name> where target.bucket.name = '<bucket_name>'
```

Replace the placeholders with the actual group name, compartment name, and bucket name.

This policy allows members of the specified group to manage objects in the selected bucket, subject to the policy conditions.

### Important Note

The following is a different type of policy:

```text
Allow service objectstorage-us-ashburn-1 to manage object-family in compartment computecomp where target.bucket.name = 'Test-bucket'
```

This grants permissions to an OCI service principal, not directly to the API-authenticated user running the CLI.

Therefore, it should not be used as a substitute for the user/group IAM policy required for this lab.

After the administrator creates the appropriate policy, retry the object upload command.

## 12. Important Commands – Quick Reference

| Purpose | Command |
|---|---|
| Install Python | `sudo dnf install python3` |
| Install PIP | `sudo dnf install python3-pip` |
| Install OCI CLI | `python3 -m pip install oci-cli --upgrade` |
| Check CLI Version | `oci --version` |
| Configure OCI CLI | `oci setup config` |
| View Configuration | `cat ~/.oci/config` |
| View Public Key | `cat ~/.oci/oci_api_key_public.pem` |
| Verify OCI Authentication | `oci os ns get` |
| Create TAR Archive | `tar -cvf backup.tar source` |
| Create GZIP Archive | `tar -czvf backup.tar.gz source` |
| Extract GZIP Archive | `tar -xzvf backup.tar.gz` |
| Create BZIP2 Archive | `tar -cjvf backup.tar.bz2 source` |
| Extract BZIP2 Archive | `tar -xjvf backup.tar.bz2` |
| Upload Object | `oci os object put -bn <bucket-name> --file <file-path> --name <object-name>` |
| List Bucket Objects | `oci os object list -bn <bucket-name>` |

## 13. Conclusion

In this lab, we learned how to establish connectivity between an OCI Object Storage bucket and a Linux Compute Instance using the OCI Command Line Interface.

We started by installing Python, PIP, and OCI CLI. After installation, we configured API authentication using the User OCID, Tenancy OCID, Region, and API Signing RSA Key Pair.

We then registered the generated public key in the OCI Console and verified the CLI connectivity.

Finally, we created sample files, archived and compressed them using TAR, GZIP, and BZIP2, and uploaded the resulting objects to an OCI Object Storage bucket.

**My Learning Outcome**

After completing this lab, I can now understand:

- The difference between archiving and compression.
- How TAR, GZIP, and BZIP2 work.
- How to install OCI CLI on a Linux Compute Instance.
- How to configure OCI CLI using API Signing Keys.
- How to register an API public key in the OCI Console.
- How to verify OCI CLI authentication.
- How to upload files from a Linux Compute Instance to Object Storage.
- How to verify uploaded objects.
- How to troubleshoot IAM permission errors during object uploads.

**Final Takeaway:** OCI CLI provides a convenient way to interact with Object Storage directly from a Linux Compute Instance. By combining API authentication, appropriate IAM policies, and file compression, we can efficiently transfer and manage data in OCI Object Storage.
