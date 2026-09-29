# **Instance**

In terms of Oracle Cloud Infrastructure (OCI), an Instance is a virtual server (virtual machine) that runs in the cloud using the physical servers provided by Oracle.

It provides the compute resources required to run applications, websites, databases, and other workloads.

**Simple Explanation**

Think of an Instance as a computer/server in the cloud.

Instead of purchasing and maintaining a physical server in your own data center, you can create an instance in OCI and use its resources remotely.

**An OCI Instance Provides**

* CPU – to process tasks
* Memory (RAM) – to run applications
* Storage – to store the operating system, applications, and data
* Operating System – such as Linux or Windows
* Network connectivity – to communicate with other resources and the Internet

## **Steps to create an Instance in OCI**

### **Step 1** - Click on the Burger menu/Nevegation menu

<img width="1929" height="851" alt="image" src="https://github.com/user-attachments/assets/5241a635-3d33-45c4-b398-41e51715e40c" />

### **Step 2** - Click on Compute and then Instances

<img width="1929" height="682" alt="image" src="https://github.com/user-attachments/assets/022b094e-edcc-48ed-9a3e-7786c271b5b1" />

### **Step 3** - Select the correct compartment to create an Instance

<img width="1917" height="836" alt="image" src="https://github.com/user-attachments/assets/6ee8d099-c10a-4322-860b-9c49df052b18" />

### **Step 4** - Click on Create instance

<img width="1912" height="817" alt="image" src="https://github.com/user-attachments/assets/2bd16528-b6a9-4ccc-978a-65954e00558b" />

### **Step 5** - Give the instance a name and select the compute service compartment

<img width="1312" height="451" alt="image" src="https://github.com/user-attachments/assets/fcffa625-b351-48d3-9857-c38b91daa2be" />

### **Step 6** - In the Placement section, choose any one availability domain

<img width="1350" height="377" alt="image" src="https://github.com/user-attachments/assets/e90a0fea-a855-4a39-99b0-70c9fe798fd3" />

### **Step 7** - Click on Advanced options and select the preferred capacity type
* Note: Industry preference - **"On-demand capacity"** We pay only for services we use

<img width="1442" height="447" alt="image" src="https://github.com/user-attachments/assets/853edf53-42b0-4c84-a8b5-29c7dd82c43e" />

### **Step 8** - Select a Fault Domain or leave it for OCI to choose the right FD for the instance

<img width="997" height="276" alt="image" src="https://github.com/user-attachments/assets/e223acd2-8fe6-4950-b05c-c6d61e44bda6" />

## Meaning of Image and Shape Category in OCI

* **Image:** OS (operating system) of the server.
* **Shape:** Hardware resources/processor allocated to an instance.

### **Step 9** - Click Change image icon

<img width="1327" height="507" alt="image" src="https://github.com/user-attachments/assets/71c708a3-8b69-44b2-a3d2-445e6e2cee8e" />

### **Step 10** - On the Select an image page, select an OS and its version (the second-latest version is always recommended) and then click Select image

<img width="1481" height="725" alt="image" src="https://github.com/user-attachments/assets/7943ad8a-9c0c-4a22-a0c8-dcd63143361b" />
<img width="1502" height="768" alt="image" src="https://github.com/user-attachments/assets/9242b660-d1e9-490c-9cef-aab8e7331feb" />

### **Step 11** - Click Change shape

<img width="1320" height="322" alt="image" src="https://github.com/user-attachments/assets/fdfaa926-574b-4b31-a4db-981d9c2ee693" />

### **Step 12** - On Browse all shapes page select Instance type and Shape series (AMD recommended)

<img width="1467" height="636" alt="image" src="https://github.com/user-attachments/assets/ec83de0d-d5a2-4316-84a8-e6d5384be919" />

### **Step 12** - Configure hardware resources and Click Expand button

<img width="1322" height="262" alt="image" src="https://github.com/user-attachments/assets/4765b38c-b6bf-48f5-8b17-5f94ed34998a" />

### **Step 13** - Select the shape build (Number of OCPUs and Amount of memory (GB)), then click Select shape

<img width="1507" height="777" alt="image" src="https://github.com/user-attachments/assets/040459aa-0d7d-4f7e-8978-b4fe5107505e" />

### **Step 14** - Click Next

<img width="1890" height="92" alt="image" src="https://github.com/user-attachments/assets/d2765832-70d4-4d73-89b3-779e81e13cf7" />

### **Step 15** - Click Next

<img width="1871" height="898" alt="image" src="https://github.com/user-attachments/assets/7993983a-c673-4a0b-a921-9ccbe444a6fc" />

### **Step 16** - On the Networking page, under Primary network, choose Select existing virtual cloud network and inside the Virtual cloud network compartment, select the network service compartment. It will automatically select the VCN from that network service compartment

<img width="1612" height="617" alt="image" src="https://github.com/user-attachments/assets/6f5cc2d8-800d-47e8-98d9-81f2c2935985" />

### **Step 17** - For Subnet selection, select the network service compartment for the Subnet compartment and then in the Subnet selection dropdown, select Public subnet

<img width="1245" height="332" alt="image" src="https://github.com/user-attachments/assets/b41ce1d6-9628-4651-94ca-5d1b6518db78" />

### **Step 18** - Inside Private IPv4 address assignment and Private IPv4 address assignment select Automatically assign

<img width="1697" height="565" alt="image" src="https://github.com/user-attachments/assets/e4c8ee14-283c-4f70-933a-76fb204e2f80" />

### **Step 19** - Add SSH keys

* To connect to the instance, we need both the SSH key pair public key and private key (asymmetric keys: different from each other)
* The first time we create an instance, we generate a key pair and download it in .pem (Privacy-Enhanced Mail) format, but when trying to login, we need .ppk (PuTTY Private Key) format of the key.

<img width="1097" height="402" alt="image" src="https://github.com/user-attachments/assets/ae9588ae-5768-449b-ba64-bfad41b19077" />

## **Note:-** Next time while creating instance we can use same key pair by choosing second option

<img width="1080" height="470" alt="image" src="https://github.com/user-attachments/assets/7245bd65-f4df-4d33-a512-ab79d9ea28a2" />

### **Step 20** - Click Next

<img width="1887" height="95" alt="image" src="https://github.com/user-attachments/assets/9dc375c2-f1ba-4da3-9018-7df0403542fa" />

### **Step 21** - On the Storage page, we need to do nothing and click Next

<img width="1866" height="886" alt="image" src="https://github.com/user-attachments/assets/3c07f6df-f5ce-419e-a8da-e005c4a0f496" />

### **Step 22** - Review all the details and click Create

<img width="1900" height="837" alt="image" src="https://github.com/user-attachments/assets/a20613bb-2398-4da4-81d9-d318f516bfba" />
<img width="1915" height="821" alt="image" src="https://github.com/user-attachments/assets/16e10446-d264-4310-8b53-0c09b00a4bed" />
<img width="1902" height="868" alt="image" src="https://github.com/user-attachments/assets/448da424-5efb-428f-9018-16a38a40f62c" />
<img width="1910" height="872" alt="image" src="https://github.com/user-attachments/assets/dd768404-dda9-4ccd-8f62-c63bd1351c0f" />
<img width="1916" height="852" alt="image" src="https://github.com/user-attachments/assets/06f2c26a-2f54-46b8-9245-01b9c9ab404c" />
