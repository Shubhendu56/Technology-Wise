# DevOps Interview Questions

## AWS

### Beginner

1. Does S3 require a VPC?
2. How do public and private subnets differ, and how can a private subnet reach the internet?
3. Compare Elastic IP and automatically assigned public IP.
4. Compare NAT Gateway and Internet Gateway. Explain NAT source address translation; NAT is not a substitute for security controls.
5. Explain the difference between a subnet and a network ACL.
6. What is a DNS MX record and what does it contain?
7. Compare Redis and Memcached.
8. Compare AMIs and EBS snapshots.
9. What is EC2 user data?
10. Explain AWS Availability Zones and their physical isolation.
11. What is the difference between NACL and Security Group?
12. Compare Spot and Reserved Instances.
13. What are the default inbound and outbound rules of a newly created AWS security group?
14. What is Amazon Athena and when would you use it?
15. Compare CloudWatch and CloudFormation.
16. What are the ways to sign in to an AWS account?
17. Which AWS services have you used in your projects?
18. What are common CloudWatch use cases?
19. Compare an AWS Transit Gateway with a VPC itself, rather than VPC peering.

### Intermediate

1. Can a NAT Gateway be created in a private subnet?
2. Compare public and private hosted zones.
3. How do you configure a highly available VPC?
4. Compare NAT Gateway and NAT instance.
5. Compare interface and gateway VPC endpoints.
6. How do you configure a third-party domain in Route 53? Define Route 53 and explain configuration.
7. How does VPC peering work?
8. How do you use VPC Flow Logs and CloudWatch or S3 logs to investigate a specific IP?
9. Explain AWS Direct Connect and its use cases.
10. What is AWS Storage Gateway?
11. Can a VPC have multiple CIDR blocks?
12. How do you configure API Gateway? Discuss deployment timeout troubleshooting and the API gateway used.
13. How do you securely access an RDS database in a private subnet? Exclude NAT gateways, NAT instances and bastion hosts in this scenario.
14. How do you configure DNS failover when an endpoint becomes unreachable?
15. When would you attach an additional network interface to an EC2 instance?
16. How do you securely access S3 from EC2 using an instance role and a VPC endpoint? Clarify that S3 is not deployed inside an EC2 subnet. Include uploading files generated daily by an EC2 script.
17. How do you patch EC2 instances in private subnets without exposing them publicly?
18. How does Route 53 latency-based routing work?
19. Compare Transit Gateway and VPC peering.
20. Compare DNS A and CNAME records.
21. Compare VPC endpoints, internet gateways, transit gateways and virtual private gateways.
22. How many NAT gateways are needed for two public and two private subnets, considering availability and cost?
23. How does DNS TTL affect caching and record changes?
24. How do you determine the maximum number of subnets allowed in an AWS VPC?
25. Compare AWS VPCs and Google Cloud VPCs.
26. Compare REST and WebSocket APIs in API Gateway.
27. Which default components are created with a new non-default VPC?
28. How do you associate route tables with public and private subnets?
29. Compare RDS Multi-AZ standby instances and read replicas.
30. How does RDS Proxy solve database connection pooling problems?
31. How do you connect a backend container on EC2 to a private RDS database?
32. What best practices do you follow when provisioning EC2, RDS and MongoDB infrastructure?
33. How do you select an RDS instance size and storage configuration based on workload requirements?
34. How do you grant a developer read-only access to an RDS database?
35. How do you respond to RDS storage utilization reaching 95% and prevent recurrence?
36. Compare Amazon Aurora and conventional RDS engines, including automatic backups.
37. How do you scale an RDS database vertically and horizontally?
38. How do you transfer EC2 logs to S3?
39. Explain S3 lifecycle policies and versioning.
40. What is the difference between EBS and EFS?
41. Explain S3 cross-region replication (CRR).
42. How do you automate AWS backups and retain backup logs?
43. How do you encrypt an EBS volume?
44. Compare S3 object storage and EBS block storage.
45. How do you restore an EBS snapshot to a volume and attach it to another EC2 instance?
46. How do you serve a static S3 website through CloudFront without making the bucket public?
47. Compare EBS-backed and instance-store-backed EC2 instances.
48. Compare Amazon S3 storage classes and their use cases.
49. Explain ECS, EKS and Fargate. Compare Fargate with EKS worker nodes.
50. What event sources can trigger AWS Lambda?
51. How do you partition EC2 storage for an application and its observability stack? Explain partitioning steps and AWS tools.
52. Compare Lambda and Step Functions and explain how they work together.
53. Explain Auto Scaling policy types and target tracking.
54. How do you migrate an EC2 instance between AWS regions?
55. How do you configure ECS using EC2 capacity?
56. What types of EKS node groups are available? Define node group.
57. What prerequisites are needed to create an EKS cluster with worker nodes?
58. How do you troubleshoot an inaccessible web application when EC2 is running?
59. What are Lambda execution limits and how do Lambda container images work?
60. What is an EC2 instance profile?
61. How do you schedule Auto Scaling for predictable daily peak traffic?
62. What is EC2 Image Builder?
63. How do you select EC2 instance families for a workload? How do you select and provision an appropriately sized EC2 development instance?
64. How do you access EC2 without password authentication?
65. How do you share a KMS-encrypted AMI across AWS accounts?
66. How do you troubleshoot an EC2 instance without internet connectivity?
67. How do Lambda retries and failure handling differ by invocation type?
68. How do you run a container on an ECS cluster?
69. How do you install a package on an EC2 instance when SSH is unavailable?
70. How do you troubleshoot missing CloudWatch logs from a Lambda function?
71. When should you choose EC2 instead of Lambda?
72. How do you recover access to an EC2 instance after losing its PEM private key?
73. Compare ECS tasks and services.
74. How does ECS service auto scaling work?
75. Can an Auto Scaling group and its load balancer reside in different AWS regions?
76. How do you configure ECR lifecycle policies to remove old or untagged images?
77. How do you monitor load balancer target health? Explain target health probes in an Auto Scaling context.
78. How do you configure CloudFront?
79. Compare active-active and active-passive architectures.
80. How does weighted load balancer routing work?
81. How does global server load balancing work?
82. How do you reduce latency for international users of an application hosted in India?
83. How do you troubleshoot a load balancer that does not accept HTTPS requests?
84. How do you implement AWS cost optimization?
85. Compare ALB and NLB and explain when to choose each. Discuss ACM certificates, routing and security groups.
86. How do ALB sticky sessions work? Troubleshoot load-balancer sticky-session failures.
87. What is connection draining or target deregistration delay?
88. Compare AWS Config and CloudTrail.
89. How do you route different URL paths to different application targets? Discuss whether multiple load balancers can serve different subpages.
90. What is the purpose of appspec.yml in AWS CodeDeploy?
91. How do you configure application environment variables in AWS services?
92. What are CloudWatch log groups and log streams?
93. How do you publish a custom CloudWatch metric?
94. How do you build a CI/CD pipeline using CodeBuild, CodeDeploy and CodePipeline?
95. How do you investigate an unexpected spike in AWS billing?
96. What is AWS AppConfig and how is it used? Discuss configuration storage for a migrated monolith.
97. How does HTTP-to-HTTPS redirection work, and where must a valid TLS certificate be configured?
98. Can an S3 bucket be accessed from another AWS region? The source region us-south-1 is not a standard AWS region identifier.
99. Which AWS filesystem would you choose when migrating a monolith that uses local filesystem storage?
100. Explain all AWS Elastic Load Balancing types and their use cases.
101. Which metrics monitor EC2 CPU and memory, and how do you collect them?
102. How do you set up networking in an AWS VPC? Include services required to expose an EC2 application to the internet.
103. Where should an RDS database be deployed within a VPC?
104. How can a user obtain authorized access to an S3 bucket?
105. How do you connect AWS databases, EC2, EKS and ECS services, including using ECS Exec?
106. How do you create Lambda functions and package and deploy artifacts?
107. Can AMI metadata be recovered from an EBS snapshot, and what limitations apply?
108. Describe what you implemented using Lambda and API Gateway in your project.
109. Can an AWS CodeBuild buildspec be reused? Explain the context and constraints (source mentions Terraform).
110. Describe how you deploy applications on AWS, including supporting services used with EKS.

### Advanced

1. How do users access applications deployed in private subnets?
2. How does traffic flow from Route 53 to backend pods?
3. How do you migrate an application from a public EC2 instance to private subnets with HTTPS and high availability? How do you migrate an EC2 application from public to private subnets without downtime and with a rollback plan?
4. How would you connect an AWS VPC to an IBM Cloud VPC?
5. How do you resolve subnet IP exhaustion and maintain connectivity to existing instances? Can an existing subnet CIDR be extended, and can instances in a new subnet communicate with old instances?
6. How do you configure Transit Gateway attachments and VPC route tables? Explain attachment subnet selection and CIDR routing.
7. How do you isolate traffic between VPCs attached to Transit Gateway?
8. How can overlapping VPC CIDRs communicate without Transit Gateway?
9. How do you allow VPC A to initiate connections to VPC B while preventing B from initiating connections to A?
10. How do you troubleshoot RDS performance issues?
11. How would you restrict an RDS database to one concurrent user session?
12. How do you perform an RDS major engine version upgrade? Discuss MySQL major-version upgrade; source version 7.0 is questionable.
13. How do you optimize costs specifically for ECS, RDS and ElastiCache?
14. How do you configure a cross-region RDS read replica between India and London?
15. How do you migrate an RDS database with minimal downtime? Explain ongoing data synchronization during migration.
16. How do you migrate an on-premises PostgreSQL database to the cloud?
17. How do you verify data loss during database failback?
18. How do you promote a cross-region RDS read replica during regional failure while controlling standby costs?
19. How do you preserve transaction consistency and handle in-flight writes during database failover?
20. Why might an IAM administrator be denied S3 access?
21. How do you inventory EC2 instances and attached EBS volumes across 50–60 AWS accounts?
22. When would you host a frontend on S3 and CloudFront instead of EKS?
23. Design an event-driven data ingestion architecture using S3, Lambda and SNS.
24. How do you protect backups against simultaneous regional and multi-cloud outages?
25. How do you accelerate large S3 uploads and verify uploaded parts after an interrupted multipart upload?
26. How do you configure Auto Scaling based on memory and disk utilization?
27. How do you roll out a new AMI using an Auto Scaling group launch template?
28. How do you handle slow EC2 initialization and premature replacement during Auto Scaling?
29. How do you design a serverless application using AWS Lambda? Give a real-world Lambda use case.
30. How do you shift traffic between EKS clusters in different regions during an outage?
31. How do you optimize AWS Lambda cold starts?
32. How do you transfer payloads between Lambda functions in different AWS accounts?
33. How do you diagnose an unreachable EC2 instance after ruling out security groups?
34. How do you troubleshoot intermittent external API connectivity from a Lambda payment application while preventing duplicate payments?
35. Explain a highly available three-tier architecture in AWS. Include security protocols for each tier.
36. Design a two-tier application architecture in AWS.
37. How do you design disaster recovery with RTO, RPO, failover and traffic redirection?
38. Explain AWS Elastic Disaster Recovery architecture, failover and failback.
39. How do you recover application traffic when a region hosting an AWS load balancer fails?
40. How do you securely access multiple AWS accounts without access keys?
41. How do you troubleshoot SQS processing slowness?
42. How do you configure cross-account AWS resource access and network connectivity? Scenario: connect 200 EC2 instances across ten accounts.
43. How do AWS landing zones, Control Tower, guardrails and service control policies work together?
44. How would you design a highly available application for Black Friday traffic?
45. How do you connect on-premises infrastructure to AWS for secure file transfers?
46. How do you control AWS costs for ML training and inference workloads?
47. How do you migrate an on-premises application to AWS?
48. Automate EC2 log delivery to S3 and send a CloudWatch CPU alarm notification.
49. Design availability, scalability and security for a trading application onboarded to AWS.
50. Design a highly available, fault-tolerant AWS system, including ECS on Fargate or EKS.

