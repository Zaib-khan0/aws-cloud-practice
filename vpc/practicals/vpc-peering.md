# AWS VPC Peering – Hands-on Practical

## Objective
To understand how two Amazon VPCs communicate privately using their private IP addresses through VPC Peering.

## Environment
- Cloud Provider: AWS
- Region: Asia Pacific (Sydney) – ap-southeast-2
- VPC A: zaib-learning-vpc
- VPC A CIDR: 10.0.0.0/16
- VPC B: zaib-peer-vpc
- VPC B CIDR: 10.1.0.0/16

## Steps Performed

1. Used the existing VPC named `zaib-learning-vpc`.
2. Created a temporary second VPC named `zaib-peer-vpc`.
3. Assigned a non-overlapping CIDR block `10.1.0.0/16` to VPC B.
4. Created a VPC Peering Connection between the two VPCs.
5. Accepted the peering request.
6. Verified that the peering connection status became Active.
7. Added a route to VPC A's route table for `10.1.0.0/16` through the peering connection.
8. Added a route to VPC B's route table for `10.0.0.0/16` through the peering connection.
9. Verified that both routes were Active.
10. Deleted the temporary peering connection and VPC B after completing the practical.

## Architecture

```text
+-----------------------+       +-----------------------+
|        VPC A          |       |        VPC B          |
|     10.0.0.0/16       |       |     10.1.0.0/16       |
|                       |       |                       |
|   Route to VPC B      |<----->|   Route to VPC A      |
|                       |       |                       |
+-----------------------+       +-----------------------+
              VPC Peering Connection
```

## Important Concepts

- VPC Peering enables private communication between two VPCs.
- VPC CIDR blocks must not overlap.
- Routes must be configured in both VPCs.
- VPC Peering is non-transitive.
- Security Groups and Network ACLs must also permit the required traffic.

## Practical Verification and Limitations

- Peering connection reached Active status.
- Both peering routes showed Active.
- No EC2 instances were launched, so actual EC2-to-EC2 connectivity was not tested.
- Temporary VPC B and the peering connection were deleted after the practical.
- Existing VPC A was preserved.

## Learning Outcome

I learned how to create and accept a VPC Peering connection, configure routes in both VPCs, and understand the networking requirements for private communication.
