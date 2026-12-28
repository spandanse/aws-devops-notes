
# AWS Networking – Virtual Private Cloud (VPC)

## What is a VPC?

VPC stands for **Virtual Private Cloud**.

Amazon VPC allows us to create a logically isolated virtual network inside AWS where we can launch and manage resources such as EC2 instances.

When creating a VPC, we define its IP address range and configure networking components such as:
- Subnets.
- Route tables.
- Internet Gateways.
- NAT Gateways.
- Network ACLs.
- Security groups.

**Example:**

Suppose a company wants to deploy an application on AWS.

It may create:
- A public subnet for a load balancer.
- Private subnets for backend application servers.
- Private subnets for databases.

This design separates resources according to their purpose and controls how they communicate.

## Why Do We Need a VPC?

A VPC gives us control over the network environment in which AWS resources operate.

We use it to:
- Isolate resources in a virtual network.
- Define private IP address ranges.
- Separate public-facing and internal resources.
- Control network traffic using routing and security rules.
- Connect AWS resources with on-premises networks.
- Design secure and scalable application architectures.

## Default VPC vs Custom VPC

AWS provides a default VPC in each Region where it is available.

### Default VPC

A default VPC is created automatically by AWS.

It generally includes:
- A VPC with a default IPv4 CIDR block.
- Default subnets in Availability Zones.
- An Internet Gateway.
- Route tables with internet routes.
- Default security groups and network ACLs.

Instances launched into default subnets generally receive private IPv4 addresses and public IPv4 addresses by default.

### Custom VPC

A custom VPC is created by the user according to application requirements.

We decide:
- VPC CIDR block.
- Number of subnets.
- Subnet sizes.
- Public and private network design.
- Route tables.
- Internet and private connectivity.

| Default VPC | Custom VPC |
|---|---|
| Created by AWS | Created by the user |
| Comes with a basic network configuration | Network configuration is designed by the user |
| Useful for quick experiments | Useful for controlled application architectures |
| Default subnets are generally public | Can contain public, private and isolated subnets |

## VPC Regional Scope

A VPC belongs to a single AWS Region.

It can contain subnets in multiple Availability Zones within that Region.

For example:

```text
AWS Region
│
└── VPC
    │
    ├── Availability Zone A
    │   └── Subnet A
    │
    └── Availability Zone B
        └── Subnet B
```

A subnet belongs to exactly one Availability Zone.

Using multiple Availability Zones can help build applications that remain available if one Availability Zone experiences a failure.

## CIDR (Classless Inter-Domain Routing)

CIDR is a notation used to represent a range of IP addresses.

Example:

`10.0.0.0/16`

It consists of:
- `10.0.0.0`: Network address.
- `/16`: Prefix length, indicating how many leading bits identify the network.

IPv4 addresses contain 32 bits.

A smaller prefix number represents a larger address range.

### Common CIDR Examples

| CIDR | Total IPv4 addresses |
|---|---:|
| `/16` | 65,536 |
| `/20` | 4,096 |
| `/24` | 256 |
| `/25` | 128 |
| `/26` | 64 |
| `/28` | 16 |

For a basic AWS VPC, a common example is:

`10.0.0.0/16`

We can divide this larger address range into smaller subnet ranges.

Example:

```text
VPC: 10.0.0.0/16

Public Subnet:  10.0.1.0/24
Private Subnet: 10.0.2.0/24
Database Subnet: 10.0.3.0/24
```

These subnet ranges do not overlap and belong to the VPC's address range.

### Understanding CIDR Size

For IPv4:

Total addresses = 2^(32 - prefix length)

Example:

For `/24`:

2^(32 - 24) = 2^8 = 256 addresses.

**Important AWS detail:**

AWS reserves five IPv4 addresses in every subnet.

For a `/24` subnet:
- Total addresses: 256.
- Reserved by AWS: 5.
- Available for use: 251.

When designing a network, account for AWS-reserved addresses and future growth.

### Private IPv4 Address Ranges

The following IPv4 ranges are reserved for private networks:

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

These ranges are commonly used in private networks.

When choosing VPC CIDR blocks, avoid overlapping ranges with networks that may later need to communicate with the VPC, such as other VPCs or an office network.

## What is a Subnet?

A subnet is a smaller network created from the IP address range of a VPC.

It allows us to divide a VPC into smaller network segments.

Example:

```text
VPC: 10.0.0.0/16
│
├── Public Subnet: 10.0.1.0/24
├── Private Subnet: 10.0.2.0/24
└── Database Subnet: 10.0.3.0/24
```

