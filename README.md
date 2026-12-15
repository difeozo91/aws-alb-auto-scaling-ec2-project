AWS Application Load Balancer (ALB) with EC2 Auto Scaling

Project Overview

This project demonstrates how to deploy a highly available web application infrastructure on Amazon Web Services (AWS) using an Application Load Balancer (ALB), Amazon EC2, Auto Scaling Groups, and Launch Templates.

The architecture distributes incoming HTTP traffic across multiple EC2 instances, improving application availability, scalability, and fault tolerance.

The project demonstrates how AWS services work together to automatically provision EC2 instances, register them with a target group, monitor instance health, and distribute incoming application requests.

Architecture

AWS Services Used:

Amazon VPC

Public and Private Subnets

Internet Gateway

Application Load Balancer (ALB)

Amazon EC2

EC2 Launch Templates

Auto Scaling Groups (ASG)

Target Groups

Security Groups

Availability Zones

Amazon Linux 2023

Architecture Design

The architecture follows a multi-Availability Zone deployment.

Internet users access the application through the ALB DNS endpoint.

The Application Load Balancer receives incoming HTTP requests on port 80.

The ALB forwards requests to registered EC2 instances through the target group.

The Auto Scaling Group manages the EC2 instances using a Launch Template.

Target group health checks monitor instance availability.

The ALB routes requests to healthy registered instances.

Implementation

1. VPC and Networking

Created an Amazon VPC to provide an isolated networking environment for the application.

Configured:

VPC CIDR block

Public subnets across multiple Availability Zones

Internet Gateway

Route tables

Subnet associations

Security groups

2. EC2 Launch Template

Created an EC2 Launch Template to define the configuration used when provisioning application servers.

Configuration includes:

Amazon Linux 2023 AMI

EC2 instance type

Key pair configuration

Security group

User Data startup script

3. Auto Scaling Group

Created an Auto Scaling Group to automatically provision and manage EC2 instances.

Configured:

Launch Template association

Desired capacity of 2 instances

Minimum and maximum capacity settings

Multiple Availability Zones

Target group integration

4. Application Load Balancer

Created an internet-facing Application Load Balancer to distribute incoming application traffic.

Configuration includes:

HTTP listener on port 80

Public subnet mapping across two Availability Zones

Target group forwarding

Health check configuration

5. Target Group

Created a target group to register and monitor EC2 application servers.

Configured:

HTTP protocol

Port 80

EC2 instance targets

Health checks

Round-robin load balancing algorithm

Stickiness disabled

Testing and Validation

Validated the deployment by accessing the Application Load Balancer DNS endpoint through a web browser.

Testing included:

Confirming the ALB was active.

Confirming EC2 instances were registered with the target group.

Verifying target health status.

Accessing the application through the ALB DNS endpoint.

Observing different EC2 private hostnames in application responses.

Confirming that traffic could reach multiple EC2 instances.

Key Concepts Demonstrated

AWS Concept

Practical Application

Application Load Balancer

Distributes HTTP requests

EC2

Hosts application workloads

Launch Template

Defines EC2 launch configuration

Auto Scaling Group

Automatically manages EC2 capacity

Target Group

Registers and monitors EC2 targets

VPC

Provides isolated networking

Security Groups

Controls inbound and outbound traffic

Availability Zones

Supports infrastructure availability

Health Checks

Identifies healthy application targets

Skills Demonstrated

AWS Cloud Infrastructure

EC2 Provisioning and Management

Application Load Balancing

Auto Scaling Configuration

VPC Networking

Security Group Configuration

Target Group Management

High Availability Architecture

Infrastructure Troubleshooting

Cloud Infrastructure Deployment

Future Improvements

Configure HTTPS using AWS Certificate Manager.

Implement Auto Scaling policies based on CPU utilization.

Deploy an Amazon RDS database in private subnets.

Implement CloudWatch monitoring and alarms.

Automate infrastructure deployment using Terraform.

Integrate CI/CD using GitHub Actions.

Project Outcome

Successfully deployed an AWS application infrastructure using an Application Load Balancer and EC2 Auto Scaling Group.

The deployment demonstrated how AWS can distribute application traffic across multiple EC2 instances and automatically manage compute resources through Launch Templates and Auto Scaling Groups.

Author

Thompson Ugboko

Cloud Engineering | AWS | Terraform | Infrastructure Automation
