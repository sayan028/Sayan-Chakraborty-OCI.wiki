# **Block Volume in OCI**

In Oracle Cloud Infrastructure (OCI), a Block Volume is a virtual disk that you can attach to a Compute instance (virtual machine) to provide additional storage.

Think of it like an extra hard disk that you connect to your computer. Similarly, you can attach a Block Volume to an OCI virtual machine to store files, applications, databases, and other data.

<img width="909" height="602" alt="image" src="https://github.com/user-attachments/assets/116d2615-8280-4972-9e68-4e000957b054" />

# **Creating Block Volume**

## **Step 1: Open Block Volumes**

* Sign in to the OCI Console.

* Open the navigation menu.

* Select Storage → Block Volumes.

* Choose the appropriate region for your compute instance.

<img width="1527" height="597" alt="image" src="https://github.com/user-attachments/assets/e52acc9f-2399-433b-b2f0-1a98e43f87d3" />

## **Step 2: Start the Creation Process**

Click Create Block Volume to open the configuration page.

<img width="1270" height="442" alt="image" src="https://github.com/user-attachments/assets/b851eebf-5a67-47ab-9e61-53f6944290fd" />

## **Step 3: Enter the Volume Details**

* **Name:** Enter a meaningful name, such as biston-blockvolume.

* **Compartment:** Select hub_compute_storage_compartment.

* **Availability Domain:** Choose the same availability domain as the compute instance to which you plan to attach the volume.

<img width="917" height="310" alt="image" src="https://github.com/user-attachments/assets/2aedf61e-a16f-4835-a074-86087df9d6d8" />

## **Step 4: Configure Volume Size and Performance**

Under the volume size and performance settings, section there are two options Default and Custom to customize the block volume select Custom which takes two inputs Volume size (in GB) and VPUs type
* Default
<img width="663" height="418" alt="image" src="https://github.com/user-attachments/assets/6ea12567-fc3b-40b6-a002-8e65b47cbdb8" />

* Volume size (in GB): ranges from 50 GB to 32 TB and volume performance varies with volume size
<img width="1080" height="257" alt="image" src="https://github.com/user-attachments/assets/ecb4ff73-b340-48f3-8e39-584be2d0295a" />

## **Step 5: Target volume performance**
Represented in VPU (Volume Performance Unit) select a preferred option from the VPUs type dropdown.
<img width="1007" height="491" alt="image" src="https://github.com/user-attachments/assets/369889be-6024-4be5-bf0c-80e54af4d7ef" />

## **Step 6: In the Backup policies section**
select storage compartment in Select backup policy compartment dropdown and in Select backup policy dropdown generally we choose **Gold** option which is considered the best option for protection against data loss but according to the type of data and purpose preferred option can change like in case of testing we should generally choose **Bronze** option.

<img width="1032" height="137" alt="image" src="https://github.com/user-attachments/assets/ff9cfed5-d013-4798-86c1-5b44fb527587" />

* **Gold:** Daily incremental backups at midnight
<img width="1270" height="206" alt="image" src="https://github.com/user-attachments/assets/e4da51c1-97de-431e-bc83-3ce180f47197" />

* **Silver:** Weekly incremental backups at midnight sunday
<img width="1292" height="212" alt="image" src="https://github.com/user-attachments/assets/4bb988c7-ddf0-4987-8ab7-913a9a1dd714" />

* **Bronze:** Monthly incremental backups at midnight on the 1st of the month.
<img width="1070" height="207" alt="image" src="https://github.com/user-attachments/assets/44051450-e477-4b44-a157-4b3a7aec8639" />

## **Step 7: In the Cross ad/region replication section**
It protects the data stored in your replica.
- Oracle-managed keys: Oracle manages the encryption keys automatically. Best for beginners.
- Customer-managed keys: You manage the encryption keys through OCI Vault, giving you more control.
### **For your OCI practical:** Choose Oracle-managed keys.
<img width="1362" height="377" alt="image" src="https://github.com/user-attachments/assets/99adf371-a781-433d-af75-8ad67e88c29f" />

## **Step 8: Finally click on Create block volume**
<img width="507" height="170" alt="image" src="https://github.com/user-attachments/assets/6c4638c8-c230-46c0-b312-d450a4d7887b" />
<img width="1306" height="627" alt="image" src="https://github.com/user-attachments/assets/adc9238e-40c3-4f4a-9af7-6cf8fa11a7e5" />
<img width="1306" height="623" alt="image" src="https://github.com/user-attachments/assets/16588767-17e8-42d1-997e-5ecbcd3255c9" />
