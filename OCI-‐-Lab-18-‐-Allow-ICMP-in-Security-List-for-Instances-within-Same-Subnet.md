## Overview

In this lab, we will examine how different **Security List configurations** affect ICMP communication between two OCI compute instances.

We have created two instances named **bastion-server** and **bastion2-server**, both deployed in the same public subnet with the CIDR block `10.0.0.0/24`.

We will use the `ping` command to test connectivity between these instances under different Security List configurations. This practical exercise will help us understand the behaviour of **Ingress and Egress Rules** in OCI.

## Environment Setup

- **VCN:** hub-vcn
- **Subnet:** public subnet- (hub-vcn)
- **Subnet CIDR:** `10.0.0.0/24`
- **Instance 1:** bastion-server
- **Instance 2:** bastion2-server
- **Testing Protocol:** ICMP

---

## 1. Create a Security List

To create a new Security List, navigate to the following location:

**Navigation:**

`Navigation Menu > Networking > Virtual Cloud Networks > VCN (hub-vcn) > Security`

<img width="994" height="466" alt="image" src="https://github.com/user-attachments/assets/7197b22e-ea43-4aed-82ca-3333dec577fb" />

## 2. Associate the Security List with the Public Subnet

After creating the Security List, we need to associate it with our public subnet.

**Navigation:**

`Navigation Menu > Networking > Virtual Cloud Networks > VCN (hub-vcn) > Subnets > public subnet-hub-vcn > Security`

<img width="1270" height="521" alt="image" src="https://github.com/user-attachments/assets/67fdbfba-81f0-45eb-bfa2-0517a0915887" />

---

## 3. Default Configuration – Stateful Egress Only

When we create a VCN and subnet in OCI, a default Security List is automatically provided.

This default configuration contains rules that allow remote SSH access to the instances. However, it does not include the required ICMP Type 8 (Echo Request) and Type 0 (Echo Reply) rules for successful ping communication.

As a result, the ping test between our two instances will not work initially.

<img width="1006" height="426" alt="image" src="https://github.com/user-attachments/assets/1cc936e0-4f0e-491b-8a8e-8b3594d500f2" />

<img width="1247" height="426" alt="image" src="https://github.com/user-attachments/assets/66177d38-2fcf-46da-8ab6-38bc5787ab0d" />

<img width="1242" height="395" alt="image" src="https://github.com/user-attachments/assets/6bdbed2b-7625-4529-8191-ed294d9c2a00" />

### Find the Private IP Addresses

Before testing connectivity, log in to both compute instances and identify their private IP addresses.

Execute the following command:

```bash
hostname -i
```
<img width="1346" height="515" alt="image" src="https://github.com/user-attachments/assets/2e1599ba-29e7-409e-b9be-1392e2cd3f4b" />

We will use these private IP addresses as the destination when running the ping commands.

### Test 1 – Ping from bastion-server

First, execute the `ping` command from **bastion-server** towards **bastion2-server**.

The packet successfully leaves bastion-server because the default Egress Rule allows all outgoing traffic.

However, when the ICMP packet reaches bastion2-server, its Ingress Rules do not permit the request. Therefore, the incoming packet is dropped and the ping test fails.

<img width="1346" height="513" alt="image" src="https://github.com/user-attachments/assets/8f414147-27c8-4f7c-a387-0e7220f7ccf7" />

### Test 2 – Ping from bastion2-server

Now execute the ping command from **bastion2-server** towards **bastion-server**.

In this test, the ping appears to work. However, the result is caused by the existing stateful connection-tracking behaviour rather than a properly permitted new ICMP request.

The earlier packet sent by bastion-server was recorded in the connection-tracking table. When bastion2-server initiates its ping, the previously recorded traffic can be accepted as return traffic.

This demonstrates how stateful connection tracking can affect the observed result of the ping test.

<img width="1472" height="400" alt="image" src="https://github.com/user-attachments/assets/fb33d735-4f73-4635-80df-6f36d4a8cce3" />

---

## 4. Enable Stateless on the Default ICMP Egress Rule

Next, we will modify the default ICMP Egress Rule by enabling the **Stateless** option.

To make this change:

1. Locate the relevant ICMP Egress Rule.
2. Open its **Actions** menu.
3. Select **Edit**.
4. Enable the **Stateless** option.
5. Click **Save Changes**.

<img width="978" height="262" alt="image" src="https://github.com/user-attachments/assets/5f1cc6e9-adb9-433c-88b8-493cdec832fa" />

