# Terraform AWS VPC Infrastructure (Amazon Linux 2023)

A Terraform project that provisions a custom AWS VPC with public and private subnets, an Internet Gateway, a NAT Gateway, route tables, security groups, and two Amazon Linux 2023 EC2 instances.

## Architecture

```text
                         INTERNET
                            |
                     Internet Gateway
                            |
                 +----------+----------+
                 |                     |
           PUBLIC SUBNET          Public Route Table
           192.168.1.0/24         0.0.0.0/0 -> IGW
                 |
          +----------------+
          | Public EC2     |
          | Amazon Linux 2023
          | Apache / Bastion
          +----------------+
                 |
             NAT Gateway
                 |
             Elastic IP
                 |
          Private Route Table
          0.0.0.0/0 -> NAT
                 |
           PRIVATE SUBNET
           192.168.2.0/24
                 |
          +----------------+
          | Private EC2    |
          | Amazon Linux 2023
          | Nginx           |
          +----------------+
```

## Resources created

- Custom VPC: `192.168.0.0/16`
- Public subnet: `192.168.1.0/24`
- Private subnet: `192.168.2.0/24`
- Internet Gateway
- Public and private route tables and subnet associations
- Elastic IP and NAT Gateway
- Separate security groups for public and private EC2 instances
- Public EC2 running Apache
- Private EC2 running Nginx, without a public IP

## Security design

- TCP/80 is open to the internet for the demo web page.
- TCP/22 on the public EC2 is restricted to `admin_cidr` (your public IP with `/32`).
- TCP/22 on the private EC2 is allowed only from the public EC2 security group.
- The private EC2 has no public IPv4 address.
- The NAT Gateway allows private-subnet instances to initiate outbound internet connections. It does not allow unsolicited inbound internet connections.

> This is a single-AZ learning/demo architecture. A production design should consider multiple Availability Zones, a highly available NAT strategy, private access paths such as Systems Manager, tighter egress rules, monitoring, backups, and a remote Terraform state backend with locking.

## Folder structure

```text
vpc-terraform/
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── versions.tf
├── envs/
│   └── dev.tfvars
├── .gitignore
└── README.md
```

## Prerequisites

1. An AWS account with permission to create VPC, subnet, route table, Internet Gateway, Elastic IP, NAT Gateway, security groups, EC2 instances, and read the Amazon Linux public SSM parameter.
2. AWS CLI configured with credentials for the intended account.
3. Terraform 1.6 or newer.
4. An existing EC2 key pair in the selected region.
5. The matching private key file on the computer from which you will SSH.
6. Your current public IPv4 address for the SSH allowlist.

Do not commit AWS access keys, SSH private keys, Terraform state, or real secrets to Git.

## Step 1 - Install tools on Amazon Linux 2023

Run these commands on the Amazon Linux 2023 machine where you intend to run Terraform:

```bash
sudo dnf update -y
sudo dnf install -y curl unzip git
```

Check whether AWS CLI is already installed:

```bash
aws --version
```

