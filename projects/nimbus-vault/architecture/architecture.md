# Nimbus Vault – AWS Cloud Storage Application

## 1. Project Overview

Nimbus Vault is a web-based cloud storage application built using HTML, CSS, JavaScript and AWS services.

The application provides file management functionality through Amazon S3, while its frontend is hosted on Amazon EC2 instances running Apache.

The infrastructure uses an Application Load Balancer and Auto Scaling Group to support traffic distribution and automatic EC2 capacity management.

## 2. AWS Architecture

**Architecture Components:**

- Users access the application through the Application Load Balancer DNS.
- Application Load Balancer distributes incoming HTTP requests.
- Auto Scaling Group manages the EC2 instances.
- EC2 instances host the frontend application using Apache.
- Amazon S3 stores and manages uploaded files.
- S3 Bucket Policy controls resource permissions.
- S3 CORS configuration allows browser-based cross-origin requests.

## 3. AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Hosts the frontend application |
| Apache | Serves the web application |
| Application Load Balancer | Distributes incoming traffic |
| Auto Scaling Group | Maintains and adjusts EC2 capacity |
| Launch Template | Defines EC2 launch configuration |
| Target Group | Registers EC2 instances for load balancing |
| Amazon S3 | Cloud file storage |
| S3 Bucket Policy | Controls bucket access |
| S3 CORS | Allows browser-based requests |

## 4. Application Features

- Simple frontend login interface
- Upload files to S3
- List stored files
- Download files
- Delete files
- Search stored files
- Refresh file listing

## 5. Infrastructure Workflow

1. Deploy the frontend application on EC2 using Apache.
2. Configure the S3 bucket for file storage.
3. Configure bucket permissions and CORS.
4. Create an EC2 Launch Template.
5. Configure an Auto Scaling Group using the Launch Template.
6. Create a Target Group.
7. Configure an Application Load Balancer.
8. Associate the Target Group with the Auto Scaling Group.
9. Access the application using the ALB DNS name.

## 6. Load Balancing and Auto Scaling

The Application Load Balancer distributes incoming application traffic across healthy registered EC2 instances.

The Auto Scaling Group maintains the configured desired capacity and can launch or terminate instances according to scaling policies.

Health checks help identify unhealthy targets and support traffic routing to healthy instances.

## 7. Learning Outcomes

- AWS EC2 deployment and Apache configuration
- Amazon S3 integration
- S3 Bucket Policies and CORS
- Application Load Balancer configuration
- Auto Scaling Group management
- Launch Templates and Target Groups
- Cloud application architecture
- AWS infrastructure troubleshooting

## 8. Project Objective

To understand how AWS services can be combined to deploy a cloud-based application with centralized object storage, traffic distribution and automatic compute capacity management.
