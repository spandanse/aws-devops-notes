
# Amazon EC2 (Elastic Compute Cloud)

## What is EC2?

Amazon EC2 (Elastic Compute Cloud) is an AWS service that provides resizable virtual servers called **instances** in the cloud.

An EC2 instance allows us to run applications, host websites, install software and perform computing tasks without purchasing physical servers.

**Example:**

Suppose we want to host a Node.js application.

Instead of purchasing a physical server:
1. Launch an EC2 instance on AWS.
2. Choose an operating system.
3. Install Node.js and other dependencies.
4. Deploy the application.
5. Allow the required network traffic.

The application can then be accessed over the internet if the network and security configuration permits it.

## Why Do We Use EC2?

- To host websites and applications.
- To run backend services and APIs.
- To host CI/CD tools such as Jenkins.
- To run databases and other software when self-managed infrastructure is required.
- To create development and testing environments.
- To scale computing capacity according to workload requirements.
- To avoid purchasing and maintaining physical servers.

## EC2 Instance

An EC2 instance is a virtual machine running on AWS infrastructure.

When launching an instance, we configure several components:

| Component | Purpose |
|---|---|
| AMI | Provides the operating system and software image |
| Instance type | Determines CPU, memory and other hardware capabilities |
| Key pair | Used for secure login, such as SSH |
| VPC and subnet | Determine the network in which the instance runs |
| Security group | Controls network traffic |
| EBS volume | Provides persistent block storage |
| IAM role | Grants the instance permissions to access AWS services |

## EC2 Instance Types

An EC2 instance type determines the hardware configuration and capabilities of an instance.

It defines resources such as:
- vCPUs (virtual CPUs).
- Memory (RAM).
- Storage options.
- Network performance.

### Instance Families

AWS provides different instance families for different workloads.

| Family | Purpose | Example workload |
|---|---|---|
| General Purpose | Balanced CPU, memory and networking | Web applications, development environments |
| Compute Optimized | High CPU performance | Batch processing, compute-intensive applications |
| Memory Optimized | High memory capacity | In-memory databases, caching |
| Storage Optimized | High storage performance | Data-intensive applications |
| Accelerated Computing | Hardware accelerators such as GPUs | Machine learning, graphics processing |

Examples of instance families:
- `t3` – General purpose, burstable.
- `m7i` – General purpose.
- `c7i` – Compute optimized.
- `r7i` – Memory optimized.
- `i4i` – Storage optimized.
- `g6` – Accelerated computing.

### Understanding Instance Type Naming

Example: `t3.micro`

- `t`: Instance family.
- `3`: Generation.
- `micro`: Instance size.

The size determines the resources allocated to the instance within that family.

**Important:** Instance types and availability vary by AWS Region and AMI architecture.

## AMI (Amazon Machine Image)

An AMI is a template used to launch EC2 instances.

It contains the information required to create an instance, including:
- Operating system.
- Software and applications included in the image.
- Configuration required to boot the instance.
- Root volume information.

**Examples:**
- Amazon Linux 2023 AMI.
- Ubuntu Server AMI.
- Windows Server AMI.

### Why Do We Need an AMI?

Suppose we need to launch five EC2 instances with the same operating system and application configuration.

Instead of installing and configuring everything manually on each instance, we can create a custom AMI from a configured instance and use it to launch additional instances.

This helps maintain consistency across environments.

### Types of AMIs Based on Ownership

- **AWS-provided AMIs:** Published by AWS.
- **Marketplace AMIs:** Published by third-party vendors, sometimes with additional charges.
- **Community AMIs:** Shared publicly by other AWS users.
- **Custom AMIs:** Created by customers for their own requirements.

Always verify the publisher and security of an AMI before using it.

## EC2 Key Pairs

An EC2 key pair is a set of security credentials used to authenticate access to an EC2 instance.

It consists of:

- **Public key:** Stored on the instance.
- **Private key:** Kept securely by the user.

For Linux instances, SSH uses the private key to authenticate the connection against the public key configured on the instance.

Example key pair file:

`my-ec2-key.pem`

