# Nimbus Vault – AWS Scalable Cloud Storage Application

## Project Overview

Nimbus Vault is a browser-based cloud storage application built using HTML, CSS, JavaScript and Amazon Web Services (AWS).

The application allows users to upload, view, search, download and delete files stored in an Amazon S3 bucket.

The frontend is hosted on Amazon EC2 instances using Apache. An Application Load Balancer distributes incoming application traffic across registered EC2 instances, while an Auto Scaling Group manages EC2 instance capacity.

The frontend communicates directly with Amazon S3 using the JavaScript Fetch API for file operations.

## Architecture

```text
                    Users
                      |
                      |
                HTTP / HTTPS
                      |
                      v
          Application Load Balancer
                      |
                      |
                Target Group
                      |
                      v
             Auto Scaling Group
                      |
              +-------+-------+
              |               |
              v               v
          EC2 Instance    EC2 Instance
          Apache          Apache
          Frontend        Frontend
              |               |
              +-------+-------+
                      |
                      |
              Application Frontend
                      |
                      | HTTPS Requests
                      | (JavaScript Fetch API)
                      |
                      v
                 Amazon S3
                      |
          +-----------+-----------+
          |           |           |
        Upload      List       Download
         PUT         GET          GET
                      |
                   Delete
                   DELETE
```

### Architecture Components

- **Users:** Access the cloud storage application through a web browser.
- **Application Load Balancer:** Distributes incoming traffic across healthy registered EC2 instances.
- **Target Group:** Registers EC2 instances and performs health checks.
- **Auto Scaling Group:** Maintains desired EC2 capacity and adjusts the number of instances according to configured scaling policies.
- **Amazon EC2:** Hosts the frontend application.
- **Apache:** Serves the HTML, CSS and JavaScript files.
- **Amazon S3:** Stores and manages uploaded files.
- **S3 Bucket Policy:** Defines permissions for accessing bucket resources.
- **S3 CORS Configuration:** Allows browser-based cross-origin communication with S3.

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Hosts the frontend application |
| Apache | Web server for frontend hosting |
| Application Load Balancer | Distributes incoming traffic |
| Auto Scaling Group | Manages EC2 instance capacity |
| Launch Template | Defines EC2 launch configuration |
| Target Group | Registers EC2 instances for load balancing |
| Amazon S3 | Cloud object storage |
| S3 Bucket Policy | Manages bucket access permissions |
| S3 CORS | Enables cross-origin browser requests |

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Fetch API
- Amazon S3 REST API
- Apache HTTP Server
- AWS EC2
- AWS Elastic Load Balancing
- AWS Auto Scaling

## Application Features

1. Simple demo login interface
2. Upload multiple files
3. Drag-and-drop file upload
4. List stored files
5. Download files
6. Delete files
7. Search files
8. Refresh file listing
9. Display total file count
10. Display total storage size
11. Recent files section

## AWS Configuration

| Setting | Value |
|---|---|
| Storage Service | Amazon S3 |
| Bucket | googledrive12345 |
| AWS Region | ap-southeast-2 |
| Compute Service | Amazon EC2 |
| Web Server | Apache |
| Load Balancer | Application Load Balancer |
| Scaling Service | Auto Scaling Group |
| Storage Type | Object Storage |
| Frontend Communication | Fetch API |
| Browser Access | S3 CORS |

**Note:** The S3 bucket used for this demonstration was deleted after project completion to avoid unnecessary AWS resource costs. The bucket policy and CORS configuration are retained for learning, documentation and future recreation.

## Infrastructure Configuration

### 1. Amazon EC2

- Launched EC2 instances to host the frontend.
- Installed and configured Apache.
- Deployed HTML, CSS and JavaScript application files.
- Configured the instances to serve the web application.

### 2. Application Load Balancer

- Created an Application Load Balancer.
- Configured listeners and target groups.
- Registered EC2 instances through the Auto Scaling Group.
- Configured health checks to monitor target availability.
- Used the ALB DNS name to access the application.

### 3. Auto Scaling Group

- Created an EC2 Launch Template.
- Configured an Auto Scaling Group using the Launch Template.
- Configured minimum, maximum and desired instance capacity.
- Integrated the Auto Scaling Group with the Application Load Balancer.
- Practiced automatic EC2 instance management and scaling.

### 4. Amazon S3

- Configured an S3 bucket for file storage.
- Created bucket policies to control access.
- Configured CORS for browser-based requests.
- Integrated frontend file operations with S3.

## S3 Operations

| Operation | HTTP Method |
|---|---|
| List Objects | GET |
| Upload Object | PUT |
| Download Object | GET |
| Delete Object | DELETE |

## Application Workflow

1. Users access Nimbus Vault through the Application Load Balancer DNS name.
2. The ALB forwards incoming requests to healthy EC2 instances.
3. EC2 instances serve the frontend application through Apache.
4. Users interact with the application through their browser.
5. JavaScript sends HTTP requests directly to Amazon S3.
6. S3 processes file upload, listing, download and deletion operations.
7. The Auto Scaling Group manages EC2 instance capacity according to its configuration.

## Deployment Workflow

1. Create and configure an Amazon S3 bucket.
2. Configure the S3 bucket policy and CORS.
3. Update the bucket name and AWS region in `index.html`.
4. Launch an EC2 instance and install Apache.
5. Deploy the frontend application on EC2.
6. Create an EC2 Launch Template.
7. Configure an Auto Scaling Group.
8. Create a Target Group and Application Load Balancer.
9. Associate the Target Group with the Auto Scaling Group.
10. Access the application using the ALB DNS name.
11. Test frontend functionality and S3 file operations.

## Security Considerations

This is an educational demonstration project.

The demo uses public S3 object permissions for direct browser access. Public write and delete permissions are unsafe for production environments.

The frontend login is only a demonstration interface and does not provide actual authentication or authorization for AWS resources.

Production applications should implement:

- AWS IAM least-privilege permissions.
- Amazon Cognito or another authentication mechanism.
- Pre-signed S3 URLs for controlled file operations.
- HTTPS for secure application access.
- Restricted security group rules.
- Private S3 buckets and appropriate access controls.

## Learning Outcomes

- Understanding AWS cloud application architecture.
- Deploying frontend applications on Amazon EC2.
- Installing and configuring Apache.
- Configuring Application Load Balancers.
- Managing EC2 instances using Auto Scaling Groups.
- Working with Launch Templates and Target Groups.
- Understanding load balancing and health checks.
- Integrating frontend applications with Amazon S3.
- Configuring S3 bucket policies and CORS.
- Performing S3 operations using HTTP requests.
- Understanding browser-to-cloud communication.
- Troubleshooting AWS access and connectivity issues.

## Project Status

**Completed – AWS Cloud Storage Application with EC2, ALB, Auto Scaling and S3 integration.**
