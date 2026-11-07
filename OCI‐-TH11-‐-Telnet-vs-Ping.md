
# Telnet Application vs Ping Command in OCI

## 1. Introduction

In networking, Telnet and Ping are two different tools used to test network connectivity.

Although both can help us troubleshoot network-related problems, they work differently and serve different purposes.

- **Ping:** Used to check whether a destination is reachable over the network using ICMP.
- **Telnet:** Used to test whether a TCP connection can be established with a particular destination IP address and port number.

In this lab, we will understand the differences between Telnet and Ping by using two compute instances deployed in the same OCI public subnet.

## 2. Understanding the Ping Command

Ping is a network utility used to check the reachability of another device or server over an IP network.

It works using the ICMP (Internet Control Message Protocol).

When we execute the ping command, the source machine sends an ICMP Echo Request to the destination machine. If the destination allows the request and responds successfully, we receive an ICMP Echo Reply.

### ICMP Types

| ICMP Type | Description |
|---|---|
| Type 8 | Echo Request |
| Type 0 | Echo Reply |

### Ping Command Syntax

```bash
ping <destination-ip-address>
```

### Example

```bash
ping 10.0.0.20
```

Here, the source machine sends an ICMP request to the destination IP address `10.0.0.20`.

If the destination responds, we receive replies showing that ICMP communication is working.

### Expected Output

```text
64 bytes from 10.0.0.20: icmp_seq=1 ttl=64 time=0.5 ms
64 bytes from 10.0.0.20: icmp_seq=2 ttl=64 time=0.4 ms
64 bytes from 10.0.0.20: icmp_seq=3 ttl=64 time=0.6 ms
```

### What Does Ping Actually Test?

- Whether the destination responds to ICMP requests.
- Basic IP network reachability.
- Round-trip time between source and destination.
- Packet loss during communication.

**Important:** Successful ping does not guarantee that a particular application or TCP port is working.

Similarly, ping can fail even when an application is accessible because ICMP traffic may be blocked by firewall rules.

## 3. Understanding the Telnet Application

Telnet is a network protocol that operates over TCP.

The Telnet client can establish a TCP connection with a destination IP address using a specified port number.

Unlike Ping, which checks ICMP communication, Telnet helps us verify whether a particular TCP port is reachable.

It is commonly used for basic network troubleshooting.

### Telnet Command Syntax

```bash
telnet <destination-ip-address> <port-number>
```

### Example

```bash
telnet 10.0.0.20 22
```

Here:

- `10.0.0.20` is the destination IP address.
- `22` is the TCP port number.
- Telnet attempts to establish a TCP connection with port 22 on the destination instance.

If the connection is successful, it indicates that the TCP connection to that port could be established.

### Common Port Numbers

| Port | Protocol / Service |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |

### Expected Output – Successful Connection

```text
Trying 10.0.0.20...
Connected to 10.0.0.20.
Escape character is '^]'.
```

This indicates that the TCP connection was successfully established.

To exit the Telnet session:

1. Press `Ctrl + ]`.
2. Type `quit`.
3. Press Enter.

### Expected Output – Failed Connection

```text
Trying 10.0.0.20...
Connection timed out.
```

This generally indicates that the TCP connection could not be established within the timeout period.

Possible reasons include:

- Required ingress rule is missing.
- Egress traffic is blocked.
- Destination port is not reachable.
- Network routing issues.
- Firewall is dropping the traffic.

Another possible output is:

```text
Trying 10.0.0.20...
Connection refused.
```

This generally means that the destination is reachable, but the TCP connection was actively rejected, commonly because no application is listening on that port.

## 4. Difference Between Telnet and Ping

| Parameter | Ping | Telnet |
|---|---|---|
| Purpose | Checks network reachability | Tests TCP port connectivity |
| Protocol | ICMP | TCP |
| Port Number | Not applicable | Required |
| Tests Specific Port | No | Yes |
| Connection Tracking | Depends on Security List rule type | Depends on Security List rule type |
| Common Usage | Network troubleshooting | Application port troubleshooting |
| Example | `ping 10.0.0.20` | `telnet 10.0.0.20 22` |

### Simple Explanation

**Ping:** Checks whether the destination responds to ICMP requests.

**Telnet:** Checks whether a TCP connection can be established with a particular port on the destination.

For example:

If Ping works but Telnet to port 22 fails, the destination may be reachable over ICMP, but TCP port 22 may be blocked or SSH may not be listening.

If Telnet to port 22 works but Ping fails, TCP port 22 may be accessible while ICMP traffic is blocked.

## 5. Practical Lab – Testing Ping and Telnet in OCI

Now let's perform practical testing using our existing OCI environment.

### Lab Environment

We have two compute instances deployed in the same public subnet.

| Configuration | Details |
|---|---|
| VCN Name | `hub-vcn` |
| Subnet Name | `public subnet-hub-vcn` |
| Subnet CIDR | `10.0.0.0/24` |
| Instance 1 | `bastion-server` |
| Instance 2 | `bastion2-server` |
| Network Testing Tools | Ping and Telnet |

