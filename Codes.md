
Create the following exact folder structure.

## **1. Project structure**

```
vpc-terraform/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── versions.tf
│
├── envs/
│   └── dev.tfvars
│
├── .gitignore
└── README.md
```

## **2. versions.tf**

This file specifies the minimum Terraform version and AWS provider version.

```

terraform {
  required_version = ">= 1.6.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.60"
    }
  }
}

```

## **3. providers.tf**

Configures Terraform to communicate with AWS.

```

provider "aws" {
  region = var.aws_region

  default_tags {
    tags = {
      Project     = var.project_name
      Environment = var.environment
      ManagedBy   = "Terraform"
    }
  }
}

```

## **4. variables.tf**

All configurable values are declared here.

```

variable "project_name" {
  description = "Project name"
  type        = string
  default     = "terraform-vpc-demo"
}

variable "environment" {
  description = "Environment name"
  type        = string
  default     = "dev"
}

variable "aws_region" {
  description = "AWS deployment region"
  type        = string
  default     = "ap-south-1"
}

variable "availability_zone" {
  description = "Availability Zone"
  type        = string
  default     = "ap-south-1a"
}

variable "vpc_cidr" {
  description = "VPC CIDR"
  type        = string
  default     = "192.168.0.0/16"
}

variable "public_subnet_cidr" {
  description = "Public subnet CIDR"
  type        = string
  default     = "192.168.1.0/24"
}

variable "private_subnet_cidr" {
  description = "Private subnet CIDR"
  type        = string
  default     = "192.168.2.0/24"
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

variable "key_name" {
  description = "Existing AWS EC2 key pair name"
  type        = string
}

variable "admin_cidr" {
  description = "Your public IP allowed to SSH"
  type        = string

  validation {
    condition     = can(cidrnetmask(var.admin_cidr))
    error_message = "Provide a valid IPv4 CIDR, such as 203.0.113.10/32."
  }
}

```

## **5. main.tf**

This is the main infrastructure file. It creates all AWS resources.

