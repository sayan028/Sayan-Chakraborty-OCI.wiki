## 1. Introduction

In Oracle Cloud Infrastructure (OCI), we can create custom Security Lists to control network traffic according to our requirements.

As a good security practice, we can remove the default Security List from a subnet after creating and associating an appropriate custom Security List.

The process involves three main steps:

1. Create a new custom Security List.
2. Associate the custom Security List with the required subnet.
3. Configure the necessary Ingress and Egress Rules.

In this lab, we will create a custom Security List that allows SSH access through TCP and ICMP communication from specified IP addresses. We will then test the configuration using the `ping` command.

---

## 2. Create a Custom Security List

First, we need to create a new Security List in our VCN.

### Navigation

`Navigation Menu > Networking > Virtual Cloud Networks > VCN (hub-vcn) > Security > Create Security List`

<img width="1205" height="488" alt="image" src="https://github.com/user-attachments/assets/54e242d7-aac1-42dd-bf52-3fafd8294d49" />

Click **Create Security List** and provide the required information:

- **Name:** `custom-pub-sl`
- **Compartment:** Select the network compartment where the Security List should be created.

After entering the details, click **Create Security List**.

<img width="1210" height="490" alt="image" src="https://github.com/user-attachments/assets/7dff048b-077f-41ab-88c6-1f3130f77259" />

---

## 3. Associate the Custom Security List with the Subnet

Once the Security List has been created, we need to attach it to our public subnet.

### Navigation

`Navigation Menu > Networking > Virtual Cloud Networks > VCN (hub-vcn) > Subnets > Public Subnet > Security > Add Security List`

<img width="1029" height="426" alt="image" src="https://github.com/user-attachments/assets/2eb19445-7607-451c-a677-4b9ad8f1ea7a" />

In the Add Security List section, select the following:

- **Compartment:** Choose the network compartment.
- **Security List:** Select `custom-pub-sl`.

Click **Add Security List** to complete the association.

<img width="1208" height="492" alt="image" src="https://github.com/user-attachments/assets/8f186e7c-f515-4801-be98-a25cfcff280e" />

<img width="1022" height="440" alt="image" src="https://github.com/user-attachments/assets/73b70dc6-51c5-4015-bb79-2fb4bdc3b564" />

---

## 4. Configure Security List Rules

After associating the custom Security List with the subnet, open the newly added Security List from the subnet's Security section.

Navigate to the **Security Rules** section to configure the required Ingress and Egress Rules.

<img width="1022" height="440" alt="image" src="https://github.com/user-attachments/assets/d03be141-f5a7-4ef0-9133-79eec26f24d0" />
<img width="1018" height="434" alt="image" src="https://github.com/user-attachments/assets/14323d14-aa16-4bb4-b0c9-488c4ed8015b" /> 

### 4.1 Create an Ingress Rule

First, we will configure an Ingress Rule to permit remote SSH access and incoming ICMP traffic from our specified public IP address.

Configure the rule with the appropriate values:

- **Source Type:** CIDR
- **Source CIDR:** Your Public IP address with `/32`
- **IP Protocol:** TCP
- **Destination Port Range:** `22`
- **Description:** Allow SSH Access from My Public IP

<img width="1218" height="485" alt="image" src="https://github.com/user-attachments/assets/8e26af2c-b624-4008-947f-42fc4140948a" />

Add another Ingress Rule for ICMP traffic using the following configuration:

- **Source Type:** CIDR
- **Source CIDR:** Your Instance public subnet with `/24`
- **IP Protocol:** ICMP
- **Description:** Allow ICMP Ingress from Instance Public IP

<img width="1214" height="482" alt="image" src="https://github.com/user-attachments/assets/c5fc7ad8-b4c2-4f88-bd25-abaf888ea98f" />

Add another Ingress Rule for TCP traffic using the following configuration:

- **Source Type:** CIDR
- **Source CIDR:** Your Instance public subnet with `/24`
- **IP Protocol:** TCP
- **Description:** Allow SSH Access TCP Ingress from My Instance Public IP

Save the rules after entering the required details.

<img width="1209" height="476" alt="image" src="https://github.com/user-attachments/assets/5f102bbc-abc7-42ee-bf25-28a0aeb793cc" />

### 4.2 Create an Egress Rule

Next, we will add an Egress Rule to permit outgoing traffic.

Configure the rule with the following details:

- **Destination Type:** CIDR
- **Destination CIDR:** 0.0.0.0/0`
- **IP Protocol:** All Protocols
- **Description:** Allow all type of outgoing.

Click **Add Egress Rules** to save the configuration.

<img width="1209" height="481" alt="image" src="https://github.com/user-attachments/assets/4ac4bb2b-9f1f-44ec-9b09-a4fe91ddfdb7" />

### 4.2 We will remove the "Default Security List for hub_vcn", but we will not delete it.

<img width="1029" height="462" alt="image" src="https://github.com/user-attachments/assets/ffe2e64f-b971-4daa-811a-02618993dc59" />
<img width="1285" height="527" alt="image" src="https://github.com/user-attachments/assets/58cea7f9-0833-487e-8319-52ea4094179f" />

---

