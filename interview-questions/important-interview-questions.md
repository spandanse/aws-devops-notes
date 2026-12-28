
# Important AWS Interview Questions

This document collects realistic AWS and DevOps interview questions from publicly shared interview experiences, technical interview discussions, and interview-preparation videos.

The questions cover:
- Frequently tested fundamentals.
- Practical implementation and command-based questions.
- Scenario-based troubleshooting.
- Architecture and security decisions.
- Follow-up questions that test deeper understanding.

Answers are written in an interview style: explain the concept, describe how it works, and give a practical example where useful.

---

# Introduction to AWS and Cloud Computing

### 1. What is cloud computing, and why do companies use it instead of maintaining their own data centers?

Cloud computing provides on-demand access to computing resources such as servers, storage, databases, and networking over the internet.

Companies use cloud services because they can:
- Provision infrastructure quickly.
- Scale resources according to demand.
- Avoid purchasing and maintaining physical hardware.
- Pay according to resource consumption.
- Deploy applications across multiple geographical locations.

However, cloud computing does not automatically make infrastructure cheaper. Resources must be monitored and optimized to control costs.

### 2. What is the difference between IaaS, PaaS, and SaaS? Give AWS examples.

- **IaaS:** Provides infrastructure such as virtual machines and networking. Example: Amazon EC2.
- **PaaS:** Provides a managed platform for deploying applications without managing all the underlying infrastructure. Example: AWS Elastic Beanstalk.
- **SaaS:** Provides ready-to-use software over the internet. AWS itself is primarily a cloud infrastructure and platform provider rather than a typical SaaS application.

### 3. What is the difference between an AWS Region and an Availability Zone?

A Region is a geographical area containing multiple Availability Zones.

An Availability Zone is an isolated location within a Region, consisting of one or more data centers.

For example, an application deployed across two Availability Zones in the same Region can continue operating if one Availability Zone experiences a failure, provided the application is designed for that resilience.

### 4. How would you design an application to remain available if an Availability Zone fails?

I would deploy the application across at least two Availability Zones.

For example:
- Place application servers in private subnets in multiple AZs.
- Use an Application Load Balancer across public subnets.
- Distribute traffic across healthy application instances.
- Use a database configuration that supports Multi-AZ availability.
- Monitor application and infrastructure health.

This avoids depending on a single Availability Zone.

### 5. Explain the AWS Shared Responsibility Model with an example.

AWS is responsible for security **of** the cloud, while customers are responsible for security **in** the cloud.

AWS manages the physical data centers, hardware, and underlying infrastructure.

Customers are responsible for things such as:
- IAM permissions.
- Application security.
- Data protection.
- Security group configuration.
- Operating system updates on EC2.

For example, AWS protects the physical server running an EC2 instance, but I must patch and secure the operating system installed on that instance.

The exact division of responsibility depends on the AWS service being used.

### 6. Does moving an application to AWS always reduce its cost?

No. Cloud cost depends on resource usage, architecture, and optimization.

For example, leaving EC2 instances running when they are not needed, using oversized instances, or deploying unnecessary NAT Gateways can increase expenditure.

I would monitor usage, select suitable instance types, use appropriate pricing models, and remove unused resources.

---

# IAM – Identity and Access Management

### 1. What is IAM, and how does AWS decide whether a user can access a resource?

IAM manages identities and permissions in AWS.

When an AWS request is made, AWS evaluates the applicable identity-based policies, resource-based policies, and other permission controls.

By default, access is denied unless an applicable policy allows it. An applicable explicit Deny overrides an Allow.

For example, if an IAM user has permission to read an S3 bucket but an applicable policy explicitly denies access, the request is denied.

### 2. What is the difference between an IAM user, group, and role?

- **User:** An IAM identity that can have credentials and permissions.
- **Group:** A collection of IAM users. Permissions assigned to the group apply to its users.
- **Role:** An identity with permissions that a trusted entity can assume to obtain temporary credentials.

For example, employees can be organized into groups, while an EC2 application can use a role to access S3.

### 3. Your EC2 application needs to access an S3 bucket. How would you provide access without storing AWS access keys in the application?

I would create an IAM role with only the required S3 permissions and attach it to the EC2 instance through an instance profile.

The application obtains temporary credentials through the EC2 instance metadata service.

This avoids storing long-term access keys in source code or environment files.

### 4. What is the difference between a trust policy and a permission policy?

A trust policy defines **who can assume a role**.

A permission policy defines **what actions the role can perform** after it is assumed.

For example, an EC2 service principal can be trusted to assume a role, while the role's permission policy allows reading objects from a particular S3 bucket.

### 5. An IAM user can access one S3 bucket but cannot access another. How would you troubleshoot this?

I would check:
1. The user's identity-based policies.
2. The bucket policy of the target bucket.
3. Whether an explicit Deny applies.
4. Whether permissions are restricted by a permissions boundary or Service Control Policy.
5. Whether the requested action and resource ARN match the policy.
6. Whether encryption permissions, such as AWS KMS access, are also required.

I would use IAM policy evaluation tools and CloudTrail to investigate the denied request.

### 6. How do you give an external consultant temporary access to an AWS account without creating permanent access keys?

I would create an IAM role with the required permissions and configure its trust policy to allow the consultant's approved identity to assume it.

The consultant would obtain temporary credentials using AWS STS.

For cross-account access, I would configure the trust relationship with the consultant's AWS account or federated identity and apply appropriate conditions.

### 7. A developer needs permission to read objects from an S3 bucket but must not delete them. How would you configure IAM?

I would grant only the required read actions, such as:
- `s3:GetObject`
- `s3:ListBucket`

I would not grant `s3:DeleteObject`.

I would also check the bucket policy and other applicable policies to ensure no broader permissions are being granted.

### 8. What happens if one policy allows an action but another policy explicitly denies it?

The explicit Deny takes precedence over the Allow.

For example, if a policy allows an IAM user to stop EC2 instances but another applicable policy explicitly denies `ec2:StopInstances`, the user cannot stop the instance.

### 9. How would you enforce MFA for IAM users?

I would enable MFA for the identities and use an IAM policy condition to require MFA for protected actions.

