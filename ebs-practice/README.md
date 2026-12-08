# Amazon EBS – Elastic Block Store

## 1. Introduction

Amazon EBS (Elastic Block Store) is a block-level storage service provided by AWS. It provides persistent storage for EC2 instances.

### Key Features
- Persistent block storage.
- Can be attached to EC2 instances.
- Supports snapshots for backup and recovery.
- Supports different volume types.
- Volumes are specific to an Availability Zone.

## 2. EBS Volume Operations

### Creating and Attaching a Volume

1. Open AWS EC2 Console.
2. Navigate to Elastic Block Store → Volumes.
3. Create a volume.
4. Select the Availability Zone of the target EC2 instance.
5. Select the volume type and size.
6. Create the volume.
7. Select the volume and choose Attach volume.
8. Select the target EC2 instance.

### Identifying Attached Disks in Linux

```bash
lsblk
```

Display filesystem information:

```bash
lsblk -f
```

### Checking a Filesystem

```bash
sudo file -s /dev/nvme1n1
sudo file -s /dev/nvme1n1p1
sudo blkid /dev/nvme1n1p1
```

### Creating a Mount Point

```bash
sudo mkdir /mnt/backup
```

### Mounting an XFS Partition

For a restored XFS filesystem with a duplicate UUID:

```bash
sudo mount -o nouuid /dev/nvme1n1p1 /mnt/backup
```

### Verifying the Mount

```bash
df -h
ls -la /mnt/backup
```

### Unmounting

First move outside the mount directory:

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

**Important:** Unmount a filesystem before detaching its volume to avoid data integrity issues. Lazy unmount (`umount -l`) is not the normal procedure for routine EBS maintenance.

## 3. Important EBS Concepts

### Availability Zone-Specific Volumes

An EBS volume can normally be attached only to an EC2 instance in the same Availability Zone.

### Multi-Attach

Multi-Attach is supported for certain Provisioned IOPS SSD volume types, such as io1 and io2, subject to their configuration and platform restrictions. It is not supported by every EBS volume type.

## 4. EBS Snapshots

An EBS snapshot is a point-in-time backup of an EBS volume.

### Important Points
- Snapshots are incremental.
- Subsequent snapshots save changed blocks.
- Snapshots can be used to restore volumes.
- Snapshots can be copied to another AWS Region.
- A new volume can be created from a snapshot.

### Creating a Snapshot

1. Open EC2 Console.
2. Navigate to Volumes.
3. Select the EBS volume.
4. Choose Actions → Create snapshot.
5. Add a description and create the snapshot.

## 5. Snapshot Recovery – Different Availability Zone

**Scenario:** An EC2 instance is running in AZ-A, but we need its EBS data in AZ-B.

### Steps

1. Take a snapshot of the original EBS volume.
2. Navigate to Snapshots.
3. Select the snapshot.
4. Choose Create volume.
5. Select the target Availability Zone (AZ-B).
6. Create the new volume.
7. Attach it to an EC2 instance in AZ-B.
8. Mount the filesystem.
9. Access or recover the required files.

**Important:** We cannot directly attach an EBS volume across different Availability Zones. A snapshot can be used to create a new volume in the target AZ.

## 6. Cross-Region Snapshot Copy

**Scenario:** The original EC2 and EBS volume are in Mumbai, and we need disaster recovery in Singapore.

- Source Region: Mumbai (`ap-south-1`)
- Destination Region: Singapore (`ap-southeast-1`)

### Steps

1. Create a snapshot of the original EBS volume in Mumbai.
2. Select the snapshot.
3. Choose Copy snapshot.
4. Select Singapore as the destination Region.
5. Wait for the snapshot copy to complete.
6. Create a new EBS volume from the copied snapshot in Singapore.
7. Select an Availability Zone in Singapore.
8. Launch an EC2 instance in that same AZ.
9. Attach and mount the new volume.

## 7. EBS Lifecycle Manager