Important points:
- Protect the private key.
- Never upload private keys to GitHub.
- Do not share private keys with unauthorized users.
- Restrict file permissions on Linux.

Example:

```bash
chmod 400 my-ec2-key.pem
```

The actual SSH connection procedure is covered separately in `connecting-to-ec2.md`.

## Security Groups

A security group acts as a virtual firewall associated with an EC2 instance's network interface.

It controls:
- Inbound traffic: Traffic entering the instance.
- Outbound traffic: Traffic leaving the instance.

Security group rules specify protocols, ports and allowed sources or destinations.

### Example

Suppose we are hosting a web application on an EC2 instance.

| Type | Port | Purpose |
|---|---|---|
| SSH | 22 | Remote Linux administration |
| HTTP | 80 | Web traffic |
| HTTPS | 443 | Secure web traffic |
| Custom TCP | 3000 | Example Node.js application port |

Important points:
- Security groups are stateful.
- They support allow rules, not explicit deny rules.
- Return traffic for an allowed connection is automatically permitted.
- Security groups can be associated with multiple instances.
- Multiple security groups can be associated with a network interface.

**Security best practice:**

Do not expose SSH (port 22) to the entire internet using `0.0.0.0/0` unless there is a specific, justified requirement. Restrict access to your trusted IP address or use a more secure access method.

Security groups and NACLs are covered in more detail in the AWS Security topic.

## EBS (Elastic Block Store)

Amazon EBS provides persistent block storage for EC2 instances.

Think of EBS as a virtual hard disk attached to an EC2 instance.

It can store:
- Operating system files.
- Application files.
- Databases.
- Logs.
- Other application data.

### Types of EBS Volumes

| Volume type | Purpose |
|---|---|
| General Purpose SSD (gp3, gp2) | General workloads and boot volumes |
| Provisioned IOPS SSD (io1, io2) | I/O-intensive workloads |
| Throughput Optimized HDD (st1) | Frequently accessed, throughput-intensive workloads |
| Cold HDD (sc1) | Infrequently accessed, throughput-oriented workloads |

### Important EBS Concepts

**Root Volume:**

The root volume contains the operating system required to boot the EC2 instance.

**Additional Data Volume:**

An additional EBS volume can be attached to store application data separately from the root volume.

**Snapshots:**

An EBS snapshot is a point-in-time backup of an EBS volume, stored and managed by AWS.

Snapshots can be used to restore data or create new volumes.

### EBS vs Instance Store

| EBS | Instance Store |
|---|---|
| Persistent block storage | Temporary storage physically associated with the host |
| Can exist independently of the instance | Tied to the instance's lifecycle |
| Can be detached and reattached, subject to supported configurations | Cannot be detached and reattached like EBS |
| Supports snapshots | Does not provide EBS-style snapshots |

**Important:** EBS storage can continue to incur charges even when the associated EC2 instance is stopped.

By default, the root EBS volume is usually configured for deletion when the instance is terminated. This behavior can be changed. Additional EBS volumes are not automatically deleted by default.

## Public IP vs Private IP

An EC2 instance can have a private IP address and, depending on its network configuration, a public IP address.

### Private IP Address

A private IP address is used for communication within private networks, such as a VPC.

Example:

`10.0.1.25`

Uses:
- Communication between EC2 instances.
- Communication with private databases.
- Internal application communication.

### Public IP Address

A public IP address allows an instance to communicate with resources outside its private network through internet connectivity, provided routing and security rules allow it.

Example:

`13.x.x.x`

Uses:
- Accessing a public web application.
- Connecting to an instance from an external network.

### Elastic IP Address

An Elastic IP is a static public IPv4 address allocated to an AWS account.

It can be associated with an EC2 instance or network interface.

Unlike an automatically assigned public IPv4 address, an Elastic IP can remain associated with the account when an instance is stopped or terminated, until it is released.

Important:
- Public IPv4 addresses can change after a stop/start cycle.
- Elastic IPs are useful when a stable public IPv4 address is required.
- Elastic IP addresses and public IPv4 addresses can incur charges. Check current AWS pricing before allocating one.

## EC2 Instance Lifecycle

An EC2 instance passes through different states during its lifetime.

### Pending

