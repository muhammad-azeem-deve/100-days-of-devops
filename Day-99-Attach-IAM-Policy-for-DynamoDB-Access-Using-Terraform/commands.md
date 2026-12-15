# Day 99 - Commands

This file contains the commands used during **Day 99 of my 100 Days of DevOps Challenge by KodeKloud**.

The objective was to provision a DynamoDB table, create an IAM role, create a read-only IAM policy, and attach the policy to the role using Terraform.

---

# Step 1: Access Terraform Working Directory

Navigate to the Terraform directory:

```bash
cd /home/bob/terraform
```

Check the current directory:

```bash
pwd
```

List the existing files:

```bash
ls -la
```

---

# Step 2: Create Terraform Configuration Files

Create the required files:

```bash
touch main.tf
touch variables.tf
touch terraform.tfvars
touch outputs.tf
```

Verify the files:

```bash
ls -l
```

---

# Step 3: Edit variables.tf

Open the variables file:

```bash
nano variables.tf
```

Add:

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

Save and exit.

---

# Step 4: Edit terraform.tfvars

Open the variables values file:

```bash
nano terraform.tfvars
```

Add:

```hcl
KKE_TABLE_NAME  = "xfusion-table"
KKE_ROLE_NAME   = "xfusion-role"
KKE_POLICY_NAME = "xfusion-readonly-policy"
```

Save and exit.

---

# Step 5: Edit main.tf

Open the main configuration file:

```bash
nano main.tf
```

Add the following configuration:

```hcl
# Create DynamoDB Table
resource "aws_dynamodb_table" "xfusion_table" {
  name         = var.KKE_TABLE_NAME
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"

  attribute {
    name = "id"
    type = "S"
  }
}

# Create IAM Role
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

# Create IAM Read-Only Policy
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

# Attach Policy to IAM Role
resource "aws_iam_role_policy_attachment" "xfusion_attachment" {
  role       = aws_iam_role.xfusion_role.name
  policy_arn = aws_iam_policy.xfusion_readonly_policy.arn
}
```

Save and exit.

---

# Step 6: Edit outputs.tf

Open the output file:

```bash
nano outputs.tf
```

Add:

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

Save and exit.

---

# Step 7: Initialize Terraform

Initialize the Terraform working directory:

```bash
terraform init
```

This downloads the required providers and initializes Terraform.

---

# Step 8: Validate Terraform Configuration

Validate the configuration:

```bash
terraform validate
```

Expected output:

```text
Success! The configuration is valid.
```

---

# Step 9: Check Terraform Execution Plan

Preview the infrastructure changes:

```bash
terraform plan
```

This command displays the resources Terraform intends to create.

---

# Step 10: Apply Terraform Configuration

Create the AWS infrastructure:

```bash
terraform apply
```

When Terraform asks for confirmation, enter:

```text
yes
```

Terraform will provision the required resources.

---

# Step 11: Verify Terraform Outputs

Display the configured outputs:

```bash
terraform output
```

Expected values:

```text
dynamodb_table_name = "xfusion-table"
iam_policy_name     = "xfusion-readonly-policy"
iam_role_name       = "xfusion-role"
```

---

# Step 12: Final Verification

Run the Terraform plan again:

```bash
terraform plan
```

Expected result:

```text
No changes. Your infrastructure matches the configuration.
```

This confirms that the infrastructure matches the Terraform configuration.

---

# Important Terraform Commands

## Initialize Terraform

```bash
terraform init
```

Initializes the Terraform working directory.

## Validate Configuration

```bash
terraform validate
```

Checks the configuration for errors.

## Preview Changes

```bash
terraform plan
```

Shows the changes Terraform intends to make.

## Apply Configuration

```bash
terraform apply
```

Creates or updates the infrastructure.

## View Outputs

```bash
terraform output
```

Displays the configured output values.

## View Terraform State

```bash
terraform show
```

Displays the current Terraform-managed infrastructure state.

## List Managed Resources

```bash
terraform state list
```

Lists the resources tracked in the Terraform state.

Expected resources:

```text
aws_dynamodb_table.xfusion_table
aws_iam_policy.xfusion_readonly_policy
aws_iam_role.xfusion_role
aws_iam_role_policy_attachment.xfusion_attachment
```

---

# Understanding the Important Terraform Configuration

## DynamoDB Table

```hcl
billing_mode = "PAY_PER_REQUEST"
hash_key     = "id"
```

The table uses on-demand billing and `id` as its partition key.

## IAM Role

```hcl
Principal = {
  Service = "ec2.amazonaws.com"
}
```

Allows the EC2 service to assume the IAM role.

## IAM Policy

```hcl
Action = [
  "dynamodb:GetItem",
  "dynamodb:Scan",
  "dynamodb:Query"
]
```

Allows only the three required read operations.

## Resource ARN

```hcl
Resource = aws_dynamodb_table.xfusion_table.arn
```

Restricts the policy to the created DynamoDB table.

## IAM Policy Attachment

```hcl
role       = aws_iam_role.xfusion_role.name
policy_arn = aws_iam_policy.xfusion_readonly_policy.arn
```

Attaches the read-only policy to the IAM role.

---

# Complete Command Summary

```bash
# Navigate to Terraform directory
cd /home/bob/terraform

# Create configuration files
touch main.tf variables.tf terraform.tfvars outputs.tf

# Edit Terraform files
nano variables.tf
nano terraform.tfvars
nano main.tf
nano outputs.tf

# Initialize Terraform
terraform init

# Validate configuration
terraform validate

# Preview changes
terraform plan

# Apply infrastructure
terraform apply

# Verify outputs
terraform output

# View Terraform state
terraform show

# List managed resources
terraform state list

# Final verification
terraform plan
```

---

# Expected Final Infrastructure

```text
AWS Infrastructure
│
├── DynamoDB Table
│   └── xfusion-table
│       ├── Billing: PAY_PER_REQUEST
│       └── Partition Key: id (String)
│
├── IAM Role
│   └── xfusion-role
│       └── Trusted Service: EC2
│
├── IAM Policy
│   └── xfusion-readonly-policy
│       ├── dynamodb:GetItem
│       ├── dynamodb:Scan
│       └── dynamodb:Query
│
└── IAM Role Policy Attachment
    └── Attaches read-only policy to xfusion-role
```

---

# Important Lesson

Terraform makes it possible to create and manage AWS infrastructure through configuration files instead of manually creating every resource through the AWS Console.

For this challenge, the most important concepts were:

- DynamoDB table creation.
- IAM role and trust policy configuration.
- IAM read-only policy creation.
- Resource-specific ARN restrictions.
- IAM policy attachment.
- Terraform variables and outputs.
- Terraform initialization, validation, planning, and deployment.

The final verification command was:

```bash
terraform plan
```

Expected result:

```text
No changes. Your infrastructure matches the configuration.
```

**Day 99 completed successfully!** 🚀
