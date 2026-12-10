# AWS Highly Available Auto Scaling Web Architecture

## Project Overview

Designed and deployed a production-grade highly available web architecture on AWS, extending the two-tier design from previous projects into a fully redundant, self-healing infrastructure spanning multiple Availability Zones.

This project demonstrates that high availability is not just about having backup resources — it is about building systems that detect failure, respond automatically, and recover without human intervention. The architecture achieved a measured **RTO of 10 seconds** during live failure testing.

---

## Architecture Diagram

![Architecture Diagram](architecture-diagram.svg)

[Open the editable draw.io architecture source](architecture-diagram.drawio)

---

## Architecture Overview

```
Internet
    ↓
Internet Gateway
    ↓
Public Subnet — Application Load Balancer + NAT Gateway
    ↓                              ↓
EC2 Instance (us-east-1a)     EC2 Instance (us-east-1b)
private-subnet-1               private-subnet-2
    ↓                              ↓
            RDS MySQL 8.0
       db-subnet-1 / db-subnet-2
            ↓
    CloudWatch + SNS Monitoring
```

---

## Infrastructure Components

### VPC (10.0.0.0/16)
Custom Virtual Private Cloud isolating all resources. Six subnets across two Availability Zones providing network separation between public-facing, compute, and database tiers.

| Subnet | CIDR | AZ | Purpose |
|---|---|---|---|
| public-subnet-1 | 10.0.1.0/24 | us-east-1a | ALB + NAT Gateway |
| public-subnet-2 | 10.0.2.0/24 | us-east-1b | ALB |
| private-subnet-1 | 10.0.3.0/24 | us-east-1a | EC2 Web Servers |
| private-subnet-2 | 10.0.4.0/24 | us-east-1b | EC2 Web Servers |
| db-subnet-1 | 10.0.5.0/24 | us-east-1a | RDS Database |
| db-subnet-2 | 10.0.6.0/24 | us-east-1b | RDS Database |

### Internet Gateway
Attached to the VPC. Routes inbound internet traffic to the public subnets where the ALB resides.

### NAT Gateway
Deployed in public-subnet-1 with an Elastic IP. Allows EC2 instances in private subnets to reach the internet for software updates without being publicly exposed. Outbound only — one way traffic.

### Application Load Balancer
Internet-facing ALB deployed across both public subnets. Distributes incoming HTTP traffic across all healthy EC2 instances. Performs continuous health checks and automatically stops routing to any instance that fails.

### Launch Template
Defines the blueprint for every EC2 instance Auto Scaling creates:
- AMI: Amazon Linux 2023
- Instance type: t2.micro
- Security group: ha-web-sg
- User Data: automated Apache installation using IMDSv2 for instance metadata retrieval

### Auto Scaling Group
Maintains the desired number of EC2 instances across both private subnets:
- Minimum capacity: 2
- Desired capacity: 2
- Maximum capacity: 4
- Scaling policy: target tracking at 70% average CPU utilisation
- AZ rebalancing: automatic

### RDS MySQL (db.t3.micro)
MySQL 8.0 database in private DB subnets with no public access. Only reachable from EC2 instances via ha-db-sg on port 3306. Automated backups enabled with 7-day retention.

**Note on Multi-AZ:** Free Tier does not support Multi-AZ RDS. In production, the Production template would enable a synchronous standby in the second AZ with automatic failover in 60-120 seconds.

### CloudWatch
Five metric widgets on a central dashboard: ASG CPU utilisation, ALB healthy host count, ALB unhealthy host count, ALB request count, and RDS CPU utilisation. Three alarms configured: high CPU at 70%, low CPU at 30%, and unhealthy host detection.

### SNS
Email notifications for all Auto Scaling events including instance launch, termination, and failure to launch.

---

## Security Design

### Three-Layer Security Group Architecture

```
Internet
    ↓
ha-alb-sg: HTTP(80) and HTTPS(443) from 0.0.0.0/0
    ↓
ha-web-sg: HTTP(80) from ha-alb-sg only / SSH(22) from authorised IP
    ↓
ha-db-sg: MySQL(3306) from ha-web-sg only
```

### Why EC2 Instances Are in Private Subnets
All EC2 instances sit in private subnets with no public IP addresses. The only path to reach them is through the ALB, eliminating direct internet exposure of application servers.

### HTTPS Consideration
The ALB currently listens on HTTP port 80 only. HTTPS requires an ACM certificate and a registered domain name — both covered in Project 8 (CloudFront, Route 53, and HTTPS).

### IMDSv2 Metadata Access
Amazon Linux 2023 enforces IMDSv2 by default. The User Data script retrieves a session token before calling the instance metadata service — a security improvement over IMDSv1 which allowed unauthenticated metadata access. This was identified and resolved during testing.

---

## Test Results

### Test 1 — Load Balancing Across Availability Zones

| Refresh | Instance ID | Availability Zone |
|---|---|---|
| Request 1 | i-04184daab421a36c4 | us-east-1b |
| Request 2 | i-0ee3af2fdfd0b4351 | us-east-1a |

**Result: Confirmed. ALB routing traffic across both AZs.**