<img width="968" height="422" alt="image" src="https://github.com/user-attachments/assets/c8e24c94-b727-4572-9ffe-d4bc3d050ba2" />

<img width="984" height="318" alt="image" src="https://github.com/user-attachments/assets/756ebf6f-7b8d-4959-a758-24328dd5f2aa" />

### Test 1 – Ping from bastion-server

Run the ping command again from bastion-server towards bastion2-server.

The test fails because the destination instance does not have a matching Ingress Rule to permit the incoming ICMP request.

<img width="667" height="510" alt="image" src="https://github.com/user-attachments/assets/b08bb622-edfc-4a2e-8534-1b58b8737088" />

### Test 2 – Ping from bastion2-server

Now perform the same test from bastion2-server towards bastion-server.

This test also fails. Enabling Stateless removes the previous stateful connection-tracking behaviour that allowed the earlier response traffic to pass.

<img width="687" height="508" alt="image" src="https://github.com/user-attachments/assets/9a37fe0c-ac49-49c2-9a41-50ddd985c183" />

---

## 5. Configure Stateless Ingress and Stateless Egress Rules for ICMP

In this configuration, we will create separate **Stateless Ingress and Egress Rules** to allow ICMP communication between the two instances.

### Remove Existing ICMP Rules

First, remove the existing ICMP-related Ingress and Egress Rules to avoid conflicts with the new configuration.

**Important:** Do not remove the default TCP Ingress Rule used for SSH access.

<img width="990" height="346" alt="image" src="https://github.com/user-attachments/assets/74be86f7-c9d7-40a0-99e2-21bf620171ce" />
<img width="1232" height="382" alt="image" src="https://github.com/user-attachments/assets/64d05468-d0be-4dce-8231-45709463b6b4" />
<img width="982" height="293" alt="image" src="https://github.com/user-attachments/assets/bfe826fe-2385-4451-ac01-61c87277da00" />
<img width="1226" height="357" alt="image" src="https://github.com/user-attachments/assets/7a9f07b3-fd1b-4975-a875-d2d11bb9d5e9" />

### Create a Ingress Rule

Now Add a new Ingress Rule with the following settings:

- **Stateless:** Enabled
- **Source CIDR:** `10.0.0.0/24`
- **IP Protocol:** ICMP
- **Description:** Allow ICMP Ingress Traffic

After entering the details, click **Add Ingress Rules**.

<img width="1190" height="398" alt="image" src="https://github.com/user-attachments/assets/f320510e-e123-4dcb-97fd-4d193f9c8288" />
<img width="1210" height="366" alt="image" src="https://github.com/user-attachments/assets/88afefbe-9326-464e-a822-07e2b27ffe5a" />

### Create a Egress Rule

Next, add an Egress Rule with the following configuration:

- **Stateless:** Enabled
- **Destination CIDR:** `10.0.0.0/24`
- **IP Protocol:** ICMP
- **Description:** Allow ICMP Egress Traffic

Click **Add Egress Rules** to save the configuration.

<img width="1206" height="408" alt="image" src="https://github.com/user-attachments/assets/7191632a-228c-430e-b929-446844d9ea23" />
<img width="1225" height="326" alt="image" src="https://github.com/user-attachments/assets/a143aee7-9035-4aeb-8cfe-1d167138210b" />

### Test 1 – Ping from bastion-server

Run the ping command from bastion-server towards bastion2-server.

The ping test is now successful because the Stateless Ingress and Egress Rules permit the required ICMP traffic.

<img width="907" height="482" alt="image" src="https://github.com/user-attachments/assets/f5149f0a-2946-4ad8-97e5-2bf59fc18d05" />

### Test 2 – Ping from bastion2-server

Repeat the test from bastion2-server towards bastion-server.

The communication is also successful in this direction because the required ICMP traffic is allowed by the Stateless rules.

<img width="907" height="510" alt="image" src="https://github.com/user-attachments/assets/fdd63bf3-887f-4f9d-a0ef-4d242641de4c" />

---
## **Key Learning**

Through this lab, we understood how Stateful and Stateless rules behave when controlling ICMP traffic in OCI.

- Stateful Rules: OCI automatically tracks connections and allows corresponding response traffic without requiring a separate reverse-direction rule.
- Stateless Rules: Both directions of communication must be explicitly permitted through appropriate ingress and egress rules.
- Ingress Rules: Control incoming network traffic.
- Egress Rules: Control outgoing network traffic.
- ICMP: The protocol used by the ping command to test network reachability.

**Conclusion:** To establish reliable ICMP communication between two instances using Stateless rules, we must configure the required ingress and egress permissions on the Security List.