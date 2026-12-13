# Day 97 - Create IAM Policy Using Terraform

## Challenge Overview

This is Day 97 of my **100 Days of DevOps Challenge by KodeKloud**.

The challenge was related to **AWS IAM and Terraform**. The task required creating an IAM policy named `iampolicy_kareem` in the AWS `us-east-1` region using Terraform.

The policy needed to provide read-only access to EC2 resources, allowing users to view EC2 instances, Amazon Machine Images (AMIs), and snapshots without granting permission to modify or delete them.

To complete this challenge, I created a Terraform configuration file named `main.tf`, defined an AWS IAM policy using the `aws_iam_policy` resource, initialized Terraform, reviewed the execution plan, and applied the configuration to create the policy.

### Challenge Requirement

Create an AWS IAM policy with the following specifications:

- Policy Name: `iampolicy_kareem`
- AWS Region: `us-east-1`
- Tool: Terraform
- Working Directory: `/home/bob/terraform`
- Access Type: Read-only EC2 access

The policy must allow the following actions:

```text
ec2:DescribeInstances
ec2:DescribeImages
ec2:DescribeSnapshots
```

The policy should apply to all applicable resources using `"*"`.

---

## Objectives

The objectives of this challenge are:

- Access the Terraform working directory.
- Understand AWS IAM policies.
- Create a Terraform configuration file.
- Configure the AWS provider with the required region.
- Use the `aws_iam_policy` resource.
- Define EC2 read-only permissions.
- Use `jsonencode()` to generate the IAM policy document.
- Initialize Terraform using `terraform init`.
- Validate the configuration using `terraform validate`.
- Preview changes using `terraform plan`.
- Create the IAM policy using `terraform apply`.
- Verify the created resource using `terraform state list`.

---

## Environment

| Item | Details |
|------|---------|
| Challenge | 100 Days of DevOps |
| Platform | KodeKloud |
| Day | 97 |
| Cloud Provider | AWS |
| AWS Region | `us-east-1` |
| IaC Tool | Terraform |
| Working Directory | `/home/bob/terraform` |
| Resource Type | `aws_iam_policy` |
| Policy Name | `iampolicy_kareem` |
| Access Type | EC2 Read-only |
| Status | Completed |

---

# Solution

## Step 1: Access the Terraform Working Directory

First, I navigated to the Terraform working directory:

```bash
cd /home/bob/terraform
```

I verified the current directory using:

```bash
pwd
```

---

## Step 2: Create the main.tf File

Next, I opened the Terraform configuration file:

```bash
vi main.tf
```

I added the AWS provider configuration and IAM policy resource.

### Terraform Configuration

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

After adding the configuration, I saved the file and exited the editor.

---

## Step 3: Understand the IAM Policy Configuration

The Terraform configuration contains two main sections.

### AWS Provider

```hcl
provider "aws" {
  region = "us-east-1"
}
```

This specifies AWS as the cloud provider and sets the required region to `us-east-1`.

### IAM Policy Resource

```hcl
resource "aws_iam_policy" "iampolicy_kareem"
```

This defines an AWS IAM policy resource.

The policy name is:

```hcl
name = "iampolicy_kareem"
```

### Policy Permissions

```hcl
Action = [
  "ec2:DescribeInstances",
  "ec2:DescribeImages",
  "ec2:DescribeSnapshots"
]
```

These actions provide permission to:

- `ec2:DescribeInstances` — View EC2 instances.
- `ec2:DescribeImages` — View available AMIs.
- `ec2:DescribeSnapshots` — View EC2 snapshots.

### Effect

```hcl
Effect = "Allow"
```

This allows the specified EC2 actions.

### Resource

```hcl
Resource = "*"
```

This specifies all resources for these Describe actions, which do not support resource-level restrictions.

### jsonencode()

```hcl
policy = jsonencode({...})
```

The `jsonencode()` function converts the Terraform configuration into JSON format required by AWS IAM.

---

## Step 4: Initialize Terraform

After creating the configuration file, I initialized Terraform:

```bash
terraform init
```

This command downloaded and initialized the required AWS provider and prepared the working directory.

---

## Step 5: Validate the Terraform Configuration

Next, I checked the configuration for syntax and configuration errors:

```bash
terraform validate
```

The expected result was:

```text
Success! The configuration is valid.
```

---

## Step 6: Preview the Changes

Before creating the IAM policy, I reviewed the execution plan:

```bash
terraform plan
```

Terraform analyzed the configuration and displayed the resources it planned to create.

Expected summary:

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

This confirmed that Terraform planned to create one new IAM policy.

---

## Step 7: Apply the Terraform Configuration

After reviewing the execution plan, I applied the configuration:

```bash
terraform apply
```

Terraform displayed the proposed changes and requested confirmation.

I entered:

```text
yes
```

Terraform successfully created the IAM policy named:

```text
iampolicy_kareem
```

The apply operation completed successfully.

---

## Step 8: Verify the Created IAM Policy

Finally, I verified the Terraform resource using:

```bash
terraform state list
```

Expected output:

```text
aws_iam_policy.iampolicy_kareem
```

I also inspected the resource details using:

```bash
terraform state show aws_iam_policy.iampolicy_kareem
```

This confirmed that the IAM policy was successfully created and recorded in the Terraform state.

---

# Terraform Workflow

The complete Terraform workflow used in this challenge was:

```text
Create main.tf
      |
      v
terraform init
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
terraform state list
      |
      v
IAM Policy Created Successfully
```

---

# Important AWS IAM Concepts

### 1. IAM Policy

An IAM policy is a JSON-based permission document that defines which actions are allowed or denied.

### 2. Effect

Defines whether an action is allowed or denied.

```text
Allow
Deny
```

### 3. Action

Specifies the AWS operations that a user can perform.

For this challenge:

```text
ec2:DescribeInstances
ec2:DescribeImages
ec2:DescribeSnapshots
```

### 4. Resource

Defines which AWS resources the policy applies to.

```text
Resource = "*"
```

### 5. Read-only Access

Read-only access allows users to view information without granting permissions to modify or delete resources.

---

# What I Learned

From this challenge, I learned and practiced:

- How AWS IAM policies work.
- How to create IAM policies using Terraform.
- How to configure the AWS provider and region.
- How to use the `aws_iam_policy` resource.
- How to define IAM permissions using Effect, Action, and Resource.
- How to provide EC2 read-only permissions.
- How to use `jsonencode()` in Terraform.
- How to initialize Terraform using `terraform init`.
- How to validate configurations using `terraform validate`.
- How to preview infrastructure changes using `terraform plan`.
- How to create AWS resources using `terraform apply`.
- How to verify resources using Terraform state commands.
- The importance of defining only the permissions required by users.

# Challenge Status

Day 97 — Completed Successfully ✅

**Created an AWS IAM policy using Terraform with read-only access to EC2 instances, AMIs, and snapshots.**

100 Days. 100 Challenges. One DevOps Journey. 🚀

I will continue documenting each challenge.
