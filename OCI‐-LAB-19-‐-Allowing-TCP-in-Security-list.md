
## 1. Introduction

As we know, the default Security List provided by Oracle Cloud Infrastructure (OCI) includes an Ingress Rule that allows us to connect to our compute instance remotely using **SSH (Secure Shell)**.

SSH is an Application Layer Protocol that uses **TCP (Transmission Control Protocol)** at the Transport Layer. By default, SSH communication takes place through TCP port `22`.

During our earlier Security List configuration and cleanup, we retained the default TCP Ingress Rule on port `22` because we still needed remote SSH access to our instances.

However, allowing SSH connections from every public IP address can expose our instances to unwanted access attempts.

To improve security, we can modify the TCP Ingress Rule so that SSH access is permitted only from specific public IP addresses.

Our public IP address is generally assigned by the **Internet Service Provider (ISP)**. Depending on the type of connection we use, the IP address may be either static or dynamic.

- **Static Public IP:** Remains the same unless the ISP or network configuration changes it.
- **Dynamic Public IP:** May change periodically or after events such as router restarts, power outages, or ISP network updates.

Therefore, when using a dynamic public IP, we need to update the Source CIDR in the OCI Security List whenever our public IP changes to maintain SSH connectivity.

In this lab, we will first remove the existing SSH Ingress Rule, observe what happens when we attempt to connect, and then create a new rule that allows TCP port `22` only from our own public IP address.

---

## 2. Remove the Existing TCP Ingress Rule

First, we will remove the default Ingress Rule that allows TCP traffic on port `22`.

Open the Security List associated with your instance's subnet.

Locate the TCP Ingress Rule and follow these steps:

1. Click the three-dot **Actions** menu beside the TCP rule.
2. Select **Remove**.
3. Confirm the removal if prompted.

<img width="1214" height="488" alt="image" src="https://github.com/user-attachments/assets/1b213198-2d38-4bb7-a51b-5a81a82cc56f" />

## 3. Test SSH Connectivity After Removing the Rule

After deleting the TCP Ingress Rule, try connecting to your compute instance using SSH.

You will notice that the connection fails because the Security List no longer permits incoming TCP traffic on port `22`.

Without this rule, the SSH connection request cannot reach the instance through the VNIC.

<img width="907" height="511" alt="image" src="https://github.com/user-attachments/assets/4d94946d-ec5e-42a4-b035-02e72d6ac9fe" />

This demonstrates why an appropriate TCP Ingress Rule is required for remote SSH access.

---

## 4. Find Your Public IP Address

Now we will create a new TCP Ingress Rule that permits SSH connections only from our public IP address.

To do this, first identify your current public IP address.

Open a website such as **What Is My IP Address** in your browser and note down the public IPv4 address displayed.

<img width="954" height="502" alt="image" src="https://github.com/user-attachments/assets/f412b171-336c-4b3d-98ea-1e6972ce1e84" />

We will use this IP address as the **Source CIDR** while configuring the new Security List rule.

For example, if your public IP address is `47.30.29.249`, the Source CIDR should be:

```text
47.30.29.249/32
```

The `/32` notation represents a single IPv4 address.

---

## 5. Create a TCP Ingress Rule for Your Public IP

Return to the OCI Console and open the Security List associated with your subnet.

Add a new Ingress Rule with the following configuration:

| Parameter | Value |
|---|---|
| Stateless | Disabled (Stateful) |
| Source Type | CIDR |
| Source CIDR | Your Public IP `/32` |
| IP Protocol | TCP |
| Destination Port Range | `22` |
| Description | Allow SSH Access from My Public IP |

After entering the required details, click **Add Ingress Rules** to save the configuration.

<img width="1008" height="450" alt="image" src="https://github.com/user-attachments/assets/3c92942d-0885-4e08-b7bc-d8ffe638c8ff" />

<img width="1206" height="484" alt="image" src="https://github.com/user-attachments/assets/8f925508-e6f6-4d0f-8760-8ac6636daa5a" />

Now SSH access is restricted to the public IP address specified in the Source CIDR rather than being open to all public IP addresses.

## 6. Allow SSH Access from Multiple Public IP Addresses

If we need to connect to the same instance from multiple locations or networks, we can add separate Ingress Rules for each public IP address.

To do this:

1. Click **Another Ingress Rule** while adding the rules.
2. Select CIDR as the source type.
3. Enter the additional public IP address with `/32`.
4. Select TCP as the IP Protocol.
5. Specify destination port `22`.
6. Add the rule.

Repeat the process for every additional public IP address that requires SSH access.

<img width="1206" height="478" alt="image" src="https://github.com/user-attachments/assets/73be83bc-0755-44eb-9929-673d283fc481" />

---

## 7. Verify SSH Connectivity

Once the new TCP Ingress Rule has been saved, try connecting to the instance again using your SSH application.

This time, the connection should be successful because the public IP address from which we are connecting matches the Source CIDR configured in the Security List.

<img width="650" height="422" alt="image" src="https://github.com/user-attachments/assets/38f72b5b-779a-4e7f-860b-30b1e72812ad" />

---

## Conclusion

In this lab, we learned how to control SSH access to an OCI compute instance by modifying its TCP Ingress Rule.

Initially, we removed the default TCP port `22` rule and observed that SSH connectivity stopped working. We then created a new Ingress Rule that allowed TCP traffic only from our specified public IP address.

We also learned how to permit SSH access from multiple public IP addresses by creating additional Ingress Rules.

**Key Learning:** Instead of allowing SSH access from all sources (`0.0.0.0/0`), restricting TCP port `22` to trusted public IP addresses helps reduce unwanted remote access attempts.

**Important:** If your ISP assigns a dynamic public IP address, check your current IP whenever it changes and update the corresponding Source CIDR in the OCI Security List.
