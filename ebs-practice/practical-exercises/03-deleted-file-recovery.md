# Exercise 3: Deleted File Recovery Using EBS Snapshot

## Objective
To understand how to recover a deleted file from an EBS volume using a previously created snapshot.

## Concepts Covered
- EBS Snapshots
- Volume Restoration
- File Recovery
- Linux File System
- Data Recovery

## Practical Workflow
1. Create a snapshot of the EBS volume containing the required data.
2. Delete a test file from the original volume.
3. Restore a new EBS volume from the snapshot.
4. Attach the restored volume to an EC2 instance.
5. Mount the restored volume.
6. Navigate to the relevant directory and verify the recovered file.

## Key Learning
- EBS snapshots provide point-in-time backups of volumes.
- A snapshot can be used to create a new EBS volume.
- Mounting the restored volume allows access to its files.
- A snapshot taken before deletion can help recover deleted data.

## Interview Question

**How can you recover a deleted file from an EBS volume?**

If a suitable snapshot exists from before the file was deleted, create a new volume from that snapshot, attach it to an EC2 instance, mount it, and retrieve the required file.

## Learning Outcome
Understood how EBS snapshots can be used to recover files deleted from a volume.
