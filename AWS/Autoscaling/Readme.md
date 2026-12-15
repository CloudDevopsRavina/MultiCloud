AWS EC2 Auto Scaling Group (ASG) – Complete Interview Notes

Experience Level: 5 Years
Domain: AWS Cloud / DevOps / Cloud Infrastructure
Topic: EC2 Auto Scaling Group
Difficulty: Intermediate to Advanced

1. What is Auto Scaling Group (ASG)?

Amazon EC2 Auto Scaling Group (ASG) is an AWS service that automatically manages a group of EC2 instances based on application demand.

It automatically increases or decreases the number of EC2 instances according to configured scaling policies.

Main objectives
High Availability.
Fault Tolerance.
Automatic scaling.
Cost Optimization.
Improved Application Performance.
Automatic replacement of unhealthy EC2 instances.
Maintaining the required number of EC2 instances.
Real-time example

Consider an e-commerce application running on AWS.

During normal business hours:

Application traffic is low.
Only 2 EC2 instances are required.

During a festival sale:

Traffic increases significantly.
CPU utilization reaches 80%.
Auto Scaling Group launches additional EC2 instances.
The application now runs on 6 EC2 instances.

After the festival sale:

Traffic decreases.
ASG terminates unnecessary instances.
The application returns to 2 EC2 instances.

This process is called:

Scale Out: Increasing EC2 instances.
Scale In: Decreasing EC2 instances.
2. AWS Auto Scaling Architecture

A typical production architecture looks like this:

text
                    Internet
                       |
                       |
                Route 53 (DNS)
                       |
                       |
               Application Load
                  Balancer
                       |
             ---------------------
             |                   |
          AZ-1                  AZ-2
             |                   |
       Private Subnet       Private Subnet
             |                   |
        EC2 Instance        EC2 Instance
             |                   |
             ---------------------
                       |
               Auto Scaling Group
                       |
               CloudWatch Metrics
                       |
               Scaling Policies
                       |
             Scale Out / Scale In

Architecture explanation
Route 53 receives DNS requests.
Application Load Balancer distributes incoming traffic.
EC2 instances process application requests.
Auto Scaling Group manages EC2 instance capacity.
CloudWatch monitors CPU utilization and other metrics.
Scaling policies decide whether to add or remove instances.
ASG maintains the configured capacity.
3. Important Components of Auto Scaling Group

There are five important components.

3.1 Launch Template

A Launch Template defines how an EC2 instance should be launched.

It contains:

AMI ID.
Instance Type.
Key Pair.
Security Groups.
IAM Instance Profile.
EBS Volume Configuration.
User Data.
Network Configuration.
Instance Metadata Options.

Example:

text
Launch Template
      |
      |---- AMI: Amazon Linux 2023
      |---- Instance Type: t3.medium
      |---- Security Group: Web-SG
      |---- IAM Role: EC2-Role
      |---- User Data: Install Application
      |---- EBS: 20 GB

Interview Question: What is the difference between Launch Template and Launch Configuration?
Launch Template	Launch Configuration
Newer AWS feature	Older AWS feature
Supports versioning	Does not support versioning
Supports mixed instance policies	Does not support equivalent flexibility
Supports advanced launch options	Limited options
Recommended by AWS	Legacy approach

Interview Answer: Launch Template is preferred because it supports versioning, flexible instance configurations, and advanced EC2 launch capabilities.

3.2 Auto Scaling Group

An Auto Scaling Group manages a collection of EC2 instances.

Important configurations:

Configuration	Description
Minimum Size	Minimum number of EC2 instances
Desired Capacity	Target number of EC2 instances
Maximum Size	Maximum number of EC2 instances
Availability Zones	Zones where instances can launch
Health Check Type	EC2 or ELB
Health Check Grace Period	Time allowed for instance initialization
Scaling Policies	Rules for scaling
Example
text
Minimum Capacity = 2
Desired Capacity = 2
Maximum Capacity = 10


