# Exercise 6: EBS Encryption Using AWS KMS

## Objective
To understand how to create an encrypted EBS volume from an unencrypted snapshot using AWS Key Management Service (KMS).

## Concepts Covered
- Amazon EBS Encryption
- EBS Snapshots
- AWS Key Management Service (KMS)
- Encryption at Rest
- Data Security

## Practical Workflow
1. Identify an unencrypted EBS volume.
2. Create a snapshot of that volume.
3. Copy the snapshot and enable encryption using an appropriate KMS key.
4. Wait for the encrypted snapshot copy to complete.
5. Create a new EBS volume from the encrypted snapshot.
6. Verify that encryption is enabled for the new volume.

## Key Learning
- EBS encryption protects data at rest.
- AWS KMS manages encryption keys.
- An unencrypted snapshot can be copied with encryption enabled.
- Volumes created from an encrypted snapshot are encrypted.
- Encryption can help meet data security and compliance requirements.

## Interview Question

**How can you encrypt an existing unencrypted EBS volume?**

Create a snapshot of the unencrypted volume, copy the snapshot with encryption enabled using a KMS key, and create a new encrypted volume from the copied snapshot.

## Learning Outcome
Understood how to use AWS KMS and encrypted snapshots to create encrypted EBS volumes.
