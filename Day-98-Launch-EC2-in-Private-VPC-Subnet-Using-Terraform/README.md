# Day 98 - Launch EC2 in Private VPC Subnet Using Terraform

## Challenge Overview

This is Day 98 of my **100 Days of DevOps Challenge by KodeKloud**.

The challenge was related to **AWS Infrastructure as Code (IaC) using Terraform**. The task required creating an isolated private AWS infrastructure consisting of a VPC, private subnet, security group, and EC2 instance.

The Nautilus DevOps team required the infrastructure to be created using Terraform in the `/home/bob/terraform` directory.

The main objective was to create a private VPC, launch an EC2 instance inside its private subnet, configure the security group to allow access only from within the VPC CIDR block, and verify that the infrastructure matched the Terraform configuration.

### Challenge Requirement

Create the following AWS resources using Terraform:

1. **VPC:** Create a VPC named `devops-priv-vpc` with CIDR `10.0.0.0/16`.
2. **Subnet:** Create a private subnet named `devops-priv-subnet` with CIDR `10.0.1.0/24` inside the VPC. Disable automatic public IP assignment.
3. **EC2 Instance:** Launch an EC2 instance named `devops-priv-ec2` with instance type `t2.micro` inside the private subnet.
4. **Security Group:** Allow inbound traffic only from within the VPC CIDR block.

### Terraform File Requirements

The task also required organizing the Terraform configuration into three files:

- `main.tf`: All AWS resources must be defined in this file.
- `variables.tf`: Define `KKE_VPC_CIDR` and `KKE_SUBNET_CIDR`.
- `outputs.tf`: Define `KKE_vpc_name`, `KKE_subnet_name`, and `KKE_ec2_private`, returning the resource names.

**Final Verification:** Running `terraform plan` after applying the configuration must display:

```text
No changes. Your infrastructure matches
the configuration.
```

---

## Objectives

The objectives of this challenge are:

- Understand AWS VPC and private subnet configuration.
- Create AWS infrastructure using Terraform.
- Define and use Terraform variables.
- Create a private subnet inside a custom VPC.
- Disable automatic public IP assignment.
- Launch an EC2 instance inside a private subnet.
- Configure a security group with restricted inbound access.
- Understand Terraform resource dependencies.
- Define Terraform outputs.
- Initialize and validate Terraform configuration.
- Apply Terraform configuration to AWS.
- Verify infrastructure using `terraform plan`.
- Understand Infrastructure as Code (IaC).

---

## Environment

| Item | Details |
|------|---------|
| Challenge | 100 Days of DevOps |
| Platform | KodeKloud |
| Day | 98 |
| Cloud Provider | AWS |
| IaC Tool | Terraform |
| Working Directory | `/home/bob/terraform` |
| AWS Region | `us-east-1` |
| VPC Name | `devops-priv-vpc` |
| VPC CIDR | `10.0.0.0/16` |
| Subnet Name | `devops-priv-subnet` |
| Subnet CIDR | `10.0.1.0/24` |
| EC2 Name | `devops-priv-ec2` |
| Instance Type | `t2.micro` |
| Security Group | `devops-priv-sg` |
| Status | Completed |

---

# Solution

## Step 1: Access the Terraform Working Directory

First, I accessed the required Terraform working directory:

```bash
cd /home/bob/terraform
```

I checked the existing files:

```bash
ls -la
```

The Terraform configuration was organized into three files:

```text
terraform/
├── main.tf
├── variables.tf
└── outputs.tf
```

## Step 2: Create variables.tf

I created the `variables.tf` file to define the VPC and subnet CIDR variables.

The required variables were:

- `KKE_VPC_CIDR`
- `KKE_SUBNET_CIDR`

Configuration:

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

These variables allow the CIDR values to be reused in the Terraform resources.

## Step 3: Create main.tf

Next, I created the `main.tf` file.

All AWS infrastructure resources were defined in this single file.

The configuration included:

- AWS provider
- VPC
- Private subnet
- Security group
- EC2 instance
- Amazon Linux AMI data source

### Configure AWS Provider

The AWS provider was configured with the required region:

```hcl
provider "aws" {
  region = "us-east-1"
}
```

### Create VPC

I created the VPC using the required CIDR variable:

```hcl
resource "aws_vpc" "devops_priv_vpc" {
  cidr_block = var.KKE_VPC_CIDR

  tags = {
    Name = "devops-priv-vpc"
  }
}
```

