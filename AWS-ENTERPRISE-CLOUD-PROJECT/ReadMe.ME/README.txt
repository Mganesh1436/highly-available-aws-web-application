                              Users
                                |
                                |
                                v
                    Amazon CloudFront (CDN)
                                |
                                |
                                v
              Application Load Balancer (ALB)
                     (Public Subnets)
                                |
                                |
          ---------------------------------------
          |                                     |
          v                                     v
   Auto Scaling Group                    Auto Scaling Group
          |                                     |
          v                                     v
     EC2 Instance 1                     EC2 Instance 2
     (Private Subnet)                   (Private Subnet)
          |                                     |
          |                                     |
          ---------------+-----------------------
                         |
                         v
                 Amazon RDS MySQL
                 (Private Subnet)

                         |
                         v

              AWS Secrets Manager
          (Database Credentials Storage)


Monitoring Layer:

        EC2 + ALB
            |
            v
      Amazon CloudWatch
            |
            v
           SNS
            |
            v
       Email Notifications



Storage Layer:

        Application Data
              |
              v
       Amazon S3 Bucket
   (Encryption + Versioning
     + Lifecycle Policy)


# Highly Available Three-Tier Web Application Deployment on AWS

## Overview

Designed and deployed a highly available three-tier web application architecture on AWS using secure networking, scalable compute, managed database, monitoring, and CDN services.

## Architecture

![AWS Architecture](architecture/aws-architecture.png)

## AWS Services Used

### Networking
- Amazon VPC
- Public & Private Subnets
- Internet Gateway
- NAT Gateway
- Route Tables

### Compute & Scaling
- Amazon EC2
- Launch Template
- Auto Scaling Group

### Load Balancing
- Application Load Balancer
- Target Groups
- Health Checks

### Database
- Amazon RDS MySQL
- Private Database Deployment

### Security
- IAM Roles
- Security Groups
- AWS Secrets Manager

### Monitoring
- Amazon CloudWatch
- SNS Email Alerts

### Storage & Delivery
- Amazon S3
- Amazon CloudFront

---

## Implementation Flow

User
↓
CloudFront
↓
Application Load Balancer
↓
Auto Scaling Group
↓
Private EC2 Instances
↓
RDS Database


## Key Features

- High availability using Auto Scaling and ALB
- Secure public/private subnet architecture
- Private EC2 access using NAT Gateway and SSM
- Database isolation using security groups
- Monitoring and automated alerts using CloudWatch + SNS
- Secure credential storage using Secrets Manager
- S3 encryption, versioning and lifecycle management

# Networking Design

Created a custom VPC with:

- Public subnets for internet-facing resources
- Private subnets for application servers and database

Public Layer:

- Application Load Balancer
- NAT Gateway


Private Layer:

- EC2 Application Servers
- RDS Database


Private EC2 instances access the internet using NAT Gateway.

---

# High Availability Design

Implemented:

- Multiple EC2 instances using Auto Scaling Group
- Load distribution using ALB
- Health checks using Target Groups

If an EC2 instance fails, Auto Scaling automatically launches a replacement instance.

---

# Security Implementation

Implemented:

- IAM Role based EC2 access
- No SSH key dependency using AWS Systems Manager
- Security group based communication
- Private database access
- Secrets Manager for storing database credentials

---

# Monitoring and Alerts

Configured:

CloudWatch monitors:

- EC2 CPU utilization
- ALB target health


SNS sends email notifications when alarms trigger.

---

# Storage Configuration

S3 bucket configured with:

- Encryption
- Versioning
- Lifecycle management
- Block public access

---

# Deployment Steps

1. Created VPC and networking components
2. Configured public and private subnets
3. Created security groups
4. Created EC2 Launch Template
5. Configured Auto Scaling Group
6. Deployed Application Load Balancer
7. Created RDS database
8. Integrated Secrets Manager
9. Configured monitoring with CloudWatch and SNS
10. Added CloudFront distribution

