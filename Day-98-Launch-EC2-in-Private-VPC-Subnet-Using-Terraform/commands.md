# Day 98 - Commands

This file contains the commands used during **Day 98 of my 100 Days of DevOps Challenge by KodeKloud**.

The objective was to create a private AWS infrastructure using Terraform, including a VPC, private subnet, security group, and EC2 instance.

---

# Step 1: Access Terraform Working Directory

Navigate to the Terraform directory:

```bash
cd /home/bob/terraform
```

Check existing files:

```bash
ls -la
```

---

# Step 2: Create Terraform Files

Create the required configuration files:

```bash
touch main.tf variables.tf outputs.tf
```

Open the files:

```bash
vi main.tf
vi variables.tf
vi outputs.tf
```

---

# Step 3: Configure variables.tf

Define the VPC and subnet CIDR variables.

```hcl
variable "KKE_VPC_CIDR" {
  description = "CIDR block for the private VPC"
  type        = string
  default     = "10.0.0.0/16"
}

variable "KKE_SUBNET_CIDR" {
  description = "CIDR block for the private subnet"
  type        = string
  default     = "10.0.1.0/24"
}
```

---

# Step 4: Configure main.tf

Configure the AWS provider:

```hcl
provider "aws" {
  region = "us-east-1"
}
```

Create the VPC:

```hcl
resource "aws_vpc" "devops_priv_vpc" {
  cidr_block = var.KKE_VPC_CIDR

  tags = {
    Name = "devops-priv-vpc"
  }
}
```

Create the private subnet:

```hcl
resource "aws_subnet" "devops_priv_subnet" {
  vpc_id                  = aws_vpc.devops_priv_vpc.id
  cidr_block              = var.KKE_SUBNET_CIDR
  map_public_ip_on_launch = false

  tags = {
    Name = "devops-priv-subnet"
  }
}
```

Create the security group:

```hcl
resource "aws_security_group" "devops_priv_sg" {
  name        = "devops-priv-sg"
  description = "Allow traffic only from within the VPC"
  vpc_id      = aws_vpc.devops_priv_vpc.id

  ingress {
    description = "Allow traffic from VPC CIDR"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = [var.KKE_VPC_CIDR]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "devops-priv-sg"
  }
}
```

Create the EC2 instance:

```hcl
resource "aws_instance" "devops_priv_ec2" {
  ami                         = data.aws_ami.amazon_linux.id
  instance_type               = "t2.micro"
  subnet_id                   = aws_subnet.devops_priv_subnet.id
  vpc_security_group_ids      = [aws_security_group.devops_priv_sg.id]
  associate_public_ip_address = false

  tags = {
    Name = "devops-priv-ec2"
  }
}
```

---

# Step 5: Configure outputs.tf

```hcl
output "KKE_vpc_name" {
  description = "Name of the VPC"
  value       = aws_vpc.devops_priv_vpc.tags["Name"]
}

output "KKE_subnet_name" {
  description = "Name of the private subnet"
  value       = aws_subnet.devops_priv_subnet.tags["Name"]
}

output "KKE_ec2_private" {
  description = "Name of the private EC2 instance"
  value       = aws_instance.devops_priv_ec2.tags["Name"]
}
```

---

# Step 6: Initialize Terraform

```bash
terraform init
```

This initializes Terraform and downloads the required AWS provider.

---

# Step 7: Format Terraform Files

```bash
terraform fmt
```

---

# Step 8: Validate Terraform Configuration

```bash
terraform validate
```

Expected output:

```text
Success! The configuration is valid.
```

---

# Step 9: Preview Infrastructure

```bash
terraform plan
```

This displays the resources that Terraform plans to create.

---

# Step 10: Apply Terraform Configuration

```bash
terraform apply
```

Enter:

```text
yes
```

Terraform will create the required AWS resources.

---

# Step 11: Verify Terraform Outputs

```bash
terraform output
```

Expected output:

```text
KKE_ec2_private = "devops-priv-ec2"
KKE_subnet_name = "devops-priv-subnet"
KKE_vpc_name = "devops-priv-vpc"
```

---

# Step 12: Final Verification

Run:

```bash
terraform plan
```

Expected output:

```text
No changes. Your infrastructure matches
the configuration.
```

---

# Quick Command Summary

```bash
# Navigate to Terraform directory
cd /home/bob/terraform

# Create Terraform files
touch main.tf variables.tf outputs.tf

# List files
ls -la

# Initialize Terraform
terraform init

# Format Terraform files
terraform fmt

# Validate configuration
terraform validate

# Preview infrastructure
terraform plan

# Deploy infrastructure
terraform apply

# Verify outputs
terraform output

# Final verification
terraform plan
```

---

# Important Terraform Commands

| Command | Purpose |
|---------|---------|
| `terraform init` | Initializes Terraform and downloads providers. |
| `terraform fmt` | Formats Terraform configuration files. |
| `terraform validate` | Checks configuration validity. |
| `terraform plan` | Previews infrastructure changes. |
| `terraform apply` | Creates or updates infrastructure. |
| `terraform output` | Displays configured outputs. |
| `terraform state list` | Lists resources tracked in Terraform state. |

---

# Important Lesson

In Terraform, the main workflow is:

```text
Write Configuration
        |
        v
terraform init
        |
        v
terraform fmt
        |
        v
terraform validate
        |
        v
terraform plan
        |
        v
terraform apply
        |
        v
terraform output
        |
        v
Final terraform plan
        |
        v
No Changes
```

The most important final verification command for this challenge was:

```bash
terraform plan
```

Expected result:

```text
No changes. Your infrastructure matches
the configuration.
```

This confirms that the actual infrastructure matches the Terraform configuration.

**Day 98 completed successfully.** 🚀
