# AWS Elastic Load Balancing (ALB) and Auto Scaling Group (ASG)

## Overview

This project covers hands-on practical implementation of AWS Application Load Balancer (ALB) and Auto Scaling Groups (ASG).

The practical focuses on distributing incoming application traffic across multiple EC2 instances, monitoring instance health, automatically managing compute capacity and improving application availability.

The implementation uses Amazon EC2, Application Load Balancer, Target Groups, Launch Templates, Auto Scaling Groups and Amazon CloudWatch.

## 1. Architecture

```mermaid
flowchart TD
    A[Internet Users] --> B[Application Load Balancer]

    B --> C[Listener]
    C --> D[Target Group]

    D --> E[EC2 Instance 1]
    D --> F[EC2 Instance 2]
    D --> G[EC2 Instance 3]

    H[Auto Scaling Group] --> I[Launch Template]
    I --> E
    I --> F
    I --> G

    J[Amazon CloudWatch] --> H
    D -. Health Checks .-> H
```

### Architecture Components

- **Application Load Balancer:** Distributes incoming application traffic across registered targets.
- **Listener:** Checks incoming connection requests and forwards traffic according to configured rules.
- **Target Group:** Contains registered EC2 instances and performs health checks.
- **EC2 Instances:** Host the application using Apache Web Server.
- **Launch Template:** Defines the configuration used to launch EC2 instances.
- **Auto Scaling Group:** Maintains and adjusts EC2 instance capacity.
- **Amazon CloudWatch:** Provides monitoring metrics used by scaling policies.

## 2. Application Load Balancer (ALB)

### Concepts Learned

- Distributes incoming HTTP/HTTPS traffic across multiple targets.
- Operates at Layer 7 of the OSI model.
- Uses listeners to accept incoming connections.
- Uses listener rules to control traffic forwarding.
- Uses Target Groups to manage backend targets.
- Performs health checks on registered targets.
- Routes new requests to healthy targets.
- Provides a DNS name to access the application.
- Supports sticky sessions.
- Supports deregistration delay (connection draining).
- Supports path-based and host-based routing.

### Practical Implementation

1. Created multiple EC2 instances.
2. Installed Apache Web Server.
3. Configured different web pages on individual instances.
4. Created a Target Group.
5. Selected the appropriate target type.
6. Registered EC2 instances with the Target Group.
7. Configured health check protocol, port and path.
8. Created an Application Load Balancer.
9. Selected Availability Zones and subnets.
10. Configured listener and Target Group forwarding.
11. Accessed the application using the ALB DNS name.
12. Verified target health and traffic distribution.

### Important ALB Concepts

**Listeners:** Accept incoming connections on configured ports such as 80 (HTTP) and 443 (HTTPS).

**Target Groups:** Define the backend targets that receive forwarded requests.

**Health Checks:** Monitor whether registered targets are healthy and able to receive traffic.

**Sticky Sessions:** Help maintain session affinity by routing a user's requests to the same target when configured.

**Deregistration Delay:** Allows existing connections to complete before a target is fully deregistered.

## 3. Auto Scaling Group (ASG)

### Concepts Learned

- Automatically manages EC2 instance capacity.
- Uses Launch Templates to launch instances.
- Maintains minimum, desired and maximum capacity.
- Supports dynamic scaling policies.
- Supports scheduled scaling.
- Can replace unhealthy instances based on configured health checks.
- Supports deployment across multiple Availability Zones.
- Integrates with Elastic Load Balancing.
- Uses CloudWatch metrics for metric-based scaling.

### Practical Implementation

1. Created a Launch Template using an existing EC2 instance configuration.
2. Configured the Amazon Machine Image (AMI).
3. Selected the EC2 instance type.
4. Configured required launch settings.
5. Created an Auto Scaling Group.
6. Selected the Launch Template.
7. Configured VPC and Availability Zones.
8. Configured minimum, desired and maximum capacity.
9. Integrated the ASG with the ALB Target Group.
10. Configured CPU utilization-based scaling.
11. Practiced a CPU utilization threshold of 90%.
12. Configured maximum capacity of 5 instances.
13. Verified the Auto Scaling Group configuration.

### Capacity Configuration

| Setting | Description |
|---|---|
| Minimum Capacity | Lowest number of instances ASG should maintain |
| Desired Capacity | Target number of instances ASG should maintain |
| Maximum Capacity | Highest number of instances ASG can launch |

### Scaling Example

Consider the following configuration:

| Parameter | Value |
|---|---:|
| Minimum Capacity | 1 |
| Desired Capacity | 2 |
| Maximum Capacity | 5 |
| CPU Scaling Threshold | 90% |

When the configured scaling policy conditions are satisfied, ASG can launch additional EC2 instances, subject to the maximum capacity.

When scaling conditions indicate reduced demand, ASG can also scale in according to the configured policy.

## 4. How ALB and ASG Work Together

1. Users send application requests to the ALB DNS name.
2. The ALB receives incoming traffic through its listener.
3. The ALB forwards requests to healthy EC2 instances registered in its Target Group.
4. Amazon CloudWatch collects EC2 performance metrics such as CPU utilization.
5. When configured scaling conditions are satisfied, ASG adjusts the number of EC2 instances.
6. Newly launched instances are registered with the associated Target Group.
7. ALB performs health checks on registered targets.
8. Traffic is forwarded to healthy targets.
9. ASG can replace unhealthy instances when its configured health checks detect failures.

## 5. ALB vs ASG

