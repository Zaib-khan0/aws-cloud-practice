# Exercise 5: Root Filesystem Recovery Using a Rescue Instance

## Objective
To understand how to recover an EC2 instance when its root filesystem becomes damaged or inaccessible.

## Concepts Covered
- EC2 Root Volume
- EBS Volume Detachment
- Rescue Instance
- Linux Filesystem
- Filesystem Repair
- Disaster Recovery

## Practical Workflow
1. Identify the EC2 instance with the damaged root filesystem.
2. Stop the affected EC2 instance.
3. Detach its root EBS volume.
4. Attach the volume to a healthy rescue EC2 instance in the same Availability Zone.
5. Identify the attached disk using `lsblk`.
6. Inspect the filesystem and perform the required repair.
7. Detach the volume from the rescue instance.
8. Reattach it to the original EC2 instance as its root volume.
9. Start the original instance and verify recovery.

## Key Learning
- A rescue instance can help troubleshoot an inaccessible root volume.
- An EBS volume can be attached to another compatible instance in the same Availability Zone.
- Linux tools can be used to inspect and repair supported filesystems.
- The original root volume must be reattached with the correct device mapping.

## Interview Question

**How would you troubleshoot an EC2 instance that cannot boot because of a root filesystem issue?**

Stop the affected instance, detach its root volume, attach it to a healthy rescue instance, inspect and repair the filesystem as appropriate, then reattach the volume and test the original instance.

## Learning Outcome
Understood how to use a rescue EC2 instance to troubleshoot and recover a damaged root filesystem.
