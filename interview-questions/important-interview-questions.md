
# Important AWS Interview Questions

This document contains important interview questions collected across all AWS topics.

## Introduction to AWS and Cloud Computing

**What is cloud computing?**

Cloud computing is the on-demand delivery of computing resources such as servers, storage, databases and networking over the internet.

**What is the difference between public cloud and private cloud?**

Public cloud infrastructure is provided by an external cloud provider and used by multiple customers with logical isolation. Private cloud infrastructure is dedicated to a single organization.

**What are IaaS, PaaS and SaaS?**

- IaaS: Provides computing infrastructure.
- PaaS: Provides a managed platform for application development and deployment.
- SaaS: Provides ready-to-use software over the internet.

**What is the difference between an AWS Region and an Availability Zone?**

A Region is a geographical area containing multiple Availability Zones. An Availability Zone consists of one or more discrete data centers within a Region.

**What is the AWS Shared Responsibility Model?**

AWS is responsible for security OF the cloud, while customers are responsible for security IN the cloud. The exact responsibilities depend on the service.

**Does cloud computing always reduce infrastructure costs?**

No. Costs depend on resource usage, architecture and optimization. Poor resource management can increase cloud expenditure.

## IAM – Identity and Access Management

**What is IAM?**

IAM is an AWS service used to manage identities and control access to AWS resources.

**What is the difference between an IAM user and an IAM role?**

An IAM user has long-term credentials, while an IAM role provides temporary credentials to a trusted entity that assumes it.

**What is the difference between an IAM group and an IAM role?**

A group is a collection of IAM users used to manage permissions. A role is an identity that trusted entities can assume to obtain temporary credentials.

**What is the principle of least privilege?**

Granting only the minimum permissions required to perform a particular task.

**What is the difference between a trust policy and a permission policy?**

A trust policy defines who can assume a role. A permission policy defines what actions the role can perform.

**What happens when an IAM user has no permissions?**

The user is implicitly denied access to AWS resources by default.

**What is the difference between AWS managed and customer managed policies?**

AWS managed policies are maintained by AWS, while customer managed policies are created and maintained by customers.

**What is an inline policy?**

A policy embedded directly into one IAM identity rather than maintained as a separate reusable policy.

**What is an ARN?**

Amazon Resource Name, a unique identifier for AWS resources.

**Does an explicit Deny override an Allow?**

Yes. An applicable explicit Deny takes precedence over an Allow.

**Why are IAM roles preferred for EC2 applications?**

They provide temporary credentials without requiring permanent access keys to be stored in application code.

**What is MFA?**

Multi-Factor Authentication adds an additional authentication factor to protect account access.

**What is AWS IAM Identity Center?**

A service that centrally manages workforce access to multiple AWS accounts and applications.

## EC2 – Elastic Compute Cloud

**What is Amazon EC2?**

Amazon EC2 provides resizable virtual servers called instances in the AWS Cloud.

**What is the difference between an AMI and an EC2 instance?**

An AMI is a template containing the operating system and software configuration. An EC2 instance is the virtual server launched from that template.

**What is an EC2 instance type?**

It defines the hardware configuration of an instance, including CPU, memory, storage and networking capabilities.

**What is a key pair?**

A key pair consists of a public key and private key used for authentication when connecting to an EC2 instance.

**What is a security group?**

A virtual firewall that controls inbound and outbound traffic for an EC2 instance's network interface.

**What is the difference between EBS and Instance Store?**

EBS provides persistent block storage, while Instance Store provides temporary storage tied to the instance.

**What is an Elastic IP?**

A static public IPv4 address allocated to an AWS account that can be associated with an EC2 instance or network interface.

**What happens when an EC2 instance is stopped?**

The instance stops running, but its EBS volumes normally remain. Compute charges stop, although storage and other resource charges may continue.

**What is the difference between stopping and terminating an EC2 instance?**

A stopped instance can be started again. A terminated instance is permanently deleted.

**What happens to an automatically assigned public IP after stopping and starting an instance?**

It is generally released on stop and a new public IP is assigned on start. An Elastic IP can retain a stable address.

**What are the different EC2 pricing models?**

On-Demand, Reserved Instances, Savings Plans, Spot Instances and Dedicated Hosts.

**What is a Spot Instance?**

An EC2 instance using spare AWS capacity at discounted prices, but which can be interrupted by AWS.

**What is EC2 User Data?**

A mechanism for running startup scripts during instance initialization to automate initial configuration.

**Why should we attach an IAM role to an EC2 instance?**

It provides temporary credentials to applications running on the instance so they can securely access AWS services without storing long-term access keys.

**Can an EC2 instance run without a public IP?**

Yes. It can operate using a private IP and communicate through private network paths.

**Can we change the instance type of a running EC2 instance?**

For a typical EBS-backed instance, stop it, change its instance type and start it again.

## Connecting to EC2 – SSH

**What is SSH?**

SSH is a secure network protocol used to remotely access and manage computers over an encrypted connection.

**What is the difference between an SSH client and an SSH server?**

The SSH client initiates the connection, while the SSH server accepts incoming connections.

**What is a PEM file?**

A PEM file commonly stores the private key downloaded when creating an EC2 key pair.

**What is the difference between a public key and a private key?**

The public key is installed on the server, while the private key is securely held by the user for authentication.

**Why do we use chmod 400 on a PEM file?**

It ensures that only the file owner can read the private key.

**What is the default SSH port?**

TCP port 22.

**Which security group rule is required for SSH?**

An inbound TCP rule on port 22 from the connecting source IP address.

**What is the default SSH username for Ubuntu?**

`ubuntu`.

**What is the default SSH username for Amazon Linux?**

`ec2-user`.

**What does the -i option do in SSH?**

It specifies the identity file, such as the private key.

**What is SCP?**

SCP is used to securely transfer files between local and remote systems over SSH.

**What is the difference between Connection timed out and Permission denied (publickey)?**

A timeout usually indicates a network connectivity problem. Permission denied (publickey) indicates an authentication problem.

**Can we connect to an EC2 instance without a public IP?**

Yes. Private networking, a bastion host, an EC2 Instance Connect Endpoint or Systems Manager Session Manager can provide access, depending on the configuration.

**What is AWS Systems Manager Session Manager?**

It provides interactive access to managed instances through the AWS console or CLI without requiring inbound SSH access.

**Why should we avoid opening port 22 to 0.0.0.0/0?**

It exposes SSH to connection attempts from anywhere on the internet, increasing the attack surface.

## VPC – Virtual Private Cloud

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

251, because AWS reserves five IPv4 addresses in each subnet.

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
