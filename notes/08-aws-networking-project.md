
# Secure VPC Setup with EC2 Instances

## Project Objective

The objective of this project is to understand how to design a secure AWS network using a custom VPC, public and private subnets, route tables, Internet Gateway, Security Groups, and Network ACLs.

We will study an architecture containing two EC2 instances:

- **Public EC2:** Located in a public subnet and used as a bastion host or public-facing server.
- **Private EC2:** Located in a private subnet and used as an internal application server.

The goal is to understand how AWS networking components work together to control communication between the internet, public resources, and private resources.

This project will be documented conceptually without creating actual AWS resources.

## VPC Architecture

A VPC (Virtual Private Cloud) is an isolated virtual network in AWS where we define our own IP address range, subnets, routing, and network security.

For this project, we will use the following architecture.

### VPC Configuration

| Setting | Value |
|---|---|
| VPC Name | learning-vpc |
| IPv4 CIDR | 10.0.0.0/16 |
| IPv6 CIDR | None |
| Tenancy | Default |

The CIDR block `10.0.0.0/16` provides the private IPv4 address range for the VPC.

### Subnet Configuration

A subnet is a smaller network created inside a VPC.

We will divide our VPC into two subnets.

| Resource | Name | CIDR |
|---|---|---|
| Public Subnet | public-subnet | 10.0.1.0/24 |
| Private Subnet | private-subnet | 10.0.2.0/24 |

Both subnets will initially be placed in the same Availability Zone to keep the architecture simple.

In a production environment, subnets should generally be distributed across multiple Availability Zones to improve availability and fault tolerance.

### Complete Architecture

The architecture will contain:

- One custom VPC.
- One public subnet.
- One private subnet.
- One Internet Gateway.
- Two route tables.
- Separate Security Groups for the EC2 instances.
- One public EC2 instance.
- One private EC2 instance.

The Internet Gateway will be attached to the VPC.

The public subnet will have a route to the Internet Gateway, while the private subnet will initially have no direct internet route.

## Understanding Public and Private Subnets

### Public Subnet

A subnet is considered public when its associated route table contains a route to an Internet Gateway.

For example:

`0.0.0.0/0 → Internet Gateway`

This route allows internet-bound IPv4 traffic to use the Internet Gateway.

However, simply placing an EC2 instance in a public subnet does not automatically make it accessible from the internet.

The instance also needs:

- A public IPv4 address or Elastic IP for direct public IPv4 connectivity.
- A valid route through the Internet Gateway.
- Appropriate Security Group rules.
- Appropriate Network ACL rules.

### Private Subnet

A private subnet does not have a direct route to an Internet Gateway.

Instances inside a private subnet can still communicate with other resources inside the VPC through the local route.

However, they cannot directly access the public internet through an Internet Gateway.

A NAT Gateway or NAT instance can provide outbound internet connectivity to private instances without assigning them public IPv4 addresses.

We will understand NAT configuration conceptually but will not deploy a NAT Gateway because it has additional charges.

## Internet Gateway

An Internet Gateway (IGW) is a VPC component that enables communication between a VPC and the internet.

It performs two important functions:

- Provides a target for internet-bound routes in a VPC route table.
- Performs public IPv4 address mapping between an instance's private IP and its public IPv4 address.

### How It Works

1. An Internet Gateway is created.
2. It is attached to the VPC.
3. A route table is configured with a route to the Internet Gateway.
4. A subnet is associated with that route table.
5. An EC2 instance in that subnet receives a public IPv4 address or Elastic IP.
6. Security Groups and Network ACLs permit the required traffic.

An Internet Gateway alone does not make every instance in the VPC publicly accessible.

## Route Tables

A route table determines where network traffic from a subnet is directed.

Every VPC route table automatically contains a local route that allows communication within the VPC.

For this project, we will use two separate route tables.

### Public Route Table

Name: `public-rt`

