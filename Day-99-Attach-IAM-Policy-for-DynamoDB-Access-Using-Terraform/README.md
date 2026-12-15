# Day 99 - Attach IAM Policy for DynamoDB Access Using Terraform

## Challenge Overview

This is Day 99 of my **100 Days of DevOps Challenge by KodeKloud**.

The challenge was related to **AWS DynamoDB, IAM Roles, IAM Policies, and Terraform**. The task required provisioning a secure DynamoDB setup for the Nautilus DevOps Team using Terraform.

The objective was to create a DynamoDB table, an IAM role trusted by the EC2 service, and a read-only IAM policy that allows only specific DynamoDB actions on the created table.

All resources were managed using Terraform configuration files.

### Challenge Requirement

Using Terraform, create the following AWS resources:

1. A DynamoDB table named `xfusion-table`.
2. An IAM role named `xfusion-role`.
3. An IAM policy named `xfusion-readonly-policy`.
4. Attach the IAM policy to the IAM role.

The DynamoDB table must use:

- Billing mode: `PAY_PER_REQUEST`
- Partition key: `id`
- Attribute type: String

The IAM role must allow only the EC2 service to assume it.

The IAM policy must allow only the following DynamoDB actions:

```text
dynamodb:GetItem
dynamodb:Scan
dynamodb:Query
```

The policy must provide access only to the ARN of the newly created DynamoDB table.

---

## Objectives

The objectives of this challenge are:

- Understand Infrastructure as Code (IaC) using Terraform.
- Create an AWS DynamoDB table using Terraform.
- Configure DynamoDB with on-demand billing.
- Define a string partition key named `id`.
- Create an IAM role with an EC2 trust relationship.
- Create a custom IAM read-only policy.
- Allow only `GetItem`, `Scan`, and `Query` actions.
- Restrict policy access to a specific DynamoDB table ARN.
- Attach the IAM policy to the IAM role.
- Use Terraform variables to manage resource names.
- Configure Terraform outputs to display resource information.
- Initialize, validate, plan, and apply Terraform configurations.
- Verify that the infrastructure matches the Terraform configuration.

---

## Environment

| Item | Details |
|------|---------|
| Challenge | 100 Days of DevOps |
| Platform | KodeKloud |
| Day | 99 |
| Cloud Provider | AWS |
| Infrastructure Tool | Terraform |
| Working Directory | `/home/bob/terraform` |
| Database Service | Amazon DynamoDB |
| Table Name | `xfusion-table` |
| Billing Mode | `PAY_PER_REQUEST` |
| Partition Key | `id` |
| IAM Role | `xfusion-role` |
| IAM Policy | `xfusion-readonly-policy` |
| Trusted Service | EC2 |
| Allowed Actions | GetItem, Scan, Query |
| Resources | 4 |
| Status | Completed |

---

# Solution

## Step 1: Access the Terraform Working Directory

First, I accessed the Terraform working directory:

```bash
cd /home/bob/terraform
```

I used this directory to create and manage all Terraform configuration files.

---

## Step 2: Create variables.tf

I created the `variables.tf` file to declare the three required variables.

The variables were:

- `KKE_TABLE_NAME`
- `KKE_ROLE_NAME`
- `KKE_POLICY_NAME`

Configuration:

```hcl
variable "KKE_TABLE_NAME" {
  description = "DynamoDB table name"
  type        = string
}

variable "KKE_ROLE_NAME" {
  description = "IAM role name"
  type        = string
}

variable "KKE_POLICY_NAME" {
  description = "IAM policy name"
  type        = string
}
```

These variables allow Terraform to use configurable names instead of hardcoding resource names in the main configuration.

---

## Step 3: Create terraform.tfvars

Next, I created `terraform.tfvars` to assign values to the declared variables.

Configuration:

```hcl
KKE_TABLE_NAME  = "xfusion-table"
KKE_ROLE_NAME   = "xfusion-role"
KKE_POLICY_NAME = "xfusion-readonly-policy"
```

This file provides the actual names that Terraform uses when creating the AWS resources.

---

## Step 4: Create main.tf

The `main.tf` file contains the main Terraform configuration.

I defined four AWS resources in this file.

### 4.1 Create DynamoDB Table

First, I created the DynamoDB table named `xfusion-table`.

```hcl
resource "aws_dynamodb_table" "xfusion_table" {
  name         = var.KKE_TABLE_NAME
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"

  attribute {
    name = "id"
    type = "S"
  }
}
```

Explanation:

- `name` specifies the DynamoDB table name.
- `billing_mode` uses on-demand billing.
- `hash_key` defines the partition key.
- `type = "S"` means the partition key is a string.

### 4.2 Create IAM Role

Next, I created an IAM role named `xfusion-role`.

```hcl
resource "aws_iam_role" "xfusion_role" {
  name = var.KKE_ROLE_NAME

  assume_role_policy = jsonencode({
    Version = "2012-10-17"

    Statement = [
      {
        Effect = "Allow"

        Principal = {
          Service = "ec2.amazonaws.com"
        }

        Action = "sts:AssumeRole"
      }
    ]
  })
}
```

Explanation:

- `aws_iam_role` creates the IAM role.
- `name` assigns the role name.
- `assume_role_policy` defines the trust relationship.
- `ec2.amazonaws.com` allows the EC2 service to assume the role.
- `sts:AssumeRole` is the action used to assume an IAM role.

### 4.3 Create IAM Read-Only Policy

Next, I created the IAM policy named `xfusion-readonly-policy`.