Each subnet belongs to one Availability Zone.

Subnets help us:
- Separate application components.
- Organize resources.
- Control network routes.
- Improve security and network design.
- Build multi-AZ architectures.

## Public Subnet vs Private Subnet

The distinction between public and private subnets depends primarily on the subnet's route table.

### Public Subnet

A public subnet has a route to an Internet Gateway for internet-routable traffic.

Example route:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | Internet Gateway |

The `0.0.0.0/0` route represents all IPv4 destinations not matched by a more specific route.

For an EC2 instance to communicate directly with the internet over IPv4, it also needs a public IPv4 address or Elastic IP, along with appropriate security and network configuration.

### Private Subnet

A private subnet does not have a direct route to an Internet Gateway.

Example route table:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |

Instances in a private subnet can communicate with other resources in the VPC using private IP addresses.

They can also have outbound internet connectivity through a NAT Gateway if one is configured and the private subnet's route table points to it.

### Comparison

| Public Subnet | Private Subnet |
|---|---|
| Has a route to an Internet Gateway | Does not have a direct route to an Internet Gateway |
| Can host internet-facing resources | Commonly hosts internal application and database resources |
| Instances may be directly reachable from the internet if public addressing and security rules permit | Instances are not directly reachable from the internet through an Internet Gateway |
| Example: public load balancer | Example: backend API or database |

**Important:** A public subnet does not automatically make every resource publicly accessible. Public IP addressing, security groups, network ACLs and other network conditions also matter.

Similarly, a private subnet is not automatically able to access the internet.

## Route Tables

A route table contains rules that determine where network traffic is sent.

Each route specifies:
- Destination: The IP address range to which traffic is going.
- Target: Where AWS should send that traffic.

A subnet is associated with a route table.

When traffic leaves an instance, AWS uses the applicable route table to determine the next destination.

### Main Route Table

When a VPC is created, AWS automatically creates a main route table.

Subnets that are not explicitly associated with another route table use the main route table.

### Custom Route Table

We can create additional route tables to control routing for different subnets.

For example:
- A public route table for public subnets.
- A private route table for private subnets.

### Local Route

Every VPC route table automatically contains a local route for communication within the VPC.

Example:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |

This allows resources in the VPC to communicate using their private IP addresses, subject to security controls.

### Example: Public Route Table

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | igw-xxxxxxxx |

The first route handles communication within the VPC.

The second route sends other IPv4 traffic to the Internet Gateway.

### Example: Private Route Table

Without a NAT Gateway:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |

With a NAT Gateway:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | nat-xxxxxxxx |

The second configuration allows eligible outbound IPv4 traffic to use the NAT Gateway.

## Internet Gateway (IGW)

An Internet Gateway is a VPC component that allows communication between a VPC and the internet.

It is horizontally scaled, redundant and highly available.

### Why Do We Need an Internet Gateway?

Suppose we launch an EC2 instance that hosts a public website.

For internet connectivity, we need:
1. An Internet Gateway attached to the VPC.
2. A route to the Internet Gateway in the subnet's route table.
3. A public IPv4 address or another suitable internet-routable address on the instance.
4. Appropriate security group and network ACL rules.

### Example

```text
Internet
   |
   |
Internet Gateway
   |
   |
Public Subnet
   |
   |
EC2 Instance
```

### Important Points

- An Internet Gateway is attached to a VPC, not directly to an EC2 instance.
- A VPC can have only one attached Internet Gateway at a time.
- An Internet Gateway does not automatically make every subnet public.
- The subnet's route table must contain the appropriate route.
- For IPv4, the instance also needs a public IPv4 address or Elastic IP for direct internet communication.
- An Internet Gateway has no hourly charge, although data transfer charges may apply.

## NAT Gateway

NAT stands for Network Address Translation.

A NAT Gateway allows resources in a private subnet to initiate connections to external networks, such as the internet, without allowing unsolicited internet connections to be initiated directly to those private resources through the NAT Gateway.

### Why Do We Need a NAT Gateway?

Suppose a backend EC2 instance is running in a private subnet.

It needs to:
- Download software updates.
- Install packages.
- Contact external APIs.
- Access external repositories.

However, we do not want to expose the backend instance directly to the internet.

A NAT Gateway can provide outbound IPv4 internet connectivity.

### How Does It Work?

1. A private EC2 instance initiates an outbound connection.
2. Its subnet route table sends internet-bound traffic to the NAT Gateway.
3. The NAT Gateway translates the source address.
4. The NAT Gateway sends the traffic through the Internet Gateway.
5. The response returns through the NAT Gateway.
6. The response is forwarded to the original private instance.

