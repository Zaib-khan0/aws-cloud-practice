# Amazon EBS (Elastic Block Store)

## 1. Introduction

Amazon Elastic Block Store (EBS) is a block-level storage service provided by AWS. It provides persistent storage for Amazon EC2 instances.

### Key Features
- Persistent block storage.
- Can be attached to EC2 instances.
- Supports snapshots for backup and recovery.
- Supports multiple volume types.
- EBS volumes are specific to an Availability Zone.

## 2. EBS Volume Creation

Steps to create an EBS volume:

1. Open AWS Management Console.
2. Navigate to EC2 → Elastic Block Store → Volumes.
3. Click Create volume.
4. Select volume type (gp3, gp2, io1, io2, etc.).
5. Specify volume size.
6. Select the Availability Zone.
7. Create the volume.
8. Select the volume and choose Attach volume.
9. Select the EC2 instance in the same Availability Zone.

### Important Concepts

**AZ-specific nature:** An EBS volume can only be attached to an EC2 instance in the same Availability Zone.

**Multi-Attach:** Certain provisioned IOPS SSD volume types (io1 and io2) support attaching one volume to multiple EC2 instances within the same Availability Zone, subject to configuration requirements.

## 3. Attaching EBS Volume to EC2

After creating an EBS volume, attach it to an EC2 instance.

Check attached disks:

```bash
lsblk
```

Display filesystem information:

```bash
lsblk -f
```

Identify the filesystem:

```bash
sudo file -s /dev/nvme1n1
```

## 4. Mounting an EBS Volume

### Create a mount directory

```bash
sudo mkdir /mnt/backup
```

### Identify the filesystem

```bash
sudo file -s /dev/nvme1n1p1
sudo blkid /dev/nvme1n1p1
```

### Mount an XFS partition

When mounting a restored XFS filesystem with a duplicate UUID:

```bash
sudo mount -o nouuid /dev/nvme1n1p1 /mnt/backup
```

### Verify the mount

```bash
df -h
ls -la /mnt/backup
```

### Unmount the volume

Move outside the mount directory:

```bash
cd ~
```

Unmount:

```bash
sudo umount /mnt/backup
```

Verify:

```bash
lsblk
lsblk -f
```

**Important:** Unmount a filesystem before detaching its EBS volume to help prevent data loss and filesystem corruption.

## 5. EBS Snapshots

An EBS snapshot is a point-in-time backup of an EBS volume.

### Key Features
- Snapshots are incremental.
- Subsequent snapshots save changed blocks.
- Used for backup and recovery.
- Can create new EBS volumes.
- Can be copied to another Availability Region or AWS Region.

### Creating a Snapshot

1. Open EC2 Console.
2. Navigate to Elastic Block Store → Volumes.
3. Select the EBS volume.
4. Choose Actions → Create snapshot.
5. Enter a description.
6. Create the snapshot.

## 6. Restoring EBS Volume from Snapshot

To recover data from an existing snapshot:

1. Navigate to Snapshots.
2. Select the required snapshot.
3. Choose Create volume.
4. Select volume type and size.
5. Select the target Availability Zone.
6. Create the volume.
7. Attach it to an EC2 instance in the same AZ.
8. Mount the filesystem.
9. Access and recover the required files.

## 7. Cross-AZ Snapshot Recovery

Scenario: An EBS volume is in Availability Zone A, but the data is required in Availability Zone B.

### Steps

1. Create a snapshot of the original EBS volume.
2. Navigate to Snapshots.
3. Select the snapshot.
4. Choose Create volume.
5. Select Availability Zone B.
6. Create the new volume.
7. Attach it to an EC2 instance in AZ-B.
8. Mount the filesystem.
9. Recover the required data.

**Important:** EBS volumes cannot be directly attached across different Availability Zones. A snapshot can be used to create a new volume in another AZ.

## 8. Cross-Region Snapshot Copy

Scenario: The original EC2 instance and EBS volume are in Mumbai, and we need disaster recovery in Singapore.

Source Region: Mumbai (`ap-south-1`)

Destination Region: Singapore (`ap-southeast-1`)

### Steps

1. Create a snapshot of the original EBS volume in Mumbai.
2. Navigate to Snapshots.
3. Select the snapshot.
4. Choose Copy snapshot.
5. Select Singapore as the destination Region.
6. Wait for the snapshot copy to complete.
7. Switch to the Singapore Region.
8. Create a new EBS volume from the copied snapshot.
9. Select an Availability Zone in Singapore.
10. Launch or select an EC2 instance in the same AZ.
11. Attach and mount the new volume.

## 9. EBS Lifecycle Manager (DLM)

Amazon Data Lifecycle Manager automates the creation, retention and deletion of EBS snapshots and EBS-backed AMIs.

### Benefits
- Automated snapshot creation.
- Scheduled backups.
- Snapshot retention policies.
- Automatic deletion of expired snapshots.
- AMI lifecycle management.

### Example

Configure a lifecycle policy to create EBS snapshots daily and retain them for a specified number of days.

## 10. Delete on Termination

Delete on Termination determines whether an EBS volume is deleted when its attached EC2 instance is terminated.

- Root EBS volume: Usually enabled by default.
- Additional data volumes: Usually disabled by default.
- This setting can be changed.

If Delete on Termination is disabled, the EBS volume remains available after EC2 termination.

## 11. Important Linux Commands

| Command | Purpose |
|---|---|
| `lsblk` | Display disks and partitions |
| `lsblk -f` | Display filesystem information |
| `file -s` | Identify filesystem |
| `blkid` | Display filesystem UUID and type |
| `mkdir` | Create directory |
| `mount` | Mount filesystem |
| `umount` | Unmount filesystem |
| `df -h` | Check disk usage |
| `sudo` | Execute commands with elevated privileges |

## 12. Interview Questions

1. What is Amazon EBS?
2. What is the difference between EBS Volume and EBS Snapshot?
3. Why are EBS volumes Availability Zone-specific?
4. What is Multi-Attach?
5. How do you attach and mount an EBS volume?
6. What is an EBS Snapshot?
7. How do you restore an EBS volume using a snapshot?
8. How do you recover data in another Availability Zone?
9. How do you copy a snapshot to another AWS Region?
10. What is Amazon Data Lifecycle Manager?
11. What is Delete on Termination?
12. Why should we unmount an EBS volume before detaching it?

## 13. Practical Learning Summary

Completed practical operations:

- Created and attached an EBS volume to EC2.
- Identified attached disks using `lsblk`.
- Identified the XFS filesystem.
- Created a mount directory.
- Mounted the restored EBS partition.
- Verified the mounted filesystem.
- Unmounted the EBS partition.
- Verified that the filesystem was no longer mounted.

### Key Takeaway

EBS provides persistent block storage for EC2 instances. Understanding volume management, snapshots, mounting, recovery and lifecycle policies is important for AWS Cloud and DevOps engineers.
