AWS – Elastic Network Interface (ENI)
1. What is a Network Interface (ENI)?

ENI stands for Elastic Network Interface.

An ENI is a virtual network card attached to an EC2 instance that enables communication with other AWS resources and the internet through a VPC.

Real-world example: Just like a physical computer needs a Network Interface Card (NIC) to connect to a network, an EC2 instance uses an ENI for network connectivity.

2. What does an ENI contain?

An ENI can have the following networking components:

Private IPv4 Address: Used for communication within a VPC.
Public IPv4 Address: Used for communication over the internet when configured.
Elastic IP: A static public IPv4 address that can be associated with an ENI.
MAC Address: A unique hardware identifier assigned to the network interface.
Security Groups: Control inbound and outbound network traffic.
Subnet: An ENI belongs to a specific subnet within a VPC.
3. How does ENI work?
Launch an EC2 instance inside a VPC.
AWS automatically attaches a primary ENI to the instance.
The ENI provides network connectivity through its IP addresses.
Security Groups control the incoming and outgoing traffic.
The EC2 instance communicates with other AWS resources and external networks through the ENI.
4. Types of Network Interfaces

1. Primary Network Interface (eth0)

Automatically created and attached when an EC2 instance is launched.
Cannot be detached from the instance.
Provides the primary network connectivity.

2. Secondary Network Interface (eth1, eth2, etc.)

Additional ENIs can be attached to an EC2 instance.
Can be used to separate network traffic.
Can be detached and attached to another compatible EC2 instance, subject to AWS restrictions.
5. Why do we use Multiple ENIs?
Network Separation: Separate application and management traffic.
Network Isolation: Use different security groups for different network interfaces.
Multiple Network Connections: Connect an EC2 instance to different subnets within the same Availability Zone.
High Availability: Move a secondary ENI between compatible instances during recovery scenarios.
6. Important Points to Remember
Every EC2 instance must have at least one primary ENI.
An ENI belongs to a specific subnet and Availability Zone.
Multiple ENIs can be attached to an EC2 instance, depending on its instance type limits.
A secondary ENI can be detached and attached to another compatible EC2 instance.
The ENI retains its private IP addresses and MAC address when moved.
An ENI cannot be attached to an EC2 instance in a different Availability Zone.
The primary ENI cannot be detached from an EC2 instance.
7. Difference Between ENI and EC2
EC2 Instance	ENI
Virtual server	Virtual network card
Runs applications and operating systems	Provides network connectivity
Has compute resources like CPU and RAM	Has IP addresses and MAC address
Can have multiple ENIs	Can be attached to compatible EC2 instances
8. Interview Question

Q1. What is ENI in AWS?

ENI (Elastic Network Interface) is a virtual network card in AWS that provides network connectivity to EC2 instances. It contains private IP addresses, MAC addresses, security groups and other networking configurations.

Q2. Can we attach multiple ENIs to an EC2 instance?

Yes, multiple ENIs can be attached to an EC2 instance depending on its instance type and network interface limits.

Q3. Can we detach the primary ENI?

No, the primary ENI cannot be detached while the EC2 instance is running or stopped.

Q4. Can we move an ENI from one EC2 instance to another?

Yes, a secondary ENI can be detached from one EC2 instance and attached to another compatible instance, provided both instances are in the same Availability Zone.

Q5. Does ENI have its own IP address?

Yes, an ENI can have one or more private IP addresses and can also be associated with public IP addresses or Elastic IPs.

Key Takeaway:

An ENI is a virtual network card that connects an EC2 instance to a VPC. It manages network connectivity through IP addresses, MAC addresses and Security Groups. It is useful for network separation, traffic management and recovery scenarios.
