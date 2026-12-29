# Amazon EC2 (Elastic Compute Cloud)

## 1. Introduction

Amazon EC2 (Elastic Compute Cloud) is an AWS service that provides resizable virtual servers in the cloud.

These virtual servers are called EC2 instances.

EC2 allows users to run applications, host websites and manage computing workloads without purchasing physical servers.

## 2. What Is an EC2 Instance?

An EC2 instance is a virtual machine running in the AWS cloud.

We can choose its operating system, computing capacity, storage and network configuration.

Common use cases:

- Hosting websites.
- Running applications.
- Setting up Linux servers.
- Running development and testing environments.
- Hosting databases and backend services.

## 3. AMI (Amazon Machine Image)

An AMI is a template used to launch an EC2 instance.

It provides the information required to configure an instance, including the operating system and software configuration.

Examples:

- Amazon Linux.
- Ubuntu Server.
- Windows Server.

An AMI can also contain preinstalled application software and configuration.

## 4. Instance Types

Instance types determine the hardware resources available to an EC2 instance.

These include:

- CPU.
- Memory (RAM).
- Network performance.
- Storage performance.

### Common Instance Families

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

- **Public key:** Stored by AWS and used for authentication.
- **Private key:** Downloaded by the user and kept securely.

For Linux instances, SSH commonly uses the private key to authenticate.

Example:

```bash
ssh -i my-key.pem ec2-user@PUBLIC_IP
```

The username depends on the AMI. For example, Ubuntu commonly uses `ubuntu`.

Important points:

- Never share your private key.
- Set appropriate file permissions on private keys.
- Losing the private key can prevent access through that key-based authentication method.

## 6. EBS (Elastic Block Store)

Amazon EBS provides persistent block storage for EC2 instances.

It works like a virtual hard disk.

Common uses:

- Operating system storage.
- Application data.
- Database storage.
- File storage.

Important concepts:

- EBS volumes are created in a specific Availability Zone.
- EBS volumes can be attached to compatible EC2 instances in the same Availability Zone.
- EBS volumes can persist independently of EC2 instances, depending on their configuration.
- Snapshots provide point-in-time backups of EBS volumes.
- EBS volumes can be detached and attached to other compatible instances.

## 7. Security Groups

A security group acts as a virtual firewall for an EC2 instance.

It controls inbound and outbound network traffic.

### Common Ports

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
- Security groups can reference other security groups as traffic sources.

For SSH, avoid opening port 22 to everyone. Prefer your own trusted IP address.

## 8. User Data

User data allows us to run scripts when an EC2 instance launches.

It is commonly used for initial configuration and software installation.

Example:

```bash
#!/bin/bash
dnf update -y
dnf install httpd -y
systemctl enable httpd
systemctl start httpd
echo "Welcome to my EC2 server" > /var/www/html/index.html
```

This example is intended for compatible Amazon Linux versions.

User data scripts generally run during the first boot by default.

## 9. EC2 Instance States

An EC2 instance moves through different states during its lifecycle.

| State | Description |
|---|---|
| Pending | Instance is launching |
| Running | Instance is active |
| Stopping | Instance is shutting down |
| Stopped | Instance is powered off |
| Shutting-down | Instance is preparing for termination |
| Terminated | Instance has been permanently deleted |

Important points:

- Stopped instances can generally be started again.
- Terminated instances cannot be restarted.
- EBS volumes may remain after stopping or terminating an instance, depending on configuration.
- Stopping an instance usually stops its compute charges, but retained EBS storage can still incur charges.

## 10. Public IP vs Private IP

### Public IP

- Used for communication over the internet.
- Can change when an instance is stopped and started, depending on its configuration.
- Commonly used for connecting to publicly accessible instances.

### Private IP

- Used for communication within private networks.
- Assigned within a VPC subnet.
- Used for communication between resources inside a VPC and connected networks.

### Elastic IP

An Elastic IP is a static public IPv4 address allocated to your AWS account.

It can be associated with an EC2 instance or another supported resource.

Common use case:

Maintaining a consistent public IP address for an application or server.

Note: Elastic IP addresses can incur charges, including when not associated with a running resource.

## 11. EC2 Status Checks

AWS performs status checks to monitor EC2 instance health.

### System Status Check

Monitors the AWS infrastructure supporting the instance.

Examples of issues:

- Hardware problems.
- Underlying host infrastructure problems.
- Network connectivity issues.

### Instance Status Check

Monitors the operating system and instance-level networking.

Examples of issues:

- Operating system problems.
- Failed network configuration.
- Instance-level connectivity issues.

These checks help identify whether problems are related to AWS infrastructure or the instance itself.

## 12. EC2 Instance Launch Process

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
12. Verify instance status checks.
13. Connect to the instance.

## 13. Practical Learning

Things to practise:

1. Explore the EC2 dashboard.
2. Identify available AMIs.
3. Explore different instance types.
4. Understand key pair creation.
5. Explore EBS volume configuration.
6. Create a security group with required ports.
7. Launch an EC2 instance.
8. Connect to a Linux instance using SSH.
9. Check instance status.
10. Install and configure Apache.
11. Host a basic HTML website.
12. Attach and detach an EBS volume.
13. Create an EBS snapshot.
14. Stop and start an instance.
15. Terminate test instances when finished.

## 14. EC2 Pricing Models

AWS provides different pricing options for EC2 instances.

| Pricing Model | Description |
|---|---|
| On-Demand | Pay for compute capacity without long-term commitments |
| Reserved Instances | Commit to a specific usage term for discounted pricing |
| Savings Plans | Commit to a specified amount of usage for discounted rates |
| Spot Instances | Use spare AWS capacity at discounted prices, with possible interruption |

The appropriate pricing model depends on workload requirements and availability needs.

## 15. Cost Management and Security

- Check instance pricing before launching.
- Use eligible free-tier or low-cost resources where available.
- Avoid leaving unnecessary instances running.
- Monitor EBS volumes and other billable resources.
- Configure billing alerts.
- Never expose private keys.
- Restrict SSH access to trusted IP addresses.
- Avoid unnecessary public IP exposure.
- Use IAM roles instead of storing AWS access keys on instances.
- Terminate resources that are no longer required.

**Important:** Stopping an instance does not automatically delete its EBS volumes. Storage charges may continue.

## 16. Interview Questions

**Q1. What is Amazon EC2?**

Amazon EC2 is an AWS service that provides resizable virtual computing capacity in the cloud.

**Q2. What is an AMI?**

An Amazon Machine Image is a template containing the information required to launch an EC2 instance, including its operating system and software configuration.

**Q3. What is the difference between an AMI and an instance?**

An AMI is a template used to launch an instance. An instance is the running virtual machine created from that template.

**Q4. What is the difference between stopping and terminating an EC2 instance?**

Stopping powers off an instance while retaining it for future use. Terminating permanently deletes the instance.

**Q5. What is EBS?**

Elastic Block Store provides persistent block storage volumes that can be attached to EC2 instances.

**Q6. What is a Security Group?**

A security group is a stateful virtual firewall that controls inbound and outbound traffic for supported AWS resources.

**Q7. What is the difference between a Public IP and a Private IP?**

A public IP enables internet communication, while a private IP is used for communication within private networks and connected networks.

**Q8. What is an Elastic IP?**

An Elastic IP is a static public IPv4 address that can be associated with supported AWS resources.

**Q9. What is User Data in EC2?**

User Data allows administrators to automate initial instance configuration by executing scripts during instance launch.

**Q10. What happens to EBS when an EC2 instance is terminated?**

It depends on the Delete on Termination setting. EBS volumes configured to persist can remain after instance termination.

**Q11. What is the difference between System Status Checks and Instance Status Checks?**

System status checks monitor the underlying AWS infrastructure, while instance status checks monitor the instance operating system and networking.

**Q12. What is the difference between Security Groups and Network ACLs?**

Security Groups are stateful and operate at the resource level, while Network ACLs are stateless and operate at the subnet level.

**Q13. Can an EBS volume be attached to an EC2 instance in another Availability Zone?**

No. An EBS volume must be attached to an instance in the same Availability Zone. A snapshot can be used to create a volume in another Availability Zone.

**Q14. What happens to the public IP when an EC2 instance is stopped and started?**

An automatically assigned public IPv4 address is generally released when the instance is stopped and a new address is assigned when it starts again. An Elastic IP can maintain a static address.

## 17. Key Learnings

- Understanding Amazon EC2 and virtual machines.
- Working with AMIs and instance types.
- Creating and managing key pairs.
- Understanding EBS volumes and snapshots.
- Configuring Security Groups.
- Automating instance configuration using User Data.
- Connecting to Linux instances using SSH.
- Understanding instance states and lifecycle.
- Working with Public IP, Private IP and Elastic IP.
- Understanding EC2 status checks.
- Hosting websites using Apache.
- Understanding EC2 pricing and cost management.

## Technologies and AWS Services Used

- Amazon EC2
- Amazon Machine Images (AMI)
- Amazon EBS
- Security Groups
- Key Pairs
- Amazon CloudWatch
- Apache HTTP Server
- Linux
- SSH

## Conclusion

Amazon EC2 provides scalable computing capacity in the AWS cloud.

Understanding AMIs, instance types, key pairs, EBS, security groups, user data, networking and instance lifecycle is essential for managing cloud infrastructure.

These concepts form the foundation for more advanced AWS services such as Elastic Load Balancing, Auto Scaling and cloud application deployment.

## Project Status

**Completed – Amazon EC2 theory and hands-on practical learning.**
