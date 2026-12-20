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

**12. Explain Terraform modules and their folder structure. Describe VPC and EKS Terraform file structure. Explain how to create and reference a module.**

A module is a directory of Terraform configuration with inputs, resources and outputs. The root module calls child modules; Terraform loads all .tf files in a directory together, not in filename order. A practical layout is:

```text
modules/vpc/{main.tf,variables.tf,outputs.tf,versions.tf}
modules/eks/{main.tf,variables.tf,outputs.tf,versions.tf}
environments/prod/{main.tf,providers.tf,backend.tf,variables.tf,terraform.tfvars}
```

The VPC module exports private subnet IDs and the EKS module accepts them. In the root:

```hcl
module "vpc" {
  source = "../../modules/vpc"
  cidr   = "10.0.0.0/16"
}
module "eks" {
  source     = "../../modules/eks"
  subnet_ids = module.vpc.private_subnet_ids
}
```

Declare matching input variables and outputs in each child. The output reference creates an implicit dependency. Run terraform init after adding a module, then validate and plan. Keep backend configuration in the root, provider requirements in children, and credentials outside code. Pin remote module versions and separate production state from development.

**13. Compare count and for_each with examples.**

count creates indexed instances; for_each creates instances keyed by a map or set of strings. For identical instances use count = 3 and addresses such as aws_instance.web[0]. For stable named instances use:

```hcl
resource "aws_instance" "web" {
  for_each      = { api = "t3.small", worker = "t3.medium" }
  ami           = var.ami
  instance_type = each.value
  tags          = { Name = each.key }
}
```

Removing api affects only aws_instance.web["api"]; removing a middle list element used with count can shift later indices and cause updates or replacement. Keys must be known at plan time and cannot be sensitive. To migrate existing instances, use explicit moved blocks mapping each old index to its corresponding new key, then review the plan.

**14. How do you use locals and cidrsubnet to divide a /16 network into /21 subnets?**

A /16 contains 65,536 IPv4 addresses; adding five prefix bits creates 32 /21 networks of 2,048 addresses each. cidrsubnet takes the parent prefix, number of additional bits and subnet index.

```hcl
locals {
  vpc_cidr = "10.0.0.0/16"
  subnets  = [for i in range(32) : cidrsubnet(local.vpc_cidr, 5, i)]
}
output "subnets" {
  value = local.subnets
}
```

The first three are 10.0.0.0/21, 10.0.8.0/21 and 10.0.16.0/21; the last is 10.0.248.0/21. AWS reserves five addresses per subnet, leaving 2,043 usable. Assign stable indices to availability zones and tiers to avoid renumbering existing subnets. Verify expressions using terraform console.

**15. Write a reusable Terraform module to provision an EKS cluster.**

A reusable EKS module should accept network and IAM inputs, expose cluster details and avoid embedding credentials. Example child main.tf (declare name, subnet_ids, cluster_role_arn and node_role_arn as typed inputs):

```hcl
resource "aws_eks_cluster" "this" {
  name     = var.name
  role_arn = var.cluster_role_arn
  vpc_config {
    subnet_ids              = var.subnet_ids
    endpoint_private_access = true
    endpoint_public_access  = false
  }
}
resource "aws_eks_node_group" "this" {
  cluster_name    = aws_eks_cluster.this.name
  node_group_name = "general"
  node_role_arn   = var.node_role_arn
  subnet_ids      = var.subnet_ids
  instance_types  = ["m6i.large"]
  scaling_config {
    desired_size = 2
    min_size     = 2
    max_size     = 4
  }
}
output "cluster_name" {
  value = aws_eks_cluster.this.name
}
```

The caller supplies subnets spanning at least two supported AZs and preconfigured cluster/node IAM roles with required policies attached before creation. Private nodes need NAT or appropriate VPC endpoints for AWS APIs and image pulls. Configure EKS access entries for administrators, add-ons, logging and workload identity separately. Run init, validate and plan; after apply use aws eks update-kubeconfig --name NAME --region REGION from a network that can reach the private endpoint, then kubectl get nodes. Check IAM, subnet IP capacity and network connectivity if nodes fail to join. This is a minimal module, not a complete production baseline.

**16. How do you provision multiple EC2 instances with different AMIs, types, tags and volumes using a map and for_each?**

Use a map keyed by stable logical instance names and a typed object for each instance's settings.

```hcl
variable "instances" {
  type = map(object({
    ami           = string
    instance_type = string
    tags          = map(string)
    volume_gib    = number
  }))
}
resource "aws_instance" "this" {
  for_each      = var.instances
  ami           = each.value.ami
  instance_type = each.value.instance_type
  tags          = merge(each.value.tags, { Name = each.key })
  root_block_device {
    volume_size = each.value.volume_gib
    volume_type = "gp3"
    encrypted   = true
  }
}
```

Supply the map in terraform.tfvars, for example api = { ami = "ami-REPLACE", instance_type = "t3.small", tags = { Env = "dev" }, volume_gib = 30 } inside instances. Replace the placeholder with a valid regional AMI. Add explicit subnet and security group inputs for nondefault networks. Root volumes cannot be shrunk in place; AMI changes typically replace instances. For independent data volumes use aws_ebs_volume and aws_volume_attachment with matching AZs. Inspect terraform plan for each keyed address before applying.

**17. Compare Terraform list and tuple types.**

A list is an ordered collection whose elements share one type, such as list(string). A tuple has a fixed length and a type for each position, such as tuple([string, number, bool]). The literal ["web", 2, true] is a tuple before contextual conversion. Terraform can convert compatible tuples to lists, potentially coercing values to a common type. Use lists for variable-length homogeneous collections (subnet IDs) and tuples for fixed positional contracts; prefer objects when named fields improve readability. Use terraform console and type(...) to inspect inferred types.

**18. How does the external data source execute an external program and return data to Terraform?**

The external provider runs a local executable during data-source evaluation, sends a JSON object of string values on stdin and expects a JSON object of string values on stdout. Example:

```hcl
data "external" "lookup" {
  program = ["python3", "${path.module}/lookup.py"]
  query   = { environment = "dev" }
}
output "label" {
  value = data.external.lookup.result.label
}
```

```python
import json, sys
query = json.load(sys.stdin)
print(json.dumps({"label": query["environment"] + "-app"}))
```

Declare hashicorp/external in required_providers. The executable must exist on the Terraform runner, return zero on success and write diagnostics to stderr, not stdout. Keep it deterministic and read-only because plans can rerun it; avoid passing secrets because results may enter state. Prefer native provider data sources where possible.

**19. How do you verify that a particular AMI exists in an AWS account using Terraform?**

Use an aws_ami data source scoped to the intended AWS provider region and trusted owner:

```hcl
data "aws_ami" "selected" {
  owners = [var.ami_owner_account_id]
  filter {
    name   = "image-id"
    values = [var.ami_id]
  }
  filter {
    name   = "state"
    values = ["available"]
  }
}
output "verified_ami" {
  value = data.aws_ami.selected.id
}
```

A plan fails if no accessible matching image exists. For an image owned by the current account use owners = ["self"]. Cross-account images must be shared with the execution account; encrypted snapshots may need KMS grants. Confirm with aws ec2 describe-images --image-ids AMI_ID --region REGION and aws sts get-caller-identity. Verify architecture compatibility with the selected instance type before deployment.


**20. How do you use dynamic blocks in an Azure resource configuration?**

Dynamic blocks generate repeated nested blocks, not top-level resources or lifecycle meta-arguments. For example, generate Azure NSG inbound rules from a typed map:

```hcl
variable "rules" {
  type = map(object({
    priority = number
    port     = string
    source   = string
  }))
}
resource "azurerm_network_security_group" "app" {
  name                = "app-nsg"
  location            = var.location
  resource_group_name = var.resource_group_name
  dynamic "security_rule" {
    for_each = var.rules
    content {
      name                       = security_rule.key
      priority                   = security_rule.value.priority
      direction                  = "Inbound"
      access                     = "Allow"
      protocol                   = "Tcp"
      source_port_range          = "*"
      destination_port_range     = security_rule.value.port
      source_address_prefix      = security_rule.value.source
      destination_address_prefix = "*"
    }
  }
}
```