## Terraform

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

## Jenkins

### Beginner

1. What is a webhook, and how is it used in CI/CD?
2. Compare declarative and scripted Jenkins pipelines.
3. What is a publisher in Jenkins?
4. What is Jenkins Blue Ocean?
5. What is Jenkins?

### Intermediate

1. Explain your end-to-end Jenkins CI/CD pipeline.
2. How do you configure branch-specific deployments? Explain setting up a GitHub multibranch pipeline.
3. How do you configure a Jenkins multibranch pipeline, and why choose it over a normal SCM pipeline?
4. Write a declarative Jenkins pipeline and explain agent, environment and post blocks. Explain the agent and detailed CI/CD stages.
5. What are the different ways to trigger a Jenkins pipeline?
6. Write a Jenkins checkout stage using Git credentials.
7. How do you define, share and reference variables in Jenkins pipelines?
8. How do you automatically trigger a downstream Jenkins pipeline after an upstream pipeline completes?
9. How do you implement conditional or dynamic Jenkinsfile stages based on environment variables?
10. How do you configure a new Jenkins installation to connect to GitHub, including credentials and webhooks?
11. How do you run pipeline stages in parallel? Write a parallel Jenkins pipeline example.
12. How do you supply environment-specific tfvars securely to a Jenkins pipeline? Discuss whether tfvars should be committed.
13. How do you schedule a Jenkins pipeline for a specific branch?
14. How do you implement manual approval gates before production deployment? How do you handle a production pipeline blocked by missing approvals when approvers are unavailable?
15. Design a CI/CD pipeline for a Node.js application. Justify CI/CD tool selection.
16. What happens if the fifth stage of a Jenkinsfile contains a syntax error? Distinguish parse-time and runtime errors.
17. Compare continuous integration, continuous delivery and continuous deployment.
18. At which pipeline stage should artifacts be published to Nexus or Artifactory, and why?
19. How do you integrate automated tests into CI/CD pipelines?
20. How do you design reusable Jenkins pipelines for ten frontend and ten backend microservices?
21. How do you troubleshoot a Jenkins pipeline that fails to push a Docker image to a registry?
22. When should you use one parameterized pipeline versus separate pipelines for three environments?
23. How do you automate provisioning of the deployment platform as part of CI/CD?
24. How do you configure a Jenkins pipeline for a Flask application?
25. Compare AWS CodePipeline and Jenkins and explain when to choose each.
26. How do you integrate feature toggles into deployment pipelines?
27. What are Jenkins executors, and how do they work?
28. What are the advantages and drawbacks of using Kubernetes pods as Jenkins agents?
29. How do you implement dependency and build caching in Jenkins?
30. How do you move build execution between Jenkins agents without losing required artifacts?
31. What are Jenkins shared libraries? Explain library structure, definition and invocation.
32. How do you integrate quality checks into Jenkins? How do you integrate SonarQube into Jenkins?
33. How do you manage SonarQube tokens securely?
34. How do you grant users view-only access to selected Jenkins jobs?
35. What are the tradeoffs of a standalone Jenkins server setup?
36. How do you deploy a Python application to AWS using Jenkins?
37. Which Jenkins plugins support AWS-based CI/CD and what are their roles?
38. Compare Jenkins and GitHub Actions.
39. How do you create a new Jenkins job by copying an existing job?
40. How do you establish connectivity and authentication between Jenkins and Kubernetes?
41. How do you integrate Jenkins monitoring with Nagios?

### Advanced

1. How do you troubleshoot a Jenkins pipeline that runs but does not build?
2. How would you reduce a Jenkins pipeline runtime from one hour to twenty minutes?
3. How do you troubleshoot intermittent kubectl apply timeouts during Jenkins deployment to EKS?
4. How do you diagnose memory issues in a Jenkins pipeline?
5. How do you investigate a pipeline that fails only on Tuesdays without code changes?
6. How do you manage CI/CD pipelines consistently across multiple cloud environments?
7. How do you trigger a Jenkins pipeline only after a specified number of commits have been pushed?
8. How do you design a CI/CD pipeline for both cloud and on-premises deployments?
9. How do you troubleshoot a Jenkins deployment that succeeds in development but fails in production?
10. How do you manage concurrent Jenkins builds without degrading performance?
11. How do you implement automatic rollback in CI/CD?
12. How do you troubleshoot a stuck Jenkins job?
13. How do you back up Jenkins jobs, configuration and authentication data?
14. How do you troubleshoot intermittent Jenkins artifact upload failures?
15. How do you troubleshoot and restore a failed Jenkins controller?

## Docker

### Beginner

1. What is the difference between CMD and ENTRYPOINT?
2. What is the difference between COPY and RUN?
3. Compare Dockerfile COPY and ADD.
4. Which registry does docker pull use by default, and how do you pull from a private registry?
5. Compare a Docker image and a container.
6. How do you remove Docker containers and images?
7. What is the difference between Docker and Kubernetes?
8. Compare virtual machines and Docker containers, including kernel sharing.
9. Compare docker run and docker exec.
10. Which Docker commands list running and stopped containers?
11. What is the purpose of Docker?

### Intermediate

1. Write a three-stage Dockerfile. Include basic Dockerfile instructions and reasons for multistage builds.
2. How are Docker image layers created?
3. What happens when multiple CMD or ENTRYPOINT instructions are defined?
4. How do you pass environment variables during Docker builds?
5. How do you build, tag and push an image to Docker Hub?
6. How do you manage container images during CI?
7. How do you reduce Docker image size? How do you optimize container images for fast cold starts?
8. How do you troubleshoot Docker image build failures?
9. How do you manage image versions and tags in Amazon ECR?
10. Write a Dockerfile for a Java application.
11. What happens when the application listening port differs from the Dockerfile EXPOSE port or published host port?
12. What is a Docker base image and when can FROM scratch be used?
13. How do you build, authenticate and push a Docker image to Azure Container Registry?
14. How do you create a non-root user in a Dockerfile and run the application as that user?
15. Explain Docker storage drivers.
16. Explain Docker network types and how to isolate communication between containers. What is the default Docker network when running a standalone container?
17. How do you publish a Tomcat container port 8080 on host port 9090?
18. Compare Docker volumes and explain safe use of docker prune. How do you investigate and reclaim excessive Docker disk usage without deleting required data?
19. Can Docker run inside a container? Compare Docker-in-Docker and socket mounting.
20. How do you troubleshoot packet loss inside a container when the application is accessible externally?
21. Compare Docker bind mounts and managed volumes.
22. Explain Linux cgroups and namespaces in Docker. Source term C name is ambiguous; clarify whether cgroups is intended.
23. What is Docker Compose and how do you use it for multi-container applications? Compare Docker and Docker Compose.
24. Which alternative container registries can you use when Docker Hub access fails, and how do you authenticate and push?
25. How do you containerize a legacy monolithic application?
26. How does Docker Compose depends_on work and how do you account for service readiness?
27. How do you retrieve Docker container logs?
28. Explain Docker architecture, including client, daemon and container runtime.
29. How do you roll back a failed standalone Docker container deployment?
30. How do you stream logs from a specific path inside a Docker container to S3?
31. What does privileged mode in Docker do, and what risks does it introduce?

### Advanced

1. What happens to intermediate images in a multi-stage build?
2. How do you scan Docker images during build and at registry level?
3. How do you configure Docker build caching and explain what happens to layers 6–10 when layer 5 changes?
4. Why might a container exit immediately in production even though the application works locally?

## Kubernetes

### Beginner

1. Explain Deployment, ReplicaSet, DaemonSet and StatefulSet. Compare a ReplicaSet and a Deployment. Explicitly compare ReplicaSet and DaemonSet. Explicitly compare DaemonSet and StatefulSet. Explicitly compare Deployment and StatefulSet. Define a Deployment. Name default DaemonSets in a typical cluster.
2. Compare PersistentVolumes and PersistentVolumeClaims.
3. Compare a pod and a container.
4. Compare a standalone Pod and a Deployment.
5. Explain Kubernetes control plane components. Explain worker components as well as control plane components and their uses. Explain controller manager responsibilities. Discuss creating clusters with Terraform.
6. Compare ClusterRole and ClusterRoleBinding.
7. Compare labels and annotations.
8. Explain Kubernetes Service types.
9. What are Kubernetes namespaces? Describe the namespace count in your project.
10. What is a ConfigMap?
11. Compare Kubernetes control plane and data plane.
12. Compare Kubernetes ConfigMaps and Secrets.
13. What is defined in a Helm values.yaml file?
14. What is a Kubernetes Service and why is it used?
15. What is a Kubernetes PersistentVolume?
16. Compare PersistentVolume and PersistentVolumeClaim in Kubernetes.
17. Which basic kubectl commands do you use daily?
18. What is a Kubernetes pod?

### Intermediate