For workforce access, I would generally prefer AWS IAM Identity Center with centrally managed access and MFA rather than creating individual IAM users wherever possible.

### 10. How would you identify which IAM identity deleted an S3 object?

I would use AWS CloudTrail to investigate the API event.

I would look for details such as:
- Event name, for example `DeleteObject`.
- Event time.
- User identity.
- Source IP address.
- Resource information.

For object-level S3 API activity, appropriate CloudTrail data event logging must be enabled.

### 11. What is the difference between AWS managed and customer managed policies?

AWS managed policies are created and maintained by AWS.

Customer managed policies are created and maintained by the customer. They can be customized and reused across identities.

For production environments, customer managed policies are useful when permissions need to match an organization's specific requirements.

### 12. What is the difference between an IAM role and an IAM user in terms of credentials?

IAM users can have long-term credentials, such as passwords and access keys.

IAM roles provide temporary credentials when assumed by an authorized identity or service.

Temporary credentials are generally preferred for applications and workload access.

### 13. An EC2 instance has an IAM role that allows access to an S3 bucket, but the application still receives AccessDenied. How would you troubleshoot it?

I would investigate both the IAM permissions and the other authorization controls involved in the request.

**Step 1: Verify the IAM role**

- Confirm that the correct IAM role is attached to the EC2 instance through an instance profile.
- Confirm that the application is using the role's temporary credentials rather than unexpected credentials from environment variables or configuration files.

**Step 2: Check the IAM permissions policy**

Verify that the role allows the required action, such as `s3:GetObject`, on the correct object ARN. Permission to access a bucket does not automatically grant access to every object.

**Step 3: Check the S3 bucket policy**

The bucket policy may contain an explicit Deny or conditions restricting access to particular principals, networks, or VPC endpoints.

**Step 4: Check other permission restrictions**

Investigate:

- Explicit Deny statements in applicable policies.
- AWS Organizations Service Control Policies (SCPs).
- IAM permissions boundaries.
- Session policies, if temporary credentials are obtained through an assumed role.
- AWS KMS key permissions if the object uses SSE-KMS encryption.

**Step 5: Check the VPC endpoint policy**

If the EC2 instance accesses S3 through a VPC endpoint, verify that the endpoint policy permits the required operation and resource.

**Important interview point:**

An IAM Allow statement alone does not guarantee access. Other applicable authorization policies can restrict the request, and an explicit Deny overrides an Allow.

I would also use CloudTrail and available AWS authorization error details to investigate the denied operation.

---

# EC2 – Elastic Compute Cloud

### 1. What happens internally when you launch an EC2 instance?

At a high level:
1. AWS selects the requested instance type and available capacity.
2. The instance is launched using the selected AMI.
3. AWS attaches the configured storage volumes.
4. The instance receives network interfaces and IP configuration.
5. Security groups are associated with its network interface.
6. The operating system boots and runs any configured initialization scripts.

The instance becomes available when its state and system checks indicate that it is ready.

### 2. What is the difference between an AMI and an EC2 instance?

An AMI is a template used to launch an EC2 instance. It contains the operating system and can include software and configuration.

An EC2 instance is the running virtual server created from an AMI.

One AMI can be used to launch multiple EC2 instances.

### 3. Your application is running slowly on EC2. How would you troubleshoot it?

I would investigate the problem systematically:

1. Check CPU utilization using CloudWatch metrics.
2. Check memory usage using the operating system or an installed monitoring agent.
3. Check disk space and disk I/O.
4. Inspect application logs.
5. Check network performance and connectivity.
6. Identify whether the application or database is the bottleneck.
7. Check whether the instance type is appropriate for the workload.

If the instance lacks resources, I would consider resizing it or scaling horizontally, depending on the application architecture.

### 4. What is the difference between stopping and terminating an EC2 instance?

Stopping an instance shuts it down but allows it to be started again later.

Terminating an instance permanently removes it.

For an EBS-backed instance, EBS volumes normally persist after stopping. On termination, the root volume is deleted by default if its DeleteOnTermination setting is enabled. Other attached volumes may remain.

Storage, Elastic IP, and other resource charges may continue depending on the configuration.

### 5. What happens to an EC2 instance's public IP when it is stopped and started again?

An automatically assigned public IPv4 address is generally released when the instance is stopped and a new one is assigned when it starts again.

An Elastic IP is a static public IPv4 address that can retain the same address when associated with the instance or its network interface.

### 6. Can an EC2 instance communicate with the internet without having a public IP?

Yes.

An instance in a private subnet can access the internet through a NAT Gateway, provided routing and security rules are configured correctly.

It can also access supported AWS services privately using VPC endpoints.

A public IP is not required for every type of outbound connectivity.

### 7. How would you securely provide access from an EC2 instance to another AWS service?

I would attach an IAM role to the EC2 instance.

The role would contain only the permissions required by the application. The application would obtain temporary credentials automatically.

I would avoid placing long-term AWS access keys in the code or configuration files.

### 8. What is EC2 User Data, and where would you use it?

EC2 User Data allows startup scripts to run during instance initialization.

For example, I can use a shell script to install Nginx and start the service when a Linux EC2 instance launches.

It is useful for automating initial configuration rather than manually setting up every instance.

### 9. What is the difference between EBS and Instance Store?

EBS provides persistent block storage that exists independently of the lifecycle of an EC2 instance, subject to its volume and deletion configuration.

Instance Store provides temporary block storage physically associated with the host.

Instance Store data can be lost when the instance is stopped, terminated, or otherwise loses its underlying host, depending on the instance lifecycle.

I would use EBS for persistent application data and Instance Store for suitable temporary data.

### 10. Your EC2 instance is running, but you cannot connect to it over SSH. What would you check?

I would check:

1. Whether the instance is running and system checks have passed.
2. Whether it has a public IP or another valid access path.
3. Whether the security group allows inbound TCP port 22 from my IP.
4. Whether the subnet route table has the required route.
5. Whether the VPC has an Internet Gateway when direct public access is expected.
6. Whether network ACL rules allow the traffic and return traffic.
7. Whether the correct private key and SSH username are being used.
8. Whether the operating system's SSH service is running.

I would also consider using Systems Manager Session Manager if it is configured.