| Destination | Target | Purpose |
|---|---|---|
| 10.0.0.0/16 | local | Communication within the VPC |
| 0.0.0.0/0 | Internet Gateway | Internet-bound IPv4 traffic |

The public subnet will be associated with this route table.

The default route `0.0.0.0/0` directs traffic for destinations outside the VPC through the Internet Gateway.

### Private Route Table

Name: `private-rt`

| Destination | Target | Purpose |
|---|---|---|
| 10.0.0.0/16 | local | Communication within the VPC |

The private subnet will be associated with this route table.

Since there is no route to an Internet Gateway or NAT Gateway, instances in this subnet will not have general internet connectivity through this configuration.

### Optional NAT Gateway Configuration

In a more complete architecture, a NAT Gateway can be placed in the public subnet.

The private route table would then contain:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | NAT Gateway |

This allows instances in the private subnet to initiate outbound IPv4 connections to the internet without accepting unsolicited inbound internet connections.

The NAT Gateway itself must have an Elastic IP and use the public subnet's route to the Internet Gateway.

**Important:** NAT Gateway has hourly and data-processing charges. We will not deploy one in this cost-conscious learning project.

## Security Groups

A Security Group acts as a virtual firewall for associated resources, such as EC2 network interfaces.

It controls inbound and outbound traffic.

Important characteristics:

- Security Groups are stateful.
- They support allow rules, not explicit deny rules.
- Return traffic for an allowed connection is automatically permitted.
- Multiple Security Groups can be associated with an EC2 network interface.

For this project, we will use separate Security Groups for the public and private instances.

### Public EC2 Security Group

| Direction | Protocol | Port | Source |
|---|---|---|---|
| Inbound | TCP | 22 | Administrator's trusted public IP |
| Outbound | All | All | Default outbound policy, reviewed as required |

Port 22 is used for SSH access.

SSH should not be exposed to every IPv4 address (`0.0.0.0/0`) for routine administration.

### Private EC2 Security Group

| Direction | Protocol | Port | Source |
|---|---|---|---|
| Inbound | TCP | 22 | Public EC2 Security Group, if using a bastion |
| Inbound | TCP | 8080 | Application-specific trusted Security Group, if required |
| Outbound | Required protocols | Required ports | Only necessary destinations |

The actual ports depend on the application.

### Referencing Security Groups

Instead of allowing traffic from an entire subnet CIDR, a Security Group can reference another Security Group.

For example:

- The private EC2 instance can allow SSH traffic from the bastion Security Group.
- A database Security Group can allow PostgreSQL traffic on TCP port 5432 only from the application Security Group.
- The database does not need to allow direct public internet access.

This approach is easier to maintain because the rules refer to the identity of the permitted resources rather than depending on fixed private IP addresses.

## Network ACLs

A Network ACL (NACL) is a security layer that controls inbound and outbound traffic at the subnet level.

Unlike Security Groups, Network ACLs are stateless.

Important characteristics:

- Network ACLs support both allow and deny rules.
- Inbound and outbound rules are evaluated separately.
- Rules are evaluated in ascending numerical order.
- The first matching rule determines whether traffic is allowed or denied.
- Return traffic must be explicitly permitted.

### Default Network ACL

When a VPC is created, AWS provides a default Network ACL.

The default Network ACL allows all inbound and outbound IPv4 traffic by default.

For our initial architecture, both subnets can use the default Network ACL while Security Groups provide the primary instance-level restrictions.

### Custom Network ACL

If custom Network ACLs are introduced, their rules must account for both incoming requests and outgoing responses.

For example, suppose an EC2 instance receives an SSH connection on TCP port 22.

The NACL must also allow the required response traffic to the client's ephemeral port.

If the inbound or outbound NACL rules block this return traffic, the SSH connection can fail even when the Security Group allows it.

Do not create overly restrictive NACL rules without understanding the complete traffic flow.

## EC2 Instances