If traffic increases, ASG can increase capacity from 2 to 5.

If traffic decreases, ASG can reduce capacity from 5 to 2.

Important: Desired capacity is the target capacity, not a guaranteed count when instances cannot launch due to quotas, insufficient capacity, or configuration errors.

3.3 Availability Zones

ASG can distribute EC2 instances across multiple Availability Zones.

Example:

text
AWS Region: ap-south-1

            Auto Scaling Group
                    |
          ---------------------
          |                   |
         AZ-1                AZ-2
          |                   |
       EC2-1                EC2-3
       EC2-2                EC2-4


Benefits:

High Availability.
Fault Tolerance.
Better workload distribution.
Reduced dependency on one Availability Zone.

Best Practice: For production workloads, configure ASG across multiple Availability Zones.

3.4 Health Checks

ASG uses health checks to identify unhealthy instances.

Two important health check types:

EC2 Health Check

Checks EC2 instance status.

It identifies issues such as:

Instance status check failure.
System status check failure.
ELB Health Check

Checks the health of an instance through the associated load balancer's target group.

Example:

text
ASG contains 4 EC2 instances.

EC2-1 = Healthy
EC2-2 = Healthy
EC2-3 = Unhealthy
EC2-4 = Healthy

ASG detects unhealthy EC2-3.

ASG terminates EC2-3.
ASG launches a replacement instance.

New capacity = 4 EC2 instances.


Important Interview Point:

EC2 health checks verify infrastructure health. ELB health checks can additionally identify application-level health issues through configured health check endpoints.

3.5 Scaling Policies

Scaling policies define when ASG should increase or decrease the number of EC2 instances.

AWS supports several scaling approaches.

4. Types of Auto Scaling Policies
4.1 Target Tracking Scaling

Target Tracking Scaling automatically maintains a target metric value.

Example:

text
Target CPU Utilization = 60%

Current CPU = 80%
       |
       |
ASG increases EC2 instances
       |
       |
CPU utilization decreases

Target CPU = 60%


Common metrics:

Average CPU Utilization.
Average Network In.
Average Network Out.
ALB Request Count Per Target.

Real-time example:

If average CPU utilization exceeds the target, ASG adds EC2 instances.

When CPU utilization decreases, ASG scales in.

Interview Point: Target Tracking is commonly used because AWS manages the scaling adjustments to maintain the configured target.

4.2 Step Scaling

Step Scaling increases or decreases capacity based on different CloudWatch alarm ranges.

Example:

CPU Utilization	Scaling Action
50%–60%	Add 1 instance
60%–75%	Add 2 instances
Above 75%	Add 3 instances

It provides more control over scaling adjustments.

4.3 Simple Scaling

Simple Scaling uses CloudWatch alarms to trigger a predefined scaling adjustment.

Example:

text
CPU > 70%
     |
CloudWatch Alarm
     |
Simple Scaling Policy
     |
Add 2 EC2 Instances


Simple Scaling generally uses cooldown periods between scaling activities.

4.4 Scheduled Scaling

Scheduled Scaling increases or decreases capacity according to a predefined schedule.

Example:

text
Morning 8 AM  -> Increase instances to 8

Evening 8 PM  -> Decrease instances to 4

Night 11 PM   -> Decrease instances to 2


Useful for:

Banking applications.
Business applications.
E-commerce applications.
Workloads with predictable traffic.
4.5 Predictive Scaling

Predictive Scaling uses historical workload patterns to forecast future demand.

Example:

If application traffic regularly increases every weekday morning, AWS can forecast the demand and scale capacity ahead of time.

Useful for predictable recurring traffic patterns.

5. Difference Between Scale Out and Scale In
Scale Out	Scale In
Adds EC2 instances	Removes EC2 instances
Used when traffic increases	Used when traffic decreases
Increases capacity	Decreases capacity
Helps handle high demand	Helps reduce cost

Example:

text
Normal Traffic:
2 EC2 Instances

High Traffic:
6 EC2 Instances