### Test 2 — Self Healing (Instance Failure Recovery)

| Event | Time |
|---|---|
| Instance terminated manually | 2026-07-31 22:08:06Z |
| Replacement instance launch triggered | 2026-07-31 22:08:08Z |
| Replacement instance launch completed | 2026-07-31 22:08:16Z |

**RTO achieved: 10 seconds from failure detection to replacement instance running.**

Activity History cause: "An instance was launched in response to an unhealthy instance needing to be replaced."

The ALB continued serving traffic from the healthy instance in the second AZ throughout recovery. Zero downtime observed.

**Result: Confirmed. Architecture self-healed without any human intervention.**

### Test 3 — ALB Health Check Behaviour

- Before termination: 2 healthy hosts, 0 unhealthy
- During replacement: 1 healthy host, 1 unhealthy
- After recovery: 2 healthy hosts, 0 unhealthy

**Result: Confirmed. ALB correctly identified and isolated the failed instance.**

### Test 4 — AZ Rebalancing

Both instances initially launched into the same AZ. Auto Scaling AZ rebalancing detected the imbalance and automatically corrected it by terminating one instance and launching a replacement in the second AZ — no manual intervention required.

**Result: Confirmed. ASG AZ rebalancing is fully automatic.**

### Test 5 — Database Not Publicly Accessible

- Publicly accessible: No
- Subnet: private DB subnets only
- Security group: accepts MySQL port 3306 from ha-web-sg only

**Result: Confirmed. Database unreachable from internet.**

---

## Key Learnings

### RTO vs Single Instance Architecture
Project 1 had one EC2 instance with no recovery mechanism. This architecture detected failure and launched a replacement in 10 seconds — with the site never going down because a second instance in another AZ continued serving traffic.

### ALB Health Checks vs EC2 Status Checks
Auto Scaling uses EC2 status checks by default — not ALB health checks. An instance can pass EC2 checks (OS running) but fail ALB checks (Apache not responding). Enabling ELB health checks on the ASG ensures Auto Scaling replaces instances that are running but not serving traffic.

### IMDSv2 Requirement on Amazon Linux 2023
Amazon Linux 2023 enforces IMDSv2 by default. User Data scripts using the older IMDSv1 method return blank values silently. Always use token-based metadata retrieval on modern AMIs.

### AZ Rebalancing is Automatic
When Auto Scaling detects uneven distribution across AZs it corrects this automatically — no manual intervention needed.

### NAT Gateway Cost Awareness
NAT Gateway incurs an hourly charge plus per-GB data processing charge. It is not covered by Free Tier. Always delete immediately after testing.

### HTTPS Requires a Domain Name
HTTPS termination at the ALB requires an ACM certificate which requires a registered domain. Raw ALB DNS names cannot have certificates issued against them.

---

## Well Architected Framework Mapping

| Pillar | Implementation |
|---|---|
| Operational Excellence | CloudWatch dashboard, alarms, SNS notifications, activity history |
| Security | Private subnets for EC2, layered security groups, no public DB, IMDSv2 |
| Reliability | Multi-AZ, Auto Scaling self-healing, ALB health checks, AZ rebalancing |
| Performance Efficiency | ALB load distribution, target tracking scaling at 70% CPU |
| Cost Optimization | Scale in at 30% CPU, teardown after testing |
| Sustainability | No over-provisioned idle instances |

---

## Known Limitations and Future Improvements

| Limitation | Future Improvement |
|---|---|
| HTTP only | Add ACM certificate and HTTPS listener — Project 8 |
| RDS Single-AZ (Free Tier) | Enable Multi-AZ in production |
| No custom domain | Configure Route 53 — Project 8 |
| No WAF | Add AWS WAF to ALB |
| No VPC Flow Logs | Enable for network traffic visibility |

---

## Tear Down Order

1. Auto Scaling Group (terminates EC2 instances automatically)
2. Application Load Balancer
3. Target Group
4. EC2 Instance Connect Endpoint
5. RDS Instance
6. NAT Gateway
7. Release Elastic IP on NAT Gateway
8. VPC

**Always delete the NAT Gateway and release its Elastic IP immediately — both incur charges when running.**

---

## Technologies Used

Amazon VPC · EC2 Auto Scaling · Application Load Balancer · EC2 Launch Templates · Amazon RDS MySQL 8.0 · NAT Gateway · Amazon CloudWatch · Amazon SNS · EC2 Instance Connect Endpoint · Apache HTTP Server · Amazon Linux 2023

---

## Related Projects

- [Project 1 — Two-Tier Web Infrastructure](https://github.com/okeoghene-dev/aws-two-tier-web-infrastructure)
- [Project 2 — CloudFormation IaC](https://github.com/okeoghene-dev/aws-cloudformation-two-tier-infra)
- [Project 3 — Automation and Monitoring](https://github.com/okeoghene-dev/aws-automation-monitoring)
- [Project 4 — Disaster Recovery](https://github.com/okeoghene-dev/aws-disaster-recovery)

---

## Author

**Okeoghene Esosuakpo**
Solutions Architect | okeoghene-dev.github.io
github.com/okeoghene-dev
