<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=260&section=header&text=CI%2FCD%20INFRASTRUCTURE%20PIPELINE&fontSize=34&fontColor=ffffff&fontAlignY=38&desc=AUTOMATION%20%20%E2%80%A2%20%20DELIVERY%20%20%E2%80%A2%20%20CLOUD&descSize=14&descAlignY=58&animation=twinkling&color=0:050816,18:22d3ee,48:6366f1,78:c084fc,100:090b1a&stroke=22d3ee&strokeWidth=2" width="100%" alt="CI/CD INFRASTRUCTURE PIPELINE"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=2800&pause=900&color=22d3ee&center=true&vCenter=true&width=760&lines=AUTOMATION%20%20%E2%80%A2%20%20DELIVERY%20%20%E2%80%A2%20%20CLOUD" alt="Animated project tagline"/>

[![GitHub](https://img.shields.io/badge/OPEN%20SOURCE-0B1020?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rahulbonkur/jenkins-terraform) [![Profile](https://img.shields.io/badge/ENGINEER-RAHUL%20BONKUR-111827?style=for-the-badge&logo=github&logoColor=22d3ee)](https://github.com/rahulbonkur)

</div>

---

![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-D24939?logo=jenkins&logoColor=white)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/Cloud-AWS-232F3E?logo=amazonaws&logoColor=white)

This project demonstrates a Jenkins Declarative Pipeline that validates and provisions AWS infrastructure using Terraform.

## Workflow

```mermaid
flowchart TD
    A[Source repository] --> B[Jenkins]
    B --> C[Terraform init]
    C --> D[Terraform validate]
    D --> E[Terraform plan]
    E --> F[Terraform apply]
    F --> G[AWS infrastructure]
```

## Pipeline stages

<details>
<summary>Expand stage details</summary>

| Stage | Purpose |
|---|---|
| Terraform Init | Initialise the working directory and providers |
| Terraform Validate | Check Terraform configuration syntax and consistency |
| Terraform Plan | Preview infrastructure changes |
| Terraform Apply | Apply the planned configuration |

</details>

## Technology stack

- **Jenkins** — CI/CD orchestration
- **Terraform** — infrastructure provisioning
- **AWS** — cloud platform
- **Git** — source control

## Repository structure

```text
.
├── Jenkinsfile
├── backend.tf
├── main.tf
├── output.tf
├── provider.tf
├── terraform.tfvars
└── variable.tf
```

## Run Terraform manually

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

Configure AWS credentials securely before running the pipeline. Never commit access keys, private SSH keys, or sensitive variable values. Review the plan before applying changes.

## Cleanup

For lab environments, remove provisioned resources when finished:

```bash
terraform destroy
```

---
Maintained by **Rahul Bonkur**.
