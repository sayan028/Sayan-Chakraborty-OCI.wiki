# Stateless vs Stateful Security Lists in OCI

## 1. Introduction

In Oracle Cloud Infrastructure (OCI), Security Lists are used to control incoming and outgoing network traffic for resources deployed inside a subnet.

A Security List works like a virtual firewall and contains two types of rules:

- **Ingress Rules:** Control incoming network traffic.
- **Egress Rules:** Control outgoing network traffic.

OCI provides two connection-tracking options when configuring Security List rules:

1. Stateful
2. Stateless

The main difference between these two options is how OCI handles response traffic.

- **Stateful:** OCI automatically tracks connections and permits corresponding response traffic.
- **Stateless:** OCI does not track connections. We must explicitly configure rules for both directions of communication.

## 2. Understanding Stateful Rules

A Stateful rule maintains connection tracking.

When an instance sends a request to another instance, OCI tracks the connection. The corresponding response traffic is automatically allowed without requiring an additional reverse-direction rule.

### Example

Suppose we have two compute instances:

- `bastion-server`
- `bastion2-server`

If `bastion-server` sends a request to `bastion2-server`, and the destination instance allows the incoming request through its ingress rule, the corresponding response traffic is automatically permitted by OCI.

We do not need to create a separate reverse-direction rule specifically for the response.

### Key Points

- OCI maintains connection tracking.
- Corresponding response traffic is automatically permitted.
- Separate reverse-direction rules are not required for response traffic.
- Stateful rules simplify firewall configuration.

## 3. Understanding Stateless Rules

A Stateless rule does not maintain connection tracking.

OCI evaluates incoming and outgoing traffic independently. Allowing traffic in one direction does not automatically permit response traffic in the opposite direction.

We must explicitly configure the required ingress and egress rules.

### Example

Suppose `bastion-server` sends a ping request to `bastion2-server`.

For successful ICMP communication using Stateless rules, we need to allow:

1. Outgoing ICMP request from `bastion-server`.
2. Incoming ICMP request to `bastion2-server`.
3. Outgoing ICMP reply from `bastion2-server`.
4. Incoming ICMP reply to `bastion-server`.

If any required rule is missing, ping communication may fail.

### Key Points

- OCI does not maintain connection tracking for Stateless traffic.
- Both directions of communication must be explicitly permitted.
- Separate ingress and egress permissions are required.
- Stateless rules provide more granular control over network traffic.

## 4. Difference Between Stateful and Stateless Rules

| Parameter | Stateful | Stateless |
|---|---|---|
| Connection Tracking | Enabled | Disabled |
| Response Traffic | Automatically permitted | Must be explicitly permitted |
| Reverse Rules | Not required for corresponding responses | Required |
| Configuration | Simple | Requires more rules |
| Traffic Evaluation | Tracks connections | Evaluates traffic independently |
| Firewall Control | Connection-oriented | Explicit rule-based control |

## 5. Practical Lab – Testing Stateful vs Stateless Using Ping

Now let's understand the actual behaviour through a practical lab.

### Lab Environment

We have created two compute instances inside the same public subnet.

| Configuration | Details |
|---|---|
| VCN Name | `hub-vcn` |
| Subnet Name | `public subnet-hub-vcn` |
| Subnet CIDR | `10.0.0.0/24` |
| Instance 1 | `bastion-server` |
| Instance 2 | `bastion2-server` |
| Protocol | ICMP |
| Testing Command | `ping` |

### Step 1: Find Private IP Addresses

First, connect to both instances through SSH.

Execute the following command to identify their private IP addresses:

```bash
hostname -i
```

We will use these private IP addresses to test connectivity between the two instances.

### Step 2: Understand ICMP Ping

When we execute the ping command, the system sends an ICMP Echo Request and expects an ICMP Echo Reply.

| ICMP Type | Description |
|---|---|
| Type 8 | Echo Request |
| Type 0 | Echo Reply |

For successful ping communication, the request must reach the destination and the reply must return to the source.

Example:

```bash
ping <destination-private-ip>
```

## 6. Testing Different Security List Configurations

### Scenario 1: Default Stateful Egress Only

In our initial lab configuration, the Security List has a Stateful egress rule allowing all outbound traffic, but no ingress rule allowing ICMP Echo Requests.

**Testing:**

From `bastion-server`:

```bash
ping <bastion2-server-private-ip>
```

**Observation:**

- The outgoing ICMP request is permitted by the egress rule.
- The destination instance receives the request.
- Its ingress configuration does not permit the ICMP request.
- The ping fails.

A reverse-direction ping is a separate ICMP request, not an automatic response to the earlier ping. Therefore, each direction must be evaluated independently.

### Scenario 2: Stateless Egress Only

Now enable the Stateless option on the default egress rule.

**Configuration:**

1. Open the Security List.
2. Navigate to Egress Rules.
3. Click the Actions menu beside the default egress rule.
4. Select Edit.
5. Enable Stateless.
6. Save Changes.

**Testing:**

From `bastion-server`:

```bash
ping <bastion2-server-private-ip>
```

From `bastion2-server`:

```bash
ping <bastion-server-private-ip>
```

**Observation:**

Both ping tests fail in our lab because the required ICMP ingress permissions are missing.

Enabling Stateless on the egress rule also means OCI will not automatically allow corresponding response traffic through connection tracking.

### Scenario 3: Stateless Ingress and Stateless Egress

Now we will create separate Stateless ICMP ingress and egress rules.

First, remove the existing ICMP-specific rules to keep the configuration clean.

**Important:** Do not modify the TCP ingress rule used for SSH access.

#### A. Create Stateless Ingress Rule

Navigate to:

VCN → Security Lists → Select Security List → Ingress Rules → Add Ingress Rules.

Configure the following:

| Setting | Value |
|---|---|
| Stateless | Enabled |
| Source CIDR | `10.0.0.0/24` |
| IP Protocol | ICMP |
| Description | Allow Stateless ICMP Ingress |

Click **Add Ingress Rules**.

#### B. Create Stateless Egress Rule

Navigate to Egress Rules → Add Egress Rules.

Configure the following:

| Setting | Value |
|---|---|
| Stateless | Enabled |
| Destination CIDR | `10.0.0.0/24` |
| IP Protocol | ICMP |
| Description | Allow Stateless ICMP Egress |

Click **Add Egress Rules**.

#### C. Test Connectivity

From `bastion-server`:

```bash
ping <bastion2-server-private-ip>
```

From `bastion2-server`:

```bash
ping <bastion-server-private-ip>
```

**Observation: Both ping tests are successful in our lab.**

**Why does it work?**

Both ingress and egress rules explicitly permit ICMP traffic between the instances.

Since the rules are Stateless, OCI does not automatically allow response traffic through connection tracking. However, the required traffic in both directions is permitted by the configured rules.

### Scenario 4: Stateful Ingress and Stateful Egress

Now we will modify both ICMP rules and disable the Stateless option.

**Configuration:**

1. Open the ICMP ingress rule.
2. Click Edit.
3. Disable Stateless.
4. Save Changes.
5. Repeat the same process for the ICMP egress rule.

Both rules will now operate in Stateful mode.

**Testing:**

From `bastion-server`:

```bash
ping <bastion2-server-private-ip>
```

From `bastion2-server`:

```bash
ping <bastion-server-private-ip>
```

**Observation: Both ping tests are successful in our lab.**

**Why does it work?**

Both instances have the required Stateful ingress and egress permissions.

When an ICMP request is permitted, OCI tracks the connection and automatically permits its corresponding response traffic.

### Scenario 5: Stateful Ingress Only

In this scenario, we will keep the Stateful ICMP ingress rule and remove the ICMP egress rule.

**Configuration:**

1. Navigate to Egress Rules.
2. Delete the ICMP egress rule.
3. Keep the Stateful ICMP ingress rule.

**Testing:**

From `bastion-server`:

```bash
ping <bastion2-server-private-ip>
```

From `bastion2-server`:

```bash
ping <bastion-server-private-ip>
```

**Observation: Both ping tests failed in our lab.**

**Why does it fail?**

An ingress rule permits incoming traffic, but it does not independently authorize an instance to initiate outgoing ICMP requests.

Without an applicable egress permission, the outgoing ping request cannot reach its destination.

### Scenario 6: Stateless Ingress Only

Finally, we will enable Stateless on the ICMP ingress rule and keep the ICMP egress rule removed.

**Configuration:**

1. Navigate to Ingress Rules.
2. Edit the ICMP ingress rule.
3. Enable Stateless.
4. Save Changes.
5. Ensure there is no other applicable ICMP egress permission.

**Testing:**

From `bastion-server`:

```bash
ping <bastion2-server-private-ip>
```

From `bastion2-server`:

```bash
ping <bastion-server-private-ip>
```

**Observation: Both ping tests failed in our lab.**

**Why does it fail?**

Although the ingress rule permits incoming ICMP traffic, there is no matching egress permission for initiating the ping requests.

Additionally, Stateless rules do not automatically permit response traffic.

Therefore, communication cannot be completed.

## 7. Final Lab Observation Table

The following table summarises the results of all six configurations tested during our lab.

| Security List Configuration | Ping Result |
|---|---|
| Default Stateful Egress Only | Initial ping fails |
| Stateless Egress Only | Fails |
| Stateless Ingress + Stateless Egress | Successful |
| Stateful Ingress + Stateful Egress | Successful |
| Stateful Ingress Only | Fails |
| Stateless Ingress Only | Fails |

*Note: These are the intended lab observations. Actual results depend on all applicable Security Lists, NSGs, routing and instance firewall rules.*

## 8. Important Concepts to Remember

1. **Security Lists are associated with subnets:** They control traffic for the VNICs of instances within the associated subnet.
2. **Ingress means incoming traffic:** It controls which traffic is allowed to enter an instance.
3. **Egress means outgoing traffic:** It controls which traffic an instance can send out.
4. **Stateful means connection tracking:** OCI automatically permits corresponding response traffic.
5. **Stateless means no automatic connection tracking:** We must explicitly allow traffic in both directions.
6. **Rules are configured individually:** A Security List can contain both Stateful and Stateless rules.
7. **Multiple rules are additive:** An applicable allow rule in another associated Security List or NSG can also permit traffic.

## 9. Important Difference Through a Real Example

Suppose we want to establish SSH connectivity from one instance to another.

**Using Stateful Rules:**

- Allow TCP port 22 through the destination's ingress rule.
- The corresponding SSH response traffic is automatically permitted.

**Using Stateless Rules:**

- Allow TCP port 22 through the destination's ingress rule.
- Allow the corresponding return traffic through the source's ingress rule.
- Ensure the required outgoing traffic is also permitted.

This is why Stateless configurations generally require more detailed rule management.

## 10. Conclusion

Through this practical lab, we learned how Stateful and Stateless Security Lists work in Oracle Cloud Infrastructure.

We tested different combinations of ingress and egress rules using two compute instances in the same public subnet.

The most important learning is that **Stateful rules automatically handle corresponding response traffic, whereas Stateless rules require us to explicitly configure permissions for both directions.**

Understanding these differences will help us design better network security configurations in OCI and troubleshoot connectivity issues more effectively.
