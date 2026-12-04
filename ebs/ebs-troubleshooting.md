# AWS EBS – Troubleshooting and Interview Notes

## 1. What is Amazon EBS?

Amazon Elastic Block Store (EBS) is a block-level storage service provided by AWS.

- It provides persistent storage for EC2 instances.
- EBS volumes can be attached and detached from EC2 instances.
- Data remains available even when an EC2 instance is stopped.
- EBS volumes are Availability Zone-specific.

## 2. EBS vs Instance Store

| EBS | Instance Store |
|---|---|
| Persistent storage | Temporary storage |
| Independent of physical EC2 host | Physically attached to EC2 host |
| Data survives instance stop | Data is lost when instance stops |
| Can be detached and reattached | Cannot be detached like EBS |

## 3. What happens when an EC2 instance stops?

- EBS volume data remains محفوظ.
- Instance Store data is lost.
- The EC2 instance can be started again.

## 4. EBS Availability Zone Limitation

EBS volumes are specific to an Availability Zone.

Example:

- EC2 Instance A: ap-south-1a
- EBS Volume: ap-south-1a
- EC2 Instance B: ap-south-1b

We cannot directly attach the volume from ap-south-1a to Instance B in ap-south-1b.

### Solution: Snapshot-based recovery

1. Create a snapshot of the original EBS volume.
2. Select the snapshot.
3. Create a new EBS volume.
4. Choose the target Availability Zone (ap-south-1b).
5. Attach the new volume to EC2 Instance B.

## 5. EBS Snapshot vs AMI

### EBS Snapshot
- Point-in-time backup of an EBS volume.
- Used to restore volume data.
- Can create a new EBS volume from a snapshot.
- Incremental after the initial snapshot.

### AMI (Amazon Machine Image)
- Template used to launch EC2 instances.
- Contains information about the operating system, installed applications and configuration.
- Can be used to launch replacement EC2 instances.

## 6. Recovering a Deleted EBS Volume

If an EBS volume is accidentally deleted:

1. Open AWS EC2 Console.
2. Navigate to Snapshots.
3. Find the required backup snapshot.
4. Select Create Volume.
5. Choose the required Availability Zone.
6. Attach the new volume to an EC2 instance.
7. Mount the filesystem and verify the recovered data.

**Important:** Recovery requires a suitable snapshot or another backup created before deletion.

## 7. Linux Storage Troubleshooting Commands

| Command | Purpose |
|---|---|
| `lsblk` | Lists block devices |
| `df -h` | Shows filesystem disk usage |
| `du -sh` | Shows directory size |
| `mount` | Shows mounted filesystems |
| `findmnt` | Displays mount information |
| `blkid` | Displays filesystem UUID and type |

## 8. Interview Questions

**Q1. What is EBS?**

EBS is persistent block-level storage that can be attached to EC2 instances.

**Q2. What is the difference between EBS and Instance Store?**

EBS provides persistent storage, whereas Instance Store provides temporary storage.

**Q3. Can we attach an EBS volume across different Availability Zones?**

No. We need to create a snapshot and restore it as a new volume in the target Availability Zone.

**Q4. What is the difference between Snapshot and AMI?**

A snapshot backs up an EBS volume, while an AMI is a template for launching EC2 instances.

**Q5. How can we recover a deleted EBS volume?**

We can create a new volume from a previously created snapshot and attach it to an EC2 instance.

---

## 9. Key Learnings

- EBS provides persistent block storage.
- Instance Store is temporary storage.
- EBS volumes are Availability Zone-specific.
- Snapshots help with backup and recovery.
- AMIs help launch replacement EC2 instances.
- Linux storage commands help troubleshoot volumes and filesystems.

**Practice Type:** Self-study / Interview Preparation

**Repository:** aws-cloud-practice

**Folder:** ebs
