# Deploy an Amazon EKS Cluster Using Terraform

## Project Overview

This project demonstrates how to provision AWS infrastructure for an Amazon EKS (Elastic Kubernetes Service) cluster using Terraform (Infrastructure as Code).

The project focuses on automating cloud infrastructure, configuring networking and security, and setting up Kubernetes worker nodes using AWS services.

## Technologies Used

- **Cloud Provider:** Amazon Web Services (AWS)
- **Infrastructure as Code:** Terraform
- **Container Orchestration:** Amazon EKS, Kubernetes
- **Networking:** AWS VPC, Public and Private Subnets
- **Security:** AWS IAM, Security Groups
- **Version Control:** Git and GitHub

## Project Objectives

- Create an AWS VPC with public and private subnets across multiple Availability Zones.
- Configure IAM roles and permissions for the EKS cluster and worker nodes.
- Provision an Amazon EKS cluster using Terraform.
- Configure managed node groups for running Kubernetes workloads.
- Automate infrastructure provisioning using Terraform.

## Project Structure

```text
aws-eks/
├── Jenkinsfile
├── main.tf
├── outputs.tf
├── providers.tf
├── varibles.tf
└── README.md
```

## Terraform Deployment Steps

**1. Initialize Terraform**

```bash
terraform init
```

**2. Validate the configuration**

```bash
terraform validate
```

**3. Review the execution plan**

```bash
terraform plan
```

**4. Deploy the infrastructure**

```bash
terraform apply
```

**5. Configure kubectl**

```bash
aws eks update-kubeconfig --region YOUR_AWS_REGION --name YOUR_CLUSTER_NAME
```

**6. Verify the cluster**

```bash
kubectl get nodes
```

## Cleanup

To delete the infrastructure and avoid ongoing AWS charges:

```bash
terraform destroy
```

## Outcomes

- Understanding AWS EKS architecture.
- Working with Terraform for Infrastructure as Code.
- Learning AWS networking and IAM configuration.
- Understanding Kubernetes cluster and managed node group setup.
