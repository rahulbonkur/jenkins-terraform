<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&height=220&color=0:090d1a,50:172554,100:00d9ff&text=CI%2FCD%20INFRASTRUCTURE%20PIPELINE&fontColor=ffffff&fontSize=34&fontAlignY=40&desc=JENKINS%20%E2%80%A2%20TERRAFORM%20%E2%80%A2%20AWS&descAlignY=60&animation=fadeIn&stroke=00d9ff&strokeWidth=1" width="100%" alt="CI/CD INFRASTRUCTURE PIPELINE"/>

[![GitHub](https://img.shields.io/badge/GITHUB-rahulbonkur-0b1020?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rahulbonkur) [![Explore](https://img.shields.io/badge/EXPLORE-SOURCE%20CODE-111827?style=for-the-badge&logo=github&logoColor=00d9ff)](https://github.com/rahulbonkur/jenkins-terraform)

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