1. What is the purpose of CNI?
2. How do you implement Kubernetes network policies?
3. How does Kubernetes service discovery work?
4. What are the roles of CoreDNS, kube-proxy and the scheduler? Explicitly compare CoreDNS and kube-proxy.
5. How do you verify that network policies are enforced by the cluster networking implementation?
6. Write microservice Deployment, Service and Ingress manifests.
7. How do you implement canary deployments in Kubernetes? How do you route 10% of traffic to a canary and evaluate its health before promotion? Include real-time monitoring and rollback.
8. How is traffic load-balanced across multiple pods?
9. How do you isolate communication between namespaces using NetworkPolicy? How do you securely enable communication between pods in different namespaces?
10. How does pod-to-pod communication work? How do you troubleshoot communication failure between two healthy pods when logs and events show no errors? Explain internal traffic routing.
11. What is a service mesh and how does it work?
12. What is Calico and how does it support Kubernetes networking?
13. How do you install and configure an Ingress controller?
14. Compare HTTP, TCP, exec and gRPC Kubernetes probes.
15. How do reverse proxies, load balancers, DNS and ingress work together to expose a three-tier application? Trace the request to the application pod.
16. How do you troubleshoot a healthy running pod that receives no user traffic?
17. Compare Ingress resources and Ingress controllers. Define Kubernetes Ingress.
18. How do you configure TLS certificates in an Ingress manifest?
19. How do you evaluate alternatives to ingress-nginx when planning a migration?
20. How do you design an Istio installation for a Kubernetes cluster?
21. Write a one-replica httpd:alpine Deployment with an exec readiness probe running stat /tmp/ready, initial delay 10 seconds and period 5 seconds.
22. When is Istio justified compared with simpler alternatives?
23. Compare Calico and AWS VPC CNI, including pod IP allocation and CIDR usage.
24. Compare Kubernetes Ingress and Gateway API.
25. Compare stateful and stateless workloads and explain how stateless applications manage data.
26. What is the Container Storage Interface (CSI)?
27. Compare static and dynamic persistent storage provisioning.
28. What name does a replacement StatefulSet pod receive when mongo-0 fails?
29. How does automatic persistent volume expansion work?
30. What is a StorageClass and how does it support dynamic provisioning?
31. Why would you deploy RabbitMQ as a StatefulSet rather than a Deployment? Why use a StatefulSet instead of a Deployment with a PVC for MySQL?
32. How do you troubleshoot a Pending pod caused by disk pressure or storage constraints?
33. How do you handle a cluster upgrade blocked by an incompatible storage plugin?
34. How do you troubleshoot a PVC stuck in Pending?
35. Why should direct writes to etcd be avoided in Kubernetes?
36. What are Kubernetes persistent volume access modes and when do you use each?
37. How do you schedule a stateful application on a specified Kubernetes node?
38. Does a StatefulSet guarantee that a replacement pod runs on the same node?
39. What limitations arise when using EBS volumes with EKS?
40. What type of database is etcd and why does Kubernetes use it?
41. How do you deploy MongoDB on EKS with persistent storage and availability?
42. What are node affinity and pod affinity? Include node anti-affinity.
43. Explain taints and tolerations. Explain why workers are tainted and how to prevent scheduling on a selected node.
44. Explain HPA and Cluster Autoscaler. Explain how to configure Cluster Autoscaler.
45. How do you limit resource usage at namespace level? Include storage quotas for five application teams.
46. How do you troubleshoot an HPA that suddenly stops scaling?
47. How do you identify and safely remove orphaned Kubernetes resources?
48. Which metrics can trigger HPA scaling?
49. Can workloads run on a Kubernetes control plane node, and what controls scheduling? Why are application pods normally not scheduled on control-plane nodes?
50. On a node with 8 vCPU and 32 GB RAM, how many pods requesting 2 vCPU and 10 GB RAM each can be scheduled, assuming no other reservations and a maximum of four replicas?
51. When should you use Vertical Pod Autoscaler?
52. Write an HPA manifest and explain its prerequisites.
53. How do you schedule recurring workloads using Kubernetes CronJobs?
54. What is CPU throttling in Kubernetes and how do you identify it?
55. How does Karpenter provision and consolidate worker nodes based on workload requirements? How do you provision Karpenter and configure node pools and resource constraints?
56. How do you troubleshoot scheduling failure due to insufficient memory?
57. How do you migrate workloads between GKE node pools safely?
58. Explain Kubernetes Guaranteed, Burstable and BestEffort QoS classes.
59. What is a PodDisruptionBudget?
60. Explain Helm chart folder structure. Describe chart contents and integration in your project. Define Helm chart.
61. How do you troubleshoot a pod stuck in Pending state?
62. How do you troubleshoot mismatched pod labels and selectors?
63. What Helm commands do you use to install or upgrade an application?
64. What is the purpose of Helm template, install and _helpers.tpl? How do you render Helm manifests and inspect the generated output?
65. Can a single running container belong to two pods?
66. What are init containers and when should you use them?
67. What happens internally when kubectl get pods runs?
68. How do you retrieve logs from a previous container instance after a restart?
69. How do you diagnose a failed Kubernetes manifest submission?
70. How do you troubleshoot failing liveness and readiness probes?
71. What is the pause container and what happens if it is removed?
72. How do you apply a Kubernetes manifest from standard input without saving a YAML file?
73. How do you deploy three images from ECR or ACR into Kubernetes using manifests?
74. Write a Deployment manifest for two Nginx replicas.
75. How do container restart policies work in Kubernetes?
76. Write a Deployment for nginx:1.25 with three replicas, container port 80 and app=web labels, and expose it through a NodePort Service with service port 8080.
77. What is the role of a container runtime in Kubernetes and how do you choose one?
78. How do you deploy one Tomcat pod on each eligible worker node?
79. Compare a Kubernetes Service and a Deployment.
80. When should multiple containers run in a single pod?
81. What happens to existing workloads and new deployments if control plane to worker connectivity fails?
82. How do you add labels and annotations to an existing pod using kubectl?
83. How do you list pods running on a particular node using kubectl?
84. Compare ReplicaSet and ReplicationController.
85. What happens when a liveness probe succeeds but a readiness probe fails?
86. How do you recover when a Kubernetes rollback itself fails?
87. Why do Deployment pod names contain a ReplicaSet hash and a generated suffix?
88. Which Kubernetes components typically run outside pods?
89. Compare init containers and sidecar containers.
90. What production-readiness settings should be included in a pod specification?
91. How do you troubleshoot CrashLoopBackOff?
92. How do you troubleshoot ImagePullBackOff?
93. How do you configure RBAC in EKS?
94. Explain rolling updates, maxSurge and maxUnavailable. Explain how rolling updates reduce deployment downtime.
95. How does Kubernetes API endpoint authentication work?
96. What happens internally when kubectl apply is executed?
97. How do you expose an application internally without NodePort or LoadBalancer?
98. How do you troubleshoot a node that cannot join a Kubernetes cluster?
99. How do you implement A/B testing for Kubernetes workloads?
100. How do you configure a stable external IP for a Kubernetes Service?
101. Compare Role and RoleBinding and configure namespace-scoped read-only access.
102. Compare Docker Swarm and Kubernetes for a three-tier application.
103. When would you choose on-premises Kubernetes rather than managed EKS?
104. When would you choose a NodePort Service instead of a LoadBalancer Service?
105. What is an OpenShift image pull secret?
106. What happens when targetPort is omitted from a Service?
107. How do you securely access a private EKS API endpoint using kubectl?
108. How do you bind Kubernetes RBAC permissions to a ServiceAccount?
109. Explain ExternalName and headless Services and their use cases.
110. What is a kubeconfig context and how do you switch between clusters?
111. How do Kubernetes resource requests and limits ensure pods receive appropriate resources? (Original assessment wording is ambiguous.)
112. What happens to stored database data when a database pod fails, with and without persistent storage?
113. How do you create and manage Kubernetes clusters across multiple regions? Include zero-downtime upgrades across regions.
114. Which command accesses a running pod, and how do you define or create a Kubernetes object?
115. Compare rolling, blue-green and canary deployments. Which would you choose for a mission-critical application and why? Explain redeployment without downtime.
116. Describe Kubernetes or EKS issues you encountered and how you resolved them.

### Advanced

1. How do you troubleshoot slow Ingress traffic?
2. How do you implement blue-green deployments? How do you implement blue-green deployments in the same namespace and switch traffic using Service selectors?
3. How do you troubleshoot a canary deployment when half of requests return HTTP 502?
4. How do you isolate HTTP 403 errors affecting external users but not internal users?
5. During a two-replica rollout, one replacement pod is healthy and the other enters CrashLoopBackOff. Which endpoints receive traffic and why?
6. How do you troubleshoot HTTP 404 from an application gateway when backend services are healthy?
7. How do you troubleshoot an AKS application across ingress, application and infrastructure layers when logs are incomplete?
8. How does Istio traffic mirroring work?
9. How do you design multi-region Gateway API routing and avoid conflicting routing decisions?
10. How do you isolate resource consumption, networking and upgrade cycles in a multi-tenant Kubernetes platform?
11. How do you troubleshoot HTTP 504 Gateway Timeout errors in a containerized application?
12. How do you size and choose the number of service mesh control planes and data planes?
13. How do multiple pods share persistent storage across nodes?
14. How do you back up a Kubernetes cluster and restore etcd onto a replacement control plane? How do you back up Kubernetes workloads and persistent data?
15. Compare rolling updates for Deployments and StatefulSets.
16. How do you respond to an etcd outage in managed EKS?
17. How do you plan disaster recovery for stateful container workloads? Include Kubernetes disaster recovery management.
18. How does HPA work with StatefulSets and application-level metrics?
19. How can a newly scaled StatefulSet replica serve requests when its PVC is initially empty?
20. How do you design a stateful Kubernetes platform to survive an availability zone failure without data loss?
21. How does elevated etcd latency affect the API server, scheduler and controllers?
22. What happens when a Deployment sharing one PVC scales from one to three replicas?
23. Explain Custom Resources and CRDs.
24. How do you configure pod memory requests and limits and troubleshoot memory pressure or OOMKilled?
25. How would you configure CPU-based scaling at 70% utilization, distinguishing replica scaling from CPU allocation changes?
26. How do you troubleshoot a memory leak in a deployed service?
27. How do you investigate high pod CPU utilization when application logs show no errors?
28. How can a new deployment cause existing pods to fail through resource exhaustion, and how do you prevent it?
29. How can misconfigured HPA cause cascading failures and how do you prevent them?
30. Why can pods remain Pending after HPA scales a workload?
31. How do you securely inject secrets into Helm charts?
32. How does `kubectl rollout undo` work internally? How do you roll back a Deployment to a specific revision using kubectl?
33. Can a pod run with runAsNonRoot set to true and runAsUser set to 0?
34. How do you troubleshoot a database connection failure from a pod?
35. How do you troubleshoot a crashed application when you cannot exec into its pod?
36. How do you automate rollback of failed Kubernetes deployments?
37. Does a rolling restart of a single-replica Deployment cause downtime, and what determines the restart sequence?
38. How do you troubleshoot a failed or partially applied Helm release and roll it back safely?
39. How do you troubleshoot pods that cannot be evicted during a node drain?
40. Which KPIs should you validate before retiring old pods after a canary or blue-green deployment?
41. How do you investigate intermittent node-induced pod termination despite passing health probes?
42. How do you upgrade an EKS cluster without downtime? Include updating worker nodes. Include on-premises cluster upgrades and post-upgrade validation.
43. What are Kubernetes operators?
44. How do you respond to control plane or worker node failure?
45. How do you ensure high availability in Kubernetes?
46. How do you optimize AKS costs?
47. How do you coordinate startup dependencies between workloads?
48. What happens when one of three Kubernetes control plane nodes fails?
49. How do you troubleshoot an unhealthy EKS node group before deploying workloads? Include preventive steps after diagnosing an unhealthy node group.
50. How do you diagnose intermittent health check failures in AKS?
51. How do you investigate recurring ten-second latency spikes every fifteen minutes in AKS without recent code changes?
52. How do you perform zero-downtime database migrations in distributed applications?
53. How do you diagnose a NotReady worker node beyond basic kubectl checks when the other 29 nodes are healthy?
54. What prerequisites and infrastructure decisions are needed when migrating a monolith to Kubernetes microservices?
55. How do you troubleshoot a failing or terminating application pod in GKE during deployment?
56. Describe how you optimized Kubernetes deployment configurations and your role.
57. How do you troubleshoot an application inaccessible to end users despite configured Ingress?