### Create Private Subnet

I created the subnet inside the newly created VPC.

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

The `map_public_ip_on_launch = false` setting disables automatic public IP assignment for instances launched in this subnet.

### Create Security Group

Next, I created a security group attached to the VPC.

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

The inbound rule allows traffic from the VPC CIDR block only.

### Create EC2 Instance

Finally, I created the EC2 instance inside the private subnet.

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

The EC2 instance was configured with:

- Instance type: `t2.micro`
- Private subnet: `devops-priv-subnet`
- Security group: `devops-priv-sg`
- Public IP assignment: Disabled

## Step 4: Create outputs.tf

I created the `outputs.tf` file to display the names of the created AWS resources.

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

These outputs return the resource names after Terraform successfully creates the infrastructure.

## Step 5: Initialize Terraform

After creating all three files, I initialized Terraform:

```bash
terraform init
```

This command downloads and initializes the required AWS provider.

## Step 6: Format Terraform Configuration

I formatted the Terraform configuration files:

```bash
terraform fmt
```

This ensures consistent formatting across the configuration files.

## Step 7: Validate Terraform Configuration

Next, I validated the configuration:

```bash
terraform validate
```

Expected output:

```text
Success! The configuration is valid.
```

This confirmed that the Terraform configuration was syntactically valid.

## Step 8: Preview Infrastructure Using Terraform Plan

Before creating the infrastructure, I executed:

```bash
terraform plan
```

This command displayed the resources Terraform planned to create.

It helped verify the configuration before applying any changes to AWS.

## Step 9: Apply Terraform Configuration

After reviewing the execution plan, I applied the configuration:

```bash
terraform apply
```

Terraform displayed a confirmation prompt.

I entered:

```text
yes
```

Terraform then created the required AWS infrastructure:

- VPC
- Private subnet
- Security group
- EC2 instance

## Step 10: Verify Terraform Outputs

After successful deployment, I checked the resource outputs:

```bash
terraform output
```

Expected resource names:

```text
KKE_ec2_private = "devops-priv-ec2"
KKE_subnet_name = "devops-priv-subnet"
KKE_vpc_name = "devops-priv-vpc"
```

## Step 11: Final Verification

Finally, I executed:

```bash
terraform plan
```

The expected output was:

```text
No changes. Your infrastructure matches
the configuration.
```

This confirmed that the deployed AWS infrastructure matched the Terraform configuration.

---

# Understanding the Terraform Resources

| Resource | Purpose |
|----------|---------|
| `aws_vpc` | Creates the custom VPC. |
| `aws_subnet` | Creates the private subnet. |
| `aws_security_group` | Controls inbound and outbound traffic. |
| `aws_instance` | Creates the EC2 virtual machine. |
| `aws_ami` data source | Retrieves an Amazon Linux AMI. |

## Understanding Terraform Variables

```hcl
var.KKE_VPC_CIDR
```

References the VPC CIDR variable.

```hcl
var.KKE_SUBNET_CIDR
```

References the subnet CIDR variable.

## Understanding Terraform Dependencies

Terraform uses resource references to determine the creation order.

For example:

```hcl
vpc_id = aws_vpc.devops_priv_vpc.id
```

This connects the subnet to the VPC.

Similarly:

```hcl
subnet_id = aws_subnet.devops_priv_subnet.id
```

This launches the EC2 instance inside the subnet.

---

# What I Learned

From this challenge, I learned and practiced:

- How to create AWS infrastructure using Terraform.
- How to configure an AWS provider.
- How to create a custom VPC.
- How CIDR blocks work in AWS networking.
- How to create a private subnet.
- How to disable automatic public IP assignment.
- How to launch an EC2 instance inside a private subnet.
- How to create and configure AWS security groups.
- How to restrict inbound traffic using CIDR blocks.
- How to use Terraform variables.
- How to define Terraform outputs.
- How to understand dependencies between Terraform resources.
- How to initialize Terraform using `terraform init`.
- How to validate configurations using `terraform validate`.
- How to deploy infrastructure using `terraform apply`.
- How to verify infrastructure using `terraform plan`.
- Why Infrastructure as Code is important in DevOps.

# Challenge Status

Day 98 — Completed Successfully ✅

**Private AWS infrastructure deployed using Terraform. VPC, private subnet, security group, and EC2 instance configured successfully.**

100 Days. 100 Challenges. One DevOps Journey. 🚀

I will continue documenting each challenge.