### NAT Gateway Architecture

```text
                    Internet
                       |
                       |
                Internet Gateway
                       |
                       |
                 Public Subnet
                       |
                  NAT Gateway
                       |
                       |
                Private Subnet
                       |
                  Backend EC2
```

### Important Points

- A public NAT Gateway is normally placed in a public subnet.
- It uses an Elastic IP address.
- The public subnet containing the NAT Gateway needs a route to the Internet Gateway.
- The private subnet's route table needs a route to the NAT Gateway.
- A NAT Gateway does not allow unsolicited inbound connections to private instances.
- NAT Gateway is a managed AWS service.
- NAT Gateway usage can incur hourly and data processing charges.

**Cost warning:** Do not create a NAT Gateway just for learning without checking the current pricing. It can continue to incur charges while it exists.

## Public and Private Subnet Architecture

A common application architecture separates the public-facing layer from internal application components.

Example:

```text
                         Internet
                            |
                            |
                    Internet Gateway
                            |
             +--------------+--------------+
             |                             |
        Public Subnet A               Public Subnet B
        Availability Zone A           Availability Zone B
             |                             |
        Load Balancer                 Load Balancer
             |
       +-----+------+
       |            |
   Private Subnet A  Private Subnet B
   Application EC2   Application EC2
       |            |
       +-----+------+
             |
        Database Subnets
             |
          Database
```

This architecture separates:
- Internet-facing resources.
- Application servers.
- Database resources.

In a production environment, additional components such as NAT Gateways, load balancers, security groups, network ACLs and monitoring may be required.

## How Traffic Flows in a VPC

### Internet to a Public EC2 Instance

For a typical IPv4 connection:

1. A user sends a request to the EC2 instance's public IP.
2. The request reaches the VPC through the Internet Gateway.
3. The Internet Gateway maps the public address to the instance's private address.
4. The subnet's network controls and instance security group are evaluated.
5. The instance receives the traffic if the configuration allows it.

### Private EC2 Instance to the Internet

When a private EC2 instance uses a public NAT Gateway:

1. The instance sends traffic to an external destination.
2. The private subnet's route table directs the traffic to the NAT Gateway.
3. The NAT Gateway translates the source address.
4. The public subnet route table sends the traffic to the Internet Gateway.
5. The response returns through the NAT Gateway to the private instance.

## VPC Peering

VPC Peering allows two VPCs to communicate privately using their private IP addresses.

Example:

```text
VPC A                 VPC B
10.0.0.0/16           10.1.0.0/16
   |                     |
 EC2 A                  EC2 B
   |                     |
   +------ Peering ------+
```

Important points:
- The VPCs can belong to the same or different AWS accounts.
- They can be in the same or different Regions, subject to supported configurations.
- VPC CIDR ranges must not overlap for a peering connection.
- Routes must be added to the relevant route tables.
- Security rules must allow the required traffic.
- VPC peering is not transitive.

For larger network architectures, AWS Transit Gateway may be more suitable.

## VPC Endpoints

A VPC Endpoint allows resources in a VPC to privately connect to supported AWS services without requiring an Internet Gateway, NAT Gateway or VPN for that service traffic.

Two common types are:

**Gateway Endpoint:**

Used for supported services such as Amazon S3 and DynamoDB.

**Interface Endpoint:**

Uses AWS PrivateLink and creates network interfaces with private IP addresses in selected subnets.

Example:

An EC2 instance in a private subnet can access an S3 bucket through an S3 Gateway Endpoint without routing that traffic through a NAT Gateway.

This can help reduce NAT Gateway usage and improve private connectivity.

## Practical: Designing a Custom VPC

We can design a simple VPC for a web application.

### Network Plan

| Component | CIDR / Configuration |
|---|---|
| VPC | 10.0.0.0/16 |
| Public Subnet | 10.0.1.0/24 |
| Private Subnet | 10.0.2.0/24 |
| Database Subnet | 10.0.3.0/24 |
| Internet Gateway | Attached to VPC |
| Public Route Table | Local + Internet Gateway route |
| Private Route Table | Local route |
| Database Route Table | Local route |

This is a basic learning design. In a production environment, subnets are commonly spread across multiple Availability Zones for resilience.

### Configuration Steps

