
# AWS Security Groups and Network ACLs (NACLs)

## 1. Why Do We Need Them?

A VPC provides network isolation, but we still need to control which resources can communicate with each other.

AWS provides two important network security mechanisms:

- **Security Groups (SGs):** Control traffic to and from network interfaces associated with AWS resources.
- **Network Access Control Lists (NACLs):** Control traffic entering and leaving a subnet.

Both act as virtual firewalls, but they work at different levels and have different rule-processing behavior.

## 2. Security Groups

A Security Group is a virtual firewall associated with a resource's network interface (ENI). For an EC2 instance, it controls the traffic allowed to reach and leave that instance.

### Important characteristics

- Operates at the network-interface/resource level.
- Is stateful.
- Supports allow rules only; there are no explicit deny rules.
- Has inbound and outbound rules.
- Evaluates all applicable rules together.
- Can reference another Security Group as a source or destination.
- Multiple Security Groups can be associated with a network interface.

### Stateful behavior

Stateful means AWS tracks the connection.

For example:

1. A user sends an HTTP request to an EC2 web server on TCP port 80.
2. The Security Group allows inbound TCP port 80.
3. The server sends a response.
4. The response is automatically allowed by the Security Group.

You do not need a separate outbound rule just to allow the response to that inbound connection.

The same principle applies to outbound connections: response traffic is automatically allowed back in.

### Default behavior

- A newly created Security Group has no inbound rules.
- A newly created Security Group allows all outbound traffic by default.
- The default Security Group of a VPC has rules that allow communication between resources associated with that same Security Group.

Do not assume every Security Group has the same rules. Check its actual configuration.

### Example: Web server Security Group

| Type | Protocol | Port | Source |
|---|---|---:|---|
| HTTP | TCP | 80 | 0.0.0.0/0 |
| HTTPS | TCP | 443 | 0.0.0.0/0 |
| SSH | TCP | 22 | Your public IP/32 |

This example allows public web traffic but restricts SSH access to a specific IP address.

Avoid allowing SSH from `0.0.0.0/0` unless there is a specific, temporary reason.

## 3. Network ACLs (NACLs)

A Network ACL is a firewall that operates at the subnet level.

It controls traffic entering and leaving the subnet, affecting resources in that subnet.

### Important characteristics

- Operates at the subnet level.
- Is stateless.
- Supports both allow and deny rules.
- Has separate inbound and outbound rule lists.
- Evaluates rules in ascending numerical order.
- Stops evaluating once it finds a matching rule.
- Each subnet is associated with exactly one NACL at a time.
- One NACL can be associated with multiple subnets.

### Stateless behavior

Stateless means AWS does not automatically remember the connection.

For example:

1. A client sends an HTTP request to an EC2 instance on TCP port 80.
2. The NACL must allow inbound TCP port 80.
3. The server sends a response.
4. The NACL must separately allow the response traffic in the outbound direction.

If the outbound rule does not allow the response traffic, the connection may fail even though inbound traffic is allowed.

### Rule evaluation

NACL rules have rule numbers. AWS evaluates them from the lowest number to the highest.

Example:

| Rule number | Type | Port | Source | Action |
|---:|---|---:|---|---|
| 100 | SSH | 22 | 203.0.113.10/32 | ALLOW |
| 110 | SSH | 22 | 0.0.0.0/0 | DENY |
| * | All traffic | All | 0.0.0.0/0 | DENY |

If traffic matches rule 100, it is allowed and AWS does not evaluate rule 110.

The `*` rule is the final default rule. If no numbered rule matches, traffic is denied.

### Default and custom NACLs

- The default NACL allows all inbound and outbound traffic by default.
- A newly created custom NACL denies all inbound and outbound traffic until rules are added.
- Every subnet must be associated with a NACL. If no custom association is made, it uses the default NACL.

## 4. Security Groups vs NACLs

| Feature | Security Group | NACL |
|---|---|---|
| Level | Network interface/resource | Subnet |
| Type | Stateful | Stateless |
| Rules | Allow only | Allow and deny |
| Rule evaluation | All applicable rules | Lowest numbered matching rule |
| Return traffic | Automatically allowed | Must be explicitly allowed |
| Association | Network interface | Subnet |
| Multiple associations | Multiple SGs per network interface | One NACL per subnet |
| Common use | Resource-level access control | Additional subnet-level protection |

