# AWS VPC & EC2 Web Application Lab

Hands-on lab from the **AWS Cloud Technical Essentials (Coursera)** course — building a VPC from scratch, securing it, and deploying a web application on EC2.

## 📋 Lab Information

| | |
|---|---|
| **Course** | AWS Cloud Technical Essentials (Coursera) |
| **Lab Title** | Creating a VPC and Launching a Web Application in an Amazon EC2 Instance |
| **Date Completed** | January 14, 2026 |
| **Status** | ✅ Completed — Foundation Lab |
| **Duration** | ~2 hours |

## 🎯 Lab Objectives

- Understand Amazon VPC configuration
- Validate subnet and Internet Gateway infrastructure
- Confirm route table public routing
- Create and analyze security group rules
- Launch EC2 instance with IAM role
- Deploy web application using user data script

## 🏗️ Architecture Overview

![VPC Architecture Diagram](https://github.com/carlsoncloudeng-coder/Employee-Directory-App/blob/main/vpc-architecture-diagram.png)

The lab environment included a multi-AZ architecture with:

### Network Infrastructure

- VPC with Internet Gateway (`lab-2-igw`)
- Route table (`lab-2-rtb-public`) with routes to IGW (172.16.0.0, 172.16.10, 172.16.20)
- Two public subnets across different Availability Zones:
  - `lab-2-public-subnet-1` [az-a]
  - `lab-2-public-subnet-2` [az-b]
- DNS resolution enabled for public IP addresses

### Security Configuration

- Web Security Group protecting both subnets
- IAM instance profile (`LabInstanceProfile`) for S3 access
- Security group rules (detailed in [Security Insights](#-security--governance-insights))

### Compute

- T2 instance deployed in Availability Zone A
- Amazon Linux 2023 OS
- Node.js Employee Directory application
- Application accessible via public IPv4 address

## 🖥️ Deployed Application

![Employee Directory App](https://github.com/carlsoncloudeng-coder/Employee-Directory-App/blob/main/employee-directory-app.png)

Successfully deployed the Employee Directory web application, though it showed expected errors for a missing DynamoDB table and S3 bucket (intentional for this introductory lab focusing on networking and compute basics).

## 🔒 Security & Governance Insights

### Network Segmentation

- Lab used only public subnets, appropriate for a public-facing web application
- In production environments, private subnets would be required for backend services, databases, and sensitive workloads
- Network design reflects risk decisions about internet accessibility
- **Maps to:** ISO 27001 A.13.1 (network security management)

### Security Groups as Dual-Purpose Controls

**Inbound Rules:**

- TCP 80 (HTTP) from 0.0.0.0/0
- TCP 443 (HTTPS) from 0.0.0.0/0
- Necessary for public web application access

**Outbound Rules:**

- VPC endpoint traffic (for AWS services)
- UDP 53 (DNS resolution)
- S3 prefix list (region-specific)

&gt; **Key realization:** These outbound restrictions aren't just best practices — they're *data exfiltration prevention controls*. This configuration serves as technical evidence for compliance frameworks.

**Maps to:** SOC 2 Trust Services Criteria CC6.6 (logical access controls) and CC6.7 (data transmission protection)

### Identity & Access Management

- EC2 instance assigned an IAM role for S3 access (bootstrap script needs)
- Role implements least-privilege for the specific use case
- **Question for production:** How do teams validate IAM permissions remain least-privilege over time as requirements change?
- **Relevance:** Identity compromise accounts for 70%+ of cloud breaches

### Context Over Configuration

- A security group allowing 0.0.0.0/0 inbound initially seemed overly permissive
- For a *public web application*, this is correct and necessary
- **Learning:** Automated security scanners flag configurations without business context
- Risk management requires understanding *what the system is supposed to do*, not just what the configuration says

## 🔍 What Was Missing (Intentionally)

The lab didn't include logging and monitoring, which makes sense for a deployment exercise. But it highlighted the gap between "functional infrastructure" and "production-ready infrastructure."

**Missing components:**

| Component | Purpose |
|---|---|
| **CloudTrail** | API call logging for audit trail |
| **VPC Flow Logs** | Network traffic analysis and forensics |
| **CloudWatch** | Metrics, alarms, and operational visibility |

**Why this matters:**

- You can't investigate what you can't see
- Compliance audits require evidence of what happened and when
- Security monitoring depends on data collection
- Observability must be designed in from the start, not retrofitted

## 💡 Key Takeaways

- ✅ Infrastructure configuration *is* security control implementation
- ✅ Every technical decision should map to a governance requirement
- ✅ Security groups are both preventive controls **and** compliance evidence
- ✅ Context is critical — the same configuration can be correct or dangerous depending on the use case
- ✅ IAM roles require ongoing validation, not just initial setup
- ✅ Logging isn't optional in production — it's foundational for security and compliance
- ✅ Multi-AZ architecture provides resilience, but both zones must be properly secured
- ✅ Application errors can reveal architecture dependencies (DynamoDB, S3), which is valuable for understanding security boundaries

## 🔗 Resources

- [AWS VPC Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [AWS Security Best Practices](https://aws.amazon.com/architecture/security-identity-compliance/)
- [SOC 2 Trust Services Criteria](https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2)
- [ISO/IEC 27001:2022 Standard](https://www.iso.org/standard/27001)

---

*Lab completed as part of the AWS Cloud Technical Essentials certificate program.*
