# Day 96 - Commands

This file contains the commands used during **Day 96 of my 100 Days of DevOps Challenge by KodeKloud**.

The objective was to create an AWS EC2 instance using Terraform with an RSA key pair, a private key file, and the default security group.

---

# Step 1: Navigate to Terraform Directory

Move to the required working directory:

```bash
cd /home/bob/terraform
```

Check existing files:

```bash
ls -la
```

---

# Step 2: Open main.tf

Open the existing Terraform configuration file:

```bash
vi main.tf
```

Add the required Terraform resources and data sources.

---

# Step 3: Initialize Terraform

Initialize the Terraform working directory:

```bash
terraform init
```

---

# Step 4: Validate Terraform Configuration

Check the Terraform configuration:

```bash
terraform validate
```

---

# Step 5: Preview Infrastructure Changes

Generate and review the execution plan:

```bash
terraform plan
```

Expected summary:

```text
Plan: 4 to add, 0 to change, 0 to destroy.
```

---

# Step 6: Apply Terraform Configuration

Create the required AWS resources:

```bash
terraform apply
```

Confirm the operation:

```text
yes
```

Expected result:

```text
Apply complete! Resources: 4 added, 0 changed, 0 destroyed.
```

---

# Step 7: Verify Terraform Resources

List the resources created by Terraform:

```bash
terraform state list
```

Expected output:

```text
aws_instance.devops_ec2
aws_key_pair.devops_kp
local_file.private_key
tls_private_key.devops_key
```

---

# Step 8: Verify Private Key File

Check whether the private key was generated:

```bash
ls -l devops-kp.pem
```

Check its permissions:

```bash
stat -c "%a %n" devops-kp.pem
```

Expected output:

```text
400 devops-kp.pem
```

---

# Step 9: Verify Terraform State

Check detailed information about the EC2 instance:

```bash
terraform state show aws_instance.devops_ec2
```

Check the AWS key pair:

```bash
terraform state show aws_key_pair.devops_kp
```

Check the generated RSA key resource:

```bash
terraform state show tls_private_key.devops_key
```

---

# Quick Command Summary

```bash
# Navigate to Terraform directory
cd /home/bob/terraform

# Check existing files
ls -la

# Open Terraform configuration
vi main.tf

# Initialize Terraform
terraform init

# Validate configuration
terraform validate

# Preview infrastructure changes
terraform plan

# Create AWS resources
terraform apply

# Confirm execution
yes

# Verify created resources
terraform state list

# Check private key file
ls -l devops-kp.pem

# Verify private key permissions
stat -c "%a %n" devops-kp.pem

# Inspect EC2 instance
terraform state show aws_instance.devops_ec2
```

---

# Important Terraform Commands

## terraform init

```bash
terraform init
```

Initializes the Terraform working directory and downloads the required providers.

## terraform validate

```bash
terraform validate
```

Checks the configuration for syntax and structural errors.

## terraform plan

```bash
terraform plan
```

Displays the infrastructure changes Terraform intends to perform.

## terraform apply

```bash
terraform apply
```

Applies the configuration and creates the required infrastructure.

## terraform state list

```bash
terraform state list
```

Displays all resources currently managed by Terraform.

## terraform state show

```bash
terraform state show aws_instance.devops_ec2
```

Displays detailed information about a specific resource in the Terraform state.

---

# Important Terraform Resources

```hcl
# Generate RSA Key
resource "tls_private_key" "devops_key" {
  algorithm = "RSA"
  rsa_bits  = 4096
}

# Create AWS Key Pair
resource "aws_key_pair" "devops_kp" {
  key_name   = "devops-kp"
  public_key = tls_private_key.devops_key.public_key_openssh
}

# Save Private Key
resource "local_file" "private_key" {
  content         = tls_private_key.devops_key.private_key_pem
  filename        = "${path.module}/devops-kp.pem"
  file_permission = "0400"
}

# Get Default VPC
data "aws_vpc" "default" {
  default = true
}

# Get Default Security Group
data "aws_security_group" "default" {
  name   = "default"
  vpc_id = data.aws_vpc.default.id
}

# Create EC2 Instance
resource "aws_instance" "devops_ec2" {
  ami                    = "ami-0c101f26f147fa7fd"
  instance_type          = "t2.micro"
  key_name               = aws_key_pair.devops_kp.key_name
  vpc_security_group_ids = [
    data.aws_security_group.default.id
  ]

  tags = {
    Name = "devops-ec2"
  }
}
```

---

# Expected Final Result

```text
Terraform Apply Complete!

Resources Added:     4
Resources Changed:   0
Resources Destroyed: 0
```

Created resources:

```text
1. tls_private_key.devops_key
2. aws_key_pair.devops_kp
3. local_file.private_key
4. aws_instance.devops_ec2
```

---

# Important Lesson

Terraform allows DevOps engineers to create and manage cloud infrastructure through code instead of manually creating resources.

For this challenge, the most important commands were:

```bash
terraform init
terraform validate
terraform plan
terraform apply
terraform state list
```

The most important lesson was understanding how Terraform resources and data sources work together to provision AWS infrastructure.

**Day 96 completed successfully.** 🚀
