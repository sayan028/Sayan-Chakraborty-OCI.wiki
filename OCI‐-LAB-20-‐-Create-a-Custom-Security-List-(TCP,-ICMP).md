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

## 5. Testing the Custom Security List

Currently, I have only one compute instance, named **Bastion Server**, deployed in my public subnet.

Since I do not want to create another instance just for testing, I will use two different methods to verify the ICMP configuration:

1. Send ICMP packets from my Windows computer to the OCI instance.
2. Send ICMP packets from the OCI instance to an external destination such as `google.com`.

### 5.1 Send Packets to the OCI Instance

For the first test, we will initiate a ping request from our Windows computer towards the public IP address of the Bastion Server.

**Step 1:** Open Command Prompt (CMD) in Windows.

*[Insert Screenshot: Open Windows Command Prompt]*

**Step 2:** Execute the following command using the public IP address of your instance:

```bash
ping <Public-IP-of-Instance>
```

*[Insert Screenshot: Execute Ping Command from Windows]*

The ping request is successful because we have already created the required ICMP Ingress and Egress Rules for our public IP address.

The incoming ICMP request is permitted by the Ingress Rule, and the corresponding response traffic is allowed by the Stateful connection-tracking mechanism.

*[Insert Screenshot: Successful Ping Response from OCI Instance]*

---

### 5.2 Send Packets from the OCI Instance

For the second test, we will initiate a ping request from the Bastion Server towards an external destination.

Initially, our ICMP Egress Rule allows traffic only towards our own public IP address. Therefore, we need to modify the existing rule to permit ICMP traffic to all destinations.

**Step 1:** Return to the custom Security List and locate the ICMP Egress Rule created earlier.

**Step 2:** Open the Actions menu and select **Edit**.

**Step 3:** Change the Destination CIDR to:

```text
0.0.0.0/0
```

This allows outgoing ICMP traffic towards any IPv4 destination, subject to other applicable network controls.

*[Insert Screenshot: Edit ICMP Egress Rule]*

**Step 4:** Save the changes.

**Step 5:** Open your SSH application (PuTTY) and log in to the Bastion Server.

*[Insert Screenshot: Login to Bastion Server using PuTTY]*

**Step 6:** Execute the following command:

```bash
ping google.com
```

*[Insert Screenshot: Ping Command Executed in PuTTY]*

The ping test should now work because the Egress Rule permits ICMP traffic towards all IPv4 destinations.

*[Insert Screenshot: Successful Ping from Bastion Server]*

---

## 6. Remove the Custom Security List from the Subnet

If we no longer require the custom Security List, we can detach it from the subnet.

Navigate back to the subnet's Security section where we originally associated the custom Security List.

Locate `custom_SL-public_subnet-TCP-ICMP` and follow these steps:

1. Click the three-dot **Actions** menu beside the Security List.
2. Select **Remove**.
3. Confirm the operation by clicking **Remove** when prompted.

*[Insert Screenshot: Security List Actions Menu]*

*[Insert Screenshot: Confirm Removal of Security List]*

The custom Security List will now be detached from the subnet.

**Note:** Removing a Security List from a subnet does not terminate or delete the Security List itself.

---

## 7. Terminate the Custom Security List

If a custom Security List is no longer required, we can permanently delete it from the VCN.

However, it is recommended to remove or detach the Security List from the associated subnet before terminating it.

To terminate an inactive custom Security List, navigate to the location where we originally created it.

### Navigation

`Navigation Menu > Networking > Virtual Cloud Networks > VCN (hub-vcn) > Security`

Locate the custom Security List and follow these steps:

1. Click the three-dot **Actions** menu beside the Security List.
2. Select **Terminate**.
3. Confirm the operation by clicking **Terminate** when prompted again.

*[Insert Screenshot: Terminate Custom Security List]*

*[Insert Screenshot: Confirm Security List Termination]*

**Important:** OCI does not allow us to terminate the default Security List using this process. We should also ensure that the custom Security List is no longer associated with a subnet before deleting it.

### Required IAM Permissions

To terminate a Security List, the user must have the appropriate IAM permissions.

In my tenancy, I have administrator privileges, so I can perform this operation.

If you are not an administrator, your IAM administrator may need to provide the required permissions through an IAM Policy.

For example:

```text
Allow group <group_name> to manage virtual-network-family in compartment <compartment_name>
```

This policy allows the specified group to manage virtual networking resources within the given compartment.

---

## Conclusion

In this lab, we learned how to create and configure a custom Security List in OCI.

We associated the custom Security List with our public subnet and created TCP and ICMP rules to control incoming and outgoing network traffic.

We also performed two connectivity tests:

- Tested incoming ICMP communication from our Windows computer to the OCI Bastion Server.
- Tested outgoing ICMP communication from the Bastion Server to `google.com`.

Finally, we learned how to remove a custom Security List from a subnet and terminate it when it is no longer required.

**Key Learning:** Custom Security Lists allow us to define network access according to our requirements instead of relying entirely on the default Security List configuration.
