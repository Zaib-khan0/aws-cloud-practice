# AWS Elastic Load Balancer (ALB) and Auto Scaling Group (ASG)

## Overview

Hands-on AWS practical covering application traffic distribution, EC2 auto scaling, health checks, and high availability.

## 1. Architecture

```mermaid
flowchart TD
    A[Internet Users] --> B[Application Load Balancer]
    B --> C[Target Group]
    C --> D[EC2 Instance 1]
    C --> E[EC2 Instance 2]
    C --> F[EC2 Instance 3]

    G[Auto Scaling Group] --> H[Launch Template]
    H --> D
    H --> E
    H --> F

    I[CloudWatch Metrics] --> G
```

## 2. Application Load Balancer (ALB)

### Concepts

- Distributes incoming HTTP/HTTPS traffic across multiple targets.
- Uses listeners to accept incoming connections.
- Uses Target Groups to manage backend targets.
- Performs health checks on registered targets.
- Routes new requests to healthy targets.
- Provides a DNS name to access the application.
- Supports sticky sessions and deregistration delay.

### Practical Steps

1. Created EC2 instances.
2. Installed Apache web server.
3. Configured different web pages on instances.
4. Created a Target Group.
5. Registered EC2 instances.
6. Configured health check settings.
7. Created an Application Load Balancer.
8. Configured listener and target group.
9. Accessed the application using ALB DNS.
10. Verified traffic distribution and target health.

## 3. Auto Scaling Group (ASG)

### Concepts

- Automatically manages EC2 instance capacity.
- Uses Launch Templates to launch instances.
- Maintains minimum, desired and maximum capacity.
- Supports dynamic scaling policies.
- Replaces unhealthy instances when configured to detect their health status.
- Supports multiple Availability Zones.

### Practical Steps

1. Created a Launch Template using an existing EC2 instance configuration.
2. Configured AMI and instance type.
3. Created an Auto Scaling Group.
4. Selected the Launch Template.
5. Configured VPC and Availability Zones.
6. Configured minimum, desired and maximum capacity.
7. Integrated ASG with the ALB Target Group.
8. Configured CPU utilization-based scaling.
9. Set CPU scaling threshold to 90%.
10. Set maximum capacity to 5 instances.
11. Verified scaling configuration.

## 4. How ALB and ASG Work Together

1. Users send requests to the ALB DNS name.
2. ALB distributes requests across healthy EC2 instances.
3. CloudWatch provides CPU utilization metrics.
4. When the configured scaling conditions are met, ASG launches additional instances.
5. New instances register with the Target Group.
6. ALB performs health checks before routing traffic.
7. ASG can replace unhealthy instances based on its health-check configuration.

## 5. ALB vs ASG

| ALB | ASG |
|---|---|
| Distributes traffic | Manages EC2 capacity |
| Checks target health | Monitors instance health |
| Routes requests | Launches and terminates instances |
| Uses listeners and Target Groups | Uses Launch Templates and scaling policies |

## 6. Interview Questions

**Q1. What is an Application Load Balancer?**

An ALB distributes incoming application traffic across multiple targets to improve availability and scalability.

**Q2. What happens when an EC2 instance becomes unhealthy?**

ALB stops routing new requests to that target. ASG can replace it if configured with ELB health checks.

**Q3. What is a Target Group?**

A Target Group contains registered backend targets to which a load balancer forwards requests.

**Q4. What is a Launch Template?**

A Launch Template defines the configuration used to launch EC2 instances.

**Q5. Explain minimum, desired and maximum capacity.**

- Minimum: Lowest capacity ASG should maintain.
- Desired: Target number of instances.
- Maximum: Highest capacity ASG can launch.

**Q6. What happens when CPU utilization exceeds 90%?**

If the configured scaling policy conditions are satisfied, ASG can launch additional instances, subject to maximum capacity.

**Q7. What happens if an Availability Zone fails?**

ASG can launch replacement instances in other enabled healthy Availability Zones, subject to available capacity.

**Q8. Does ALB have a fixed IP address?**

ALB is accessed through its DNS name. Its underlying IP addresses can change.

## 7. Key Learnings

- Configured an Application Load Balancer.
- Created and registered Target Groups.
- Configured health checks.
- Created a Launch Template.
- Configured an Auto Scaling Group.
- Integrated ALB with ASG.
- Practiced CPU-based scaling configuration.
- Learned automatic instance replacement and high availability.

## Technologies Used

- Amazon EC2
- Application Load Balancer
- Target Groups
- Auto Scaling Groups
- Launch Templates
- Amazon CloudWatch
- Apache Web Server

---

**Project Type:** AWS Hands-on Practical Learning
