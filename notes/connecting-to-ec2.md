
# Connecting to an EC2 Instance Using SSH

## What is SSH?

SSH stands for **Secure Shell**.

It is a network protocol used to securely access and manage a remote computer over an unsecured network.

For example, suppose we launch an Ubuntu EC2 instance on AWS. We can use SSH from our local Ubuntu machine to open a terminal session on that remote instance.

After connecting, we can:
- Execute Linux commands.
- Install software.
- Configure services.
- Deploy applications.
- Manage files and permissions.
- Monitor the server.

SSH encrypts the communication between the client and server.

## SSH Client and SSH Server

An SSH connection involves two sides.

**SSH Client:**

The software on the local machine that initiates the connection.

Example: OpenSSH client on Ubuntu.

**SSH Server:**

The software running on the remote machine that accepts SSH connections.

On a typical Linux EC2 instance, the SSH server is provided by OpenSSH.

### Connection Flow

1. We open a terminal on our local machine.
2. We execute an SSH command.
3. The SSH client contacts the EC2 instance over the network.
4. The EC2 instance's SSH server receives the connection request.
5. The server verifies the user's authentication.
6. If authentication succeeds, we get a remote shell.

## How Does SSH Authentication Work?

When launching a Linux EC2 instance, AWS allows us to select or create a key pair.

A key pair consists of:

- **Public key:** Installed on the EC2 instance for authentication.
- **Private key:** Downloaded and securely stored on our local machine.

For example:

`my-ec2-key.pem`

The private key proves that we are authorized to connect as the corresponding user.

### Simplified Authentication Flow

1. The SSH client requests a connection to the server.
2. The server identifies the account being accessed.
3. The server checks whether the corresponding public key is authorized for that account.
4. The client uses its private key to prove possession of the matching key.
5. The server verifies the proof.
6. If verification succeeds, access is granted.

The private key is not sent to the server as plain text during normal public-key authentication.

**Important:** The `.pem` file is a private credential. Anyone who obtains it may be able to access the instance if the other connection requirements are satisfied.

## What is a PEM File?

PEM stands for Privacy-Enhanced Mail. It is a format used to store cryptographic data.

AWS commonly provides an EC2 private key in a `.pem` file.

Example:

`my-ec2-key.pem`

This file must be kept securely on the local machine.

Best practices:
- Never upload the private key to GitHub.
- Never share it publicly.
- Do not place it inside a publicly accessible directory.
- Keep a secure backup.
- Restrict its file permissions.

If the private key is lost, AWS does not provide a way to download the same private key again. Recovery or replacement requires another supported access method or a recovery procedure.

## Why Do We Use chmod 400?

Linux uses file permissions to control who can read, write or execute a file.

SSH checks private key permissions. If the key is accessible to other users, SSH may refuse to use it.

Run:

```bash
chmod 400 my-ec2-key.pem
```

Understanding `400`:

| Permission | Meaning |
|---|---|
| 4 | Owner can read |
| 0 | Group has no permissions |
| 0 | Others have no permissions |

Therefore, only the file owner can read the private key.

To verify:

```bash
ls -l my-ec2-key.pem
```

Expected permission format:

```text
-r-------- 1 user user ... my-ec2-key.pem
```

The filename and ownership details may differ.

## SSH Command Structure

The general SSH command is:

```bash
ssh -i <private-key-path> <username>@<public-ip-or-dns>
```

Understanding each part:

| Part | Meaning |
|---|---|
| `ssh` | Starts the SSH client |
| `-i` | Specifies the identity/private key file |
| `<private-key-path>` | Location of the `.pem` file |
| `<username>` | Linux account on the EC2 instance |
| `@` | Separates username from the host |
| `<public-ip-or-dns>` | Address of the EC2 instance |

Example:

```bash
ssh -i my-ec2-key.pem ubuntu@203.0.113.10
```

This example assumes:
- The instance uses an Ubuntu AMI.
- The private key matches the instance's configured key pair.
- The example IP is replaced with the actual public IP.
- Network access to SSH is permitted.

## Default SSH Usernames

The username depends on the AMI used to launch the instance.

| Operating system / AMI | Default username |
|---|---|
| Ubuntu | `ubuntu` |
| Amazon Linux | `ec2-user` |
| Debian | `admin` |
| CentOS | `centos` or `ec2-user` |
| Fedora | `fedora` or `ec2-user` |
| RHEL | `ec2-user` or `root` |
| SUSE | `ec2-user` or `root` |
| Bitnami | `bitnami` |

Always check the AMI documentation if you are unsure.

Using the wrong username can result in:

`Permission denied (publickey)`

## Requirements Before Connecting

Before attempting an SSH connection, verify the following.

### EC2 Instance State

The instance should be in the `Running` state.

Its status checks should also have passed.

A newly launched instance may need a few minutes before it is ready to accept connections.

