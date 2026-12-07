# **Complete AWS Terraform VPC Project — Start-to-Finish Review**

We'll review this project from the beginning, including the AWS setup, Terraform installation, IAM permissions, project files, networking, EC2 deployment, testing, GitHub publishing, and cleanup.

One important thing first: **we are not going to blindly delete everything and start again.** Your Terraform apply has already created several AWS resources successfully. Starting over without checking the Terraform state could create duplicate resources, cause conflicts, or leave billable resources running.

We'll use your existing project and bring it to a correct, working state.

## **1. Your current environment and project status**

These are the confirmed details from your previous work:

| Item                  | Current configuration     |
| --------------------- | ------------------------- |
| AWS region            | `us-east-1` — N. Virginia |
| Operating system      | Amazon Linux 2023         |
| Terraform version     | `1.17.3`                  |
| Project directory     | `~/vpc-terraform`         |
| IAM role              | `Terraform-EC2-Role`      |
| VPC CIDR              | `192.168.0.0/16`          |
| Public subnet         | `192.168.1.0/24`          |
| Private subnet        | `192.168.2.0/24`          |
| Availability Zone     | `us-east-1a`              |
| EC2 instance type     | `t3.micro`                |
| Existing AWS key pair | `Web-Key`                 |

### **Resources already created**

Your previous Terraform apply successfully created:

- VPC
- Public and private subnets
- Internet Gateway
- Elastic IP
- NAT Gateway
- Public and private route tables
- Routes and route-table associations
- Public and private security groups

The two EC2 instances failed because Terraform used `Web-key`, while AWS has the key pair named `Web-Key`.



Root cause identified

**The key pair name has a capitalization mismatch.**



Your `chmod` command also failed because `Web-key.pem` does not exist in the current directory. That is a separate private-key-file issue; it does not mean the AWS key pair itself is missing.

## **2. First verify the machine and AWS connection**

Connect to your Amazon Linux 2023 Terraform runner.

Your prompt should look similar to:

```
[ec2-user@ip-172-31-20-212 ~]$
```

Check the operating system:

```
cat /etc/os-release
```

Check your username:

```
whoami
```

Expected:

```
ec2-user
```

Check the working directory:

```
pwd
```

Move to the project:

```
cd ~/vpc-terraform
```

Verify:

```
pwd
```

Expected:

```
/home/ec2-user/vpc-terraform
```

Check Terraform:

```
terraform version
```

Check AWS CLI:

```
aws --version
```

Check the active AWS identity:

```
aws sts get-caller-identity
```

The identity should show the assumed role `Terraform-EC2-Role`.

Check the configured AWS region:

```
aws configure get region
```

Even if this command returns no region, your Terraform provider can still explicitly set `us-east-1`. We will verify that in your project configuration.

**Why these checks matter:** Terraform must run with the correct AWS identity and region. A working AWS CLI command alone does not prove that Terraform is targeting the intended region, so we verify both.

## **3. Inspect the existing project before changing anything**

Run:

```
ls -la
```

Then:

```
find . -maxdepth 3 -type f -not -path './.terraform/*' -print
```

Your project should contain files similar to:

```
vpc-terraform/
├── .gitignore
├── .terraform.lock.hcl
├── README.md
├── versions.tf
├── providers.tf
├── variables.tf
├── main.tf
├── outputs.tf
└── envs/
    └── dev.tfvars
```

Your earlier project had a file named `.gitignor` rather than `.gitignore`. We will correct that later.

### **3.1 Check whether Terraform state exists**

Run:

```
ls -lh terraform.tfstate*
```

Then:

```
terraform state list
```

This second command is especially important. It lists the resources Terraform already manages.

You should see addresses corresponding to your VPC, subnets, gateways, route tables, security groups, and possibly the two EC2 instances if Terraform recorded their failed creation attempts.

If you get:

```
No state file was found!
```

**Stop here. Do not run&#x20;**`terraform apply`**&#x20;or create a new configuration yet.** We need to locate the original state before proceeding.

### **3.2 Back up your Terraform state**

If `terraform.tfstate` exists, create a backup:

