# Day 94 - Commands

This file contains the commands used during **Day 94 of my 100 Days of DevOps Challenge by KodeKloud (AWS)**.

The objective was to create an AWS VPC named `datacenter-vpc` using Terraform with the CIDR block `10.0.0.0/16` in the `us-east-1` region.

---

# Step 1: Navigate to Terraform Directory

Navigate to the required working directory:

```bash
cd /home/bob/terraform
```

Verify the directory:

```bash
pwd
```

Expected output:

```text
/home/bob/terraform
```

---

# Step 2: Create main.tf

Create the Terraform configuration file:

```bash
vi main.tf
```

---

# Step 3: Add Terraform Configuration

Add the following code inside `main.tf`:

```hcl
resource "aws_vpc" "datacenter_vpc" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "datacenter-vpc"
  }
}
```

Save and exit the file.

---

# Step 4: Verify Configuration File

Check the contents of the Terraform file:

```bash
cat main.tf
```

Expected configuration:

```hcl
resource "aws_vpc" "datacenter_vpc" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "datacenter-vpc"
  }
}
```

---

# Step 5: Initialize Terraform

Initialize Terraform and download the required provider:

```bash
terraform init
```

Expected result:

```text
Terraform has been successfully initialized!
```

---

# Step 6: Check Terraform Execution Plan

Review the changes Terraform will make:

```bash
terraform plan
```

Expected summary:

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

---

# Step 7: Apply Terraform Configuration

Create the AWS VPC:

```bash
terraform apply
```

When Terraform asks for confirmation, enter:

```text
yes
```

Expected result:

```text
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

---

# Step 8: Verify the Created VPC

Display the Terraform-managed infrastructure:

```bash
terraform show
```

Check the output for:

```text
aws_vpc.datacenter_vpc
```

Verify the following values:

```text
cidr_block = "10.0.0.0/16"

tags = {
  "Name" = "datacenter-vpc"
}
```

---

# Quick Command Summary

```bash
# Navigate to Terraform directory
cd /home/bob/terraform

# Verify working directory
pwd

# Create Terraform configuration file
vi main.tf

# Check configuration
cat main.tf

# Initialize Terraform
terraform init

# Review execution plan
terraform plan

# Apply configuration
terraform apply

# Enter yes when prompted

# Verify created infrastructure
terraform show
```

---

# Important Terraform Commands

## 1. terraform init

```bash
terraform init
```

Initializes the Terraform working directory and downloads the required provider plugins.

## 2. terraform plan

```bash
terraform plan
```

Displays the changes Terraform intends to make before creating infrastructure.

## 3. terraform apply

```bash
terraform apply
```

Applies the Terraform configuration and creates the required AWS resources.

## 4. terraform show

```bash
terraform show
```

Displays the infrastructure managed by Terraform.

---

# Important Terraform Configuration

The main configuration used in this challenge was:

```hcl
resource "aws_vpc" "datacenter_vpc" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "datacenter-vpc"
  }
}
```

### Configuration Details

```text
Resource Type  → aws_vpc
Resource Name  → datacenter_vpc
VPC Name       → datacenter-vpc
CIDR Block     → 10.0.0.0/16
AWS Region     → us-east-1
File Name      → main.tf
```

---

# Important Lesson

Terraform allows us to create and manage cloud infrastructure through code instead of manually creating resources through the AWS Console.

The four important commands used in this challenge were:

```bash
terraform init
terraform plan
terraform apply
terraform show
```

**Day 94 completed successfully.** 🚀
