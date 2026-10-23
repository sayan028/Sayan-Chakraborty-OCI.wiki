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

* **Name:** Enter a meaningful name, such as hub_data_volume.

* **Compartment:** Select hub_compute_storage_compartment.

* **Availability Domain:** Choose the same availability domain as the compute instance to which you plan to attach the volume.

## **Step 4: Configure Size and Performance**

Under the volume size and performance settings, select the required configuration.

* Volume Size: Specify the storage capacity according to your requirements.

* Volume Performance: Choose the appropriate performance level based on the expected workload.

OCI provides different performance options, and the available settings may depend on the volume configuration and region.

