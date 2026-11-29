# Deploy an Amazon EKS Cluster Using Terraform

## Project Overview
This project demonstrates how to provision and manage a fully functional, production-ready **Amazon EKS (Elastic Kubernetes Service)** cluster on AWS using **Terraform** for Infrastructure as Code (IaC).

## Technologies Used
- **Cloud Provider:** AWS
- **Infrastructure as Code:** Terraform
- **Container Orchestration:** Amazon EKS, Kubernetes (kubectl)
- **Networking & Security:** AWS VPC, IAM, Security Groups

## Project Objectives
- Create a dedicated **AWS VPC** with public and private subnets across multiple Availability Zones (AZs).
- Set up appropriate **IAM Roles & Policies** for EKS cluster control plane and worker nodes.
- Deploy an **Amazon EKS Cluster** using official Terraform modules.
- Configure managed **Node Groups** for scalable workload execution.

## Project Structure
```text
.
├── main.tf           # Primary Terraform configuration and module invocations
├── variables.tf      # Input variables (region, cluster name, node instance types)
├── outputs.tf        # Output details (EKS endpoint, cluster security group ID)
├── vpc.tf            # VPC, subnets, and routing table configuration
├── eks.tf            # EKS cluster and managed node group definitions
└── README.md         # Project documentation
```

## Terraform Deployment Commands

1. **Initialize Terraform:**
   ```bash
   terraform init
   ```

2. **Validate Configuration:**
   ```bash
   terraform validate
   ```

3. **Preview Infrastructure Plan:**
   ```bash
   terraform plan
   ```

4. **Apply Configuration to AWS:**
   ```bash
   terraform apply -auto-approve
   ```

5. **Configure `kubectl` Context:**
   ```bash
   aws eks update-kubeconfig --region us-east-1 --name my-eks-cluster
   ```

## Cleanup Instructions
To avoid incurring unnecessary AWS charges, destroy all provisioned infrastructure:
```bash
terraform destroy -auto-approve
```.