Low Traffic:
2 EC2 Instances

6. Important ASG Concepts for 5 Years Experience
6.1 Cooldown Period

Cooldown is a period used by Simple Scaling to prevent additional scaling activities immediately after a scaling action.

It allows the previous scaling activity to have an effect before another simple scaling action is initiated.

Note: Cooldown is not a universal delay for every scaling policy. Target Tracking and Step Scaling use their own behavior and instance warmup settings.

6.2 Instance Warmup

Instance Warmup is the time required for a newly launched EC2 instance to become ready and contribute useful metrics.

Example:

text
New EC2 instance launched.

Application installation: 2 minutes.
Application startup: 1 minute.
Health check stabilization: 1 minute.

Configured warmup: 300 seconds.


This helps prevent scaling decisions based on incomplete or misleading metrics from newly launched instances.

6.3 Lifecycle Hooks

Lifecycle Hooks allow you to perform custom actions during instance launch or termination.

Two lifecycle states:

Pending:Wait
Terminating:Wait

Example:

During instance termination:

Remove the instance from application processing.
Complete required cleanup.
Upload logs to S3.
Complete application shutdown.
Allow termination to proceed.

Useful for graceful shutdown and application cleanup.

6.4 Instance Refresh

Instance Refresh is used to gradually replace EC2 instances in an Auto Scaling Group.

Example:

You have 10 EC2 instances running an old AMI.

You create a new Launch Template version with an updated AMI.

Instance Refresh gradually replaces the existing instances with new instances.

Benefits:

Application updates.
OS patching.
AMI updates.
Controlled instance replacement.
6.5 Mixed Instances Policy

Mixed Instances Policy allows ASG to launch different EC2 instance types and purchasing options.

Example:

text
Auto Scaling Group

On-Demand Instances:
2

Spot Instances:
4

Total:
6


Benefits:

Cost optimization.
Better capacity flexibility.
Reduced dependence on one instance type.

Interview Point: Spot Instances can be interrupted by AWS. Applications must tolerate interruption, and appropriate On-Demand capacity should be maintained for critical workloads.

6.6 Termination Policies

Termination policies determine which instances ASG selects for termination during scale-in or replacement activities.

Common policies include:

Default.
OldestInstance.
NewestInstance.
OldestLaunchTemplate.
ClosestToNextInstanceHour (legacy behavior; no longer relevant to the newer per-second billing model).

The default termination policy considers Availability Zone balancing and launch configuration or template age, among other factors.

7. Auto Scaling Group Integration with ALB

This is a very important production architecture topic.

text
                  Internet
                     |
                     |
               Application
               Load Balancer
                     |
          -----------------------
          |          |          |
        EC2-1      EC2-2      EC2-3
          |          |          |
          -----------------------
                     |
               Target Group
                     |
               Auto Scaling
                   Group
                     |
                 CloudWatch
                     |
               Scaling Policy

How does it work?
Users send requests to ALB.
ALB forwards traffic to healthy targets.
ASG manages EC2 instances.
Newly launched instances are registered with the target group.
Load balancer health checks determine target availability.
Unhealthy instances can be replaced by ASG when ELB health checks are enabled.
Scaling policies increase or decrease the number of EC2 instances.

Important: ASG manages EC2 instance capacity, while ALB distributes application traffic.

8. Important AWS CLI Commands
8.1 Describe Auto Scaling Groups
bash
aws autoscaling describe-auto-scaling-groups

8.2 Describe Scaling Activities
bash
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name my-asg

8.3 Update Desired Capacity
bash
aws autoscaling set-desired-capacity \
  --auto-scaling-group-name my-asg \
  --desired-capacity 4

8.4 Update Minimum and Maximum Capacity
bash
aws autoscaling update-auto-scaling-group \
  --auto-scaling-group-name my-asg \
  --min-size 2 \
  --max-size 10

8.5 List EC2 Instances
bash
aws ec2 describe-instances

8.6 Describe Launch Templates
bash
aws ec2 describe-launch-templates

