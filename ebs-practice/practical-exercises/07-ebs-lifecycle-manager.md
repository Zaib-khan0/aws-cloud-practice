# Exercise 7: Automating EBS Snapshots with Data Lifecycle Manager

## Objective
To understand how to automate EBS snapshot creation and retention using Amazon Data Lifecycle Manager (DLM).

## Concepts Covered
- Amazon EBS Snapshots
- Data Lifecycle Manager (DLM)
- Snapshot Automation
- Backup Scheduling
- Retention Policy

## Practical Workflow
1. Open Amazon Data Lifecycle Manager in the AWS Console.
2. Create a lifecycle policy for EBS snapshots.
3. Configure the target resources using appropriate tags.
4. Set the snapshot creation schedule to daily.
5. Configure the retention policy to keep the latest seven snapshots.
6. Enable the lifecycle policy.
7. Verify the policy status and snapshot creation.

## Key Learning
- DLM automates EBS snapshot creation.
- Tags can be used to identify resources targeted by a lifecycle policy.
- Schedules define when snapshots are created.
- Retention policies control how many snapshots are retained.
- Automated backups reduce manual effort and support disaster recovery.

## Interview Question

**How can you automate EBS snapshot backups in AWS?**

Use Amazon Data Lifecycle Manager to create a lifecycle policy that defines the target volumes, snapshot schedule, and retention rules.

## Learning Outcome
Understood how to automate daily EBS snapshots and manage retention using Data Lifecycle Manager.