We will place two EC2 instances in different subnets.

### EC2 Placement

| Instance | Subnet | Public IP | Purpose |
|---|---|---|---|
| Public EC2 | Public subnet | Yes, if direct internet access is required | Bastion or public-facing server |
| Private EC2 | Private subnet | No | Internal application server |

### Public EC2 Instance

The public EC2 instance is placed in the public subnet.

It can be used as:

- A bastion host for administrative access.
- A public-facing application server.
- A server that accepts permitted internet traffic.

Its Security Group should allow only the required inbound traffic.

### Private EC2 Instance

The private EC2 instance is placed in the private subnet.

It does not need a public IPv4 address.

It can be used as:

- An internal application server.
- A backend server.
- A database server.
- A service that should not be directly accessible from the internet.

It can communicate with other resources inside the VPC through the local route, provided the relevant security rules permit the traffic.

## IAM Roles for EC2

An EC2 instance may need to communicate with other AWS services.

For example, an application running on EC2 may need to read objects from an S3 bucket.

Instead of storing permanent AWS access keys inside the application, we should use an IAM role.

### How It Works

1. Create an IAM role.
2. Define a trust policy that allows the EC2 service to assume the role.
3. Attach an appropriate permissions policy.
4. Associate the role with the EC2 instance through an instance profile.
5. The application obtains temporary credentials through the EC2 instance metadata service.

These temporary credentials are used when the application communicates with AWS services.

**Important:** Follow the principle of least privilege. Give the IAM role only the permissions the application needs.

For example, if the application only needs to read objects from one S3 bucket, it should not receive unrestricted S3 permissions.

## SSH Key Pair

An EC2 key pair is used for SSH authentication when connecting to Linux instances.

A key pair consists of:

- **Public key:** Made available to the EC2 instance.
- **Private key:** Retained securely by the administrator.

The administrator uses the private key to authenticate with the corresponding public key.

Best practices:

- Never upload the private key to GitHub.
- Never share it publicly.
- Keep it securely stored.
- Restrict its file permissions.
- Do not include it in application source code.

A bastion host can provide SSH access to private instances without assigning those instances public IP addresses.

However, AWS Systems Manager Session Manager is another administrative access method that can avoid opening inbound SSH access, provided the instance and IAM configuration meet its requirements.

## Expected Traffic Flow

Understanding traffic flow is important because it helps us troubleshoot network connectivity problems.

### Internet to Public EC2

Suppose a user wants to connect to an application running on the public EC2 instance.

The traffic flow is:

1. The user initiates a connection to the public EC2 instance.
2. The traffic reaches the VPC through the Internet Gateway.
3. The Internet Gateway maps the public IPv4 address to the instance's private IPv4 address.
4. The subnet's Network ACL evaluates the incoming traffic.
5. The instance's Security Group evaluates the inbound connection.
6. The operating system and application must permit and handle the connection.

If all required configurations are correct, the connection succeeds.

### Public EC2 to Private EC2

Suppose the public EC2 instance needs to communicate with the private EC2 instance.

The traffic flow is:

1. The public instance sends traffic to the private instance's private IP address.
2. The VPC local route directs the traffic within the VPC.
3. The Network ACLs evaluate the traffic at the subnet boundaries.
4. The private instance's Security Group checks whether the source is allowed.
5. The private instance responds if its operating system and application permit the connection.

The private instance does not need a public IP address for this private communication.

A NAT Gateway is not required because both instances are communicating inside the same VPC.

### Private EC2 to Internet

In our initial design, this connection is not available because the private subnet has no NAT route.

If a NAT Gateway is configured:

1. The private EC2 instance initiates an outbound connection.
2. The private subnet route table directs internet-bound traffic to the NAT Gateway.
3. The NAT Gateway translates the private source address.
4. The NAT Gateway forwards the traffic through the Internet Gateway.
5. The response returns through the NAT Gateway to the private instance.