8.7 Describe Scaling Policies
bash
aws autoscaling describe-policies \
  --auto-scaling-group-name my-asg

8.8 Suspend Scaling Processes
bash
aws autoscaling suspend-processes \
  --auto-scaling-group-name my-asg


Important: Suspending scaling processes affects automated capacity management. Use it only when necessary and with an appropriate operational plan.

9. Terraform Example – AWS Auto Scaling Group

Below is a simplified Terraform example.

hcl
resource "aws_launch_template" "app" {
  name_prefix   = "app-template"
  image_id      = "ami-xxxxxxxx"
  instance_type = "t3.medium"

  vpc_security_group_ids = [
    aws_security_group.app.id
  ]

  user_data = base64encode(<<-EOF
    #!/bin/bash
    echo "Application starting"
  EOF
  )
}

resource "aws_autoscaling_group" "app" {
  name                = "app-asg"
  min_size            = 2
  desired_capacity    = 2
  max_size            = 10

  vpc_zone_identifier = [
    aws_subnet.private_1.id,
    aws_subnet.private_2.id
  ]

  launch_template {
    id      = aws_launch_template.app.id
    version = "$Latest"
  }

  health_check_type         = "ELB"
  health_check_grace_period = 300
}

Terraform explanation
aws_launch_template: Defines EC2 launch configuration.
aws_autoscaling_group: Creates the Auto Scaling Group.
min_size: Minimum number of instances.
desired_capacity: Target number of instances.
max_size: Maximum number of instances.
vpc_zone_identifier: Subnets across Availability Zones.
launch_template: References the EC2 Launch Template.
health_check_type: Enables ELB-based health checking.

For a complete production deployment, configure the load balancer, target group, scaling policies, IAM permissions, and monitoring separately.

10. Top 10 AWS Auto Scaling Scenario-Based Interview Questions and Answers

These questions are designed for a Cloud/DevOps Engineer with approximately 5 years of experience.

Scenario 1: CPU Utilization Reaches 90%, But ASG Does Not Launch New EC2 Instances. How Will You Troubleshoot?

Answer:

First, I will check whether the Auto Scaling Group has a scaling policy configured.

My troubleshooting approach:

Check CloudWatch CPU utilization metrics.
Verify whether the CloudWatch alarm is triggered.
Check whether the scaling policy is attached to the ASG.
Verify minimum, desired, and maximum capacity.
Check whether ASG has already reached maximum capacity.
Check cooldown and instance warmup behavior.
Check ASG Activity History.
Verify EC2 service quotas and subnet IP availability.

Important: High CPU utilization alone does not guarantee scaling. A valid scaling policy must be configured and its metric conditions must be met.

Scenario 2: ASG Has Minimum 2, Desired 4, Maximum 10. But Only 2 EC2 Instances Are Running. What Could Be the Reason?

Answer:

I will check the ASG Activity History and EC2 launch failures.

Possible reasons:

EC2 service quota exceeded.
Insufficient EC2 instance capacity.
Invalid AMI ID.
Incorrect Launch Template configuration.
Missing IAM permissions.
Insufficient subnet IP addresses.
Invalid security group configuration.
Availability Zone capacity limitations.

Troubleshooting:

bash
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name my-asg


This command helps identify why instances are failing to launch.

Scenario 3: EC2 Instances Are Continuously Terminating and Launching. What Could Be the Reason?

Answer:

This is commonly known as an instance replacement loop.

Possible reasons:

EC2 status check failures.
ELB health check failures.
Application not starting properly.
Incorrect health check endpoint.
User Data script failure.
Application startup taking longer than expected.
Incorrect health check grace period.

Troubleshooting:

Check ASG Activity History.
Check EC2 system and instance status checks.
Check target group health.
Check application logs.
Check cloud-init logs.
Validate the health check endpoint.

For Amazon Linux, I will check:

bash
sudo cat /var/log/cloud-init-output.log


