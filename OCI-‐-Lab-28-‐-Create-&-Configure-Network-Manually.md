# Create and Configure a Network Manually in OCI

---

## Introduction

In an earlier lab, I used the **VCN Wizard** to create a Virtual Cloud Network (VCN) in Oracle Cloud Infrastructure (OCI). The wizard automatically configured the main networking components, including:

- Virtual Cloud Network (VCN)
- Subnets
- Security Lists
- Route Table
- Gateway

In this lab, I will build the network manually instead of relying on the VCN Wizard. This approach provides better control over individual networking components and their configurations.

Before starting with a fresh setup, I want to remove the existing network environment. However, a VCN cannot be deleted while dependent resources are still connected to it. Therefore, all associated child resources and VNIC dependencies must first be detached or deleted.

## 1. VCN Creation

1. Navigate to **Networking → Virtual Cloud Networks**.
2. Select **Create VCN**.

   <img width="1919" height="464" alt="image" src="https://github.com/user-attachments/assets/5bca4692-c8e5-42e2-9603-5e233d512e49" />

3. Enter a suitable **Name** and choose the required **Compartment**.

   <img width="970" height="226" alt="image" src="https://github.com/user-attachments/assets/9ce5ddcf-f575-41c5-89a1-d4f99ee19aa8" />

4. Enter the required IPv4 CIDR block and click **Add to list**.

   <img width="966" height="220" alt="image" src="https://github.com/user-attachments/assets/14f58a97-afae-44e5-8dec-9c98063f0425" />

5. Review the configuration and select **Create VCN**.

   <img width="1918" height="1005" alt="image" src="https://github.com/user-attachments/assets/bc5c0f79-c49c-44de-874d-95a909d527f2" />

   <img width="1227" height="771" alt="image" src="https://github.com/user-attachments/assets/d6829b19-c48a-4572-a89d-c1ce61872a29" />

## 2. Create a Public Subnet

A public subnet is used for resources that need direct connectivity with the internet through an Internet Gateway, subject to the required routing and security configurations.

1. Open the **Subnets** section of the newly created VCN and click **Create Subnet**.

   <img width="1653" height="599" alt="image" src="https://github.com/user-attachments/assets/802bd016-ea4c-499f-bb2e-1ad3d98a4900" />

2. Enter the subnet **Name** and select the appropriate **Compartment**.

   <img width="889" height="215" alt="image" src="https://github.com/user-attachments/assets/f273af90-52a0-4741-854d-07e4e2a0ba3c" />

3. Keep the **Subnet Type** set to `Regional (Recommended)`.

   <img width="1284" height="176" alt="image" src="https://github.com/user-attachments/assets/7449abde-177a-4635-8e5c-ac57ea8ca78e" />

4. Enter the required **IPv4 CIDR Block** for the subnet.

   <img width="1302" height="246" alt="image" src="https://github.com/user-attachments/assets/85764a45-83e4-4404-8fe6-5d1aa65a38ec" />

5. OCI automatically provides a **Default Route Table**. It can be modified later to include the required routing rules.

   <img width="886" height="96" alt="image" src="https://github.com/user-attachments/assets/14bb93fb-91e5-4298-8563-262d65d8f60a" />

6. Since this subnet is intended to be public, select **Public Subnet**.

   <img width="1284" height="163" alt="image" src="https://github.com/user-attachments/assets/2be0868e-9f12-4ec4-8832-ca2f52370483" />

7. OCI also provides a **Default Security List**. A custom security list will be created separately and attached to this subnet later.

   <img width="1309" height="209" alt="image" src="https://github.com/user-attachments/assets/c78c176f-6120-4b39-9c93-fbce2d75c894" />

8. Click **Create Subnet** to finish.

   <img width="1896" height="998" alt="image" src="https://github.com/user-attachments/assets/347c4893-0b79-4001-a188-78482d1a29b6" />

## 3. Create a Private Subnet

A private subnet is intended for resources that should not be directly accessible from the public internet.

1. Click **Create Subnet** from the VCN's Subnets section.

   <img width="1655" height="606" alt="image" src="https://github.com/user-attachments/assets/5a60744d-31ac-4248-bbc1-62651b0f8d6c" />

2. Specify the subnet **Name** and select its **Compartment**.

   <img width="880" height="132" alt="image" src="https://github.com/user-attachments/assets/e8f3ff89-a56f-49d7-838e-705d644a780f" />

3. Keep the subnet type as `Regional (Recommended)`.

   <img width="1285" height="180" alt="image" src="https://github.com/user-attachments/assets/14a342fa-ef1d-4200-94ac-750e1202f8f0" />

4. Provide the required **IPv4 CIDR Block**.

   <img width="1291" height="243" alt="image" src="https://github.com/user-attachments/assets/7f7104c7-ab29-4486-b1b7-6ba795b83361" />

5. The **Default Route Table** is selected automatically. This configuration can be updated later.

   <img width="829" height="103" alt="image" src="https://github.com/user-attachments/assets/52134d05-ea3a-4e8e-a163-b1a1c55aacd0" />

