# Day 95 - Create Security Group Using Terraform

## Challenge Overview

This is Day 95 of my **100 Days of DevOps Challenge by KodeKloud**.

The challenge was related to **AWS Infrastructure Provisioning Using Terraform**. The task required creating an AWS Security Group in the default VPC of the `us-east-1` region as part of the Nautilus DevOps team's cloud migration.

The Security Group needed to allow incoming HTTP traffic on port `80` and SSH traffic on port `22` from all IPv4 addresses.

To complete the challenge, I used Terraform to identify the default VPC, define the Security Group configuration in `main.tf`, initialize Terraform, review the execution plan, apply the configuration, and verify the created resource.

### Challenge Requirement

Create an AWS Security Group with the following specifications:

- Security Group Name: `nautilus-sg`
- Description: `Security group for Nautilus App Servers`
- AWS Region: `us-east-1`
- VPC: Default VPC
- HTTP Inbound Rule: TCP port `80`
- SSH Inbound Rule: TCP port `22`
- Source IP for Both Rules: `0.0.0.0/0`

The configuration had to be written using Terraform inside:

```text
/home/bob/terraform/main.tf
```

---

## Objectives

The objectives of this challenge are:

- Understand Infrastructure as Code (IaC).
- Navigate to the Terraform working directory.
- Configure the AWS provider.
- Use a Terraform data source to identify the default VPC.
- Create an AWS Security Group using Terraform.
- Configure HTTP and SSH inbound rules.
- Allow incoming traffic from `0.0.0.0/0`.
- Initialize Terraform using `terraform init`.
- Validate the configuration using `terraform validate`.
- Preview infrastructure changes using `terraform plan`.
- Create the Security Group using `terraform apply`.
- Verify the resource using Terraform state commands.

---

## Environment

| Item | Details |
|------|---------|
| Challenge | 100 Days of DevOps |
| Platform | KodeKloud |
| Day | 95 |
| Cloud Provider | AWS |
| Region | `us-east-1` |
| IaC Tool | Terraform |
| Working Directory | `/home/bob/terraform` |
| Configuration File | `main.tf` |
| Resource | AWS Security Group |
| Security Group Name | `nautilus-sg` |
| VPC | Default VPC |
| HTTP Port | `80` |
| SSH Port | `22` |
| Source CIDR | `0.0.0.0/0` |
| Status | Completed |

---

# Solution

## Step 1: Access the Terraform Working Directory

First, I navigated to the Terraform working directory:

```bash
cd /home/bob/terraform
```

I checked the current directory:

```bash
pwd
```

Then I checked the available files:

```bash
ls -la
```

---

## Step 2: Create the Terraform Configuration File

I created or opened the `main.tf` file:

```bash
vi main.tf
```

This file contained the Terraform configuration required to create the AWS Security Group.

---

## Step 3: Configure the AWS Provider and Default VPC

First, I configured the AWS provider with the required region:

```hcl
provider "aws" {
  region = "us-east-1"
}
```

Next, I used a Terraform data source to find the default VPC:

```hcl
data "aws_vpc" "default" {
  default = true
}
```

The data source automatically retrieves the default VPC information from AWS.

This avoids manually specifying the VPC ID.

---

## Step 4: Create the AWS Security Group

Next, I defined the AWS Security Group resource:

```hcl
resource "aws_security_group" "nautilus_sg" {
  name        = "nautilus-sg"
  description = "Security group for Nautilus App Servers"
  vpc_id      = data.aws_vpc.default.id
```

Here:

- `aws_security_group` defines the AWS Security Group resource.
- `nautilus_sg` is the Terraform resource name.
- `name` defines the actual AWS Security Group name.
- `description` provides information about the Security Group.
- `vpc_id` associates the Security Group with the default VPC.

---

## Step 5: Configure the HTTP Inbound Rule

I added an ingress rule to allow HTTP traffic:

```hcl
ingress {
  description = "Allow HTTP"
  from_port   = 80
  to_port     = 80
  protocol    = "tcp"
  cidr_blocks = ["0.0.0.0/0"]
}
```

This rule allows incoming TCP connections on port `80` from any IPv4 address.

---

