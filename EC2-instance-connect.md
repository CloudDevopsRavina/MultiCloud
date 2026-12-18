RCA – AWS EC2 Instance Connect Failure
1. Issue Description

We were unable to establish an SSH connection to the EC2 instance using the AWS Console's browser-based EC2 Instance Connect feature.

The EC2 instance was running Amazon Linux 2023 with the following configuration:

AMI: Amazon Linux 2023
Region: Asia Pacific (Sydney – ap-southeast-2)
SSH Port: 22
Username: ec2-user

Error Message:

text
Failed to connect to your instance.

Error establishing SSH connection to your instance. Try again later.

2. Impact
Browser-based EC2 Instance Connect was unsuccessful.
SSH connectivity through Command Prompt, PuTTY and MobaXterm was working successfully.
The EC2 instance remained accessible through alternative SSH clients.
No complete loss of SSH connectivity to the instance occurred.
3. Root Cause Analysis

The EC2 security group's inbound rules allowed SSH (TCP port 22) only from our public IP address.

However, browser-based EC2 Instance Connect uses AWS-managed service IP ranges to establish SSH connectivity to the instance.

Since the security group did not include the AWS EC2 Instance Connect service IP range, the connection initiated through the AWS Console was not permitted.

Root Cause: Missing AWS EC2 Instance Connect regional prefix list in the EC2 security group's inbound rules.

4. Resolution

Identified the AWS-managed prefix list for EC2 Instance Connect in the Sydney region.

The prefix list can be referenced directly in the EC2 security group's inbound rules to allow SSH traffic originating from the EC2 Instance Connect service.

AWS Prefix List Details
Parameter	Value
Prefix List Name	com.amazonaws.ap-southeast-2.ec2-instance-connect
Prefix List ID	pl-0e1bc5673b8a57acc
Region	ap-southeast-2 (Sydney)
Address Family	IPv4
Owner	AWS
State	Create-complete
Security Group Configuration

The following inbound rules are required for the respective connection methods:

Type	Protocol	Port	Source
SSH	TCP	22	My Public IP
SSH	TCP	22	AWS EC2 Instance Connect Prefix List
Steps to Configure
Navigate to AWS Console → EC2 → Security Groups.
Select the security group associated with the EC2 instance.
Navigate to Inbound Rules → Edit Inbound Rules.
Click Add Rule.
Select SSH as the rule type.
Set the port to 22.
Select the AWS-managed EC2 Instance Connect prefix list as the source.
Select the regional prefix list:
text
com.amazonaws.ap-southeast-2.ec2-instance-connect

Save the inbound rules.
Navigate to EC2 → Instances → Connect → EC2 Instance Connect and retry the connection.
5. Note on AWS-Managed Prefix Lists

AWS provides and maintains regional managed prefix lists for EC2 Instance Connect.

Key Points:

AWS automatically provides these managed prefix lists.
Prefix lists contain AWS-managed IP address ranges.
Each AWS region has its own regional prefix list.
Prefix list IDs are unique identifiers assigned by AWS.
Prefix list IDs can be referenced directly in security group inbound rules.
AWS automatically maintains the underlying IP ranges, eliminating the need to manually update individual IP addresses.
Prefix lists do not need to be created manually.
What is a Prefix List ID?

A prefix list ID is a unique identifier assigned by AWS to identify a particular managed prefix list.

Example:

text
pl-0e1bc5673b8a57acc


Here:

pl represents Prefix List.
The remaining characters represent the unique identifier assigned by AWS.

Instead of manually adding multiple IP addresses to security group rules, we can reference the prefix list ID.

Regional Prefix List Naming Convention

The naming convention is:

text
com.amazonaws.<region>.ec2-instance-connect


Examples:

AWS Region	Prefix List Name
Mumbai	com.amazonaws.ap-south-1.ec2-instance-connect
Sydney	com.amazonaws.ap-southeast-2.ec2-instance-connect
Singapore	com.amazonaws.ap-southeast-1.ec2-instance-connect
N. Virginia	com.amazonaws.us-east-1.ec2-instance-connect

Important: Prefix list IDs differ between AWS regions. Always select the prefix list corresponding to the region where the EC2 instance is running.

6. Preventive Actions
Ensure the appropriate regional EC2 Instance Connect prefix list is included in security group rules when browser-based SSH access is required.
Follow the principle of least privilege when configuring inbound SSH access.
Retain existing administrative SSH access rules only where required.
Verify IAM permissions, including ec2-instance-connect:SendSSHPublicKey.
Verify the EC2 Instance Connect agent and SSH configuration if connectivity issues persist.
Validate browser-based connectivity after making security group changes.
7. Conclusion

The issue was identified as a security group source configuration mismatch between direct SSH access and browser-based EC2 Instance Connect.

Direct SSH connections from Command Prompt, PuTTY and MobaXterm were successful because the public IP address was already permitted in the security group.

Browser-based EC2 Instance Connect required the appropriate AWS-managed regional prefix list to be included as an additional inbound SSH source.

Final Status: Browser-based connectivity must be validated after applying the security group change.

Reference: AWS Documentation – EC2 Instance Connect
