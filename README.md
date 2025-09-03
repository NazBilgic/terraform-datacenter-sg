# Terraform Security Group - datacenter-sg

This task provisions a security group using Terraform as part of the Nautilus DevOps migration initiative.  
The security group is created under the default VPC in the **us-east-1** region.

---

## Task Description
- Security group name: `datacenter-sg`  
- Description: `Security group for Nautilus App Servers`  
- Inbound rules:  
  - HTTP (port 80) from `0.0.0.0/0`  
  - SSH (port 22) from `0.0.0.0/0`  
- Outbound rules:  
  - Allow all traffic (default egress)  

---

## Project Structure
terraform/
├── main.tf # Terraform configuration for the security group
├── provider.tf # AWS provider configured for LocalStack
├── .gitignore # Ignores .terraform, state files, and .pem keys
└── README.md # Project documentation

yaml
Copy code

---

## Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/NazBilgic/terraform-datacenter-sg.git
   cd terraform-datacenter-sg
Initialize Terraform:

bash
Copy code
terraform init
Review the plan:

bash
Copy code
terraform plan
Apply configuration:

bash
Copy code
terraform apply -auto-approve
Verification
List security groups to confirm creation:

bash
Copy code
aws ec2 describe-security-groups --endpoint-url=http://aws:4566
Expected result should include a group named datacenter-sg with the defined inbound and outbound rules.

Security Notes
Security groups should be scoped appropriately in real environments.

Allowing SSH (22) from 0.0.0.0/0 is for demo purposes only. In production, restrict to trusted IPs.

Infrastructure is managed with Terraform for consistency, automation, and repeatability.