## GitOps and Argo CD

### Beginner

1. What is the difference between desired state and actual state?

### Intermediate

1. How do you implement GitOps in a Kubernetes environment?
2. Compare push-based and pull-based GitOps deployment approaches.
3. Explain Argo CD architecture and the responsibilities of its core components.
4. Compare GitHub Actions and Argo CD and explain their complementary roles.
5. How do you create a Kustomize configuration?
6. How do you manage multiple environments using Argo CD?
7. Compare Argo CD and Flux as GitOps controllers.
8. Describe your practical experience using Argo CD and Helm.
9. How does Argo CD's pull-based deployment mechanism work?
10. How does Argo CD detect configuration drift?
11. What happens when auto-sync is disabled?
12. What happens when someone manually changes the replica count?
13. How do you implement rollback using GitOps?
14. How do self-heal and prune work?
15. How do you integrate Jenkins with Argo CD?

### Advanced

1. If Git is the source of truth, why use Argo CD rather than deploying directly from CI with Helm or kubectl?
2. How do you manage secrets securely without compromising GitOps workflows?
3. How do you scope Argo CD deployments to selected workloads, clusters or regions without updating other destinations?
4. How do you design GitOps for over 1000 clusters with drift detection, emergency hotfixes and controlled manual overrides?

## DevSecOps

### Beginner

1. What is a personal access token and how should it be secured?
2. Compare HTTP and HTTPS from a transport security perspective.
3. What is a web application firewall (WAF)?
4. What is SonarQube and why is it used?

### Intermediate

1. How have you used HashiCorp Vault for secrets management? How do you store and retrieve secrets in HashiCorp Vault, and what authentication methods and injectors are available?
2. How do you configure AWS IAM permissions for Kubernetes service accounts? How do you grant an EKS pod least-privilege access to an S3 bucket? How do you configure an EKS workload identity to access both S3 and Lambda with least privilege? Describe service account setup end to end and IAM role selection.
3. Compare IAM group policies, individual user policies, inline policies and managed policies.
4. What are IAM permissions boundaries and how do they restrict effective permissions?
5. What is an AWS IAM OIDC provider and how is it used for workload identity?
6. How do you integrate Okta for application identity and access management?
7. Compare IAM roles and policies and explain secure administrator onboarding.
8. How do you write a least-privilege IAM policy allowing only EC2 start and stop operations?
9. How do you identify IAM access keys unused for more than 90 days?
10. How do you audit and safely remediate overly permissive IAM inline policies?
11. Compare authentication and authorization.
12. How do you authenticate a Jenkins pipeline to AWS using a dedicated identity?
13. How does IAM evaluate conflicting explicit Allow and Deny statements?
14. How do you restrict an IAM user to only permitted EC2 and RDS operations?
15. How do you securely manage Kubernetes secrets? How do you encrypt Kubernetes Secrets at rest?
16. How do you securely access AWS Secrets Manager from EKS?
17. How do TLS certificates authenticate and secure communication between a client and server? Explain the TLS handshake.
18. Where should CI/CD credentials and application secrets be stored?
19. How do you pass AWS Secrets Manager secrets securely to a CI/CD pipeline?
20. How do you integrate Azure Key Vault with Jenkins or Azure Pipelines?
21. How do you manage AWS certificate renewal and respond to certificate expiration?
22. How do you issue and manage TLS certificates for multiple subdomains?
23. How do you configure Azure Key Vault access policies for CI/CD?
24. Compare AWS Secrets Manager and Systems Manager Parameter Store.
25. What are the different Kubernetes Secret types? Explain how to create a service-account token Secret when required.
26. How do you integrate CyberArk secrets management into a CI/CD pipeline?
27. What is AWS KMS and how is it used to protect cloud resources? Discuss experience with Secrets Manager as well as KMS.
28. How do you automate certificate request and conversion workflows involving CSR, CER and PFX files?
29. How do you retrieve AWS Secrets Manager secrets using Python and protect them with encryption and access controls?
30. How do you integrate SonarQube quality gates?
31. How do you configure code coverage thresholds?
32. How do you integrate SonarQube and Snyk into Azure Pipelines?
33. How do you interpret and remediate SonarQube code smells and vulnerabilities?
34. How do you scan application source code for vulnerabilities?
35. Compare code quality and code coverage and explain SonarQube default quality gates.
36. How do you harden Docker containers and images?
37. How do you remediate vulnerabilities found in Docker images?
38. How do you assess the security of third-party GitHub Actions before using them?
39. How do you verify Docker image and artifact integrity?
40. What are the tradeoffs of running SonarQube on pull requests versus every push?
41. How do you respond to a request to remove a slow code quality gate?
42. How do you enforce least privilege for CloudFormation and Terraform execution identities?
43. Which code validations should run before a commit and which should run in CI after a commit?
44. How do you maintain patched and vulnerability-scanned base images?
45. How do you enforce admission policies allowing only authorized container images?
46. What is JFrog Xray and how does it scan artifacts for vulnerabilities?
47. How do you identify, remediate and patch vulnerabilities on EC2 instances?
48. What are CVEs, and which tools identify and remediate them? Describe production CVEs you remediated and name five tools.
49. What is a web application firewall and how does it protect applications? Source also mentions AAF (Application Access Firewall); terminology unclear.
50. How do you harden an AWS load balancer and customize WAF rules?
51. How do you disable direct SSH root login securely? Specify the SSH configuration file and path.
52. How do you protect sensitive information stored in S3?
53. How do you secure Spring Boot Actuator endpoints?
54. How do you secure AWS Lambda functions?
55. Compare an Azure firewall and a network security group.
56. What is CORS and how do you securely enable cross-origin application requests?
57. Compare Azure managed identities and service principals.
58. How do you grant only one AKS workload access to an Azure storage account?
59. How do you contain and investigate a compromised EC2 instance?
60. How do you protect data on production EC2 instances?
61. Compare S3 bucket policies and access control lists.
62. How do you authenticate Jenkins securely to a container registry?
63. How do you provide an external vendor access to an AWS-hosted dashboard without requiring their own AWS account?
64. How do you restrict public access to standalone or GKE load balancers?
65. How do you protect an API Gateway endpoint?
66. How do you automate secure VM decommissioning and verify data sanitization?
67. How do you map an AWS IAM user to Kubernetes role-based access in EKS?
68. What cloud security best practices do you follow?
69. Have you deployed a security application on Kubernetes? Describe it.
70. What capabilities does an IAM role attached to EC2 grant, and how do you inspect its effective permissions?

### Advanced

1. How do you implement identity federation? Include Azure AD and AWS IAM federation.
2. How do you secure AKS and integrate Microsoft Entra ID authentication?
3. Compare long-lived IAM user credentials, GitHub Actions OIDC roles and Terraform workload identity federation.
4. How do you enforce tenant isolation at the API layer in a multi-tenant application?
5. How do AKS workloads consume Azure Key Vault secrets and handle secret rotation?
6. How do you privately integrate a MySQL workload with Azure Key Vault without public traffic?
7. How do you respond when a developer accidentally commits AWS credentials to Git? How do you detect and remediate hardcoded passwords committed to a repository through CI security controls?
8. How do you rotate Azure Key Vault secrets and PFX certificates used by Application Gateway and AKS ingress?
9. How do you implement dynamic secret rotation in Azure DevOps pipelines?
10. How do you respond when credentials appear in CI/CD pipeline logs?
11. How do you troubleshoot secret retrieval when a pod hosting Vault is unavailable?
12. How do you design an end-to-end DevSecOps pipeline? How do you integrate security checks into CI pipelines? Include fintech PCI-DSS and security tool integrations.
13. How do you scan container images throughout CI/CD?
14. How do you sign Helm charts?
15. How do you enforce infrastructure security policy to prevent Terraform from applying an unrestricted security group rule?
16. How do you enforce Azure tag and location policies using Terraform at scale?
17. How do you harden Kubernetes control plane components?
18. How do you implement runtime threat detection using Falco or Sysdig?
19. How do you enforce GDPR, HIPAA or PCI-DSS compliance in CI/CD?
20. How do you secure a publicly exposed API in an on-premises environment?
21. How do you secure multiple microservices and their backend API communications?
22. How do you protect a cloud web application against OWASP Top 10 risks?
23. Do security groups, WAF and DDoS protection alone stop malicious bots? What additional controls are needed?
24. How do you mitigate a production application vulnerability when a permanent fix will take months? Include immediate production mitigation, a Python application with a six-month fix timeline, and applicable standards.
25. How do you configure Azure Application Gateway with WAF for a sensitive banking application?
26. How do you contain and remediate malware in a client environment and rebuild securely?
27. How do you prevent unauthorized provisioning or misuse of AWS ML services?
28. How do you apply repository security policies programmatically using the Azure DevOps REST API?
29. How do you secure and audit an S3 bucket accidentally made public?
30. How do you respond when a developer accidentally makes a private subnet public?
31. How do you implement zero-trust Kubernetes networking without a service mesh?
32. What security policies should be implemented in a service mesh?

## Additional DevOps Topics

### Beginner

