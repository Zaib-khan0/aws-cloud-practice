# Amazon S3 – Hands-on Practical Exercises

## Overview

This section documents hands-on practical exercises performed using the AWS Management Console to understand Amazon Simple Storage Service (S3).

## Topics Covered

- Static Website Hosting
- Bucket Versioning
- Object Recovery
- Lifecycle Management
- Noncurrent Version Expiration
- Copying S3 Objects

## 1. Static Website Hosting

### Objective
Host a static HTML webpage using Amazon S3.

### Practical Steps
1. Created an S3 bucket.
2. Uploaded the HTML webpage files.
3. Enabled static website hosting.
4. Configured the index document.
5. Configured the required bucket permissions for public website access.
6. Accessed the website using the S3 website endpoint.

### Key Learnings
- S3 can host static website content.
- The website endpoint provides access to hosted website content.
- Public access and bucket policies must be configured appropriately.

## 2. S3 Bucket Versioning

### Objective
Understand how S3 preserves multiple versions of an object.

### Practical Steps
1. Opened the S3 bucket.
2. Enabled bucket versioning.
3. Uploaded an HTML file.
4. Modified the HTML file.
5. Uploaded the updated file using the same object key.
6. Checked the object versions.

### Key Learnings
- S3 maintains multiple versions of objects when versioning is enabled.
- Each version receives a unique Version ID.
- The latest version becomes the current version.
- Previous versions remain available for recovery.

## 3. Object Recovery Using Versioning

### Objective
Recover deleted objects using S3 version history.

### Practical Steps
1. Opened the versioned S3 bucket.
2. Selected an object.
3. Deleted the object.
4. Enabled Show versions in the object list.
5. Located the previous object version.
6. Removed the delete marker to restore the previous version as current.

### Key Learnings
- In a versioning-enabled bucket, deleting an object normally creates a delete marker.
- Previous versions remain stored.
- Removing the delete marker can make the previous version accessible again.
- Permanently deleting a specific version is different from creating a delete marker.

## 4. S3 Lifecycle Management

### Objective
Understand automated object lifecycle management.

### Practical Steps
1. Opened the S3 bucket.
2. Navigated to Management.
3. Created a lifecycle rule.
4. Configured the rule scope.
5. Configured the required expiration or transition action.
6. Reviewed and saved the lifecycle rule.

### Key Learnings
- Lifecycle rules automate object management.
- Objects can transition to supported storage classes.
- Objects can expire automatically based on configured rules.
- Lifecycle configurations can help manage storage costs.

## 5. Noncurrent Version Lifecycle Management

### Objective
Automatically manage older versions of objects.

### Practical Steps
1. Opened the bucket Management section.
2. Created or edited a lifecycle rule.
3. Enabled noncurrent version expiration.
4. Configured the number of days before expiration.
5. Saved the lifecycle rule.

### Key Learnings
- Noncurrent versions are older versions of an object.
- Noncurrent version expiration can automatically remove older versions.
- Current and noncurrent version lifecycle actions are different.
- Lifecycle rules can help control storage costs in versioned buckets.

## 6. Copying S3 Objects

### Objective
Understand how to copy objects within Amazon S3.

### Practical Steps
1. Opened the source S3 bucket.
2. Selected an object.
3. Chose the Copy action.
4. Selected the destination bucket or folder.
5. Completed the copy operation.
6. Verified the copied object at the destination.

### Key Learnings
- S3 supports copying objects between buckets and locations.
- Source and destination permissions are important.
- Object metadata and encryption settings may need consideration during copying.

## 7. Important Interview Questions

**Q1. What is Amazon S3?**

Amazon S3 is an object storage service used to store and retrieve data.

**Q2. What is S3 Versioning?**

Versioning maintains multiple versions of an object in the same bucket.

**Q3. What happens when you delete an object in a versioning-enabled bucket?**

S3 normally creates a delete marker instead of permanently deleting previous versions.

**Q4. How can you recover a deleted S3 object?**

You can remove the delete marker to make the previous version current again.

**Q5. What is an S3 Lifecycle Rule?**

A lifecycle rule automates object transitions and expiration based on configured conditions.

**Q6. What is a noncurrent version?**

A noncurrent version is an older version of an object that is no longer the latest version.

**Q7. What is the difference between current and noncurrent version expiration?**

Current version expiration manages the current object, while noncurrent version expiration manages older versions.

**Q8. Can S3 host a static website?**

Yes. S3 supports static website hosting for HTML, CSS, JavaScript and other static content.

**Q9. What is a Delete Marker?**

A delete marker is a special marker created when an object is deleted in a versioning-enabled bucket. It makes the object appear deleted in normal object listings.

**Q10. What is the difference between S3 and EBS?**

S3 is object storage accessed through APIs, while EBS provides block storage volumes for EC2 instances.

## Technologies Used

- Amazon S3
- AWS Management Console
- S3 Bucket Versioning
- S3 Lifecycle Management
- Static Website Hosting

---

**Learning Type:** Hands-on AWS Management Console Practicals

**Project:** AWS Cloud Practice
