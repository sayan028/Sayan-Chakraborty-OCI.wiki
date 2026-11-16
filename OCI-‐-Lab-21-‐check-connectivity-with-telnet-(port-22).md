## 1. Introduction

In Oracle Cloud Infrastructure (OCI), we use different network protocols to test communication between compute instances.

Previously, we used the `ping` command to verify connectivity between instances. However, the `ping` command uses **ICMP (Internet Control Message Protocol)**, which only helps us check network reachability.

Sometimes, we need to verify whether a particular TCP port is accessible on a remote server. For this purpose, we can use the **Telnet application**.

**Telnet** is a network communication application that can establish a connection with a remote system using a specified TCP port.

In this lab, we will use Telnet application to check whether **TCP port 22 (SSH)** is accessible between two OCI compute instances.

### Understanding Ping vs Telnet

- **Ping:** Uses ICMP Echo Request and Echo Reply messages to check network reachability.
- **Telnet:** Uses TCP to check whether a connection can be established with a specific destination port.

For example, when we use Telnet with port `22`, we are checking whether the remote instance is accepting TCP connections on the SSH port.

**Important:** A successful Telnet connection to port `22` confirms that the TCP connection can be established. It does not mean that we have successfully logged in through SSH.

---

## 2. Lab Environment

For this practical exercise, we will use two compute instances deployed in the same public subnet.

| Configuration | Details |
|---|---|
| VCN | `hub-vcn` |
| Subnet | `public subnet-hub-vcn` |
| Subnet CIDR | `10.0.0.0/24` |
| Instance 1 | `bastion-server` |
| Instance 2 | `bastion2-server` |
| Protocol | TCP |
| Destination Port | `22` |
| Testing Application | Telnet |

Both instances are deployed in the same public subnet. We will use their private IP addresses to test connectivity.

---

## 3. Find the Private IP Addresses

First, log in to both compute instances using your SSH application.

Execute the following command to identify the private IP address of each instance:

```bash
hostname -i
```

Run this command on `bastion-server` and note down its private IP address.

*[Insert Screenshot: Private IP Address of bastion-server]*

Now execute the same command on `bastion2-server` and record its private IP address.

*[Insert Screenshot: Private IP Address of bastion2-server]*

We will use these private IP addresses while performing the Telnet connectivity test.

---

## 4. Understand the Required Security List Rules

Before testing Telnet connectivity, we need to ensure that the Security List permits TCP communication through port `22`.

Navigate to the following location:

`Navigation Menu > Networking > Virtual Cloud Networks > VCN (hub-vcn) > Security`

Alternatively, open the Security section of the public subnet:

`Navigation Menu > Networking > Virtual Cloud Networks > VCN (hub-vcn) > Subnets > public subnet-hub-vcn > Security`

*[Insert Screenshot: Security List Navigation]*

### Configure the TCP Ingress Rule

To allow Telnet connectivity to the destination instance, the Security List must contain an appropriate TCP Ingress Rule.

Configure the rule with the following parameters:

| Parameter | Value |
|---|---|
| Stateless | Disabled (Stateful) |
| Source Type | CIDR |
| Source CIDR | `10.0.0.0/24` |
| IP Protocol | TCP |
| Destination Port Range | `22` |
| Description | Allow TCP Port 22 |

This rule permits incoming TCP connections on port `22` from instances within the specified subnet.

*[Insert Screenshot: TCP Ingress Rule Configuration]*

### Configure the Egress Rule

The source instance must also be allowed to send outgoing TCP traffic towards the destination instance.

If the default Egress Rule already permits all outgoing traffic, no additional Egress Rule is required for this test.

For a more restricted configuration, ensure that the required TCP traffic towards the destination subnet is permitted.

*[Insert Screenshot: Security List Egress Configuration]*

**Note:** When using Stateful rules, OCI automatically permits matching return traffic for an established connection. With Stateless rules, the required traffic must be permitted independently in both directions.