### Easy way to remember

- Security Group = Stateful + Resource level + Allow only.
- NACL = Stateless + Subnet level + Allow and Deny.

AWS generally recommends Security Groups as the primary network access control mechanism and NACLs as an additional layer when needed.

## 5. Understanding Ephemeral Ports

Ephemeral ports are temporary port numbers selected by a client when it initiates a connection.

Consider this example:

- Client connects to a web server on TCP port 80.
- The client uses a temporary source port, such as 52000.
- The server responds to the client's temporary port.

For a stateless NACL, allowing inbound TCP port 80 alone is not sufficient. The outbound rules must also allow the response traffic to the client's ephemeral port.

A broad illustrative range is `1024-65535`, but the exact range depends on the client operating system and network path.

This is one of the most common reasons a connection fails when NACL rules are configured incorrectly.

## 6. How Security Groups and NACLs Work Together

Traffic to an EC2 instance can be controlled by multiple network components.

For inbound internet traffic, the simplified flow is:

1. The route table determines the network path.
2. The NACL associated with the subnet evaluates traffic entering the subnet.
3. The Security Group associated with the network interface evaluates traffic reaching the resource.
4. The application must be listening on the requested port.

Outbound traffic is also subject to the applicable NACL, Security Group, and routing configuration.

**Important:** A NACL filters traffic entering or leaving a subnet. It does not filter traffic between resources communicating within the same subnet.

## 7. Real-World Three-Tier Architecture

Consider an application with three layers:

- Web tier: Public-facing web servers.
- Application tier: Backend API servers.
- Database tier: Database servers in private subnets.

A secure design could use three Security Groups.

### Web Security Group

| Direction | Port | Source/Destination |
|---|---:|---|
| Inbound | 80 | Internet (0.0.0.0/0) |
| Inbound | 443 | Internet (0.0.0.0/0) |
| Outbound | API port | Application Security Group |

### Application Security Group

| Direction | Port | Source/Destination |
|---|---:|---|
| Inbound | API port (e.g. 3000) | Web Security Group |
| Outbound | 5432 | Database Security Group |

### Database Security Group

| Direction | Port | Source |
|---|---:|---|
| Inbound | 5432 | Application Security Group |

This means:

- Internet users can access the web tier.
- Only the web tier can access the backend API.
- Only the application tier can access PostgreSQL.
- The database does not need to be publicly accessible.

Referencing Security Groups instead of hardcoding private IP addresses makes this design easier to maintain when instances change.

The port numbers are examples. Configure them according to the actual application and database.

## 8. Practical Troubleshooting Scenarios

### Scenario 1: EC2 is running, but the website is unavailable

Check:

1. Is the application running?
2. Is the application listening on the expected port?
3. Does the Security Group allow inbound traffic on that port?
4. Does the NACL allow inbound traffic and the required return traffic?
5. Does the subnet route table provide the required network route?
6. Does the instance have the required public IP and internet gateway path, if public access is intended?
7. Is the operating system firewall blocking the connection?

### Scenario 2: SSH connection is timing out

Check:

- Security Group inbound rule for TCP port 22.
- Source IP in the SSH rule.
- NACL inbound rule for port 22.
- NACL outbound rule for the client's ephemeral port range.
- Route table and internet gateway, if connecting over the public internet.
- Public IP address and SSH service status.

### Scenario 3: Application can connect to the database, but the response times out

Check:

- Database Security Group inbound rule.
- Application Security Group outbound rules.
- NACL inbound and outbound rules on both relevant subnets.
- Return traffic and ephemeral port requirements.
- Database process and listening port.

Remember: Security Groups are stateful, but NACLs are stateless.

### Scenario 4: You accidentally allow SSH from anywhere

A Security Group cannot express an explicit deny rule to override another allow rule.

You can:
- Remove or restrict the overly broad Security Group rule.
- Use a NACL deny rule as an additional subnet-level safeguard where appropriate.
- Use AWS Systems Manager Session Manager for administrative access without exposing SSH publicly, when configured.

## 9. Monitoring and Security Best Practices