## Step 6: Configure the SSH Inbound Rule

I added another ingress rule to allow SSH traffic:

```hcl
ingress {
  description = "Allow SSH"
  from_port   = 22
  to_port     = 22
  protocol    = "tcp"
  cidr_blocks = ["0.0.0.0/0"]
}
```

This rule allows incoming TCP connections on port `22` from any IPv4 address.

---

## Step 7: Complete Terraform Configuration

The complete `main.tf` configuration was:

```hcl
provider "aws" {
  region = "us-east-1"
}

# Find the default VPC
data "aws_vpc" "default" {
  default = true
}

# Create AWS Security Group
resource "aws_security_group" "nautilus_sg" {
  name        = "nautilus-sg"
  description = "Security group for Nautilus App Servers"
  vpc_id      = data.aws_vpc.default.id

  # Allow HTTP traffic
  ingress {
    description = "Allow HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # Allow SSH traffic
  ingress {
    description = "Allow SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

After writing the configuration, I saved the file and exited the editor.

---

## Step 8: Initialize Terraform

I initialized Terraform using:

```bash
terraform init
```

This command downloads the required AWS provider and initializes the working directory.

A successful initialization displays:

```text
Terraform has been successfully initialized!
```

---

## Step 9: Validate the Configuration

I validated the Terraform configuration:

```bash
terraform validate
```

Expected output:

```text
Success! The configuration is valid.
```

This confirmed that the Terraform configuration was syntactically correct.

---

## Step 10: Preview Infrastructure Changes

Before creating the Security Group, I reviewed the execution plan:

```bash
terraform plan
```

Terraform displayed the resources that would be created.

The plan showed that one AWS Security Group would be added with the required configuration.

---

## Step 11: Apply Terraform Configuration

After reviewing the plan, I executed:

```bash
terraform apply
```

Terraform asked for confirmation before creating the resource.

I entered:

```text
yes
```

Terraform successfully created the AWS Security Group.

Expected result:

```text
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

---

## Step 12: Verify Terraform State

After successful creation, I checked the Terraform state:

```bash
terraform state list
```

Expected output:

```text
aws_security_group.nautilus_sg
```

I also inspected the Security Group details:

```bash
terraform state show aws_security_group.nautilus_sg
```

This displayed the resource configuration, including its name, description, VPC ID, and ingress rules.

Finally, I used:

```bash
terraform show
```

to inspect the infrastructure recorded in the Terraform state.

---

# Final Security Group Configuration

The Security Group was successfully created with the following configuration:

| Property | Created Value |
|----------|---------------|
| Name | `nautilus-sg` |
| Description | Security group for Nautilus App Servers |
| Region | `us-east-1` |
| VPC | Default VPC |
| HTTP | TCP 80 |
| SSH | TCP 22 |
| Source | `0.0.0.0/0` |

### Inbound Rules

| Type | Protocol | Port | Source |
|------|----------|------|--------|
| HTTP | TCP | 80 | `0.0.0.0/0` |
| SSH | TCP | 22 | `0.0.0.0/0` |

---

## AWS Security Group ID

The Security Group was successfully created with the following AWS resource ID:

```text
sg-48a8c12c46f9d5bf2
```

This confirmed that the resource was created successfully in AWS.

---

# What I Learned

From this challenge, I learned and practiced:

- What Infrastructure as Code (IaC) means.
- How Terraform manages AWS infrastructure.
- How to configure the AWS provider.
- How to use Terraform data sources.
- How to retrieve the default VPC automatically.
- How to create AWS Security Groups using Terraform.
- How to configure HTTP and SSH inbound rules.
- How CIDR blocks such as `0.0.0.0/0` work.
- How to initialize Terraform using `terraform init`.
- How to validate configurations using `terraform validate`.
- How to preview changes using `terraform plan`.
- How to provision AWS resources using `terraform apply`.
- How to verify infrastructure using Terraform state commands.

# Challenge Status

Day 95 — Completed Successfully ✅

**Successfully created the AWS Security Group `nautilus-sg` using Terraform with the required HTTP and SSH inbound rules.**

100 Days. 100 Challenges. One DevOps Journey. 🚀

I will continue documenting each challenge.
