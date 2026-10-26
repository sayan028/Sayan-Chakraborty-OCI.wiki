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

# **Partition, Configure LVM and Mount the Disk**

## Overview

In this guide, we will configure an OCI Block Volume on a Linux server using Logical Volume Manager (LVM). The process includes creating a disk partition, preparing a Physical Volume (PV), creating a Volume Group (VG), allocating a Logical Volume (LV), formatting it, and mounting it permanently.

> **Note:** The examples below use `/dev/sdb` as the attached block device and `/u01` as the mount point. Confirm your actual device name before running the commands.

## 1. Create a Disk Partition

First, switch to the root user and open the `fdisk` utility to create a partition on the attached disk.

```bash
[opc@hub-server1 ~]$ sudo su root
[opc@hub-server1 ~]$ fdisk /dev/sdb
```
<img width="877" height="253" alt="image" src="https://github.com/user-attachments/assets/6c62dcb7-e028-4337-9e4b-760e2a203ce3" />
<img width="617" height="782" alt="image" src="https://github.com/user-attachments/assets/b66fd2dd-51ac-4c91-92d7-dac7b6292624" />

Inside `fdisk`, follow these steps:

1. Enter `m` to display the available commands.
2. Enter `n` to create a new partition.
3. Press Enter to accept the default partition number and sector values.
4. Enter `w` to save the partition table and exit.

After completing these steps, the new partition should be available as `/dev/sdb1`.
<img width="1093" height="393" alt="image" src="https://github.com/user-attachments/assets/85bcf076-ee80-4e7a-8dac-507818346035" />

## 2. Create a Physical Volume (PV)

A Physical Volume is the disk or partition that LVM prepares for storage management. Use the following command to initialize the new partition.

```bash
[opc@hub-server1 ~]$ pvcreate /dev/sdb1
```
<img width="728" height="120" alt="image" src="https://github.com/user-attachments/assets/54f46fb7-de16-4e02-9080-f2e3cfb7263f" />

To check the Physical Volume details, run:

```bash
[opc@hub-server1 ~]$ pvdisplay /dev/sdb1
```
<img width="822" height="302" alt="image" src="https://github.com/user-attachments/assets/63c1ae5c-ef4f-475d-93e1-249148a5f017" />

This displays information about the initialized partition, including its size and LVM properties.

## 3. Create a Volume Group (VG)

A Volume Group combines one or more Physical Volumes into a shared storage pool. We will create a group named `vg_u01` using `/dev/sdb1`.

```bash
[opc@hub-server1 ~]$ vgcreate vg_u01 /dev/sdb1
```
<img width="727" height="113" alt="image" src="https://github.com/user-attachments/assets/8799302c-d122-4b0e-bab3-b3fb367f93b8" />

Verify the Volume Group configuration with:

```bash
[opc@hub-server1 ~]$ vgdisplay vg_u01
```
<img width="830" height="313" alt="image" src="https://github.com/user-attachments/assets/cf7a1d5f-e6ea-4e4a-8dc4-013970301a29" />

The output provides details about the group, including its total capacity and the number of Physical Extents (PEs) available for allocation.

## 4. Create a Logical Volume (LV)

A Logical Volume is created from the available capacity in a Volume Group. In this example, we will create an LV named `lv_u01` inside `vg_u01`.

```bash
[opc@hub-server1 ~]$ lvcreate -l 12799 -n lv_u01 vg_u01
```

**Command parameters:**

- `-l 12799` — Allocates 12,799 logical extents to the volume.
- `-n lv_u01` — Sets the name of the Logical Volume to `lv_u01`.
- `vg_u01` — Specifies the Volume Group from which storage is allocated.

<img width="757" height="78" alt="image" src="https://github.com/user-attachments/assets/7bc23b17-01d7-4627-8064-aeb41416ca96" />

If each extent is 4 MiB, the resulting volume will be approximately 50 GiB.

To inspect the created volume, use:

```bash
[opc@hub-server1 ~]$ lsblk
```
<img width="725" height="297" alt="image" src="https://github.com/user-attachments/assets/913f0083-7a55-43ce-9a65-e111d6fd5223" />

