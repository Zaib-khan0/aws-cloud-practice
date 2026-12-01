# Amazon EC2 (Elastic Compute Cloud)

## 1. Introduction

Amazon EC2 is an AWS service that provides resizable virtual servers in the cloud.

These virtual servers are called EC2 instances.

EC2 allows users to run applications, host websites, and manage computing workloads without purchasing physical servers.

## 2. What Is an EC2 Instance?

An EC2 instance is a virtual machine running in the AWS cloud.

We can choose its operating system, computing capacity, storage, and network configuration.

Examples:
- Hosting a website
- Running applications
- Setting up a Linux server
- Running development and testing environments

## 3. AMI (Amazon Machine Image)

An AMI is a template used to launch an EC2 instance.

It provides the information required to configure the instance, including the operating system and software configuration.

Examples:
- Amazon Linux
- Ubuntu Server
- Windows Server

## 4. Instance Types

Instance types determine the hardware resources available to an EC2 instance.

These include:
- CPU
- Memory (RAM)
- Network performance
- Storage performance

Common instance families:

| Family | Purpose |
|---|---|
| T | General-purpose burstable workloads |
| M | General-purpose workloads |
| C | Compute-intensive workloads |
| R | Memory-intensive workloads |
| G | Graphics-intensive workloads |

## 5. Key Pairs

A key pair is used to securely connect to an EC2 instance.

It consists of:
- Public key: Stored by AWS and used for authentication.
- Private key: Downloaded by the user and kept securely.

For Linux instances, SSH commonly uses the private key to authenticate.

Example:

```bash
ssh -i my-key.pem ec2-user@PUBLIC_IP
```

The username depends on the AMI. For example, Ubuntu commonly uses `ubuntu`.

Never share your private key.

## 6. EBS (Elastic Block Store)

EBS provides persistent block storage for EC2 instances.

It works like a virtual hard disk.

Common uses:
- Operating system storage
- Application data
- Database storage
- File storage

An EBS volume can persist independently of an EC2 instance, depending on its configuration.

## 7. Security Groups

A security group acts as a virtual firewall for an EC2 instance.

It controls inbound and outbound network traffic.

Common ports:

| Port | Protocol | Purpose |
|---|---|---|
| 22 | SSH | Remote Linux access |
| 80 | HTTP | Web traffic |
| 443 | HTTPS | Secure web traffic |
| 3389 | RDP | Windows remote access |

Important points:
- Security groups allow traffic through rules.
- They are stateful.
- Inbound traffic is denied by default unless allowed by a rule.
- Outbound traffic is allowed by default unless restricted by rules.

For SSH, avoid opening port 22 to everyone. Prefer your own IP address.

## 8. User Data

User data allows us to run scripts when an EC2 instance launches.

It is commonly used for initial configuration and software installation.

Example:

```bash
#!/bin/bash
dnf update -y
dnf install nginx -y
systemctl enable nginx
systemctl start nginx
```

This example is intended for compatible Amazon Linux versions.

## 9. EC2 Instance Launch Process

Basic steps to launch an EC2 instance:

1. Open the AWS Management Console.
2. Navigate to EC2.
3. Select Launch Instance.
4. Enter an instance name.
5. Select an AMI.
6. Choose an instance type.
7. Create or select a key pair.
8. Configure network settings and security groups.
9. Configure EBS storage.
10. Add user data if required.
11. Review settings and launch the instance.

## 10. Practical Learning

Things to practise:
1. Explore the EC2 dashboard.
2. Identify available AMIs.
3. Explore different instance types.
4. Understand key pair creation.
5. Explore EBS volume configuration.
6. Create a security group with required ports.
7. Launch an instance.
8. Connect to a Linux instance using SSH.
9. Check instance status.
10. Stop and terminate test instances when finished.

## 11. Cost Management and Security

- Check instance pricing before launching.
- Use eligible free-tier or low-cost resources where available.
- Avoid leaving unnecessary instances running.
- Monitor EBS volumes and other billable resources.
- Configure billing alerts.
- Never expose private keys.
- Restrict SSH access to trusted IP addresses.
- Terminate resources that are no longer required.

**Important:** Stopping an instance does not automatically delete its EBS volumes. Storage charges may continue.

## Conclusion

Amazon EC2 provides scalable computing capacity in the AWS cloud. Understanding AMIs, instance types, key pairs, EBS, security groups, and user data is essential for managing cloud infrastructure.
