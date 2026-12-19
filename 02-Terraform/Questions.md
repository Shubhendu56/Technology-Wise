# Terraform

### Beginner

1. What is a Terraform state file? Explain how you manage state securely. Explain state purpose and where your organization stores it.
2. What is the difference between locals and variables?
3. Compare Terraform list and string types.
4. Compare Terraform providers and provisioners.
5. What happens when you execute `terraform init`?
6. What is the difference between CloudFormation and Terraform? Compare Terraform, CloudFormation and Azure ARM templates.
7. What does terraform fmt do? Compare terraform validate and terraform fmt.
8. Compare terraform destroy and refresh, including refresh-only mode. Compare terraform plan and refresh-only operations.
9. Compare terraform plan and terraform apply.
10. What is terraform apply -auto-approve and when should it be avoided?
11. What do the plus and minus symbols in a Terraform plan mean?
12. What is a Terraform provider?
13. Explain Terraform fundamentals. (EY source specifies only the topic.)
14. Write a sample Terraform configuration showing its overall skeleton.
15. What is Terraform, how does it work, and which resources have you provisioned with it?

### Intermediate

1. How do you detect Terraform drift? Explain automated drift checks and preventive controls against console changes. Explain the plan output after a colleague changes an instance in the console.
2. How do you configure a remote backend?
3. How does Terraform state locking work? Discuss concurrent engineers and drift prevention.
4. How do you import manually created EC2 instances? Include manually created AWS or GCP resources and the import command.
5. How do you safely force-unlock a stale Terraform state lock?
6. Compare Terraform import and data sources.
7. How do you migrate local Terraform state to an S3 backend, including locking? Include recovery if the migrated state is lost.
8. How do you reconcile existing Azure resources with Terraform using state removal, import and plan?
9. How do you use terraform state mv to refactor resource addresses without recreating infrastructure?
10. Explain Terraform core, providers and backend architecture.
11. How do you enable native S3 backend state locking using use_lockfile?
12. Explain Terraform modules and their folder structure. Describe VPC and EKS Terraform file structure. Explain how to create and reference a module.
13. Compare count and for_each with examples.
14. How do you use locals and cidrsubnet to divide a /16 network into /21 subnets?
15. Write a reusable Terraform module to provision an EKS cluster.
16. How do you provision multiple EC2 instances with different AMIs, types, tags and volumes using a map and for_each?
17. Compare Terraform list and tuple types.
18. How does the external data source execute an external program and return data to Terraform?
19. How do you verify that a particular AMI exists in an AWS account using Terraform?
20. How do you use dynamic blocks in an Azure resource configuration?
21. How do you pass a subnet ID output from a VNet module to a VM module?
22. How do you define and use a map of objects?
23. How do you upgrade a versioned Terraform module safely?
24. How do you provision EC2 instances in multiple regions? Write a multi-region EC2 Terraform configuration.
25. Write Terraform code to create a VPC, subnet, EC2 and S3 bucket. Variant: create a VPC and attach a public or private subnet.
26. Provision an Azure VNet, tiered subnets, NICs, VMs, Bastion and load balancer using Terraform. Include VM authentication, public IPs where required, and correct NIC-to-subnet associations.
27. Write Terraform code for an EC2 instance with SSH access restricted to an approved CIDR.
28. Explain local-exec, remote-exec and file provisioners and when to avoid them.
29. Write Terraform configuration for EC2 with an attached EBS volume.
30. Compare EC2 user data and Terraform remote-exec provisioners.
31. Write Terraform configuration to deploy an AWS Lambda function.
32. How do you generate Terraform configuration for existing Azure resources?
33. Write Terraform configuration for an S3 lifecycle rule that expires objects after seven days; explain why this does not delete the bucket itself.
34. Can the same Terraform configuration provision resources across different cloud providers?
35. How do you add a second EC2 instance without replacing the first?
36. Write Terraform configuration for an EventBridge rule and target.
37. Write Terraform configuration to create multiple S3 buckets.
38. Write Terraform configuration for EC2 with a custom security group and user data.
39. How do you diagnose Terraform provisioning errors and distinguish validation failures from provider or API failures?
40. How do you provision CPU-triggered EC2 scaling and configure new instances to retrieve an image from S3?
41. Write Terraform configuration to provision 50 EC2 instances with configurable region and instance type.
42. What is the difference between data and resource blocks?
43. What are Terraform workspaces?
44. How do you execute Terraform safely through a CI/CD pipeline?
45. Explain Terraform lifecycle meta-arguments.
46. What is the purpose of .terraform.lock.hcl?
47. What Terraform best practices do you follow?
48. Compare Terraform and Terragrunt.
49. How do you safely destroy only a specific load balancer managed by Terraform?
50. What happens when terraform apply runs without a preceding explicit plan after a console change? Consider manually resizing EC2 from t3.medium to t3.large and committing matching configuration before the next pipeline run.
51. Compare Terraform and Ansible and explain how they complement each other.
52. How do you configure a null_resource to rerun on every apply, and what are the tradeoffs?
53. How do you prevent deployment to one environment while allowing Terraform changes in another?
54. What does terraform taint do and how does the modern -replace option differ?
55. How do you enable Terraform debug logging?
56. What is Terraform Cloud (HCP Terraform) and how does it support team workflows?
57. How do you diagnose a terraform apply that takes unusually long?
58. With multiple regional AWS provider configurations, how do you determine which region an EC2 resource uses?
59. How do you use Terraform to provision Kubernetes cluster nodes?
60. What belongs in the Terraform provider configuration and main.tf when provisioning cluster nodes?
61. List commonly used Terraform CLI commands and explain each.
62. Which Terraform resources and components are needed to provision a three-tier architecture?
63. Where can Terraform execution logs be stored besides S3? Distinguish logs from state (source says logs).
64. Describe a virtual machine you provisioned using Terraform.
65. Where does your organization execute Terraform code: locally, on a dedicated server or in CI?