```
cp terraform.tfstate terraform.tfstate.backup
```

Verify:

```
ls -lh terraform.tfstate*
```

Terraform state is important. It maps your configuration to actual AWS resources. Do not delete it, upload it publicly, or manually edit it.

### **3.3 Review the current Terraform configuration**

Run these commands individually:

```
cat versions.tf
```

```
cat providers.tf
```

```
cat variables.tf
```

```
cat envs/dev.tfvars
```

```
cat outputs.tf
```

Review the main configuration:

```
less main.tf
```

Press `q` to exit `less`.

**Do not replace&#x20;**`main.tf`**&#x20;yet.** We need to preserve the resource names already recorded in Terraform state. Changing a resource's Terraform address can cause Terraform to propose replacing infrastructure even when the AWS resource itself is healthy.

## **4. Verify the AWS region and existing key pair**

Your AWS key pair is named `Web-Key`, not `Web-key`.

Check the region:

```
aws ec2 describe-availability-zones \
  --region us-east-1 \
  --query 'AvailabilityZones[*].ZoneName' \
  --output table
```

Check the key pair:

```
aws ec2 describe-key-pairs \
  --region us-east-1 \
  --query 'KeyPairs[*].[KeyName,KeyPairId,KeyType]' \
  --output table
```

Expected key name:

```
Web-Key
```

Check the key pair's details:

```
aws ec2 describe-key-pairs \
  --region us-east-1 \
  --key-names Web-Key
```

### **4.1 Understand the&#x20;**`.pem`**&#x20;file**

There are two separate things:

1. **AWS key pair:** The public key registered in AWS and referenced by the EC2 launch configuration.
2. **Private key file:** The `.pem` file you need when connecting to an instance using SSH.

AWS does not let you download the original private key again after key-pair creation.

Check whether you already have a matching private key on your Windows computer or another secure location. Do not create another key pair just because the PEM file is absent from your Terraform directory.

If you have the matching PEM file on Windows, you can use it when connecting from Windows. You do not need to copy it into the Terraform project.

## **5. Correct the Terraform variables**

Open the development variables file:

```
nano envs/dev.tfvars
```

Make sure it contains these values, adjusting `admin_cidr` to your current public IPv4 address:

```
aws_region        = "us-east-1"
availability_zone = "us-east-1a"

vpc_cidr       = "192.168.0.0/16"
public_subnet  = "192.168.1.0/24"
private_subnet = "192.168.2.0/24"

instance_type = "t3.micro"

key_name   = "Web-Key"
admin_cidr = "YOUR_CURRENT_PUBLIC_IP/32"
```

To find your current public IPv4 address, run:

```
curl -4 https://checkip.amazonaws.com
```

For example, if the command returns:

```
54.221.123.229
```

then the Terraform value should be:

```
admin_cidr = "54.221.123.229/32"
```

Replace the example with the actual output from your command.

**Why&#x20;**`/32`**?** It restricts SSH access to one IPv4 address rather than opening SSH to everyone.

Save the file using:

- `Ctrl + O`
- Press `Enter`
- `Ctrl + X`

Verify the values:

```
cat envs/dev.tfvars
```

Verify the key pair setting specifically:

```
grep key_name envs/dev.tfvars
```

Expected:

```
key_name   = "Web-Key"
```

Verify the admin CIDR:

```
grep admin_cidr envs/dev.tfvars
```

If your public IP changes, update this value before attempting SSH access again.

## **6. Format and validate the existing Terraform configuration**

Run:

```
terraform fmt -recursive
```

This formats all Terraform files.

Then initialize the project:

```
terraform init
```

Terraform downloads the required provider and prepares the working directory. Because you have already initialized this project, Terraform may report that it is already initialized.

Validate the configuration:

```
terraform validate
```

Expected:

```
Success! The configuration is valid.
```

If validation fails, do not proceed to apply. Resolve the reported configuration error first.

Check the selected provider:

```
terraform providers
```

Check the lock file:

```
ls -lh .terraform.lock.hcl
```

Keep `.terraform.lock.hcl` in your Git repository so the project can use a consistent provider selection.

