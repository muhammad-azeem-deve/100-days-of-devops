# Day 96 - Create EC2 Instance Using Terraform

## Challenge Overview

This is Day 96 of my **100 Days of DevOps Challenge by KodeKloud**.

The challenge was related to **AWS Infrastructure as Code (IaC) using Terraform**. The task required creating an EC2 instance on AWS using Terraform configuration instead of manually provisioning it through the AWS Management Console.

The Nautilus DevOps team required a new EC2 instance with specific configurations, including an Amazon Linux AMI, a `t2.micro` instance type, an RSA key pair, and the default security group.

To complete this challenge, I used Terraform resources and data sources in the `main.tf` file to generate an SSH key pair, register the public key in AWS, save the private key locally, retrieve the default VPC and security group, and provision the EC2 instance.

### Challenge Requirement

Create an EC2 instance using Terraform with the following requirements:

- Create all Terraform configurations inside `/home/bob/terraform`.
- Use only the existing `main.tf` file for the configuration.
- Do not create another `.tf` file because `provider.tf` already exists.
- Create an EC2 instance named `devops-ec2`.
- Use the Amazon Linux AMI `ami-0c101f26f147fa7fd`.
- Set the instance type to `t2.micro`.
- Generate a new RSA key pair named `devops-kp`.
- Save the private key as `devops-kp.pem`.
- Attach the default security group from the default VPC.
- Provision all resources using Terraform.

---

## Objectives

The objectives of this challenge are:

- Understand Infrastructure as Code (IaC).
- Navigate the Terraform working directory.
- Understand Terraform resources and data sources.
- Generate an RSA private and public key using Terraform.
- Create an AWS key pair using the generated public key.
- Save the private key locally using the `local_file` resource.
- Retrieve the default VPC using a Terraform data source.
- Retrieve the default security group.
- Create an EC2 instance using Terraform.
- Initialize and validate Terraform configuration.
- Preview infrastructure changes using `terraform plan`.
- Provision AWS resources using `terraform apply`.
- Verify created resources using `terraform state list`.

---

## Environment

| Item | Details |
|------|---------|
| Challenge | 100 Days of DevOps |
| Platform | KodeKloud |
| Day | 96 |
| Cloud Provider | AWS |
| Infrastructure Tool | Terraform |
| Working Directory | `/home/bob/terraform` |
| Configuration File | `main.tf` |
| EC2 Instance Name | `devops-ec2` |
| AMI ID | `ami-0c101f26f147fa7fd` |
| Instance Type | `t2.micro` |
| Key Pair Name | `devops-kp` |
| Key Type | RSA |
| Private Key File | `devops-kp.pem` |
| Security Group | Default Security Group |
| Status | Completed |

---

# Solution

## Step 1: Navigate to the Terraform Directory

First, I accessed the Terraform working directory:

```bash
cd /home/bob/terraform
```

Then I checked the existing files:

```bash
ls -la
```

The directory already contained `provider.tf`, so I used the existing `main.tf` file for all the remaining Terraform configurations.

**Important:** I did not create another `.tf` file.

---

## Step 2: Create the main.tf File

I opened the existing Terraform configuration file:

```bash
vi main.tf
```

I added the required Terraform resources and data sources.

The configuration included:

1. `tls_private_key` - Generates an RSA key pair.
2. `aws_key_pair` - Registers the public key in AWS.
3. `local_file` - Saves the private key locally.
4. `aws_vpc` data source - Retrieves the default VPC.
5. `aws_security_group` data source - Retrieves the default security group.
6. `aws_instance` - Creates the EC2 instance.

---

## Step 3: Generate an RSA Private Key

I used the `tls_private_key` resource to generate an RSA key pair.

```hcl
resource "tls_private_key" "devops_key" {
  algorithm = "RSA"
  rsa_bits  = 4096
}
```

This generated two keys:

- Private key
- Public key

The public key was used to create the AWS key pair, while the private key was saved locally.

---

## Step 4: Create an AWS Key Pair

Next, I used the `aws_key_pair` resource to register the generated public key in AWS.

```hcl
resource "aws_key_pair" "devops_kp" {
  key_name   = "devops-kp"
  public_key = tls_private_key.devops_key.public_key_openssh
}
```

