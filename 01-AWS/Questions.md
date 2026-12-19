# AWS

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
