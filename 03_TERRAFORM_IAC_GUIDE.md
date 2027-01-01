# Terraform and Infrastructure as Code — Interview and Lab Guide

## 1. Fundamentals

### Q1. What is Infrastructure as Code (IaC)?
IaC means defining and managing infrastructure through machine-readable configuration rather than manually configuring each resource. It improves repeatability, reviewability and automation.

### Q2. What is Terraform?
Terraform is an IaC tool that uses declarative configuration to manage infrastructure through providers.

### Q3. Declarative vs imperative?
Declarative configuration describes the desired end state. Imperative instructions describe the exact sequence of actions to perform.

### Q4. What is a provider?
A plugin that allows Terraform to interact with a platform or service, such as AWS or Azure.

### Q5. What is a resource?
A managed infrastructure object, such as an EC2 instance, VPC or security group.

### Q6. What is a data source?
A way to read information about an existing object without managing its lifecycle as a resource.

## 2. Terraform workflow

```bash
terraform version
terraform fmt -recursive
terraform init
terraform validate
terraform plan
terraform apply
terraform destroy
```

- `init`: downloads providers/modules and initialises the working directory.
- `fmt`: formats configuration.
- `validate`: checks configuration syntax and internal consistency.
- `plan`: previews proposed changes.
- `apply`: executes approved changes.
- `destroy`: plans and removes managed resources.

Always review the plan before applying, especially in shared or production environments.

## 3. Core language example

```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

variable "aws_region" {
  type        = string
  description = "AWS region for this lab"
  default     = "ap-south-1"
}

variable "environment" {
  type    = string
  default = "dev"
}

output "region" {
  value = var.aws_region
}
```

Provider versions should be selected to match the installed Terraform/provider compatibility and project policy. Commit `.terraform.lock.hcl` for reproducible provider selections.

## 4. State

### Q7. What is Terraform state?
State maps Terraform configuration to real infrastructure objects and records attributes Terraform needs to plan future changes.

### Q8. Why is state important?
Terraform uses it to understand which resources it manages and compare desired configuration with known infrastructure.

### Q9. Why should state be protected?
State may contain sensitive values and infrastructure details. Restrict access, encrypt storage and avoid committing state to Git.

### Q10. What is remote state?
State stored in a shared remote backend instead of a local file, enabling team workflows and centralised protection.

### Q11. What is state locking?
A mechanism that prevents concurrent operations from modifying the same state at the same time. Backend support and configuration determine locking behaviour.

### Q12. What is drift?
A difference between the real infrastructure and the configuration/state Terraform expects, often caused by manual changes or external automation.

## 5. Variables, locals, outputs and modules

- **Variables:** Inputs to a configuration.
- **Locals:** Named expressions reused inside a module.
- **Outputs:** Values exposed after operations or to parent modules.
- **Modules:** Reusable collections of Terraform configuration.

Example module layout:

```text
project/
├── main.tf
├── variables.tf
├── outputs.tf
└── modules/
    └── network/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

A good module has clear inputs, outputs, sensible defaults and limited responsibility.

## 6. Lifecycle and dependencies

### Q13. How does Terraform know resource order?
It builds a dependency graph from references and explicit `depends_on` declarations.

### Q14. What does `create_before_destroy` do?
It asks Terraform to create a replacement before destroying the old object when supported and feasible. It can reduce downtime but may require temporary duplicate capacity or unique naming.

### Q15. What is `terraform import`?
It associates an existing infrastructure object with a Terraform resource address in state. Configuration still needs to be written and checked.

### Q16. What is a taint/replacement operation?
Modern workflows generally use `terraform apply -replace=RESOURCE_ADDRESS` to request replacement. Avoid outdated `terraform taint` advice unless working with a specific legacy version.

## 7. Sensitive information

- Do not hardcode cloud credentials.
- Use environment variables, profiles, workload identity or secret-management services.
- Mark outputs/variables `sensitive` when appropriate, but remember this does not remove secrets from state.
- Restrict state access and encrypt backend storage.
- Do not commit `.tfstate`, `.tfstate.backup` or secret variable files.

## 8. Hands-on lab — safe progression

### Lab A: local-only learning
Create a simple Terraform configuration using a local provider or a harmless resource to learn variables, outputs, formatting and planning without provisioning cloud infrastructure.

### Lab B: AWS plan-only exercise
In an authorised sandbox, write configuration for a small VPC or security group. Run `fmt`, `init`, `validate` and `plan`. Review the plan before any apply.

### Lab C: state inspection
After an approved resource is created, inspect state using:

```bash
terraform state list
terraform state show RESOURCE_ADDRESS
```

Do not expose state contents publicly.

### Lab D: change and destroy
Change a harmless tag, inspect the plan, apply only if authorised, then destroy the lab resources and verify the cloud console.

## 9. Common troubleshooting questions

**Q17. `terraform init` fails. What do you check?**  
Network access, provider source/version, registry availability, proxy configuration, backend configuration and lock-file compatibility.

**Q18. `terraform plan` wants to replace a resource. What do you do?**  
Inspect the plan and the attribute forcing replacement. Check provider documentation and whether the change is expected. Do not apply automatically.

**Q19. State lock error appears. What do you do?**  
Check whether another operation is running and confirm the lock is genuinely stale. Never force-unlock another active operation.

**Q20. Someone manually changed a resource. What next?**  
Run a plan/refresh-aware workflow, understand the drift, and decide whether configuration should adopt the change or restore the declared desired state.

## 10. Quick revision

```bash
terraform fmt -recursive
terraform init
terraform validate
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
terraform state list
terraform output
```

A saved plan may contain sensitive information. Protect it and remove it when no longer needed.