### Advanced

1. How do you recover a corrupted remote state file? Include deleted remote state and preventive controls.
2. Why might Terraform state not appear in the configured Azure Storage backend?
3. How do you protect secrets in Terraform configuration, plans and state?
4. How do you secure Terraform state and isolate environments?
5. How do you reconstruct deleted Terraform state when no remote backend or backup exists?
6. What happens if an instance is manually deleted when local and remote Terraform state copies exist, and how do you reconcile safely?
7. How do you configure S3 lifecycle retention for Terraform state versions without expiring active state?
8. How do you restructure a growing Terraform codebase to improve maintainability and performance? How do you refactor a Terraform monorepo with hundreds of state files into modules without downtime?
9. What happens to Terraform state when resource creation or provisioning fails partway through an apply?
10. Explain Terraform dependency graph building.
11. How do you organize shared Terraform modules and separate dev, QA and production environments?
12. What happens when the middle element of a list used with count is removed, and how can for_each prevent unwanted replacement?
13. How do circular dependencies arise in Terraform dependency graphs and how do you resolve them?
14. How do you isolate resource ownership when multiple Terraform teams deploy into one AWS account?
15. How do you evaluate a module change that proposes resource replacement and determine whether an in-place update is possible?
16. How do you remove resources from Terraform management without destroying them? How do you retain a provisioned resource when removing its configuration from Terraform?
17. How do you onboard a large manually provisioned production infrastructure into Terraform without unintended changes?
18. How do you provision infrastructure for ML model deployment using Terraform?
19. How do you minimize downtime during Terraform resource replacement?
20. How do you implement policy-as-code using Sentinel or OPA?
21. How do you prevent accidental or unauthorized Terraform destruction?
22. How do you promote an RDS read replica to a primary instance using Terraform? Explain the parameter or code change needed for promotion.
23. How do you recover from unexpected changes after terraform apply? Explain rollback after problematic changes.
24. Design blue-green deployment and rollback on Azure using Terraform and pipelines.
25. How do you optimize a Terraform pipeline that takes more than 25 minutes?
26. How do you change an S3 bucket name managed by Terraform without losing its contents?
27. Why might Terraform apply attempt to recreate all existing resources and how do you recover safely?
28. How do you manage cross-region deployments with Terraform in a multicloud environment?
