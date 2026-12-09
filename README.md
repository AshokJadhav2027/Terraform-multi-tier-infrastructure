<div align="center">

# Terraform Multi-Tier AWS Infrastructure

**A highly available AWS environment provisioned entirely with reusable Terraform modules.**

![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazonaws&logoColor=white)
![Amazon Linux](https://img.shields.io/badge/Amazon%20Linux-2023-232F3E)
![Status](https://img.shields.io/badge/Status-Complete-success)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [What I Learned](#what-i-learned)
- [Roadmap](#roadmap)
- [Author](#author)

---

## Overview

This project provisions a highly available, multi-tier infrastructure on AWS using Terraform. It follows Infrastructure as Code (IaC) best practices and is built from reusable modules, so the same code can be deployed repeatedly and consistently.

## Architecture

```mermaid
flowchart TD
    U([Internet]) --> ALB[Application Load Balancer]
    ALB --> TG[Target Group]
    TG --> ASG[Auto Scaling Group]
    ASG --> E1[EC2 Instance<br/>Nginx]
    ASG --> E2[EC2 Instance<br/>Nginx]
    subgraph VPC [Multi-AZ VPC]
        ALB
        TG
        ASG
        E1
        E2
    end
```

## Features

| Area | Details |
|------|---------|
| **Code organization** | Modular Terraform architecture, Git version control |
| **State management** | Remote state in S3 with DynamoDB state locking |
| **Networking** | Multi-AZ VPC, public and private subnets, Internet Gateway, Security Groups |
| **Security** | IAM role and instance profile for EC2 |
| **Compute** | Launch Template, Auto Scaling Group, User Data automation |
| **Traffic** | Application Load Balancer with Target Group |

## Tech Stack

| Category | Tools |
|----------|-------|
| IaC | Terraform |
| Cloud | AWS (EC2, VPC, IAM, Auto Scaling, ALB) |
| OS / Web server | Amazon Linux 2023, Nginx |

## Project Structure

```text
.
└── modules/
    ├── compute/
    └── vpc/
```

## Getting Started

| Step | Command |
|------|---------|
| 1. Initialize | `terraform init` |
| 2. Validate | `terraform validate` |
| 3. Plan | `terraform plan` |
| 4. Deploy | `terraform apply` |
| 5. Clean up | `terraform destroy` |

## What I Learned

- Infrastructure as Code with Terraform modules
- AWS networking design
- High availability and load balancing
- Auto Scaling and EC2 automation
- Remote state management and locking

## Roadmap

- [ ] HTTPS using ACM
- [ ] Route 53 DNS
- [ ] EC2 instances in private subnets
- [ ] NAT Gateway
- [ ] CloudWatch monitoring
- [ ] GitHub Actions CI/CD
- [ ] AWS WAF
- [ ] Blue/Green deployment

## Author

**Ashok Jadhav** | Junior Cloud Engineer
[GitHub](https://github.com/Ashokjadhav2027) | [LinkedIn](https://www.linkedin.com/in/AshokJadhav)