```

# ==========================================
# AMAZON LINUX 2023 AMI
# ==========================================

data "aws_ssm_parameter" "al2023_ami" {
  name = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64"
}


# ==========================================
# VPC
# ==========================================

resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "${var.project_name}-vpc"
  }
}


# ==========================================
# PUBLIC SUBNET
# ==========================================

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.public_subnet_cidr
  availability_zone       = var.availability_zone
  map_public_ip_on_launch = true

  tags = {
    Name = "${var.project_name}-public-subnet"
    Tier = "Public"
  }
}


# ==========================================
# PRIVATE SUBNET
# ==========================================

resource "aws_subnet" "private" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.private_subnet_cidr
  availability_zone       = var.availability_zone
  map_public_ip_on_launch = false

  tags = {
    Name = "${var.project_name}-private-subnet"
    Tier = "Private"
  }
}


# ==========================================
# INTERNET GATEWAY
# ==========================================

resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "${var.project_name}-igw"
  }
}


# ==========================================
# PUBLIC ROUTE TABLE
# ==========================================

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }

  tags = {
    Name = "${var.project_name}-public-rt"
  }
}


# ==========================================
# PUBLIC ROUTE TABLE ASSOCIATION
# ==========================================

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}


# ==========================================
# ELASTIC IP FOR NAT GATEWAY
# ==========================================

resource "aws_eip" "nat" {
  domain = "vpc"

  depends_on = [aws_internet_gateway.igw]

  tags = {
    Name = "${var.project_name}-nat-eip"
  }
}


# ==========================================
# NAT GATEWAY
# ==========================================

resource "aws_nat_gateway" "main" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public.id

  depends_on = [aws_internet_gateway.igw]

  tags = {
    Name = "${var.project_name}-nat"
  }
}


# ==========================================
# PRIVATE ROUTE TABLE
# ==========================================

resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main.id
  }

  tags = {
    Name = "${var.project_name}-private-rt"
  }
}


# ==========================================
# PRIVATE ROUTE TABLE ASSOCIATION
# ==========================================

resource "aws_route_table_association" "private" {
  subnet_id      = aws_subnet.private.id
  route_table_id = aws_route_table.private.id
}


# ==========================================
# PUBLIC SECURITY GROUP
# ==========================================

resource "aws_security_group" "public" {
  name        = "${var.project_name}-public-sg"
  description = "Allow HTTP and restricted SSH"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "HTTP access"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "SSH from administrator IP"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.admin_cidr]
  }

  egress {
    description = "Allow outbound traffic"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "${var.project_name}-public-sg"
  }
}


# ==========================================
# PRIVATE SECURITY GROUP
# ==========================================

resource "aws_security_group" "private" {
  name        = "${var.project_name}-private-sg"
  description = "Allow SSH from public EC2 only"
  vpc_id      = aws_vpc.main.id

  ingress {
    description     = "SSH from bastion security group"
    from_port       = 22
    to_port         = 22
    protocol        = "tcp"
    security_groups = [aws_security_group.public.id]
  }

  egress {
    description = "Allow outbound traffic"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "${var.project_name}-private-sg"
  }
}


# ==========================================
# PUBLIC EC2 - APACHE WEB SERVER
# ==========================================

resource "aws_instance" "frontend" {
  ami                         = data.aws_ssm_parameter.al2023_ami.value
  instance_type               = var.instance_type
  subnet_id                   = aws_subnet.public.id
  vpc_security_group_ids      = [aws_security_group.public.id]
  associate_public_ip_address = true
  key_name                    = var.key_name

  user_data = <<-EOF
    #!/bin/bash
    set -eux

    dnf update -y
    dnf install -y httpd

    systemctl enable --now httpd

    cat > /var/www/html/index.html <<'HTML'
    <!DOCTYPE html>
    <html>
      <head>
        <title>Terraform VPC Project</title>
      </head>
      <body>
        <h1>Hello from Public EC2</h1>
        <h2>Amazon Linux 2023</h2>
        <p>Apache Web Server is running successfully.</p>
      </body>
    </html>
    HTML
  EOF

  depends_on = [
    aws_route_table_association.public
  ]

  tags = {
    Name = "${var.project_name}-frontend-public"
    Tier = "Public"
  }
}


# ==========================================
# PRIVATE EC2 - NGINX APPLICATION SERVER
# ==========================================

resource "aws_instance" "backend" {
  ami                    = data.aws_ssm_parameter.al2023_ami.value
  instance_type          = var.instance_type
  subnet_id              = aws_subnet.private.id
  vpc_security_group_ids = [aws_security_group.private.id]
  key_name               = var.key_name

  user_data = <<-EOF
    #!/bin/bash
    set -eux

    dnf update -y
    dnf install -y nginx

    systemctl enable --now nginx

    echo "Hello from Private EC2 - Amazon Linux 2023" \
      > /usr/share/nginx/html/index.html
  EOF

  depends_on = [
    aws_route_table_association.private
  ]

  tags = {
    Name = "${var.project_name}-backend-private"
    Tier = "Private"
  }
}

```

**Important:** The public EC2 is also our bastion host. The private EC2 has no public IP and only accepts SSH from the public EC2 security group.

## **6. outputs.tf**

Displays important deployment information after Terraform apply.

```

output "vpc_id" {
  description = "Created VPC ID"
  value       = aws_vpc.main.id
}

output "public_subnet_id" {
  description = "Public subnet ID"
  value       = aws_subnet.public.id
}

output "private_subnet_id" {
  description = "Private subnet ID"
  value       = aws_subnet.private.id
}

output "public_ec2_ip" {
  description = "Public EC2 IP"
  value       = aws_instance.frontend.public_ip
}

output "public_ec2_dns" {
  description = "Public EC2 DNS"
  value       = aws_instance.frontend.public_dns
}

output "private_ec2_ip" {
  description = "Private EC2 private IP"
  value       = aws_instance.backend.private_ip
}

output "nat_gateway_id" {
  description = "NAT Gateway ID"
  value       = aws_nat_gateway.main.id
}

```

## **7. envs/dev.tfvars**

This file contains the actual configuration for your development environment.

Change the two placeholders before deployment

```

project_name      = "terraform-vpc-demo"
environment       = "dev"

aws_region        = "ap-south-1"
availability_zone = "ap-south-1a"

vpc_cidr            = "192.168.0.0/16"
public_subnet_cidr  = "192.168.1.0/24"
private_subnet_cidr = "192.168.2.0/24"

instance_type = "t3.micro"

# Existing EC2 key pair name
key_name = "YOUR_KEY_PAIR_NAME"

# Your current public IPv4 address with /32
admin_cidr = "YOUR_PUBLIC_IP/32"

```