Supply rules such as https = { priority = 100, port = "443", source = "10.0.0.0/8" }. Associate the NSG with the intended subnet or NIC separately. Do not mix inline rules with standalone azurerm_network_security_rule resources for the same NSG. Check unique priorities, valid CIDRs and the plan before applying.

**21. How do you pass a subnet ID output from a VNet module to a VM module?**

Expose the subnet resource ID from the network child module and consume it through a root module reference. In modules/vnet/outputs.tf:

```hcl
output "app_subnet_id" {
  value = azurerm_subnet.app.id
}
```

In the root module:

```hcl
module "network" {
  source = "./modules/vnet"
}
module "vm" {
  source    = "./modules/vm"
  subnet_id = module.network.app_subnet_id
}
```

In modules/vm, declare variable "subnet_id" { type = string } and set subnet_id = var.subnet_id inside the NIC's ip_configuration block. Attach that NIC ID to the VM's network_interface_ids. Other required inputs such as location, resource group and credentials must be supplied. The reference establishes an implicit dependency, so no explicit depends_on is needed. For separate states, publish the ID through a controlled interface or query the subnet data source; avoid granting broad state access just to retrieve one ID.

**22. How do you define and use a map of objects?**

A map of objects models named instances with a consistent schema and stable keys. Example:

```hcl
variable "servers" {
  type = map(object({
    ami           = string
    instance_type = string
    disk_gb       = optional(number, 20)
  }))
}
resource "aws_instance" "server" {
  for_each      = var.servers
  ami           = each.value.ami
  instance_type = each.value.instance_type
  root_block_device {
    volume_size = each.value.disk_gb
    encrypted   = true
  }
  tags = { Name = each.key }
}
```

In tfvars set servers = { web = { ami = "ami-REPLACE", instance_type = "t3.micro" } } using a real regional AMI. Adding another key creates a new instance without shifting existing addresses. Renaming a key changes its address; use a moved block if the same infrastructure should be retained. Validate input constraints and avoid unknown or sensitive for_each keys.

**23. How do you upgrade a versioned Terraform module safely?**

Pin registry module versions or immutable Git refs. Read release notes and migration guides, check provider and Terraform compatibility, and test in a nonproduction environment. Change the module version in a reviewed branch, run terraform init -upgrade (which can also update providers within their constraints), inspect .terraform.lock.hcl changes, then run terraform validate and terraform plan -out=upgrade.tfplan. Review replacements, changed defaults, outputs and permissions. Use documented moved blocks or state migrations for address changes, with state backups and exclusive execution. Apply the reviewed plan, run smoke tests and promote the same version to production. Reverting a module version does not automatically undo irreversible infrastructure changes; plan the recovery separately. The provider lock file does not lock remote module versions, so explicit module pins matter.

**24. How do you provision EC2 instances in multiple regions? Write a multi-region EC2 Terraform configuration.**

Configure one provider per region and bind each resource or module explicitly:

```hcl
provider "aws" {
  region = "ap-south-1"
}
provider "aws" {
  alias  = "west"
  region = "us-west-2"
}
resource "aws_instance" "india" {
  ami           = var.india_ami
  instance_type = "t3.micro"
  subnet_id     = var.india_subnet
}
resource "aws_instance" "west" {
  provider      = aws.west
  ami           = var.west_ami
  instance_type = "t3.micro"
  subnet_id     = var.west_subnet
}
```

AMI and subnet IDs must belong to their respective regions. For a child module use providers = { aws = aws.west } to map its default provider. Provider aliases are static references, not dynamically selected strings in for_each. For many regions consider separate root configurations and state files to limit blast radius. Verify account and region with AWS CLI and inspect the plan before applying.

**25. Write Terraform code to create a VPC, subnet, EC2 and S3 bucket. Variant: create a VPC and attach a public or private subnet.**

The following AWS provider example creates a public subnet and a private S3 bucket. Supply a valid regional AMI and globally unique bucket name. No inbound access is granted by the instance security group.

```hcl
provider "aws" {
  region = "ap-south-1"
}
variable "ami" {
  type = string
}
variable "bucket_name" {
  type = string
}
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  enable_dns_support = true
  enable_dns_hostnames = true
}
resource "aws_subnet" "public" {
  vpc_id = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
  map_public_ip_on_launch = true
}
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
}
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }
}
resource "aws_route_table_association" "public" {
  subnet_id = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}
resource "aws_security_group" "instance" {
  vpc_id = aws_vpc.main.id
}
resource "aws_instance" "app" {
  ami = var.ami
  instance_type = "t3.micro"
  subnet_id = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.instance.id]
  metadata_options {
    http_tokens = "required"
  }
  root_block_device {
    encrypted = true
  }
}
resource "aws_s3_bucket" "app" {
  bucket = var.bucket_name
}
resource "aws_s3_bucket_public_access_block" "app" {
  bucket = aws_s3_bucket.app.id
  block_public_acls = true
  block_public_policy = true
  ignore_public_acls = true
  restrict_public_buckets = true
}
```

For a private subnet, create another aws_subnet with CIDR 10.0.2.0/24 and map_public_ip_on_launch = false, associate a separate route table without a direct internet gateway route, and place the instance there. Add a NAT gateway only if outbound internet access is needed; an S3 gateway endpoint can provide private S3 connectivity. Grant bucket access through a narrowly scoped EC2 IAM role if required. The example security group intentionally has no egress; add specific outbound rules for the workload. Run terraform init, fmt, validate, plan and apply after reviewing costs. Diagnose invalid AMIs by checking region and architecture, and bucket conflicts by choosing another globally unique name.

**26. Provision an Azure VNet, tiered subnets, NICs, VMs, Bastion and load balancer using Terraform. Include VM authentication, public IPs where required, and correct NIC-to-subnet associations.**

Use an AzureRM 4.x provider with subscription ID supplied through ARM_SUBSCRIPTION_ID and authenticated Azure CLI or workload identity. This example uses private Linux VMs, public Standard Bastion and public Standard load balancer. Supply an SSH public key through var.ssh_public_key.

```hcl
provider "azurerm" {
  features {}
}
variable "ssh_public_key" {
  type = string
}
resource "azurerm_resource_group" "main" {
  name = "rg-demo"
  location = "Central India"
}
resource "azurerm_virtual_network" "main" {
  name = "vnet-demo"
  location = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  address_space = ["10.10.0.0/16"]
}
resource "azurerm_subnet" "tier" {
  for_each = { web = "10.10.1.0/24", app = "10.10.2.0/24", db = "10.10.3.0/24", AzureBastionSubnet = "10.10.4.0/26" }
  name = each.key
  resource_group_name = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes = [each.value]
}
resource "azurerm_network_interface" "vm" {
  for_each = toset(["web", "app", "db"])
  name = "nic-${each.key}"
  location = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  ip_configuration {
    name = "primary"
    subnet_id = azurerm_subnet.tier[each.key].id
    private_ip_address_allocation = "Dynamic"
  }
}
resource "azurerm_linux_virtual_machine" "vm" {
  for_each = azurerm_network_interface.vm
  name = "vm-${each.key}"
  resource_group_name = azurerm_resource_group.main.name
  location = azurerm_resource_group.main.location
  size = "Standard_B2s"
  admin_username = "azureuser"
  disable_password_authentication = true
  network_interface_ids = [each.value.id]
  admin_ssh_key {
    username = "azureuser"
    public_key = var.ssh_public_key
  }
  os_disk {
    caching = "ReadWrite"
    storage_account_type = "Standard_LRS"
  }
  source_image_reference {
    publisher = "Canonical"
    offer = "0001-com-ubuntu-server-jammy"
    sku = "22_04-lts-gen2"
    version = "latest"
  }
}
resource "azurerm_public_ip" "edge" {
  for_each = toset(["bastion", "lb"])
  name = "pip-${each.key}"
  location = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  allocation_method = "Static"
  sku = "Standard"
}
resource "azurerm_bastion_host" "main" {
  name = "bastion-demo"
  location = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  sku = "Standard"
  ip_configuration {
    name = "primary"
    subnet_id = azurerm_subnet.tier["AzureBastionSubnet"].id
    public_ip_address_id = azurerm_public_ip.edge["bastion"].id
  }
}
resource "azurerm_lb" "web" {
  name = "lb-web"
  location = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  sku = "Standard"
  frontend_ip_configuration {
    name = "public"
    public_ip_address_id = azurerm_public_ip.edge["lb"].id
  }
}
resource "azurerm_lb_backend_address_pool" "web" {
  name = "web"
  loadbalancer_id = azurerm_lb.web.id
}
resource "azurerm_network_interface_backend_address_pool_association" "web" {
  network_interface_id = azurerm_network_interface.vm["web"].id
  ip_configuration_name = "primary"
  backend_address_pool_id = azurerm_lb_backend_address_pool.web.id
}
resource "azurerm_lb_probe" "web" {
  name = "http"
  loadbalancer_id = azurerm_lb.web.id
  protocol = "Tcp"
  port = 80
}
resource "azurerm_lb_rule" "web" {
  name = "http"
  loadbalancer_id = azurerm_lb.web.id
  protocol = "Tcp"
  frontend_port = 80
  backend_port = 80
  frontend_ip_configuration_name = "public"
  backend_address_pool_ids = [azurerm_lb_backend_address_pool.web.id]
  probe_id = azurerm_lb_probe.web.id
}
```

