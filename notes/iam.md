
# AWS IAM (Identity and Access Management)

## What is IAM?

IAM (Identity and Access Management) is an AWS service used to manage identities and control access to AWS resources.

It determines:
- Who can access AWS resources.
- Which actions they can perform.
- Which resources they can access.
- Under what conditions access is allowed.

**Example:**

Suppose a company has three employees:

- Developer: Needs access to EC2.
- Database Administrator: Needs access to RDS.
- DevOps Engineer: Needs access to EC2, S3 and CloudWatch.

IAM allows the company to assign different permissions to each employee instead of giving everyone full access.

## Why Do We Need IAM?

- To control access to AWS resources.
- To prevent unauthorized access.
- To assign permissions based on job responsibilities.
- To improve account security.
- To avoid giving unnecessary administrative privileges.
- To maintain controlled access across teams and applications.

## Core Components of IAM

IAM mainly involves users, groups, roles and policies.

### IAM User

An IAM user is an identity created within an AWS account to represent a person or workload that needs access to AWS.

An IAM user can have:
- A username and password for console access.
- Access keys for programmatic access through APIs or the AWS CLI.

**Example:**

A company creates an IAM user named `developer` for a developer who needs access to specific AWS services.

Important points:
- Each IAM user has its own identity and credentials.
- Permissions can be assigned directly through policies or inherited through groups.
- Newly created IAM users have no permissions by default.
- IAM user credentials are long-term credentials unless changed or deactivated.

**Note:** AWS recommends temporary credentials and federated access for human users wherever possible. IAM users should not automatically be the default choice for every employee.

### IAM Group

An IAM group is a collection of IAM users.

Instead of assigning the same permissions individually to multiple users, we can assign policies to a group.

All users in that group receive the permissions granted through its policies.

**Example:**

A company has five developers.

Instead of attaching EC2 permissions to each developer individually:

1. Create an IAM group named `Developers`.
2. Add all five developers to the group.
3. Attach an appropriate EC2 policy to the group.

All five users receive the group's permissions.

Important points:
- A group can contain multiple IAM users.
- A user can belong to multiple groups.
- Groups cannot contain other groups.
- Groups are used to simplify permission management.
- IAM groups cannot be assumed like IAM roles.

### IAM Role

An IAM role is an identity that has a set of permissions but is intended to be assumed temporarily by a trusted user, application or AWS service.

Unlike an IAM user, a role does not have permanent username/password credentials or permanent access keys of its own.

When an entity assumes a role, AWS provides temporary security credentials.

**Example:**

Suppose an application running on an EC2 instance needs to read files from an S3 bucket.

Instead of storing AWS access keys inside the application:

1. Create an IAM role.
2. Attach an S3 read-only permissions policy to the role.
3. Configure the role to trust the EC2 service.
4. Attach the role to the EC2 instance.

The application can then obtain temporary credentials through the EC2 instance's role.

Important points:
- Roles provide temporary credentials.
- Roles can be assumed by trusted users, applications and AWS services.
- Roles are commonly used for EC2, Lambda and cross-account access.
- A role has a trust policy defining who or what can assume it.
- A role also needs permission policies defining what it can do.

### IAM User vs Group vs Role

| Feature | User | Group | Role |
|---|---|---|---|
| Represents | Individual identity | Collection of users | Assumable identity |
| Credentials | Long-term credentials | No credentials | Temporary credentials when assumed |
| Permissions | Through attached policies and groups | Through attached policies | Through attached policies |
| Main purpose | Identity management | Group permission management | Temporary access |
| Can be assumed? | Can assume roles if permitted | No | Yes |

## IAM Policies

An IAM policy is a JSON document that defines permissions.

Policies determine which actions are allowed or denied on which resources and under which conditions.

Policies can be attached to IAM users, groups and roles.

### Types of IAM Policies

**AWS Managed Policies**

Policies created and maintained by AWS.

Examples:
- `AmazonEC2ReadOnlyAccess`
- `AmazonS3ReadOnlyAccess`
- `AdministratorAccess`

These policies can be attached to multiple IAM identities.

**Customer Managed Policies**

Policies created and managed by customers within their AWS accounts.

They can be reused across multiple users, groups and roles.

**Inline Policies**

Policies directly embedded into a single IAM user, group or role.

They have a one-to-one relationship with the identity they are attached to and cannot be reused independently.

### Managed Policy vs Inline Policy

| Managed Policy | Inline Policy |
|---|---|
| Can be reused across multiple identities | Belongs to one identity |
| Managed independently | Managed as part of the identity |
| Can be AWS managed or customer managed | Created and maintained by the customer |

## Structure of an IAM Policy

IAM policies are generally written in JSON.