| Application Load Balancer | Auto Scaling Group |
|---|---|
| Distributes incoming traffic | Manages EC2 capacity |
| Operates at Layer 7 | Manages compute resources |
| Uses listeners | Uses Launch Templates |
| Uses Target Groups | Uses scaling policies |
| Performs target health checks | Monitors instance health |
| Routes requests to healthy targets | Launches and terminates instances |
| Improves traffic availability | Maintains desired capacity |

## 6. Health Checks

### ALB Health Checks

ALB periodically sends health check requests to registered targets using the configured protocol, port and path.

If a target fails its health checks, ALB marks it unhealthy and stops routing new requests to it.

### ASG Health Checks

Auto Scaling Groups use EC2 health checks by default.

They can also use Elastic Load Balancing health checks when configured.

When ELB health checks are enabled, ASG can replace an instance reported unhealthy by the load balancer.

### Difference Between ALB and ASG Health Checks

| ALB Health Checks | ASG Health Checks |
|---|---|
| Checks application target health | Determines EC2 instance health |
| Controls traffic routing | Can trigger instance replacement |
| Uses configured health check path and port | Uses EC2 or configured ELB health status |

## 7. High Availability and Scaling

### Multiple Availability Zones

Deploying an ALB and ASG across multiple Availability Zones improves application availability.

If an Availability Zone experiences a failure, the architecture can continue serving traffic through healthy targets in other enabled Availability Zones, subject to available capacity.

### Dynamic Scaling

Dynamic scaling adjusts EC2 capacity based on metrics or configured scaling policies.

Examples include:

- Average CPU utilization.
- Network traffic.
- Request count per target.

### Scheduled Scaling

Scheduled scaling adjusts the desired capacity at predefined times.

For example, increasing instance capacity during expected business hours.

## 8. Security Configuration

Important security considerations for this architecture:

- Configure appropriate security groups for the ALB and EC2 instances.
- Allow public application traffic through the ALB listener as required.
- Restrict EC2 application traffic to the ALB security group.
- Avoid exposing EC2 instances directly to unrestricted internet traffic.
- Restrict SSH access to trusted administrative sources.
- Use HTTPS with an appropriate SSL/TLS certificate for production deployments.
- Follow the principle of least privilege.

## 9. Interview Questions

**Q1. What is an Application Load Balancer?**

An Application Load Balancer distributes incoming application traffic across multiple targets to improve application availability and scalability. It operates at Layer 7 of the OSI model.

**Q2. What happens when an EC2 instance becomes unhealthy?**

ALB stops routing new requests to the unhealthy target. ASG can replace the instance if ELB health checks are enabled and it detects the unhealthy status.

**Q3. What is a Target Group?**

A Target Group contains registered backend targets, such as EC2 instances, to which a load balancer forwards requests.

**Q4. What is a Launch Template?**

A Launch Template defines the configuration used to launch EC2 instances, including AMI, instance type, storage and security settings.

**Q5. Explain minimum, desired and maximum capacity.**

- Minimum: Lowest capacity ASG should maintain.
- Desired: Target number of instances.
- Maximum: Highest capacity ASG can launch.

**Q6. What happens when CPU utilization exceeds 90%?**

If the configured scaling policy conditions are satisfied, ASG can launch additional EC2 instances, subject to maximum capacity.

**Q7. What happens if an Availability Zone fails?**

ASG can launch replacement instances in other enabled healthy Availability Zones, provided capacity is available and the group is configured appropriately.

**Q8. Does ALB have a fixed IP address?**

ALB is accessed through its DNS name. Its underlying IP addresses can change, so applications should use the DNS name instead of relying on a fixed IP.

**Q9. What is the difference between ALB health checks and ASG health checks?**

ALB health checks determine whether a target can receive traffic. ASG health checks determine whether an EC2 instance should remain in the group or be replaced.

**Q10. What is the difference between dynamic scaling and scheduled scaling?**

Dynamic scaling adjusts capacity based on metrics or scaling policies, while scheduled scaling changes capacity at predefined times.

**Q11. What is deregistration delay in ALB?**

Deregistration delay allows existing connections to complete before a target is fully removed from service. It helps avoid interrupting ongoing requests.

**Q12. What is the difference between scaling out and scaling in?**

- Scaling out: Increasing the number of EC2 instances.
- Scaling in: Decreasing the number of EC2 instances.

**Q13. What is the purpose of CloudWatch in Auto Scaling?**

CloudWatch monitors AWS resource metrics and provides metric data that scaling policies can use to adjust EC2 capacity.

**Q14. Can an ALB distribute traffic to instances in multiple Availability Zones?**

Yes. An ALB can distribute traffic across healthy registered targets in its enabled Availability Zones.

## 10. Key Learnings

- Created and configured an Application Load Balancer.
- Created and registered Target Groups.
- Configured listener rules and health checks.
- Deployed Apache Web Server on EC2 instances.
- Created and configured Launch Templates.
- Created an Auto Scaling Group.
- Integrated ALB with ASG.
- Practiced CPU utilization-based scaling.
- Understood minimum, desired and maximum capacity.
- Learned automatic instance replacement.
- Understood multi-AZ deployment and high availability.
- Practiced AWS infrastructure monitoring and troubleshooting.

## Technologies and AWS Services Used

- Amazon EC2
- Application Load Balancer (ALB)
- Elastic Load Balancing
- Target Groups
- Auto Scaling Groups (ASG)
- Launch Templates
- Amazon CloudWatch
- Apache Web Server
- AWS Management Console

## Project Status

**Completed – AWS Elastic Load Balancing and Auto Scaling hands-on practical learning.**
