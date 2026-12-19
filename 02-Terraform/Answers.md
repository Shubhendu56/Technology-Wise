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


### Intermediate

**1. How do you detect Terraform drift? Explain automated drift checks and preventive controls against console changes. Explain the plan output after a colleague changes an instance in the console.**

Drift is a difference between actual infrastructure and the last recorded state or intended configuration. Run `terraform plan -detailed-exitcode` on a schedule: 0 means no changes, 2 means changes, 1 means error. Normal planning refreshes managed objects and proposes reconciliation with HCL. `terraform plan -refresh-only` isolates changes to recorded state; applying that plan accepts observed attributes into state, not configuration. If a colleague resizes an instance, a normal plan may propose restoring the configured type (possibly stopping the instance); inspect the exact provider plan. If the change is approved, update HCL and review again. Use read-only drift detection credentials where feasible, alert on exit 2, audit CloudTrail, restrict console writes with IAM/SCPs and retain a controlled break-glass process. Never automatically apply an unreviewed drift plan.

**2. How do you configure a remote backend?**

Create the backend infrastructure separately before initializing the workload. For S3, use a dedicated versioned encrypted bucket and a unique key per environment. Example (Terraform 1.10+):

```hcl
terraform {
  backend "s3" {
    bucket       = "example-tf-state-unique"
    key          = "prod/network.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Run `terraform init` for a new configuration or `terraform init -migrate-state` for existing state. Backend blocks cannot reference ordinary input variables; use partial backend configuration with `-backend-config` for nonsecret settings. Authenticate through short-lived AWS credentials, not hardcoded keys. Verify `terraform state list`, the remote object and access controls before applying.

**3. How does Terraform state locking work? Discuss concurrent engineers and drift prevention.**

Locking serializes state-writing operations for a particular state, preventing two applies from overwriting each other's changes. S3 native locking uses a conditional lock object at the state key plus `.tflock`; Azure Blob uses leases. A competing engineer can use `terraform plan -lock-timeout=5m` to wait. Use CI concurrency groups keyed by backend and environment, and review a fresh plan after another apply. Locking does not prevent console/API changes or coordinate separate state files managing the same object. Avoid `-lock=false`; assign each resource exactly one state owner.

**4. How do you import manually created EC2 instances? Include manually created AWS or GCP resources and the import command.**

First identify the real resource ID, account/project, region and correct provider alias. Write matching resource configuration, then import into its intended address:

```sh
terraform import aws_instance.app i-0123456789abcdef0
terraform state show aws_instance.app
terraform plan
```

Alternatively use an `import` block with `to = aws_instance.app` and `id = "i-0123456789abcdef0"`, then review and apply. For GCP a compute instance ID can be `projects/my-project/zones/us-central1-a/instances/app` with address `google_compute_instance.app`. Import does not automatically import related resources such as security groups or disks. Match existing settings and resolve replacement proposals before applying; never bind the same object to two addresses.

**5. How do you safely force-unlock a stale Terraform state lock?**

Inspect the lock error for lock ID, operation, owner and timestamp. Check CI jobs and contact the owner to ensure no active operation exists. Once confirmed stale, initialize the correct backend/workspace and run `terraform force-unlock LOCK_ID`; use the interactive confirmation. Then run a fresh plan and check state consistency. Do not delete the S3 lock object manually or force-unlock a running apply: concurrent writes can corrupt state or lose resource mappings. Investigate why the process died and fix CI cancellation handling.

**6. Compare Terraform import and data sources.**

Import binds an existing object to a managed resource address, so subsequent plans may modify or destroy it. A data source reads an existing object without taking ownership of its lifecycle. For example `terraform import aws_vpc.main vpc-123` adopts a VPC defined in HCL, whereas `data "aws_vpc" "shared" { id = var.vpc_id }` looks up a VPC managed by another team. Use data sources for shared dependencies and import only when your state should own the object. Review the first post-import plan for unexpected changes.

**7. How do you migrate local Terraform state to an S3 backend, including locking? Include recovery if the migrated state is lost.**

Freeze writes, back up local state securely (`terraform state pull > backup.tfstate`), create the versioned encrypted S3 bucket and configure the backend with `use_lockfile = true`. Run `terraform init -migrate-state`, confirm the copy, then compare `terraform state list` and state lineage/serial with the backup and run a plan. Do not commit backups; they contain secrets. If state is lost, freeze CI, check bucket/key/workspace and S3 object versions, recover the latest valid version under controlled access, and review a refresh-only and normal plan. If no valid backup exists, reconstruct via imports. Do not blindly apply an empty state or force-push an older snapshot.

**8. How do you reconcile existing Azure resources with Terraform using state removal, import and plan?**

Inventory Azure resources and their full ARM IDs using `az resource show --ids "$ID"`. Configure the correct subscription, provider and resource blocks. Back up state and stop concurrent runs. If a wrong address is bound, prefer `terraform state mv` for the same object; if ownership must be removed, use `terraform state rm 'azurerm_virtual_network.old'` (does not delete Azure infrastructure). Import the intended object using `terraform import azurerm_virtual_network.main '/subscriptions/.../resourceGroups/.../providers/Microsoft.Network/virtualNetworks/main'`. Match HCL to actual attributes, run `terraform plan` and resolve any unintended create/delete/replace actions before applying. Remove obsolete configuration as appropriate so Terraform does not recreate it.

**9. How do you use terraform state mv to refactor resource addresses without recreating infrastructure?**

Rename the HCL address and migrate its state mapping together. For example `terraform state mv 'aws_instance.web' 'module.compute.aws_instance.web'` preserves the physical ID if the destination configuration is compatible. Prefer a declarative `moved` block (`from = aws_instance.web`, `to = module.compute.aws_instance.web`, on separate lines) for shared code because teammates can apply the migration consistently. Back up state, coordinate exclusive access, and inspect the plan: a pure address refactor should not destroy or recreate resources. Moving between independent states requires additional coordination and ownership verification.

**10. Explain Terraform core, providers and backend architecture.**

Terraform Core parses HCL, evaluates expressions, builds the dependency graph, compares desired configuration with refreshed state and orchestrates plan/apply. Providers are separately versioned plugins implementing resource schemas, read/create/update/delete operations and data sources via cloud APIs. The backend stores state and may provide locking or remote execution; it is initialized before provider operations. `terraform init` configures the backend and installs providers/modules; `terraform providers` shows provider requirements. Diagnose configuration errors in Core, API errors in the provider/cloud, and state access errors in the backend separately.

**11. How do you enable native S3 backend state locking using use_lockfile?**

With Terraform 1.10 or newer, set `use_lockfile = true` in the S3 backend and initialize again. Grant the execution role `s3:GetObject` and `s3:PutObject` on the state object and `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject` on its `.tflock` object, plus appropriate bucket listing and KMS permissions if needed. Example key `prod/network.tfstate` uses lock `prod/network.tfstate.tflock`. Enable versioning for recovery. DynamoDB locking is deprecated; during migration ensure all clients coordinate using compatible locking settings before removing the old mechanism. Test contention in a nonproduction environment.

> Coverage: 26 of 108 question groups. Remaining questions are pending.