```hcl
resource "aws_iam_policy" "xfusion_readonly_policy" {
  name = var.KKE_POLICY_NAME

  policy = jsonencode({
    Version = "2012-10-17"

    Statement = [
      {
        Effect = "Allow"

        Action = [
          "dynamodb:GetItem",
          "dynamodb:Scan",
          "dynamodb:Query"
        ]

        Resource = aws_dynamodb_table.xfusion_table.arn
      }
    ]
  })
}
```

Explanation:

The policy allows only three DynamoDB read operations:

- `GetItem` – Read a specific item.
- `Scan` – Read items from the table.
- `Query` – Retrieve items based on key conditions.

The `Resource` property references the ARN of the DynamoDB table created by Terraform.

This follows the **Principle of Least Privilege**, because the policy does not grant access to every DynamoDB table.

### 4.4 Attach IAM Policy to IAM Role

Finally, I attached the IAM policy to the IAM role.

```hcl
resource "aws_iam_role_policy_attachment" "xfusion_attachment" {
  role       = aws_iam_role.xfusion_role.name
  policy_arn = aws_iam_policy.xfusion_readonly_policy.arn
}
```

Explanation:

- `role` identifies the IAM role.
- `policy_arn` identifies the IAM policy.
- The attachment connects the read-only policy to the role.

This completes the IAM configuration.

---

## Step 5: Create outputs.tf

Next, I created `outputs.tf` to display the names of the created resources.

Configuration:

```hcl
output "dynamodb_table_name" {
  value = aws_dynamodb_table.xfusion_table.name
}

output "iam_role_name" {
  value = aws_iam_role.xfusion_role.name
}

output "iam_policy_name" {
  value = aws_iam_policy.xfusion_readonly_policy.name
}
```

These outputs make it easier to verify the resource names after Terraform deployment.

---

## Step 6: Initialize Terraform

After creating all configuration files, I initialized Terraform.

```bash
terraform init
```

This command initializes the working directory and downloads the required Terraform providers.

---

## Step 7: Validate Terraform Configuration

Next, I validated the configuration:

```bash
terraform validate
```

Expected output:

```text
Success! The configuration is valid.
```

This confirms that the Terraform configuration is syntactically valid.

---

## Step 8: Preview Infrastructure Changes

Before creating the resources, I checked the execution plan:

```bash
terraform plan
```

Terraform analyzed the configuration and displayed the resources that would be created.

The expected resources were:

1. DynamoDB table.
2. IAM role.
3. IAM policy.
4. IAM role policy attachment.

---

## Step 9: Apply Terraform Configuration

After validating and reviewing the execution plan, I applied the configuration:

```bash
terraform apply
```

Terraform displayed the proposed infrastructure changes.

I confirmed the deployment by entering:

```text
yes
```

Terraform successfully created the required AWS resources.

---

## Step 10: Verify Terraform Outputs

After successful deployment, I checked the outputs:

```bash
terraform output
```

Expected values:

```text
dynamodb_table_name = "xfusion-table"
iam_policy_name     = "xfusion-readonly-policy"
iam_role_name       = "xfusion-role"
```

This confirmed that the required resource names were configured correctly.

---

## Step 11: Final Terraform Verification

Finally, I executed:

```bash
terraform plan
```

Expected result:

```text
No changes. Your infrastructure matches the configuration.
```

This confirmed that Terraform's state matched the configuration and no additional infrastructure changes were required.

---

# Final Terraform Project Structure

The final working directory contained the following files:

```text
/home/bob/terraform/
│
├── main.tf
│
├── variables.tf
│
├── terraform.tfvars
│
├── outputs.tf
│
├── .terraform/
│
├── .terraform.lock.hcl
│
└── terraform.tfstate
```

### File Explanation

| File | Purpose |
|------|---------|
| `main.tf` | Defines the four AWS resources |
| `variables.tf` | Declares the three variables |
| `terraform.tfvars` | Assigns values to variables |
| `outputs.tf` | Displays resource names |
| `.terraform/` | Contains initialized provider information |
| `.terraform.lock.hcl` | Locks provider selections |
| `terraform.tfstate` | Tracks managed infrastructure state |

---

# Understanding the Security Configuration

## 1. Trust Policy

The IAM role trusts only the EC2 service:

```text
ec2.amazonaws.com
```

This defines who can assume the role.

## 2. Permission Policy

The IAM policy allows:

```text
dynamodb:GetItem
dynamodb:Scan
dynamodb:Query
```

These actions provide read-only access to the specified table.

## 3. Resource Restriction

The policy uses:

```hcl
Resource = aws_dynamodb_table.xfusion_table.arn
```

This restricts the permissions to the specific DynamoDB table.

## 4. Principle of Least Privilege

Instead of granting full DynamoDB access, I allowed only the three required read operations.

This improves security by limiting unnecessary permissions.

---

# What I Learned

From this challenge, I learned and practiced:

- How to provision AWS infrastructure using Terraform.
- How to create a DynamoDB table using Infrastructure as Code.
- How to configure DynamoDB with `PAY_PER_REQUEST` billing.
- How to define a string partition key.
- How to create IAM roles using Terraform.
- How IAM trust policies work.
- How EC2 assumes an IAM role.
- How to create custom IAM policies.
- How to restrict DynamoDB permissions to specific actions.
- How to use resource ARNs in IAM policies.
- How to attach IAM policies to IAM roles.
- How to use Terraform variables and `terraform.tfvars`.
- How to configure Terraform outputs.
- How to execute `terraform init`, `validate`, `plan`, and `apply`.
- How to verify deployed infrastructure using Terraform state.
- Why the Principle of Least Privilege is important in cloud security.

# Challenge Status

Day 99 — Completed Successfully ✅

**DynamoDB table provisioned, IAM role created, read-only policy configured, and policy successfully attached using Terraform.**

100 Days. 100 Challenges. One DevOps Journey. 🚀

One more challenge to go!
