# AWS VPC Architecture — Hands-On Cloud Deployment

A hands-on AWS cloud infrastructure project demonstrating a secure, production-style VPC setup with public and private subnet isolation, security group configuration, and load-balanced compute resources. Built entirely through the AWS Management Console as a practical exercise in core AWS networking and compute concepts.

## Architecture Overview

```
Internet
    │
    ▼
Internet Gateway
    │
    ▼
┌─────────────────────────────────────────────┐
│                  VPC                        │
│           (172.16.0.0/16)                   │
│                                             │
│  ┌──────────────┐    ┌────────────────────┐ │
│  │Private Subnet│    │   Public Subnet    │ │
│  │ 172.16.1.0   │    │   172.16.0.0       │ │
│  │ 172.16.2.0   │◄──►│   172.16.1.0  ──►  │ │
│  │              │    │  ┌─────────────┐   │ │
│  │  [DynamoDB]  │    │  │Security Group│  │ │
│  │              │    │  │  [EC2 App]  │   │ │
│  └──────────────┘    │  └─────────────┘   │ │
│                      │      │             │ │
│                      │  [Load Balancer]   │ │
│                      └────────────────────┘ │
└─────────────────────────────────────────────┘
```

## AWS Services Used

| Service | Purpose |
|---|---|
| **VPC** | Isolated virtual network with custom CIDR block (172.16.0.0/16) |
| **Public Subnet** | Hosts internet-facing resources accessible via Internet Gateway |
| **Private Subnet** | Hosts backend resources shielded from direct internet access |
| **Internet Gateway** | Enables communication between the VPC and the internet |
| **Security Group** | Acts as a virtual firewall — controls inbound/outbound traffic to EC2 |
| **EC2 Instance** | Application server deployed inside the public subnet security group |
| **Load Balancer** | Distributes incoming traffic across targets within the public subnet |
| **DynamoDB** | NoSQL database deployed in the private subnet for secure data storage |

## Key Concepts Demonstrated

🔒 **Network Isolation**
- Private subnet resources (DynamoDB) have no direct internet exposure
- Public subnet resources are internet-accessible but filtered through a Security Group

🔁 **Traffic Flow**
- Internet → Internet Gateway → Load Balancer → EC2 (Public Subnet) → DynamoDB (Private Subnet)
- Return path is the reverse, maintaining stateful connections via Security Group rules

🛡️ **Security Group Rules**
- EC2 instance only accepts traffic forwarded by the Load Balancer
- Private subnet communicates with the public subnet internally
- No direct inbound rules from the internet to the private subnet

## Recreating This Architecture

Since this was built manually via the AWS Console, here's a step-by-step guide to replicate it:

### Prerequisites
- An active AWS account
- IAM user with permissions for VPC, EC2, DynamoDB, and ELB

### Step 1 — Create the VPC
1. Go to **VPC → Your VPCs → Create VPC**
2. Set CIDR block: `172.16.0.0/16`
3. Enable DNS hostnames and DNS resolution

### Step 2 — Create Subnets
**Public Subnet:**
- CIDR: `172.16.0.0/24`
- Enable auto-assign public IPv4

**Private Subnet:**
- CIDR: `172.16.1.0/24`
- Do NOT enable auto-assign public IP

### Step 3 — Internet Gateway
1. Create an Internet Gateway
2. Attach it to your VPC
3. Update the **public subnet's route table** to route `0.0.0.0/0` → Internet Gateway

### Step 4 — Security Group
1. Create a Security Group inside your VPC
2. Inbound rules: Allow HTTP (80) and HTTPS (443) from the Load Balancer only
3. Outbound rules: Allow all traffic (or restrict to DynamoDB endpoint)

### Step 5 — Launch EC2 Instance
1. Launch an EC2 instance into the **public subnet**
2. Assign the Security Group created above
3. Use Amazon Linux 2 or Ubuntu as the AMI

### Step 6 — Set Up Load Balancer
1. Go to **EC2 → Load Balancers → Create Load Balancer**
2. Choose **Application Load Balancer**
3. Set scheme to **internet-facing**
4. Select the public subnet
5. Register the EC2 instance as a target

### Step 7 — DynamoDB (Private Subnet)
1. Go to **DynamoDB → Create Table**
2. Configure a VPC Endpoint for DynamoDB so the private subnet can reach it without going through the internet:
   - VPC → Endpoints → Create Endpoint → `com.amazonaws.<region>.dynamodb`
   - Associate with the private subnet's route table

### Step 8 — Verify Connectivity
- Access the Load Balancer DNS URL in your browser
- Confirm EC2 can query DynamoDB via the VPC Endpoint
- Confirm DynamoDB is NOT publicly accessible

## What I Learned

- Designing VPC architectures with proper public/private subnet separation
- Configuring Security Groups as stateful firewalls
- Setting up Internet Gateways and route tables
- Using VPC Endpoints to keep private subnet traffic off the public internet
- Connecting an Application Load Balancer to EC2 targets
- Understanding the traffic flow through each layer of the architecture

## Architecture Diagram

![AWS Architecture](./AWS-Networking-Basic-Architecture.png)

## Author

**Shyam**
- GitHub: [@GitHub](https://github.com/Shyam-Narasimha-Tadicharla)
- LinkedIn: [LinkedIn](https://www.linkedin.com/in/shyam-narasimha-tadicharla-750b6727a/)

---
⭐ If this helped you understand AWS VPC networking, give it a star!
