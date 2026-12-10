# Day 94 - Create VPC Using Terraform

## Challenge Overview

This is Day 94 of my **100 Days of DevOps Challenge by KodeKloud (AWS)**.

The challenge was related to **AWS VPC Creation Using Terraform**. The Nautilus DevOps team was migrating its infrastructure to AWS in small phases. As the first step, the task required creating a Virtual Private Cloud (VPC) using Terraform.

The objective was to create a VPC named `datacenter-vpc` in the `us-east-1` region with an IPv4 CIDR block of `10.0.0.0/16`.

All Terraform configuration had to be written in a single file named `main.tf` inside the `/home/bob/terraform` directory.

### Challenge Requirement

Create an AWS VPC using Terraform with the following configuration:

- VPC Name: `datacenter-vpc`
- AWS Region: `us-east-1`
- IPv4 CIDR Block: `10.0.0.0/16`
- Working Directory: `/home/bob/terraform`
- Configuration File: `main.tf`
- Tool: Terraform

The task required initializing Terraform, reviewing the execution plan, applying the configuration, and verifying the created VPC.

---

## Objectives

The objectives of this challenge are:

- Understand the concept of AWS VPC.
- Understand Infrastructure as Code (IaC).
- Navigate to the Terraform working directory.
- Create a Terraform configuration file named `main.tf`.
- Define an AWS VPC resource using Terraform.
- Configure the required IPv4 CIDR block.
- Add the required VPC Name tag.
- Initialize Terraform using `terraform init`.
- Review infrastructure changes using `terraform plan`.
- Create the VPC using `terraform apply`.
- Verify the created infrastructure using `terraform show`.
- Understand the basic Terraform workflow.

---

## Environment

| Item | Details |
|------|---------|
| Challenge | 100 Days of DevOps |
| Platform | KodeKloud |
| Day | 94 |
| Cloud Provider | AWS |
| AWS Region | `us-east-1` |
| Resource | VPC |
| VPC Name | `datacenter-vpc` |
| CIDR Block | `10.0.0.0/16` |
| IaC Tool | Terraform |
| Working Directory | `/home/bob/terraform` |
| Configuration File | `main.tf` |
| Status | Completed |

---

# Solution

## Step 1: Navigate to the Terraform Directory

First, I navigated to the required Terraform working directory.

```bash
cd /home/bob/terraform
```

I verified the current working directory using:

```bash
pwd
```

Expected output:

```text
/home/bob/terraform
```

---

## Step 2: Create the main.tf File

Next, I created the Terraform configuration file.

```bash
vi main.tf
```

The task specifically required all Terraform configuration to be written in a single `main.tf` file without creating additional `.tf` files.

---

## Step 3: Write the Terraform Configuration

I added the following Terraform configuration to create the AWS VPC:

```hcl
resource "aws_vpc" "datacenter_vpc" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "datacenter-vpc"
  }
}
```

### Understanding the Configuration

**1. Resource Type**

```hcl
resource "aws_vpc" "datacenter_vpc"
```

- `resource` defines an infrastructure resource.
- `aws_vpc` specifies that the resource is an AWS VPC.
- `datacenter_vpc` is the Terraform internal resource name.

**2. CIDR Block**

```hcl
cidr_block = "10.0.0.0/16"
```

Defines the IPv4 address range of the VPC.

**3. Name Tag**

```hcl
tags = {
  Name = "datacenter-vpc"
}
```

Assigns the required name to the VPC in AWS.

After adding the configuration, I saved the file.

---

## Step 4: Initialize Terraform

After creating the configuration file, I initialized Terraform.

```bash
terraform init
```

Terraform initialized the working directory and downloaded the required AWS provider plugin.

This step prepares Terraform to communicate with AWS.

---

## Step 5: Review the Terraform Execution Plan

Next, I checked the execution plan:

```bash
terraform plan
```

Terraform analyzed the configuration and displayed the infrastructure changes it intended to perform.

The expected summary was:

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

This confirmed that Terraform planned to create one new resource: the AWS VPC.

---

## Step 6: Apply the Terraform Configuration

After reviewing the plan, I executed:

```bash
terraform apply
```

Terraform displayed the execution plan and requested confirmation.

I entered:

```text
yes
```

Terraform then created the VPC in AWS.

The expected completion message was:

```text
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

---

## Step 7: Verify the Created VPC

Finally, I verified the Terraform-managed infrastructure using:

```bash
terraform show
```

I checked the output for the following configuration:

```hcl
resource "aws_vpc" "datacenter_vpc" {
    cidr_block = "10.0.0.0/16"

    tags = {
        "Name" = "datacenter-vpc"
    }
}
```

This confirmed that the VPC was created with the required CIDR block and Name tag.

---

# Terraform Workflow

The basic Terraform workflow used in this challenge was:

```text
Create main.tf
      |
      v
Write AWS VPC Configuration
      |
      v
terraform init
      |
      v
terraform plan
      |
      v
terraform apply
      |
      v
terraform show
      |
      v
VPC Created Successfully
```

---

# What I Learned

From this challenge, I learned and practiced:

- What an AWS Virtual Private Cloud (VPC) is.
- How Terraform is used for Infrastructure as Code (IaC).
- How to create AWS resources using Terraform.
- How to define an AWS VPC resource.
- How IPv4 CIDR blocks work in AWS networking.
- How to assign tags to AWS resources.
- How to initialize Terraform using `terraform init`.
- How to review infrastructure changes using `terraform plan`.
- How to provision AWS infrastructure using `terraform apply`.
- How to verify Terraform-managed resources using `terraform show`.
- Why keeping infrastructure configuration organized in a single file matters when required by a task.

# Challenge Status

Day 94 — Completed Successfully ✅

**Created an AWS VPC named `datacenter-vpc` using Terraform with the CIDR block `10.0.0.0/16` in the `us-east-1` region.**

100 Days. 100 Challenges. One DevOps Journey. 🚀

I will continue documenting each challenge.