6. Select **Private Subnet** as the subnet type.

   <img width="1293" height="170" alt="image" src="https://github.com/user-attachments/assets/6531932f-7753-4d11-87d9-05a077583682" />

7. OCI assigns a **Default Security List** initially. A separate custom security list will be created and associated with this subnet.

   
<img width="1247" height="208" alt="image" src="https://github.com/user-attachments/assets/1494043e-fc49-4aad-baab-4953a44e2af7" />

8. Click **Create Subnet**.

   <img width="1896" height="1006" alt="image" src="https://github.com/user-attachments/assets/f52a2a60-74c1-4c76-98bc-bdb0160a58a8" />
<img width="1597" height="738" alt="image" src="https://github.com/user-attachments/assets/9f640482-0c57-4034-9fb2-7cf1943b5b92" />

## 4. Create Security Lists

Security Lists control network traffic entering and leaving the resources in a subnet through ingress and egress rules.

In this lab, separate security lists will be created for the public and private subnets.

### 4.1 Security List for the Public Subnet

1. Open the VCN and navigate to **Security Lists**.
2. Click **Create Security List**.

   ![Create Public Security List](ADD-YOUR-SCREENSHOT-HERE)

3. Enter the security list **Name** and select the required **Compartment**.

   ![Public Security List Details](ADD-YOUR-SCREENSHOT-HERE)

4. Add the required rules during creation:
   - Select **Another Ingress Rule** to add an ingress rule.
   - Select **Another Egress Rule** to include an egress rule.
   - Add additional rules as needed.

   For this lab, I will temporarily allow outbound traffic using **All Protocols** with the destination CIDR `0.0.0.0/0`. This is required for installing Telnet. After the installation, I will remove this broad egress rule and retain only the required TCP egress rule.

   ![Public Security List Rules](ADD-YOUR-SCREENSHOT-HERE)

5. Click **Create Security List**.

   ![Public Security List Created](ADD-YOUR-SCREENSHOT-HERE)

### 4.2 Security List for the Private Subnet

1. Navigate to **Security Lists** and click **Create Security List**.

   ![Create Private Security List](ADD-YOUR-SCREENSHOT-HERE)

2. Enter the security list **Name** and choose the appropriate **Compartment**.

   ![Private Security List Details](ADD-YOUR-SCREENSHOT-HERE)

3. Configure the required rules:
   - Use **Another Ingress Rule** to add inbound traffic rules.
   - Use **Another Egress Rule** if outbound rules are required.
   
   For this lab, I do not require an egress rule for the private subnet, so I will configure only the necessary ingress rule.

   ![Private Security List Rules](ADD-YOUR-SCREENSHOT-HERE)

4. Click **Create Security List**.

   ![Private Security List Created](ADD-YOUR-SCREENSHOT-HERE)

## 5. Attach Security Lists to Subnets

After creating the custom security lists, they must be associated with their respective subnets.

### 5.1 Attach the Security List to the Public Subnet

1. Navigate to the required subnet:

   ```text
   Navigation Menu
       > Networking
       > Virtual Cloud Networks
       > Select the VCN
       > Subnets
       > public_subnet
       > Security
       > Add Security List
   ```

   ![Public Subnet Security Settings](ADD-YOUR-SCREENSHOT-HERE)

2. Select the appropriate **Compartment** and choose the custom **Security List**.
3. Click **Add Security List**.

   ![Select Public Security List](ADD-YOUR-SCREENSHOT-HERE)

4. Remove the default security list from the subnet. When the confirmation dialog appears, select **Remove** again.

   ![Remove Default Security List](ADD-YOUR-SCREENSHOT-HERE)

   ![Confirm Removal](ADD-YOUR-SCREENSHOT-HERE)

   ![Public Security List Attached](ADD-YOUR-SCREENSHOT-HERE)

### 5.2 Attach the Security List to the Private Subnet

1. Open the private subnet and navigate to its security settings:

   ```text
   Navigation Menu
       > Networking
       > Virtual Cloud Networks
       > Select the VCN
       > Subnets
       > private_subnet
       > Security
       > Add Security List
   ```

   ![Private Subnet Security Settings](ADD-YOUR-SCREENSHOT-HERE)

2. Choose the relevant **Compartment**, select the custom **Security List**, and click **Add Security List**.

   ![Select Private Security List](ADD-YOUR-SCREENSHOT-HERE)

3. Remove the default security list. Confirm the action by clicking **Remove** in the confirmation dialog.

   ![Remove Default Security List](ADD-YOUR-SCREENSHOT-HERE)

   ![Confirm Removal](ADD-YOUR-SCREENSHOT-HERE)

   ![Private Security List Attached](ADD-YOUR-SCREENSHOT-HERE)

## 6. Gateway

A **Gateway** is an intermediate networking component that provides a connection between separate networks. It acts as an entry and exit point for network traffic and helps direct packets towards their intended destinations.