The key pair name was:

```text
devops-kp
```

This key pair can be associated with the EC2 instance for SSH authentication.

---

## Step 5: Save the Private Key Locally

I used the `local_file` resource to save the generated private key.

```hcl
resource "local_file" "private_key" {
  content         = tls_private_key.devops_key.private_key_pem
  filename        = "${path.module}/devops-kp.pem"
  file_permission = "0400"
}
```

This created the following file:

```text
devops-kp.pem
```

The file permission was set to `0400` to protect the private key.

---

## Step 6: Retrieve the Default VPC

Instead of creating a new VPC, I used a Terraform data source to retrieve the existing default VPC.

```hcl
data "aws_vpc" "default" {
  default = true
}
```

This allowed Terraform to identify the default VPC in the configured AWS region.

---

## Step 7: Retrieve the Default Security Group

Next, I retrieved the default security group associated with the default VPC.

```hcl
data "aws_security_group" "default" {
  name   = "default"
  vpc_id = data.aws_vpc.default.id
}
```

This ensured that the EC2 instance would use the existing default security group instead of creating a new one.

---

## Step 8: Create the EC2 Instance

Finally, I used the `aws_instance` resource to create the required EC2 instance.

```hcl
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

The EC2 instance was configured with:

- Required Amazon Linux AMI.
- `t2.micro` instance type.
- Newly created `devops-kp` key pair.
- Default security group.
- Name tag `devops-ec2`.

---

## Step 9: Initialize Terraform

After completing the configuration, I initialized Terraform:

```bash
terraform init
```

This downloaded and initialized the required Terraform providers.

---

## Step 10: Validate Terraform Configuration

I checked whether the configuration was valid:

```bash
terraform validate
```

This verified the Terraform configuration syntax.

---

## Step 11: Preview Infrastructure Changes

Before creating the resources, I executed:

```bash
terraform plan
```

Terraform displayed the resources that would be created.

The expected result was:

```text
Plan: 4 to add, 0 to change, 0 to destroy.
```

---

## Step 12: Apply Terraform Configuration

After reviewing the execution plan, I created the AWS resources:

```bash
terraform apply
```

Terraform requested confirmation before provisioning the resources.

I entered:

```text
yes
```

Terraform successfully created all four resources without errors.

Expected result:

```text
Apply complete! Resources: 4 added, 0 changed, 0 destroyed.
```

---

## Step 13: Verify Terraform Resources

Finally, I verified the created resources using:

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

This confirmed that the EC2 instance, AWS key pair, local private key, and RSA key resource were successfully created.

---

# Understanding Terraform Resources and Data Sources

### Terraform Resources

Resources are used to create and manage infrastructure.

| Resource | Purpose |
|----------|---------|
| `tls_private_key` | Generates an RSA key pair |
| `aws_key_pair` | Registers the public key in AWS |
| `local_file` | Saves the private key locally |
| `aws_instance` | Creates the EC2 instance |

### Terraform Data Sources

Data sources retrieve information about existing infrastructure without creating new resources.

| Data Source | Purpose |
|-------------|---------|
| `aws_vpc` | Retrieves the default VPC |
| `aws_security_group` | Retrieves the default security group |

---

# What I Learned

From this challenge, I learned and practiced:

- What Infrastructure as Code (IaC) means.
- How Terraform automates AWS infrastructure provisioning.
- How to work with Terraform configuration files.
- How to use the `tls_private_key` resource.
- How to generate RSA keys using Terraform.
- How to create an AWS key pair using `aws_key_pair`.
- How to save a private key using `local_file`.
- How to retrieve existing AWS resources using data sources.
- How to identify the default VPC and security group.
- How to create an EC2 instance using Terraform.
- How to use `terraform init`, `terraform validate`, and `terraform plan`.
- How to provision infrastructure using `terraform apply`.
- How to verify created resources using `terraform state list`.
- Why private keys and Terraform state files must be protected.

# Challenge Status

Day 96 — Completed Successfully ✅

**Created an AWS EC2 instance using Terraform with an RSA key pair and the default security group.**

4 Resources Added. 0 Errors. Infrastructure Successfully Provisioned.

100 Days. 100 Challenges. One DevOps Journey. 🚀

I will continue documenting each challenge.