1. Open the AWS Management Console.
2. Search for VPC.
3. Open the VPC dashboard.
4. Create a VPC with IPv4 CIDR `10.0.0.0/16`.
5. Create the public subnet with CIDR `10.0.1.0/24`.
6. Create the private subnet with CIDR `10.0.2.0/24`.
7. Create the database subnet with CIDR `10.0.3.0/24`.
8. Create an Internet Gateway.
9. Attach the Internet Gateway to the VPC.
10. Create a public route table.
11. Add a route with destination `0.0.0.0/0` and target the Internet Gateway.
12. Associate the public route table with the public subnet.
13. Create a private route table.
14. Associate it with the private subnet.
15. Create or configure a separate database route table if needed.
16. Review the subnet and route table associations.

For this zero-cost learning exercise, do not create a NAT Gateway.

### Verify the Configuration

Check:
- VPC CIDR block.
- Subnet CIDR blocks.
- Availability Zone of each subnet.
- Internet Gateway attachment.
- Public route table route.
- Public subnet association.
- Private subnet association.

Remember: a subnet is public because of its route to an Internet Gateway, not simply because its name contains the word "public".

## Important Cost Considerations

- VPC creation has no additional charge.
- Subnets and route tables have no additional charge.
- Internet Gateway has no hourly charge.
- NAT Gateway incurs hourly and data processing charges.
- Public IPv4 addresses can incur charges.
- Data transfer charges may apply.
- Other networking services and endpoints may also incur charges.

Always check the current AWS pricing before creating billable resources.

## Interview Questions

**What is a VPC?**

A VPC is a logically isolated virtual network in AWS where we launch and manage resources.

**Why do we need a VPC?**

It provides control over IP addressing, network segmentation, routing and network access.

**What is the difference between a default VPC and a custom VPC?**

A default VPC is created by AWS with a basic network setup. A custom VPC is created and configured according to specific requirements.

**What is CIDR?**

CIDR is a notation used to represent an IP address range and its network prefix length.

**How many IPv4 addresses are present in a /24 network?**

256 addresses.

**How many IPv4 addresses are available for use in an AWS /24 subnet?**

251, because AWS reserves five addresses in each IPv4 subnet.

**What is a subnet?**

A subnet is a smaller IP network created from a VPC's IP address range. Each subnet belongs to one Availability Zone.

**What is the difference between a public and private subnet?**

A public subnet has a route to an Internet Gateway. A private subnet does not have a direct route to an Internet Gateway.

**What is a route table?**

A route table contains rules that determine where network traffic is directed.

**What is a local route?**

A route automatically added to a VPC route table that enables communication within the VPC.

**What is an Internet Gateway?**

An Internet Gateway is a VPC component that enables communication between a VPC and the internet.

**Does attaching an Internet Gateway automatically make all subnets public?**

No. The subnet's associated route table must have a route to the Internet Gateway.

**Does a public subnet automatically make an EC2 instance publicly accessible?**

No. The instance also needs appropriate public addressing, routing and security rules.

**What is a NAT Gateway?**

A NAT Gateway allows resources in private subnets to initiate outbound connections to external networks without allowing unsolicited inbound connections through the NAT Gateway.

**What is the difference between an Internet Gateway and a NAT Gateway?**

An Internet Gateway enables internet connectivity for appropriately configured resources in public subnets. A NAT Gateway allows private subnet resources to initiate outbound IPv4 internet connections through a public subnet.

**Can a private subnet access the internet?**

Yes. It can use a NAT Gateway or another configured network path for outbound connectivity.

**Can two VPCs communicate with each other?**

Yes. VPC Peering, Transit Gateway or other supported connectivity options can be used.

**What is VPC Peering?**

It is a private network connection between two VPCs that allows resources to communicate using private IP addresses.

**What is a VPC Endpoint?**

It enables private connectivity from a VPC to supported AWS services without requiring internet access for that service traffic.

**What is the difference between a VPC and a subnet?**

A VPC is the overall virtual network, while a subnet is a smaller network segment inside that VPC.

**Can a subnet span multiple Availability Zones?**

No. A subnet belongs to exactly one Availability Zone.

**Why do companies use multiple Availability Zones?**

To improve application availability and resilience against failures affecting an individual Availability Zone.

## References

- [AWS VPC Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [How Amazon VPC Works](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html)
- [VPC and Subnet Basics](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [VPC CIDR Blocks](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-cidr-blocks.html)
- [Route Tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
- [Internet Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)
- [NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [VPC Peering](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)
- [VPC Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)
- [AWS DevOps Zero to Hero – GitHub](https://github.com/iam-veeramalla/aws-devops-zero-to-hero)