I will also validate the application startup and health check configuration.

Scenario 4: One Availability Zone Goes Down. What Happens to ASG?

Answer:

Suppose ASG is configured across two Availability Zones.

text
AZ-1: 2 EC2 Instances
AZ-2: 2 EC2 Instances


If AZ-1 becomes unavailable:

Instances in AZ-1 may become unhealthy.
The load balancer stops routing traffic to unhealthy targets.
ASG attempts to maintain desired capacity using healthy Availability Zones.
New instances can launch in healthy zones if capacity is available.
Application traffic continues through healthy instances.

Important: Multi-AZ deployment improves availability, but the application must also support failover and have enough remaining capacity.

Scenario 5: Traffic Suddenly Increases, But New EC2 Instances Take 5 Minutes to Launch. How Will You Handle This?

Answer:

I will implement a combination of proactive and reactive scaling.

Possible solutions:

Configure Scheduled Scaling for predictable traffic.
Use Predictive Scaling for recurring traffic patterns.
Configure Target Tracking Scaling.
Maintain sufficient minimum capacity.
Optimize the AMI to reduce boot time.
Use preconfigured application images.
Optimize User Data scripts.
Configure suitable instance warmup.

For sudden traffic spikes, I may also use ALB, CloudFront caching, and application-level caching to reduce the load on EC2 instances.

Scenario 6: During Scale-In, An EC2 Instance Is Terminated While It Is Processing User Requests. How Will You Prevent This?

Answer:

I will implement graceful termination using Lifecycle Hooks and load balancer connection draining.

Steps:

Configure an appropriate ALB deregistration delay.
Use ASG termination lifecycle hooks.
Put the instance into a termination wait state.
Stop accepting new application requests.
Allow existing requests to finish.
Complete required cleanup operations.
Complete the lifecycle action.
Allow the instance to terminate.

This reduces the possibility of interrupted user requests.

Scenario 7: How Will You Perform Zero-Downtime Deployment When EC2 Instances Are Managed by ASG?

Answer:

I will use an updated Launch Template and Instance Refresh or a Blue-Green deployment strategy.

Instance Refresh approach
Build a new AMI with the updated application.
Create a new Launch Template version.
Configure Instance Refresh.
Define minimum healthy percentage.
Gradually replace existing EC2 instances.
Verify application health through ALB.
Monitor CloudWatch metrics.
Complete the rollout.
Blue-Green approach
Blue environment runs the existing application.
Green environment runs the new application.
Validate the Green environment.
Shift traffic to Green.
Retain Blue temporarily for rollback.
Scenario 8: ASG Is Launching Too Many EC2 Instances and Increasing AWS Costs. How Will You Optimize It?

Answer:

I will review scaling policies and workload metrics.

My approach:

Check CPU and memory utilization patterns.
Review scaling thresholds.
Check whether scaling policies are too aggressive.
Configure appropriate instance warmup.
Review minimum and maximum capacity.
Use Scheduled Scaling for predictable workloads.
Consider Mixed Instances Policy.
Use Spot Instances for interruption-tolerant workloads.
Right-size EC2 instances.
Review CloudWatch metrics and scaling activity history.

The goal is to maintain application performance without unnecessary infrastructure costs.

Scenario 9: ASG Shows All EC2 Instances as Healthy, But Users Are Unable to Access the Application. What Will You Check?

Answer:

EC2 health does not necessarily mean the application is working correctly.

I will troubleshoot the complete application request path.

Check ALB listener configuration.
Check target group health.
Verify application health check path.
Check Security Groups.
Verify NACL rules.
Check application process status.
Check application logs.
Check DNS configuration in Route 53.
Verify network connectivity.
Check CloudWatch application and infrastructure metrics.

Important: Infrastructure health and application availability are different.

Scenario 10: You Need to Maintain 10 EC2 Instances Across 3 Availability Zones. How Will You Configure ASG?

Answer:

I will create an ASG across three Availability Zones.

Example:

text
Region: ap-south-1