If the command is not found, install AWS CLI v2:

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
rm -rf aws awscliv2.zip
```

Install Terraform using HashiCorp's RPM repository:

```bash
sudo dnf install -y yum-utils
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/AmazonLinux/hashicorp.repo
sudo dnf install -y terraform
terraform version
```

The Terraform version must satisfy the constraint in `versions.tf` (1.6.0 or newer).

## Step 2 - Configure AWS credentials

For an IAM user/profile with access keys:

```bash
aws configure
```

Enter the access key, secret key, default region `ap-south-1`, and output format `json` when prompted.

For an EC2 machine with an attached IAM role, do not run `aws configure` with long-lived keys. Verify the role instead:

```bash
aws sts get-caller-identity
```

Confirm that the returned AWS account and identity are the intended ones. Use least-privilege IAM permissions; do not use root credentials.

## Step 3 - Create or verify an EC2 key pair

In the AWS Console:

1. Open **EC2**.
2. Select **Key pairs** under **Network & Security**.
3. Confirm that a key pair exists in **Asia Pacific (Mumbai) / ap-south-1**.
4. If not, choose **Create key pair**.
5. Use a name such as `vpc-demo-key`, select PEM format, and download the private key.
6. Store the private key securely. AWS does not let you download the same private key again.

Verify that the key pair exists:

```bash
aws ec2 describe-key-pairs --region ap-south-1 --query 'KeyPairs[].KeyName' --output table
```

The value of `key_name` in `envs/dev.tfvars` must exactly match one of these names. It is the AWS key-pair name, not automatically the filename of your local private key.

If your private key is on the Amazon Linux machine, set safe permissions:

```bash
chmod 400 ~/vpc-demo-key.pem
```

If the private key is on your Windows computer but Terraform runs on a separate Amazon Linux machine, keep the key on the computer from which you will run SSH, or securely transfer it. Never commit it to Git.

## Step 4 - Find your public IPv4 address

From the machine that will SSH to the public EC2:

```bash
curl -4 https://checkip.amazonaws.com
```

Suppose it returns `198.51.100.25`. The CIDR to enter is `198.51.100.25/32`.

The IP above is an example only. Use the address returned by your command.

## Step 5 - Create the project directory

```bash
mkdir -p ~/vpc-terraform/envs
cd ~/vpc-terraform
```

Create the files shown in this repository using the provided Terraform code. If you cloned this repository, simply enter its directory.

Edit the environment file:

```bash
vi envs/dev.tfvars
```

Replace both placeholders:

```hcl
key_name   = "vpc-demo-key"
admin_cidr = "YOUR_CURRENT_PUBLIC_IP/32"
```

Use your actual key pair name and current public IP. Save and exit in `vi` with `Esc`, then `:wq`, then Enter.

Review the values:

```bash
cat envs/dev.tfvars
```

## Step 6 - Initialize Terraform

```bash
terraform init
```

This downloads the AWS provider and initializes the working directory.

Expected result includes:

```text
Terraform has been successfully initialized!
```

## Step 7 - Format and validate

```bash
terraform fmt -recursive
terraform validate
```

Expected validation result:

```text
Success! The configuration is valid.
```

If validation fails, read the exact file and line number in the error before proceeding.

## Step 8 - Review the execution plan

```bash
terraform plan -var-file="envs/dev.tfvars"
```

Review the plan carefully. It should show resources being created, including one VPC, two subnets, one Internet Gateway, one NAT Gateway, two route tables, security groups, an Elastic IP, and two EC2 instances.

Do not apply if the plan contains unexpected deletions or modifications.

## Step 9 - Deploy

```bash
terraform apply -var-file="envs/dev.tfvars"
```

Read the plan and type:

```text
yes
```

Terraform creates the infrastructure. NAT Gateway provisioning can take several minutes.

When the apply completes, Terraform prints the outputs. Save the public and private IP addresses.

You can retrieve them again at any time:

```bash
terraform output
terraform output -raw public_ec2_ip
terraform output -raw private_ec2_ip
```

## Step 10 - Test the public web server

From your browser, open:

```text
http://PUBLIC_EC2_IP
```

Replace `PUBLIC_EC2_IP` with the output from Terraform.

Expected page heading:

```text
Hello from Public EC2 - Amazon Linux 2023
```

You can also test from your terminal:

```bash
curl -I http://$(terraform output -raw public_ec2_ip)
```

If the page does not load immediately, user data may still be running. Wait a few minutes and retry. If it still fails, connect to the public instance and inspect:

```bash
sudo cloud-init status --long
sudo systemctl status httpd
sudo journalctl -u httpd --no-pager -n 50
sudo cat /var/log/cloud-init-output.log
```

## Step 11 - SSH into the public EC2

Run this from the computer that has the matching private key:

```bash
ssh -i ~/vpc-demo-key.pem ec2-user@PUBLIC_EC2_IP
```

Replace the key path and public IP with your actual values.

On Amazon Linux 2023, the default SSH username is:

```text
ec2-user
```

## Step 12 - SSH into the private EC2 through the public EC2

The private instance has no public IP. Use SSH ProxyJump from your local machine:

```bash
ssh -i ~/vpc-demo-key.pem \
  -J ec2-user@PUBLIC_EC2_IP \
  ec2-user@PRIVATE_EC2_IP