The instance is being launched and prepared.

### Running

The instance is active and can execute applications.

### Stopping

AWS is stopping the instance.

### Stopped

The instance is shut down.

The compute instance is no longer running, but attached EBS storage normally remains available.

### Shutting-down

The instance is in the process of being terminated.

### Terminated

The instance has been permanently deleted and cannot be restarted.

### Important Operations

**Start:**

Starts a stopped instance.

**Stop:**

Shuts down an EBS-backed instance without deleting it.

**Reboot:**

Restarts the operating system without going through a normal stop/start lifecycle.

**Terminate:**

Permanently deletes the instance.

### Stop vs Terminate

| Stop | Terminate |
|---|---|
| Instance can be started again | Instance cannot be restarted |
| EBS volumes normally remain | Root volume is usually deleted by default |
| Instance compute charges stop | Instance compute charges stop |
| Some instance configuration is retained | Instance is permanently removed |

**Cost note:** Stopping an instance does not automatically eliminate every charge. EBS storage, snapshots and other allocated resources may continue to incur charges.

## EC2 Pricing Models

AWS provides different pricing models for EC2.

### On-Demand Instances

Pay for compute capacity based on usage without a long-term commitment.

Suitable for:
- Short-term workloads.
- Testing and development.
- Applications with unpredictable usage.

### Reserved Instances

Provide discounted pricing in exchange for a commitment, typically for one or three years.

They are primarily a billing discount model for eligible EC2 usage rather than a separate instance state.

### Savings Plans

Provide discounted compute pricing in exchange for committing to a specified amount of usage over a one- or three-year term.

### Spot Instances

Use spare AWS compute capacity at discounted prices.

However, AWS can interrupt Spot Instances when it needs the capacity back.

Suitable for:
- Batch processing.
- Fault-tolerant workloads.
- Background jobs.
- Flexible workloads that can handle interruptions.

### Dedicated Hosts

Provide physical servers dedicated to a single customer.

They are useful for specific licensing, compliance and isolation requirements.

## User Data

EC2 User Data allows us to pass startup scripts or configuration instructions when launching an instance.

It is commonly used to automate initial instance setup.

Example: Installing Nginx on an Amazon Linux instance.

```bash
#!/bin/bash
dnf install -y nginx
systemctl enable nginx
systemctl start nginx
```

When configured as user data, this script runs during the instance's first boot by default.

Use cases:
- Installing software.
- Starting services.
- Configuring application environments.
- Performing initial server setup.

**Important:** User data is not a secure place to store passwords, access keys or other secrets.

## IAM Role for EC2

An EC2 instance can use an IAM role to access other AWS services securely.

**Example:**

Suppose an application running on EC2 needs to read objects from an S3 bucket.

Without an IAM role, developers might be tempted to store AWS access keys inside the application.

This is unsafe.

Instead:
1. Create an IAM role.
2. Configure its trust policy to allow EC2 to assume the role.
3. Attach an S3 read-only permissions policy.
4. Attach the role to the EC2 instance.

The application can obtain temporary credentials automatically.

This avoids storing long-term access keys in the application.

## Practical: Launching an EC2 Instance

The following is the basic workflow for launching an instance using the AWS Management Console.

1. Open the AWS Management Console.
2. Search for EC2.
3. Open the EC2 dashboard.
4. Select Launch instance.
5. Enter an instance name.
6. Select an appropriate AMI.
7. Select an instance type.
8. Create or select a key pair.
9. Configure the VPC and subnet.
10. Configure the security group.
11. Configure the EBS root volume.
12. Review the estimated costs and configuration.
13. Launch the instance.

After launch, verify:
- Instance state.
- Instance ID.
- Private IP.
- Public IP, if assigned.
- Security group.
- EBS volume.
- Instance type.

The detailed SSH connection procedure is documented separately in `connecting-to-ec2.md`.

## First EC2 Project: Deploy a Web Application

The Day 3 course project involves deploying a web application such as Jenkins on EC2 and accessing it externally.

Basic workflow:

1. Launch an EC2 instance.
2. Connect to it using SSH.
3. Install the required application.
4. Configure the application to run as a service.
5. Configure the security group to allow the required application port.
6. Access the application using the instance's public IP and application port.