Amazon Data Lifecycle Manager (DLM) automates the creation, retention, and deletion of EBS snapshots and EBS-backed AMIs.

### Benefits
- Automated snapshot creation.
- Scheduled backups.
- Snapshot retention policies.
- Automatic deletion of expired snapshots.
- AMI lifecycle management.

**Example:** Configure a lifecycle policy to create EBS snapshots daily and retain them for a specified period.

## 8. Delete on Termination

When an EC2 instance is terminated, the attached EBS volumes are affected by their Delete on Termination settings.

- Root EBS volume: Usually enabled by default.
- Additional data volumes: Usually disabled by default.
- These settings can be changed.

If Delete on Termination is disabled, the volume remains available after EC2 termination.

## 9. Important Linux Commands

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
| `sudo` | Execute command with elevated privileges |

## 10. Interview Questions

1. What is Amazon EBS?
2. What is the difference between an EBS volume and a snapshot?
3. Why are EBS volumes Availability Zone-specific?
4. What is Multi-Attach?
5. How do you attach and mount an EBS volume to EC2?
6. What is an EBS snapshot?
7. How do you restore a volume using a snapshot?
8. How do you recover data in another Availability Zone?
9. How do you copy a snapshot to another Region?
10. What is Amazon Data Lifecycle Manager?
11. What is Delete on Termination?
12. Why should we unmount an EBS volume before detaching it?

## 11. Practical Learning Summary

### Volume Management and Linux Filesystem Operations

- Attached an EBS volume to an EC2 instance.
- Identified the attached disk using `lsblk`.
- Identified an XFS filesystem.
- Created `/mnt/backup`.
- Mounted a restored EBS partition.
- Verified the mounted filesystem.
- Unmounted the volume.
- Verified that the mount point was removed.

**Key Learning:** AWS EBS operations and Linux filesystem management work together. Creating and attaching a volume in AWS is only part of the process; Linux must also recognize and mount its filesystem before we can access its data.

## 12. EBS Hands-On Practical Exercises

The following practical exercises cover EBS volume management, snapshots, recovery, encryption, and automation.

| No. | Practical Exercise | Documentation |
|---|---|---|
| 1 | EBS Snapshot Recovery Across Availability Zones | [View Exercise](practical-exercises/01-cross-az-snapshot-recovery.md) |
| 2 | Root Volume Detach and Reattach | [View Exercise](practical-exercises/02-root-volume-detach-reattach.md) |
| 3 | Deleted File Recovery Using EBS Snapshot | [View Exercise](practical-exercises/03-deleted-file-recovery.md) |
| 4 | EBS Volume Resizing and Filesystem Expansion | [View Exercise](practical-exercises/04-ebs-volume-resizing.md) |
| 5 | Root Filesystem Recovery Using Rescue Instance | [View Exercise](practical-exercises/05-root-filesystem-recovery.md) |
| 6 | EBS Encryption Using AWS KMS | [View Exercise](practical-exercises/06-ebs-encryption-kms.md) |
| 7 | EBS Snapshot Automation Using Data Lifecycle Manager | [View Exercise](practical-exercises/07-ebs-lifecycle-manager.md) |
| 8 | Root Volume Replacement Using Snapshot | [View Exercise](practical-exercises/08-root-volume-replacement.md) |

### Practical Learning Outcomes

- Created EBS snapshots and restored volumes.
- Practiced recovery across Availability Zones.
- Worked with root volume detachment and replacement.
- Explored Linux filesystem expansion and recovery.
- Implemented EBS encryption using AWS KMS.
- Configured snapshot lifecycle management using DLM.

---

## 13. Skills Covered

- Amazon Elastic Block Store (EBS)
- EBS Volume Management
- EBS Snapshots and Recovery
- Availability Zones and Regions
- AWS Data Lifecycle Manager
- AWS Key Management Service (KMS)
- EC2 Root Volume Management
- Linux Disk and Filesystem Management
- Linux Mounting and Unmounting