In OCI, gateways are created at the VCN level and provide connectivity between the VCN and other networks or services.

A gateway can be understood as a network traffic controller that receives packets, examines their destination, and forwards them through the appropriate path.

### Understanding Related Terms

**Node:** A node is a physical or virtual device connected to a network that can send, receive, or process data. Examples include laptops, smartphones, printers, and database servers.

Nodes can broadly be grouped into:

- **Endpoint (Host) Nodes:** Devices that generate or receive network traffic, such as computers and servers.
- **Intermediary Nodes:** Devices such as routers and gateways that help forward traffic between networks.

**Distinct Networks:** These are separate network environments that cannot communicate directly at the local network level without an appropriate intermediary or routing mechanism.

### 6.1 Create an Internet Gateway

An **Internet Gateway (IGW)** enables resources in a VCN to communicate with the public internet when the necessary routing and security rules are configured.

1. Navigate to the Internet Gateway section:

   ```text
   Navigation Menu
       > Networking
       > Virtual Cloud Networks
       > Select VCN (hub_vcn-manual)
       > Gateways
       > Internet Gateways
       > Create Internet Gateway
   ```

   ![Create Internet Gateway](ADD-YOUR-SCREENSHOT-HERE)

2. Enter the gateway **Name** and select the required **Compartment**.

   ![Internet Gateway Details](ADD-YOUR-SCREENSHOT-HERE)

3. A route table has not been created yet in this lab. If you already have one and want to associate it during gateway creation:
   - Expand **Advanced Options**.
   - Select the relevant **Compartment**.
   - Choose the required **Route Table**.
   - Click **Create Internet Gateway**.

   ![Internet Gateway Advanced Options](ADD-YOUR-SCREENSHOT-HERE)

## 7. Routing

A **Route** is an instruction that identifies the path network traffic should follow to reach a particular destination.

A **Route Table** contains a collection of these routing instructions. In OCI, route tables are created as VCN resources and associated with subnets to control how traffic from those subnets is forwarded.

The gateway provides the connection to another network, while the route table determines which destination traffic should be sent through that gateway.

### How Routing Works

The following simplified flow illustrates internet communication from an instance:

**Outgoing Traffic:**

```text
Instance
   ↓
Security List (Egress Rules)
   ↓
Subnet Route Table
   ↓
Internet Gateway
   ↓
Remote Server
```

**Incoming Traffic:**

```text
Remote Server
   ↓
Internet Gateway
   ↓
Security List (Ingress Rules)
   ↓
Instance
```

### 7.1 Create a Route Table

1. Navigate to the Route Tables section of the VCN:

   ```text
   Navigation Menu
       > Networking
       > Virtual Cloud Networks
       > Select VCN (hub_vcn-manual)
       > Routing
       > Create Route Table
   ```

   ![Create Route Table](ADD-YOUR-SCREENSHOT-HERE)

2. Enter a suitable **Name** and select the required **Compartment**.

   ![Route Table Details](ADD-YOUR-SCREENSHOT-HERE)

3. Click **Another Route Rule** and choose the appropriate **Target Type**.

   ![Add Route Rule](ADD-YOUR-SCREENSHOT-HERE)

   ![Select Target Type](ADD-YOUR-SCREENSHOT-HERE)

4. Configure the route rule with the following details:
   - **Destination CIDR Block:** `0.0.0.0/0`
   - **Compartment:** Select the compartment containing the Internet Gateway.
   - **Target Internet Gateway:** Select the Internet Gateway created earlier.

   ![Configure Internet Gateway Route](ADD-YOUR-SCREENSHOT-HERE)

5. Click **Create** to save the route table.

   ![Create Route Table](ADD-YOUR-SCREENSHOT-HERE)

   ![Route Table Created](ADD-YOUR-SCREENSHOT-HERE)

### 7.2 Associate the Route Table with the Public Subnet

The public subnet must use the route table containing the Internet Gateway route.

1. Navigate to the public subnet:

   ```text
   Navigation Menu
       > Networking
       > Virtual Cloud Networks
       > Select VCN (hub_vcn-manual)
       > Subnets
       > public_subnet
       > Actions
       > Edit
   ```

   ![Edit Public Subnet](ADD-YOUR-SCREENSHOT-HERE)

2. Select the newly created **Route Table** from the dropdown list.
3. Click **Save Changes**.

   ![Select Route Table](ADD-YOUR-SCREENSHOT-HERE)

4. Verify that the updated route table is associated with the public subnet.

   ![Verify Route Table Association](ADD-YOUR-SCREENSHOT-HERE)

## 8. Create Public and Private Instances

After configuring the VCN, subnets, security lists, Internet Gateway, and routing, the environment is ready for deploying compute instances.

Create the required instances in their respective subnets:

- **Public Instance:** Place the instance in the public subnet.
- **Private Instance:** Place the instance in the private subnet.

The attached screenshot illustrates the instance creation setup.

![Create Public and Private Instances](ADD-YOUR-SCREENSHOT-HERE)