## **7. Verify the existing AWS resources**

Before applying anything, verify that AWS still has the resources created by your previous apply.

### **7.1 Verify the VPC**

```
aws ec2 describe-vpcs \
  --region us-east-1 \
  --vpc-ids vpc-00106932e1e3d6412 \
  --query 'Vpcs[*].[VpcId,CidrBlock,State]' \
  --output table
```

Expected CIDR:

```
192.168.0.0/16
```

### **7.2 Verify the subnets**

```
aws ec2 describe-subnets \
  --region us-east-1 \
  --filters Name=vpc-id,Values=vpc-00106932e1e3d6412 \
  --query 'Subnets[*].[SubnetId,CidrBlock,AvailabilityZone,State]' \
  --output table
```

You should find:

- `192.168.1.0/24` — public subnet
- `192.168.2.0/24` — private subnet

### **7.3 Verify the Internet Gateway**

```
aws ec2 describe-internet-gateways \
  --region us-east-1 \
  --filters Name=attachment.vpc-id,Values=vpc-00106932e1e3d6412 \
  --query 'InternetGateways[*].[InternetGatewayId,Attachments[0].State]' \
  --output table
```

### **7.4 Verify the NAT Gateway**

```
aws ec2 describe-nat-gateways \
  --region us-east-1 \
  --filter Name=vpc-id,Values=vpc-00106932e1e3d6412 \
  --query 'NatGateways[*].[NatGatewayId,State,SubnetId]' \
  --output table
```

The NAT Gateway should eventually show:

```
available
```

If it is still `pending`, wait and check again. Do not create another NAT Gateway.

### **7.5 Verify the security groups**

```
aws ec2 describe-security-groups \
  --region us-east-1 \
  --filters Name=vpc-id,Values=vpc-00106932e1e3d6412 \
  --query 'SecurityGroups[*].[GroupId,GroupName,Description]' \
  --output table
```

### **7.6 Verify EC2 instances**

```
aws ec2 describe-instances \
  --region us-east-1 \
  --filters Name=vpc-id,Values=vpc-00106932e1e3d6412 \
  --query 'Reservations[*].Instances[*].[InstanceId,State.Name,InstanceType,SubnetId,PublicIpAddress]' \
  --output table
```

The EC2 instances may not exist yet because their creation failed. That is expected.

## **8. Generate a fresh Terraform plan**

This is the most important step before applying the correction.

First, check Terraform state again:

```
terraform state list
```

If the resources from your existing project are listed, continue.

If the state file is missing or the state list is empty even though AWS resources exist, **stop**. Do not apply. We must recover or import the existing resources before Terraform can safely manage them.

### **8.1 Create a saved plan**

Run:

```
terraform plan \
  -var-file=envs/dev.tfvars \
  -out=vpc.tfplan
```

This command:

- Reads your Terraform configuration.
- Loads the development variables.
- Compares the configuration with Terraform state and AWS.
- Saves the proposed changes to `vpc.tfplan`.

### **8.2 Read the saved plan**

```
terraform show vpc.tfplan
```

Check the summary at the bottom.

Because the networking resources already exist, the expected change is generally:

```
Plan: 2 to add, 0 to change, 0 to destroy.
```

Those two additions should be the frontend and backend EC2 instances.



Expected result

&#x20;Two EC2 instances to add, with no unexpected infrastructure replacement.



**Do not approve the plan** if you see any of these:

- VPC replacement or deletion.
- Subnet replacement or deletion.
- NAT Gateway deletion or recreation.
- Route table or security group destruction.
- Unexpected changes to existing resources.

If you see a different result, share the complete plan output before proceeding. The exact expected plan can vary depending on the current state and any configuration differences.

### **8.3 Apply the saved plan**

Only after verifying that the plan is correct:

```
terraform apply vpc.tfplan
```

Notice that this time the plan file really exists. Earlier, `terraform apply vpc.tfplan` failed because you had not created that file first.

If successful, Terraform should show:

```
Apply complete!
```

The output should include the VPC ID, subnet IDs, NAT Gateway ID, and EC2 addresses.

