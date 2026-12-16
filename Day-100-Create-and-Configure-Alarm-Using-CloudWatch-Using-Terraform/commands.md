# Day 100 - Commands

This file contains the commands and Terraform configuration used during **Day 100 of my 100 Days of DevOps Challenge by KodeKloud**.

The objective was to create an EC2 instance, configure a CloudWatch alarm, connect it to an existing SNS topic, and verify the infrastructure using Terraform.

---

# Step 1: Navigate to Terraform Directory

```bash
cd /path/to/terraform-directory
```

List the existing files:

```bash
ls -la
```

---

# Step 2: Open main.tf

```bash
nano main.tf
```

---

# Step 3: Create EC2 Instance

Add the following resource to the existing `main.tf` file:

```hcl
resource "aws_instance" "xfusion_ec2" {
  ami           = "ami-0c02fb55956c7d316"
  instance_type = "t2.micro"

  tags = {
    Name = "xfusion-ec2"
  }
}
```

Use the instance type required by the lab or existing configuration.

---

# Step 4: Retrieve Existing SNS Topic

Add the following data source to `main.tf`:

```hcl
data "aws_sns_topic" "xfusion_sns_topic" {
  name = "xfusion-sns-topic"
}
```

This retrieves the existing SNS topic instead of creating a new one.

---

# Step 5: Create CloudWatch Alarm

Add the following resource to the same `main.tf` file:

```hcl
resource "aws_cloudwatch_metric_alarm" "xfusion_alarm" {
  alarm_name          = "xfusion-alarm"
  comparison_operator = "GreaterThanOrEqualToThreshold"
  evaluation_periods  = 1
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 300
  statistic           = "Average"
  threshold           = 90

  dimensions = {
    InstanceId = aws_instance.xfusion_ec2.id
  }

  alarm_actions = [
    data.aws_sns_topic.xfusion_sns_topic.arn
  ]
}
```

Save and exit the file.

---

# Step 6: Create outputs.tf

Create the output file:

```bash
nano outputs.tf
```

Add:

```hcl
output "KKE_instance_name" {
  value = aws_instance.xfusion_ec2.tags["Name"]
}

output "KKE_alarm_name" {
  value = aws_cloudwatch_metric_alarm.xfusion_alarm.alarm_name
}
```

Save and exit.

---

# Step 7: Initialize Terraform

```bash
terraform init
```

This initializes Terraform and downloads the required provider plugins.

---

# Step 8: Format Terraform Files

```bash
terraform fmt
```

This formats the Terraform configuration files.

---

# Step 9: Validate Terraform Configuration

```bash
terraform validate
```

Expected output:

```text
Success! The configuration is valid.
```

---

# Step 10: Generate Terraform Plan

```bash
terraform plan
```

This checks the proposed infrastructure changes.

If resources need to be created, review the plan and proceed with the required provisioning step.

---

# Step 11: Apply Terraform Configuration if Required

```bash
terraform apply
```

Review the proposed changes and confirm when prompted.

Do not apply again if the infrastructure is already correctly provisioned and managed by Terraform.

---

# Step 12: Verify Final Terraform Plan

Run:

```bash
terraform plan
```

Expected final message:

```text
No changes. Your infrastructure matches the configuration.
```

---

# Step 13: Verify Terraform Outputs

```bash
terraform output
```

Expected values:

```text
KKE_instance_name = "xfusion-ec2"
KKE_alarm_name    = "xfusion-alarm"
```

---

# Quick Command Summary

```bash
# Navigate to Terraform directory
cd /path/to/terraform-directory

# List files
ls -la

# Open main.tf
nano main.tf

# Create outputs.tf
nano outputs.tf

# Initialize Terraform
terraform init

# Format Terraform files
terraform fmt

# Validate configuration
terraform validate

# Generate execution plan
terraform plan

# Apply configuration if required
terraform apply

# Verify final plan
terraform plan

# Display outputs
terraform output
```

---

# Important Terraform Configuration Values

## EC2 Instance

```text
Resource Type : aws_instance
Instance Name : xfusion-ec2
AMI ID        : ami-0c02fb55956c7d316
```

## CloudWatch Alarm

```text
Alarm Name          : xfusion-alarm
Metric              : CPUUtilization
Namespace           : AWS/EC2
Statistic           : Average
Threshold           : 90
Comparison          : GreaterThanOrEqualToThreshold
Evaluation Periods  : 1
Period              : 300 seconds
```

## SNS Topic

```text
SNS Topic Name : xfusion-sns-topic
```

## Terraform Outputs

```text
KKE_instance_name
KKE_alarm_name
```

---

# Important Lesson

This challenge helped me understand how Terraform can manage multiple AWS services through Infrastructure as Code.

The EC2 instance was created using Terraform, CloudWatch monitored its CPU utilization, and SNS was configured as the notification destination.

The most important final verification command was:

```bash
terraform plan
```

The required result was:

```text
No changes. Your infrastructure matches the configuration.
```

This confirmed that the Terraform configuration and managed infrastructure were synchronized.

**Day 100 completed successfully!** 🚀

100 Days. 100 Challenges. One DevOps Journey.
