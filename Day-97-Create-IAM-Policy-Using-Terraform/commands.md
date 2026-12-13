# Day 97 - Commands

This file contains the commands used during **Day 97 of my 100 Days of DevOps Challenge by KodeKloud**.

The objective was to create an AWS IAM policy named `iampolicy_kareem` using Terraform and provide read-only access to EC2 instances, AMIs, and snapshots.

---

# Step 1: Navigate to Terraform Directory

Access the Terraform working directory:

```bash
cd /home/bob/terraform
```

Verify the current directory:

```bash
pwd
```

---

# Step 2: Create the main.tf File

Open the Terraform configuration file:

```bash
vi main.tf
```

Add the following Terraform configuration:

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_iam_policy" "iampolicy_kareem" {
  name = "iampolicy_kareem"

  policy = jsonencode({
    Version = "2012-10-17"

    Statement = [
      {
        Effect = "Allow"

        Action = [
          "ec2:DescribeInstances",
          "ec2:DescribeImages",
          "ec2:DescribeSnapshots"
        ]

        Resource = "*"
      }
    ]
  })
}
```

Save and exit the file.

---

# Step 3: Initialize Terraform

Initialize the Terraform working directory:

```bash
terraform init
```

This downloads the required AWS provider and initializes Terraform.

---

# Step 4: Validate Terraform Configuration

Check the configuration for errors:

```bash
terraform validate
```

Expected output:

```text
Success! The configuration is valid.
```

---

# Step 5: Format Terraform Configuration

Format the Terraform configuration file:

```bash
terraform fmt
```

This automatically formats the Terraform code according to standard formatting conventions.

---

# Step 6: Preview Terraform Changes

Generate and review the execution plan:

```bash
terraform plan
```

Expected summary:

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

---

# Step 7: Apply Terraform Configuration

Create the IAM policy:

```bash
terraform apply
```

When Terraform asks for confirmation, enter:

```text
yes
```

Terraform will create the IAM policy in AWS.

---

# Step 8: Verify Terraform State

List all resources managed by Terraform:

```bash
terraform state list
```

Expected output:

```text
aws_iam_policy.iampolicy_kareem
```

---

# Step 9: Inspect IAM Policy Details

View the details of the created IAM policy:

```bash
terraform state show aws_iam_policy.iampolicy_kareem
```

This displays the resource information stored in the Terraform state.

---

# Quick Command Summary

```bash
# Navigate to Terraform directory
cd /home/bob/terraform

# Check working directory
pwd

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

# Apply configuration
terraform apply

# Verify created resources
terraform state list

# Inspect IAM policy
terraform state show aws_iam_policy.iampolicy_kareem
```

---

# IAM Policy Configuration

The policy created in this challenge allows the following EC2 actions:

```text
ec2:DescribeInstances
ec2:DescribeImages
ec2:DescribeSnapshots
```

The policy uses:

```hcl
Effect = "Allow"
```

to grant the specified permissions.

It also uses:

```hcl
Resource = "*"
```

because these EC2 Describe actions do not support resource-level permissions.

---

# Important Terraform Commands

| Command | Purpose |
|---------|---------|
| `terraform init` | Initializes Terraform and downloads providers. |
| `terraform validate` | Checks configuration validity. |
| `terraform fmt` | Formats Terraform configuration files. |
| `terraform plan` | Previews infrastructure changes. |
| `terraform apply` | Creates or updates infrastructure. |
| `terraform state list` | Lists resources in Terraform state. |
| `terraform state show` | Displays details of a specific resource. |

---

# Important Lesson

Terraform allows us to create and manage AWS resources using configuration files instead of manually creating them through the AWS Console.

For this challenge, the most important Terraform resource was:

```hcl
resource "aws_iam_policy" "iampolicy_kareem"
```

The most important IAM permissions were:

```hcl
Action = [
  "ec2:DescribeInstances",
  "ec2:DescribeImages",
  "ec2:DescribeSnapshots"
]
```

The final verification command was:

```bash
terraform state list
```

Expected resource:

```text
aws_iam_policy.iampolicy_kareem
```

**Day 97 completed successfully.** 🚀