## **9. Verify that both EC2 instances are running**

Run:

```
aws ec2 describe-instances \
  --region us-east-1 \
  --filters \
    Name=vpc-id,Values=vpc-00106932e1e3d6412 \
    Name=instance-state-name,Values=pending,running \
  --query 'Reservations[*].Instances[*].[InstanceId,State.Name,InstanceType,SubnetId,PrivateIpAddress,PublicIpAddress]' \
  --output table
```

Expected architecture:

| Instance | Subnet         | Public IP |
| -------- | -------------- | --------- |
| Frontend | Public subnet  | Yes       |
| Backend  | Private subnet | No        |

Verify Terraform outputs:

```
terraform output
```

Verify the public and private IPs from AWS:

```
aws ec2 describe-instances \
  --region us-east-1 \
  --filters \
    Name=vpc-id,Values=vpc-00106932e1e3d6412 \
    Name=instance-state-name,Values=running \
  --query 'Reservations[*].Instances[*].[Tags,PrivateIpAddress,PublicIpAddress]' \
  --output table
```

Do not assume the frontend and backend IP addresses until you inspect the actual output.

## **10. Test the public web server**

Your public EC2 instance uses Amazon Linux 2023. Its user-data configuration should install Apache (`httpd`), enable the service, and create a test web page.

First, get the public IP from:

```
terraform output
```

Then, from your Windows computer or another machine that can access the internet, open:

```
http://YOUR_PUBLIC_EC2_IP
```

You should see the test page created by your Terraform user-data script.

You can also test from the Terraform runner:

```
curl -I http://YOUR_PUBLIC_EC2_IP
```

Expected response:

```
HTTP/1.1 200 OK
```

If the web server does not respond, check:

1. The EC2 instance is running.
2. The public subnet has a default route to the Internet Gateway.
3. The instance has a public IPv4 address.
4. The security group permits inbound TCP port `80`.
5. Apache completed installation and started successfully.

To inspect the instance's system log from AWS:

```
aws ec2 get-console-output \
  --region us-east-1 \
  --instance-id YOUR_FRONTEND_INSTANCE_ID \
  --latest \
  --output text
```

This can help identify user-data or boot-time problems.

## **11. Test SSH access to the public instance**

You need the **private PEM file matching the AWS key pair&#x20;**`Web-Key`.

On Windows PowerShell, navigate to the directory where that PEM file is stored. For example:

```
cd $HOME\Downloads
```

Check that the file exists:

```
Get-ChildItem Web-Key.pem
```

If your file has a different name, use its actual filename.

Connect to the public EC2 instance:

```
ssh -i .\Web-Key.pem ec2-user@YOUR_PUBLIC_EC2_IP
```

The username for Amazon Linux 2023 is:

```
ec2-user
```

If you receive a permissions warning about the private key, correct its Windows file permissions rather than uploading the PEM file to GitHub or sharing it in chat.

**Important:** If you do not have the original private key matching `Web-Key`, you cannot recover it from AWS. Do not confuse this with the Terraform configuration issue. We will need to arrange a new key-pair access method before SSH testing.

## **12. Test the private EC2 instance**

Your private EC2 instance must not have a public IP address.

The intended connection path is:

```
Your Windows computer
        |
        | SSH
        v
Public EC2 instance
        |
        | SSH through private security group rule
        v
Private EC2 instance
```

From Windows PowerShell, if you have the matching PEM file, use SSH jump-host mode:

```
ssh -i .\Web-Key -J ec2-user@YOUR_PUBLIC_EC2_IP ec2-user@YOUR_PRIVATE_EC2_IP
```

If the key file is named `Web-Key.pem`, use:

```
ssh -i .\Web-Key.pem -J ec2-user@YOUR_PUBLIC_EC2_IP ec2-user@YOUR_PRIVATE_EC2_IP
```

This command uses the public EC2 instance as a jump host to reach the private instance.

Once connected, check:

```
hostname
```

Check its private IP:

```
hostname -I
```

Check internet connectivity through NAT:

```
curl -I https://aws.amazon.com
```

