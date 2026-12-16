# AWS Elastic Load Balancing (ALB) and Auto Scaling Group (ASG)

## Overview

This project documents hands-on practice with AWS Elastic Load Balancing and EC2 Auto Scaling.

### Services Covered

- **Application Load Balancer (ALB):** Distributes incoming application traffic across multiple EC2 instances.
- **Auto Scaling Group (ASG):** Automatically maintains the required number of EC2 instances based on configured capacity and scaling policies.
- **Launch Template:** Defines the configuration used to launch EC2 instances.

## 1. Architecture

```mermaid
flowchart TD
    A[Internet / Users] --> B[Application Load Balancer]
    B --> C[Target Group]
    C --> D[EC2 Instance 1]
    C --> E[EC2 Instance 2]
    C --> F[EC2 Instance 3]

    G[Auto Scaling Group] --> H[Launch Template]
    H --> D
    H --> E
    H --> F

    I[CloudWatch Metrics] --> G
    G --> J[Maintain Desired Capacity]
```

## 2. Application Load Balancer (ALB)

### Concepts Learned

- ALB distributes incoming HTTP/HTTPS traffic across registered targets.
- Target Groups manage the backend targets.
- Health checks monitor the availability of registered targets.
- Unhealthy targets stop receiving new traffic.
- ALB DNS name is used to access the load-balanced application.
- Cross-zone load balancing helps distribute traffic across enabled Availability Zones.
- Sticky sessions can maintain session affinity.
- Connection draining (deregistration delay) allows existing connections to complete during target deregistration.

### Practical Implementation

1. Created EC2 instances.
2. Installed and configured Apache web server.
3. Configured different web pages on EC2 instances to identify which server handled a request.
4. Created a Target Group.
5. Registered EC2 instances as targets.
6. Configured health check settings.
7. Created an Application Load Balancer.
8. Configured listener rules.
9. Accessed the application using the ALB DNS name.
10. Verified traffic distribution between healthy targets.
11. Tested target health status.

## 3. Auto Scaling Group (ASG)

### Concepts Learned

- ASG automatically manages EC2 instance capacity.
- Launch Templates define instance launch configurations.
- Minimum capacity defines the lowest number of instances.
- Desired capacity defines the target number of instances.
- Maximum capacity defines the upper limit.
- Scaling policies adjust capacity based on demand.
- Health checks help ASG identify unhealthy instances.
- ASG can launch replacement instances when instances become unhealthy.
- ASG can distribute instances across multiple Availability Zones.

### Practical Implementation

1. Created a Launch Template using an existing EC2 instance configuration.
2. Configured AMI, instance type, security group and other launch settings.
3. Created an Auto Scaling Group.
4. Selected the Launch Template.
5. Configured VPC and multiple Availability Zones.
6. Configured minimum, desired and maximum capacity.
7. Integrated the ASG with the ALB Target Group.
8. Configured a CPU utilization-based scaling policy.
9. Configured the scaling threshold at 90% CPU utilization.
10. Set maximum capacity to 5 instances.
11. Verified automatic scaling behaviour.

## 4. How ALB and ASG Work Together

1. Users send requests to the ALB DNS name.
2. ALB forwards requests to healthy EC2 instances in its Target Group.
3. CloudWatch provides monitoring metrics for scaling policies.
4. When CPU utilization crosses the configured scaling threshold, ASG can launch additional instances.
5. New instances register with the Target Group and undergo health checks.
6. When instances become unhealthy, ALB stops routing new traffic to them.
7. ASG can replace unhealthy instances when its health-check configuration detects the failure.

## 5. Important Differences

| ALB | ASG |
|---|---|
| Distributes incoming traffic | Manages EC2 capacity |
| Performs target health checks | Performs instance health checks |
| Routes traffic to healthy targets | Launches and terminates instances |
| Uses listeners and target groups | Uses launch templates and scaling policies |

## 6. Important Interview Questions

**Q1. What is an Application Load Balancer?**

An ALB distributes incoming application traffic across multiple targets, such as EC2 instances, to improve availability and scalability.

**Q2. What happens when an EC2 instance becomes unhealthy?**

ALB stops routing new requests to that unhealthy target. If ASG health checks are configured to use ELB health status, ASG can identify and replace the unhealthy instance.

**Q3. What is a Target Group?**

A Target Group is a collection of registered backend targets to which a load balancer forwards requests.

**Q4. What is a Launch Template?**

A Launch Template contains the configuration required to launch EC2 instances, including AMI, instance type, security groups and storage settings.

**Q5. What is the difference between minimum, desired and maximum capacity?**

- Minimum: Lowest number of instances ASG should maintain.
- Desired: Target number of instances.
- Maximum: Highest number of instances ASG can launch.

**Q6. What happens when CPU utilization exceeds 90%?**

When the configured scaling policy's conditions are met, ASG can launch additional instances, subject to its maximum capacity.

**Q7. What happens if an Availability Zone fails?**

ASG can launch replacement capacity in another healthy enabled Availability Zone, subject to subnet and capacity availability.

**Q8. Does ALB have a fixed IP address?**

ALB is accessed through its DNS name. Its underlying IP addresses can change, so applications should use the DNS name.

## 7. Key Takeaways

- Understood how ALB distributes application traffic.
- Learned how Target Groups and health checks work.
- Practiced creating a Launch Template.
- Implemented an Auto Scaling Group.
- Integrated ALB with ASG.
- Practiced CPU-based scaling.
- Understood automatic instance replacement and high availability.

## Technologies Used

- Amazon EC2
- Application Load Balancer
- Target Groups
- Auto Scaling Groups
- Launch Templates
- Amazon CloudWatch
- AWS VPC
- Apache Web Server

---

**Note:** This repository documents practical learning and experimentation with AWS services.