This is the infrastructure skeleton, not a production-ready deployment: install a web service listening on port 80, add subnet NSGs allowing approved client traffic and AzureLoadBalancer probes to the web tier, allow SSH from Bastion's subnet only, and restrict app/database traffic to their upstream tiers. Configure explicit outbound connectivity (for example NAT Gateway) if package installation requires internet access. Add multiple web VMs for availability. Bastion requires its reserved subnet name and appropriate size; if a Bastion NSG is used, follow Azure's required rules. Verify NIC associations and probe health, check VM size quota and regional SKU availability, and review Bastion and public IP costs before applying.

**27. Write Terraform code for an EC2 instance with SSH access restricted to an approved CIDR.**

```hcl
variable "approved_cidr" {
  type = string
  validation {
    condition = can(cidrnetmask(var.approved_cidr)) && var.approved_cidr != "0.0.0.0/0"
    error_message = "Supply an approved IPv4 CIDR, not the entire internet."
  }
}
variable "vpc_id" {
  type = string
}
variable "subnet_id" {
  type = string
}
variable "ami" {
  type = string
}
variable "key_name" {
  type = string
}
resource "aws_security_group" "ssh" {
  name = "restricted-ssh"
  vpc_id = var.vpc_id
}
resource "aws_vpc_security_group_ingress_rule" "ssh" {
  security_group_id = aws_security_group.ssh.id
  cidr_ipv4 = var.approved_cidr
  ip_protocol = "tcp"
  from_port = 22
  to_port = 22
}
resource "aws_instance" "admin" {
  ami = var.ami
  instance_type = "t3.micro"
  subnet_id = var.subnet_id
  key_name = var.key_name
  vpc_security_group_ids = [aws_security_group.ssh.id]
  metadata_options {
    http_tokens = "required"
  }
}
```

Use the actual approved corporate/VPN egress CIDR, ideally a /32 for a single fixed IPv4 address. The validation is a basic guard, not an organizational allowlist; enforce the latter through policy-as-code. The key pair must already exist in the selected region. Connect over a reachable private network or a deliberately configured public subnet and public IP. Security groups are stateful, so SSH response traffic is allowed without a separate outbound rule. Check route tables, NACLs, instance status, correct username and private key permissions if SSH times out or authentication fails. Prefer Systems Manager Session Manager where feasible to eliminate inbound SSH.

**28. Explain local-exec, remote-exec and file provisioners and when to avoid them.**

Provisioners execute imperative actions during resource lifecycle operations. local-exec runs on the Terraform runner; remote-exec runs commands on a remote machine via SSH or WinRM; file copies a local file or inline content to a remote machine. They are not providers and Terraform cannot model their side effects reliably.

Example inside an existing aws_instance resource (assumes a reachable Linux host, an existing key pair and a trusted SSH host key):

```hcl
connection {
  type        = "ssh"
  host        = self.private_ip
  user        = "ubuntu"
  private_key = file(var.private_key_path)
  host_key    = var.trusted_host_key
}
provisioner "file" {
  source      = "setup.sh"
  destination = "/tmp/setup.sh"
}
provisioner "remote-exec" {
  inline = ["chmod 700 /tmp/setup.sh", "/tmp/setup.sh"]
}
provisioner "local-exec" {
  command = "echo Instance provisioned"
}
```

The runner must have network access to the private IP; the remote user must have permission to write and execute the script. A failed creation-time provisioner normally marks the resource tainted, potentially causing replacement on the next apply. Avoid on_failure = continue unless failure is genuinely acceptable. Provisioners do not automatically rerun when a script changes. Prefer cloud-init, baked AMIs, Ansible or managed configuration services. Never print secrets in local-exec or pass untrusted values into shell commands. For troubleshooting, check SSH routing, host key, username, script exit status and runner logs.

**29. Write Terraform configuration for EC2 with an attached EBS volume.**

Use a separate EBS volume when its lifecycle should be independent of the instance. The following assumes an existing AWS provider, subnet, AMI and security group.

```hcl
resource "aws_instance" "app" {
  ami                    = var.ami
  instance_type          = "t3.micro"
  subnet_id              = var.subnet_id
  vpc_security_group_ids = [var.security_group_id]
}
resource "aws_ebs_volume" "data" {
  availability_zone = aws_instance.app.availability_zone
  size              = 20
  type              = "gp3"
  encrypted         = true
  tags = { Name = "app-data" }
}
resource "aws_volume_attachment" "data" {
  device_name = "/dev/sdf"
  volume_id   = aws_ebs_volume.data.id
  instance_id = aws_instance.app.id
}
```

Declare the referenced variables as strings. The reference to the instance AZ ensures the volume is created in the same availability zone; EBS cannot attach across AZs. After applying, use lsblk -f to identify the actual device (Nitro instances expose NVMe names). On a confirmed new blank disk only, create a filesystem with sudo mkfs.ext4 /dev/DEVICE, then mount it at /data and configure /etc/fstab using its filesystem UUID. Never format an existing data volume. Back up using snapshots, unmount before detaching, and avoid managing the same non-root disk through both ebs_block_device and aws_volume_attachment. A separate volume is still destroyed if its Terraform resource is destroyed; consider prevent_destroy and backups for critical data.

**30. Compare EC2 user data and Terraform remote-exec provisioners.**

EC2 user data is passed to the instance at launch and typically executed by cloud-init on first boot. Terraform remote-exec connects from the runner to the instance after creation and runs commands over SSH or WinRM.

| Aspect | User data | remote-exec |
|---|---|---|
| Execution | Inside instance during boot | Terraform runner initiates connection |
| Connectivity | No inbound SSH needed | Requires reachable SSH/WinRM |
| Failure visibility | Inspect cloud-init logs | Provisioner failure can fail apply |
| Scaling | Works with launch templates and Auto Scaling | Not automatically applied to ASG-created instances |

```hcl
resource "aws_instance" "web" {
  ami           = var.ami
  instance_type = "t3.micro"
  subnet_id     = var.subnet_id
  user_data     = file("${path.module}/bootstrap.sh")
}
```

For Ubuntu, bootstrap.sh could contain a shebang, set -eu, apt-get update, apt-get install -y nginx and systemctl enable --now nginx. Package installation requires working outbound connectivity. Check sudo cloud-init status --long, /var/log/cloud-init-output.log and systemctl status nginx. Terraform apply success does not prove the bootstrap succeeded. Updating user data does not guarantee cloud-init reruns; use an immutable replacement strategy when required (user_data_replace_on_change = true). Prefer user data or baked images for repeatable initialization and avoid storing secrets in either mechanism.


**31. Write Terraform configuration to deploy an AWS Lambda function.**

Lambda requires a deployment package, execution role trusted by Lambda, and function configuration. This example uses a ZIP containing handler.py with a function named main. Configure the AWS provider and archive provider in the root module and authenticate using a deployment role.

