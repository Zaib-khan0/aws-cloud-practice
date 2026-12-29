# Amazon S3 – AWS Cloud Practice

## Overview

Amazon Simple Storage Service (Amazon S3) is an object storage service provided by AWS. It allows users to store, retrieve and manage data in the cloud.

This directory contains my Amazon S3 learning notes and hands-on practical exercises completed as part of my AWS Cloud learning journey.

## AWS Service

**Amazon S3 (Simple Storage Service)**

## Key Concepts Learned

- Object Storage
- Buckets and Objects
- Bucket Names and AWS Regions
- Object Keys
- Storage Classes
- Bucket Policies
- IAM Permissions for S3
- Block Public Access
- Versioning
- Lifecycle Management
- Static Website Hosting
- S3 Object URLs
- Bucket Permissions
- S3 Security Best Practices

## Hands-on Practical Exercises

### 1. Bucket Creation and Object Management

- Created an S3 bucket.
- Uploaded files and folders.
- Explored bucket structure and object properties.
- Practiced downloading and deleting objects.

### 2. Static Website Hosting

- Created a static website using HTML and CSS.
- Uploaded website files to an S3 bucket.
- Configured static website hosting.
- Configured bucket permissions for website access.
- Accessed the website through the S3 website endpoint.

### 3. Bucket Policy Configuration

- Created and modified S3 bucket policies.
- Explored JSON-based access permissions.
- Practiced granting public read access for static website hosting.
- Understood the relationship between bucket policies and Block Public Access settings.

### 4. Versioning

- Enabled bucket versioning.
- Uploaded multiple versions of the same object.
- Explored object version history.
- Practiced restoring previous object versions.
- Understood how versioning helps recover accidentally overwritten or deleted objects.

### 5. Lifecycle Management

- Explored S3 Lifecycle Rules.
- Configured lifecycle rules for noncurrent object versions.
- Practiced automatic object version management.
- Understood how lifecycle policies help manage storage costs.

## Important S3 Features

| Feature | Purpose |
|---|---|
| Buckets | Containers for storing objects |
| Objects | Files stored in S3 |
| Bucket Policies | Resource-based access control |
| Versioning | Maintains multiple object versions |
| Lifecycle Rules | Automates object transitions and expiration |
| Storage Classes | Different storage cost and access options |
| Static Website Hosting | Hosts static websites |
| Block Public Access | Helps prevent unintended public access |

## AWS Region

| Configuration | Value |
|---|---|
| AWS Region | ap-southeast-2 |
| Region Name | Asia Pacific (Sydney) |
| Service | Amazon S3 |

## Learning Outcomes

After completing these practical exercises, I gained an understanding of:

- How cloud object storage works.
- How to create and manage S3 buckets.
- How to upload and retrieve objects.
- How bucket policies control resource access.
- How to host static websites using S3.
- How versioning protects against accidental changes.
- How lifecycle rules automate storage management.
- How to manage S3 resources through the AWS Management Console.

## Security Best Practices

- Keep Block Public Access enabled unless public access is specifically required.
- Follow the principle of least privilege.
- Avoid unrestricted public write and delete permissions.
- Enable versioning when object recovery is important.
- Use appropriate encryption settings.
- Monitor storage usage and lifecycle configurations.


**Completed – Amazon S3 theory and hands-on practical learning.**

AWS Region: ap-southeast-2 (Sydney)