### 11. What is the difference between vertical scaling and horizontal scaling?

Vertical scaling means increasing the capacity of an existing server, such as moving from a smaller EC2 instance type to a larger one.

Horizontal scaling means adding more instances to distribute the workload.

For highly available web applications, horizontal scaling with a load balancer and Auto Scaling is commonly preferred.

### 12. What is an EC2 Spot Instance, and when would you use it?

A Spot Instance uses spare AWS EC2 capacity at a discounted price.

AWS can interrupt Spot Instances when it needs the capacity back.

I would use Spot Instances for fault-tolerant workloads such as batch processing, data processing, and distributed jobs that can handle interruptions.

I would not use them as the only capacity for a workload that cannot tolerate interruption.

### 13. How can you avoid exposing an EC2 instance directly to the internet?

I would place the instance in a private subnet without a direct route to an Internet Gateway.

For administrative access, I could use Systems Manager Session Manager, a properly secured bastion host, or an EC2 Instance Connect Endpoint.

For application traffic, I could use a public load balancer that forwards requests to the private instance.

---

# Connecting to EC2 – SSH

### 1. Explain how SSH authentication works when connecting to an EC2 instance.

SSH uses a client-server model.

The SSH client initiates a connection to the SSH server, usually on TCP port 22.

With key-based authentication, the server checks whether the client can prove possession of the private key corresponding to an authorized public key.

The private key remains with the client and should never be shared.

### 2. Why do we use `chmod 400` on an EC2 PEM file?

It restricts the private key file so that only its owner can read it.

SSH may reject a private key if its permissions are too open because other users could potentially access the key.

Example:

```bash
chmod 400 my-key.pem
```

### 3. How do you connect to an Ubuntu EC2 instance using SSH?

The command is:

```bash
ssh -i my-key.pem ubuntu@PUBLIC_IP
```

Here:
- `-i` specifies the private key.
- `my-key.pem` is the private key file.
- `ubuntu` is the default username for many Ubuntu EC2 AMIs.
- `PUBLIC_IP` is the instance's public IP address.

### 4. You are getting `Connection timed out` while connecting to EC2. What could be the reason?

A timeout generally indicates a network connectivity issue.

I would check:
- Whether the instance has a reachable public IP.
- Whether the security group allows inbound TCP port 22.
- Whether the subnet route table has a route to an Internet Gateway.
- Whether the VPC has an attached Internet Gateway.
- Whether network ACLs allow inbound SSH and the required return traffic.
- Whether the instance is running and the SSH service is available.

### 5. You are getting `Permission denied (publickey)`. How would you troubleshoot it?

This usually indicates an SSH authentication problem.

I would verify:
1. Whether I am using the correct private key.
2. Whether the username matches the AMI.
3. Whether the public key corresponding to my private key is authorized on the instance.
4. Whether the key file has appropriate permissions.
5. Whether the instance's SSH configuration allows the authentication method.

This is different from a connection timeout, which generally points to network connectivity.

### 6. How would you transfer a file from your local machine to EC2?

I would use SCP:

```bash
scp -i my-key.pem file.txt ubuntu@PUBLIC_IP:/home/ubuntu/
```

SCP transfers files securely over SSH.

To download a file from EC2:

```bash
scp -i my-key.pem ubuntu@PUBLIC_IP:/home/ubuntu/file.txt .
```

### 7. Can you connect to a private EC2 instance without opening port 22 to the internet?

Yes.

I can use AWS Systems Manager Session Manager, provided the instance is configured as a managed node with the required IAM permissions and connectivity.

Other options include a bastion host or EC2 Instance Connect Endpoint.

Session Manager is useful because it can provide access without exposing inbound SSH to the public internet.

### 8. What is a bastion host?

A bastion host is a specially secured server used as an entry point to access private instances.

An administrator first connects to the bastion host and then connects to the private EC2 instance through the private network.

The bastion host should be tightly restricted and monitored. Systems Manager Session Manager may be preferable when its requirements can be met.

---

# VPC – Virtual Private Cloud

### 1. What happens when you create a VPC? What are its main components?

A VPC is a logically isolated virtual network in AWS.

Its main networking components include:
- CIDR block.
- Subnets.
- Route tables.
- Internet Gateway.
- Network ACLs.
- Security groups.
- NAT Gateway or VPC endpoints when required.

The VPC provides control over IP addressing, routing, and network isolation.

### 2. What is the difference between a public subnet and a private subnet?

A public subnet has a route to an Internet Gateway in its associated route table.

A private subnet does not have a direct route to an Internet Gateway.

A resource in a public subnet also needs appropriate public addressing and security rules to be directly reachable over the internet.

A private subnet can still access external services through a NAT Gateway or other configured network paths.

### 3. You launched an EC2 instance in a public subnet, but it cannot access the internet. What would you check?

I would check:

1. Whether the VPC has an Internet Gateway attached.
2. Whether the subnet's associated route table has a default route (`0.0.0.0/0`) pointing to the Internet Gateway.
3. Whether the EC2 instance has a public IPv4 address or Elastic IP.
4. Whether the security group allows the required outbound traffic.
5. Whether the network ACL allows outbound traffic and the corresponding return traffic.
6. Whether the operating system firewall or application configuration is blocking the connection.

A public subnet alone does not guarantee internet connectivity.

### 4. A private EC2 instance needs to download software updates from the internet. How would you allow this?

I would configure a NAT Gateway in a public subnet.

The public subnet must have a route to the Internet Gateway.

The private subnet's route table would have a default route pointing to the NAT Gateway.

The private EC2 instance can then initiate outbound IPv4 connections through the NAT Gateway without being directly exposed to unsolicited inbound internet connections.

I would also consider the cost of NAT Gateway usage and use VPC endpoints where suitable.

### 5. What is the difference between an Internet Gateway and a NAT Gateway?

An Internet Gateway enables internet connectivity for appropriately configured resources in a VPC.

A NAT Gateway allows resources in private subnets to initiate outbound IPv4 connections to external networks without allowing unsolicited inbound connections through the NAT Gateway.

An Internet Gateway is attached to a VPC, while a public NAT Gateway is deployed in a subnet and uses an Elastic IP.

