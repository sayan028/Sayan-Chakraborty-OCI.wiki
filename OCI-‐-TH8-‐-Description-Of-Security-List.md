# OCI Bastion Server and Security Lists

## Bastion Server

In Oracle Cloud Infrastructure (OCI), we use a **Virtual Cloud Network (VCN)** to enable communication between compute instances, load balancers, and other cloud resources, including connectivity to the internet.

Within a VCN, we generally create two types of subnets:

- **Public Subnet:** Used for resources that require direct communication with the internet.
- **Private Subnet:** Used to host backend resources that should remain protected from direct internet access.

For security reasons, backend servers are usually deployed in a private subnet. These instances are assigned only a **Private IP address**, which means they cannot be accessed directly from the public internet.

To establish an SSH connection to an instance, we need its IP address and the appropriate **private SSH key**. When accessing a private instance from outside the VCN, we can use a **Jump Server**, also known as a **Bastion Server**.

A Bastion Server works as an intermediate access point. An administrator first connects to the Bastion Server and then uses it to establish another connection to the private backend instance.

In OCI, the Bastion Server is commonly deployed in a public subnet. It has network connectivity that allows administrators to reach it and then securely access instances located in private subnets.

---

# Security List

OCI networking follows a **Default Deny** security approach. This means that network traffic is blocked unless an appropriate rule explicitly allows it.

This restriction applies to both internal communication and external communication. For example, instances cannot automatically exchange traffic even if they are connected to the same VCN.

### Examples of Local Network Communication

- Communication between instances within the same subnet, whether public or private.
- Communication between instances located in different subnets of the same VCN.
- Communication between instances belonging to different VCNs.

A **Security List** functions like a virtual firewall that defines which network traffic is permitted to enter or leave the resources within a subnet.

Security Lists are configured at the **subnet level**. Therefore, all instances connected to that subnet inherit the rules defined in its associated Security List.

Although the rules are associated with the subnet, OCI applies traffic filtering at the individual **Virtual Network Interface Card (VNIC)** level. As a result, an instance cannot communicate with other resources unless the applicable Security List rules permit that traffic.

## Parameters of a Security List

### 1. Direction of Traffic

Security Lists contain two main types of traffic rules:

- **Ingress Rule:** Specifies which incoming network traffic is permitted to reach instances within the subnet.
- **Egress Rule:** Defines which outgoing network traffic instances are allowed to send to other destinations.

### 2. Statefulness

Security List rules can be configured as either stateful or stateless.

- **Stateful (Default):** OCI keeps track of active connections. When incoming traffic is allowed, the corresponding response traffic is automatically permitted without requiring a separate rule.
- **Stateless:** OCI does not maintain connection information for the traffic. Both incoming and outgoing directions must be configured with appropriate rules. Stateless rules can be useful for high-volume network endpoints, such as load balancers, where reducing connection-tracking overhead is important.

### 3. Addressing

Addressing determines the IP range from which traffic can originate or to which it can be sent.

- **Source CIDR:** Used in Ingress Rules to identify the IP address range from which incoming traffic is allowed. For example:
  - `0.0.0.0/0` – Allows traffic from any IPv4 address.
  - `10.0.1.0/24` – Represents a specific internal network range.

- **Destination CIDR:** Used in Egress Rules to specify the destination IP address range to which outgoing traffic is permitted.

### 4. Protocols and Ports

These parameters identify the network protocol and port associated with the traffic.

- **IP Protocol:** Specifies the protocol used to transfer data between systems or between a server and an end user. Common examples include:
  - **Transmission Control Protocol (TCP)**
  - **User Datagram Protocol (UDP)**
  - **Internet Control Message Protocol (ICMP)**

- **Destination Port Range:** Specifies the port on the receiving system where the incoming traffic is expected. For example:
  - `22` – SSH
  - `443` – HTTPS

- **Source Port Range:** Represents the port from which the traffic originates on the sending device. In most configurations, this field is left as `All`.

- **ICMP Type and Code:** ICMP does not use TCP or UDP ports. Instead, traffic is identified through ICMP message types and codes. Examples include `0`, `3`, and `5`.

---

## Connection Tracking

**Connection Tracking** is the mechanism OCI uses with stateful rules to monitor active network connections. The firewall maintains this information in a temporary record known as a **State Table**.

For example, when a user opens a website hosted on a server, the browser sends a request to that server through a particular port.

The firewall checks the associated Security List to determine whether an Ingress Rule permits the incoming request. If an appropriate rule exists, the traffic is allowed to reach the server.

At the same time, OCI records the connection details in its State Table. These details include:

- Source IP address of the user's device.
- Destination IP address of the server.
- Network protocol being used.
- Relevant port information.

After processing the request, the server sends a response back to the user. When this response reaches the firewall, OCI checks the existing connection record in the State Table.

Since the connection has already been established and tracked, OCI automatically permits the return traffic without requiring a separate Egress Rule for that response.

Finally, the user's browser receives the requested information.

When the connection is closed or the tracking record expires due to inactivity, OCI removes the corresponding entry from the State Table.

**In simple terms:** Connection Tracking allows OCI to remember an established connection and automatically permit its return traffic when stateful rules are used.