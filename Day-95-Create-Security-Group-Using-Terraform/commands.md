# Day 95 - Commands

This file contains the commands used during **Day 95 of my 100 Days of DevOps Challenge by KodeKloud**.

The objective was to create an AWS Security Group named `nautilus-sg` using Terraform in the default VPC of the `us-east-1` region.

---

# Step 1: Navigate to Terraform Directory

```bash
cd /home/bob/terraform
```

Check the current directory:

```bash
pwd
```

List the available files:

```bash
ls -la
```

---

# Step 2: Create Terraform Configuration File

Create or open the `main.tf` file:

```bash
vi main.tf
```

---

# Step 3: Write Terraform Configuration

Add the following configuration to `main.tf`:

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

Save and exit the file.

---

# Step 4: Initialize Terraform

Initialize the Terraform working directory:

```bash
terraform init
```

This downloads the required AWS provider.

---

# Step 5: Validate Terraform Configuration

Check the configuration for syntax errors:

```bash
terraform validate
```

Expected output:

```text
Success! The configuration is valid.
```

---

# Step 6: Format Terraform Configuration

Format the Terraform configuration:

```bash
terraform fmt
```

This automatically formats the `.tf` files according to standard Terraform formatting rules.

---

# Step 7: Preview Infrastructure Changes

Generate and review the execution plan:

```bash
terraform plan
```

This displays the infrastructure Terraform intends to create.

---

# Step 8: Apply Terraform Configuration

Create the AWS Security Group:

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

# Step 9: Verify Terraform State

List the resources managed by Terraform:

```bash
terraform state list
```

Expected output:

```text
aws_security_group.nautilus_sg
```

---

# Step 10: Inspect Security Group Details

Display the specific Security Group details:

```bash
terraform state show aws_security_group.nautilus_sg
```

This displays the resource attributes and configured ingress rules.

---

# Step 11: Verify Complete Terraform State

Run:

```bash
terraform show
```

This displays the infrastructure configuration stored in the Terraform state.

---

# Quick Command Summary

```bash
# Navigate to Terraform directory
cd /home/bob/terraform

# Check working directory
pwd

# List files
ls -la

# Create Terraform configuration
vi main.tf

# Initialize Terraform
terraform init

# Validate configuration
terraform validate

# Format configuration
terraform fmt

# Preview changes
terraform plan

# Create AWS Security Group
terraform apply

# Confirm by typing yes

# List Terraform resources
terraform state list

# Inspect Security Group
terraform state show aws_security_group.nautilus_sg

# Display complete Terraform state
terraform show
```

---

# Important Terraform Commands

| Command | Purpose |
|---------|---------|
| `terraform init` | Initializes Terraform and downloads providers. |
| `terraform validate` | Checks configuration syntax and validity. |
| `terraform fmt` | Formats Terraform files. |
| `terraform plan` | Previews infrastructure changes. |
| `terraform apply` | Creates or updates infrastructure. |
| `terraform state list` | Lists resources in Terraform state. |
| `terraform state show` | Displays details of a specific resource. |
| `terraform show` | Displays the current Terraform state. |

---

# Important Lesson

Terraform allows DevOps engineers to create and manage cloud infrastructure using code instead of manually configuring every resource through the AWS Console.

For this challenge, the most important Terraform commands were:

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

The important resource verification commands were:

```bash
terraform state list
terraform state show aws_security_group.nautilus_sg
terraform show
```

The final AWS Security Group was:

```text
Name: nautilus-sg
ID: sg-48a8c12c46f9d5bf2
Region: us-east-1
```

**Day 95 completed successfully.** 🚀