Example: A policy allowing read access to objects in a specific S3 bucket.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::my-company-bucket/*"
    }
  ]
}
```

### Important Policy Elements

| Element | Meaning |
|---|---|
| Version | Policy language version |
| Statement | Contains one or more permission statements |
| Effect | Specifies Allow or Deny |
| Action | Specifies which AWS actions are allowed or denied |
| Resource | Specifies which AWS resources the actions apply to |
| Condition | Optional conditions under which the statement applies |

**Important:** `s3:GetObject` allows reading objects, but it does not grant permission to list the bucket. Listing requires `s3:ListBucket` on the bucket ARN itself.

### Understanding Effect

- `Allow`: Grants the specified permission.
- `Deny`: Explicitly blocks the specified permission.

By default, access is implicitly denied unless an applicable policy allows it.

An explicit Deny overrides an Allow.

### Understanding Action

The Action element specifies the AWS API operations a principal can perform.

Examples:
- `ec2:DescribeInstances`
- `ec2:StartInstances`
- `s3:GetObject`
- `s3:PutObject`

The wildcard `*` can represent multiple actions, but broad permissions should be avoided.

### Understanding Resource

The Resource element specifies the AWS resource on which an action can be performed.

AWS resources are identified using ARNs (Amazon Resource Names).

Example:

`arn:aws:s3:::my-company-bucket/*`

This identifies objects inside the specified S3 bucket.

## What is an ARN?

ARN stands for Amazon Resource Name.

It is a unique identifier used to identify AWS resources.

General format:

`arn:partition:service:region:account-id:resource`

Example:

`arn:aws:ec2:ap-south-1:123456789012:instance/i-0123456789abcdef0`

Components:
- `arn`: Identifies the value as an ARN.
- `aws`: AWS partition.
- `ec2`: AWS service.
- `ap-south-1`: AWS Region.
- `123456789012`: AWS account ID.
- `instance/i-...`: Resource type and resource ID.

Not all ARNs contain every component. For example, S3 bucket ARNs do not include a Region or account ID.

## How IAM Permission Evaluation Works

When a user or role makes a request to access an AWS resource, AWS evaluates the applicable permissions.

Basic process:

1. A principal makes a request.
2. AWS authenticates the principal.
3. AWS evaluates applicable policies.
4. If an applicable explicit Deny exists, the request is denied.
5. Otherwise, the request must have an applicable Allow and satisfy all applicable permission boundaries and organizational controls.
6. AWS allows or denies the request.

**Important concepts:**

- Default behavior is implicit Deny.
- An explicit Deny overrides an Allow.
- An Allow in one policy does not override an applicable explicit Deny in another policy.
- Permissions boundaries and AWS Organizations service control policies can limit maximum permissions.
- Resource-based policies can also participate in access evaluation.

## Authentication vs Authorization

These are two different concepts.

**Authentication:**

Verifies who you are.

Example: Signing in to AWS using your username, password and MFA.

**Authorization:**

Determines what you are allowed to do.

Example: After signing in, IAM permissions determine whether you can launch an EC2 instance or access an S3 bucket.

Authentication answers: Who are you?

Authorization answers: What can you do?

## IAM Role vs Trust Policy vs Permission Policy

These three concepts are important when working with IAM roles.

**IAM Role:**

The identity that a trusted entity can assume.

**Trust Policy:**

Defines who or what is allowed to assume the role.

**Permission Policy:**

Defines what actions the role can perform after it has been assumed.

**Example:**

An EC2 instance needs to read files from S3.

- Trust policy: Allows the EC2 service to assume the role.
- Permission policy: Allows reading objects from a particular S3 bucket.
- IAM role: Connects the trust relationship and permissions.

## Multi-Factor Authentication (MFA)

MFA adds an additional authentication factor beyond a password.

Even if someone obtains a password, they cannot easily sign in without the additional authentication factor.

Examples:
- Authenticator applications.
- Security keys.
- Passkeys.

**Best practice:**
- Enable MFA on the AWS root user.
- Require MFA for human access where applicable.
- Prefer phishing-resistant MFA, such as security keys or passkeys, where supported.

## Root User vs IAM User

### Root User

The root user is the identity created when an AWS account is first established.

It has extensive privileges over the AWS account.

### IAM User

An IAM user is an identity created within an AWS account with permissions assigned through IAM policies.

| Root User | IAM User |
|---|---|
| Created when the AWS account is created | Created by an administrator |
| Has extensive account privileges | Has assigned permissions |
| Cannot be restricted using ordinary IAM identity policies | Permissions can be controlled through IAM |
| Should not be used for routine tasks | Can be used for specific use cases |
| MFA should be enabled | MFA should be enabled where applicable |

**Best practice:** Protect the root user credentials and use appropriately permissioned identities for everyday AWS operations.

## IAM Security Best Practices

- Follow the principle of least privilege.
- Enable MFA for the root user.
- Avoid using root credentials for everyday operations.
- Prefer temporary credentials instead of long-term access keys.
- Use IAM roles for applications running on AWS.
- Avoid storing AWS access keys in application source code.
- Regularly review unused users, policies and credentials.
- Avoid attaching AdministratorAccess unless genuinely required.
- Use customer managed policies when more precise permissions are needed.
- Use IAM Access Analyzer to identify unintended access and refine permissions.

## IAM in DevOps

IAM plays an important role in DevOps because automated applications and deployment pipelines need controlled access to AWS services.

Examples:

**EC2 accessing S3**

An EC2 instance uses an IAM role to access a specific S3 bucket without storing permanent access keys.

**CI/CD pipeline deploying an application**

A deployment pipeline assumes an IAM role with permissions to deploy to the required AWS resources.

**Lambda accessing DynamoDB**

A Lambda function uses an execution role to access a specific DynamoDB table.

**Cross-account access**

A role in one AWS account can trust an identity from another AWS account, allowing controlled access without sharing long-term credentials.

## Practical: Creating an IAM User, Group and Policy

This practical demonstrates the traditional IAM user/group/policy workflow taught in the course.

For modern human workforce access, AWS IAM Identity Center is generally preferred where appropriate. This exercise is for understanding IAM fundamentals.

### Create an IAM Group

1. Open the AWS Management Console.
2. Search for IAM.
3. Open IAM.
4. Select User groups.
5. Click Create group.
6. Enter the group name: `Developers`.
7. Select an appropriate permissions policy for the exercise.
8. Create the group.

### Create an IAM User

1. Open IAM.
2. Select Users.
3. Click Create user.
4. Enter the username: `developer1`.
5. Configure console access only if required for the exercise.
6. Add the user to the `Developers` group.
7. Review the configuration and create the user.

### Create a Customer Managed Policy

1. Open IAM.
2. Select Policies.
3. Click Create policy.
4. Open the JSON editor.
5. Enter a suitable permission policy.
6. Review and create the policy.
7. Attach it to the required IAM group.

### Verify Permissions

1. Sign in using the test user's credentials, if console access was configured.
2. Open the relevant AWS service.
3. Verify that permitted actions work.
4. Verify that actions outside the granted permissions are denied.

**Security note:** Use a test identity and narrowly scoped permissions. Do not give the test user AdministratorAccess merely to make the exercise easier. Keep your root credentials and recovery access secure.

## AWS IAM and AWS IAM Identity Center

IAM and IAM Identity Center are related but serve different access-management needs.

**AWS IAM:**
- Manages IAM users, groups, roles and policies.
- Controls access to AWS resources.
- Provides roles and temporary credentials for workloads and other principals.

**AWS IAM Identity Center:**
- Centralizes workforce access to multiple AWS accounts and applications.
- Integrates with external identity providers.
- Allows users to access assigned AWS accounts through permission sets.
- Uses role-based access and temporary credentials for account access.

IAM Identity Center is especially useful when organizations manage many employees and multiple AWS accounts.

## Interview Questions

**What is AWS IAM?**

IAM is an AWS service used to manage identities and control access to AWS resources through users, groups, roles and policies.

**What is the difference between an IAM user and an IAM role?**

An IAM user is an identity with long-term credentials, whereas an IAM role is assumed by a trusted entity and provides temporary credentials.

**What is an IAM group?**

An IAM group is a collection of IAM users. Permissions attached to the group are inherited by its members.

**Can an IAM user belong to multiple groups?**

Yes. An IAM user can belong to multiple IAM groups and receive permissions from those groups.

**What is an IAM policy?**

An IAM policy is a JSON document that defines which actions are allowed or denied on which resources and under what conditions.

**What is the difference between AWS managed and customer managed policies?**

AWS managed policies are created and maintained by AWS. Customer managed policies are created and maintained by customers within their AWS accounts.

**What is an inline policy?**

An inline policy is directly embedded into a single IAM user, group or role and cannot be independently reused.

**What is the principle of least privilege?**

It means granting only the minimum permissions required to perform a task.

**What is an ARN?**

ARN stands for Amazon Resource Name. It uniquely identifies AWS resources.

**What is the difference between authentication and authorization?**

Authentication verifies identity, while authorization determines which actions that identity can perform.

**What is the difference between a trust policy and a permission policy?**

A trust policy defines who can assume an IAM role. A permission policy defines what the assumed role can do.

**What happens when an IAM user is created without any policies?**

The user has no permissions by default and cannot access AWS resources unless permissions are granted.

**What happens if an IAM policy contains both Allow and explicit Deny for the same action?**

The explicit Deny takes precedence, and the action is denied.

**Why should we use IAM roles for EC2 instances instead of storing access keys?**

IAM roles provide temporary credentials automatically, reducing the risk of exposing long-term access keys in application code or configuration files.

**Why should we enable MFA?**

MFA adds another authentication factor, reducing the risk of unauthorized access if a password is compromised.

**What is the difference between the AWS root user and an IAM user?**

The root user is created with the AWS account and has extensive privileges. IAM users are created within the account and receive assigned permissions.

**What is AWS IAM Identity Center?**

It is a service for centrally managing workforce access to multiple AWS accounts and applications.

## References

- [AWS IAM Official Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [IAM Users, Groups and Roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id.html)
- [IAM Policies and Permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)
- [IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AWS IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)
- [AWS DevOps Zero to Hero – GitHub](https://github.com/iam-veeramalla/aws-devops-zero-to-hero)
