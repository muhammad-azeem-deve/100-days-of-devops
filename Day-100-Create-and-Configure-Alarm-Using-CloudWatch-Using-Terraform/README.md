# Day 100 - Create and Configure CloudWatch Alarm Using Terraform

## Challenge Overview

This is Day 100 of my **100 Days of DevOps Challenge by KodeKloud**.

The challenge was related to **AWS Infrastructure as Code (IaC), Terraform, EC2, Amazon CloudWatch, and SNS**.

The task required creating an EC2 instance using Terraform and configuring a CloudWatch alarm to monitor its CPU utilization. The alarm had to trigger when the average CPU utilization reached 90% or higher for one consecutive 5-minute period.

When the alarm was triggered, it had to send a notification to an already existing SNS topic.

All infrastructure resources had to be configured inside the existing `main.tf` file, while the required Terraform outputs had to be defined in a separate `outputs.tf` file.

### Challenge Requirement

The Nautilus DevOps team required the following infrastructure:

1. Create an EC2 instance named `xfusion-ec2`.
2. Use the Ubuntu AMI `ami-0c02fb55956c7d316`.
3. Create a CloudWatch alarm named `xfusion-alarm`.
4. Monitor the EC2 instance's CPU utilization.
5. Use the `Average` statistic.
6. Trigger the alarm when CPU utilization reaches or exceeds 90%.
7. Configure one consecutive evaluation period of 5 minutes.
8. Send alarm notifications to the existing SNS topic `xfusion-sns-topic`.
9. Add the EC2 and CloudWatch resources to the existing `main.tf` file.
10. Create an `outputs.tf` file with the required output names.
11. Verify the infrastructure using `terraform plan` until it reports no changes.

---

## Objectives

The objectives of this challenge are:

- Understand Infrastructure as Code using Terraform.
- Create an EC2 instance using Terraform.
- Understand how Ubuntu AMIs are used to launch EC2 instances.
- Configure EC2 instance tags.
- Retrieve an existing SNS topic using a Terraform data source.
- Create a CloudWatch metric alarm.
- Monitor EC2 CPU utilization.
- Configure alarm thresholds and evaluation periods.
- Connect CloudWatch alarms with SNS notifications.
- Create Terraform output variables.
- Initialize and validate Terraform configurations.
- Verify infrastructure consistency using `terraform plan`.
- Understand the relationship between Terraform configuration and Terraform state.

---

## Environment

| Item | Details |
|------|---------|
| Challenge | 100 Days of DevOps |
| Platform | KodeKloud |
| Day | 100 |
| Cloud Provider | AWS |
| Infrastructure Tool | Terraform |
| Compute Service | Amazon EC2 |
| EC2 Name | `xfusion-ec2` |
| Ubuntu AMI | `ami-0c02fb55956c7d316` |
| Monitoring Service | Amazon CloudWatch |
| Alarm Name | `xfusion-alarm` |
| Metric | `CPUUtilization` |
| Statistic | Average |
| Threshold | 90% |
| Evaluation Period | 1 |
| Monitoring Period | 300 seconds |
| Notification Service | Amazon SNS |
| SNS Topic | `xfusion-sns-topic` |
| Main Configuration | `main.tf` |
| Output Configuration | `outputs.tf` |
| Status | Completed |

---

# Solution

## Step 1: Access the Terraform Working Directory

First, I accessed the AWS lab environment and navigated to the directory containing the existing Terraform configuration.

I checked the available files:

```bash
ls -la
```

The existing `main.tf` file was used to configure the required infrastructure.

---

## Step 2: Open the Existing main.tf File

I opened the existing Terraform configuration file:

```bash
nano main.tf
```

The task specifically required adding the EC2 instance and CloudWatch alarm resources to this existing file instead of creating another Terraform configuration file.

---

## Step 3: Create the EC2 Instance

I added the following Terraform resource to `main.tf`:

```hcl
resource "aws_instance" "xfusion_ec2" {
  ami           = "ami-0c02fb55956c7d316"
  instance_type = "t2.micro"

  tags = {
    Name = "xfusion-ec2"
  }
}
```

### Explanation

- `aws_instance` creates an EC2 instance.
- `ami` specifies the required Ubuntu AMI.
- `instance_type` specifies the EC2 instance size.
- `tags` assigns the required instance name.

The required instance type should match the lab's existing configuration or instructions.

---

## Step 4: Retrieve the Existing SNS Topic

The task required using an already existing SNS topic named:

```text
xfusion-sns-topic
```

Instead of creating a new SNS topic, I used a Terraform data source to retrieve the existing topic.

I added:

```hcl
data "aws_sns_topic" "xfusion_sns_topic" {
  name = "xfusion-sns-topic"
}
```

This allowed Terraform to retrieve the existing SNS topic ARN, which was later used by the CloudWatch alarm.

---

## Step 5: Create the CloudWatch Alarm

Next, I added the CloudWatch alarm resource to the same `main.tf` file.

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

### Explanation of Important Parameters

