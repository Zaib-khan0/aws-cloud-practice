# Exercise 4: EBS Volume Resizing and File System Expansion

## Objective
To understand how to increase the size of an EBS volume and expand the partition and file system to use the additional storage.

## Concepts Covered
- EBS Volume Modification
- Volume Size
- Linux Partitions
- File System Expansion
- `lsblk`
- `growpart`
- `xfs_growfs`
- `resize2fs`

## Practical Workflow
1. Identify the attached EBS volume and its current size.
2. Modify the EBS volume by increasing its size.
3. Wait until the volume modification is ready for use.
4. Connect to the EC2 instance.
5. Verify the updated disk size using `lsblk`.
6. Expand the partition if the disk uses a partition.
7. Expand the file system using the appropriate command.
8. Verify the available storage using `df -h`.

## Key Learning
- Increasing an EBS volume size does not automatically expand the file system.
- The partition may need to be expanded before the file system.
- XFS file systems can be expanded using `xfs_growfs`.
- ext4 file systems can be expanded using `resize2fs`.
- `df -h` displays the file system's available space.

## Interview Question

**After increasing an EBS volume from the AWS Console, why might Linux still show the old storage capacity?**

Because the partition and file system may still have their old sizes. They must be expanded to use the additional capacity.

## Learning Outcome
Understood the process of increasing EBS volume capacity and expanding the Linux partition and file system.