1. What is Ansible Tower?
2. Compare static and dynamic Ansible inventories.
3. Compare Terraform and Ansible and explain how they work together.
4. Compare Ansible and Salt (SaltStack), including practical experience.
5. What is an Ansible inventory file and how do you group hosts?
6. Compare import and include in Ansible.
7. Explain Ansible block, rescue and always; clarify the source term release_on.
8. What is a service connection and how does it differ from a connection string?
9. What is an ideal error-budget burn rate?
10. Compare IPv4 and IPv6; explain IPv4 address ranges.
11. Explain the OSI model.
12. Compare a directory and a mount point.
13. What is a process ID (PID)?
14. Compare IaaS and SaaS deployment models in your project.
15. Explain Apache Hadoop and its ecosystem.
16. What is a personal access token (PAT) in source control?
17. What is log rotation and how does a logrotate job work?
18. What is A/B testing?
19. Compare reverse and forward proxies.
20. Explain platform as a service (PaaS); source does not specify further questions.
21. What is chaos engineering?
22. Explain stdin, stdout and stderr.
23. What is CORS (Cross-Origin Resource Sharing)?
24. Compare ingress and egress traffic. Describe ingress and egress rules you configured.
25. Explain disk I/O and how to assess it.
26. What is CPU throttling?
27. What is a scraper? (Source does not specify whether it means metrics scraping or another type.)
28. What are microservices?
29. Compare deployment strategies by cost.
30. What is an iteration limit? (Source does not specify context.)
31. What is a Terraform state file interpreter? Source terminology is unclear.
32. Compare horizontal and vertical scaling.
33. What is a REST API?
34. What are the disadvantages of each Kubernetes deployment model?
35. What are the disadvantages of EBS volumes in EKS?
36. Compare stateless and stateful applications.
37. What is Azure Application Gateway and how does it handle HTTP and HTTPS encryption?
38. Explain Azure hub-and-spoke topology.
39. What is an Azure service principal? Give an example.
40. What is Azure Storage Explorer?
41. Explain Azure DevOps variable groups, environment variables and secrets.
42. Compare Terraform, CloudFormation and Azure ARM templates and justify your preference.
43. Compare scaling strategies for compute-intensive and I/O-intensive workloads in Azure.
44. Compare Azure Firewall and network security groups.
45. Compare YAML and classic build pipelines in Azure DevOps, including practical advantages.
46. Compare Azure managed identity and service principal.
47. Compare build artifacts and pipeline artifacts in Azure DevOps; when would you choose each?
48. Compare stakeholder and administrator access in Azure DevOps.
49. Explain Azure private endpoints.
50. Explain Azure ExpressRoute.
51. What are the steps to create an Azure DevOps pipeline?
52. What is the purpose of an Azure Log Analytics workspace?
53. What is PDP in Kubernetes? (Original acronym unclear; may refer to PDB.)
54. Compare Azure Application Gateway and Front Door.
55. What is Azure Boards and what components does it contain?
56. What are deployment groups in Azure DevOps?
57. What is Maven and what types of repositories does it use?
58. Explain the Maven build lifecycle.
59. Explain pre-build, build and post-build stages and when to publish artifacts to Nexus or Artifactory.
60. Explain the Maven release process.
61. What is the purpose of dependencyManagement in a Maven POM?
62. What is artifact management and which tools have you used?
63. What is JFrog Xray?
64. Compare a GitHub source repository with a JFrog artifact repository.
65. Explain pipeline types, variables, agents and parallel jobs.
66. Explain CI/CD briefly.
67. What are best practices for pipeline as code in large distributed teams?
68. What is an application pipeline?
69. What is a matrix strategy in GitHub Actions?
70. Explain the structure of a GitHub Actions workflow file.
71. What is CyberArk and how do you integrate it into CI/CD pipelines?
72. What is GitHub Actions and how does it work?
73. Explain GitLab CI rules and your GitLab experience.
74. Explain pipeline steps for Angular, Java or .NET applications.
75. What is MongoDB and how does replica-set high availability work?
76. What is Identity-Aware Proxy (IAP) in GCP?
77. Explain VPC connectivity in GCP (source wording: VPC connect).
78. What are git stash and git stash pop?
79. Compare git pull and git fetch, including their internal operations.
80. What is git cherry-pick and how do you use it?
81. Compare Git merge and rebase; explain when to use rebase, with main and feature branch examples.
82. What is Git squash?
83. What is git checkout and how is it used?
84. Explain AWS CodeCommit workflow and the purpose of appspec.yml in deployment.
85. Explain Git push and pull commands.
86. What are Git tags used for?
87. Explain types of Git branches and trunk-based development.
88. Compare git push --force-with-lease and --force.
89. What is a stale Git branch?
90. What are Git submodules and why are they used?
91. Compare git pull and git clone.
92. What is git merge?
93. Compare Python sets and lists.
94. What are the results of Python 5/2 and 5//2?
95. What is a leap second in Linux and how can it affect systems?
96. Explain the Linux boot sequence and what restarts during a reboot.
97. Explain Linux machine or process states (source wording is ambiguous).
98. What is cron and how is it used to schedule jobs? Write a cron expression for a scheduled job.
99. What is stored in /var and /opt in Linux?
100. Explain metrics, logs and traces and the tools used for each.
101. What is email signing and how is it used?
102. What is hash-based deployment? (Source does not specify the mechanism.)
103. Compare hard and symbolic links in Linux; give the command to create a symbolic link.
104. What is iptables in Linux?
105. Explain how Linux servers connect to each other.
106. What are Linux ulimits, and how do you fix a too many open files error?
107. What is the purpose of /proc in Linux?
108. What is sed used for, and how do you remove the first and last lines of a file with it?
109. What is NFS and how is it used?
110. Explain why Istio is used with ingress and how Istio traffic mirroring works.
111. Compare Python lists and tuples.
112. Explain inheritance in Python.
113. What are Python decorators?
114. What are webhooks and where have you used them?
115. What is a zombie process in Linux?
116. Compare single ampersand and double ampersand in shell scripting.
117. What is search in Python? Clarify whether re.search is intended.
118. Compare shallow copy and deep copy in Python.
119. Compare find and sed in Linux.
120. What is monkey patching in Python?
121. What are Python libraries?
122. Explain the Linux filesystem hierarchy.
123. Compare SRE and DevOps.
124. Define SLA, SLO and SLI and explain their importance.
125. Compare monitoring and observability.
126. What is an error budget and how do you use SLO-based learning and alerting?
127. Explain Prometheus, Grafana and Loki and their respective roles.
128. What is Kibana and how do you set it up?
129. What are Elasticsearch indices in Kibana?
130. Explain EFK/ELK components, log filtering and Elasticsearch indexing. Describe ELK setup and collection agents.
131. What are your strongest DevOps/SRE skills and which technologies do you want to focus on next?
132. What is Nagios and how do you integrate Jenkins with it?
133. What is DNS?
134. Compare TCP and UDP.
135. Explain HTTP request headers and HTTP methods.
136. Explain the SSL/TLS handshake.
137. Explain DNS resolution step by step on a new system without cached records.
138. Explain DNS A, AAAA, MX and CNAME records (source says AAA).
139. What is an API? Explain HTTP 501 and 504 errors. How do you debug client-reported HTTP 504 Gateway Timeout errors?
140. Explain DNS TTL, how it works and when to use it.
141. Compare HTTP and HTTPS.
142. What is a custom DNS resolver and how do you configure it?
143. Compare site-to-site VPN and ExpressRoute, including security, cost and banking-sector budget constraints.
144. What is an OpenShift pull secret?

### Intermediate

