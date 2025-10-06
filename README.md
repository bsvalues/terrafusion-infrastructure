# TerraFusion Infrastructure

Infrastructure as Code (IaC) and deployment automation for TerraFusion platform.

## 🎯 Purpose

Automated deployment and infrastructure management for all TerraFusion components.

## 📦 Components

- **infrastructure/** - IaC definitions
- **iac/** - Infrastructure as Code
- **deployment/** - Deployment scripts and configurations
- **.github/** - CI/CD workflows
- **scripts/** - Automation scripts
- **docker/** - Container definitions
- **helmfile/** - Kubernetes Helm configurations

## 🚀 Getting Started

\\\ash
# Deploy to Azure
cd infrastructure/azure
terraform init
terraform plan
terraform apply

# Deploy with Kubernetes
cd helmfile
helmfile sync
\\\

## 🔧 Technologies

- Terraform - Infrastructure as Code
- Kubernetes - Container orchestration
- Helm - Kubernetes package manager
- Docker - Containerization
- GitHub Actions - CI/CD

---

**Part of the TerraFusion OS Platform**  
Extracted from monorepo: 2025-10-06
