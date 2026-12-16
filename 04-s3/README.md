# AWS Cloud Practice

This repository documents my AWS Cloud and DevOps learning journey through hands-on labs, practical exercises, architecture diagrams, technical notes, and troubleshooting.

I focus on understanding AWS services through practical implementation and documenting how different cloud components work together.

## Topics Covered

### 1. Compute and Identity

- [x] Amazon EC2 – Launching and managing instances
- [x] IAM – Identity and Access Management fundamentals
- [x] EC2 – Apache web server setup and static web hosting

### 2. Storage

- [x] Amazon EBS – Volume creation and attachment
- [x] EBS – Mounting and unmounting volumes
- [x] EBS – Snapshots and recovery
- [x] EBS – Availability Zone limitations
- [x] Amazon S3 – Bucket and object management
- [x] S3 – Static website hosting
- [x] S3 – Bucket versioning
- [x] S3 – Object recovery using versioning
- [x] S3 – Lifecycle management
- [x] S3 – Noncurrent version expiration
- [x] S3 – Copying objects

### 3. Networking and Security

- [x] VPC – Fundamentals and CIDR
- [x] Public and Private Subnets
- [x] Route Tables
- [x] Internet Gateway (IGW)
- [x] NAT Gateway – Concepts
- [x] Security Groups and Network ACLs
- [x] VPC Peering – Configuration and routing

### 4. Load Balancing and Auto Scaling

- [x] Application Load Balancer (ALB)
- [x] Target Groups and Health Checks
- [x] Launch Templates
- [x] Auto Scaling Groups (ASG)
- [x] CPU Utilization-Based Scaling
- [x] ALB and ASG Integration
- [x] Automatic Instance Replacement

### 5. Monitoring

- [ ] CloudWatch – Monitoring, metrics, alarms and dashboards (learning in progress)

## Repository Structure

```text
aws-cloud-practice/
│
├── 01-iam/
├── 02-ec2/
├── 03-vpc/
├── 04-s3/
│   ├── README.md
│   ├── static-website-hosting/
│   ├── versioning-and-recovery/
│   ├── lifecycle-management/
│   └── copy-objects/
│
├── 05-security-groups/
├── 06-cloudwatch/
├── 07-elb-asg/
│   └── README.md
│
├── ebs/
├── ebs-practice/
├── vpc/
│   ├── README.md
│   ├── AWS_VPC_Complete_Self_Study_Notes.pdf
│   └── practicals/
│       └── vpc-peering.md
│
└── README.md
```

## Practical Documentation

### Amazon S3
- [S3 Hands-on Practical Exercises](04-s3/README.md)

### Elastic Load Balancing and Auto Scaling
- [ALB and ASG Hands-on Practical](07-elb-asg/README.md)

### VPC and Networking
- [VPC Learning Notes](vpc/README.md)
- [Complete AWS VPC Notes (PDF)](vpc/AWS_VPC_Complete_Self_Study_Notes.pdf)
- [VPC Peering Hands-on Practical](vpc/practicals/vpc-peering.md)

### Elastic Block Store
- [EBS Troubleshooting](ebs/ebs-troubleshooting.md)

## Learning Approach

- AWS Management Console hands-on practice
- Cloud infrastructure deployment
- Linux and storage management
- Networking and security fundamentals
- Load balancing and auto scaling
- Monitoring and troubleshooting
- Architecture diagrams and technical documentation
- AWS and Cloud DevOps interview preparation

## Learning Environment

- **Cloud Provider:** Amazon Web Services (AWS)
- **Region:** Asia Pacific (Sydney) – ap-southeast-2
- **Tools:** AWS Management Console, Linux, Git and GitHub

---

**Note:** This repository is continuously updated with new AWS services, practical exercises, technical documentation, and cloud infrastructure projects as I progress in my Cloud DevOps learning journey.
