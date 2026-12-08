# Exercise 1: EBS Snapshot Recovery Across Availability Zones

## Objective
To understand how to recover an EBS volume in a different Availability Zone using an EBS snapshot.

## Concepts Covered
- Amazon EBS Volumes
- EBS Snapshots
- Availability Zones (AZ)
- Volume restoration
- Disaster Recovery

## Practical Workflow
1. Identify the source EBS volume and its Availability Zone.
2. Create a snapshot of the source volume.
3. Wait until the snapshot is completed.
4. Use the snapshot to create a new EBS volume.
5. Select a different Availability Zone in the same AWS Region.
6. Verify the newly created volume.

## Key Learning
- EBS volumes are tied to a specific Availability Zone.
- EBS snapshots are stored regionally.
- A volume can be restored from a snapshot into another Availability Zone within the same Region.
- Snapshots help with backup and disaster recovery.

## Interview Question

**Can an EBS volume be directly attached to an EC2 instance in another Availability Zone?**

No. An EBS volume can normally be attached only to an EC2 instance in the same Availability Zone. To use its data in another AZ, create a snapshot and restore it as a new volume in the target AZ.

## Learning Outcome
Successfully understood the process of restoring an EBS volume across Availability Zones using snapshots.
