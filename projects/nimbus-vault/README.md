# Nimbus Vault – AWS S3 Cloud Storage Application

## Project Overview

Nimbus Vault is a simple browser-based cloud storage
application built using HTML, CSS, JavaScript and
Amazon S3.

The application allows users to upload, view, search,
download and delete files stored in an Amazon S3 bucket.

The frontend communicates directly with Amazon S3
using the Fetch API.

## Architecture

User Browser
     |
     | HTML, CSS and JavaScript
     |
     | HTTPS Requests (Fetch API)
     |
     v
Amazon S3 Bucket
     |
     +---- Upload Objects (PUT)
     +---- List Objects (GET)
     +---- Download Objects (GET)
     +---- Delete Objects (DELETE)

S3 CORS configuration allows browser-based
cross-origin requests.

S3 Bucket Policy defines the permissions for
the demo application.

## AWS Services Used

- Amazon S3
- S3 Bucket Policy
- S3 CORS Configuration

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Fetch API
- Amazon S3 REST API

## Application Features

1. Simple demo login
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
| Service | Amazon S3 |
| Bucket | googledrive12345 |
| Region | ap-southeast-2 |
| Storage | Object Storage |
| Communication | Fetch API |
| Browser Access | CORS |

Note: The S3 bucket used for this demonstration was deleted after project completion to avoid unnecessary AWS resource costs. The bucket policy and CORS configuration are retained for learning, documentation and future recreation.

## S3 Operations

| Operation | HTTP Method |
|---|---|
| List Objects | GET |
| Upload Object | PUT |
| Download Object | GET |
| Delete Object | DELETE |

## Deployment

1. Create an S3 bucket.
2. Configure the bucket permissions.
3. Configure CORS.
4. Update the bucket name and region
   in index.html.
5. Open the application in a browser.
6. Log in and test the file operations.

## Learning Outcomes

- Understanding Amazon S3 object storage.
- Working with S3 bucket policies.
- Understanding CORS.
- Connecting a frontend application to AWS.
- Performing S3 operations using HTTP requests.
- Understanding browser-to-cloud communication.
- Troubleshooting access and CORS errors.

## Security Note

This is an educational demonstration project.

The demo uses public S3 object permissions
for direct browser access. Public write and
delete permissions are unsafe for production.

The frontend login is not authentication
for AWS resources.

Production applications should use
authenticated access and restricted permissions,
for example through Amazon Cognito and
pre-signed S3 URLs.

## Project Status

Completed – AWS S3 hands-on project.
