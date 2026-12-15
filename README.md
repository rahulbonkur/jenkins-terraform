<div align="center">

<img src="./assets/project-cover.svg" width="100%" alt="PIPELINE / ORCHESTRATION — DELIVERY ENGINEERING"/>

[ PROJECT OVERVIEW ](./) &nbsp; · &nbsp; [ SOURCE CODE ](https://github.com/rahulbonkur/jenkins-terraform) &nbsp; · &nbsp; [ AUTHOR ](https://github.com/rahulbonkur)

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


---

<div align="center">

<img src="./assets/project-footer.svg" width="100%" alt="DELIVERY ENGINEERING footer"/>

</div>