The private EC2 instance should have outbound internet access through the NAT Gateway, but it should not be directly accessible from the public internet.

If the private instance cannot reach the internet, check the private route table's default route to the NAT Gateway and ensure the NAT Gateway is in the `available` state.

## **13. Validate the complete network architecture**

Your finished project should have this architecture:

**Internet**

External users and SSH administrator

**Internet Gateway**

Connects the public subnet to the internet

**VPC — 192.168.0.0/16**

**Public subnet**

192.168.1.0/24

Frontend EC2

Apache / HTTP

Public IPv4 address

**Private subnet**

192.168.2.0/24

Backend EC2

No public IP

Private IPv4 address

**NAT Gateway + Elastic IP**

Allows private subnet outbound internet access

### **Required routing**

| Route table | Destination      | Target           |
| ----------- | ---------------- | ---------------- |
| Public      | `192.168.0.0/16` | Local            |
| Public      | `0.0.0.0/0`      | Internet Gateway |
| Private     | `192.168.0.0/16` | Local            |
| Private     | `0.0.0.0/0`      | NAT Gateway      |

### **Required security group rules**

| Security group | Inbound rule | Source                               |
| -------------- | ------------ | ------------------------------------ |
| Web SG         | TCP 80       | `0.0.0.0/0`                          |
| Web SG         | TCP 22       | Your admin IP `/32`                  |
| Private SG     | TCP 22       | Web SG                               |
| Both SGs       | Outbound     | As configured in your Terraform code |

This is a learning architecture. For a production environment, you would also evaluate high availability, multiple Availability Zones, monitoring, restricted egress, and managed access such as Systems Manager Session Manager.

## **14. Correct the Git ignore file**

Your earlier project had `.gitignor`, which is misspelled.

Create the correct file:

```
nano .gitignore
```

Add:

```
# Terraform working directory
.terraform/

# Terraform state files
*.tfstate
*.tfstate.*

# Terraform crash logs
crash.log
crash.*.log

# Terraform variable files containing environment-specific values
*.tfvars
*.tfvars.json

# Terraform plans
*.tfplan
vpc.tfplan

# Private SSH keys
*.pem
*.key

# Local overrides
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# Editor and operating system files
.vscode/
.idea/
.DS_Store
Thumbs.db
```

Save and exit.

Why these exclusions matter:

- State files can contain sensitive infrastructure information.
- Private keys must never be published.
- Terraform plans may contain sensitive values.
- `.terraform/` contains downloaded working files and should not be committed.

Do **not** ignore `.terraform.lock.hcl`. Keep it in Git.

Verify the filename:

```
ls -la .gitignore
```

You can remove the incorrectly named file after confirming it contains no unique information:

```
rm -f .gitignor
```

## **15. Prepare the README file**

Open:

```
nano README.md
```

Use this project documentation as your starting point:

# AWS VPC Infrastructure using Terraform

## Project Overview

This project provisions a custom AWS network infrastructure using Terraform.

It demonstrates Infrastructure as Code (IaC), VPC networking, public and private subnets, Internet Gateway, NAT Gateway, route tables, security groups, and EC2 deployment.

## Architecture

- AWS Region: us-east-1 (N. Virginia)
- VPC CIDR: 192.168.0.0/16
- Public Subnet: 192.168.1.0/24
- Private Subnet: 192.168.2.0/24
- Availability Zone: us-east-1a
- Public EC2: Amazon Linux 2023 with Apache
- Private EC2: Amazon Linux 2023 without a public IP
- Internet Gateway: Public subnet connectivity
- NAT Gateway: Private subnet outbound connectivity

## Technologies

- AWS
- Terraform
- Amazon Linux 2023
- AWS CLI
- Git and GitHub

## Infrastructure Components

1. Custom VPC
2. Public and private subnets
3. Internet Gateway
4. NAT Gateway and Elastic IP
5. Public and private route tables
6. Route table associations
7. Security groups
8. Public frontend EC2 instance
9. Private backend EC2 instance

## Deployment

Initialize Terraform:

```
terraform init
```

Format configuration:

```
terraform fmt -recursive
```

