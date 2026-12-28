
# Introduction to AWS and Cloud Computing

## What is Cloud Computing?

Cloud computing is the delivery of computing resources such as servers, storage, databases, networking and software over the internet on an on-demand basis.

Instead of purchasing and maintaining physical infrastructure, companies can rent computing resources from cloud providers and pay according to their usage.

**Example:**

A company needs a server to host its application.

- Traditional approach: Purchase a physical server, install it, configure networking and maintain it.
- Cloud approach: Launch a virtual server on AWS and use it to host the application.

## Traditional IT Infrastructure vs Cloud Computing

| Traditional IT | Cloud Computing |
|---|---|
| Requires purchasing physical hardware | Resources are provisioned from a cloud provider |
| High initial investment | Lower initial infrastructure investment |
| Hardware maintenance is the company's responsibility | Cloud provider manages underlying hardware |
| Scaling requires purchasing additional hardware | Resources can be scaled as needed |
| Provisioning can take days or weeks | Resources can be provisioned in minutes |
| Capacity must often be planned in advance | Resources can be adjusted based on demand |

Traditional infrastructure is also known as **on-premises infrastructure** when hosted within an organization's own facilities.

## Types of Cloud Deployment Models

### Public Cloud

A public cloud is a cloud environment where infrastructure and services are provided by a third-party cloud provider over the internet.

The underlying physical infrastructure is owned and managed by the cloud provider. Multiple customers use the provider's infrastructure, while their resources and data are logically isolated.

**Examples:**
- Amazon Web Services (AWS)
- Microsoft Azure
- Google Cloud Platform (GCP)

**Advantages:**
- No need to purchase physical infrastructure.
- Easy scalability.
- Pay-as-you-go pricing.
- Access to services across multiple geographical locations.

### Private Cloud

A private cloud is a cloud environment dedicated to a single organization.

The organization has greater control over its infrastructure, resources and security configuration.

It can be hosted in the organization's own data center or by a third-party provider.

**Advantages:**
- Greater control over infrastructure.
- More customization.
- Suitable for workloads with specific security, compliance or isolation requirements.

**Disadvantages:**
- Can require significant infrastructure investment.
- Requires management and maintenance.
- Scaling may be more complex and expensive.

### Hybrid Cloud

Hybrid cloud combines public cloud infrastructure with private cloud or on-premises infrastructure.

An organization can keep sensitive workloads in its private environment while using public cloud resources for applications that need scalability.

**Example:**

A banking organization may keep certain sensitive systems in its private environment while hosting its customer-facing application on AWS.

## Why Are Companies Moving to Public Cloud?

- **Cost reduction:** Reduces the need for large upfront investments in physical infrastructure.
- **Scalability:** Resources can be increased or decreased according to workload requirements.
- **Speed:** Infrastructure can be provisioned quickly.
- **Global availability:** Applications can be deployed closer to users in different geographical locations.
- **Reliability:** Cloud services provide features for fault tolerance and high availability.
- **Managed services:** Cloud providers manage many infrastructure and operational tasks.
- **Innovation:** Companies can use services such as AI, analytics, databases and serverless computing without building everything themselves.

Moving to the cloud does not automatically guarantee lower costs or better availability. These depend on architecture, configuration and resource management.

## Important Characteristics of Cloud Computing

- **On-demand self-service:** Users can provision resources whenever required without manually contacting the provider.
- **Broad network access:** Cloud services can be accessed over networks using different devices and standard mechanisms.
- **Resource pooling:** The provider's physical resources serve multiple customers through logically isolated environments.
- **Rapid elasticity:** Resources can scale up or down based on demand.
- **Measured service:** Resource usage is monitored and measured, allowing usage-based billing.

## Cloud Service Models

Cloud services are commonly classified into three models.

### IaaS – Infrastructure as a Service

Provides fundamental computing infrastructure such as virtual machines, storage and networking.

The customer manages the operating system, applications and data, while the provider manages the underlying physical infrastructure.

**AWS example:** Amazon EC2.

### PaaS – Platform as a Service

Provides a managed platform for developing, running and deploying applications.

The provider manages much of the underlying infrastructure and platform, allowing developers to focus more on application development.

**Example:** AWS Elastic Beanstalk.

### SaaS – Software as a Service

Provides ready-to-use software over the internet.

Users access the application without managing the underlying infrastructure or platform.

**Examples:** Gmail, Microsoft 365.

### Comparison

| Model | What the customer mainly manages |
|---|---|
| IaaS | OS, applications and data |
| PaaS | Application code and data |
| SaaS | Application usage and user-level configuration |

## Introduction to AWS

**AWS (Amazon Web Services)** is a cloud computing platform provided by Amazon.

It offers services for computing, storage, databases, networking, security, monitoring, application deployment and many other requirements.

AWS allows organizations to build and run applications without purchasing and maintaining all the underlying physical infrastructure themselves.

### Important AWS Service Categories

| Category | AWS Service | Purpose |
|---|---|---|
| Compute | EC2 | Virtual servers |
| Storage | S3 | Object storage |
| Database | RDS | Managed relational databases |
| Networking | VPC | Isolated virtual network |
| DNS | Route 53 | DNS and domain management |
| Identity and Access | IAM | Access and permission management |
| Monitoring | CloudWatch | Monitoring and observability |
| Serverless | Lambda | Run code without managing servers |
| Container Registry | ECR | Store container images |
| Container Orchestration | ECS | Run and manage containers |

These services will be explored in more detail in later topics.

## AWS Global Infrastructure

AWS operates infrastructure across different geographical locations.

### Region

An AWS Region is a separate geographical area where AWS operates its cloud infrastructure.