### Public IP or DNS

For a direct SSH connection over the internet, the instance needs a reachable public address and suitable network routing.

Check the instance's Public IPv4 address or Public IPv4 DNS in the EC2 console.

### Security Group

The security group associated with the instance must allow inbound SSH traffic.

Example inbound rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | My IP |

Port `22` is the default SSH port.

**Security best practice:** Restrict SSH access to your trusted IP address rather than allowing access from `0.0.0.0/0`.

### Network Routing

A public IP alone does not guarantee internet connectivity.

For a typical public-subnet SSH connection:
- The subnet's route table needs a route to an Internet Gateway.
- The instance needs a public IPv4 address or another suitable reachable address.
- Security group and network ACL rules must permit the traffic.
- The local network must allow the outbound connection.

## Connecting from Ubuntu

Assume we have launched an Ubuntu EC2 instance and downloaded its private key.

### Step 1: Locate the Key File

Suppose the key was downloaded into the Downloads directory.

```bash
cd ~/Downloads
```

List the files:

```bash
ls -l
```

Find the private key:

```text
my-ec2-key.pem
```

### Step 2: Set Key Permissions

```bash
chmod 400 my-ec2-key.pem
```

### Step 3: Get the EC2 Public IP

Open the AWS Management Console.

1. Search for EC2.
2. Open Instances.
3. Select your instance.
4. Copy its Public IPv4 address.

### Step 4: Connect Using SSH

For an Ubuntu instance:

```bash
ssh -i my-ec2-key.pem ubuntu@<EC2-PUBLIC-IP>
```

Replace `<EC2-PUBLIC-IP>` with the actual address.

For an Amazon Linux instance, use:

```bash
ssh -i my-ec2-key.pem ec2-user@<EC2-PUBLIC-IP>
```

### Step 5: Verify the Connection

After successful authentication, the terminal prompt changes to the remote machine's shell.

Run:

```bash
whoami
hostname
pwd
```

These commands show:
- `whoami`: Current logged-in Linux user.
- `hostname`: Remote machine's hostname.
- `pwd`: Current working directory.

You are now executing commands on the EC2 instance, not your local Ubuntu machine.

### Step 6: Exit the Remote Session

```bash
exit
```

This closes the SSH session and returns you to your local terminal.

## Understanding Port 22

SSH uses TCP port `22` by default.

When we run:

```bash
ssh -i my-ec2-key.pem ubuntu@<EC2-PUBLIC-IP>
```

The SSH client normally connects to the remote server on TCP port 22.

The security group must allow inbound TCP traffic on this port from our source IP.

If SSH is configured to use a different port, specify it with `-p`:

```bash
ssh -p 2222 -i my-ec2-key.pem ubuntu@<EC2-PUBLIC-IP>
```

Here, the client connects to port `2222` instead of the default port.

## Local Machine vs EC2 Instance

It is important to understand where commands are executed.

| Command or action | Where it runs |
|---|---|
| `chmod 400 my-ec2-key.pem` | Local machine |
| `ssh -i my-ec2-key.pem ...` | Local machine |
| `whoami` after SSH login | EC2 instance |
| `sudo apt update` after SSH login | EC2 instance |
| `exit` | Ends the remote session from the local terminal |

The SSH command starts on the local machine. Once connected, commands entered in that session run on the remote EC2 instance.

## Transferring Files Using SCP

SCP stands for Secure Copy Protocol.

It allows us to securely transfer files between local and remote machines using SSH.

### Copy a Local File to EC2

```bash
scp -i my-ec2-key.pem app.js ubuntu@<EC2-PUBLIC-IP>:/home/ubuntu/
```

This copies `app.js` from the local machine to the EC2 user's home directory.

### Copy a File from EC2 to Local Machine

```bash
scp -i my-ec2-key.pem ubuntu@<EC2-PUBLIC-IP>:/home/ubuntu/app.log .
```

The dot (`.`) represents the current local directory.

### Copy a Directory

```bash
scp -r -i my-ec2-key.pem my-app ubuntu@<EC2-PUBLIC-IP>:/home/ubuntu/
```

The `-r` option copies a directory recursively.

## Common SSH Errors and Troubleshooting

### Error: Permission denied (publickey)

Possible causes:
- Wrong private key.
- Wrong SSH username.
- Key pair does not match the instance.
- Incorrect permissions on the private key.
- Incorrect permissions or configuration on the remote user's SSH files.

Check:

```bash
chmod 400 my-ec2-key.pem
```

Verify the AMI's default username and the key pair name shown in the EC2 console.

### Error: Connection timed out

Possible causes:
- Instance is not ready.
- Security group does not allow inbound TCP port 22.
- Wrong public IP address.
- Instance is in a private subnet without an appropriate access path.
- Route table or Internet Gateway is incorrectly configured.
- Network ACL or local network is blocking traffic.