1. Which AWS or open-source services other than SageMaker can train ML models?
2. How do you monitor ML models in production?
3. How can AI improve developer productivity?
4. How do you structure Ansible roles for a three-tier application?
5. How do you deploy an application to 100 servers using Ansible?
6. Write an Ansible playbook to install Docker on nodes.
7. Describe your Ansible experience and use cases.
8. Which Ansible module ensures a package such as nginx is installed on a new server?
9. How do you install Ansible on Ubuntu and Red Hat and start services?
10. What are Ansible roles, and how do they differ from templates? What are templates used for? Explain Jinja2 templates.
11. How do you initialize a role and publish it to Ansible Galaxy?
12. How do you encrypt a playbook with Ansible Vault and execute an encrypted file? How do you store credentials securely, including alternative approaches?
13. How do you use environment variables for passwords in Ansible?
14. How do you create a MySQL dump using an Ansible playbook with encrypted data or credentials?
15. How do you shut down servers using an Ansible ad-hoc command?
16. How do you reduce execution time on RDBMS servers using Ansible?
17. How do you debug playbook errors and increase Ansible debug verbosity? Variant: a playbook times out on one of twenty hosts; what do you check? How do you view logs during playbook execution?
18. Write an Ansible playbook to install Apache on a VM.
19. How do you store variables in Ansible across different environments?
20. How do you execute a single Ansible ad-hoc command without a playbook? Give syntax.
21. Which Ansible modules have you used?
22. How do you install a patch on more than 20 servers using Ansible?
23. How do you run an Ansible playbook and what command-line options are available?
24. How do you write an Ansible playbook based on client requirements? Explain a sample. Adapt a playbook to different requirements on two VMs.
25. Which Kubernetes, Docker and Ansible commands do you use?
26. How do you execute Ansible tasks as root using privilege escalation?
27. How do you pass registered task outputs between Ansible blocks and subsequent tasks?
28. What does idempotency mean in Ansible?
29. How do you structure pre-task checks, patching tasks and post-task validation?
30. How do you organize large inventories and name groups and hosts?
31. How do you use conditionals to make roles cloud-agnostic?
32. How do you create an app registration?
33. How do you parameterize a workflow so downstream jobs know the target environment?
34. How do you implement optimistic locking in a REST update endpoint to prevent lost updates?
35. How do you measure node recovery time after failure or restart?
36. Find files larger than 1 GB using Unix commands.
37. Find the keyword ERROR in a text file using a case-insensitive search. Source wording about case sensitivity is ambiguous; explain both case-sensitive and case-insensitive searches.
38. Which command monitors disk reads and writes?
39. Given a = [0] and b = {0}, what happens when evaluating a[0] and b[0]?
40. Describe a major production incident, performance issue or Kubernetes issue you resolved, including RCA and prevention. Describe Kubernetes production issues and preventive measures.
41. Describe production system sizing, provisioning, maintenance and decommissioning.
42. How do you collect worker-node logs when installing Filebeat on the nodes is prohibited?
43. Describe Kubernetes automation you implemented and quantify the time saved.
44. Describe an application you containerized.
45. What happens to sticky-session data when a pod fails, and how can an external session store help? Discuss Redis as an external session store.
46. How do you create three users and map them to prod, task and QA groups in one task?
47. How do you include and pass parameters in a playbook?
48. How do you access a VM with only a private IP address?
49. Which web and application server metrics indicate high availability?
50. Which best practices keep systems highly available?
51. Have you provisioned RDS yourself or only managed existing instances?
52. How do you identify whether an IP address is public or private? Classify the source examples 170.90.00.9/0 and 192.90.90.88/12, noting noncanonical notation and prefix ambiguity.
53. Describe a situation where you improved reliability of a critical system.
54. Where and how do you check application performance metrics?
55. Why are distributed traces needed when logs are already available?
56. How do you set SLAs and SLOs from a business perspective and choose appropriate SLIs?
57. Which five technologies are your strongest?
58. Describe the kinds of applications you deploy and deployment tools you use.
59. How do you build and deploy only affected services in a monorepo?
60. Which metrics validate a 10% canary release before full rollout, and how do you automate rollback? Which KPIs must be checked before removing old canary pods?
61. How do you handle peak web application traffic after a product launch or during Black Friday while maintaining availability?
62. How do on-premises users securely access cloud-hosted applications and code?
63. Which build tools do you use for Java applications?
64. What happens when identical PUT requests are sent twice, and when the same name is sent with a different location? Explain idempotency and the role of resource identity.
65. Write an algorithm to find the second-largest integer in an array.
66. How do you display the last ten lines of a large log file without opening it fully?
67. Which frontend and backend applications are deployed in your project?
68. How do you clone a remote repository and transfer changes between local and remote repositories?
69. How do you diagnose application slowness reported by users? Variant: e-commerce application slowness. Variant: latency increases from 5 ms to five minutes; perform urgent RCA.
70. How do you reduce excessive cloud billing for an existing application? Variant: AWS bill suddenly triples.
71. How do you connect on-premises systems to AWS to share files?
72. How do you monitor microservice health and enable Spring Boot Actuator?
73. How do you investigate high pod CPU usage when logs look normal?
74. How do you load test an application?
75. How do you integrate Okta for identity and access management?
76. How do you implement retries for failed API calls?
77. How do you handle a successful payment when order or shipping services fail?
78. Use Java streams to count duplicate colors in a list and create a map.
79. Remove duplicate colors from a list.
80. Find all pairs in an array that sum to a specified number.
81. Describe a task or tool you built from scratch.
82. What do you do in your free time?
83. How do you manage code coverage, and how does it differ from code quality?
84. How do you correct a VM clock that is behind the current time?
85. How do you extract errors from log files?
86. Can a domain have multiple aliases?
87. How do you enable communication between applications on two different domains?
88. How do you deploy ML workloads without disrupting running batch jobs?
89. How do you manage and version ML container images in Amazon ECR?
90. What happens when mvn install runs?
91. What is the difference between content and tuple in Terraform? (Original wording unclear; retained for verification.)
92. How do you collect application-level metrics for autoscaling?
93. Which metrics indicate application availability and how do you quantify the number of users affected by an outage?
94. When would you choose on-premises Kubernetes instead of EKS, and vice versa?
95. Describe the microservices in your project, including their number, names and which ones you worked on.
96. What did you learn at your previous company?
97. How many Kubernetes clusters do you manage and which add-ons have you deployed?
98. In C++, which container would you choose to avoid duplicate values: list or set, and why?
99. How do you print the last 15 lines of a file?
100. Describe operating system customizations you implemented for project requirements.
101. How do you handle a failed Apache Airflow job?
102. How do you investigate a production RDS instance reaching 95 percent utilization? Source does not specify the metric.
103. What motivates you to pursue a cloud engineer role?
104. How do you ingest JSON data and extract its keys as structured fields?
105. How do you mitigate a sudden traffic surge that makes a web application unresponsive?
106. Describe five infrastructure attack categories and their mitigations.
107. How would you rate your AWS proficiency out of five and justify it?
108. Describe the toughest implementation challenge you faced and what you learned.
109. What immediate actions do you take when /var is 90% full?
110. How do you ensure collaboration between development and operations under pressure?
111. Describe reducing deployment time and your approach.
112. Describe a rollback during a major release, what went wrong and lessons learned.
113. Describe an automation strategy that failed and your corrective action.
114. How do you ensure accountability and ownership during failures?
115. Describe a successful DevOps transformation and your role in driving change.
116. How do you automate provisioning the deployment platform to eliminate manual intervention after CI builds a package?
117. How do you decide which deployment environment is required and evaluate prerequisites through outputs for a new infrastructure project?
118. How do you grant access to a user? (Source does not specify the platform.)
119. Describe an automation initiative you contributed to in your organization.
120. How do you manage a growing Terraform codebase of thousands of lines that becomes slow over time?
121. How do you provide dashboard access to an external VPN vendor manager who has no AWS account?
122. How do you reduce latency for international users accessing an application hosted in India?
123. How do you patch a VM in a private subnet using apt update?
124. How do you perform regular patching?
125. How do you prevent Terraform deployments to one environment while allowing another?
126. How do you validate a completed blue-green deployment?
127. Check whether a string is a palindrome using a for loop.
128. Count occurrences of Hello in the string Hello World Hello.
129. Extract the full line containing the first occurrence of a pattern in a file.
130. Find files recursively modified more than five hours ago but still within today.
131. Validate an integer of at least two digits; classify divisibility by 3, 5 or both; otherwise test primality and list nontrivial divisors.
132. Validate a single uppercase alphabet input; for matching letter-number records in a file calculate min, max and sum, then delete matching lines.
133. Extract unique IP addresses and their count from a continuously updated application log.
134. How do you proactively detect issues after a new web deployment before users notice?
135. How do you decide between rollback and a hotfix during a production issue?
136. How do you diagnose RDS slowness and relieve memory pressure without resizing or downtime?
137. What checks occur after deployment to each environment before promotion to the next?
138. How do real-time multiplayer games or streaming applications handle heavy concurrent sessions with low latency?
139. How does traffic flow between two applications behind public ALBs in the same VPC, and how does cost compare with internal ALBs?
140. Should app registration precede App Service deployment? Clarify identity requirements.
141. How do you handle a failed rollback?
142. How do you investigate intermittent external API connectivity failures in a Lambda payment application while protecting payment consistency?
143. How do you investigate a failing production instance?
144. Which AWS CDK commands do you use?
145. How do you delete old or untagged ECR images?
146. How do you enforce tenant isolation at the API layer in a multitenant application?
147. How do you automate secure VM decommissioning, including data shredding?
148. How do you determine the number of service mesh control planes and data planes?
149. How are requests for new cloud resources received, reviewed and fulfilled?
150. How do you provision an EC2 instance for a developer's local deployment requirements?
151. How do you securely communicate between pods in different namespaces?
152. Why might Kubernetes be needed even when Docker volumes are available? Original question wording is uncertain.
153. How do you share custom plugins across roles?
154. How do you configure Azure Monitor alerts?
155. What types of VNet peering are available?
156. How do you evaluate Azure Application Gateway versus a network gateway for cost and functional requirements?
157. How do you analyze logs across 100 applications?
158. Which tool automates configuration management and deployment across VMs and containers?
159. Describe your experience across Dev, QA and Prod.
160. How do you pass variables and parameterize an Azure pipeline? How do you reference an output variable from a previous stage? How do you manage Terraform pipeline variables for dev, live and feature environments?
161. How do you implement centralized logging across multiple clouds and environments?
162. How do you configure workload identity federation between GitHub Actions and Google Cloud or Azure?
163. Which basic Azure services have you used or would you select?
164. Describe an end-to-end Azure deployment you implemented.
165. How do you connect a three-tier .NET application using Azure App Service, Function Apps and Service Bus?
166. Which Azure storage components have you used? Explain Azure storage types.
167. Which Azure or on-premises backup services have you used and what challenges did you encounter? Explain Azure Recovery Services vault and backup strategies.
168. How do you rotate Azure Key Vault secrets and deploy a PFX certificate to Application Gateway with AKS ingress? Which Application Gateway setting is used to upload the SSL certificate and why? Describe automation of CSR, CER and PFX certificate operations.
169. Write a sample YAML CI/CD pipeline showing its overall structure. Write an Azure pipeline structure.
170. How do you integrate Azure Key Vault with Jenkins or Azure Pipelines, including access policies? Explain authentication and network connectivity between Azure DevOps and Key Vault.
171. How would you choose between AWS and Azure?
172. How do you investigate periodic ten-second latency spikes every fifteen minutes in AKS without code changes?
173. What lessons can you learn from recent AWS and Azure outages?
174. How do you implement transaction management across two databases and ensure rollback on exceptions?
175. How do you debug intermittent health-check failures in AKS end to end?
176. How do you implement secure dynamic secret rotation in Azure DevOps pipelines?
177. How do you use Azure Application Gateway with WAF for a sensitive banking application?
178. What causes intermittent DNS resolution failures during Azure deployments?
179. How do you detect and resolve Azure Functions throttling?
180. Plan blue-green deployment with rollback on Azure using Terraform and pipelines.
181. Write Terraform code to create an Azure App Service.
182. How do you build three images, push them to Azure Container Registry and deploy to AKS using Kubernetes manifests?
183. How do you export existing Azure resources into Terraform code?
184. How do you enforce Azure Policy tag and location restrictions using Terraform at scale?
185. How do you monitor Azure VM memory and alert above 80 percent?
186. Which CI/CD, artifact storage, vulnerability scanning and registry tools would you choose for hybrid on-premises and Azure infrastructure?
187. How do you manage AWS and Azure with a single DevOps process while controlling security and cost?
188. Which cloud platforms or services other than AWS and Azure are you familiar with?
189. How do you renew an expired TLS certificate on Azure Application Gateway?
190. Is Azure Application Gateway a Layer 4 or Layer 7 service?
191. What is SCP? (Nitor source does not expand the acronym; AWS service control policy or secure copy may be intended.)
192. Why use self-hosted runners instead of default hosted runners? Explain runs-on and runner configuration. Compare Microsoft-hosted and self-hosted Azure agents.
193. Write a Terraform dynamic block skeleton for an Azure resource.
194. How do you pass a subnet ID output from a VNet module into a VM module?
195. How do you recover a deleted Azure DevOps pipeline and prevent accidental deletion?
196. Can a pod requesting 500 MB with a 4 GiB limit be scheduled in a 32 GB AKS cluster already using 30 GB? Explain scheduling, HPA and VPA.
197. How are pipeline logs stored in Azure DevOps?
198. How do you connect VMs in different Azure VNets?
199. How do you build an image and push it to Azure Container Registry?
200. Write automation to list running EC2 instances across five AWS accounts using STS.
201. Which Azure Monitor metrics do you use for Kubernetes?
202. Which Azure DevOps tools have you used and where do you publish CI pipeline output using Azure Artifacts? Define Azure Artifacts.
203. How do you enable communication between Azure subscriptions?
204. How do you retrieve, analyze and present changing data from Azure Data Factory, including pipeline automation?
205. How do you protect AKS endpoints and which AKS networking model do you use?
206. How do you block a particular domain in Azure Application Gateway?
207. Estimate the effort to write IaC and deploy an Azure App Service.
208. How do you scale an Azure SQL database when CPU exceeds 75%?
209. How do you deploy to AKS using Helm charts?
210. How do you securely store credentials in Azure Pipelines?
211. What types of Azure subscriptions are available?
212. How do you integrate SonarQube with Azure DevOps? Deploy a shared file for two customers to Kubernetes and on-premises systems.
213. How do you extract the tenth word from a file? Specify whether counting is per line or across the file.
214. How do you onboard a new project from source code to release management across Dev, QA and Prod?
215. Which Azure DevOps services would you like to learn next and why?
216. How do you route requests to healthy backend pods across three regions if one fails?
217. How do you prevent miscommunication among multilingual stakeholders in email threads?
218. What career achievement are you most satisfied with? Can simple improvements count?
219. Introduce yourself and describe your role and experience.
220. Describe infrastructure administration experience including licensing, billing, cost reduction and security.
221. Describe your hands-on Docker and Terraform deployment experience.
222. Describe your Java coding experience.
223. Describe your day-to-day DevOps tasks and Kubernetes and Terraform integration experience.
224. Describe your application and infrastructure deployment experience and primary technology stack.
225. Describe your production deployment experience and deployment frequency.
226. How do you protect data and recover backups if an entire region and multiple cloud providers experience outages?
227. What experience do you have with Kafka or other messaging systems?
228. Describe your client industry, project tools and number of pods managed.
229. Describe your team management and client proposal experience.
230. Describe a recent challenging task and how you manage pressure or competing deadlines. How do you manage team workload and expectations under tight deadlines?
231. How do you work with a technically inexperienced or difficult team member or lead?
232. What questions would you ask your interviewer?
233. Describe bare-metal servers and enterprise storage experience (HP/Dell); source gives no specific questions.
234. Describe your RDS MySQL data volume and primary/replica topology.
235. How do you handle a severity-1 incident or failed production deployment causing downtime? Explain stakeholder and team management during a failed deployment.
236. Describe introducing a new DevOps tool or practice and obtaining team buy-in.
237. Describe a cross-functional team conflict and how you resolved it.
238. How do you communicate technical issues to nontechnical stakeholders?
239. How do you mentor junior DevOps engineers while delivering projects on time?
240. Describe your experience with Docker Swarm.
241. How do you use Nexus or Artifactory to store artifacts and dependencies? Explain JFrog repository types and use cases.
242. What happens internally during a Maven build when dependencies are fetched from repositories?
243. Where is pom.xml located in a Maven project? Explain the purpose of pom.xml.
244. How do you build, test and deploy a containerized application to Kubernetes using GitHub Actions?
245. Write a YAML pipeline to test and deploy from Dev to UAT.
246. Explain the stages of a CI/CD pipeline. Explain the role of continuous integration and your end-to-end CI/CD process.
247. Describe a CI/CD pipeline you built independently.
248. Which CI/CD tools have you used?
249. How do you dynamically provision ephemeral dev/test environments through pipelines?
250. Describe your experience with Databricks pipelines.
251. Describe your team size, support versus project work, responsibilities and QA/UAT pipelines.
252. How do you ensure cost-efficient infrastructure autoscaling under heavy CI/CD workloads?
253. Where do you write and store pipeline YAML or code?
254. How do you schedule a validated pipeline for a stage or main branch?
255. How do you configure approval gates in a CD pipeline?
256. How do you monitor end-to-end SLA for a payments pipeline?
257. What do you do when a production pipeline is blocked by missing approvals and stakeholders are unavailable?
258. How do you configure job dependencies and prevent concurrent runs in GitHub Actions? Compare needs and concurrency.
259. How do you review a GitHub Actions workflow snippet for incorrect or missing steps?
260. How do you handle parallel execution in CI/CD workflows?
261. How do you deploy a Python application on AWS using a Jenkins pipeline?
262. How do you integrate automated testing into pipelines to ensure code quality?
263. Describe the types of CI/CD pipelines you have worked on.
264. Write a GitHub Actions or GitLab CI pipeline deploying three microservices in parallel.
265. Configure pipeline triggers for specific branches, excluded branches and pull requests.
266. How do you configure a manual trigger in GitHub Actions?
267. Write a GitHub Actions workflow to build and push a Docker image; explain workflow steps and AWS integration.
268. How would you respond to a developer requesting removal of slow code-quality checks from a pipeline?
269. How do you prioritize multiple critical issues during a CI/CD failure?
270. Describe detecting and responding to a pipeline security vulnerability.
271. How do you implement rollback capability in a CI/CD pipeline? Explain automatic rollback triggers and CI/CD versus Kubernetes responsibility.
272. Do you use separate pipelines for three environments or one shared pipeline? Write a Groovy build, test and deploy pipeline.
273. How does caching work in GitHub Actions?
274. Write a GitHub Actions workflow to build and test a Java Maven application, create a JAR artifact and upload it; where is the workflow stored?
275. How do you automate iOS builds in a CI/CD pipeline?
276. How do you securely manage application environment variables in CI/CD?
277. How do you respond when credentials appear in CI/CD logs?
278. How do you implement feature toggles in deployment pipelines?
279. Which policies do you enforce in CI/CD pipelines?
280. Given Customers(customer_id, customer_name) and Orders(order_id, customer_id, order_date, amount), write SQL to find customers with more than three orders in the last 90 days.
281. How do you execute a playbook on all database servers except one?
282. How do you handle database connections when a client application has no connection pooling?
283. Explain best practices for provisioning EC2, RDS and MongoDB resources, including database-specific considerations.
284. How do you reclaim storage space from a MongoDB database dump? Clarify whether the goal is compression, filtering or database compaction.
285. How do you restrict access to a database in a private subnet to authorized users?
286. How do frontend API requests reach the correct backend and database using host/path routing rather than only Kubernetes Services?
287. Is etcd a SQL or NoSQL database and why?
288. How do you horizontally and vertically scale an RDS database? Explain the steps.
289. How do you reduce Google Cloud Storage bucket costs?
290. Which Git commands do you use daily?
291. Explain your branching strategy, why it was chosen, how it supports environments, releases and hotfixes, and how you prevent merges from breaking a release branch. Explain branch-specific deployment, PR checks and approvals. Explain feature-branch triggers and developer-to-deployment workflow. What is Git and what branching strategy do you use? Include pipeline creation mechanism.
292. Which Git commands stage, commit and push a locally modified file to a remote repository?
293. What happens internally in the Git object database and index when git add runs?
294. How do you resolve merge conflicts and inspect source and target commit history? How can conflict resolution be automated safely? Discuss automatic conflict resolution and its risks.
295. How do you recover a main branch lost after a force push and safely push the recovered branch to the remote?
296. How do you remove the last two Git commits, considering whether they have been shared?
297. Which GitHub validations do you perform before and after a commit?
298. How do you extract all Git commits from the last three days?
299. How do you compare changes between two Git commits?
300. How do you undo changes from one developer among ten contributors without removing unrelated commits?
301. How does Python's GIL affect multithreaded web services and what alternatives exist?
302. How do you schedule a task every 15 minutes using Windows PowerShell and Linux cron?
303. Which Linux command changes file permissions? Explain Linux file permission types and Windows/Linux experience.
304. Which Linux command mounts a filesystem?
305. Write a script to validate an IPv4 address.
306. Where do you store a user's SSH public key to grant server access?
307. Where are password hashes stored on modern Linux?
308. Write a Python script to monitor a directory and print new filenames every minute.
309. Write a Python function returning job IDs with FAILED status from a list of job-log dictionaries.
310. Describe scripting tools you have used and an automation you implemented. Describe your most recent script.
311. How do you list and inspect Linux processes? How do you inspect processes without ps or top?
312. How do you check system load in Linux? Explain load averages, their calculation and output format.
313. Where are Linux kernel logs stored?
314. How do you terminate a running Linux process? Compare kill and kill -9; how do you determine available signals?
315. What information does the Linux top command display?
316. Write a Python script to list running EC2 instances tagged PROD.
317. Write Python code to separate strings starting with a or b, using the example abc, vca, abc, bca.
318. Write a script to monitor a directory and automatically copy new files to a remote server using SCP.
319. Write a shell script to copy /nobackup from an Ubuntu VM to another VM using SSH key authentication.
320. How do you automate AWS service backups using shell scripting and decide where to store backup logs?
321. Describe your Linux experience and installations performed.
322. Which Linux command reports the number of CPU cores?
323. How do you determine the size of a particular file in Linux?
324. Write a script accepting test.log as an argument and saving error and warning matches into separate files.
325. Describe your experience writing Groovy scripts from scratch.
326. Which source code management tools have you used?
327. How do you enforce CPU and memory limits on a Linux machine?
328. How do you disable SSH root login on a server? Specify the configuration file and path.
329. Describe Python scripting use cases and tasks you implemented.
330. Write a script to delete files older than ten days. Variant: find and delete files older than 30 days.
331. Which Spring Boot starters have you used?
332. Which serialization and deserialization frameworks have you used, and where do you register Avro schemas?
333. Which Java concurrency APIs have you used, and how do you combine responses from three APIs?
334. How can two candles be used to measure 45 minutes without cutting or measuring them? Source omits burn-duration assumptions.
335. Write a script to monitor a service, restart it on failure and log the actions.
336. Write Python code to find a missing file (source does not specify the expected filename set).
337. How do you restart an HTTP service on a Linux VM?
338. Describe whether your work is client-based or focused on deployment.
339. Write a script to count processes running under the Linux user ubuntu.
340. Write Python code to reverse a string and slice it from index 0 to 4. Variants: reverse using a for loop; reverse without loops, slicing or built-in functions.
341. Create a custom Python module that prints Hello, World.
342. Reverse the words from a given list using Python.
343. Remove the first duplicate element from a Python list.
344. How do you mount and unmount a filesystem in Linux?
345. How do you create a Linux user without SSH access?
346. Write a shell script to record names of newly created files in a directory into another file.
347. Write a script to compress logs older than 30 days and delete logs older than 90 days; schedule daily with cron.
348. Which Linux commands show CPU details, network details and traffic flows?
349. Write a Bash script for log analysis, including total line count and count of ERR matches.
350. Which Linux commands do you commonly use?
351. Why might a filesystem with 50% space usage refuse writes when df -ih shows full inode usage?
352. Write a script to rename all .txt files by appending the current date.
353. How do you identify IAM users with access keys unused for over 90 days?
354. How do you recover SSH access when locked out without root access?
355. How do you extend /opt by 50 GB using LVM without downtime?
356. Write a shell script to sum integers from 1 through 100.
357. Write a shell script accepting integer N and printing a triangular pattern of consecutive numbers, reversing each row and increasing row length by one.
358. Which SonarQube edition have you used and which application languages did you scan?
359. Write a shell script to back up logs from the last seven days and remove older logs.
360. Find the length of the longest substring without repeated characters in Python (abcabcbb -> 3, bbbbb -> 1, pwwkew -> 3).
361. Find and replace a name in a file using Bash or Python.
362. Explain Linux commands finger, comm, netstat, jq, yq, at, atq, shuf, lsblk, less, last, nc, mtr, iftop, lsof, blkid, mkfs and nice.
363. How do you check available space on a Linux mount point?
364. How do you assign and print a variable in Bash?
365. How do you monitor Linux system performance?
366. How do you diagnose a Python program failing due to memory issues?
367. Write a script to check external API reachability before sending a request.
368. Is Linux an operating system or a kernel? Explain the distinction.
369. What types of variables exist in Linux shell environments?
370. What types of alerts are available in Dynatrace?
371. How do you install and use Dynatrace OneAgent?
372. Describe a project where Docker, Grafana, Prometheus and CI/CD were critical.
373. Which monitoring agents have you deployed and for which customers?
374. Describe your alerting, logging and incident resolution experience.
375. Which observability tools and dashboards have you used or created? Include configured Grafana alerts and monitored metrics.
376. How do you configure dashboards and alerts using the four golden signals?
377. How do you implement blameless postmortems and reduce recurring critical incidents?
378. What automation have you implemented to reduce MTTR?
379. What observability capabilities are needed for an application, including monitoring, alerting, logging and remediation?
380. What proactive monitoring solutions have you implemented?
381. Which metrics do you monitor using Prometheus?
382. How do you integrate Grafana with Prometheus?
383. How do you prioritize hundreds of production alerts using customer-defined thresholds?
384. How are logs segregated in an ELK stack?
385. How does Prometheus collect metrics and how do you configure it to monitor Kubernetes clusters?
386. What data sources do Grafana and Kibana use?
387. How do you configure and receive monitoring alerts? Explain custom alert creation.
388. How do you respond to disk and CPU alerts?
389. How do you set up Prometheus dashboards and configure Grafana alerts? Explain Prometheus and Grafana installation and CPU metric monitoring in Grafana.
390. Which agents and components are typically installed with Prometheus and what does each do?
391. Write a Python script to check disk usage and send an alert above a threshold. Variant: at 80% usage, log details and email an alert.
392. Why do you use Prometheus and where have you deployed it?
393. How do you configure a Grafana dashboard?
394. How do you create extensions or plugins in Grafana?
395. Parse timestamped logs and alert when an identical error occurs more than three times; source timeout example is inconsistent with threshold.
396. Write a PromQL expression to alert when any node CPU usage exceeds 80%.
397. Configure an alert when CPU usage exceeds 90% for five minutes and running pod count is below five; specify metric scope.
398. Write a YAML snippet showing how Kibana connects to Elasticsearch.
399. How do you investigate user complaints when monitoring metrics show healthy systems?
400. How can AI assist with cloud infrastructure monitoring?
401. How do you check firewall protection?
402. What happens behind the scenes when you enter google.com in a browser? Draw the network request flow for www.clarify.com.
403. How do you extract HTTP 200 status entries from a log file?
404. How do you create TLS certificates covering multiple subdomains?
405. How do you obtain and renew TLS certificates using Certbot, Let's Encrypt or AWS certificate services?
406. How does global server load balancing (GSLB) work?
407. How do you associate a domain name with an application service and create DNS records? Describe DNS usage in your project.
408. Where do you store Application Gateway TLS certificates?
409. How do you integrate a global load balancer with Kubernetes?
410. How do you calculate CIDR membership? Test 10.11.7.44 in 10.11.0.0/16 and 10.11.44.76 in 10.1.0.0/16; explain /32.
411. Describe the request flow from a website URL through DNS and load balancing to an ECS Fargate task.
412. How do you configure AWS DNS subdomains for a domain registered with a third-party registrar?
413. Write a playbook to install Nginx, start the service and enable it at boot; explain how to manage secrets.
414. Should Spring Boot Actuator endpoints be accessible without authentication?
415. How do you configure passwordless authentication between two servers?
416. How do you assess security of third-party GitHub Marketplace actions?
417. Describe organizational password security best practices.
418. How do you safely identify and remove overly permissive inline IAM user policies containing wildcards?

