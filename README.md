# ☁️ AWS Infrastructure Automation — Terraform (VMSigma Finserv)

> Terraform-based Infrastructure as Code (IaC) to provision a production-ready AWS environment for microservices deployment at **VMSigma Finserv**.

---

## 🏗️ Infrastructure Overview

```
AWS ap-south-1 (Mumbai)
├── VPC (10.0.0.0/16)
│   ├── Public Subnets  (3 AZs) — Load Balancer, Bastion Host
│   ├── Private Subnets (3 AZs) — EKS Worker Nodes
│   ├── Internet Gateway
│   └── NAT Gateway
├── EKS Cluster (Kubernetes 1.28)
│   └── Managed Node Group (t3.medium, Auto Scaling 1–5)
└── EC2 Bastion Host (Amazon Linux 2)
```

---

## 🛠️ Tech Stack

| Component          | Technology                     |
|--------------------|--------------------------------|
| IaC Tool           | Terraform >= 1.5               |
| Cloud Provider     | AWS (ap-south-1)               |
| Networking         | VPC, Subnets, IGW, NAT Gateway |
| Container Platform | AWS EKS (Kubernetes 1.28)      |
| Remote State       | S3 + DynamoDB (state lock)     |
| EC2                | Bastion Host (Amazon Linux 2)  |

---

## 📁 Project Structure

```
terraform-aws-infra/
├── terraform/
│   ├── main.tf           # Root module — calls all sub-modules
│   ├── variables.tf      # Input variables
│   ├── outputs.tf        # Output values
│   └── modules/
│       ├── vpc/          # VPC, subnets, IGW, NAT, route tables
│       ├── eks/          # EKS cluster + managed node group + IAM roles
│       └── ec2/          # Bastion host + security group
└── README.md
```

---

## 🚀 Usage

### Prerequisites
- Terraform >= 1.5 installed
- AWS CLI configured with appropriate IAM permissions
- S3 bucket for remote state: `vmsigma-terraform-state`
- DynamoDB table for state locking: `vmsigma-terraform-lock`

### Deploy

```bash
cd terraform/

# Initialize with remote backend
terraform init

# Review plan
terraform plan -var="environment=production"

# Apply
terraform apply -var="environment=production" -auto-approve
```

### Connect to EKS after deployment

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name vmsigma-eks-cluster

kubectl get nodes
```

### Destroy (cleanup)

```bash
terraform destroy -var="environment=production"
```

---

## 🔑 Key Highlights

- ✅ **Remote state with locking** — S3 backend + DynamoDB prevents state conflicts
- ✅ **High Availability** — Resources spread across 3 Availability Zones
- ✅ **Private EKS nodes** — Worker nodes in private subnets, exposed via NAT
- ✅ **Auto Scaling** — Node group scales from 1 to 5 nodes based on load
- ✅ **Default tags** — All resources tagged with Project, Environment, ManagedBy
- ✅ **Cost Optimization** — t3.medium spot-compatible node types used

---

## 👩‍💻 Author

**Himaja Dudikatla** — AWS DevOps Engineer  
📧 himaja.connect@gmail.com  
🔗 [linkedin.com/in/himajadudikatla](https://linkedin.com/in/himajadudikatla)