| Parameter | Description |
|-----------|-------------|
| `alarm_name` | Name of the CloudWatch alarm |
| `comparison_operator` | Triggers when CPU is greater than or equal to the threshold |
| `evaluation_periods` | Number of evaluation periods |
| `metric_name` | CPU utilization metric |
| `namespace` | AWS EC2 metric namespace |
| `period` | 300 seconds (5 minutes) |
| `statistic` | Average CPU utilization |
| `threshold` | 90% |
| `dimensions` | Connects the alarm to the EC2 instance |
| `alarm_actions` | Sends notifications to the SNS topic |

The alarm monitors the CPU utilization of the EC2 instance created in the previous step.

---

## Step 6: Create outputs.tf

The task also required creating an `outputs.tf` file to display the EC2 instance name and CloudWatch alarm name.

I created the file:

```bash
nano outputs.tf
```

Then added:

```hcl
output "KKE_instance_name" {
  value = aws_instance.xfusion_ec2.tags["Name"]
}

output "KKE_alarm_name" {
  value = aws_cloudwatch_metric_alarm.xfusion_alarm.alarm_name
}
```

### Explanation

- `KKE_instance_name` displays the EC2 instance name.
- `KKE_alarm_name` displays the CloudWatch alarm name.

These outputs help verify that the required resources have been configured correctly.

---

## Step 7: Initialize Terraform

After configuring the Terraform files, I initialized the working directory:

```bash
terraform init
```

This command downloads the required Terraform providers and initializes the working directory.

---

## Step 8: Format Terraform Configuration

I formatted the Terraform configuration files using:

```bash
terraform fmt
```

This command automatically formats the Terraform code according to standard formatting conventions.

---

## Step 9: Validate Terraform Configuration

Next, I validated the Terraform configuration:

```bash
terraform validate
```

This checks the configuration for syntax and structural errors.

Expected output:

```text
Success! The configuration is valid.
```

---

## Step 10: Review Terraform Plan

I generated the execution plan:

```bash
terraform plan
```

This command compares the desired infrastructure configuration with the current Terraform state.

If resources still need to be created, Terraform displays the proposed changes.

After the infrastructure was brought into the required state, I ran the plan again.

The required final result was:

```text
No changes. Your infrastructure matches the configuration.
```

This confirmed that Terraform's configuration matched the managed infrastructure.

---

## Step 11: Verify Terraform Outputs

Finally, I checked the configured outputs:

```bash
terraform output
```

The expected output values were:

```text
KKE_instance_name = "xfusion-ec2"
KKE_alarm_name    = "xfusion-alarm"
```

This confirmed the required output names and resource values.

---

# Understanding CloudWatch Alarm Configuration

The CloudWatch alarm was configured with the following values:

```text
Alarm Name          : xfusion-alarm
Metric              : CPUUtilization
Namespace           : AWS/EC2
Statistic           : Average
Threshold           : 90%
Comparison          : GreaterThanOrEqualToThreshold
Evaluation Periods  : 1
Period              : 300 seconds
SNS Topic           : xfusion-sns-topic
```

### How the Alarm Works

The CloudWatch alarm continuously evaluates the average CPU utilization of the EC2 instance.

If the average CPU utilization reaches or exceeds 90% during the configured five-minute evaluation period, the alarm enters the `ALARM` state and sends a notification to the configured SNS topic.

---

# Terraform File Structure

The final Terraform project used the following structure:

```text
terraform/
│
├── main.tf
│
└── outputs.tf
```

### main.tf

Contains:

- EC2 instance resource.
- Existing SNS topic data source.
- CloudWatch metric alarm resource.

### outputs.tf

Contains:

- `KKE_instance_name`
- `KKE_alarm_name`

---

# What I Learned

From this challenge, I learned and practiced:

- How to use Terraform for AWS infrastructure provisioning.
- How to create EC2 instances using Terraform.
- How to specify an Ubuntu AMI.
- How to assign names using EC2 tags.
- How to retrieve existing AWS resources using Terraform data sources.
- How to configure CloudWatch metric alarms.
- How to monitor EC2 CPU utilization.
- How to configure average CPU utilization thresholds.
- How evaluation periods and monitoring periods work.
- How to connect CloudWatch alarms with SNS notifications.
- How to create Terraform output values.
- How to initialize Terraform using `terraform init`.
- How to format and validate Terraform files.
- How to review infrastructure changes using `terraform plan`.
- How Terraform state helps track infrastructure.
- Why a final plan showing no changes is important.

# Challenge Status

Day 100 — Completed Successfully ✅

**100 Days. 100 Challenges. One DevOps Journey.**

Completing this challenge marks the end of my KodeKloud 100 Days of DevOps journey.

This journey helped me gain practical experience with Linux, Git, Docker, Kubernetes, AWS, Terraform, CI/CD, networking, automation, and infrastructure monitoring.

From learning basic Linux commands to configuring AWS infrastructure using Terraform, every challenge provided an opportunity to improve my practical DevOps skills.

**One hundred days of learning, troubleshooting, practicing, and growing. The journey doesn't end here!** 🚀