Check the instance state, status checks, public IP, security group and routing.

### Error: WARNING: UNPROTECTED PRIVATE KEY FILE

This means the private key has permissions that are too open.

Fix:

```bash
chmod 400 my-ec2-key.pem
```

### Error: Could not resolve hostname

Possible causes:
- Incorrect hostname or DNS name.
- Typographical error.
- DNS resolution problem.

Verify the public DNS name or use the correct public IP.

### Error: Connection refused

Possible causes:
- SSH server is not running.
- SSH service is not listening on the expected port.
- A firewall or network device is actively rejecting the connection.

This differs from a timeout: a refusal generally means the connection attempt reached a host or network endpoint that rejected it.

### Enable SSH Debugging

If the reason is unclear, use:

```bash
ssh -vvv -i my-ec2-key.pem ubuntu@<EC2-PUBLIC-IP>
```

The `-vvv` option provides detailed connection debugging output.

Do not share logs publicly without checking them for sensitive information.

## Alternative: AWS Systems Manager Session Manager

SSH is not the only way to connect to an EC2 instance.

AWS Systems Manager Session Manager provides browser-based or CLI-based access to managed instances.

It can provide shell access without opening inbound SSH port 22 or managing SSH key pairs.

### How It Works

1. The EC2 instance must be configured as a Systems Manager managed node.
2. The instance needs the required Systems Manager agent and connectivity.
3. An IAM role with suitable Systems Manager permissions must be attached to the instance.
4. The connecting IAM identity must have permission to start a session.
5. Start the session through the AWS console or AWS CLI.

### SSH vs Session Manager

| SSH | Session Manager |
|---|---|
| Uses SSH protocol | Uses AWS Systems Manager |
| Normally requires a key pair | Does not require an SSH key pair |
| Usually requires inbound port 22 | Does not require an inbound SSH rule |
| Access is controlled through Linux authentication and network rules | Access is controlled through IAM and Systems Manager configuration |
| Can use a local terminal | Supports browser and CLI sessions |

Session Manager is useful for centralized access control and reducing exposure of inbound management ports.

## Important Security Practices

- Never commit private keys to GitHub.
- Use restrictive permissions on private keys.
- Restrict SSH inbound access to trusted IP addresses.
- Use the correct AMI username.
- Avoid logging in as root directly.
- Use IAM roles for AWS service access from EC2.
- Consider Session Manager where appropriate.
- Monitor and audit administrative access.
- Do not expose SSH to the entire internet without a justified reason.

## Interview Questions

**What is SSH?**

SSH is a secure network protocol used to remotely access and manage computers over an encrypted connection.

**What is the difference between an SSH client and an SSH server?**

The client initiates the connection, while the server accepts and handles incoming SSH connections.

**What is a PEM file in EC2?**

It is a file format commonly used to store the private key downloaded when creating an EC2 key pair.

**What is the difference between a public key and a private key?**

The public key is installed on the server, while the private key is securely held by the user and used to prove possession of the matching key.

**Why do we use chmod 400 on a PEM file?**

It restricts the file so only its owner can read it, satisfying SSH's private-key permission requirements.

**What is the default SSH port?**

TCP port 22.

**Which security group rule is required for direct SSH access?**

An inbound TCP rule on port 22 from the connecting source IP address.

**What is the default SSH username for Ubuntu EC2 instances?**

`ubuntu`.

**What is the default SSH username for Amazon Linux?**

`ec2-user`.

**What does the -i option do in an SSH command?**

It specifies the identity file, such as the private key used for authentication.

**What is SCP?**

Secure Copy Protocol is used to transfer files securely between local and remote systems over SSH.

**What is the difference between Connection timed out and Permission denied (publickey)?**

A timeout usually indicates a network reachability or filtering problem. Permission denied (publickey) indicates that the SSH server could not authenticate the supplied key for the requested user.

**Can we connect to EC2 without a public IP?**

Yes. We can use private network connectivity, a bastion host, an EC2 Instance Connect Endpoint or Systems Manager Session Manager, depending on the configuration.

**What is AWS Systems Manager Session Manager?**

It is an AWS-managed capability that provides interactive access to managed instances through the console or CLI without requiring inbound SSH access.

**Why should we avoid opening port 22 to 0.0.0.0/0?**

It exposes the SSH service to connection attempts from anywhere on the internet, increasing the attack surface.

## References

- [AWS: Connect to a Linux instance using SSH](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html)
- [AWS: General connection prerequisites](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connection-prereqs-general.html)
- [AWS: Troubleshoot Linux instance connections](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html)
- [AWS: EC2 connection methods](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect.html)
- [AWS: Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [OpenSSH Manual](https://man.openbsd.org/ssh)
- [AWS DevOps Zero to Hero – GitHub](https://github.com/iam-veeramalla/aws-devops-zero-to-hero)