You can also check the device mapping with:

```bash
[opc@hub-server1 ~]$ ls -l /dev/mapper/vg_u01-lv_u01
```
<img width="980" height="85" alt="image" src="https://github.com/user-attachments/assets/02a563bd-a1c0-4948-8dc8-97d573874c56" />

The Logical Volume is now available as a device under `/dev/mapper/`.

## 5. Create an ext4 File System

Before storing files on the Logical Volume, format it with a file system. In this example, we will use ext4.

```bash
[opc@hub-server1 ~]$ mkfs.ext4 /dev/mapper/vg_u01-lv_u01
```
<img width="1055" height="362" alt="image" src="https://github.com/user-attachments/assets/075d3ab3-040b-4f6f-a895-e5a2311b51dc" />

This command creates an ext4 file system on the Logical Volume.

**Warning:** Formatting a device can destroy existing data. Verify the target device carefully before running this command.

## 6. Create a Mount Point and Mount the Volume

A mount point is a directory through which Linux accesses a file system. We will use `/u01` for this purpose.

Create the directory:

```bash
[opc@hub-server1 ~]$ mkdir /u01
```

Check the available disks and logical volumes:

```bash
[opc@hub-server1 ~]$ lsblk
```
<img width="722" height="321" alt="image" src="https://github.com/user-attachments/assets/9e08a3ed-7a6f-46d5-96ba-e75f7e520395" />

Mount the Logical Volume at `/u01`:

```bash
[opc@hub-server1 ~]$ mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01
```
Verify that the file system is mounted:

<img width="977" height="365" alt="image" src="https://github.com/user-attachments/assets/22fd2f99-0006-423a-a423-ca91ba063227" />

```bash
[opc@hub-server1 ~]$ df -h
```

The output should show the mounted file system and its capacity. The volume is now accessible through `/u01`.

## 7. Configure Permanent Mounting

A manually mounted file system may not be mounted automatically after a server reboot. To make the mount persistent, add an entry to `/etc/fstab`.

Open the file for editing:

```bash
[opc@hub-server1 ~]$ sudo vi /etc/fstab
```
<img width="1402" height="775" alt="image" src="https://github.com/user-attachments/assets/c10365f5-d925-40e9-b13e-29fdd11c6b08" />

Add the following entry at the end of the file:

```text
/dev/mapper/vg_u01-lv_u01 /u01 ext4 defaults,_netdev,nofail 0 2
```
<img width="1448" height="756" alt="image" src="https://github.com/user-attachments/assets/57a7d5d2-d618-42f9-9d7e-3bcf34908aa8" />

**Explanation of the entry:**

- `/dev/mapper/vg_u01-lv_u01` — The Logical Volume device.
- `/u01` — The mount point.
- `ext4` — The file system type.
- `defaults,_netdev,nofail` — Mount options, including allowing the system to continue booting if this mount fails.
- `0` — Disables the dump utility for this entry.
- `2` — Sets the file system check order after the root file system.

To save the changes and exit `vi`, press `Esc`, type `:wq`, and press Enter.

```bash
[opc@hub-server1 ~]$ :wq
```

## 8. Verify the Permanent Mount

After updating `/etc/fstab`, test the configuration without rebooting the server.

```bash
[opc@hub-server1 ~]$ sudo mount -a
```

If no errors appear, check the mounted file systems:

```bash
[opc@hub-server1 ~]$ df -h
```

For a final verification, reboot the server during an appropriate maintenance window and run `df -h` again after it starts.

The `/u01` file system should mount automatically if the configuration is correct.

<img width="986" height="363" alt="image" src="https://github.com/user-attachments/assets/a43d93f7-d651-4968-b9f3-f37319709781" />

## Final Result

The OCI Block Volume has been prepared and configured using LVM. The workflow covers:

1. Creating a disk partition.
2. Initializing a Physical Volume.
3. Creating a Volume Group.
4. Allocating a Logical Volume.
5. Formatting the volume with ext4.
6. Mounting it at `/u01`.
7. Configuring persistent mounting through `/etc/fstab`.
8. Verifying the mount configuration.

This setup provides a structured way to manage block storage on a Linux server using LVM.
