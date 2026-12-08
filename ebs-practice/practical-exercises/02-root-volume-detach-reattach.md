# Exercise 2: Root Volume Detach and Reattach

## Objective
To understand how to detach an EC2 instance's root EBS volume and reattach it.

## Concepts Covered
- EC2 Root Volume
- EBS Volume Detachment
- EBS Volume Attachment
- Device Names
- Instance Storage Configuration

## Practical Workflow
1. Identify the EC2 instance and its root EBS volume.
2. Stop the EC2 instance before detaching its root volume.
3. Detach the root EBS volume.
4. Verify that the volume is available.
5. Reattach the volume to the appropriate EC2 instance.
6. Start the instance and verify that it boots successfully.

## Key Learning
- The root EBS volume contains the operating system.
- An EC2 root volume generally must be detached while the instance is stopped.
- A detached volume can be attached to a compatible instance in the same Availability Zone.
- The correct device mapping is important when reattaching a root volume.

## Interview Question

**Can we detach the root EBS volume from a running EC2 instance?**

Normally, no. The instance must be stopped before detaching its root volume.

## Learning Outcome
Understood how to safely detach and reattach an EC2 root EBS volume.
