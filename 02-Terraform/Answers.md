# Terraform — Answers

### Beginner

**1. What is a Terraform state file? Explain how you manage state securely. Explain state purpose and where your organization stores it.**

State is Terraform's mapping between configuration addresses and real resource IDs, with attributes and dependency metadata used to calculate changes. It can contain plaintext secrets even when outputs are sensitive. In a typical AWS team use a dedicated S3 bucket with versioning, encryption, public access blocked, least-privilege IAM and native locking (`use_lockfile = true`). Separate state keys by environment and restrict CI roles. Never commit state or edit JSON manually. Use `terraform state list` and `terraform state show ADDRESS` for inspection; protect their output. Recover from versioned backups only after stopping concurrent writers and checking lineage and serial. Describe your actual organization's storage honestly in an interview.

**2. What is the difference between locals and variables?**

Input variables parameterize a module; callers supply values through tfvars, environment variables, CLI or module arguments. Locals are named expressions computed within a module and cannot be overridden by callers. Example: `variable "environment" { type = string }` and `locals { name = "app-${var.environment}" }`. Reference `var.environment` and `local.name`. Use variables for external configuration and locals for repeated derived names or tags. Neither automatically protects secrets.

**3. Compare Terraform list and string types.**

A string is a single text value such as `"us-east-1"`; `list(string)` is an ordered collection of homogeneous strings such as `["us-east-1a", "us-east-1b"]`. Access a list element with `var.zones[0]`, count with `length(var.zones)` and combine using `join(",", var.zones)`. A string is not automatically a list. Use explicit types and validate nonempty lists before indexing. For unordered unique values use `set(string)` instead.

**4. Compare Terraform providers and provisioners.**

Providers are plugins that implement resource and data-source operations against APIs, such as AWS EC2 creation. Provisioners execute commands or copy files during resource lifecycle, e.g. local-exec or remote-exec. Providers participate in planning and state management; provisioner side effects are not fully modeled. Prefer provider resources, cloud-init, image baking or Ansible over provisioners. A failed creation-time provisioner can leave a resource marked for replacement; inspect the actual infrastructure before retrying.

**5. What happens when you execute `terraform init`?**

`terraform init` initializes the working directory, configures the backend, downloads referenced modules and installs providers selected by constraints and the dependency lock file. It does not normally create managed resources. Run it after cloning or changing backend/provider/module configuration. `terraform init -upgrade` permits newer compatible dependencies; `-migrate-state` migrates state and `-reconfigure` discards cached backend configuration without migrating. Troubleshoot registry connectivity, credentials and version conflicts; commit the lock file, not `.terraform/`.

**6. What is the difference between CloudFormation and Terraform? Compare Terraform, CloudFormation and Azure ARM templates.**

Terraform uses HCL and provider plugins across AWS, Azure, GCP and other APIs; it maintains state in a chosen backend. CloudFormation uses AWS-native YAML/JSON templates and AWS-managed stacks; Azure ARM templates use Azure Resource Manager deployments, with Bicep as a higher-level authoring language. Native tools integrate deeply with their respective cloud governance and deployment APIs. Terraform provides a consistent multi-provider workflow but requires state management and provider compatibility. Choose based on organizational standards, cloud scope and operational ownership; none makes resources automatically portable.

**7. What does terraform fmt do? Compare terraform validate and terraform fmt.**

`terraform fmt` normalizes HCL formatting; `terraform fmt -check -recursive` is useful in CI and returns nonzero for unformatted files. `terraform validate` checks configuration syntax and internal consistency, including argument types and references, after initialization. For offline backend-independent validation use `terraform init -backend=false` followed by `terraform validate`. Neither guarantees API permissions, quotas or successful deployment; use a real plan and review provider errors.

**8. Compare terraform destroy and refresh, including refresh-only mode. Compare terraform plan and refresh-only operations.**