- Allow only required ports and protocols.
- Restrict SSH and RDP to trusted sources.
- Use Security Group references for communication between application tiers.
- Keep databases in private subnets.
- Avoid unnecessarily broad inbound and outbound rules.
- Use NACLs for additional subnet-level restrictions where appropriate.
- Review unused and overly permissive rules.
- Use VPC Flow Logs to investigate network traffic.
- Use VPC Reachability Analyzer to analyze network reachability.
- Use Systems Manager Session Manager where suitable instead of exposing SSH.

## 10. Important AWS Documentation

- [Security Group rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html)
- [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [NACL examples](https://docs.aws.amazon.com/vpc/latest/userguide/nacl-examples.html)
- [VPC infrastructure security](https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html)
- [Troubleshooting Security Groups and NACLs](https://www.repost.aws/knowledge-center/resolve-connection-sg-acl-inbound)

## 11. Interview Questions

### 1. What is the difference between a Security Group and a NACL?

A Security Group controls traffic at the network-interface/resource level and is stateful. It supports allow rules only.

A NACL controls traffic at the subnet level and is stateless. It supports both allow and deny rules.

I would generally use Security Groups for application-level access control and NACLs for additional subnet-level restrictions.

### 2. What does stateful mean in a Security Group?

Stateful means AWS tracks connections. If inbound traffic is allowed, its response traffic is automatically allowed, regardless of the outbound rules.

### 3. What does stateless mean in a NACL?

Stateless means AWS does not automatically allow response traffic. I must configure inbound and outbound rules separately.

### 4. Why are ephemeral ports important when configuring NACLs?

When a client initiates a connection, it uses a temporary source port. The server's response is sent back to that port.

Because NACLs are stateless, the NACL must allow the response traffic to the relevant ephemeral port range. Otherwise, the connection can fail.

### 5. Can a Security Group deny traffic from a particular IP address?

No. Security Groups support allow rules only. To block a particular IP range at the subnet level, I can use a NACL deny rule.

### 6. Can multiple Security Groups be attached to an EC2 instance?

Yes. Multiple Security Groups can be associated with the instance's network interface. Their applicable rules are combined. If any applicable Security Group allows the traffic, it is allowed by the Security Group layer.

### 7. Can a subnet have multiple NACLs?

No. A subnet can be associated with only one NACL at a time. However, one NACL can be associated with multiple subnets.

### 8. An EC2 instance allows inbound HTTP in its Security Group, but users cannot access the website. How would you troubleshoot it?

I would check the application and listening port first. Then I would verify the Security Group, subnet NACL, route table, internet gateway path, public IP, and operating system firewall.

I would also use VPC Flow Logs or Reachability Analyzer to help identify where traffic is being blocked.

### 9. Why might a connection fail even when the NACL allows inbound traffic?

Because NACLs are stateless. The outbound rules must also allow the response traffic, including traffic destined for the client's ephemeral port.

### 10. How would you secure a database that should only be accessed by an application server?

I would place the database in a private subnet and configure its Security Group to allow the database port only from the application server's Security Group. I would not expose the database port to the internet.

### 11. If a Security Group allows traffic but a NACL denies it, will the traffic pass?

No. Both controls must permit the traffic. A NACL deny rule blocks the traffic even if the Security Group allows it.

### 12. Does a NACL filter traffic between two EC2 instances in the same subnet?

No. NACLs filter traffic entering and leaving a subnet, not traffic routed within the same subnet. Security Groups and other applicable controls still apply.

### 13. What happens if a NACL has two matching rules?

AWS evaluates rules in ascending numerical order and applies the first matching rule. It does not continue to later rules.

### 14. What is the recommended approach: Security Groups or NACLs?

I would use Security Groups as the primary control because they are stateful and support references to other Security Groups. I would add NACLs when subnet-level allow/deny controls provide useful additional protection.

### 15. How would you restrict SSH access to only your office network?

I would add an inbound TCP port 22 rule to the instance's Security Group with the office's public IP range as the source, rather than allowing `0.0.0.0/0`. I would also verify the NACL and routing configuration.

### 16. How would you investigate whether a Security Group or NACL is blocking traffic?

I would inspect the relevant rules and use VPC Flow Logs to examine accepted and rejected traffic. I could also use Reachability Analyzer to analyze the configured network path and identify blocking components.