Examples:
- Mumbai – `ap-south-1`
- Singapore – `ap-southeast-1`
- US East (N. Virginia) – `us-east-1`

A Region contains multiple Availability Zones.

### Availability Zone (AZ)

An Availability Zone is one or more discrete data centers within an AWS Region, with independent infrastructure and redundant power, networking and connectivity.

Multiple AZs help organizations design highly available and fault-tolerant applications.

### Edge Location

Edge locations are infrastructure locations used by AWS services such as CloudFront to deliver content closer to end users.

**Simple relationship:**

Region → Multiple Availability Zones → One or more data centers per AZ.

Edge locations are distributed separately and are not another level inside this hierarchy.

## Shared Responsibility Model

Security in AWS is a shared responsibility between AWS and the customer.

### Security OF the Cloud

AWS is responsible for protecting the underlying cloud infrastructure.

Examples:
- Physical data centers.
- Physical servers.
- Networking infrastructure.
- Hardware and facilities.

### Security IN the Cloud

Customers are responsible for securing what they deploy and configure in AWS.

Examples:
- IAM permissions.
- Application security.
- Data protection.
- Network access configuration.
- Operating system updates for customer-managed EC2 instances.

The exact division of responsibilities depends on the AWS service being used.

**Example:**

For an EC2 instance:
- AWS manages the physical server and underlying infrastructure.
- The customer manages the guest operating system, installed applications, data and instance security configuration.

## AWS Management Console

The AWS Management Console is a web-based interface used to access and manage AWS services.

It allows users to:
- Launch and manage EC2 instances.
- Create S3 buckets.
- Configure VPCs and networking.
- Manage IAM users, roles and permissions.
- Monitor resources.
- View billing and usage information.

AWS resources can also be managed using:
- AWS CLI (Command Line Interface).
- AWS SDKs.
- Infrastructure as Code tools such as Terraform and AWS CloudFormation.

### AWS Account and Root User

An AWS account is the basic container for AWS resources, services, permissions and billing.

The root user is the identity created when an AWS account is first established. It has extensive privileges and should not be used for routine administration.

Important practices:
- Enable MFA on the root user.
- Do not share root credentials.
- Avoid using root for everyday tasks.
- Use appropriately permissioned IAM identities for regular access.

IAM and its access-control mechanisms are covered in the next topic.

## Important Cost Considerations

AWS uses different pricing models, including pay-as-you-go pricing.

Important points:
- Not every AWS service is free.
- Free Tier eligibility and allowances depend on the account and service.
- Some resources can generate charges even when not actively used.
- Always check service pricing before provisioning resources.
- Delete or stop resources when they are no longer required, while remembering that some stopped resources can still incur charges.
- Use AWS Budgets and billing alerts to monitor spending.

**Important:** A billing alert is not a guaranteed spending cap. Alerts may arrive after usage has occurred.

## How AWS Helps DevOps Engineers

AWS provides infrastructure and managed services that support the DevOps lifecycle.

| DevOps Requirement | AWS Service / Example |
|---|---|
| Hosting applications | EC2 |
| Storing application files | S3 |
| Managing infrastructure | CloudFormation |
| Building CI/CD pipelines | CodePipeline |
| Building application code | CodeBuild |
| Deploying applications | CodeDeploy |
| Monitoring applications | CloudWatch |
| Running containers | ECS / EKS |
| Managing container images | ECR |
| Managing access | IAM |

AWS allows DevOps engineers to automate infrastructure provisioning, application deployment, scaling and monitoring.

## Interview Questions

**What is cloud computing?**

Cloud computing is the on-demand delivery of computing resources such as servers, storage, databases and networking over the internet.

**What is the difference between public cloud and private cloud?**

Public cloud infrastructure is provided by an external cloud provider and shared across customers with logical isolation. Private cloud infrastructure is dedicated to a single organization.

**What is hybrid cloud?**

Hybrid cloud combines public cloud infrastructure with private cloud or on-premises infrastructure.

**Why do companies migrate to the cloud?**

To improve scalability, reduce upfront infrastructure investment, provision resources faster, access managed services and support global deployments.

**What is the difference between IaaS, PaaS and SaaS?**

IaaS provides infrastructure, PaaS provides a managed application platform, and SaaS provides ready-to-use software.

**What is AWS?**

AWS is Amazon's cloud computing platform that provides services for compute, storage, networking, databases, security and application deployment.

**What is an AWS Region?**

A Region is a geographical area containing multiple AWS Availability Zones.

**What is an Availability Zone?**

An Availability Zone consists of one or more discrete data centers within an AWS Region, designed with independent infrastructure.

**What is the AWS Shared Responsibility Model?**

It defines the security responsibilities shared between AWS and its customers. AWS secures the underlying cloud infrastructure, while customers secure their resources and configurations within the cloud.

**Does moving to the cloud always reduce costs?**

No. Cloud costs depend on resource usage, architecture, service selection and optimization. Poorly managed resources can make cloud infrastructure expensive.

**What are the different ways to interact with AWS?**

AWS Management Console, AWS CLI and AWS SDKs are common ways to interact with AWS. Infrastructure as Code tools can also provision and manage AWS resources.

## References

- [AWS DevOps Zero to Hero – GitHub Repository](https://github.com/iam-veeramalla/aws-devops-zero-to-hero)
- [AWS Official Documentation – Overview of AWS](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html)
- [AWS – What is Public Cloud?](https://aws.amazon.com/what-is/public-cloud/)
- [AWS – Cloud Hosting Models](https://aws.amazon.com/what-is/cloud-hosting/)
- [AWS – Global Infrastructure](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/global-infrastructure.html)
- [AWS – Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
