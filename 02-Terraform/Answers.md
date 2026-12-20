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

> Coverage: 52 of 108 question groups. Remaining questions are pending.
