# AWS EC2 Instance with SSM Session Manager

## Project Overview

This project demonstrates launching an Amazon EC2 instance and securely connecting to it using AWS Systems Manager Session Manager without SSH keys or inbound SSH access.

## AWS Configuration

- Region: Mumbai (`ap-south-1`)
- Instance Name: `ayush-11`
- Instance Type: `t3.micro`
- Operating System: Amazon Linux 2023
- IAM Role: `ayush-11-IAM`
- IAM Policy: `AmazonSSMManagedInstanceCore`
- Connection: AWS Systems Manager Session Manager
- Security Group: No inbound SSH access

## Implementation Steps

1. Created an IAM role with the `AmazonSSMManagedInstanceCore` policy.
2. Launched an Amazon Linux 2023 EC2 instance.
3. Attached the IAM role to the instance.
4. Verified that the SSM Agent was online.
5. Connected using Session Manager.
6. Successfully terminated the SSM session.
7. Terminated the EC2 instance after completing the lab.

## Screenshots

### 1. IAM Role and Permissions

![IAM Role](screenshots/01-iam-role.png)

### 2. EC2 Instance

![EC2 Instance](screenshots/02-ec2-instance.png)

### 3. SSM Agent Connection Status

![SSM Agent](screenshots/03-ssm-agent-info.png)

### 4. SSM Session Terminated

![SSM Session Terminated](screenshots/04-ssm-session-terminated.png)

## What I Learned

- Launching and configuring an EC2 instance.
- Creating and attaching IAM roles.
- Understanding the AmazonSSMManagedInstanceCore policy.
- Connecting securely through Session Manager.
- Accessing EC2 without SSH keys or inbound SSH access.
- Managing AWS resources after completing a lab.

## Project Status

Completed – Successfully connected to EC2 through Session Manager and terminated the instance after the lab.

## Author

**Ayush Mehunkar**

GitHub: https://github.com/ayush-mehunkar