Example:

If Jenkins is configured to listen on port `8080`, the application URL would look like:

`http://<EC2-PUBLIC-IP>:8080`

The security group must allow inbound traffic on the required port from the intended source.

For production environments, HTTPS, restricted access and appropriate network architecture should be implemented.

## Important Cost and Security Considerations

- Check EC2 pricing and account eligibility before launching an instance.
- Do not assume that an instance is free just because it is small.
- Stop instances when they are not needed.
- Remember that EBS volumes and snapshots can still incur charges.
- Avoid allocating unnecessary Elastic IP addresses.
- Do not expose SSH to everyone.
- Use IAM roles instead of hardcoded AWS access keys.
- Use trusted AMIs.
- Enable EBS encryption where appropriate.
- Monitor resource usage and billing.

## Interview Questions

**What is Amazon EC2?**

Amazon EC2 is an AWS service that provides resizable virtual servers called instances in the cloud.

**What is an EC2 instance?**

An EC2 instance is a virtual machine running on AWS infrastructure.

**What is an AMI?**

An Amazon Machine Image is a template containing the operating system and software configuration required to launch an EC2 instance.

**What is an EC2 instance type?**

An instance type defines the hardware capabilities of an instance, including CPU, memory, storage and networking capacity.

**What is the difference between an AMI and an EC2 instance?**

An AMI is a template used to launch an instance. An EC2 instance is the running virtual server created from that template.

**What is a key pair in EC2?**

A key pair consists of a public key and private key used for authentication when connecting to an instance.

**What is a security group?**

A security group is a virtual firewall that controls inbound and outbound traffic for an EC2 instance's network interface.

**What is the difference between a public IP and a private IP?**

A public IP is used for communication outside private networks, while a private IP is used for internal network communication.

**What is an Elastic IP?**

An Elastic IP is a static public IPv4 address allocated to an AWS account that can be associated with an EC2 instance or network interface.

**What is EBS?**

Amazon Elastic Block Store provides persistent block storage volumes for EC2 instances.

**What is the difference between EBS and Instance Store?**

EBS provides persistent storage independent of the instance lifecycle, whereas Instance Store provides temporary storage tied to the instance.

**What happens when an EC2 instance is stopped?**

The instance stops running, but its EBS volumes normally remain. Compute charges stop, although storage and other associated charges may continue.

**What is the difference between stopping and terminating an EC2 instance?**

Stopping shuts down an instance that can be started again. Terminating permanently deletes the instance.

**What happens to the public IP when an EC2 instance is stopped and started?**

An automatically assigned public IPv4 address is generally released on stop and a new one is assigned on start. An Elastic IP can retain a stable address.

**What are the different EC2 pricing models?**

Common purchasing options include On-Demand, Reserved Instances, Savings Plans, Spot Instances and Dedicated Hosts.

**What is a Spot Instance?**

A Spot Instance uses spare AWS compute capacity at discounted prices but can be interrupted by AWS.

**What is EC2 User Data?**

User Data allows scripts to run during instance initialization, commonly to automate software installation and initial configuration.

**Why should we attach an IAM role to an EC2 instance?**

An IAM role provides temporary credentials so applications can access AWS services without storing permanent access keys.

**Can an EC2 instance be launched without a public IP?**

Yes. An EC2 instance can operate using only a private IP address and communicate through private networking or other configured network paths.

**Can we change the instance type of a running EC2 instance?**

For a typical EBS-backed instance, stop it, change the instance type to a compatible type and start it again.

## References

- [AWS EC2 Official Documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [Launching an EC2 Instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/LaunchingAndUsingInstances.html)
- [EC2 Instance Types](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-types.html)
- [Amazon Machine Images](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)
- [EC2 Security Groups](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html)
- [Amazon EBS](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html)
- [EC2 Instance Lifecycle](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)
- [EC2 Pricing](https://aws.amazon.com/ec2/pricing/)
- [AWS DevOps Zero to Hero – GitHub](https://github.com/iam-veeramalla/aws-devops-zero-to-hero)
