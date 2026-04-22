AWS LOAD BALANCER SETUP – INSTRUCTION DOCUMENT

Overview:
This document provides step-by-step instructions to configure a highly available and scalable architecture using Amazon Web Services (AWS). It uses EC2 instances and an Application Load Balancer (ALB) to distribute traffic efficiently.

Architecture Components:
- VPC (Virtual Private Cloud)
- Application Load Balancer (ALB)
- EC2 Instances
- Target Group
- Security Groups

Request Flow:
User → Internet → Load Balancer → Target Group → EC2 Instances

Setup Instructions:

Step 1: Launch EC2 Instances
Launch 2 or more EC2 instances using Amazon Linux.
Allow HTTP (Port 80) and SSH (Port 22).

Step 2: Install Web Server
Run:
sudo yum update -y
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd

Step 3: Create Target Group
Create a target group with HTTP protocol on port 80 and register instances.

Step 4: Create Application Load Balancer
Create an internet-facing ALB and attach the target group.

Step 5: Test
Use the DNS name of the load balancer in a browser.
You should see responses from different instances.

Key Features:
- High availability
- Load distribution
- Fault tolerance
- Scalability

Conclusion:
This project demonstrates a basic scalable cloud architecture using AWS services.