### Step 1: Connect to Both Instances

First, connect to both instances using SSH.

Find the private IP addresses of both instances by executing:

```bash
hostname -i
```

We will use these private IP addresses for our connectivity tests.

### Step 2: Test Connectivity Using Ping

From `bastion-server`, execute:

```bash
ping <bastion2-server-private-ip>
```

This command sends ICMP Echo Requests to `bastion2-server`.

If the destination allows ICMP traffic and responds successfully, we will receive Echo Replies.

Now execute the same command from `bastion2-server` towards `bastion-server`.

```bash
ping <bastion-server-private-ip>
```

Observe whether both instances can communicate using ICMP.

### Step 3: Test Connectivity Using Telnet

Now we will test TCP connectivity between the two instances.

From `bastion-server`, execute:

```bash
telnet <bastion2-server-private-ip> 22
```

Here, we are testing whether TCP port 22 on `bastion2-server` is reachable.

If the connection is successful, Telnet will display a message similar to:

```text
Connected to <destination-ip>.
Escape character is '^]'.
```

This confirms that the TCP connection to port 22 was established.

Now test the reverse direction from `bastion2-server`:

```bash
telnet <bastion-server-private-ip> 22
```

Observe whether the TCP connection is successful.

**Note:** Port 22 must have an SSH service listening on the destination instance for this test to succeed.

## 6. Understanding OCI Security List Rules for Ping and Telnet

In OCI, Ping and Telnet require different protocol rules.

### A. Security List Rules for Ping

Ping uses ICMP.

To allow ping communication, we need appropriate ICMP rules.

| Rule Type | Protocol | Purpose |
|---|---|---|
| Ingress | ICMP | Allow incoming ICMP requests and replies |
| Egress | ICMP | Allow outgoing ICMP requests and replies |

For our lab, we can use the subnet CIDR:

`10.0.0.0/24`

### B. Security List Rules for Telnet

Telnet client connections use TCP.

For example, if we want to test SSH port 22 using Telnet, we need the following rules:

| Rule Type | Protocol | Destination Port |
|---|---|---|
| Ingress | TCP | 22 |
| Egress | TCP | Ephemeral return port range, when using Stateless rules |

The destination instance must also have an application listening on the tested port.

### Important Note About Stateful and Stateless Rules

**Stateful Rules:**

When the destination ingress rule allows the incoming TCP request, OCI automatically permits the corresponding response traffic.

**Stateless Rules:**

We must explicitly configure the required ingress and egress permissions for both directions of communication, including the appropriate TCP return traffic.

This is similar to what we learned in our previous lab on Stateful vs Stateless Security Lists.

## 7. Telnet vs Ping – Practical Examples

Let's understand some possible situations.

### Scenario 1: Ping Successful and Telnet Successful

- ICMP communication is permitted.
- The destination TCP port is reachable.
- An application is listening on the tested port.

**Result:** Both network reachability and the tested TCP connection are working.

### Scenario 2: Ping Successful but Telnet Failed

- ICMP communication is permitted.
- The tested TCP port may be blocked.
- The application may not be running.
- The application may not be listening on that port.

**Result:** The destination responds to Ping, but the tested TCP connection cannot be established.

### Scenario 3: Ping Failed but Telnet Successful

- ICMP traffic may be blocked.
- TCP traffic to the tested port is permitted.
- The application is listening on that port.

**Result:** Ping fails, but the TCP connection is successful.

### Scenario 4: Both Ping and Telnet Failed

Possible reasons include:

- Incorrect private IP address.
- Missing ingress or egress rules.
- Incorrect routing configuration.
- Instance-level firewall restrictions.
- Destination application or service is unavailable.

**Result:** Both tests fail, and we need to investigate the network and application configurations separately.

## 8. Important Points to Remember

1. Ping uses ICMP, whereas Telnet uses TCP.
2. Ping does not require a port number.
3. Telnet requires a destination IP address and TCP port number.
4. Ping checks ICMP reachability, not application availability.
5. Telnet helps identify whether a particular TCP port is reachable.
6. Successful Telnet does not guarantee that the application protocol or authentication is working correctly.
7. OCI Security Lists must have appropriate ingress and egress rules.
8. Stateful rules automatically permit corresponding response traffic.
9. Stateless rules require explicit permissions in both directions.
10. Telnet is not secure for remote login because it does not encrypt the session. SSH should be used for secure remote access.

## 9. Conclusion

Through this lab, we understood the difference between the Telnet application and the Ping command.

Both tools are useful for network troubleshooting, but they serve different purposes.

Ping helps us verify whether a destination responds to ICMP requests, whereas Telnet helps us test whether a TCP connection can be established with a specific port.

In OCI, understanding these differences is important when troubleshooting connectivity issues related to Security Lists, ingress rules, egress rules, and application ports.