Minimum Capacity = 10
Desired Capacity = 10
Maximum Capacity = 20

Availability Zones:
AZ-1
AZ-2
AZ-3


ASG will distribute instances across the configured Availability Zones as evenly as possible, subject to available capacity and scaling behavior.

Expected distribution:

text
AZ-1 = 4 Instances
AZ-2 = 3 Instances
AZ-3 = 3 Instances


I will also:

Configure an ALB across the Availability Zones.
Attach the target group to ASG.
Enable ELB health checks.
Configure CloudWatch alarms.
Configure appropriate scaling policies.
Monitor ASG Activity History.

Important: ASG generally balances instances across configured AZs, but exact placement can vary due to capacity and Availability Zone rebalancing.

11. Important ASG Best Practices for Production
Always use Launch Templates instead of Launch Configurations for new deployments.
Configure multiple Availability Zones.
Use private subnets for application EC2 instances where appropriate.
Place an ALB in front of application instances.
Enable ELB health checks when application health should trigger replacement.
Configure appropriate minimum and maximum capacities.
Use Target Tracking for common metric-based scaling.
Use Scheduled Scaling for predictable workloads.
Configure instance warmup based on actual application startup time.
Use Lifecycle Hooks for graceful termination.
Use Instance Refresh for controlled instance replacement.
Use CloudWatch dashboards and alarms.
Use IAM roles instead of hardcoded AWS credentials.
Use Systems Manager for secure instance management.
Use Mixed Instances Policies where appropriate.
Regularly review EC2 service quotas.
Monitor subnet IP capacity.
Ensure application sessions and user data are not dependent on an individual EC2 instance.
12. Important AWS Auto Scaling Interview Questions – Quick Revision
No.	Question
1	What is Auto Scaling Group?
2	What is the difference between Scale Out and Scale In?
3	What is Launch Template?
4	Difference between Launch Template and Launch Configuration?
5	What is Desired Capacity?
6	What is Minimum and Maximum Capacity?
7	What is Target Tracking Scaling?
8	What is Step Scaling?
9	What is Simple Scaling?
10	What is Scheduled Scaling?
11	What is Predictive Scaling?
12	What is Instance Warmup?
13	What is Cooldown Period?
14	What is Lifecycle Hook?
15	What is Instance Refresh?
16	What is Mixed Instances Policy?
17	What are EC2 and ELB Health Checks?
18	How does ASG work with ALB?
19	What happens when an AZ goes down?
20	How do you troubleshoot failed EC2 launches?
13. Important AWS Official Documentation
Amazon EC2 Auto Scaling
Launch Templates
Target Tracking Scaling Policies
Step Scaling Policies
Lifecycle Hooks
Instance Refresh
Mixed Instances Policy
14. Final Interview Preparation Advice

For a candidate with 5 years of AWS experience, focus on these five areas:

Concepts: Understand ASG architecture, scaling policies, health checks, lifecycle hooks, and Instance Refresh.
Implementation: Be able to create ASG using AWS Console, CLI, and Terraform.
Troubleshooting: Understand why instances fail to launch, why unhealthy instances are replaced, and why scaling does not happen.
Production Architecture: Explain ASG integration with ALB, CloudWatch, VPC, and multiple Availability Zones.
Real-time Experience: Be prepared to explain one actual production scenario involving traffic spikes, automatic scaling, cost optimization, or application availability.

Golden Interview Tip:

Don't just say:

"We configured Auto Scaling Group with minimum 2 and maximum 10 instances."

Instead, explain:

"We implemented an EC2 Auto Scaling Group across multiple Availability Zones and integrated it with an Application Load Balancer. We configured Target Tracking based on average CPU utilization, maintained minimum application capacity, and enabled ELB health checks to replace unhealthy instances. We also used CloudWatch alarms to monitor scaling activities and Instance Refresh to deploy updated AMIs with minimal service disruption."

This demonstrates architecture knowledge, implementation experience, and production troubleshooting skills.
