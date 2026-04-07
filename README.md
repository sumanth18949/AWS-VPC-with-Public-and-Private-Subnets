# AWS-VPC-with-Public-and-Private-Subnets
AWS VPC with Public and Private Subnets
📌 Project Overview
This project demonstrates the design and implementation of a secure Virtual Private Cloud (VPC) architecture in AWS using public and private subnets.

The setup includes Internet Gateway for public access and NAT Gateway for secure outbound internet connectivity from private resources.

🎯 Objectives
Create a custom VPC in AWS
Configure Public and Private Subnets
Enable internet access using Internet Gateway
Allow secure outbound access using NAT Gateway
Launch EC2 instances in both subnets
Establish secure communication between instances
🏗️ Architecture

Internet → Internet Gateway → Public Subnet → NAT Gateway → Private Subnet

⚙️ Services Used
AWS VPC
EC2 Instances
Internet Gateway (IGW)
NAT Gateway
Route Tables

Security Groups
🚀 Implementation Steps
1. Create VPC
CIDR Block: 10.0.0.0/16
2. Create Subnets
Public Subnet: 10.0.1.0/24
Private Subnet: 10.0.2.0/24
3. Configure Internet Gateway
Attach IGW to VPC
Add route (0.0.0.0/0) to IGW in Public Route Table
4. Configure NAT Gateway
Create NAT Gateway in Public Subnet
Allocate Elastic IP
5. Configure Route Tables
Public RT → IGW
Private RT → NAT Gateway
6. Launch EC2 Instances
Public EC2 (with public IP)
Private EC2 (without public IP)
7. Connect Instances
SSH into Public EC2
From Public EC2 → SSH into Private EC2
8. Test Internet Access
Run: ping google.com (from Private EC2)

✅ Results
Public EC2 accessible from internet
Private EC2 securely isolated
Internet access enabled via NAT Gateway
Successful communication between instances
🎥 Demo Video

 your YouTube link here:
https://youtu.be/UYNXcj06RYA?si=LykJHlWFd57e-3Ka


🎓 Conclusion

Successfully implemented a secure AWS VPC architecture with public and private subnets, ensuring controlled access and internet connectivity through IGW and NAT Gateway.

🏷️ Tags

AWS, VPC, EC2, Cloud Computing, Networking, DevOps
