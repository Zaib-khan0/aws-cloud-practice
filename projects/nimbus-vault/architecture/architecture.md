# Nimbus Vault – Architecture Documentation

## 1. Architecture Overview

Nimbus Vault is a browser-based cloud storage application that uses Amazon S3 as its backend object storage service.

The frontend is developed using HTML, CSS and JavaScript. It communicates directly with Amazon S3 through HTTP requests using the JavaScript Fetch API.

## 2. Architecture Diagram

```text
             USER
               |
               v
        +----------------+
        |  Web Browser   |
        |                |
        |  Nimbus Vault  |
        | HTML / CSS / JS|
        +----------------+
               |
               |
        HTTPS / Fetch API
               |
               v
        +----------------+
        |   Amazon S3    |
        |                |
        | googledrive12345|
        |                |
        +----------------+
               |
       +-------+-------+
       |       |       |
       v       v       v
     Upload  Download Delete
      PUT      GET     DELETE

       |
       v
    List Objects
       GET
```

## 3. Architecture Components

### A. User / Web Browser

The user accesses Nimbus Vault through a web browser.

The application provides:
- Demo login interface.
- File upload interface.
- File listing and search.
- Download and delete functionality.
- Storage statistics.

### B. Frontend Application

Technologies:
- HTML5
- CSS3
- JavaScript

The frontend handles user interactions and communicates with Amazon S3 using the Fetch API.

### C. Amazon S3

Amazon S3 acts as the backend storage service.

Bucket name: `googledrive12345`

Region: `ap-southeast-2`

S3 stores uploaded files as objects inside the bucket.

### D. S3 Bucket Policy

The bucket policy defines access permissions for S3 resources.

The demo configuration allows public access to:
- List bucket objects.
- Upload objects.
- Download objects.
- Delete objects.

### E. CORS Configuration

Cross-Origin Resource Sharing (CORS) allows the browser application to make cross-origin requests to Amazon S3.

Configured HTTP methods:
- GET
- PUT
- POST
- DELETE
- HEAD

Allowed origins: `*`

Allowed headers: `*`

## 4. Application Workflow

### File Upload

1. User selects files or drags files into the upload area.
2. JavaScript receives the selected files.
3. The Fetch API sends a PUT request to Amazon S3.
4. S3 stores the file as an object.
5. The application refreshes the file listing.

### File Listing

1. User opens the application.
2. JavaScript sends a GET request using the ListObjectsV2 API.
3. S3 returns the bucket object listing in XML format.
4. JavaScript parses the XML response.
5. Files are displayed in the application.

### File Download

1. User clicks the Download button.
2. JavaScript sends a GET request for the selected object.
3. S3 returns the file data.
4. JavaScript creates a browser Blob.
5. The browser initiates the file download.

### File Deletion

1. User clicks Delete.
2. The application asks for confirmation.
3. JavaScript sends a DELETE request.
4. S3 deletes the selected object.
5. The application refreshes the file listing.

## 5. HTTP Methods Used

| HTTP Method | Purpose |
|---|---|
| GET | List and download objects |
| PUT | Upload objects |
| DELETE | Delete objects |

## 6. AWS Configuration

| Component | Configuration |
|---|---|
| Cloud Provider | AWS |
| Storage Service | Amazon S3 |
| Bucket | googledrive12345 |
| Region | ap-southeast-2 |
| Access Control | S3 Bucket Policy |
| Browser Communication | CORS |
| Frontend | HTML, CSS, JavaScript |
| API Communication | Fetch API |

## 7. Security Considerations

This project is designed for educational and practical learning purposes.

The demo uses public S3 permissions for direct browser access.

Important limitations:
- Frontend login is not real authentication.
- Public write permissions allow anyone to upload objects.
- Public delete permissions allow anyone to delete objects.
- Public listing exposes object names.

For production deployment, use:
- Amazon Cognito for user authentication.
- IAM policies with least-privilege permissions.
- Pre-signed URLs for controlled uploads and downloads.
- Private S3 buckets.
- HTTPS and appropriate access restrictions.

## 8. Learning Outcomes

Through this project, the following AWS concepts were practised:

1. Amazon S3 object storage.
2. S3 bucket policies and permissions.
3. CORS configuration.
4. Browser-to-AWS communication.
5. HTTP methods and REST API operations.
6. JavaScript Fetch API integration.
7. Cloud storage application architecture.
8. Basic cloud security considerations.

## 9. Project Status

**Status:** Completed – Educational AWS S3 hands-on project.

**Project:** Nimbus Vault – Cloud Storage Application.
