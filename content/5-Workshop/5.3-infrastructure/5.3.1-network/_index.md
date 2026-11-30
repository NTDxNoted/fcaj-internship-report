---
title: "VPC, Subnets, Routing & Security Groups"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
translationKey: "workshop-5-3-1"
---

### 1. VPC & Subnet Segmentation (`alphabet-lab-vpc`)

The deployment provisions **`alphabet-lab-vpc`** (`10.20.0.0/16`) in `us-east-1`:
1. **Public Subnet (`10.20.1.0/24` — `us-east-1a`):** Hosts the EC2 application server with an Internet Gateway route for CloudFront origin traffic and outbound AWS SDK calls.
2. **Private DB Subnets (`10.20.11.0/24` in `us-east-1a` & `10.20.13.0/24` in a second AZ):** Form `alphabet-lab-rds-subnet-group` for Single-AZ RDS; isolated from the Internet Gateway with zero NAT Gateway charges.

{{< workshop-image file="5.3.1-vpc-map.png" alt="alphabet-lab-vpc and active subnets" caption="Figure 5.3.1.1. alphabet-lab-vpc (10.20.0.0/16) resource map and subnet layout." >}}

---

### 2. Route Tables

* **Public Route Table:** Routes `10.20.0.0/16 → local`, `0.0.0.0/0 → igw-...` (Internet Gateway), and private Amazon S3 access via **VPC Endpoint (S3 Gateway, `$0.00`)** without NAT Gateway charges.
* **Private DB Route Table:** Retains `10.20.0.0/16 → local` only, guaranteeing private VPC-only database communication.

{{< workshop-image file="5.3.1-routes.png" alt="Public and private DB route tables" caption="Figure 5.3.1.2. Active route tables for public and private DB subnets." >}}

---

### 3. Security Groups

| Security Group | Inbound Rules | Security Role & Scope |
| --- | --- | --- |
| **Backend EC2 SG** | `TCP 8080` from `0.0.0.0/0` *(hardening target: CloudFront Prefix List)*; **no SSH `22`** | Serves API origin requests while enforcing keyless administration via **SSM Session Manager**. |
| **RDS Database SG** | `TCP 5432` solely from **Backend EC2 SG** | Restricts PostgreSQL connections strictly to the backend server. |

{{< workshop-image file="5.3.1-security-groups.png" alt="Actual inbound rules on Backend and RDS Security Groups" caption="Figure 5.3.1.3. Inbound Security Group rules for the Backend EC2 instance and RDS PostgreSQL." >}}

---

### 4. Amazon S3 Gateway VPC Endpoint

An **S3 Gateway VPC Endpoint** (**`alphabet-lab-s3-gateway`**, `vpce-01b53ae0f9f90ca02`, `com.amazonaws.us-east-1.s3`, Type `Gateway`, `$0.00/month`) is attached to **`alphabet-lab-public-rt`** inside `alphabet-lab-vpc`. All EC2-to-S3 media uploads (`topic-images/`, `vocabulary-audio/`) travel over the private AWS network without traversing the public Internet or incurring NAT Gateway fees.

{{< workshop-image file="5.3.1-s3-vpc-endpoint.png" alt="S3 Gateway VPC Endpoint attached to alphabet-lab-vpc" caption="Figure 5.3.1.4. Amazon S3 Gateway VPC Endpoint (alphabet-lab-s3-gateway — Available) attached to alphabet-lab-vpc." >}}