```hcl
data "archive_file" "app" {
  type        = "zip"
  source_file = "${path.module}/handler.py"
  output_path = "${path.module}/function.zip"
}
resource "aws_iam_role" "lambda" {
  name = "demo-lambda-execution"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = { Service = "lambda.amazonaws.com" }
      Action = "sts:AssumeRole"
    }]
  })
}
resource "aws_iam_role_policy_attachment" "logs" {
  role       = aws_iam_role.lambda.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole"
}
resource "aws_lambda_function" "app" {
  function_name    = "demo-handler"
  role             = aws_iam_role.lambda.arn
  runtime          = "python3.12"
  handler          = "handler.main"
  filename         = data.archive_file.app.output_path
  source_code_hash = data.archive_file.app.output_base64sha256
  timeout          = 10
  depends_on       = [aws_iam_role_policy_attachment.logs]
}
```

```python
def main(event, context):
    return {"statusCode": 200, "body": "Hello from Lambda"}
```

Run terraform init, validate, plan and apply. Test with `aws lambda invoke --function-name demo-handler response.json` and inspect response.json and `aws logs tail /aws/lambda/demo-handler`. The hash triggers code updates when the package changes. For dependencies, build a ZIP containing the libraries for the selected runtime and architecture. For production, use versioned artifacts, scoped execution permissions, log retention, alarms and aliases for controlled rollout. AccessDenied can indicate missing iam:PassRole for the deploying identity; Runtime.ImportModuleError usually means the handler or package layout is wrong.

**32. How do you generate Terraform configuration for existing Azure resources?**

For existing Azure resources, use Terraform import blocks and configuration generation (Terraform 1.5 or later). Import associates an existing resource ID with a Terraform address; it does not create the resource. Start with an isolated state and configure the AzureRM provider, including features {} and the subscription ID if required by the selected provider version.

```hcl
import {
  to = azurerm_resource_group.existing
  id = "/subscriptions/SUBSCRIPTION_ID/resourceGroups/rg-prod"
}
```

Authenticate using az login or workload identity, confirm the subscription with az account show, then run:

```bash
terraform init
terraform plan -generate-config-out=generated.tf
```

The output file must not already exist. Review generated attributes, remove conflicting or unnecessary arguments, parameterize values and check for replacement or deletion actions. Run terraform validate and terraform plan -out=import.tfplan; apply the reviewed plan to record the import. Verify with terraform state show azurerm_resource_group.existing and a fresh plan. Import each separately managed resource using its own Azure resource ID. Azure Export for Terraform (aztfexport) can help discover and export groups of resources, but review its output and state carefully before integrating into existing infrastructure. Never import the same resource into multiple active states. If a plan proposes replacement, compare immutable attributes and provider defaults before applying.

**33. Write Terraform configuration for an S3 lifecycle rule that expires objects after seven days; explain why this does not delete the bucket itself.**

Configure an S3 lifecycle policy separately from the bucket. This example assumes a globally unique bucket name supplied as a string variable.

```hcl
resource "aws_s3_bucket" "logs" {
  bucket = var.bucket_name
}
resource "aws_s3_bucket_lifecycle_configuration" "logs" {
  bucket = aws_s3_bucket.logs.id
  rule {
    id     = "expire-after-seven-days"
    status = "Enabled"
    filter {}
    expiration {
      days = 7
    }
  }
}
```

The empty filter applies to all objects. Use filter { prefix = "temporary/" } to limit scope. S3 evaluates object age and performs expiration asynchronously; deletion is not guaranteed at the exact seven-day timestamp. In a versioned bucket, expiration generally adds a delete marker rather than permanently deleting previous versions. Configure noncurrent_version_expiration separately if retention policy permits. Object Lock and replication status can affect deletion eligibility. Check the deployed policy using `aws s3api get-bucket-lifecycle-configuration --bucket BUCKET_NAME`. The rule operates on objects, not the bucket resource itself; bucket deletion is a separate API action and generally requires an empty bucket. Avoid applying this rule to Terraform state or compliance archives without an approved retention policy.

**34. Can the same Terraform configuration provision resources across different cloud providers?**

