# AWS EC2 Deployment Using Terraform  

## Project Overview  

This project demonstrates the understanding of AWS core services and Infrastructure as Code (IaC) using Terraform. It includes manual provisioning of an EC2 instance using the AWS Management Console and automated provisioning of an EC2 instance using Terraform. The objective is to gain hands-on experience with cloud infrastructure deployment and automation.  

---

## Tools and Technologies  

- AWS Cloud Platform  
- Amazon EC2  
- Terraform  
- AWS CLI  
- Git and GitHub  
- Git Bash / Command Line  

---

## AWS Core Concepts  

### EC2 (Elastic Compute Cloud)  
Amazon EC2 provides scalable virtual servers that can be launched and managed on demand.  

### AMI (Amazon Machine Image)  
AMI is a template that contains the operating system and configuration required to launch EC2 instances.  

### Security Groups  
Security groups act as virtual firewalls that control inbound and outbound traffic to instances.  

### Key Pair  
Key pairs are used for secure SSH authentication to EC2 instances.  

### IAM (Identity and Access Management)  
IAM is used to manage users, roles, and permissions in AWS.  

---
## Terraform Concepts :

Terraform is an Infrastructure as Code (IaC) tool that allows automation of cloud infrastructure provisioning. Instead of creating resources manually, infrastructure can be defined using configuration files and deployed automatically.

Terraform supports a multi-cloud environment, which means it can be used to create and manage resources across different cloud providers such as AWS, Azure, and Google Cloud Platform (GCP).

Terraform is developed by HashiCorp. Terraform configuration files use the .tf file extension and are written in HCL (HashiCorp Configuration Language), which is easy to read and maintain.

Using Terraform, cloud resources such as EC2 instances, S3 buckets, and networking components can be created and managed on AWS. Terraform communicates with cloud provider APIs to provision and manage these resources.

To use Terraform with AWS, AWS CLI must be configured with valid access credentials. This requires creating an IAM user and generating access keys with the required permissions (for example, administrator access for learning and testing purposes).

Terraform also supports the use of variables. Variables help make the configuration dynamic and reusable. It is considered a best practice to use variables so that the same code can be reused across different environments without hardcoding values.
# Part 1: Manual EC2 Instance Creation  

## Step 1: Login to AWS Console  

Open the AWS Management Console:  

https://aws.amazon.com/console  

---

## Step 2: Navigate to EC2 Service  

- Search for EC2 in the AWS services search bar  
- Click on Launch Instance  

---

## Step 3: Configure EC2 Instance  

Configure the following options:  

- Name: manual-ec2-instance  
- AMI: Amazon Linux 2  
- Instance Type: t2.micro (Free Tier Eligible)  
- Key Pair: Create or select an existing key pair  
- Security Group: Allow SSH (port 22) and HTTP (port 80)  

---

## Step 4: Launch Instance  

Click on Launch Instance to create the EC2 server.  

---

## Step 5: Verify Instance  

Go to the EC2 dashboard and verify that the instance state is Running.  

---

# Part 2: EC2 Provisioning Using Terraform  

---

## Step 1: Install Terraform  

Download Terraform from the official website:  

https://developer.hashicorp.com/terraform/downloads  

Verify installation:  

terraform -version  

---

## Step 2: Install and Configure AWS CLI  

Install AWS CLI:  

https://aws.amazon.com/cli/  

Configure AWS credentials:  

aws configure  

Enter the following details:  

- AWS Access Key  
- AWS Secret Key  
- Default Region (example: ap-south-1)  
- Output Format: json  

---

## Step 3: Create Terraform Project Directory  

Create directory:  

mkdir terraform  
cd terraform  

Create Terraform configuration file:  

vi main.tf  

---

## Step 4: Terraform Configuration  

Add the following code inside main.tf:  
```
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "ec2_instance" {
  ami           = "ami-0532be01f26a3de55"
  instance_type = "t2.micro"
  key_name      = "terraform"

  tags = {
    Name = "terraform-ec2-instance"
  }
}

```
---

## Step 5: Initialize Terraform  

terraform init  

This command downloads the required provider plugins.  

---

## Step 6: Validate Terraform Configuration  

terraform validate  

---

## Step 7: Preview Infrastructure Plan  

terraform plan  

This shows the resources that will be created.  

---

## Step 8: Apply Terraform Configuration  

terraform apply  

Type yes when prompted to create the EC2 instance.  

---

## Step 9: Verify EC2 Instance  

Open AWS Console → EC2 Dashboard  

Verify that the instance named terraform-ec2-instance is running.  

---

## Step 10: Destroy Infrastructure  

To avoid unnecessary AWS charges, destroy resources after testing:  

terraform destroy  

Type yes to confirm.  

---

# GitHub Repository Setup  

---

## Initialize Git Repository  

git init  

---

## Create .gitignore File  

Add the following entries to avoid committing large and sensitive files:  

.terraform/  
terraform.tfstate  
terraform.tfstate.backup  
*.exe  

---

## Commit Changes  

git add .  
git commit -m "Add Terraform EC2 configuration"  

---

## Push Code to GitHub  

git remote add origin https://github.com/SwatiWagh7/AWS-Terraform-EC2.git  
git branch -M main  
git push -u origin main  

---

# Final Outcome  

- Successfully launched EC2 instance manually using AWS Console  
- Provisioned EC2 instance using Terraform  
- Understood Infrastructure as Code workflow  
- Maintained project version control using GitHub  
- Created proper technical documentation
  ```
<img width="940" height="495" alt="image" src="https://github.com/user-attachments/assets/d077641f-39ea-40b6-ad08-b006d52062ac" />

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/4ce0f6a1-8161-4393-992d-6974af54d5d7" />

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/94a8b6aa-43b3-4185-b9db-4db4cfd2b169" />




