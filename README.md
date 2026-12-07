# Activity-audit
NAME:PRAVALIKA H


REG NO: 212225230215


Exp Auditing Cloud Activity Using AWS CloudTrail
Aim
To enable and analyze AWS CloudTrail logs to audit user and resource activities in a cloud environment.

Requirements
AWS Console access CloudTrail service enabled S3 bucket (for storing logs) IAM permissions to view audit logs

Procedure
Step 1: Enable CloudTrail Go to CloudTrail from AWS Console Click Trails > Create trail Name: CloudAuditTrail Apply trail to all regions Log events:

Management events: Read & Write Data events: S3, Lambda (optional) Create or select an S3 bucket for log storage Enable CloudWatch Logs integration (optional) Step 2: Review Event History Go to Event history Filter events by:

Username (IAM role or user) Event name (e.g., CreateBucket, TerminateInstances) Date/Time Resource type (e.g., S3, EC2) Step 3: Download or Export Logs Use the Download CSV option to export logs Analyze logs in Excel/Sheets for reporting

Output:
<img width="1064" height="868" alt="image" src="https://github.com/user-attachments/assets/ecb92d59-5943-4590-a7b4-0fa2df80eb6d" />


<img width="1064" height="868" alt="image" src="https://github.com/user-attachments/assets/14c71ea2-0fc1-4229-9517-ee2b2df6e663" />

Result:
All AWS user activities, including volume creation, deletion, and permission changes, were successfully audited using CloudTrail.