`terraform destroy` plans and applies deletion of managed resources. `terraform plan -refresh-only` previews updates to state and outputs reflecting remote changes without proposing infrastructure modifications; `terraform apply -refresh-only` records them. The legacy `terraform refresh` is effectively an auto-approved refresh-only apply and is discouraged because incorrect credentials can cause state loss. A normal plan refreshes remote objects and compares them with desired configuration, potentially proposing changes to undo drift. Review refresh-only plans before applying.

**9. Compare terraform plan and terraform apply.**

`terraform plan` computes proposed changes without applying them; it normally reads remote resources to refresh its view. `terraform apply` executes a plan and updates state, either generating a fresh plan or using a saved one. In CI use `terraform plan -out=tfplan`, review the plan, then `terraform apply tfplan` with the same configuration and compatible runtime. Protect saved plans because they can contain sensitive values. A stale plan may be rejected if state changes; replan rather than bypassing checks.

**10. What is terraform apply -auto-approve and when should it be avoided?**

`terraform apply -auto-approve` skips interactive confirmation for an automatically generated plan. It is suitable only in controlled automation with independent review and policy gates; avoid it for ad hoc production changes, destructive plans and unfamiliar workspaces. Prefer saving an approved plan and applying that exact file (`terraform apply tfplan`), which does not require interactive confirmation. Verify account, region, backend and environment before execution.

**11. What do the plus and minus symbols in a Terraform plan mean?**

In a textual plan `+` means create, `-` means destroy, `~` means update in place, and `-/+` means destroy then create replacement; `+/-` means create before destroy. Read the resource address, changed attributes and final summary. A replacement can cause downtime or data loss; inspect why the attribute forces replacement and consider lifecycle settings only when supported. `(known after apply)` indicates a value unavailable during planning, not necessarily an error.

**12. What is a Terraform provider?**

A provider is a versioned plugin implementing resource schemas and CRUD/read operations for an API. Declare its source and compatible version in `required_providers`, configure region or endpoint in a provider block, and authenticate through supported mechanisms such as AWS IAM roles. Aliases enable multiple configurations. `terraform providers` shows dependencies and `terraform init` installs plugins. Keep credentials out of HCL and pin tested versions using constraints and the lock file.

**13. Explain Terraform fundamentals. (EY source specifies only the topic.)**

Terraform is declarative infrastructure as code: write desired resources, initialize providers/backend, validate, plan and apply. Core builds a dependency graph from references, compares configuration with state and remote objects, then invokes provider APIs in dependency order. Modules package reusable configuration; variables and outputs form interfaces. State records resource identity and attributes. A practical workflow is `terraform init`, `terraform fmt -check`, `terraform validate`, `terraform plan -out=tfplan`, review, `terraform apply tfplan`. Use remote state, locking, code review and least privilege.

**14. Write a sample Terraform configuration showing its overall skeleton.**

Example skeleton (requires AWS credentials and an existing approved AMI ID):

```hcl
terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
provider "aws" {
  region = var.region
}
variable "region" {
  type = string
  default = "ap-south-1"
}
variable "ami_id" {
  type = string
}
resource "aws_instance" "app" {
  ami = var.ami_id
  instance_type = "t3.micro"
  tags = { Name = "demo" }
}
output "instance_id" {
  value = aws_instance.app.id
}
```

This assumes a default VPC/subnet; production should specify subnet and security groups explicitly. Run init, validate and plan with `-var='ami_id=ami-...'` before applying. EC2 incurs charges.

**15. What is Terraform, how does it work, and which resources have you provisioned with it?**

Terraform provisions infrastructure from declarative configuration using provider APIs, a dependency graph and state. A representative AWS project provisions VPC, public/private subnets, route tables, NAT, security groups, IAM roles, EKS, ECR and S3 using reusable modules. Outputs connect components, e.g. subnet IDs passed to EKS. CI validates and reviews a saved plan before applying. In an interview distinguish resources you personally provisioned from lab exercises; do not claim production experience you do not have.

> Coverage: 15 of 108 question groups. Remaining questions are pending.
