RCA – AWS EC2 Instance Connect Failure
1. Issue Description

We were unable to establish an SSH connection to the EC2 instance using the AWS Console's browser-based EC2 Instance Connect feature.

The EC2 instance was running Amazon Linux 2023 with the following configuration:

AMI: Amazon Linux 2023
Region: Asia Pacific (Sydney – ap-southeast-2)
SSH Port: 22
Username: ec2-user

The AWS Console displayed the following error:

"Failed to connect to your instance – Error establishing SSH connection to your instance. Try again later."

2. Impact
Browser-based EC2 Instance Connect was unsuccessful.
SSH connectivity through Command Prompt, PuTTY and MobaXterm was working successfully.
The EC2 instance remained accessible through alternative SSH clients.
3. Root Cause

The EC2 security group's inbound rules allowed SSH (TCP port 22) only from our public IP address.

However, browser-based EC2 Instance Connect uses AWS-managed service IP ranges to establish SSH connectivity to the instance.

Since the security group did not include the AWS EC2 Instance Connect service IP range, the connection initiated through the AWS Console was not permitted.

4. Resolution

Identified the AWS-managed prefix list for EC2 Instance Connect in the Sydney region and added it as an additional source in the EC2 security group's inbound rules.

Prefix List Details:

Parameter	Value
Prefix List Name	com.amazonaws.ap-southeast-2.ec2-instance-connect
Prefix List ID	pl-0e1bc5673b8a57acc
Region	ap-southeast-2 (Sydney)
Address Family	IPv4
Owner	AWS
State	Create-complete

Updated Security Group Configuration:

Type	Protocol	Port	Source
SSH	TCP	22	My IP
SSH	TCP	22	AWS EC2 Instance Connect Prefix List
5. Note on AWS-Managed Prefix Lists

AWS provides and maintains regional managed prefix lists for EC2 Instance Connect.

Prefix lists contain AWS-managed IP address ranges.
Each AWS region has its own regional prefix list.
Prefix list IDs are unique identifiers assigned by AWS.
The prefix list ID can be referenced directly in security group inbound rules.
AWS automatically maintains the underlying IP ranges, eliminating the need to manually update individual IP addresses.

Important: The prefix list is provided and maintained by AWS. It does not need to be created manually. However, it must be explicitly referenced in the security group's inbound rules when required.

6. Preventive Action
Ensure the appropriate regional EC2 Instance Connect prefix list is included in security group rules when browser-based SSH access is required.
Follow the principle of least privilege when configuring inbound SSH access.
Retain existing administrative SSH access rules only where required.
Verify IAM permissions and EC2 Instance Connect agent configuration if connectivity issues persist.
7. Conclusion

The issue was identified as a security group source configuration mismatch between direct SSH access and browser-based EC2 Instance Connect.

The appropriate AWS-managed regional prefix list was identified for the Sydney region to address the missing source authorization.

Status: Configuration change identified; final browser-based connectivity should be validated after applying the inbound rule.