### 6. What happens if you attach an Internet Gateway to a VPC but do not update the route table?

The VPC has an attached Internet Gateway, but subnets whose route tables do not contain a route to it will not use it for internet routing.

For a subnet to be public, its associated route table needs a route to the Internet Gateway.

### 7. What is CIDR, and how would you divide a VPC into subnets?

CIDR represents an IP address range using a network prefix.

For example, a VPC with CIDR `10.0.0.0/16` contains a large private IPv4 address range.

I could divide it into smaller subnet ranges:

- `10.0.1.0/24` – public subnet in AZ A.
- `10.0.2.0/24` – private application subnet in AZ A.
- `10.0.3.0/24` – public subnet in AZ B.
- `10.0.4.0/24` – private application subnet in AZ B.

This separates network tiers and supports deployment across multiple Availability Zones.

### 8. How many usable IPv4 addresses are available in an AWS subnet with a `/24` CIDR?

A `/24` contains 256 IPv4 addresses.

AWS reserves five IPv4 addresses in every subnet, so 251 are available for use.

### 9. What is a route table, and how does AWS use it?

A route table contains rules that determine where network traffic is sent.

Each route has a destination CIDR and a target.

For example:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-xxxxxxxx
```

The first route allows communication within the VPC. The second sends matching IPv4 traffic to the Internet Gateway.

AWS uses the most specific matching route when deciding where to send traffic.

### 10. Two EC2 instances are in the same VPC but cannot communicate. What would you check?

I would check:

1. Whether both instances have valid private IP addresses.
2. Whether their security groups allow the required traffic.
3. Whether network ACLs allow the traffic and return traffic.
4. Whether the route tables provide a valid route.
5. Whether the operating system firewalls allow the connection.
6. Whether the application is listening on the expected port.

Being in the same VPC does not automatically mean every connection is permitted.

### 11. Can two VPCs communicate with each other?

Yes.

Common options include:
- VPC Peering.
- AWS Transit Gateway.
- AWS Site-to-Site VPN.
- AWS Direct Connect for private connectivity from on-premises environments.

The appropriate option depends on the architecture and connectivity requirements.

### 12. What is VPC Peering? Can one VPC access another VPC through a third peered VPC?

VPC Peering creates a private network connection between two VPCs.

Peering is non-transitive.

For example, if VPC A is peered with VPC B, and VPC B is peered with VPC C, VPC A cannot automatically communicate with VPC C through VPC B.

A separate peering connection or a suitable transit architecture is required.

### 13. Can you create VPC Peering between two VPCs with overlapping CIDR blocks?

No. VPC Peering does not support overlapping IPv4 CIDR blocks between the two VPCs.

The networks must use non-overlapping address ranges.

### 14. What is a VPC Endpoint, and why would you use it?

A VPC Endpoint provides private connectivity from a VPC to supported AWS services without requiring an internet gateway or NAT Gateway for that service traffic.

For example, an EC2 instance in a private subnet can access S3 through an S3 Gateway Endpoint.

This can improve network isolation and reduce NAT Gateway data-processing costs for eligible traffic.

### 15. How would you design a secure three-tier architecture in a VPC?

I would separate the architecture into three layers:

**Public layer**
- Public subnets in multiple AZs.
- Application Load Balancer.
- Internet Gateway route.

**Application layer**
- Private subnets in multiple AZs.
- EC2 instances or application containers.
- No direct inbound internet access to application servers.

**Database layer**
- Private database subnets.
- Database access restricted to the application layer.
- No direct public access.

I would use security groups to allow only the required communication between layers, deploy across multiple AZs, and use monitoring and backups.

### 16. An application in one VPC needs to access an S3 bucket without using the public internet. How would you configure it?

I would create an S3 Gateway VPC Endpoint and associate it with the appropriate route tables.

I would also configure the endpoint policy and S3 bucket policy as required.

The application can then access S3 through the private AWS network path without requiring a NAT Gateway or Internet Gateway for that S3 traffic.

### 17. What is the difference between a VPC and a subnet?

A VPC is the overall virtual network in AWS.

A subnet is a smaller IP network created from the VPC's CIDR range.

A VPC can contain multiple subnets, but each subnet belongs to exactly one Availability Zone.

### 18. How would you design a highly available two-tier application architecture in AWS?

I would design the architecture across at least two Availability Zones to avoid a single point of failure.

A possible design would include:

1. **VPC:** Create a VPC with subnets distributed across at least two Availability Zones.
2. **Load Balancer:** Deploy an internet-facing Application Load Balancer (ALB) in public subnets across both Availability Zones.
3. **Application Tier:** Deploy EC2 instances in private subnets and manage them through an Auto Scaling Group spanning multiple Availability Zones.
4. **Database Tier:** Place the database in private database subnets. For Amazon RDS, configure Multi-AZ deployment when high availability is required.
5. **Security:** Allow application traffic from the ALB security group to the application security group. Allow database traffic only from the application security group.
6. **Monitoring:** Use health checks and CloudWatch alarms to detect failures and support recovery.

**Why is this design useful?**

- If one Availability Zone becomes unavailable, resources in another Availability Zone can continue serving traffic.
- The ALB distributes incoming requests across healthy application instances.
- Auto Scaling can replace unhealthy instances and adjust capacity based on demand.
- The database is not directly exposed to the internet.

### 19. A company wants to completely restrict internet access for one subnet while allowing other subnets to access the internet. How would you achieve this?

I would use separate route tables for the subnets and control their internet routes independently.

For the restricted subnet:

- Associate it with a route table that contains the local VPC route.
- Remove the default IPv4 route (`0.0.0.0/0`) to the Internet Gateway or NAT Gateway.
- If IPv6 is configured, also review the default IPv6 route (`::/0`) and remove any unwanted internet route.

For the subnet that requires internet access, retain the appropriate route through an Internet Gateway or NAT Gateway.

**Important distinction:**

- A route table determines where traffic is directed.
- A Network ACL can allow or deny traffic at the subnet boundary.
- A Security Group controls traffic at the resource level.

Removing an internet route is generally the direct way to prevent a subnet from routing traffic to the public internet. Additional controls may be necessary if the VPC has other connectivity paths, such as Transit Gateway or VPN connections.

### 20. What is an isolated subnet, and how is it different from a private subnet?

An isolated subnet is a subnet whose route table does not contain routes to destinations outside its VPC.

| Subnet type | Internet connectivity |
|---|---|
| Public subnet | Can route directly through an Internet Gateway |
| Private subnet | No direct Internet Gateway route; may use a NAT Gateway for outbound internet access |
| Isolated subnet | No route to destinations outside the VPC |

**Example:**

Suppose a company stores sensitive database servers in an isolated subnet.

Its route table contains the local VPC route but no default route to an Internet Gateway, NAT Gateway, VPN, or other external network.

This prevents the database servers from initiating connections to external networks through those paths.

If the database needs to communicate with a supported AWS service, the architecture can use an appropriate VPC endpoint where applicable, with suitable endpoint and resource policies.

**When would you use an isolated subnet?**

- Sensitive database workloads.
- Internal systems that do not require internet access.
- Workloads requiring strict network isolation.

---

---

# Security Groups and NACLs

## Fundamentals

### 1. What is the difference between a Security Group and a Network ACL?

A Security Group operates at the network-interface level, whereas a NACL operates at the subnet level.

The main differences are:

- Security Groups are stateful; NACLs are stateless.
- Security Groups support allow rules only; NACLs support allow and deny rules.
- Security Groups evaluate all applicable rules; NACLs evaluate numbered rules in ascending order and stop at the first match.
- Security Groups automatically allow response traffic for permitted connections; NACLs require separate inbound and outbound rules.

In practice, I would use Security Groups as the primary access-control mechanism and NACLs when additional subnet-level restrictions are required.

### 2. Explain stateful and stateless behavior with an example.

Suppose a client connects to an EC2 web server on TCP port 80.

With a stateful Security Group, allowing inbound port 80 automatically permits the response traffic.

With a stateless NACL, allowing inbound port 80 does not automatically permit the response. The outbound NACL must also allow traffic to the client's ephemeral port.

This difference is particularly important when troubleshooting network connectivity.

### 3. Can a Security Group explicitly deny traffic from an IP address?

No. Security Groups support allow rules only.

If I need to deny a particular IP range at the subnet level, I can configure a NACL deny rule.

I should also check whether another Security Group rule is unnecessarily allowing access and remove or restrict it where appropriate.

### 4. What happens when multiple Security Groups are attached to an EC2 instance?

Their applicable rules are combined.

If any associated Security Group allows the traffic, the Security Group layer permits it. Security Groups do not have explicit deny rules that override another group's allow rule.

For example, if one Security Group allows HTTP from the internet, another Security Group's lack of an HTTP rule does not block that traffic.

## Scenario-Based Questions

### 5. An EC2 instance allows inbound HTTP in its Security Group, but users cannot access the website. How would you troubleshoot it?

I would troubleshoot layer by layer:

1. Verify that the application is running and listening on the expected port.
2. Check the instance's Security Group inbound rule.
3. Check the subnet's NACL inbound and outbound rules.
4. Verify the route table and Internet Gateway route if public access is intended.
5. Check whether the instance has a public IPv4 address or another suitable public access path.
6. Check the operating system firewall.
7. Use VPC Flow Logs or Reachability Analyzer to investigate traffic.

I would not assume that the Security Group is the only possible cause.

### 6. A Security Group allows inbound traffic, but the connection still times out. What could be wrong?

Possible causes include:

- A NACL rule is blocking inbound or return traffic.
- The subnet route table is incorrect.
- The instance does not have a suitable public IP or network path.
- The application is not listening on the expected port.
- The operating system firewall is blocking traffic.
- The client is connecting to the wrong IP address or port.

I would verify each layer rather than changing Security Group rules blindly.

### 7. An EC2 instance can receive a request, but the response never reaches the client. What would you investigate?

I would first identify whether the issue is at the application, operating system, or network layer.

If a NACL is involved, I would check its outbound rules because NACLs are stateless. The response must be allowed toward the client's ephemeral port.

I would also inspect the relevant route tables and use VPC Flow Logs to identify rejected traffic.

### 8. How would you allow an application server to access a database without exposing the database to the internet?

I would place the database in a private subnet and create separate Security Groups.

- The application Security Group would allow the required outbound database connection.
- The database Security Group would allow inbound database traffic only from the application Security Group.
- I would not allow the database port from `0.0.0.0/0`.

For PostgreSQL, the default port is TCP 5432. The actual port should match the database configuration.

### 9. Your company wants to block a specific IP range from accessing resources in a subnet. Would you use a Security Group or NACL?

A NACL is suitable because it supports explicit deny rules at the subnet level.

I would add a numbered inbound deny rule for the unwanted IP range and ensure that the remaining rules have the intended order.

I would also verify the outbound rules if blocking communication in both directions is required.

### 10. SSH is allowed in the Security Group, but you still cannot connect to EC2. What would you check?

I would check:

- Whether the inbound TCP port 22 rule allows the client's current public IP.
- Whether the NACL permits inbound SSH and outbound return traffic.
- Whether the instance has a reachable network path.
- Whether the route table and Internet Gateway are configured correctly for public SSH access.
- Whether the instance has a public IP.
- Whether the SSH service is running and the correct key pair and username are being used.

A Security Group rule alone does not guarantee SSH connectivity.

### 11. What is the purpose of ephemeral ports, and why do they matter for NACLs?

When a client initiates a connection, it generally selects a temporary source port called an ephemeral port.

For example, a client might connect from port 52000 to a web server's TCP port 80.

The server's response is sent back to the client's temporary port.

Because NACLs are stateless, the relevant outbound or inbound response path must allow this traffic. Otherwise, the connection can fail even when the server's application port is allowed.

The exact ephemeral port range depends on the client operating system and network path.

## Practical and Configuration Questions

### 12. How would you configure Security Groups for a three-tier application?

I would create separate Security Groups for the web, application, and database tiers.

- Web tier: Allow inbound HTTP/HTTPS from intended public clients.
- Application tier: Allow inbound application traffic only from the web tier.
- Database tier: Allow inbound database traffic only from the application tier.

I would use Security Group references rather than hardcoding instance IP addresses wherever possible.

This limits communication to the required application paths.

### 13. How does AWS evaluate NACL rules?

AWS evaluates NACL rules in ascending numerical order.

It applies the first rule that matches the traffic and stops evaluating further rules.

For example, if rule 100 allows an IP range and rule 110 denies that same range, rule 100 takes precedence because it is evaluated first.

If no numbered rule matches, the final `*` rule applies.

### 14. Can a subnet have multiple NACLs? Can one NACL be associated with multiple subnets?

A subnet can be associated with only one NACL at a time.

However, a single NACL can be associated with multiple subnets.

If I associate a different NACL with a subnet, that association replaces its previous NACL association.

### 15. Does a NACL block communication between two EC2 instances in the same subnet?

No. NACLs filter traffic entering and leaving a subnet. They do not filter traffic that stays within the same subnet.

However, Security Groups, operating system firewalls, and application configurations can still prevent communication.

### 16. How would you investigate whether a Security Group or NACL is blocking traffic?

I would:

1. Identify the source, destination, protocol, and port.
2. Inspect the Security Groups associated with the source and destination network interfaces.
3. Inspect the NACLs associated with the relevant subnets.
4. Check route tables and other network components.
5. Use VPC Flow Logs to investigate accepted and rejected traffic.
6. Use Reachability Analyzer to analyze the configured network path.

This helps identify the actual blocking layer instead of making unnecessary configuration changes.

---

# Route 53 – DNS

## Fundamentals

### 1. What is Amazon Route 53, and how does it work?

Amazon Route 53 is AWS's managed DNS service. It translates domain names into information that clients use to reach applications and services.

It supports domain registration, DNS hosting, routing policies, and health checks.

For example, I can configure `www.example.com` to resolve to an Application Load Balancer using a Route 53 Alias record.

### 2. Explain what happens when a user enters a domain name in a browser.

The browser first checks its DNS cache. If it does not have a usable answer, the operating system's configured DNS resolver is queried.

A recursive resolver obtains the required DNS information, potentially querying the DNS hierarchy if the answer is not cached.

The resolver returns the IP address, and the browser connects to the destination server.

### 3. What is the difference between a public and private hosted zone?

A public hosted zone contains DNS records that can be resolved through public DNS.

A private hosted zone contains records intended for resolution from associated VPCs through AWS's private DNS resolution path.

I would use a public hosted zone for a customer-facing website and a private hosted zone for internal services such as `db.internal.example.com`.

### 4. What is the difference between A, AAAA, and CNAME records?

- A maps a domain name to an IPv4 address.
- AAAA maps a domain name to an IPv6 address.
- CNAME maps one domain name to another domain name.

For example, an A record can point `www.example.com` to an IPv4 address, while a CNAME can point it to another hostname.

### 5. What is TTL, and how does it affect DNS changes?

TTL specifies how long a DNS resolver can cache a DNS record.

A lower TTL allows resolvers to refresh their answers sooner, but can increase DNS query volume. A higher TTL improves caching but can delay the visibility of DNS changes.

Before a planned DNS migration, I would consider lowering the TTL in advance, allowing the previous TTL to expire, and then making the change.

### 6. What is the difference between an Alias record and a CNAME record in Route 53?

A CNAME maps one hostname to another hostname and cannot be used at the zone apex.

A Route 53 Alias record can point to supported AWS resources, such as an Application Load Balancer or CloudFront distribution. It can also be used at the zone apex for supported targets.

For example, I would use an Alias A record to point `example.com` to an Application Load Balancer.

## Scenario-Based Questions

### 7. A company wants to send 10% of traffic to a new application version while keeping 90% on the existing version. Which routing policy would you use?

I would use Weighted Routing.

I would configure two records with the same name and type, assigning a weight of 90 to the existing version and 10 to the new version.

Route 53 uses these weights when selecting DNS responses. Actual application request distribution may differ because DNS resolvers cache responses.

### 8. A company operates applications in Mumbai and Singapore. It wants users to reach the Region with the lowest network latency. Which routing policy would you use?

I would use Latency-Based Routing.

I would configure records for both regional endpoints. Route 53 uses AWS latency information to select an endpoint expected to provide lower network latency for the DNS query.

I would also monitor application performance independently because DNS latency selection does not guarantee the fastest application response in every situation.

### 9. A company wants Indian users to reach an India-based application and European users to reach a Europe-based application. Which routing policy would you choose?

I would use Geolocation Routing.

I would create records for the relevant geographic locations and configure a default record for users who do not match a specific location.

This is appropriate when routing depends on the user's geographic location rather than measured network latency.

### 10. The primary application endpoint becomes unavailable. How would you configure Route 53 to direct users to a backup endpoint?

I would use Failover Routing with primary and secondary records.

I would configure a health check for the primary endpoint and associate the appropriate health-check configuration with the primary record.

When the primary is considered unhealthy, Route 53 can return the secondary endpoint for DNS queries.

I would also ensure that the secondary environment is running and has the required application data. DNS failover alone does not replicate data or recover the application.

### 11. You changed a DNS record, but some users are still reaching the old server. How would you troubleshoot it?

I would investigate DNS caching and delegation.

First, I would check the configured record and TTL. Then I would use `dig` to inspect the answer from different resolvers.

I would also verify that the domain delegates to the correct authoritative name servers.

Some users may continue receiving an old answer until their cached DNS entries expire.

### 12. A website works when accessed through its IP address but not through its domain name. What would you check?

I would check:

1. Whether the DNS record points to the correct destination.
2. Whether the domain uses the intended hosted zone.
3. Whether the registrar's name server delegation is correct.
4. Whether the resolver is returning a stale cached answer.
5. Whether the domain registration and DNS configuration are valid.

I would use `dig`, `nslookup`, and authoritative name server queries to narrow down the issue.

### 13. An application running inside a VPC needs to resolve an internal database hostname. How would you implement this?

I would create a Route 53 private hosted zone, associate it with the required VPC, and create a DNS record for the database.

For example, the application could connect to `db.internal.example.com` instead of using a hardcoded private IP address.

I would also verify the VPC DNS attributes and network connectivity to the database.

### 14. A company has an on-premises data center and AWS workloads. The on-premises servers need to resolve private AWS DNS names. How would you configure this?

I would consider Route 53 Resolver inbound endpoints.

The on-premises DNS infrastructure can forward appropriate DNS queries to the inbound endpoint in AWS.

If AWS workloads also need to resolve internal names maintained by the on-premises DNS servers, I would consider outbound Resolver endpoints and forwarding rules.

## Practical and Configuration Questions

### 15. What is the difference between domain registration and DNS hosting?

Domain registration is the process of registering and maintaining the right to use a domain name.

DNS hosting manages the records that determine where the domain and its subdomains resolve.

A domain can be registered with one provider while its DNS hosting is managed by Route 53.

### 16. You created a public hosted zone in Route 53, but the domain is not resolving. What could be wrong?

Creating a hosted zone does not automatically make Route 53 authoritative for a domain registered elsewhere.

I would check whether the registrar's name server delegation points to the four name servers assigned to the Route 53 hosted zone.

I would also verify that the required records exist and that the domain's registration is active.

### 17. What is the difference between Weighted Routing and Multivalue Answer Routing?

Weighted Routing selects DNS responses based on configured weights. It is useful for gradual traffic migration or distributing DNS responses between versions.

Multivalue Answer Routing can return multiple healthy resource values in a DNS response, up to eight.

Neither is a complete replacement for an application load balancer.

### 18. Can Route 53 replace an Application Load Balancer?

No. Route 53 provides DNS-based traffic direction, whereas an Application Load Balancer distributes application requests across registered targets.

Route 53 can direct users to an Application Load Balancer, but it does not perform the same per-request load balancing.

### 19. How would you migrate an existing domain's DNS hosting to Route 53?

I would:

1. Export or document all existing DNS records.
2. Create a Route 53 hosted zone.
3. Recreate and verify the required records.
4. Obtain the Route 53 name servers.
5. Update the registrar's name server delegation.
6. Verify DNS resolution using multiple resolvers.
7. Monitor the migration and retain the previous DNS configuration during the transition where possible.

I would pay particular attention to email records such as MX, SPF, and DKIM-related TXT records to avoid disrupting email delivery.

### 20. How would you investigate DNS resolution problems from an Ubuntu machine?

I would use standard DNS utilities.

```bash
dig example.com
dig example.com A
dig example.com NS
dig example.com MX
nslookup example.com
```

To query a particular resolver:

```bash
dig @8.8.8.8 example.com
```

I would compare the returned answers, TTL values, and authoritative name servers to identify whether the problem is related to DNS records, delegation, caching, or the resolver.

# Secure VPC Setup with EC2 Instances

### 1. What makes a subnet public or private in AWS?

A subnet is considered public when its associated route table has a route to an Internet Gateway. A private subnet does not have a direct route to an Internet Gateway.

However, a route alone does not make an EC2 instance accessible from the internet. Public IP addressing and appropriate Security Group and NACL rules are also required.

### 2. Can an EC2 instance in a public subnet be inaccessible from the internet?

Yes. A public subnet alone does not guarantee connectivity.

The instance needs a public IP address, a valid route through the Internet Gateway, appropriate Security Group and NACL rules, and an operating system that permits the traffic.

### 3. How can a private EC2 instance access the internet without having a public IP?

A NAT Gateway or NAT instance can provide outbound IPv4 internet connectivity.

The private subnet's route table sends internet-bound traffic to the NAT device. The NAT device resides in a public subnet and uses an Elastic IP.

This allows the private instance to initiate outbound connections without accepting unsolicited inbound internet connections.

### 4. Why should a database server generally be placed in a private subnet?

A private subnet reduces direct exposure to the internet.

The database can accept connections only from authorized application servers or other trusted network sources.

For example, a database Security Group can allow PostgreSQL traffic on TCP port 5432 only from the application server's Security Group.

### 5. How would you troubleshoot an EC2 instance that cannot access the internet?

I would check the subnet's route-table association, the default route, Internet Gateway attachment, public IP assignment, Security Group rules, NACL rules, and operating-system firewall.

I would also verify that DNS resolution works and that the application or service itself is running.

### 6. A public EC2 instance has a public IP address, but it cannot access the internet. How would you troubleshoot it?

I would trace the traffic path instead of immediately changing the Security Group.

1. Confirm that the Internet Gateway is attached to the VPC.
2. Check whether the subnet is associated with the intended public route table.
3. Verify that the route table contains `0.0.0.0/0` pointing to the Internet Gateway.
4. Check the instance's public IPv4 address or Elastic IP.
5. Review outbound Security Group rules and the subnet's NACL rules.
6. Check the operating system firewall, DNS resolution, and application configuration.

A public IP alone does not guarantee internet connectivity.

### 7. Can a public EC2 instance communicate with a private EC2 instance in the same VPC? Does it require a NAT Gateway?

Yes. Both instances can communicate through the VPC's automatically created local route, provided their Security Groups, NACLs, and operating-system firewalls permit the traffic.

A NAT Gateway is not required for communication between instances in the same VPC. NAT is used to provide outbound internet connectivity to resources in private subnets.

For example, the private instance's inbound Security Group can allow TCP 8080 from the public instance's Security Group.

### 8. A private EC2 instance cannot download software updates. How would you troubleshoot it?

I would check the following:

1. Does the private subnet's route table contain `0.0.0.0/0` pointing to a NAT Gateway?
2. Is the NAT Gateway available and deployed in a public subnet?
3. Does the NAT Gateway's public subnet route table point to an attached Internet Gateway?
4. Does the NAT Gateway have an Elastic IP?
5. Do the instance's outbound Security Group rules and relevant NACL rules allow the traffic and return traffic?
6. Is DNS resolution working?

If the architecture intentionally has no NAT Gateway or another suitable egress path, the private instance will not have general internet access.

### 9. Why can a custom NACL block a connection even when the Security Group allows it?

Security Groups are stateful, but NACLs are stateless.

For example, suppose an EC2 instance receives an SSH connection on TCP port 22. The NACL must also permit the response traffic to the client's ephemeral port.

If the inbound or outbound NACL rules do not allow the required traffic, the connection can fail even when the Security Group allows SSH.

I would inspect both inbound and outbound rules and remember that NACL rules are evaluated in ascending rule-number order.

### 10. How does AWS select a route when multiple routes match a destination?

AWS uses longest prefix match. The most specific matching route takes precedence.

For example:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 10.0.5.0/24 | VPC Peering connection |
| 0.0.0.0/0 | NAT Gateway |

Traffic to `10.0.5.20` uses the `/24` route because it is more specific than the `/16` and default routes.

Traffic to `8.8.8.8` uses the default route to the NAT Gateway.

### 11. How would you securely access an EC2 instance in a private subnet?

I would prefer AWS Systems Manager Session Manager when the instance meets its prerequisites.

It provides managed access without requiring a public IP address or inbound SSH access.

The instance needs a suitable IAM instance role, a supported SSM Agent, and network connectivity to the Systems Manager service endpoints.

Alternatively, a bastion host in a public subnet can provide SSH access to private instances. In that design, SSH access to the private instance should be restricted to the bastion's Security Group.

### 12. Why should an EC2 application use an IAM role instead of storing AWS access keys?

An IAM role provides temporary credentials to the EC2 application through the instance metadata service.

This avoids embedding long-term access keys in source code, configuration files, or deployment scripts.

The role should have a trust policy that allows EC2 to assume it and a permissions policy that grants only the required actions.

For example, an application that reads objects from one S3 bucket should not receive unrestricted S3 access.

### 13. How would you investigate traffic being rejected in a VPC?

I would use VPC Flow Logs to inspect traffic metadata and identify records marked `REJECT`.

I would then review the relevant Security Group and NACL rules, route tables, and network interfaces.

For supported network paths, VPC Reachability Analyzer can help identify configuration components that prevent connectivity.

Flow Logs show traffic metadata, not packet contents, and a `REJECT` record alone does not always identify the exact rule responsible.

### 14. How would you design a secure three-tier application in a VPC?

I would use separate subnet tiers:

- **Public subnets:** For the internet-facing load balancer.
- **Private application subnets:** For application servers.
- **Private database subnets:** For database servers.

The load balancer Security Group would allow the required internet traffic. The application Security Group would allow traffic only from the load balancer. The database Security Group would allow database connections only from the application Security Group.

I would also distribute resources across multiple Availability Zones for high availability.

### 15. How would you improve the availability and security of a single-AZ VPC architecture for production?

I would deploy public and private subnets across at least two Availability Zones.

I would use redundant application instances and a load balancer. Where outbound internet connectivity is required, I would consider a NAT Gateway in each Availability Zone, with private subnets routed to their local NAT Gateway.

I would use Systems Manager for administration, least-privilege IAM roles, restrictive Security Groups, monitoring, and VPC Flow Logs.

I would also review the additional infrastructure and data-transfer costs before implementation.

# Additional Practical Questions

### 1. An EC2 instance is running, but the website hosted on it is unavailable. How would you troubleshoot it?

I would troubleshoot layer by layer:

1. Check whether the EC2 instance is running and its status checks are passing.
2. Check whether the web server process is running.
3. Check whether the application is listening on the expected port.
4. Check the EC2 security group's inbound rules.
5. Check the subnet route table and public IP configuration if public access is expected.
6. Check network ACLs and the operating system firewall.
7. Inspect application and web server logs.
8. Check DNS resolution if users access the application through a domain name.

I would first identify whether the problem is with the application, instance, network, or DNS rather than changing multiple configurations at once.

### 2. Your application server needs to access a database in a private subnet. How would you configure the network?

I would keep both servers within the VPC and configure the database security group to allow the database port only from the application server's security group.

For example, for PostgreSQL, I would allow inbound TCP port 5432 from the application security group.

I would not expose the database port to the entire internet.

### 3. How would you provide secure administrative access to EC2 instances in private subnets?

My preferred option would be Systems Manager Session Manager if the instances have the required IAM role, SSM Agent, and connectivity to Systems Manager endpoints.

A bastion host or EC2 Instance Connect Endpoint can also be used depending on the requirements.

I would avoid exposing SSH to `0.0.0.0/0`.

### 4. A company wants to host an application with high availability and minimum public exposure. What AWS architecture would you suggest?

I would use:
- An Application Load Balancer in public subnets across multiple AZs.
- Application instances in private subnets across multiple AZs.
- A private database deployment with suitable high-availability configuration.
- Security groups that allow only required traffic between layers.
- IAM roles for application access to AWS services.
- CloudWatch for monitoring.

Only the load balancer would accept public application traffic. The application and database layers would remain private.

### 5. How would you investigate an unexpected increase in AWS infrastructure costs?

I would use AWS Cost Explorer and billing reports to identify which services and resources caused the increase.

Then I would check:
- Running EC2 instances and their sizes.
- EBS volumes and snapshots.
- NAT Gateway hourly and data-processing charges.
- Data transfer costs.
- Load balancers and unused resources.
- CloudWatch log ingestion and retention.

I would remove unnecessary resources, right-size workloads, and set up budgets and alerts to detect future increases.

---

# Sources for Interview Preparation

These resources contain publicly shared interview experiences and scenario-based question discussions. The questions in this document have been consolidated and rewritten for clarity.

- [AWS IAM scenario-based interview questions – YouTube](https://www.youtube.com/watch?v=3F0CWPhawDM)
- [AWS DevOps interview scenarios covering EC2, IAM, and VPC – YouTube](https://www.youtube.com/watch?v=GPkuyRygC2E)
- [AWS interview experience – DevOps and Platform Engineer discussion](https://www.reddit.com/r/devops/comments/1ucxhw7/)
- [AWS VPC security and networking interview questions](https://www.reddit.com/r/AWSCertifications/comments/1rx1eiy/)
- [AWS DevOps interview experience – questions asked](https://www.linkedin.com/posts/pavan-reddy-cheedeti-918237281_aws-devops-terraform-activity-7422651901051129857-gZua)
- [AWS DevOps interview experience – EC2, IAM, VPC, and Terraform](https://www.linkedin.com/posts/challa-parthasaradi-5636662a0_aws-devops-linux-activity-7374070446780198912-NyPY)