The private instance can initiate outbound IPv4 connections without requiring a public IPv4 address.

## VPC Flow Logs

VPC Flow Logs capture information about IP traffic to and from network interfaces, subnets, or VPCs.

They help investigate network connectivity and traffic patterns.

They can provide information about:

- Accepted traffic.
- Rejected traffic.
- Source and destination IP addresses.
- Source and destination ports.
- Protocol information.
- Traffic volume and timing.

### Why Are VPC Flow Logs Useful?

Suppose an EC2 instance cannot communicate with another instance.

We can inspect Flow Logs to determine whether the traffic was accepted or rejected.

They can help identify:

- Unexpected network communication.
- Rejected traffic.
- Potential Security Group or NACL-related connectivity problems.
- Unusual traffic patterns.

**Important:** Flow Logs provide network traffic metadata. They do not capture packet contents or the actual application data being transmitted.

## Common Troubleshooting Scenarios

When an EC2 instance cannot communicate with another resource, we should investigate the entire network path rather than checking only the Security Group.

| Problem | Things to investigate |
|---|---|
| Public EC2 cannot access the internet | Public IP, Internet Gateway attachment, route table, Security Group and NACL |
| Private EC2 cannot access the internet | NAT configuration, private route table, outbound rules, DNS and return traffic |
| Public EC2 cannot SSH | Key pair, username, Security Group, NACL, public IP and SSH service |
| Public EC2 cannot reach private EC2 | Local route, private instance Security Group, NACL and operating-system firewall |
| Private EC2 cannot access an AWS service | IAM role permissions, service endpoint configuration, DNS and network connectivity |
| Website is unreachable | Application status, listening port, Security Group, NACL, routing and operating-system firewall |

### Troubleshooting a Public EC2 Instance Without Internet Access

A public EC2 instance may have a public IP address but still be unable to access the internet.

Check the following:

1. Confirm that the Internet Gateway is attached to the VPC.
2. Check whether the subnet is associated with the intended public route table.
3. Verify that the route table contains `0.0.0.0/0` pointing to the Internet Gateway.
4. Check the instance's public IPv4 address or Elastic IP.
5. Review outbound Security Group rules and the subnet's NACL rules.
6. Check the operating system firewall, DNS resolution, and application configuration.

A public IP address alone does not guarantee internet connectivity.

### Troubleshooting a Private EC2 Instance Without Internet Access

A private EC2 instance cannot download software updates if it has no suitable outbound internet path.

If a NAT Gateway is part of the architecture, check:

1. Does the private subnet's route table contain `0.0.0.0/0` pointing to the NAT Gateway?
2. Is the NAT Gateway available and deployed in a public subnet?
3. Does the NAT Gateway's public subnet route table point to an attached Internet Gateway?
4. Does the NAT Gateway have an Elastic IP?
5. Do the instance's outbound Security Group rules and relevant NACL rules allow the traffic and return traffic?
6. Is DNS resolution working?

If the architecture intentionally has no NAT Gateway or another suitable egress path, the private instance will not have general internet access.

## Project Implementation Overview

The complete project would normally follow this sequence:

1. Create the custom VPC.
2. Create public and private subnets.
3. Create and attach an Internet Gateway.
4. Create separate route tables.
5. Add the public subnet's Internet Gateway route.
6. Associate each subnet with its intended route table.
7. Configure Security Groups.
8. Review the default and custom Network ACL behavior.
9. Configure IAM roles and EC2 key pairs.
10. Launch EC2 instances in the appropriate subnets.
11. Test connectivity and troubleshoot failures.
12. Clean up resources after the exercise.

### Validation Checklist

Before considering the architecture complete, verify:

- Both subnets belong to the intended VPC.
- The Internet Gateway is attached to the VPC.
- The public route table contains the Internet Gateway route.
- The private route table has no direct internet route.
- Each subnet is associated with the correct route table.
- Security Groups follow least-privilege access.
- The private instance has no public IPv4 address.
- Connectivity tests behave as expected.
- IAM roles grant only the required permissions.