---

## 5. Test Connectivity Using Telnet

Now that we have identified the private IP addresses and checked the Security List configuration, we can perform the connectivity test.

First, log in to `bastion-server` using PuTTY.

Execute the following command:

```bash
telnet <Private-IP-of-bastion2-server> 22
```

Replace `<Private-IP-of-bastion2-server>` with the actual private IP address of the destination instance.

*[Insert Screenshot: Execute Telnet Command from bastion-server]*

### Successful Connection

If TCP port `22` is accessible, Telnet will establish a connection and display a message similar to:

```text
Trying 10.0.0.X...
Connected to 10.0.0.X.
Escape character is '^]'.
```

This indicates that the TCP connection to port `22` has been successfully established.

*[Insert Screenshot: Successful Telnet Connection]*

### Close the Telnet Session

To exit the Telnet session:

1. Press `Ctrl + ]`.
2. At the Telnet prompt, type:

```text
quit
```

*[Insert Screenshot: Exit Telnet Session]*

---

## 6. Test Connectivity in the Opposite Direction

Now we will perform the same test from `bastion2-server` towards `bastion-server`.

Log in to `bastion2-server` and execute:

```bash
telnet <Private-IP-of-bastion-server> 22
```

Replace the placeholder with the actual private IP address of `bastion-server`.

*[Insert Screenshot: Telnet Command from bastion2-server]*

If the required Security List rules permit the connection, Telnet should successfully establish a TCP connection with port `22`.

*[Insert Screenshot: Successful Telnet Connection from bastion2-server]*

---

## 7. Understanding Telnet Connection Errors

If the TCP connection cannot be established, Telnet may display different error messages.

### Connection Timed Out

Example:

```text
Trying 10.0.0.X...
Connection timed out.
```

This generally indicates that the connection request did not receive a response within the allowed time.

Possible reasons include:

- The Security List does not permit the required TCP traffic.
- The destination instance is not reachable.
- The destination port is blocked by another network security control.
- A routing or network configuration issue exists.

### Connection Refused

Example:

```text
Trying 10.0.0.X...
Connection refused.
```

This indicates that the destination system responded but refused the TCP connection.

Possible reasons include:

- No application is listening on port `22`.
- The SSH service is stopped.
- The destination system is actively rejecting the connection.

---

## 8. Difference Between Ping and Telnet

Both commands are useful for network troubleshooting, but they test different things.

| Feature | Ping | Telnet |
|---|---|---|
| Protocol | ICMP | TCP |
| Purpose | Checks network reachability | Checks TCP port connectivity |
| Port Number | Not applicable | Requires a destination port |
| Example | `ping 10.0.0.10` | `telnet 10.0.0.10 22` |
| Successful Result | Receives Echo Reply | Establishes TCP connection |
| Application Login | Does not perform login | Does not perform SSH login |

### Practical Example

Suppose we execute:

```bash
ping <Private-IP-of-bastion2-server>
```

If the command succeeds, it indicates that the destination is responding to ICMP Echo Requests.

However, this does not guarantee that SSH is accessible.

Now execute:

```bash
telnet <Private-IP-of-bastion2-server> 22
```

If Telnet connects successfully, it confirms that a TCP connection can be established with port `22`.

Therefore, Ping and Telnet provide different information and can be used together when troubleshooting network connectivity.

---

## Conclusion

In this lab, we learned how to use the Telnet application to test TCP connectivity between two OCI compute instances.

We used two instances, `bastion-server` and `bastion2-server`, deployed in the same public subnet and tested communication through TCP port `22`.

We also understood the difference between the `ping` command and Telnet.

**Key Learning:**

- Ping uses ICMP to check network reachability.
- Telnet uses TCP to verify whether a particular destination port is accessible.
- A successful Telnet connection to port `22` confirms TCP connectivity but does not authenticate the user or establish an SSH session.
- Security List rules must permit the required traffic for the connection to work.