```

Replace both IP addresses and the key path.

If you are using Windows PowerShell, the command can be entered on one line:

```powershell
ssh -i "C:\path\to\vpc-demo-key.pem" -J ec2-user@PUBLIC_EC2_IP ec2-user@PRIVATE_EC2_IP
```

The same key pair is attached to both EC2 instances. The private instance security group permits SSH from the public instance security group only.

## Step 13 - Test private EC2 outbound internet through NAT

After logging into the private EC2:

```bash
curl -I https://amazon.com
```

You should receive an HTTP response if NAT routing and DNS are working.

Check the private server's Nginx service:

```bash
sudo systemctl status nginx
curl http://localhost
```

Expected response:

```text
Hello from Private EC2 - Amazon Linux 2023
```

Check the private instance's network addresses:

```bash
ip -brief address
```

The instance should have a private address, not a public IPv4 address.

## Step 14 - Verify the infrastructure in AWS

In the AWS Console, select the `ap-south-1` region and inspect:

- **VPC:** confirm the custom VPC and CIDR.
- **Subnets:** confirm public and private subnet CIDRs.
- **Internet Gateways:** confirm the IGW is attached to the VPC.
- **NAT Gateways:** confirm the NAT Gateway is available.
- **Route Tables:** public default route should target the IGW; private default route should target the NAT Gateway.
- **EC2:** public instance should have a public IPv4 address; private instance should not.
- **Security Groups:** confirm the SSH source restrictions.

You can also inspect the Terraform outputs:

```bash
terraform output
```

## Step 15 - Destroy the infrastructure

This project creates billable resources, especially the NAT Gateway. Destroy the infrastructure when the practical is complete:

```bash
terraform destroy -var-file="envs/dev.tfvars"
```

Review the destruction plan and type:

```text
yes
```

Verify that Terraform reports successful destruction.

You can confirm that the resources are gone in the AWS Console. Do not manually delete resources while Terraform is still managing them unless you understand how to reconcile the state.

## Troubleshooting

### InvalidKeyPair.NotFound

Cause: the key pair name does not exist in the selected region or does not match the configured name.

Check:

```bash
aws ec2 describe-key-pairs --region ap-south-1 --output table
```

Update `key_name` in `envs/dev.tfvars`.

### SSH connection timeout

Check:

- Your current public IP matches `admin_cidr`.
- The public EC2 has a public IPv4 address.
- The public subnet route table has `0.0.0.0/0` pointing to the IGW.
- The instance is running.
- TCP/22 is allowed by the public security group.

If your ISP changes your public IP, update `admin_cidr` and apply again.

### Private EC2 cannot access the internet

Check:

- NAT Gateway state is `Available`.
- NAT Gateway is in the public subnet.
- The public route table has a default route to the IGW.
- The private route table has a default route to the NAT Gateway.
- The private subnet is associated with the private route table.
- Private security group allows outbound traffic.
- VPC DNS support is enabled.

### Apache page is not loading

Connect to the public EC2 and run:

```bash
sudo cloud-init status --long
sudo systemctl status httpd
sudo journalctl -u httpd --no-pager -n 50
sudo cat /var/log/cloud-init-output.log
```

### Terraform says the configuration is invalid

Run:

```bash
terraform fmt -recursive
terraform validate
```

Read the first reported error and correct that issue before running `terraform plan` again.

## Production improvements

This is a useful single-AZ learning project, but it is not a complete production architecture. Consider these upgrades before using a similar design for a real workload:

- Public and private subnets across at least two Availability Zones.
- NAT Gateway per Availability Zone for higher availability.
- Systems Manager Session Manager instead of public SSH bastion access.
- Application Load Balancer for frontend traffic.
- RDS in isolated private database subnets.
- More restrictive egress security-group rules.
- CloudWatch monitoring, logging and alarms.
- S3 remote Terraform state with a supported state-locking mechanism.
- Encryption, backups, IAM least privilege and disaster recovery.

## Author

**Sahil — DevOps & Cloud Learner | Terraform | AWS | Docker | Kubernetes**

Always Building. Always Automating.