### Advanced

1. Explain Ansible, its architecture and playbooks.
2. How do you troubleshoot an Ansible playbook that runs for two to three hours?
3. Why might an Ansible yum or apt task report command not found, and how do you troubleshoot it?
4. Describe experience automating and optimizing deployments across large infrastructure using AWS, Terraform and Ansible.
5. How do you identify the root cause of a cloud application outage?
6. Describe an on-premises-to-cloud migration and its challenges.
7. Describe infrastructure changes, optimizations and challenges you handled.
8. How would you design a two-tier application architecture? Compare two-tier and three-tier architectures.
9. Describe cost optimization you implemented in your project. How do you reduce infrastructure costs without compromising performance? Quantify savings and discuss Reserved Instances and Savings Plans.
10. Describe a disaster recovery strategy including RTO, RPO, failover and traffic redirection, including Kubernetes DR. Discuss regional outages and practical difficulties of multiregion infrastructure. What if users cannot access the application during disaster recovery? How do you structure disaster recovery and data-center/DR setup for an application? Include Azure DR scenarios.
11. How do you optimize storage account costs for continuously growing 24/7 recording data, including hot-to-cool tier changes at scale?
12. What is land job activity in migration? (Original wording unclear.)
13. Design an application architecture for a new customer with over five million users.
14. How do you troubleshoot a service with a memory leak?
15. How do you design disaster recovery for stateful containerized applications?
16. Design a cost-optimized architecture for a nightly reporting app with three-year log retention.
17. Design a web application for fluctuating traffic and low latency; explain request flow.
18. How do you design a fault-tolerant cloud architecture?
19. How do you optimize and control cloud costs for ML workloads?
20. How do you troubleshoot server performance problems?
21. How would you design an Istio setup for Kubernetes?
22. Which ingress controller alternatives would you consider when migrating away from ingress-nginx?
23. How do you respond to a production outage during peak hours?
24. Compare monolithic and microservices architectures.
25. How do you troubleshoot a slow terraform apply?
26. How do you communicate with a customer when a service has been unavailable for more than two weeks, troubleshoot it and prevent recurrence?
27. Which Kubernetes architecture components do not run as pods?
28. How do you handle service discovery during migration from a monolith to microservices?
29. How do you design an AKS cluster for high availability?
30. How do you design a scalable, highly available CI/CD system for microservices across multiple teams?
31. Describe resource or data migrations from on-premises to Azure or Azure to Azure, including prechecks.
32. How do you monitor and troubleshoot pod or node failures using cluster and external monitoring tools? Include AKS troubleshooting commands.
33. Design a highly available logging system for 100+ microservices across three regions.
34. How do you troubleshoot incomplete logs across AKS, ingress, application and infrastructure?
35. How do you assess Azure DevOps migration readiness and plan the transition?
36. How do you use Azure DevOps REST APIs to apply security policies programmatically to all repositories?
37. How do you configure Azure VM CPU and memory alerts, action groups and monitoring automation? Include basic KQL troubleshooting in Log Analytics. Variant: CPU or memory exceeds 75%.
38. Design an automated pipeline to transfer a file from Azure Blob Storage to Google Cloud Storage.
39. Design a highly available and redundant three-tier architecture in Azure.
40. Design a three-tier Azure application with React frontend and Node.js backend; select appropriate services.
41. Which Azure services would you use for data-center disaster recovery?
42. Describe your cloud architecture and organizational deployment setup. Draw end-to-end project architecture and explain personal responsibilities and SLA measures. Describe an e-commerce project.
43. How do you migrate a monolithic application to a containerized architecture? What prerequisites must development and technical teams provide before migration to microservices?
44. Explain service mesh architecture and your experience using it. When is a service mesh justified versus alternative tools?
45. How do you design a CI/CD workflow from application source code through Dev, QA and Prod?
46. How do you migrate a Git repository from GitHub to GitLab while preserving commit history?
47. Design a CI/CD pipeline for a Node.js application and justify your tool selection.
48. Design an end-to-end CI/CD pipeline for ML models.
49. How do you troubleshoot a pipeline that fails only on Tuesdays despite no code changes?
50. Describe specific pipeline optimizations that improved CI/CD efficiency by 60 percent (interviewer scenario). Variant: shorten a 45-minute pipeline.
51. Design reusable pipeline templates for 50 different applications.
52. Design a CI/CD pipeline deploying to both cloud and on-premises servers.
53. Describe CI/CD challenges, troubleshooting ownership and how you resolved them.
54. Explain the AWS architecture diagram involving CodePipeline, CodeBuild, CodeDeploy, CloudFormation and CloudWatch; original diagram not supplied.
55. How do you troubleshoot database logs that are not being written?
56. How do you perform zero-downtime database migrations in a distributed application? Variant: RDS migration with minimal downtime. Variant: migrate an on-premises PostgreSQL database to cloud; specify its default port.
57. How do you detect data loss when switching back between databases after failover? How do you preserve writes during database failover?
58. Compare AWS and GCP VPC architecture.
59. How do you migrate workloads from one GKE node pool to another?
60. How do you log into a Linux machine for the first time and troubleshoot failed access?
61. Which Linux commands do you use to troubleshoot a system outage?
62. Describe automation scripts you wrote for cost optimization and measures to reduce infrastructure costs by 20%.
63. Describe a Linux root cause analysis you performed.
64. How do you troubleshoot a user unable to connect through SSH?
65. Explain observability architecture and how it supports site reliability.
66. How do you use monitoring tools to optimize infrastructure costs?
67. Design a three-tier microservices architecture, selecting tools, database, orchestration (Docker Swarm or Kubernetes), load balancing, reverse proxy, DNS, TLS, CI/CD, image updates and alerting. Explain security considerations for a highly available three-tier application. Compare managed databases versus StatefulSets and static frontend hosting versus pods; justify IP sizing and security. Design a microservices estate with service mesh and load balancing.
68. How do you troubleshoot excessive Prometheus memory growth?
69. How do you design alerts to avoid false positives, noise and alert fatigue?
70. Explain software architecture components including load balancers, web servers, application servers, databases and integrations.
71. Under what circumstances does an application return HTTP 503, and how do you troubleshoot it?
72. How do you troubleshoot a web application outage when networking and ports are already verified? Include web server service status, memory, DNS and TLS checks.
73. How does DNS failover work when one IP address becomes unreachable?
74. How do you troubleshoot external HTTP 403 errors when internal users can access the application?
75. How do you troubleshoot HTTP 502 errors affecting half of canary traffic?
76. How do you troubleshoot an Application Gateway returning HTTP 404 when backend services are healthy?
77. How do you troubleshoot an unavailable EC2 application behind a load balancer?
78. How do you troubleshoot HTTP 403, 404 and 503 errors when Kubernetes pods are running?
79. How do you troubleshoot a load balancer that does not accept HTTPS? Distinguish HTTP-to-HTTPS redirection from TLS termination and certificate requirements.
80. How do you troubleshoot unavailable secrets when a Vault pod fails?
81. Which security policies should be implemented in a service mesh?

