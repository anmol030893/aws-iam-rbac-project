# AWS IAM RBAC Simulation: EC2 & S3

“Hands-on AWS Cloud Security project demonstrating IAM roles,role-based access control (RBAC) in AWS, S3 bucket permissions, CloudTrail auditing, and policy simulation for allowed and denied actions. Entry-level portfolio project for cloud/cybersecurity learning and showcase.”

# Project 2: Cloud Security Hands-On Demo

Key objectives:

- Manage EC2 instances with restricted permissions
- Provide read-only access to S3 bucket objects
- Verify allowed and denied actions using **IAM Policy Simulator**


## Steps Completed

### Create S3 Bucket and IAM Roles
- Created S3 bucket: `project2-demo-bucket-anmol-chopra-19930803`
- Created a test EC2 instance. 
- Created IAM roles:
  - `S3ReadRole_Project2` → read-only access to the bucket
  - `EC2StartStopRole_Project2` → start/stop EC2 instances
- Attached policies using JSON files in `JSON-Files/`

###  Role Assumption and Action Verification
- Switched roles to test permissions:
  - `S3ReadRole_Project2` → verified `GetObject` and `ListBucket` allowed
  - `EC2StartStopRole_Project2` → verified `StartInstances` and `StopInstances` allowed
- Recorded audit evidence for each action

### : IAM Policy Simulation
- Simulated allowed vs denied actions:
  - **Allowed:** `GetObject`, `StartInstances`, `StopInstances`,'DescribeInstances'
  - **Denied:** `DeleteObject` (demonstrating least privilege), 'TerminateInstances'
- Screenshots saved in `IAM-Policy-Simulator/`
- Verified that IAM role policies enforce proper security controls

## Observations
- IAM roles successfully restricted permissions according to the principle of least privilege.
- CloudTrail captured all API actions for auditing purposes.
- Policy Simulator validated that read/write separation is correctly enforced.
- Allowed and denied behaviors provide hands-on practice for **role-based access control** in AWS.

## Files
- **JSON-Files/** → IAM policies used for roles
- **CloudTrail-Logs/** → screenshots of CloudTrail Log Info for Recording Audit Evidence
- **IAM-Policy-Simulation Results/** → screenshots showing allowed/denied actions
- **Testing IAM Roles** → Screenshots for checking if EC2 instances are running/stopping as per permissions and GetObject and     DeleteObject working as per permissions asisgned in respective roles

## Conclusion
This project demonstrates a beginner-to-intermediate level **cloud security workflow** in AWS. It shows practical understanding of:
- IAM roles and policies
- S3 bucket security
- CloudTrail auditing
- Policy simulation for allowed and denied actions