## Cost Considerations

Understanding AWS resource costs is important before deploying infrastructure.

The following components have different pricing considerations:

| Resource | Cost Consideration |
|---|---|
| VPC | No hourly resource charge |
| Subnets | No hourly resource charge |
| Route Tables | No hourly resource charge |
| Internet Gateway | No hourly attachment charge |
| EC2 Instances | Compute charges may apply |
| Public IPv4 Addresses | Charges may apply |
| NAT Gateway | Hourly and data-processing charges |
| Data Transfer | Charges may apply depending on traffic and destination |
| VPC Flow Logs | Destination services such as CloudWatch Logs or S3 may incur charges |

Do not assume that an AWS resource is free just because the account displays a Free Tier or free-plan message.

Always check the current AWS pricing and account terms before creating resources.

For this conceptual learning project, we will avoid NAT Gateways and unnecessary billable resources.

## Interview Questions

**What makes a subnet public or private in AWS?**

A subnet is considered public when its associated route table has a route to an Internet Gateway. A private subnet does not have a direct route to an Internet Gateway.

However, a route alone does not make an EC2 instance accessible from the internet. Public IP addressing and appropriate Security Group and NACL rules are also required.

**Can an EC2 instance in a public subnet be inaccessible from the internet?**

Yes. A public subnet alone does not guarantee connectivity.

The instance needs a public IP address, a valid route through the Internet Gateway, appropriate Security Group and NACL rules, and an operating system that permits the traffic.

**How can a private EC2 instance access the internet without having a public IP?**

A NAT Gateway or NAT instance can provide outbound IPv4 internet connectivity.

The private subnet's route table sends internet-bound traffic to the NAT device. The NAT device resides in a public subnet and uses an Elastic IP.

This allows the private instance to initiate outbound connections without accepting unsolicited inbound internet connections.

**Why should a database server generally be placed in a private subnet?**

A private subnet reduces direct exposure to the internet.

The database can accept connections only from authorized application servers or other trusted network sources.

For example, a database Security Group can allow PostgreSQL traffic on TCP port 5432 only from the application server's Security Group.

**How would you troubleshoot an EC2 instance that cannot access the internet?**

Check the subnet's route-table association, the default route, Internet Gateway attachment, public IP assignment, Security Group rules, NACL rules, and operating-system firewall.

Also verify that DNS resolution works and that the application or service itself is running.

**A public EC2 instance has a public IP address, but it cannot access the internet. How would you troubleshoot it?**

I would trace the traffic path instead of immediately changing the Security Group.

1. Confirm that the Internet Gateway is attached to the VPC.
2. Check whether the subnet is associated with the intended public route table.
3. Verify that the route table contains `0.0.0.0/0` pointing to the Internet Gateway.
4. Check the instance's public IPv4 address or Elastic IP.
5. Review outbound Security Group rules and the subnet's NACL rules.
6. Check the operating system firewall, DNS resolution, and application configuration.

A public IP alone does not guarantee internet connectivity.

**Can a public EC2 instance communicate with a private EC2 instance in the same VPC? Does it require a NAT Gateway?**

Yes. Both instances can communicate through the VPC's automatically created local route, provided their Security Groups, NACLs, and operating-system firewalls permit the traffic.

A NAT Gateway is not required for communication between instances in the same VPC. NAT is used to provide outbound internet connectivity to resources in private subnets.

For example, the private instance's inbound Security Group can allow TCP 8080 from the public instance's Security Group.

**A private EC2 instance cannot download software updates. How would you troubleshoot it?**

I would check the following:

1. Does the private subnet's route table contain `0.0.0.0/0` pointing to a NAT Gateway?
2. Is the NAT Gateway available and deployed in a public subnet?
3. Does the NAT Gateway's public subnet route table point to an attached Internet Gateway?
4. Does the NAT Gateway have an Elastic IP?
5. Do the instance's outbound Security Group rules and relevant NACL rules allow the traffic and return traffic?
6. Is DNS resolution working?

If the architecture intentionally has no NAT Gateway or another suitable egress path, the private instance will not have general internet access.

**Why can a custom NACL block a connection even when the Security Group allows it?**

Security Groups are stateful, but NACLs are stateless.

For example, suppose an EC2 instance receives an SSH connection on TCP port 22. The NACL must also permit the response traffic to the client's ephemeral port.

If the inbound or outbound NACL rules do not allow the required traffic, the connection can fail even when the Security Group allows SSH.

I would inspect both inbound and outbound rules and remember that NACL rules are evaluated in ascending rule-number order.

**How does AWS select a route when multiple routes match a destination?**

AWS uses longest prefix match. The most specific matching route takes precedence.

For example, consider these routes:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 10.0.5.0/24 | VPC Peering connection |
| 0.0.0.0/0 | NAT Gateway |

Traffic to `10.0.5.20` uses the `/24` route because it is more specific than the `/16` and default routes.

Traffic to `8.8.8.8` uses the default route to the NAT Gateway.

**How would you securely access an EC2 instance in a private subnet?**

I would prefer AWS Systems Manager Session Manager when the instance meets its prerequisites.

It provides managed access without requiring a public IP address or inbound SSH access.

The instance needs a suitable IAM instance role, a supported SSM Agent, and network connectivity to the Systems Manager service endpoints.

Alternatively, a bastion host in a public subnet can provide SSH access to private instances. In that design, SSH access to the private instance should be restricted to the bastion's Security Group.

**Why should an EC2 application use an IAM role instead of storing AWS access keys?**

An IAM role provides temporary credentials to the EC2 application through the instance metadata service.

This avoids embedding long-term access keys in source code, configuration files, or deployment scripts.

The role should have a trust policy that allows EC2 to assume it and a permissions policy that grants only the required actions.

For example, an application that reads objects from one S3 bucket should not receive unrestricted S3 access.

**How would you investigate traffic being rejected in a VPC?**

I would use VPC Flow Logs to inspect traffic metadata and identify records marked `REJECT`.

I would then review the relevant Security Group and NACL rules, route tables, and network interfaces.

For supported network paths, VPC Reachability Analyzer can help identify configuration components that prevent connectivity.

Flow Logs show traffic metadata, not packet contents, and a `REJECT` record alone does not always identify the exact rule responsible.

**How would you design a secure three-tier application in a VPC?**

I would use separate subnet tiers:

- Public subnets for the internet-facing load balancer.
- Private subnets for application servers.
- Isolated private subnets for database servers.

The load balancer Security Group would allow the required internet traffic. The application Security Group would allow traffic only from the load balancer. The database Security Group would allow database connections only from the application Security Group.

I would also distribute resources across multiple Availability Zones for high availability.

**How would you improve the availability and security of this single-AZ VPC architecture for production?**

I would deploy public and private subnets across at least two Availability Zones.

I would use redundant application instances and a load balancer. Where outbound internet connectivity is required, I would consider a NAT Gateway in each Availability Zone, with private subnets routed to their local NAT Gateway.

I would use Systems Manager for administration, least-privilege IAM roles, restrictive Security Groups, monitoring, and VPC Flow Logs.

I would also review the additional infrastructure and data-transfer costs before implementation.

## References

- [AWS: What is Amazon VPC?](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [AWS: Subnet Route Tables](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-route-tables.html)
- [AWS: Internet Gateways](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)
- [AWS: NAT Gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [AWS: Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [AWS: Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [AWS: EC2 IAM Roles](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html)
- [AWS: VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
- [AWS: Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [AWS DevOps Zero to Hero – GitHub](https://github.com/iam-veeramalla/aws-devops-zero-to-hero)
