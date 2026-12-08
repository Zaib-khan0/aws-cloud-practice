# Exercise 8: EC2 Root Volume Replacement Using a Snapshot

## Objective
To understand how to replace an EC2 instance's root EBS volume using a previously created snapshot.

## Concepts Covered
- EC2 Root Volume
- EBS Snapshots
- Root Volume Replacement
- Volume Restoration
- Disaster Recovery

## Practical Workflow
1. Identify the EC2 instance and its root EBS volume.
2. Create a snapshot of the root volume.
3. Wait until the snapshot is completed.
4. Stop the EC2 instance.
5. Create a new EBS volume from the snapshot in the same Availability Zone.
6. Replace the original root volume with the restored volume, following the supported root-volume replacement procedure.
7. Start the EC2 instance.
8. Verify that the instance boots and the operating system works correctly.

## Key Learning
- Snapshots can be used to restore root EBS volumes.
- Root volume replacement can help recover an EC2 instance.
- The restored volume must be compatible with the instance and located in the same Availability Zone.
- A successful recovery should be verified by checking the instance's boot status and operating system.

## Interview Question

**How can you recover an EC2 instance by replacing its root volume?**

Create a snapshot of the root volume, restore it into a new EBS volume, and use the supported root-volume replacement process. Then start the instance and verify recovery.

## Learning Outcome
Understood how to restore and replace an EC2 root volume using an EBS snapshot.
