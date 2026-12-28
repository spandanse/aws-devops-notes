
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
