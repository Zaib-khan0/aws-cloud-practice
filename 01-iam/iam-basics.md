# AWS Identity and Access Management (IAM)

## 1. Introduction

AWS Identity and Access Management (IAM) is a service used to securely manage access to AWS resources.

It helps administrators control who can access AWS resources and what actions they can perform.

### Key Features

- IAM is a global AWS service.
- IAM is available at no additional charge.
- It helps manage users, groups, roles, and permissions.
- It provides centralized access management across AWS services.

## 2. IAM Users

An IAM user represents an identity in AWS.

An IAM user can have credentials used to access AWS resources.

Examples:
- Developer
- Administrator
- Support Engineer

## 3. IAM Groups

An IAM group is a collection of IAM users.

Groups help administrators manage permissions for multiple users together.

Example:

A Developers group can contain multiple developer users who need similar permissions.

## 4. IAM Roles

An IAM role is an identity with a set of permissions that can be assumed by trusted entities.

Roles provide temporary security credentials rather than requiring long-term access keys.

Example:

An EC2 instance can use an IAM role to access an S3 bucket without storing AWS access keys on the instance.

## 5. IAM Policies

IAM policies are documents that define permissions.

They specify which actions are allowed or denied on AWS resources.

Policies can be attached to IAM users, groups, and roles.

## 6. IAM Components Summary

| Component | Purpose |
|---|---|
| Users | Represent individual identities |
| Groups | Organize users for permission management |
| Roles | Provide assumable identities with permissions |
| Policies | Define allowed and denied actions |

## 7. Practical Use Cases

1. Create an IAM user for a developer.
2. Create a Developers group.
3. Add developers to the group.
4. Attach an appropriate permissions policy to the group.
5. Create an IAM role for an EC2 instance.
6. Allow the EC2 instance to access required AWS resources through its role.

## 8. Important Security Practices

- Follow the principle of least privilege.
- Avoid using the AWS root user for everyday activities.
- Enable MFA for privileged accounts.
- Never share access keys or passwords.
- Avoid giving unnecessary administrative permissions.
- Prefer IAM roles for AWS workloads instead of storing long-term credentials.

## Conclusion

IAM is an important AWS security service. It helps organizations manage identities, permissions, and secure access to AWS resources.