Validate configuration:

```
terraform validate
```

Create a plan:

```
terraform plan -var-file=envs/dev.tfvars
```

Apply infrastructure:

```
terraform apply -var-file=envs/dev.tfvars
```

View outputs:

```
terraform output
```

## Security

- SSH access to the public instance is restricted to the administrator's IP address.
- The private instance does not have a public IP.
- The private instance accepts SSH only from the public instance's security group.
- Private keys and Terraform state files must not be committed to GitHub.

## Cleanup

After testing, destroy the infrastructure to prevent unnecessary AWS charges:

```
terraform destroy -var-file=envs/dev.tfvars
```

## Disclaimer

This project is intended for educational and portfolio demonstration purposes. Production deployments require additional security, availability, monitoring, and operational controls.

The README describes the project. Update it if you later change the architecture or resource configuration.

## **16. Check the project before publishing to GitHub**

First, verify the files:

```
ls -la
```

Check Git status:

```
git status
```

If Git is not initialized:

```
git init
```

Set your Git identity if Git asks for it:

```
git config --global user.name "Your Name"
```

```
git config --global user.email "YOUR_GITHUB_EMAIL"
```

Stage the files:

```
git add .
```

Check what will be committed:

```
git status
```

Make sure the following are **not** staged:

- `terraform.tfstate`
- `terraform.tfstate.backup`
- `.terraform/`
- `.tfvars` files
- `.pem` files
- Terraform plan files

Commit:

```
git commit -m "Build AWS VPC infrastructure using Terraform"
```

Create an empty repository on GitHub. Then connect it using your actual repository URL:

```
git branch -M main
```

```
git remote add origin https://github.com/YOUR_USERNAME/aws-vpc-terraform.git
```

```
git push -u origin main
```

If `origin` already exists, inspect it first:

```
git remote -v
```

Do not add another remote blindly.

## **17. Destroy the infrastructure when testing is complete**

Important — AWS charges

NAT Gateway and its associated Elastic IP can incur charges while provisioned. Do not leave them running unnecessarily.

When you have completed the project and saved the documentation, run:

```
terraform plan -destroy -var-file=envs/dev.tfvars
```

Review the proposed destruction.

If the plan is correct, execute:

```
terraform destroy -var-file=envs/dev.tfvars
```

Type:

```
yes
```

Terraform should remove the managed resources, including the EC2 instances, NAT Gateway, Elastic IP, subnets, route tables, security groups, Internet Gateway, and VPC.

Verify that no running instances remain in the project VPC:

```
aws ec2 describe-instances \
  --region us-east-1 \
  --filters Name=vpc-id,Values=vpc-00106932e1e3d6412 \
  --query 'Reservations[*].Instances[*].[InstanceId,State.Name]' \
  --output table
```

Verify NAT Gateway status:

```
aws ec2 describe-nat-gateways \
  --region us-east-1 \
  --filter Name=vpc-id,Values=vpc-00106932e1e3d6412 \
  --query 'NatGateways[*].[NatGatewayId,State]' \
  --output table
```

Wait until the NAT Gateway is deleted. Also check the Elastic IP allocation and release it if it remains allocated and is no longer needed.

Keep your project files and GitHub repository. You can deploy the infrastructure again later with Terraform.

# **18. What I need you to run now**

The above is the complete project lifecycle. However, I don't want to give you replacement Terraform files without checking the exact resource addresses in your existing state. That would be careless, especially when your VPC and NAT Gateway already exist.

Let's start the actual audit at the beginning, using your current machine.

Run these commands in order and share the output:

**Audit commands — execute in&#x20;**`~/vpc-terraform`

```
cd ~/vpc-terraform
```

```
terraform state list
```

```
terraform output
```

```
cat versions.tf
```

```
cat providers.tf
```

```
cat variables.tf
```

```
cat envs/dev.tfvars
```

```
cat outputs.tf
```

```
cat main.tf
```

&#x20;Copy all audit commands

**Security:** Before sharing the output, redact any credentials, access keys, private keys, passwords, or sensitive values. Do not share any `.pem` file or Terraform state contents.