Yes. Terraform Core builds a single dependency graph while provider plugins communicate with their respective cloud APIs. Declare each provider and authenticate independently; credentials for AWS do not grant access to Azure.

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws" }
    azurerm = { source = "hashicorp/azurerm" }
  }
}
provider "aws" {
  region = "ap-south-1"
}
provider "azurerm" {
  features {}
  subscription_id = var.azure_subscription_id
}
resource "aws_s3_bucket" "artifacts" {
  bucket = var.bucket_name
}
resource "azurerm_resource_group" "app" {
  name     = "rg-app"
  location = "Central India"
}
```

Declare both input variables as strings and supply values through approved environment-specific configuration. Run init to install both plugins, then plan and apply. Terraform can pass outputs between providers, but it does not automatically configure cross-cloud network connectivity or identity federation. A failed Azure operation does not roll back a successful AWS operation; inspect state and replan after fixing the failure. For production, separate states by cloud, environment and ownership where independent lifecycles reduce blast radius; use explicit output contracts to integrate them. Pin tested provider versions and commit the dependency lock file.


**35. How do you add a second EC2 instance without replacing the first?**

The safest approach for an existing standalone resource is to leave its address and arguments unchanged and declare a second resource. Terraform tracks identity by resource address in state, not by the Name tag.

```hcl
resource "aws_instance" "second" {
  ami           = var.ami_id
  instance_type = var.instance_type
  subnet_id     = var.subnet_id
  tags = { Name = "app-02" }
}
```

Declare the referenced variables or reuse existing inputs. Run `terraform plan -out=add.tfplan` and verify that only the new instance and any intentionally associated resources are added; the existing instance must not show replacement or destruction. Apply the saved plan with `terraform apply add.tfplan`. For an existing count-based resource, increasing count from one to two normally adds index [1] while preserving [0], provided other arguments remain unchanged. For a standalone resource being refactored into a map-based resource, explicitly preserve its address mapping:

```hcl
moved {
  from = aws_instance.app
  to   = aws_instance.app["app-01"]
}
resource "aws_instance" "app" {
  for_each      = toset(["app-01", "app-02"])
  ami           = var.ami_id
  instance_type = var.instance_type
  subnet_id     = var.subnet_id
  tags = { Name = each.key }
}
```

Match the original instance configuration exactly, including networking, tags and storage, if no modifications are intended. Inspect `terraform state list` and the plan before applying. A moved block changes Terraform's address mapping, not the actual EC2 instance; it cannot prevent replacement caused by changing immutable attributes.

**36. Write Terraform configuration for an EventBridge rule and target.**

An EventBridge rule matches events or runs on a schedule and routes them to a target. The following scheduled rule invokes an existing Lambda function identified by its ARN and name.

```hcl
resource "aws_cloudwatch_event_rule" "hourly" {
  name                = "hourly-job"
  schedule_expression = "rate(1 hour)"
}
resource "aws_cloudwatch_event_target" "lambda" {
  rule      = aws_cloudwatch_event_rule.hourly.name
  target_id = "hourly-lambda"
  arn       = var.lambda_arn
  input     = jsonencode({ action = "process" })
  depends_on = [aws_lambda_permission.events]
}
resource "aws_lambda_permission" "events" {
  statement_id  = "AllowHourlyEventBridge"
  action        = "lambda:InvokeFunction"
  function_name = var.lambda_name
  principal     = "events.amazonaws.com"
  source_arn    = aws_cloudwatch_event_rule.hourly.arn
}
```

Declare both variables as strings; the ARN and name must identify the same function. For event-driven processing use an event_pattern instead of schedule_expression, for example jsonencode({ source = ["aws.ec2"], detail-type = ["EC2 Instance State-change Notification"] }) with the appropriate HCL key quoting. Lambda uses a resource-based permission; other target types may require a dedicated IAM role. Verify with `aws events list-targets-by-rule --rule hourly-job`, inspect Lambda CloudWatch logs and EventBridge FailedInvocations metrics. Configure retry_policy and an SQS dead-letter queue with the necessary queue policy for production. Make the handler idempotent because duplicate delivery is possible. For new scheduling-only workloads, consider EventBridge Scheduler, which supports time zones and flexible delivery windows.

**37. Write Terraform configuration to create multiple S3 buckets.**

Use for_each with stable logical keys so adding or removing a bucket does not shift the identity of unrelated buckets.

```hcl
variable "buckets" {
  type = map(string)
}
resource "aws_s3_bucket" "this" {
  for_each = var.buckets
  bucket   = each.value
  tags     = { Purpose = each.key }
}
resource "aws_s3_bucket_public_access_block" "this" {
  for_each                = aws_s3_bucket.this
  bucket                  = each.value.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
resource "aws_s3_bucket_versioning" "this" {
  for_each = aws_s3_bucket.this
  bucket   = each.value.id
  versioning_configuration {
    status = "Enabled"
  }
}
output "bucket_arns" {
  value = { for k, b in aws_s3_bucket.this : k => b.arn }
}
```

Example terraform.tfvars (replace names with globally unique names in the AWS partition):

```hcl
buckets = {
  logs      = "example-unique-logs-123456"
  artifacts = "example-unique-artifacts-123456"
}
```

Run init, validate and plan. A BucketAlreadyExists error indicates a naming collision; a BucketAlreadyOwnedByYou error may indicate an existing bucket that needs importing rather than creating. S3 encrypts new objects by default with SSE-S3; configure a dedicated encryption resource for customer-managed KMS requirements. Removing a key proposes deletion of that bucket, and changing its name requires replacement. Keep force_destroy disabled unless approved and migrate data before replacing a populated bucket.

**38. Write Terraform configuration for EC2 with a custom security group and user data.**

Create a security group in the instance VPC and reference its ID rather than a security group name. Restrict ingress to trusted CIDRs or an ALB security group. Example:
```hcl
resource "aws_security_group" "web" {
  name   = "web"
  vpc_id = var.vpc_id
}
resource "aws_vpc_security_group_ingress_rule" "http" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4 = var.trusted_cidr
  ip_protocol = "tcp"
  from_port = 80
  to_port = 80
}
resource "aws_vpc_security_group_egress_rule" "out" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4 = "0.0.0.0/0"
  ip_protocol = "-1"
}
resource "aws_instance" "web" {
  ami = var.ami_id
  instance_type = "t3.micro"
  subnet_id = var.subnet_id
  vpc_security_group_ids = [aws_security_group.web.id]
  user_data = file("bootstrap.sh")
  user_data_replace_on_change = true
  metadata_options {
    http_tokens = "required"
  }
}
```
Use an AMI-compatible bootstrap script, e.g. Amazon Linux 2023 with dnf install -y nginx and systemctl enable --now nginx. Check cloud-init-output.log if startup fails. Private subnets need a route to package repositories or private mirrors. Do not put secrets in user data.

**39. How do you diagnose Terraform provisioning errors and distinguish validation failures from provider or API failures?**

Run terraform fmt -check, terraform init and terraform validate to identify syntax, schema and initialization errors. Run terraform plan with the intended variables to detect graph and configuration problems. Provider/API errors often contain request IDs, HTTP status codes or service-specific messages: AccessDenied suggests IAM, InvalidSubnetID suggests region/account mismatch, and quota errors require capacity or quota changes. Inspect terraform state list and cloud resources after partial apply; never blindly rerun destructive operations. Enable TF_LOG=DEBUG temporarily, redact logs, and check CloudTrail for AWS API failures.

**40. How do you provision CPU-triggered EC2 scaling and configure new instances to retrieve an image from S3?**

Use an EC2 launch template with an instance profile, bootstrap script and approved AMI; attach it to aws_autoscaling_group across private subnets. Configure aws_autoscaling_policy with policy_type = "TargetTrackingScaling" and predefined_metric_type = "ASGAverageCPUUtilization", target_value = 60. The launch template user_data must be base64 encoded, e.g. base64encode(file("bootstrap.sh")). Bootstrap can run aws s3 cp s3://approved-artifacts/app.tar /tmp/app.tar and verify a trusted checksum before loading an OCI image with docker load -i /tmp/app.tar. Grant s3:GetObject only on the required prefix and kms:Decrypt if needed. Prefer ECR for container images. Use an S3 gateway endpoint or NAT, health checks, warmup and scaling bounds. Verify ASG activity and cloud-init logs.

**41. Write Terraform configuration to provision 50 EC2 instances with configurable region and instance type.**

Use a stable keyed map or count for identical disposable instances:
```hcl
variable "region" { type = string }
variable "instance_type" { type = string }
variable "ami_id" { type = string }
variable "subnet_id" { type = string }
provider "aws" {
  region = var.region
}
resource "aws_instance" "fleet" {
  count = 50
  ami = var.ami_id
  instance_type = var.instance_type
  subnet_id = var.subnet_id
  tags = { Name = format("worker-%02d", count.index + 1) }
}
```
Pass values through a reviewed tfvars file. Confirm AMI availability in the selected region, subnet IP capacity, vCPU quotas, costs and security settings. For production use multiple AZs and an ASG when instances should be replaceable automatically. For individually named machines use for_each with stable identifiers.

**42. What is the difference between data and resource blocks?**

A resource block declares an object Terraform manages through create/read/update/delete operations; a data block reads existing information without owning that object's lifecycle. Example: data "aws_ami" "linux" selects an approved AMI, and aws_instance.web uses data.aws_ami.linux.id. Data sources can be deferred until apply when their inputs are unknown at plan time. Removing a data block does not delete the remote object; removing a managed resource normally proposes destruction. Pin AMI IDs or constrain filters to prevent surprise replacements.

**43. What are Terraform workspaces?**

CLI workspaces maintain separate state instances for the same root configuration and backend. Commands: terraform workspace new dev; terraform workspace select dev; terraform workspace list; terraform workspace show. Use terraform.workspace cautiously for naming. Workspaces do not inherently isolate credentials, accounts or access permissions. For production boundaries prefer separate root modules, backend keys/accounts and IAM roles. HCP Terraform workspaces additionally represent independent execution and configuration contexts, not merely CLI state names.

**44. How do you execute Terraform safely through a CI/CD pipeline?**

CI should run fmt -check, init, validate, lint/security checks and plan on reviewed changes. Store a saved plan as a restricted short-lived artifact, approve production changes and run terraform apply tfplan with the same configuration, provider versions and execution identity. Use remote state with locking, workload identity/OIDC, environment-specific roles and serialized runs. Reject unauthorized deletes through policy. Never expose plan contents or secrets in public logs. If the state changes after planning, regenerate and approve a fresh plan. Keep apply restricted to protected branches.

**45. Explain Terraform lifecycle meta-arguments.**

Lifecycle rules alter resource planning: create_before_destroy creates a replacement before deleting the old resource when feasible; prevent_destroy rejects plans that destroy a configured protected resource; ignore_changes excludes selected attributes from update planning; replace_triggered_by forces replacement based on managed-resource changes. Example: lifecycle { prevent_destroy = true } for a critical database. Preconditions and postconditions enforce assumptions and guarantees. Avoid blanket ignore_changes because it hides drift. Removing the entire resource block also removes its prevent_destroy protection; enforce independent policies and backups.

**46. What is the purpose of .terraform.lock.hcl?**

The dependency lock file records selected provider versions and checksums. Commit .terraform.lock.hcl so developers and CI use consistent provider selections. terraform init -upgrade deliberately reevaluates versions within constraints; review the lock diff and plan before promotion. terraform providers lock -platform=linux_amd64 -platform=darwin_arm64 can prepare checksums for supported platforms. The lock file does not lock remote module versions; pin those separately. Never delete the lock file merely to bypass checksum failures.

**47. What Terraform best practices do you follow?**

Use small reusable modules, explicit provider and Terraform version constraints, committed lock files, remote encrypted state with locking, separate environment identities, stable for_each keys and meaningful outputs. Run fmt, validate, lint, security scanning and reviewed plans in CI. Avoid hardcoded secrets and unnecessary provisioners. Apply least privilege, tags, backup policies and deletion controls. Keep state ownership unambiguous and document imports/migrations. Review drift regularly and test module upgrades in lower environments before production.

**48. Compare Terraform and Terragrunt.**

Terraform is the IaC engine that plans and applies provider-managed resources. Terragrunt wraps Terraform or OpenTofu to reduce repeated backend/provider configuration and orchestrate dependencies between independently managed units. A terragrunt.hcl can inherit shared settings and pass module inputs. Terragrunt adds another tool and configuration layer, so weigh complexity against repetition. It does not eliminate state boundaries or dependency risks. Pin compatible versions, review plans per unit and avoid indiscriminate fleet-wide applies.

**49. How do you safely destroy only a specific load balancer managed by Terraform?**

Identify the exact address with terraform state list, inspect dependencies, and prefer removing the load balancer and associated configuration in a reviewed change. Plan and inspect listener, target group, DNS and application impacts. For exceptional targeted removal use terraform plan -destroy -target='aws_lb.web' -out=lb-destroy.tfplan, review every action, then terraform apply lb-destroy.tfplan. Targeting can include dependencies and is not a guarantee that only one object is affected. Remove or adjust configuration afterward to prevent recreation and run a full plan. Drain traffic first.

**50. What happens when terraform apply runs without a preceding explicit plan after a console change? Consider manually resizing EC2 from t3.medium to t3.large and committing matching configuration before the next pipeline run.**

terraform apply without a saved plan generates a fresh plan, normally refreshing managed objects, and requests approval unless auto-approval is configured. If EC2 was manually changed from t3.medium to t3.large and committed configuration also says t3.large, refreshed live state and desired configuration should agree for that attribute; no resize is normally proposed. Other drift may still produce changes. If configuration remains t3.medium, Terraform may propose reverting the resize. Inspect a full plan; do not assume matching one field guarantees a no-op. CI should use a reviewed saved plan.

**51. Compare Terraform and Ansible and explain how they complement each other.**

Terraform primarily provisions infrastructure declaratively through provider APIs and maintains state. Ansible primarily configures operating systems and applications through tasks, inventories and modules, usually over SSH or WinRM. Example: Terraform creates EC2, VPC and security groups; Ansible installs packages and deploys configuration using dynamic AWS inventory. Prefer immutable images or cloud-init for simple bootstrapping, and Ansible for ongoing configuration where appropriate. Avoid managing the same property in both tools. Both support idempotent workflows but their state and execution models differ.

**52. How do you configure a null_resource to rerun on every apply, and what are the tradeoffs?**

A null_resource can use triggers = { always = timestamp() } to force replacement on each apply, causing creation-time provisioners to rerun. Modern Terraform can use terraform_data with triggers_replace = timestamp(). This produces perpetual changes and can cause non-idempotent side effects, failed provisioners and noisy plans. Prefer a separate CI job or a deterministic trigger such as filesha256("script.sh") when execution should occur only on content change. Do not use provisioners for secret handling or critical orchestration without robust failure recovery.

**53. How do you prevent deployment to one environment while allowing Terraform changes in another?**

Separate environments into independent root configurations, remote state keys and cloud roles. Configure CI environment approvals and branch protections so a development pipeline cannot assume production credentials. Use policy checks for account, region and allowed resource actions. In HCP Terraform use workspace permissions and separate variable sets. Avoid relying solely on terraform.workspace or a boolean flag for security. Verify identity using aws sts get-caller-identity before planning and applying. To freeze production, disable its apply permission or pipeline while retaining read-only plan capability.

**54. What does terraform taint do and how does the modern -replace option differ?**

terraform taint marks a managed object for replacement on the next plan; it is deprecated in favor of explicit replacement planning. Use terraform plan -replace='aws_instance.web' -out=replace.tfplan and terraform apply replace.tfplan after review. Unlike taint, -replace does not first persist a tainted marker in shared state and makes the intent visible in the reviewed plan. Replacement can cause downtime and data loss; inspect dependencies and backups. Use terraform untaint only to clear an existing taint when the object is verified healthy.

**55. How do you enable Terraform debug logging?**

Set TF_LOG=DEBUG or TRACE for temporary troubleshooting and optionally TF_LOG_PATH=terraform-debug.log. Example: TF_LOG=DEBUG TF_LOG_PATH=./debug.log terraform plan. TF_LOG_CORE and TF_LOG_PROVIDER can narrow logging where supported. Logs may include credentials, request bodies and sensitive values, so restrict permissions, redact before sharing and delete securely when no longer needed. Disable logging afterward with unset TF_LOG TF_LOG_PATH. Use provider request IDs to correlate cloud audit events.

**56. What is Terraform Cloud (HCP Terraform) and how does it support team workflows?**

HCP Terraform provides managed remote state, workspace-based execution, VCS integration, run history, access controls and variable management. Teams can run speculative PR plans, require approvals and serialize changes. Depending on features and plan, policy checks, agents and dynamic cloud credentials are available. Configure separate workspaces per environment and scoped identities. Remote execution needs connectivity to providers and private resources, potentially through agents. Treat state and plan access as sensitive and verify workspace mappings before migrating.

**57. How do you diagnose a terraform apply that takes unusually long?**

Inspect the last resource operation and provider messages; Terraform may be polling an asynchronous API such as RDS creation or EKS node readiness. Check cloud service events, quotas, networking, IAM and dependency health. Distinguish waiting for a state lock from a resource timeout. Use TF_LOG selectively and provider-supported timeouts only after understanding the cause. Avoid interrupting a healthy apply; if interrupted, inspect state and remote objects before retrying. Tune parallelism cautiously because higher concurrency can trigger throttling.

**58. With multiple regional AWS provider configurations, how do you determine which region an EC2 resource uses?**

A resource uses the default provider configuration unless its provider meta-argument selects an alias. Example:
```hcl
provider "aws" {
  region = "ap-south-1"
}
provider "aws" {
  alias = "west"
  region = "us-west-2"
}
resource "aws_instance" "west" {
  provider = aws.west
  ami = var.west_ami
  instance_type = "t3.micro"
}
```
Child modules receive provider mappings via the providers argument and declare configuration_aliases when needed. Inspect terraform providers, configuration and state provider references. AMIs and subnets must belong to the selected region.

**59. How do you use Terraform to provision Kubernetes cluster nodes?**

For EKS use aws_eks_cluster and aws_eks_node_group with cluster and node IAM roles, private subnets, security groups and suitable instance types. Configure scaling_config with min_size, desired_size and max_size, and optionally a launch template. Ensure node role permissions, API endpoint connectivity, DNS and access to ECR/S3. Use managed add-ons and workload identities. Verify aws eks update-kubeconfig --name CLUSTER --region REGION followed by kubectl get nodes. For self-managed nodes, use an ASG and compatible bootstrap configuration; managed node groups simplify lifecycle operations.

**60. What belongs in the Terraform provider configuration and main.tf when provisioning cluster nodes?**

Place required_providers and required_version in a terraform block, configure AWS region and optional aliases in provider configuration, and use environment-provided credentials. main.tf typically declares or calls modules for VPC/subnets, IAM, EKS control plane and node groups. Separate variables, outputs and backend configuration for clarity. Kubernetes and Helm providers need a reachable API and valid authentication; often use a separate root/state for cluster add-ons after cluster creation. Do not hardcode access keys. Run init, validate and plan before applying.

**61. List commonly used Terraform CLI commands and explain each.**

Common commands: terraform init initializes backend/modules/providers; fmt formats HCL; validate checks configuration; plan previews changes; apply executes a plan; destroy plans and applies deletion; show displays state or saved plan; output reads outputs; state list/show inspect managed addresses; import associates existing objects; providers lists dependencies; workspace selects state contexts; console evaluates expressions; graph emits dependency graph; version reports CLI version. Use plan -out and apply the reviewed plan in CI. Use state mutation and force-unlock only under controlled recovery procedures.

**62. Which Terraform resources and components are needed to provision a three-tier architecture?**

A three-tier AWS design commonly includes VPC, public/private subnets across AZs, route tables, IGW, NAT or VPC endpoints, ALB and listeners, application ASG or ECS/EKS, and private RDS with subnet group. Security groups allow ALB-to-app and app-to-database traffic only on required ports. Add IAM, KMS, Secrets Manager, Route 53, ACM, CloudWatch and backups. Use modules and explicit outputs for dependencies. Plan HA and cost tradeoffs; test health checks and failover before production traffic.

**63. Where can Terraform execution logs be stored besides S3? Distinguish logs from state (source says logs).**

Execution logs can reside in CI job logs/artifacts, HCP Terraform run logs, CloudWatch Logs, Azure Monitor/Log Analytics, Elasticsearch/OpenSearch or another approved centralized logging platform. Terraform state is different: it maps resource addresses to remote objects and stores attributes, potentially secrets. Use a supported remote backend such as S3, Azure Blob or HCP Terraform for state, with locking and encryption. Do not treat log storage as a state backend. Restrict retention and access to both logs and plan artifacts.

**64. Describe a virtual machine you provisioned using Terraform.**

A practice example is an Amazon Linux EC2 instance provisioned with Terraform using an approved AMI, private subnet, security group, encrypted EBS, IAM instance profile and IMDSv2. Bootstrap a web server with user data and expose it through an ALB or access via Systems Manager. Run init, validate, plan and apply; verify instance status, SSM connectivity and application health. Describe actual experience honestly in interviews: distinguish a lab from production and report only measured outcomes. Clean up lab resources after verification.

**65. Where does your organization execute Terraform code: locally, on a dedicated server or in CI?**

A recommended production model is CI or HCP Terraform remote execution with short-lived workload identity, remote locked state, reviewed plans and controlled apply permissions. Local execution is useful for development validation and sandbox plans but should not bypass production approvals. A dedicated runner can provide private network connectivity and consistent tools. In an interview explain your actual organization's setup, not an invented one; describe how credentials, state, approvals, logs and concurrency are handled.

### Advanced

**1. How do you recover a corrupted remote state file? Include deleted remote state and preventive controls.**

Stop concurrent applies and preserve the current state and backend metadata. Retrieve a known-good version from S3 versioning, Azure Blob versions or HCP Terraform state history. Compare lineage, serial, resource addresses and real infrastructure; restore through the backend's supported recovery mechanism or carefully reviewed terraform state push. Do not force-push blindly. Run a refresh-only plan and then a normal plan to identify drift before applying. If no backup exists, reconstruct through imports. Enable versioning, encryption, restricted delete permissions, locking and tested recovery procedures.

**2. Why might Terraform state not appear in the configured Azure Storage backend?**

Check terraform init output and the azurerm backend's storage_account_name, container_name, key, subscription and tenant. Confirm the selected workspace and actual blob path; verify Azure identity has appropriate Storage Blob Data Contributor permissions and network access. Backend configuration is separate from the azurerm provider. A plan alone may not create the expected state blob if nothing has been applied. Use terraform state pull to inspect the active backend securely. If changing backend settings, use init -reconfigure or -migrate-state according to whether state should move; back up before migration.

**3. How do you protect secrets in Terraform configuration, plans and state?**

Mark variables and outputs sensitive to redact ordinary CLI output, but understand sensitive values can still exist in plans and state. Use workload identity and secret managers rather than hardcoded credentials. Where supported use ephemeral variables/resources and write-only arguments to avoid persistence of eligible secrets. Encrypt remote state, restrict access and protect saved plans and logs. Avoid committing tfvars containing secrets. Rotate exposed credentials and inspect historical state versions if leakage occurs. Secret-manager data sources can still persist retrieved values in state.

**4. How do you secure Terraform state and isolate environments?**

Use separate backend keys or accounts/projects for each environment, encryption with controlled KMS keys, versioning and least-privilege access. For S3 use supported native lockfile locking with use_lockfile = true on compatible Terraform versions; protect state and lock object permissions appropriately. Restrict production apply identities and audit state access. Azure Blob supports lease-based locking. Do not share production state with development users; expose only necessary outputs through a controlled interface. Test restoration and never store state in Git.

**5. How do you reconstruct deleted Terraform state when no remote backend or backup exists?**

Freeze changes and inventory live resources using provider APIs, tags, account and region. Reconstruct matching HCL and stable resource addresses, configure a secure backend, then import each object with import blocks or terraform import ADDRESS ID. Example: terraform import aws_instance.web i-0123456789abcdef0. Import does not automatically guarantee configuration matches reality. Review plans, correct configuration and repeat until no unintended creates, deletes or replacements remain. Include dependent resources and document unmanaged objects. Back up the reconstructed state and require approval before the first apply.

**6. What happens if an instance is manually deleted when local and remote Terraform state copies exist, and how do you reconcile safely?**

Identify the authoritative backend; local state copies may be stale backups and must not be applied independently. If an instance is manually deleted, a normal refreshed plan against authoritative state generally proposes recreation if its configuration remains. If deletion was intentional, remove configuration or adjust desired state after review. Use terraform plan -refresh-only to inspect drift and apply that plan only if recording observed state is intended. Do not merge state JSON manually or overwrite remote state with an older local copy. Verify dependencies and prevent duplicate infrastructure.

**7. How do you configure S3 lifecycle retention for Terraform state versions without expiring active state?**

Enable S3 versioning and use noncurrent_version_expiration to retain historical versions for a defined period while leaving current state untouched. Example:
```hcl
resource "aws_s3_bucket_lifecycle_configuration" "state" {
  bucket = aws_s3_bucket.state.id
  rule {
    id = "retain-old-state"
    status = "Enabled"
    filter { prefix = "env/" }
    noncurrent_version_expiration {
      noncurrent_days = 365
    }
  }
}
```
Do not configure current-object expiration on active state prefixes. Consider retention obligations, Object Lock compatibility, recovery testing and separate lockfile handling. Review existing lifecycle rules before replacing them.

**8. How do you restructure a growing Terraform codebase to improve maintainability and performance? How do you refactor a Terraform monorepo with hundreds of state files into modules without downtime?**

Inventory state ownership and dependency boundaries; group resources by lifecycle, environment and team. Extract reusable modules incrementally. For address changes within a state use moved blocks, e.g. moved { from = aws_vpc.main to = module.network.aws_vpc.main } expressed as separate HCL lines. For cross-state migration freeze applies, back up both states, use supported remove/import workflows or carefully controlled state moves, and verify each destination plan. Never let two states manage the same object. Test one low-risk unit first, preserve outputs and use staged PRs. Split oversized states to reduce blast radius and refresh cost.

**9. What happens to Terraform state when resource creation or provisioning fails partway through an apply?**

Terraform generally records successful resource operations in state even when a later operation fails. It does not automatically roll back the entire apply. A failed creation may leave an object partially created or absent from state, depending on provider behavior. Inspect error messages, terraform state list/show and actual cloud resources. Import orphaned objects when appropriate or clean them up through approved procedures. Fix the cause and generate a fresh plan before retrying. Provisioner failures may mark a resource for replacement; review carefully to avoid data loss.

**10. Explain Terraform dependency graph building.**

Terraform constructs a directed dependency graph from resource references, provider relationships and explicit depends_on declarations. Independent nodes can execute concurrently; dependent nodes wait for prerequisites. For replacement, create and destroy operations may become separate graph nodes. Use terraform graph and inspect references to diagnose ordering. Prefer implicit references such as subnet_id = aws_subnet.app.id; use depends_on only for hidden behavioral dependencies. Cycles prevent planning because no valid ordering exists. Excessive explicit dependencies can reduce parallelism and defer data reads.

**11. How do you organize shared Terraform modules and separate dev, QA and production environments?**

Maintain versioned reusable modules in a modules directory or registry, and separate root configurations for dev, QA and prod. Each root supplies environment-specific inputs, backend and provider identity. Pin module versions, promote tested versions through PRs and maintain separate state/locking. Share only required outputs through approved interfaces. Use CI matrices for validation but separate apply approvals. Avoid copying full resource implementations between environments; avoid one giant state spanning unrelated lifecycle boundaries.

**12. What happens when the middle element of a list used with count is removed, and how can for_each prevent unwanted replacement?**

count addresses instances by numeric index. Removing a middle list element shifts subsequent indices, potentially updating or replacing unrelated resources. for_each uses stable keys, e.g. for_each = { api = "t3.small", worker = "t3.medium" }, so removing api affects only that key. Migrate existing count addresses using explicit moved blocks for each index-to-key mapping, or reviewed state moves. Inspect plan for zero unintended replacements before applying. Do not use mutable display names as keys when identity must remain stable.

**13. How do circular dependencies arise in Terraform dependency graphs and how do you resolve them?**

A cycle occurs when A depends on B and B depends on A, directly or indirectly. Example: two security groups whose inline rules reference each other. Create groups independently and define separate aws_vpc_security_group_ingress_rule resources referencing their IDs. Remove unnecessary depends_on and split bootstrap from dependent configuration where appropriate. Inspect terraform graph and cycle diagnostics. For cluster/provider bootstrap, separate infrastructure and in-cluster configuration into distinct stages or states. Never attempt to solve a logical cycle merely by increasing parallelism.

**14. How do you isolate resource ownership when multiple Terraform teams deploy into one AWS account?**

Assign clear ownership by resource domain, team and environment. Use separate states and scoped IAM roles, naming/tagging standards and protected pipelines. A shared networking team can publish subnet IDs through controlled outputs or parameter store; application teams consume them without managing the VPC. Prevent duplicate ownership using inventory and policy checks. State locking only coordinates writers to the same state, not different states managing the same cloud object. Use account separation where stronger isolation is required.

**15. How do you evaluate a module change that proposes resource replacement and determine whether an in-place update is possible?**

Inspect the saved plan or terraform show -json tfplan for replacement actions and replace_paths. Identify whether the provider marks an attribute immutable, whether a resource address changed, or whether replace_triggered_by or explicit -replace caused it. Review provider documentation and changelog. If only the address changed, use a moved block. If an immutable cloud property changed, an in-place update may be impossible; use a migration or blue-green strategy. Test the module upgrade in nonproduction and obtain approval for destructive actions.

**16. How do you remove resources from Terraform management without destroying them? How do you retain a provisioned resource when removing its configuration from Terraform?**

Use a removed block with lifecycle { destroy = false } on compatible Terraform versions to declaratively stop managing a resource without deleting it. Alternatively back up state and run terraform state rm 'aws_instance.web', then remove its configuration in a coordinated change. If configuration remains, a later plan may propose creating another object. Verify the remote resource still exists and the full plan has no unintended actions. Transfer ownership explicitly and import into the destination state if needed; never allow overlapping management.

**17. How do you onboard a large manually provisioned production infrastructure into Terraform without unintended changes?**

Inventory resources and dependencies, establish ownership and freeze uncontrolled changes. Write matching configuration, use import blocks or terraform import for existing IDs, and use generated configuration only as a starting point. Import in small dependency-aware batches and compare plans to live settings. Resolve defaults, tags, encryption and provider schema differences before applying. Require a no-op or explicitly approved plan for each batch. Use remote locked state, backups and audit logs. Do not run a bulk apply merely because import succeeded.

**18. How do you provision infrastructure for ML model deployment using Terraform?**

Provision networking, IAM, encrypted artifact storage and model-serving infrastructure such as SageMaker endpoints or EKS GPU node groups. For SageMaker define model, endpoint configuration and endpoint with approved image and model artifact URI, execution role and appropriate instance type. Separate model release lifecycle from shared infrastructure. Configure private connectivity, KMS, autoscaling, monitoring and cost controls. Use CI to validate model artifacts and promote immutable versions. Test inference latency, health and rollback before shifting production traffic.

**19. How do you minimize downtime during Terraform resource replacement?**

Use create_before_destroy when both old and new resources can coexist, ensuring unique names and sufficient quotas. For services behind a load balancer, provision replacement capacity, validate health, shift traffic gradually and drain old instances. For databases use replication, snapshots and tested migration procedures; Terraform lifecycle alone cannot guarantee zero downtime. Inspect replacement dependencies and plan ordering. Use maintenance windows for unavoidable interruptions and preserve rollback capacity until validation succeeds.

**20. How do you implement policy-as-code using Sentinel or OPA?**

Generate a plan with terraform plan -out=tfplan and export JSON using terraform show -json tfplan. Evaluate policies with OPA/Conftest or HCP Terraform Sentinel where available. Policies can reject public storage, unrestricted ingress, unencrypted databases or unauthorized deletes. Evaluate planned changes, including unknown values, and fail closed for critical controls. Store policies in version control, test positive and negative cases, and define time-limited audited exceptions. Protect plan JSON because it can contain sensitive values. Enforce checks before apply, not just as advisory reports.

**21. How do you prevent accidental or unauthorized Terraform destruction?**

Combine lifecycle prevent_destroy for critical configured resources with cloud-native deletion protection, IAM/SCP restrictions, policy checks on delete/replace actions, protected branches and mandatory approvals. Keep production state and credentials isolated. Enable backups and versioning, and require a reviewed saved plan. prevent_destroy is not sufficient if the resource block is removed. Restrict break-glass permissions and audit their use. Test recovery regularly; avoid granting routine CI broad delete permissions where unnecessary.

**22. How do you promote an RDS read replica to a primary instance using Terraform? Explain the parameter or code change needed for promotion.**

For an RDS DB instance read replica managed by aws_db_instance, removing replicate_source_db from configuration can trigger promotion in supported AWS provider versions. Verify the exact provider behavior and plan; do not proceed if it proposes replacement. Before promotion stop or coordinate writes, confirm replication lag and backups, and plan endpoint/DNS changes. Promotion breaks replication and is not a simple reversible toggle. Alternatively perform an approved AWS promote-read-replica operation, then reconcile Terraform configuration and state. Aurora cluster promotion uses different APIs and resources. Validate application connectivity and data consistency.

**23. How do you recover from unexpected changes after terraform apply? Explain rollback after problematic changes.**

Stop further deployments and assess actual changes using the applied plan, state, cloud audit logs and service metrics. Revert the problematic configuration commit, then generate a new plan; Terraform has no universal rollback command. Reverting configuration may require replacement or may not restore deleted data. Recover databases or storage from backups as necessary and use blue-green traffic rollback where available. Do not restore old state alone to undo infrastructure changes; it changes Terraform's records, not cloud resources. Validate recovery and document RCA.

**24. Design blue-green deployment and rollback on Azure using Terraform and pipelines.**

On Azure App Service, provision production and staging slots with azurerm_linux_web_app and azurerm_linux_web_app_slot, configure slot-specific secrets and settings, and deploy the new artifact to staging through CI. Run smoke tests and use an approved slot swap to promote. Roll back by swapping back if compatible. For broader infrastructure changes use separate blue/green deployments behind Azure Front Door or Application Gateway and shift traffic gradually. Keep Terraform responsible for infrastructure and avoid conflicting pipeline changes to Terraform-owned properties. Database migrations must remain backward compatible.

**25. How do you optimize a Terraform pipeline that takes more than 25 minutes?**

Measure time spent in init, provider downloads, refresh, policy checks, approval and apply. Cache providers using TF_PLUGIN_CACHE_DIR with appropriate concurrency controls, pin modules and use efficient runners. Split unrelated resources into independent states and parallelize independent plans. Investigate slow API calls, throttling and oversized graphs; tune -parallelism only with evidence. Avoid routinely disabling refresh or using -target to accelerate production plans because both can hide drift or incomplete changes. Reuse reviewed saved plans and optimize CI path filters. Track duration and failure rates after each change.

**26. How do you change an S3 bucket name managed by Terraform without losing its contents?**

S3 bucket names cannot be renamed in place. Create a new bucket with equivalent encryption, versioning, access policies, lifecycle and logging; copy data using approved tools such as aws s3 sync for current objects, or replication/migration tooling for historical versions and metadata. Verify checksums, counts, permissions and application behavior. Switch consumers and DNS/configuration, handle writes during cutover, and retain the old bucket until rollback and retention requirements are satisfied. Keep force_destroy disabled. Review Terraform plans to avoid deleting the original bucket prematurely.

**27. Why might Terraform apply attempt to recreate all existing resources and how do you recover safely?**

Stop the apply if the plan proposes widespread unexpected creation. Check backend initialization, state key/workspace, cloud account/region, state lineage and resource addresses. Common causes include empty or wrong state, lost state, renamed modules or provider changes. Restore authoritative state from a verified backup or import existing resources; use moved blocks for refactoring. Run terraform state list and a full plan to confirm ownership. Never apply a recreate-all plan to production as a recovery shortcut. Protect backend access and enforce destructive-change policy.

**28. How do you manage cross-region deployments with Terraform in a multicloud environment?**

Use separate provider configurations and aliases per region/cloud, passing explicit provider mappings to modules. Separate state by environment, region and lifecycle where appropriate. For example, configure AWS ap-south-1 and us-west-2 aliases and an Azure provider with its own identity; use region-specific AMIs, subnets and quotas. Share required outputs through controlled interfaces, not broad state access. Design DNS failover, replication, network connectivity, encryption and data residency explicitly. Deploy in staged waves, test failover and avoid a single giant cross-cloud apply.

> Coverage: 108 of 108 question groups.