For example, if your public IP is `198.51.100.25`, configure:

```
admin_cidr = "198.51.100.25/32"
```

Use your actual IP, not the example.

## **8. .gitignore**

Protect Terraform state, local credentials and private keys.

```

# Terraform
.terraform/
*.tfstate
*.tfstate.*
*.tfstate.backup
crash.log
crash.*.log

# Variable files
*.auto.tfvars
*.tfvars
!envs/dev.tfvars

# Terraform overrides
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# Credentials
.aws/
*.pem
*.key
id_rsa
id_ed25519

# Terraform CLI
.terraformrc
terraform.rc

```

## **9. README.md**

Copy this complete documentation into your `README.md` file.

````

# Terraform AWS VPC Infrastructure

## Project Overview

This project provisions AWS networking infrastructure using Terraform and Amazon Linux 2023.

### Features

- Custom VPC
- Public Subnet
- Private Subnet
- Internet Gateway
- NAT Gateway
- Elastic IP
- Public Route Table
- Private Route Table
- Security Groups
- Public EC2 Web Server (Apache)
- Private EC2 Application Server (Nginx)
- Private EC2 internet connectivity through NAT

## Architecture

```text
                  INTERNET
                      |
                Internet Gateway
                      |
                PUBLIC SUBNET
                192.168.1.0/24
                      |
                Public EC2
                Apache Server
                Bastion Host
                      |
                 NAT Gateway
                      |
                PRIVATE SUBNET
                192.168.2.0/24
                      |
                Private EC2
                Nginx Server
```

## Technology Stack

- AWS
- Terraform
- Amazon Linux 2023
- Apache
- Nginx
- VPC
- EC2
- NAT Gateway
- Internet Gateway

## Project Structure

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

1. AWS account
2. Amazon Linux 2023
3. AWS CLI
4. Terraform >= 1.6
5. Existing AWS EC2 key pair
6. Configured AWS credentials

## Deployment

### Initialize Terraform

```bash
terraform init
```

### Format code

```bash
terraform fmt -recursive
```

### Validate configuration

```bash
terraform validate
```

### Review deployment

```bash
terraform plan -var-file="envs/dev.tfvars"
```

### Deploy infrastructure

```bash
terraform apply -var-file="envs/dev.tfvars"
```

## Testing

### Test public web server

```bash
curl http://PUBLIC_EC2_IP
```

### Connect to public EC2

```bash
ssh -i key.pem ec2-user@PUBLIC_IP
```

### Connect to private EC2 through public EC2

```bash
ssh -i key.pem -J ec2-user@PUBLIC_IP ec2-user@PRIVATE_IP
```

### Test private internet connectivity

```bash
curl -I https://amazon.com
```

### Test private Nginx

```bash
curl http://localhost
```

## Cleanup

Destroy the infrastructure after testing:

```bash
terraform destroy -var-file="envs/dev.tfvars"
```

## Security

- Public SSH restricted to administrator IP.
- Private EC2 has no public IP.
- Private SSH allowed only from public EC2 security group.
- NAT Gateway provides outbound internet connectivity.

## Author

Sahil

DevOps & Cloud Learner

AWS | Terraform | Docker | Kubernetes

````

## **10. Execute the entire project**

Once you have created all the files, run these commands from the root project directory:

```
terraform init

terraform fmt -recursive

terraform validate

terraform plan -var-file="envs/dev.tfvars"

terraform apply -var-file="envs/dev.tfvars"
```

## **11. Expected final results**

| Test              | Expected result      |
| ----------------- | -------------------- |
| VPC               | Created              |
| Public subnet     | Created              |
| Private subnet    | Created              |
| Internet Gateway  | Attached             |
| NAT Gateway       | Available            |
| Public EC2        | Running              |
| Private EC2       | Running              |
| Apache            | Accessible over HTTP |
| Nginx             | Running privately    |
| Private internet  | Working through NAT  |
| Private public IP | None                 |

**One final warning:** NAT Gateway is chargeable even when you're not actively testing. Run `terraform destroy` after completing the practical.

My recommendation is to execute these files in order and validate each stage before moving to the next. That way, if AWS throws an error, we know exactly which component needs fixing.
