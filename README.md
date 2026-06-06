# Multi-Tier Azure Cloud Infrastructure ☁️

A multi-tier cloud infrastructure project on Microsoft Azure, provisioned entirely
with modular Terraform and containerized with Docker. Built to practice
Infrastructure as Code (IaC) best practices in a real cloud environment.

---

## Architecture

```
                    ┌─────────────────────────────────────┐
                    │         Microsoft Azure              │
                    │                                      │
                    │  ┌──────────────┐  ┌─────────────┐  │
Internet ──────────►│  │ Public Subnet│  │Private Subnet│  │
                    │  │              │  │              │  │
                    │  │  VM 1        │  │  VM 2        │  │
                    │  │  Python App  │  │  PostgreSQL  │  │
                    │  │  (Docker)    │  │  (Docker)    │  │
                    │  └──────────────┘  └─────────────┘  │
                    │                                      │
                    │  NSG · VNet · Resource Groups        │
                    └─────────────────────────────────────┘
```

---

## Tech Stack

| Category | Tools |
|---|---|
| Cloud Provider | Microsoft Azure |
| Infrastructure as Code | Terraform (modular) |
| Containerization | Docker |
| Application | Python (web app) |
| Database | PostgreSQL |
| Provisioning | cloud-init |
| Networking | Azure VNet, NSG, public/private subnets |

---

## Terraform Modules

```
terraform/
├── main.tf
├── variables.tf
├── outputs.tf
└── modules/
    ├── compute/      # VM provisioning
    ├── network/      # VNet, subnets, NSG rules
    ├── security/     # Security groups, firewall rules
    └── storage/      # Storage resources
```

Each module is independent and reusable — follows IaC best practices for
separation of concerns.

---

## Infrastructure Highlights

- **Segmented networking** — Python app on public subnet, PostgreSQL on private subnet
  (database not exposed to internet)
- **cloud-init automation** — VMs configure and start services automatically on boot,
  no manual SSH setup needed
- **Modular Terraform** — each infrastructure concern in its own module
- **Docker containerization** — app and DB run as containers on the VMs

---

## Deployment

```bash
# Clone the repo
git clone https://github.com/Shayca12/azure-infra.git
cd azure-infra

# Authenticate to Azure
az login

# Initialize Terraform
terraform init

# Preview changes
terraform plan

# Deploy
terraform apply
```

> **Note:** Requires an active Azure subscription and the Azure CLI installed.

---

## Author

**Shay Carmely** — Junior DevOps Engineer  
[LinkedIn](https://www.linkedin.com/in/shay-carmely-9b43aa271/) · [GitHub](https://github.com/Shayca12)
