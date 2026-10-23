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

# **Attach Block Volume to an Instance in OCI**

## **Step 1: Click on Navigation menu -> then Storage -> then Block volumes**
<img width="1527" height="597" alt="image" src="https://github.com/user-attachments/assets/e52acc9f-2399-433b-b2f0-1a98e43f87d3" />

## **Step 2: On the Block volumes page in the right side of Applied filters click on compartment selection dropdown and select the storage compartment in which you created block volume.**
<img width="797" height="501" alt="image" src="https://github.com/user-attachments/assets/3f043f42-dd3c-4423-a326-273ec277eb3c" />

## **Step 3: Now click on the block volume name**
<img width="1270" height="491" alt="image" src="https://github.com/user-attachments/assets/22b66dcb-c240-4de9-8590-66f02d144811" />

## **Step 4: On the new page click on Attached instances**
<img width="1250" height="375" alt="image" src="https://github.com/user-attachments/assets/460c70a1-da2d-4dc6-b1ff-57858f96bc10" />

## **Step 5: Click on Attach to instance**
<img width="1212" height="290" alt="image" src="https://github.com/user-attachments/assets/8f14df85-7585-43c8-9496-8051d1a30d7b" />

## **Step 6: Select Attachment type**
* **iSCSI:** Difficult to setup but provides maximum performance and compatible with Bare Metal & Virtual Machines
* **Paravirtualized:** Easy to setup and provides good performance but only compatible with Virtual Machines
<img width="1476" height="281" alt="image" src="https://github.com/user-attachments/assets/a6eafb95-9ef1-4d54-ab66-3de2e5041c30" />

## **Step 7: Select Access type**
<img width="1463" height="277" alt="image" src="https://github.com/user-attachments/assets/7b9a3009-3527-4bef-9a59-3c51b081a86d" />

## **Step 8: Select the instance, then choose the compute compartment name from the dropdown, and lastly choose the instance name.**
<img width="855" height="457" alt="image" src="https://github.com/user-attachments/assets/50444ab7-705e-4097-b0cf-5ad62789eb8f" />

## **Step 9: Click Attach, and it will ask you to run the block volume's iSCSI commands.**
<img width="358" height="102" alt="image" src="https://github.com/user-attachments/assets/8fae609d-3164-4858-b5ac-33ba9c13b46c" />
<img width="740" height="270" alt="image" src="https://github.com/user-attachments/assets/e8996fe8-32ac-423c-b290-aed30f2a16e8" />

# **Attach Block Volume to an Instance via PuTTY**

## **1. Open PuTTY and check existing volumes in the server using `lsblk`(list of block devices). This displays detailed information about all available storage devices.**
* **sda is a disk inside which there are three partitions sda1, sda2, and sda3.**
<img width="1037" height="363" alt="image" src="https://github.com/user-attachments/assets/27f9d763-78f6-46e4-bebf-8ed69ae73440" />

## **2. To attach or detach run iSCSI commands in PuTTY terminal and to view iSCSI commands locate the instance in the list of Attached instances for a volume and click on three dots actions menu in the right and click on iSCSI commands & information**
<img width="1492" height="695" alt="image" src="https://github.com/user-attachments/assets/2ee53336-9ab0-4a82-afc0-d2b3fddb3a8e" />
<img width="1211" height="586" alt="image" src="https://github.com/user-attachments/assets/d537ff88-9945-40c5-83b7-8ec32a27726d" />

## **3. To attach a new block volume to an instance copy iSCSI `Connect` command and paste into terminal and hit enter**
<img width="842" height="172" alt="image" src="https://github.com/user-attachments/assets/bfefb4b0-32c9-40ce-8295-d80408f6beae" />
<img width="1030" height="287" alt="image" src="https://github.com/user-attachments/assets/0154d0c5-fae4-47dd-9a6d-518cb21d6506" />

## **4. Verify attachment using lsblk command and also run df -h to check if it's mounted and you will see it's not mounted**
<img width="1025" height="242" alt="image" src="https://github.com/user-attachments/assets/79c4d879-f54e-456d-839d-3b1dd257aae0" />
<img width="1006" height="315" alt="image" src="https://github.com/user-attachments/assets/28aaf33a-f73d-4436-964f-6a5af8cc4a75" />

## **5. 