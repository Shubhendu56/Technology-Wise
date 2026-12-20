# AWS — Answers

### Beginner

**1. Does S3 require a VPC?**

S3 is a regional managed object storage service, not a resource deployed inside your VPC. Access its regional API over HTTPS from the internet with authorized credentials, or privately from a VPC using an S3 gateway endpoint (route-table association) or interface endpoint (PrivateLink). A gateway endpoint avoids NAT charges for supported in-region traffic. Bucket policies can restrict access using aws:SourceVpce, but test administrative access before enforcing that condition. Block Public Access and IAM remain necessary.

**2. How do public and private subnets differ, and how can a private subnet reach the internet?**

A public subnet has a route to an internet gateway; an IPv4 instance also needs a public IPv4 address and permitted security rules to communicate directly with the internet. A private subnet lacks that direct route. For outbound IPv4 access, route 0.0.0.0/0 to a public NAT gateway in a public subnet, whose route table points to the IGW. Use VPC endpoints for supported AWS services instead of NAT where appropriate. For outbound-only IPv6 use an egress-only IGW. Subnet naming alone does not determine reachability.

**3. Compare Elastic IP and automatically assigned public IP.**

An automatically assigned public IPv4 address generally changes after stop/start, whereas an Elastic IP is allocated to your account and can be reassociated with eligible resources in its region. Use an EIP for a stable public IPv4 endpoint when necessary; prefer a load balancer and DNS for scalable applications. Both types of public IPv4 addresses can incur charges. An EIP does not make a private subnet public without suitable routes and security controls.

**4. Compare NAT Gateway and Internet Gateway. Explain NAT source address translation; NAT is not a substitute for security controls.**

An IGW connects a VPC to the internet and supports public IPv4 mapping and IPv6 routing. A public NAT gateway translates outbound private IPv4 source addresses to its public EIP via the IGW, tracking connections so responses return to the originating host. It does not accept unsolicited inbound internet connections. NAT gateways are zonal; deploy per AZ for resilience. NAT is not a firewall: enforce security groups, NACLs and appropriate inspection or egress policies separately.

**5. Explain the difference between a subnet and a network ACL.**

A subnet is a CIDR range within one Availability Zone where resources receive IP addresses. A network ACL is a stateless subnet-level traffic filter with ordered allow and deny rules. Every subnet has a route table and NACL association; a NACL can cover multiple subnets. Configure both inbound and outbound rules, including response ephemeral ports. Security groups operate on supported network interfaces and are stateful.

**6. What is a DNS MX record and what does it contain?**

An MX record identifies mail servers responsible for receiving email for a DNS domain. It contains a preference number and mail exchanger hostname, e.g. 10 mail.example.com. Lower preference values are tried first; equal preferences may distribute traffic. The target should resolve to an address record rather than be a CNAME. Use dig MX example.com to inspect records. SPF, DKIM and DMARC are separate email authentication mechanisms.

**7. Compare Redis and Memcached.**

Redis-compatible engines support rich data structures, atomic operations, persistence and replication depending on configuration; Memcached provides a simpler distributed in-memory key/value cache. Choose Redis/Valkey for sessions, counters, sorted sets or richer coordination and Memcached for straightforward disposable caching. ElastiCache manages supported engines. Use TTLs, encryption and private networking, monitor evictions and memory, and design the application to tolerate cache misses.

**8. Compare AMIs and EBS snapshots.**

An AMI describes an EC2 bootable image, including root device mapping and launch metadata. An EBS snapshot is a point-in-time block-level backup of an EBS volume. An EBS-backed AMI references snapshots for its volumes; a snapshot alone is not necessarily a bootable AMI. Use aws ec2 create-image for an instance image and create-snapshot for a volume backup. Quiesce applications for consistency and verify restore procedures.

**9. What is EC2 user data?**

EC2 user data supplies startup instructions, commonly cloud-init shell scripts on Linux. Example: a script beginning #!/bin/bash installs nginx using the AMI's package manager and enables its service. By default cloud-init commonly runs user scripts on first boot. Inspect /var/log/cloud-init-output.log for failures. Do not embed secrets in user data; retrieve them with a scoped instance role. Use prebuilt AMIs for repeatable and fast startup.

**10. Explain AWS Availability Zones and their physical isolation.**

An Availability Zone is one or more discrete data centers within an AWS region, with independent infrastructure and low-latency connectivity to other AZs. Deploy application capacity and data replicas across AZs to tolerate zonal failures. A subnet belongs to one AZ. AZ names may map differently across accounts, so use AZ IDs when coordinating physical zones across accounts. Multi-AZ is not equivalent to multi-region disaster recovery.

**11. What is the difference between NACL and Security Group?**

Security groups are stateful allow-only filters associated with supported ENIs; return traffic for allowed connections is automatically permitted. NACLs are stateless subnet filters with numbered allow and deny rules, evaluated in order. NACLs require explicit response rules. Use SG references for application-to-database access and NACLs for coarse subnet guardrails. Diagnose blocked traffic with both rule sets, routing and VPC Flow Logs.

**12. Compare Spot and Reserved Instances.**

Spot Instances use spare EC2 capacity at discounted prices and can be interrupted; use them for fault-tolerant workers, batch jobs and diversified fleets. Reserved Instances are billing commitments for eligible usage over a term; regional RIs generally provide discounts rather than capacity reservation, while zonal RIs can reserve capacity. Savings Plans are another commitment option. Use On-Demand baseline capacity for critical services and Spot for flexible capacity, based on workload and cost analysis.

**13. What are the default inbound and outbound rules of a newly created AWS security group?**

A newly created custom security group has no inbound allow rules and typically an outbound rule allowing all IPv4 traffic (and IPv6 where applicable). The VPC default security group differs: it allows inbound traffic from members of itself. Security groups are stateful, so responses to permitted connections are allowed. Restrict egress and ingress according to application needs and verify effective rules on all attached groups.

**14. What is Amazon Athena and when would you use it?**

Athena is a serverless query service that can run SQL over data in S3 using cataloged schemas, among other supported sources. For example, partition ALB logs by date, register a table in Glue Data Catalog, and query error rates with SQL. Use Parquet, compression and partition pruning to reduce scanned bytes and cost. Configure a workgroup, encrypted results location and IAM access. Athena is suited to analytics, not low-latency transactional updates.

**15. Compare CloudWatch and CloudFormation.**

CloudWatch provides metrics, logs, alarms and operational dashboards. CloudFormation provisions AWS infrastructure from declarative templates and manages resources as stacks. For example, CloudFormation creates an ALB and a CloudWatch alarm; CloudWatch monitors latency and sends an SNS notification. Use change sets to review stack changes and CloudWatch to observe deployed resources. They complement rather than replace each other.

**16. What are the ways to sign in to an AWS account?**

Sign in through the AWS root-user console only for tasks requiring root, IAM user console access where necessary, or federated access through IAM Identity Center or another identity provider. CLI/SDK access should use temporary credentials, e.g. aws configure sso followed by aws sso login. Workloads use IAM roles. Enable MFA, avoid root access keys and prefer federation over long-lived IAM user credentials. Verify active identity with aws sts get-caller-identity.

**17. Which AWS services have you used in your projects?**

An interview-ready lab example is an EKS application using VPC, EC2 managed nodes, IAM, ECR, ALB, Route 53, ACM, S3 and CloudWatch. Explain each service's role: ECR stores images, EKS schedules pods, ALB routes HTTPS traffic and CloudWatch collects operational telemetry. Terraform provisions infrastructure and CI publishes images. Distinguish services actually used from those studied; do not invent production experience or metrics.

**18. What are common CloudWatch use cases?**

CloudWatch monitors EC2 CPU, ALB latency and errors, RDS storage, Lambda errors and custom application metrics. Logs Insights queries application logs; alarms can notify SNS or trigger supported actions. Dashboards summarize health and composite alarms combine conditions. Install the CloudWatch agent for guest memory and disk metrics. Set retention, dimensions and thresholds carefully to control costs and avoid noisy alerts.

**19. Compare an AWS Transit Gateway with a VPC itself, rather than VPC peering.**

A VPC is an isolated regional virtual network containing subnets, routes and security controls. Transit Gateway is a regional routing hub that connects multiple VPCs, VPNs and supported network attachments. It does not replace VPCs or host application subnets. Attach VPCs, configure TGW route tables and VPC routes, and segment traffic by environment. Use it for hub-and-spoke connectivity at scale; account for attachment and processing costs.

### Intermediate

**1. Can a NAT Gateway be created in a private subnet?**

Yes. A private NAT gateway can be placed in a private subnet for private connectivity through a transit gateway or virtual private gateway; it has no EIP and cannot provide internet access through an IGW. A public NAT gateway intended for internet egress must have an EIP and a subnet route to the IGW. Private workload subnets route to that public NAT gateway. Choose the connectivity type based on destination and verify both route tables.

**2. Compare public and private hosted zones.**

Public hosted zones answer DNS queries from the public internet; private hosted zones answer queries within associated VPCs and configured hybrid resolver paths. Both can use the same domain for split-horizon DNS. Associate private zones with required VPCs, enable DNS support/hostnames as appropriate and use Route 53 Resolver endpoints for hybrid resolution. A private hosted zone does not by itself restrict network access to the resolved service.

**3. How do you configure a highly available VPC?**

Create a VPC with nonoverlapping CIDRs and public/application/database subnets in at least two AZs. Attach an IGW, use per-AZ NAT gateways or private endpoints, and associate distinct route tables. Deploy an internet-facing ALB across public subnets, application replicas in private subnets and Multi-AZ RDS in database subnets. Restrict SG paths, enable flow logs and monitor health. Test AZ failure and ensure capacity in surviving zones.

**4. Compare NAT Gateway and NAT instance.**

A NAT gateway is managed by AWS, scales automatically within service limits and requires no OS patching; it is zonal and incurs hourly/data charges. A NAT instance is an EC2 instance configured for forwarding, source NAT and disabled source/destination checks; you manage scaling, patching and failover. NAT instances may suit specialized low-volume or custom routing needs, but managed NAT gateways generally simplify production operations. Neither replaces security filtering.

**5. Compare interface and gateway VPC endpoints.**

Gateway endpoints add routes for supported S3 and DynamoDB traffic to selected VPC route tables and have no additional endpoint hourly charge. Interface endpoints create private ENIs using PrivateLink, require security groups and usually incur hourly/data charges. Enable private DNS where appropriate. Interface endpoints support many services and hybrid access patterns. Endpoint policies and IAM still govern authorization; check DNS and routes when troubleshooting.

**6. How do you configure a third-party domain in Route 53? Define Route 53 and explain configuration.**

Register or retain the domain at your registrar, create a Route 53 public hosted zone for example.com, and copy its assigned NS records to the registrar's delegation settings. Create A/AAAA alias records for supported AWS endpoints or CNAME records for subdomains. Route 53 provides authoritative DNS, routing policies and health checks. Verify with dig NS example.com and dig app.example.com. Preserve existing MX/TXT records during migration and coordinate DNSSEC if enabled.

**7. How does VPC peering work?**

VPC peering provides private IP routing between two nonoverlapping VPCs, including supported cross-account and cross-region pairs. Create and accept the peering request, add reciprocal routes for peer CIDRs, configure security rules and DNS options as needed. Peering is nontransitive: A-B and B-C do not automatically connect A-C. It cannot share another VPC's NAT or IGW as a transit path. Use Reachability Analyzer where supported and check both sides' routes.

**8. How do you use VPC Flow Logs and CloudWatch or S3 logs to investigate a specific IP?**

Enable VPC Flow Logs at VPC, subnet or ENI scope and deliver to CloudWatch Logs or S3 with required permissions. In Logs Insights, for default parsed fields, use filter srcAddr = '10.0.1.10' or dstAddr = '10.0.1.10' | stats sum(bytes) by action, dstPort. Adapt field names to the chosen format. For S3 use Athena with partitioned logs. REJECT suggests filtering but logs do not identify every exact rule or capture payloads; correlate with SGs, NACLs and routing.

**9. Explain AWS Direct Connect and its use cases.**

Direct Connect provides dedicated or hosted private connectivity from a customer network to AWS through a Direct Connect location. Configure VLAN virtual interfaces and BGP; private/transit VIFs connect to supported private network architectures, public VIFs reach AWS public service prefixes. It can offer predictable bandwidth and latency but is not inherently encrypted. Use redundant connections and VPN or supported MACsec where required. Monitor BGP and test failover.

**10. What is AWS Storage Gateway?**

Storage Gateway connects on-premises applications to AWS storage through a gateway appliance. S3 File Gateway exposes SMB/NFS file shares backed by S3 objects; Volume Gateway provides iSCSI block volumes with cloud-backed snapshots; Tape Gateway supports virtual tape backup workflows. Choose based on application protocol and recovery needs. Size local cache and bandwidth, configure IAM/encryption, monitor upload backlog and test restores.

**11. Can a VPC have multiple CIDR blocks?**

Yes. Associate secondary IPv4 CIDR blocks subject to AWS constraints and quotas, and optionally IPv6 CIDRs. Create new subnets from the added range; existing subnet CIDRs cannot be expanded in place. Check overlap with peering, TGW, VPN and on-premises networks before association. VPC local routes enable communication between ranges subject to security rules. Update external routing, firewall policies and IPAM records.

**12. How do you configure API Gateway? Discuss deployment timeout troubleshooting and the API gateway used.**

Create a REST or HTTP API for request/response traffic, define routes and integrations such as Lambda or an ALB via VPC Link, configure authorization, throttling, CORS and logging, then deploy a stage as required. Test with curl and inspect API Gateway access logs and integration latency. A timeout can originate in API Gateway integration limits, Lambda duration, backend health or network connectivity; check the API type and applicable quotas rather than assuming a universal timeout. For long jobs return 202 and process asynchronously using SQS or Step Functions. State the API type actually used.

**13. How do you securely access an RDS database in a private subnet? Exclude NAT gateways, NAT instances and bastion hosts in this scenario.**

Use private network connectivity such as AWS Client VPN, Site-to-Site VPN or Direct Connect, or an authorized SSM port-forwarding session through a managed instance that is not exposed as a bastion. Configure RDS SG ingress only from approved client CIDRs or application SGs, private DNS resolution, TLS and database authentication. NAT is not required for inbound private database access. For supported engines use IAM DB authentication where appropriate. Verify connectivity with a database client and avoid public accessibility.

**14. How do you configure DNS failover when an endpoint becomes unreachable?**

Configure Route 53 failover records with primary and secondary endpoints and appropriate health checks or alias EvaluateTargetHealth where supported. Ensure the secondary application and data are ready before routing traffic. Public health checkers cannot directly probe private IPs; use supported CloudWatch alarm-based or application health mechanisms for private targets. DNS caching means failover is not instantaneous. Test failure and recovery, and avoid automatic failback until data consistency is confirmed.

**15. When would you attach an additional network interface to an EC2 instance?**

Attach an additional ENI for separate management/application networks, multiple private IPs, specialized appliances or moving a secondary interface between compatible instances. The ENI must be in the same AZ as the instance and subject to instance-type limits. Configure SGs and OS routing carefully to avoid asymmetric paths. Use aws ec2 attach-network-interface with the interface ID, instance ID and device index. For ordinary scalable web services prefer load balancers rather than ENI-based failover.

**16. How do you securely access S3 from EC2 using an instance role and a VPC endpoint? Clarify that S3 is not deployed inside an EC2 subnet. Include uploading files generated daily by an EC2 script.**

Create an EC2 IAM role trusted by ec2.amazonaws.com, attach a least-privilege policy allowing s3:PutObject on the required bucket prefix, and associate an instance profile. Create an S3 gateway endpoint and associate the private subnet route table. S3 remains a regional service outside the subnet. A daily cron or systemd timer can run aws s3 cp /var/log/app/daily.log s3://BUCKET/daily/$(date +%F).log. Use retries, unique object names, encryption and monitoring; grant KMS permissions if required. Test with aws sts get-caller-identity and inspect endpoint/bucket policies on AccessDenied.

**17. How do you patch EC2 instances in private subnets without exposing them publicly?**

Use Systems Manager Patch Manager with SSM Agent, a scoped instance role and connectivity to required SSM endpoints plus package repositories. Interface endpoints can provide private SSM connectivity; use S3 endpoints or internal package mirrors as needed. Schedule maintenance windows, patch a canary group first, snapshot critical systems and verify compliance and application health. No public IP or inbound SSH is required. NAT may be necessary for external repositories unless mirrored privately.

**18. How does Route 53 latency-based routing work?**

Latency-based routing selects among configured regional records based on Route 53's estimated latency from the DNS resolver/client network to AWS regions. Create records for each regional endpoint and associate health checks where appropriate. It is DNS-based, not a per-request latency measurement, and caching affects changes. Use it with multi-region application and data designs; compare CloudFront or Global Accelerator for edge-based acceleration. Test regional health and client experience.

**19. Compare Transit Gateway and VPC peering.**

Peering connects pairs of nonoverlapping VPCs directly and is nontransitive. TGW provides a hub with transitive routing when route tables permit it, supporting many VPCs and hybrid attachments. Peering is simpler for a few networks; TGW reduces mesh complexity and supports segmentation. Both require explicit VPC routes and security controls. TGW has attachment/data processing costs and does not automatically solve overlapping CIDRs.

**20. Compare DNS A and CNAME records.**

An A record maps a hostname to an IPv4 address. A CNAME maps a hostname to another DNS name, which is resolved subsequently; it cannot coexist with other records at the same name and is not normally allowed at the zone apex. Route 53 alias records can point apex or subdomain names to supported AWS resources such as ALBs. Use dig A app.example.com and dig CNAME app.example.com to inspect resolution. AAAA records represent IPv6.

**21. Compare VPC endpoints, internet gateways, transit gateways and virtual private gateways.**

An endpoint privately connects a VPC to a supported service: gateway endpoints route S3/DynamoDB traffic, while interface endpoints use PrivateLink ENIs. An internet gateway enables internet routing for publicly addressed resources. Transit Gateway connects multiple networks through a regional routing hub. A virtual private gateway terminates VPN or private Direct Connect connectivity for a VPC. Configure route tables, endpoint policies and security groups according to the selected mechanism.

**22. How many NAT gateways are needed for two public and two private subnets, considering availability and cost?**

For two AZs, deploy one public NAT gateway per AZ and route each private subnet to its local NAT for resilience and reduced cross-AZ traffic. One shared NAT is cheaper but creates an AZ dependency and potentially cross-AZ charges. Public NAT requires an Elastic IP and public subnet route to an IGW. Consider S3 gateway endpoints and interface endpoints to reduce NAT traffic. Choose based on availability requirements and actual costs.

**23. How does DNS TTL affect caching and record changes?**

TTL specifies how long DNS resolvers may cache an answer. A TTL of 300 seconds means a resolver can normally retain the answer for five minutes. Lower TTL before a planned cutover and wait for the previous TTL to expire; restore a higher TTL after validation. Alias records to AWS resources may inherit target TTL behavior. DNS failover does not instantly terminate existing connections, and some clients cache beyond TTL. Verify using dig.

**24. How do you determine the maximum number of subnets allowed in an AWS VPC?**

Subnet count is constrained by both available nonoverlapping CIDR space and the VPC subnet service quota. For example, a /16 contains 256 possible /24 blocks, but the account's regional VPC quota may be lower. AWS reserves five IPv4 addresses per subnet. Check Service Quotas for subnets per VPC and request increases where supported. Plan address space for multiple AZs, endpoints, EKS pods and future expansion.

**25. Compare AWS VPCs and Google Cloud VPCs.**

AWS VPCs are regional and subnets are AZ-specific; Google Cloud VPC networks are global and subnets are regional. Both support private addressing, routing, firewall controls and hybrid connectivity. AWS security groups are stateful ENI-level controls; GCP firewall rules use network-level policies with target selectors. AWS Transit Gateway and GCP Network Connectivity Center offer hub connectivity with different models. Design according to provider-specific routing and quotas rather than assuming identical behavior.

**26. Compare REST and WebSocket APIs in API Gateway.**

REST APIs provide request-response HTTP endpoints with methods, integrations, authorization and API management features. WebSocket APIs maintain bidirectional connections using routes such as $connect, $disconnect and custom actions; backends can send messages using the management API. Use REST for CRUD and WebSocket for chat or live notifications. Store connection IDs externally, authorize connection establishment and handle stale connections. HTTP APIs are another lower-complexity option for HTTP workloads.

**27. Which default components are created with a new non-default VPC?**

A newly created non-default VPC includes a main route table with local routing, default network ACL and default security group. It does not automatically create public subnets, an internet gateway or NAT gateway when created as a VPC-only operation. The console's VPC-and-more wizard can create additional components. Inspect DNS settings and explicitly provision subnets, routes and security controls.

**28. How do you associate route tables with public and private subnets?**

Create a public route table with 0.0.0.0/0 pointing to an attached IGW and explicitly associate public subnets. Private subnet route tables can point default IPv4 traffic to a NAT gateway or omit internet routes for isolated workloads. Example: aws ec2 associate-route-table --route-table-id rtb-EXAMPLE --subnet-id subnet-EXAMPLE. Local VPC routes permit internal routing subject to security controls. Check actual associations, not just route table names.

**29. Compare RDS Multi-AZ standby instances and read replicas.**

A conventional RDS Multi-AZ DB instance maintains a synchronous standby for automatic failover; the standby is not a read endpoint. Read replicas generally use asynchronous replication and serve read traffic, with possible lag and optional promotion. Multi-AZ DB clusters differ and can provide readable standbys. Use Multi-AZ for availability and replicas for read scaling or DR. Monitor replica lag and test application reconnection.

**30. How does RDS Proxy solve database connection pooling problems?**

RDS Proxy pools and reuses database connections, reducing connection storms from Lambda or autoscaling applications. Create a proxy in suitable subnets, register the database, configure Secrets Manager or supported IAM authentication and allow app-to-proxy-to-DB security group paths. Use the proxy endpoint in the application. Session pinning can reduce multiplexing efficiency; monitor connection borrowing latency and database connections. It does not replace query optimization.

**31. How do you connect a backend container on EC2 to a private RDS database?**

Place EC2 and RDS in connected private networks, configure the RDS security group to allow the EC2 application security group on the engine port, and use the RDS DNS endpoint. Pass credentials through Secrets Manager and use TLS. Container bridge traffic typically exits via the host networking path. Test DNS and TCP connectivity from the container, then authenticate with the database client. Avoid public database access and hardcoded IP addresses.

**32. What best practices do you follow when provisioning EC2, RDS and MongoDB infrastructure?**

Use private subnets, least-privilege IAM, encrypted storage, backups, patching and monitoring. EC2 should use approved AMIs, IMDSv2 and SSM. RDS should use Multi-AZ when required, restricted security groups and automated backups. For MongoDB choose a managed service or properly configured replica set with authentication, TLS and tested backups; DocumentDB is not fully MongoDB-compatible. Use Terraform, separate environments and load-test capacity.

**33. How do you select an RDS instance size and storage configuration based on workload requirements?**

Measure CPU, memory, database connections, query latency, IOPS and throughput under representative load. Choose a compatible instance family and size with headroom; choose gp3 or provisioned IOPS storage based on engine support and performance requirements. Monitor FreeableMemory, CPUUtilization, ReadLatency, WriteLatency and storage metrics. Enable storage autoscaling with a reviewed maximum where supported. Benchmark before resizing and account for maintenance/failover effects.

**34. How do you grant a developer read-only access to an RDS database?**

Create a database-specific read-only role and grant SELECT only on approved schemas/tables; IAM permissions alone do not grant SQL privileges. For PostgreSQL grant CONNECT, USAGE on schema and SELECT on tables, plus appropriate default privileges for future tables. Use individual identities or supported IAM database authentication, TLS and private connectivity. Avoid shared administrator credentials. Audit access and revoke when no longer required.

**35. How do you respond to RDS storage utilization reaching 95% and prevent recurrence?**

Check FreeStorageSpace, growth rate, logs, temporary files and database table/index usage. Increase allocated storage promptly within engine limits and enable storage autoscaling if supported. Avoid deleting data or logs blindly; coordinate retention and cleanup with DB owners. Monitor storage optimization and performance after modification. Set alarms at earlier thresholds and forecast growth; note that allocated RDS storage generally cannot be reduced in place.

**36. Compare Amazon Aurora and conventional RDS engines, including automatic backups.**

Aurora is an AWS-managed MySQL/PostgreSQL-compatible engine with distributed cluster storage across AZs, writer and reader endpoints and engine-specific scaling features. Conventional RDS supports several engines with instance-oriented storage and deployment options. Both support automated backups and point-in-time recovery when configured; Aurora backup storage and retention behavior differ. Compare compatibility, workload performance, availability and pricing rather than assuming Aurora is always cheaper.

**37. How do you scale an RDS database vertically and horizontally?**

Vertical scaling changes DB instance class and may require a restart or failover. Horizontal read scaling adds read replicas or Aurora readers and routes read-only queries appropriately. Write scaling requires engine-specific approaches such as sharding or redesign; adding ordinary replicas does not scale writes. Use RDS Proxy for connection management, storage autoscaling for capacity and monitoring to identify bottlenecks. Test failover and consistency requirements.

**38. How do you transfer EC2 logs to S3?**

Install a log collector such as CloudWatch Agent or Fluent Bit, configure file paths and rotation, and grant an EC2 role scoped permissions. Send logs to CloudWatch Logs and export batches to S3 or use a supported subscription/delivery pipeline for continuous archival. Alternatively use a collector with S3 output and durable buffering. Encrypt buckets, restrict prefixes, set retention and monitor delivery failures. Avoid static AWS keys and duplicate uploads.

**39. Explain S3 lifecycle policies and versioning.**

Versioning preserves object versions and delete markers, enabling recovery from accidental overwrites/deletes. Lifecycle rules transition eligible objects to cheaper storage classes or expire current/noncurrent versions based on age and filters. Configure noncurrent retention separately and abort incomplete multipart uploads. Consider minimum storage duration, retrieval charges and replication status. Test rules on a limited prefix and protect critical backups with appropriate Object Lock policies.

**40. What is the difference between EBS and EFS?**

EBS is AZ-scoped block storage attached to EC2, suitable for boot disks and databases; snapshots are regional and can be restored in another AZ. EFS is a managed NFS filesystem supporting concurrent Linux clients through mount targets, with regional or One Zone options. Choose EBS for block-level latency and EFS for shared POSIX files. Configure encryption, backups, performance mode and security groups. EBS Multi-Attach has specific constraints.

**41. Explain S3 cross-region replication (CRR).**

Enable versioning on source and destination buckets, configure an IAM replication role and a replication rule targeting another region. Grant KMS permissions for encrypted objects and destination ownership permissions for cross-account replication. New eligible objects replicate asynchronously; use S3 Batch Replication for existing objects. Monitor replication status and failed operations. Replication is not a complete backup because deletion and corruption scenarios depend on rule configuration.

**42. How do you automate AWS backups and retain backup logs?**

Use AWS Backup plans with schedules, retention and resource selections by tags or explicit IDs. Configure encrypted vaults, cross-account/region copies and Vault Lock where appropriate. Monitor backup and restore jobs using EventBridge, CloudWatch and AWS Backup reports; retain audit logs in a protected S3 bucket. Test restores and measure RPO/RTO. Verify supported resource types and permissions rather than assuming every service is covered.

**43. How do you encrypt an EBS volume?**

Enable EBS encryption by default per region or specify encrypted=true and a KMS key when creating volumes. Existing unencrypted volumes cannot be encrypted in place: snapshot, copy snapshot with encryption, create encrypted volume, stop/quiesce workload and replace attachment. Verify filesystem and application before deleting old storage. Ensure KMS grants and key policies allow EC2 and relevant roles. Back up first and plan downtime.

**44. Compare S3 object storage and EBS block storage.**

S3 stores objects addressed by bucket/key through APIs and is suitable for artifacts, backups and data lakes. EBS exposes block devices to EC2 for filesystems and databases, with AZ locality and provisioned performance options. S3 is not a general POSIX disk; EBS is not a globally accessible object store. Choose based on access semantics, latency, durability, sharing and cost. Encrypt and configure backup/retention for both.

**45. How do you restore an EBS snapshot to a volume and attach it to another EC2 instance?**

Create a volume from the snapshot in the destination instance's AZ, selecting size, type and encryption. Attach using aws ec2 attach-volume --volume-id vol-EXAMPLE --instance-id i-EXAMPLE --device /dev/sdf. On Nitro, identify the actual NVMe device with lsblk. Mount the existing filesystem without formatting it; handle duplicate filesystem UUIDs carefully. Verify data and configure persistent mounts using UUID where appropriate. Snapshot consistency depends on the original workload quiescing.

**46. How do you serve a static S3 website through CloudFront without making the bucket public?**

Use a private S3 bucket with Block Public Access enabled and a CloudFront distribution using the S3 REST origin, not the website endpoint. Configure Origin Access Control with signed requests and a bucket policy granting cloudfront.amazonaws.com access restricted to the distribution ARN. Set default root object, HTTPS redirect and ACM certificate in us-east-1 for custom domains. Configure Route 53 alias and cache policies. For SPA routing handle errors or URI rewrites carefully.

**47. Compare EBS-backed and instance-store-backed EC2 instances.**

EBS-backed instances boot from persistent EBS volumes and can normally stop/start while retaining root data. Instance-store-backed roots use ephemeral host storage and cannot retain data through stop/termination or host failure. Instance store can also be attached to EBS-backed instances for temporary high-performance data. Use EBS for durable application state and instance store for caches/scratch with replication. Check DeleteOnTermination settings and backup requirements.

**48. Compare Amazon S3 storage classes and their use cases.**

S3 Standard suits frequently accessed data; Intelligent-Tiering suits unpredictable access; Standard-IA and One Zone-IA suit infrequent access with different resilience; Glacier Instant Retrieval, Flexible Retrieval and Deep Archive suit progressively colder archives with different retrieval latency/cost. S3 Express One Zone targets low-latency single-AZ workloads. Evaluate minimum duration, retrieval fees, object size and availability. Use lifecycle rules based on measured access patterns.

**49. Explain ECS, EKS and Fargate. Compare Fargate with EKS worker nodes.**

ECS is AWS-native container orchestration; EKS is managed Kubernetes. Fargate supplies serverless container compute for supported ECS tasks and EKS pods, avoiding direct worker-node management. EKS EC2 nodes support broader workloads, DaemonSets and custom host configuration; Fargate has workload and networking constraints. Choose ECS for simpler AWS-native orchestration, EKS for Kubernetes ecosystem needs, and compute mode based on isolation, cost and operational control.

**50. What event sources can trigger AWS Lambda?**

Lambda can be invoked synchronously by API Gateway or SDK, asynchronously by S3/EventBridge/SNS, or through event source mappings for SQS, Kinesis, DynamoDB Streams and supported brokers. Configure invocation permissions or execution-role polling permissions as appropriate. Each source has different retry, batching and ordering semantics. Design idempotent handlers, DLQs/destinations where supported, concurrency limits and monitoring. Avoid recursive S3 triggers by separating input/output prefixes.

**51. How do you partition EC2 storage for an application and its observability stack? Explain partitioning steps and AWS tools.**

Use separate encrypted EBS volumes for application data and observability data when isolation is needed. Identify devices with lsblk, create partitions/filesystems only on new empty disks, mount to paths such as /data and /var/lib/monitoring, and persist using UUID in /etc/fstab. Use LVM if flexible allocation is required. For existing disks snapshot first; grow EBS then partition/filesystem with growpart and resize2fs or xfs_growfs as appropriate. Monitor disk usage with CloudWatch Agent; never format a disk containing required data.

**52. Compare Lambda and Step Functions and explain how they work together.**

Lambda executes individual functions; Step Functions orchestrates workflows with states, branching, retries, timeouts and service integrations. Example: validate an uploaded document with Lambda, run parallel processing tasks, then persist results and notify. Standard and Express workflows have different duration, execution and pricing characteristics. Keep payloads small and store large artifacts in S3. Configure IAM, error handling and idempotency; avoid using Lambda sleep loops for orchestration.

**53. Explain Auto Scaling policy types and target tracking.**

EC2 Auto Scaling supports target tracking, step scaling, simple scaling, scheduled and predictive scaling. Target tracking adjusts capacity to maintain a metric such as average CPU at 60%. Step scaling changes capacity by configured amounts based on alarm breach severity. Scheduled actions set capacity for known peaks; predictive scaling forecasts patterns. Configure min/max capacity, warmup and health checks. Choose metrics that correlate with per-instance load and monitor scaling activities.

**54. How do you migrate an EC2 instance between AWS regions?**

Create an AMI of the source instance after ensuring application consistency, copy the AMI to the destination region with appropriate KMS encryption, then launch using destination VPC/subnets, security groups and IAM profile. Recreate regional dependencies, EIPs and DNS as needed. For minimal downtime replicate changing data separately and perform a controlled cutover. Test application and rollback before retiring the source. AMI copy does not migrate all external dependencies.

**55. How do you configure ECS using EC2 capacity?**

Create an ECS cluster, EC2 launch template with ECS-optimized AMI, instance role and user data setting ECS_CLUSTER, and an ASG. Associate an ECS capacity provider with managed scaling as appropriate. Register a task definition with image, CPU/memory, ports, task/execution roles and logging. Create a service using the capacity provider and optional ALB. Verify registered container instances, task placement and target health. Use private subnets and patch hosts.

**56. What types of EKS node groups are available? Define node group.**

A node group is a set of worker nodes with shared configuration and scaling characteristics. EKS supports managed EC2 node groups and self-managed EC2 nodes; Fargate profiles schedule eligible pods without conventional node groups. EKS Auto Mode offers managed compute provisioning with its own model. Managed node groups simplify updates and draining, while self-managed nodes offer more control. Choose based on workload requirements, instance types, lifecycle and cost.

**57. What prerequisites are needed to create an EKS cluster with worker nodes?**

Prepare an AWS identity with scoped permissions, VPC with suitable subnets in multiple AZs, cluster IAM role, node IAM role and security/network access. Configure endpoint access, DNS, ECR/S3 connectivity, supported Kubernetes version and add-ons. Create cluster and node group using eksctl, Terraform or AWS APIs. Configure kubeconfig and access entries, then verify kubectl get nodes and system pods. Plan IP capacity, logging and workload identity.

**58. How do you troubleshoot an inaccessible web application when EC2 is running?**

Check EC2 status checks, application process and listening address/port using SSM or SSH. Test curl localhost and ss -lntp. Verify security groups, NACLs, route tables, public IP/IGW or ALB target health, DNS and TLS. Inspect application and system logs, CPU/memory/disk and firewall rules. If behind ALB, test health check path and app security group source. Correct the specific failing layer rather than opening all ports.

**59. What are Lambda execution limits and how do Lambda container images work?**

Lambda has a maximum execution timeout of 900 seconds, memory configuration up to 10,240 MB and configurable ephemeral storage up to 10,240 MB. Container images can be up to 10 GB uncompressed and must implement the Lambda runtime API using a compatible image/runtime interface client. Push to ECR in the function region and deploy by image URI. Images do not remove timeout or concurrency constraints. Check current service quotas and invocation payload limits for the selected mode.

**60. What is an EC2 instance profile?**

An instance profile is the IAM container used to attach an IAM role to EC2. Applications obtain temporary credentials through instance metadata and AWS SDK credential chains. Create a role trusted by ec2.amazonaws.com, attach least-privilege policies, create/associate the instance profile and require IMDSv2. Avoid storing access keys on the instance. Verify with aws sts get-caller-identity and inspect role association if access fails.

**61. How do you schedule Auto Scaling for predictable daily peak traffic?**

Create scheduled ASG actions before predictable peaks to raise minimum/desired capacity and later lower it safely. Use recurrence and time zone settings appropriate to business hours. Combine with target tracking for unexpected demand and configure warmup, health checks and maximum capacity. Load-test the schedule and monitor scaling activity. Do not scale down below required availability or interrupt long-running jobs without draining.

**62. What is EC2 Image Builder?**

EC2 Image Builder automates creation, testing and distribution of golden AMIs or supported container images. Define a recipe with base image and components, infrastructure configuration, distribution settings and pipeline schedule. Apply patches and hardening, run tests, scan artifacts and distribute approved AMIs to target accounts/regions. Update launch templates through controlled deployment rather than modifying production instances manually. Monitor build failures and retain rollback versions.

**63. How do you select EC2 instance families for a workload? How do you select and provision an appropriately sized EC2 development instance?**

Choose general-purpose M/T families for balanced workloads, C for compute-intensive, R for memory-intensive, I for storage-intensive and G/P for GPU needs. For development start with measured CPU/RAM/storage requirements and a modest compatible instance, considering burst credits and architecture. Provision using approved AMI, encrypted EBS, private subnet, IAM role and SSM. Monitor utilization and rightsize; stop unused development instances and tag ownership.

**64. How do you access EC2 without password authentication?**

Use SSH public-key authentication with protected private keys, EC2 Instance Connect where supported, or preferably Systems Manager Session Manager with IAM authorization. SSM requires agent, instance role and connectivity to service endpoints. Disable password authentication where appropriate, restrict SSH ingress and audit sessions. Example: aws ssm start-session --target i-EXAMPLE. Do not share private keys or expose SSH broadly.

**65. How do you share a KMS-encrypted AMI across AWS accounts?**

Encrypted AMIs backed by snapshots encrypted with a customer-managed KMS key can be shared with authorized accounts by granting AMI launch permissions and required KMS key access. AWS-managed default EBS keys cannot be shared cross-account; copy/re-encrypt with a customer-managed key first. Recipient can copy the shared AMI using its own key. Verify snapshot/key permissions, region and organization policies. Revoke temporary sharing after migration.

**66. How do you troubleshoot an EC2 instance without internet connectivity?**

Check whether the instance is public or private. Public IPv4 internet access requires public IP, subnet route to IGW and permitted SG/NACL traffic. Private access typically requires NAT gateway with correct public route or service-specific endpoints. Inspect DNS resolution, route associations, NAT status, NACL ephemeral ports, host firewall and proxy settings. Test DNS and HTTPS separately using curl and dig. VPC Flow Logs can identify rejected flows but not application-layer errors.

**67. How do Lambda retries and failure handling differ by invocation type?**

Synchronous invocation returns errors to the caller, which controls retries. Asynchronous invocation queues events and retries function errors by default, with configurable event age/retry settings and destinations or DLQ. Event source mappings have source-specific retry and batch semantics: SQS uses visibility timeout/redrive, streams can block on failed records unless configured otherwise. Implement idempotency, partial batch responses where supported, alarms and poison-message handling.

**68. How do you run a container on an ECS cluster?**

Push the image to ECR, create a task definition specifying image digest, CPU/memory, roles, ports and logging, then run a task or create a service in an ECS cluster. Select Fargate or EC2 capacity provider, subnets and security groups as appropriate. Example: aws ecs run-task --cluster CLUSTER --task-definition FAMILY --launch-type FARGATE --network-configuration 'awsvpcConfiguration={subnets=[subnet-EXAMPLE],securityGroups=[sg-EXAMPLE],assignPublicIp=DISABLED}'. Verify task stopped reasons and logs; private tasks need registry connectivity.

**69. How do you install a package on an EC2 instance when SSH is unavailable?**

Use Systems Manager Run Command with AWS-RunShellScript on a managed instance, granting the operator scoped permissions. Run the appropriate package manager command, e.g. sudo dnf install -y nginx on Amazon Linux 2023. Check command output and exit status. SSM requires agent, instance profile and endpoint connectivity. If unavailable, use approved image replacement or offline volume recovery rather than opening unrestricted SSH. Validate package source and version.

**70. How do you troubleshoot missing CloudWatch logs from a Lambda function?**

Verify the function was invoked and inspect invocation/error metrics. Ensure its execution role permits logs:CreateLogGroup, logs:CreateLogStream and logs:PutLogEvents for the configured log group. Check region, log group name, retention and logging configuration. A function can fail before application logging; inspect runtime initialization errors. Test a controlled invocation and check CloudWatch Logs. Do not grant broad administrator permissions to solve missing logs.

**71. When should you choose EC2 instead of Lambda?**

Choose EC2 for long-running processes, custom OS/kernel requirements, persistent connections, specialized hardware or workloads exceeding Lambda runtime limits. Lambda suits event-driven short-lived tasks with managed scaling and per-use billing. Compare steady-state utilization, latency, operational overhead and cost. Containers on ECS/EKS may be a middle ground. EC2 requires patching and capacity management; Lambda requires stateless/idempotent design.

**72. How do you recover access to an EC2 instance after losing its PEM private key?**

AWS cannot recover the original private key. If SSM or EC2 Instance Connect is configured, use authorized access to install a new public key. Otherwise for EBS-backed Linux, stop the instance, snapshot root volume, attach it to a recovery instance in the same AZ, mount and update the correct user's authorized_keys with proper ownership/permissions, then reattach and boot. Plan downtime and encryption permissions. Revoke lost key access and verify recovery.

**73. Compare ECS tasks and services.**

A task is a running instance of a task definition, suitable for one-off jobs or batch work. A service maintains a desired number of tasks, replaces unhealthy tasks and supports rolling deployments, load balancing and scaling. Use run-task for a migration job and create-service for a continuously available API. Both use task/execution roles and capacity configuration. Monitor stopped reasons, deployment events and application logs.

**74. How does ECS service auto scaling work?**

ECS Service Auto Scaling uses Application Auto Scaling to adjust desired task count. Register the service scalable target with min/max capacity and configure target tracking (CPU, memory or ALB requests per target), step or scheduled scaling. For EC2 capacity ensure the capacity provider can add hosts; Fargate manages underlying capacity subject to quotas. Configure cooldowns and health checks, and monitor pending tasks and scaling events.

**75. Can an Auto Scaling group and its load balancer reside in different AWS regions?**

No, an ASG and its directly associated ELB target groups/load balancer must be in the same region, with compatible VPC configuration. For multi-region availability deploy independent ASGs and load balancers per region and route traffic using Route 53 or Global Accelerator. Replicate application artifacts and data, test regional failover and maintain independent capacity. Do not attempt to attach a remote-region target group directly.

**76. How do you configure ECR lifecycle policies to remove old or untagged images?**

Configure an ECR lifecycle policy with rulePriority, selection and action expire. Example selection: tagStatus=untagged, countType=sinceImagePushed, countUnit=days, countNumber=14. For tagged builds retain a defined number using imageCountMoreThan and tag filters. Preview policy results before applying and preserve deployed/rollback digests. Lifecycle expiration can affect future pulls even if running containers continue. Monitor repository usage and scan findings.

**77. How do you monitor load balancer target health? Explain target health probes in an Auto Scaling context.**

Configure target group health check protocol, port, path, interval, timeout and healthy/unhealthy thresholds. Inspect aws elbv2 describe-target-health --target-group-arn ARN and HealthyHostCount/UnHealthyHostCount metrics. In ASG enable ELB health checks and appropriate grace period so unhealthy instances can be replaced after initialization. Diagnose response codes, security groups and readiness. Use a lightweight meaningful health endpoint and avoid premature replacement.

**78. How do you configure CloudFront?**

Create a distribution with an S3 or HTTP origin, configure cache behaviors, allowed methods, cache/origin request policies and HTTPS viewer policy. Use OAC for private S3, ACM certificate in us-east-1 for custom domain, Route 53 alias and optional WAF. Set TTLs according to content; use versioned asset names and targeted invalidations. Verify headers, cache hit ratio, origin errors and access logs. Do not cache personalized responses without correct cache keys.

**79. Compare active-active and active-passive architectures.**

Active-active serves traffic from multiple sites simultaneously, improving utilization and potentially reducing latency but requiring data consistency and conflict handling. Active-passive serves from primary and keeps standby ready for failover, simplifying writes but potentially increasing recovery time. Choose based on RTO/RPO, cost and application state. Use health-based routing, replicated data, tested failover/failback and capacity planning. Multi-AZ alone is not multi-region DR.

**80. How does weighted load balancer routing work?**

ALB listener rules can forward to multiple target groups with relative weights, e.g. 90 to stable and 10 to canary. Weights distribute requests probabilistically; they are not exact per-user guarantees. Configure target group stickiness if required and monitor errors/latency per group. ALB does not automatically redistribute a weighted group's traffic merely because that group has no healthy targets. Use deployment automation to adjust weights and roll back promptly.

**81. How does global server load balancing work?**

Global server load balancing routes users among regional endpoints using DNS policies or global network acceleration. Route 53 supports latency, weighted, geolocation and failover routing with health evaluation. Global Accelerator provides static anycast IPs and routes supported traffic over AWS backbone to healthy endpoints. CloudFront accelerates HTTP content through edge caching. Choose based on protocol, caching, failover speed and data residency; test from multiple regions.

**82. How do you reduce latency for international users of an application hosted in India?**

Use CloudFront for cacheable HTTP assets and optimized origin connections; consider Global Accelerator for dynamic TCP/UDP traffic to supported endpoints. Deploy additional regional application capacity near users if latency remains unacceptable, using Route 53 latency routing and suitable data replication. Optimize payloads, compression, database queries and connection reuse. Measure real-user latency and cache hit ratio; CDN cannot eliminate origin processing or cross-region database latency.

**83. How do you troubleshoot a load balancer that does not accept HTTPS requests?**

Check listener on port 443, certificate status/hostname, TLS policy and security group ingress. Verify DNS points to the correct load balancer, NACLs and client connectivity. Use curl -v https://HOST and openssl s_client -connect HOST:443 -servername HOST. Inspect listener rules, target health and backend protocol; frontend TLS termination does not require backend HTTPS unless policy demands it. Review ELB logs and certificate renewal status.

**84. How do you implement AWS cost optimization?**

Use Cost Explorer, budgets and cost allocation tags to identify spend. Rightsize EC2/RDS, stop idle development resources, use autoscaling, Graviton where compatible and Savings Plans/Reserved Instances for predictable usage. Use Spot for fault-tolerant workloads, S3 lifecycle policies, appropriate EBS types and endpoint/NAT optimization. Remove orphaned resources only after ownership checks. Measure unit cost and reliability; commitments should follow usage analysis.

**85. Compare ALB and NLB and explain when to choose each. Discuss ACM certificates, routing and security groups.**

ALB operates at HTTP/HTTPS layer 7 with host/path routing, redirects and WAF integration. NLB operates at layer 4 for TCP/UDP/TLS, static IPs and high-throughput connection workloads. Both support ACM certificates on appropriate HTTPS/TLS listeners; NLB can also pass TLS through TCP. ALB uses security groups; NLB supports security groups when configured appropriately, with creation-time constraints. Choose based on protocol, routing and source IP requirements.

**86. How do ALB sticky sessions work? Troubleshoot load-balancer sticky-session failures.**

ALB stickiness associates requests with a target using load-balancer-generated or application cookies when configured. Enable stickiness on the target group and set suitable duration; for weighted forwarding configure target group stickiness separately if needed. Troubleshoot cookie domain/path, browser acceptance, expiration, target health and rule configuration. Test repeated requests with curl cookie jar. Prefer stateless applications or shared session storage because unhealthy targets and deployments can break affinity.

**87. What is connection draining or target deregistration delay?**

Deregistration delay allows existing requests/connections to finish after a target is removed from service, while new traffic is generally directed elsewhere. Configure target group deregistration_delay.timeout_seconds based on request duration and protocol behavior. Coordinate with ASG lifecycle hooks, ECS stop timeout or Kubernetes termination grace period. Monitor draining state and errors. Long-lived connections may need explicit shutdown handling; do not assume all requests finish before timeout.

**88. Compare AWS Config and CloudTrail.**

CloudTrail records AWS API activity and identity details for auditing; AWS Config records supported resource configurations and evaluates compliance rules. Use CloudTrail to determine who changed a security group and Config to see its configuration history and compliance. Enable appropriate trails/data events and Config recording across accounts/regions, protect logs and monitor delivery. They complement rather than replace each other.

**89. How do you route different URL paths to different application targets? Discuss whether multiple load balancers can serve different subpages.**

Use an ALB HTTPS listener with path-based rules: /api/* forwards to API target group and /images/* to image service. Host-based rules can route separate domains. Multiple load balancers can serve distinct hostnames or sit behind a routing layer such as CloudFront behaviors; DNS alone cannot route URL paths. Configure priorities, default action and health checks. Verify with curl and inspect access logs; account for path rewriting requirements.

**90. What is the purpose of appspec.yml in AWS CodeDeploy?**

appspec.yml tells CodeDeploy how to deploy an application. For EC2/on-premises it specifies files, permissions and lifecycle hooks such as BeforeInstall, AfterInstall and ValidateService. ECS/Lambda deployments use different AppSpec schemas for target revisions and hooks. Store it with the revision, validate syntax and ensure deployment agent/roles are configured. Make hooks idempotent and log failures; configure rollback on deployment failure.

**91. How do you configure application environment variables in AWS services?**

Use Lambda environment variables, ECS task definition environment/secrets, EKS ConfigMaps/Secrets or EC2 bootstrap/SSM Parameter Store depending on service. Store sensitive values in Secrets Manager or encrypted parameter store and grant workload identity access. Avoid embedding secrets in images, Git or logs. Changes may require new task revisions, pod rollout or function configuration updates. Validate environment-specific settings and rotation behavior.

**92. What are CloudWatch log groups and log streams?**

A CloudWatch log group is a logical collection sharing retention, access and encryption settings. A log stream is a sequence of events from a source such as an instance, container or Lambda execution environment. Configure retention explicitly, use structured logs and query with Logs Insights. Grant scoped write/read permissions and use subscription filters for downstream processing. Monitor ingestion failures and costs.

**93. How do you publish a custom CloudWatch metric?**

Publish using AWS CLI or SDK: aws cloudwatch put-metric-data --namespace MyApp --metric-name QueueDepth --value 42 --unit Count --dimensions Environment=prod. Use consistent dimensions, timestamps and units. Configure IAM cloudwatch:PutMetricData and alarms on the correct namespace/dimension combination. CloudWatch Agent or Embedded Metric Format can collect application/host metrics. Avoid high-cardinality dimensions that increase cost.

**94. How do you build a CI/CD pipeline using CodeBuild, CodeDeploy and CodePipeline?**

CodePipeline orchestrates source, build, approval and deployment stages. CodeBuild reads buildspec.yml to test/build artifacts, publish images or package files. CodeDeploy consumes the revision and AppSpec to deploy to EC2/ECS/Lambda with supported strategies. Use encrypted artifact bucket, scoped service roles, immutable versions and manual production approval. Configure CloudWatch logs, deployment alarms and rollback. Verify artifacts and deployment health at each stage.

**95. How do you investigate an unexpected spike in AWS billing?**

Use Cost Explorer grouped by service, region, account and usage type; compare daily/hourly trends where available. Check Cost and Usage Reports/Data Exports for resource-level detail, CloudTrail for recent changes and service metrics for traffic spikes. Investigate NAT/data transfer, idle compute, logs and unexpected scaling. If compromise suspected, contain credentials and contact AWS Support. Configure budgets and Cost Anomaly Detection; avoid deleting production resources blindly.

**96. What is AWS AppConfig and how is it used? Discuss configuration storage for a migrated monolith.**

AWS AppConfig manages validated, versioned application configuration and controlled rollout with alarms/rollback. Store nonsecret configuration in hosted configuration, S3 or supported parameter sources; use Secrets Manager for credentials. For a migrated monolith externalize environment settings and feature flags, integrate AppConfig Agent or SDK and cache last known good values. Define validators and deployment strategies. Test behavior when configuration retrieval fails.

**97. How does HTTP-to-HTTPS redirection work, and where must a valid TLS certificate be configured?**

Configure HTTP listener on port 80 to redirect to HTTPS port 443, preserving host/path/query as appropriate. Install a valid certificate on the component terminating TLS, such as ALB, CloudFront or application server. CloudFront custom certificates use ACM us-east-1; regional ALB certificates must be in its region. Backend TLS is separate if required. Verify redirect loops, hostname coverage, certificate chain and security groups.

**98. Can an S3 bucket be accessed from another AWS region? The source region us-south-1 is not a standard AWS region identifier.**

Yes, S3 buckets can be accessed from other regions with authorized requests using the correct bucket region endpoint or SDK region discovery. Cross-region data transfer charges and latency may apply. A VPC gateway endpoint is regional and does not provide arbitrary cross-region S3 routing. Use replication for local copies when justified. us-south-1 is not a standard AWS region code; verify actual region with get-bucket-location or HeadBucket.

**99. Which AWS filesystem would you choose when migrating a monolith that uses local filesystem storage?**

For shared Linux POSIX storage use EFS; for Windows SMB use FSx for Windows File Server; for specialized high-performance workloads evaluate FSx for Lustre or other FSx options. If the monolith needs a single host block device, EBS may suffice. Assess locking, permissions, latency, throughput and concurrent access. Migrate with DataSync or approved copy tools, verify metadata and test application compatibility. S3 requires application changes for ordinary filesystem semantics.

**100. Explain all AWS Elastic Load Balancing types and their use cases.**

ALB supports HTTP/HTTPS layer-7 routing; NLB supports TCP/UDP/TLS layer-4 traffic; Gateway Load Balancer distributes traffic to virtual network appliances using GENEVE; Classic Load Balancer is legacy with limited features. Select ALB for web APIs, NLB for non-HTTP or static-IP needs, GWLB for inspection appliances. Configure health checks, multi-AZ capacity, security controls and monitoring. Prefer modern load balancers for new designs.

**101. Which metrics monitor EC2 CPU and memory, and how do you collect them?**

EC2 publishes CPUUtilization and other basic metrics to CloudWatch; detailed monitoring increases frequency. Guest memory and filesystem utilization require CloudWatch Agent or another collector. Install agent, configure mem_used_percent and disk_used_percent, attach scoped IAM role and verify metrics in CWAgent namespace. Set alarms based on workload baselines. Distinguish EBS volume metrics from guest filesystem usage and avoid excessive metric dimensions.

**102. How do you set up networking in an AWS VPC? Include services required to expose an EC2 application to the internet.**

Create VPC CIDR, subnets across AZs, route tables, IGW and security groups. For a public EC2 app assign public IP and route public subnet to IGW; preferably place app in private subnets behind internet-facing ALB in public subnets. Add NAT/endpoints for outbound needs, ACM certificate and Route 53 alias. Restrict app ingress to ALB SG and configure NACLs, health checks and logging. Verify DNS, routes and target health.

**103. Where should an RDS database be deployed within a VPC?**

Deploy RDS in private DB subnets across at least two AZs using a DB subnet group. Disable public accessibility and allow engine port only from approved application security groups. Enable encryption, backups, monitoring and Multi-AZ as required. Access via private connectivity or controlled SSM forwarding for administration. Use DNS endpoint rather than fixed IP and enforce TLS. Database subnet does not need direct internet ingress.

**104. How can a user obtain authorized access to an S3 bucket?**

Grant authorized IAM principal access through identity policy, bucket policy or scoped access point, subject to explicit denies, SCPs and endpoint policies. Cross-account access normally requires both sides' authorization. For temporary object access use presigned URLs with limited lifetime and signer permissions. KMS-encrypted objects also require key permissions. Keep Block Public Access enabled unless a reviewed public use case exists. Diagnose with caller identity and policy evaluation.

**105. How do you connect AWS databases, EC2, EKS and ECS services, including using ECS Exec?**

Use VPC routing and security groups to connect EC2, EKS pods and ECS tasks to private database endpoints. Use workload-specific IAM roles, Secrets Manager and TLS. For ECS Exec enable execute command on service/task, ensure task role SSM messaging permissions and endpoint connectivity, then aws ecs execute-command --cluster CLUSTER --task TASK --container APP --interactive --command /bin/sh. Audit sessions and restrict access. EKS uses kubectl exec with RBAC; neither should replace normal deployment workflows.

**106. How do you create Lambda functions and package and deploy artifacts?**

Create a function with runtime, handler, execution role and configuration. For ZIP deployment package code and dependencies for target architecture/runtime, then aws lambda update-function-code --function-name NAME --zip-file fileb://function.zip. Larger artifacts can use S3 or ECR container images. Publish versions and aliases for controlled rollout; configure triggers, permissions, timeout and logging. Test event payloads and monitor errors. Do not package secrets.

**107. Can AMI metadata be recovered from an EBS snapshot, and what limitations apply?**

An EBS snapshot contains block data, not the full AMI registration metadata such as launch permissions, architecture, boot mode and block device mappings. If original AMI still exists inspect describe-images; otherwise use inventory/CloudTrail records and inspect restored filesystem. Register a new AMI from a suitable bootable snapshot with correct architecture, root device and boot settings. Test boot before use; metadata cannot always be reconstructed exactly.

**108. Describe what you implemented using Lambda and API Gateway in your project.**

A lab example is API Gateway exposing POST /orders, invoking Lambda to validate input and write to DynamoDB, then returning a structured HTTP response. Configure IAM permissions, authorization, throttling, CORS and CloudWatch logs. Deploy through IaC and test valid/invalid requests. Use idempotency keys for repeated submissions and alarms for errors/latency. In interviews distinguish actual project experience from this example; do not invent production results.

**109. Can an AWS CodeBuild buildspec be reused? Explain the context and constraints (source mentions Terraform).**

Yes. A buildspec can be shared across CodeBuild projects if runtime, paths, variables, roles and artifacts are compatible. Store it in source or use supported project/build overrides; parameterize environment-specific values. For Terraform run init, fmt/validate and plan, publish restricted plan artifact and use separate approved apply stage. Avoid reusing production credentials or state keys across environments. Pin build image and tool versions.

**110. Describe how you deploy applications on AWS, including supporting services used with EKS.**

A typical EKS workflow provisions VPC, IAM, cluster/node capacity and add-ons with Terraform; CI tests, scans and builds an image, pushes to ECR and updates GitOps manifests. Argo CD or approved CD deploys to EKS. Use ALB controller/Ingress, Route 53, ACM, Secrets Manager, CloudWatch/Prometheus and autoscaling as needed. Verify rollout, health and metrics, then roll back via Git if necessary. Describe only actual project experience.

### Advanced

**1. How do users access applications deployed in private subnets?**

Expose private applications through an internet-facing ALB in public subnets, forwarding to private EC2/ECS/EKS targets. Route 53 alias and ACM certificate provide DNS and TLS; target security groups permit only ALB traffic. For internal users use an internal ALB with VPN, Direct Connect or approved private access. NAT is for outbound connectivity, not inbound publishing. Verify target health, routes and authentication; keep workload IPs private.

**2. How does traffic flow from Route 53 to backend pods?**

Route 53 resolves the application hostname to an ALB alias. The client establishes HTTPS to the ALB, whose listener rules select a target group configured by AWS Load Balancer Controller from Kubernetes Ingress. In IP target mode traffic reaches pod IPs; instance mode forwards through node ports and Kubernetes service routing. Security groups, VPC CNI and readiness/health checks must align. Inspect kubectl describe ingress, endpoints and ELB target health; DNS does not forward HTTP packets itself.

**3. How do you migrate an application from a public EC2 instance to private subnets with HTTPS and high availability? How do you migrate an EC2 application from public to private subnets without downtime and with a rollback plan?**

Build private application capacity across two AZs behind a public ALB, using an approved AMI or immutable image. Replicate data and externalize sessions, configure ACM HTTPS and health checks, and restrict instance ingress to ALB SG. Test new capacity via a separate hostname. Shift traffic gradually with Route 53 weighted records or ALB target groups when both deployments can be registered. Monitor errors, latency and data consistency. Retain old capacity and reverse traffic weights for rollback; avoid incompatible database migrations. Retire public instance only after validation.

**4. How would you connect an AWS VPC to an IBM Cloud VPC?**

Use redundant IPsec site-to-site VPN connections between AWS VGW/TGW and IBM Cloud VPN gateway, or private connectivity through supported Direct Connect/IBM Direct Link partners. Allocate nonoverlapping CIDRs, configure BGP or static routes, compatible encryption parameters and firewall rules. Test tunnel failover, MTU and DNS resolution. Restrict routes to necessary prefixes and monitor tunnel health. Exact configuration depends on IBM gateway capabilities and connectivity provider.

**5. How do you resolve subnet IP exhaustion and maintain connectivity to existing instances? Can an existing subnet CIDR be extended, and can instances in a new subnet communicate with old instances?**

An existing AWS subnet CIDR cannot be expanded in place. Add a nonoverlapping secondary VPC CIDR if necessary, create larger subnets and migrate or scale workloads into them. Existing and new subnets in the same VPC can communicate through local routes subject to SG/NACL controls. For EKS consider prefix delegation, custom networking and IP utilization. Check available addresses with describe-subnets, account for reserved IPs and endpoints, and migrate gradually without deleting occupied subnets.

**6. How do you configure Transit Gateway attachments and VPC route tables? Explain attachment subnet selection and CIDR routing.**

Create a TGW and VPC attachments selecting one attachment subnet per participating AZ. Associate attachments with appropriate TGW route tables and enable propagation or static routes for permitted CIDRs. In workload subnet route tables add remote CIDR routes targeting TGW. Ensure return routes and attachment AZ coverage. For example VPC A 10.0.0.0/16 routes 10.1.0.0/16 to TGW, and B has reciprocal routing. Inspect attachment state, TGW route search and flow logs. Avoid overlapping prefixes and unintended propagation.

**7. How do you isolate traffic between VPCs attached to Transit Gateway?**

Use separate TGW route tables for production, development and shared services. Associate each attachment with its intended table and propagate only authorized prefixes; add static or blackhole routes where required. Shared services can have controlled return routes without enabling all spoke-to-spoke connectivity. Enforce SGs, NACLs and centralized inspection as appropriate. Test allowed and denied paths using Reachability Analyzer and application probes. Route segmentation is not a substitute for workload authorization.

**8. How can overlapping VPC CIDRs communicate without Transit Gateway?**

VPC peering cannot connect overlapping CIDRs. For service-specific access use PrivateLink: expose a provider service through NLB and create interface endpoints in consumer VPCs, which use local IPs. For broader connectivity use carefully designed NAT/proxy appliances translating overlapping addresses into unique ranges, or renumber networks. Validate DNS, return paths and application protocol compatibility. PrivateLink is not general bidirectional network routing.

**9. How do you allow VPC A to initiate connections to VPC B while preventing B from initiating connections to A?**

Provide routes in both directions for response traffic, but configure B's security group to permit inbound connections only from approved A sources and A's security group to deny unsolicited inbound from B. Stateful SGs automatically permit responses to established connections. NACLs are stateless and require return-port rules; avoid relying on routes alone for directionality. Use application authentication and test both initiation directions. Existing unrelated rules must also be reviewed.

**10. How do you troubleshoot RDS performance issues?**

Start with CloudWatch CPUUtilization, FreeableMemory, DatabaseConnections, storage latency/IOPS and replica lag. Use CloudWatch Database Insights or available engine performance tools to identify top SQL and waits. Inspect slow query logs, execution plans, indexes, locks and connection pool behavior. Determine whether bottleneck is CPU, memory, I/O or contention before resizing. Test query/index changes and monitor regression. Use RDS Proxy for connection storms, replicas for suitable reads and storage tuning for I/O constraints.

**11. How would you restrict an RDS database to one concurrent user session?**

Enforce limits at the database role or application pool rather than security groups, which cannot count SQL sessions. PostgreSQL supports ALTER ROLE app CONNECTION LIMIT 1; MySQL supports per-account MAX_USER_CONNECTIONS settings. Engine-specific privileges and administrative exceptions apply. A single connection can serialize requests and reduce availability, so use only when required. Test concurrent login behavior and consider a queue or transaction-level lock if the actual requirement is single-operation concurrency.

**12. How do you perform an RDS major engine version upgrade? Discuss MySQL major-version upgrade; source version 7.0 is questionable.**

Verify supported upgrade paths with describe-db-engine-versions and engine release notes; MySQL 7.0 is not a standard MySQL major release. Snapshot and test restore, check compatibility of SQL, drivers, parameter groups and extensions, and run prechecks. Set target engine_version and allow_major_version_upgrade=true when using Terraform for supported RDS instances. Use RDS Blue/Green Deployments where supported or a maintenance window. Monitor replication/upgrade events and validate queries. Major-version downgrade generally requires restoring or migrating to a separate instance.

**13. How do you optimize costs specifically for ECS, RDS and ElastiCache?**

For ECS rightsize task CPU/memory, autoscale, use Fargate Spot or EC2 Spot for interruptible workloads and commitments for stable usage. For RDS rightsize instance/storage, optimize queries, use reserved capacity where suitable and remove unused replicas after review. For ElastiCache rightsize nodes/shards, tune TTL and eviction, use reserved nodes or serverless based on traffic profile. Monitor utilization, latency and unit costs; do not sacrifice required redundancy blindly.

**14. How do you configure a cross-region RDS read replica between India and London?**

For supported RDS engines create a cross-region read replica from source ap-south-1 to destination eu-west-2 using source DB ARN, destination subnet group, security groups and KMS key as applicable. Enable source automated backups and verify engine/version support. Example CLI in destination region: aws rds create-db-instance-read-replica --db-instance-identifier london-replica --source-db-instance-identifier SOURCE_ARN --region eu-west-2. Supply required encryption/network options. Monitor ReplicaLag and test promotion; replication is asynchronous and incurs transfer/standby costs.

**15. How do you migrate an RDS database with minimal downtime? Explain ongoing data synchronization during migration.**

Use AWS DMS full load plus CDC or supported native replication/Blue-Green deployment. Assess schema, extensions and data types, prepare target, enable source transaction logging and configure replication connectivity/permissions. Run initial load while source serves traffic, then continuously replicate changes. Validate row counts, checksums and application queries. At cutover quiesce writes, wait for CDC lag to reach acceptable bounds, switch endpoint and resume. Keep source protected for rollback; reverse replication requires explicit planning.

**16. How do you migrate an on-premises PostgreSQL database to the cloud?**

Assess PostgreSQL versions, extensions, roles, size and downtime requirements. Establish VPN/Direct Connect or secure approved connectivity. For small databases use pg_dump/pg_restore; for low downtime use native logical replication or AWS DMS full load + CDC to RDS/Aurora PostgreSQL. Migrate schema, sequences, roles and unsupported objects separately as needed. Validate data and performance, freeze writes at cutover and switch application secrets/DNS. Test backups and rollback; monitor replication slots and WAL growth.

**17. How do you verify data loss during database failback?**

Record last committed transaction markers or application event IDs before failover, compare source/target replication positions and reconcile transaction counts, checksums and business ledgers. PostgreSQL WAL LSN or MySQL GTID/binlog positions can help identify replication gaps, but application-level reconciliation is essential. Freeze writes before failback and synchronize changes from the promoted primary. Investigate missing or duplicate transactions and restore/replay only verified records. Document actual RPO; do not infer zero loss from healthy status alone.

**18. How do you promote a cross-region RDS read replica during regional failure while controlling standby costs?**

Maintain a cross-region read replica with capacity sized for DR objectives, potentially smaller than primary if tested and resize time fits RTO. Monitor lag and replication health. During outage confirm primary fencing, promote replica using aws rds promote-read-replica --db-instance-identifier NAME --region REGION, update application endpoint/secrets and scale if required. Validate writes and data consistency. Promotion breaks replication; rebuild reverse replication for failback. Compare warm standby with snapshot-based recovery for cost/RPO tradeoffs.

**19. How do you preserve transaction consistency and handle in-flight writes during database failover?**

Use database transactions and durable commit semantics, application idempotency keys and retry policies for ambiguous outcomes. During planned failover quiesce writes and wait for replication catch-up; during unplanned failover fence old primary to avoid split brain. Reconnect clients through supported endpoints/proxy and retry only operations that can be safely deduplicated. Reconcile in-flight transactions against durable business records and outbox events. Synchronous and asynchronous replication have different loss guarantees; measure RPO and test failures.

**20. Why might an IAM administrator be denied S3 access?**

AdministratorAccess does not override explicit denies. Check SCPs, permissions boundaries, session policies, bucket policy, VPC endpoint policy, Block Public Access and KMS key policy. Cross-account objects may have ownership or resource-policy constraints. Run aws sts get-caller-identity and inspect CloudTrail error context; use IAM policy simulator where applicable, noting its limitations. Correct the narrow policy conflict rather than disabling organizational controls. For SSE-KMS access verify decrypt permission and key trust.

**21. How do you inventory EC2 instances and attached EBS volumes across 50–60 AWS accounts?**

Use AWS Organizations to enumerate accounts and assume a read-only inventory role in each, then enumerate enabled regions and call DescribeInstances and DescribeVolumes with pagination. Join volume attachments to instance IDs and record account, region, tags, encryption, size and state. AWS Config aggregator or Resource Explorer can supplement inventory. Handle throttling with bounded concurrency/backoff and record inaccessible accounts explicitly. Store encrypted results centrally and schedule reconciliation; never assume one region covers all resources.

**22. When would you host a frontend on S3 and CloudFront instead of EKS?**

Use S3 + CloudFront for static HTML/CSS/JS or a client-rendered SPA that does not need server-side execution. It reduces cluster overhead and provides edge caching. Use private S3 origin with OAC, ACM, WAF and versioned assets. EKS is appropriate for server-side rendering, dynamic runtime or tightly coupled services requiring Kubernetes. A hybrid design serves static frontend through CloudFront and API through ALB/EKS. Configure CORS, cache policy and authentication carefully.

**23. Design an event-driven data ingestion architecture using S3, Lambda and SNS.**

Upload objects to an encrypted S3 input bucket/prefix. S3 events invoke Lambda directly or through SQS/EventBridge for buffering; Lambda validates metadata, processes objects and publishes status to SNS for subscribers. Store processing state in DynamoDB using object version/event identity for idempotency. Separate output prefix to avoid recursive triggers. Configure retries, DLQ where supported, concurrency, least-privilege IAM and CloudWatch alarms. For large/long jobs use Step Functions or container workers. Test duplicate and out-of-order events.

**24. How do you protect backups against simultaneous regional and multi-cloud outages?**

Define RPO/RTO and maintain independent encrypted backups across accounts, regions and, when justified, a second cloud or offline immutable storage. Use AWS Backup cross-region/account copies and Vault Lock or S3 Object Lock as appropriate. Keep independent credentials and key recovery procedures; avoid shared failure domains. Verify export formats and restore compatibility in the alternate cloud. Regularly test restoration, checksum integrity and application recovery. Replication alone may propagate corruption, so retain point-in-time versions.

**25. How do you accelerate large S3 uploads and verify uploaded parts after an interrupted multipart upload?**

Use multipart upload with parallel parts, suitable part size and retries; consider S3 Transfer Acceleration for geographically distant clients after measuring cost/performance. Persist upload ID and part numbers/ETags. After interruption call aws s3api list-parts --bucket BUCKET --key KEY --upload-id ID and compare uploaded parts with local manifest/checksums, then upload missing parts and complete using ordered part metadata. Multipart ETag is not generally a whole-file MD5. Use supported checksum validation and lifecycle abort rules for abandoned uploads.

**26. How do you configure Auto Scaling based on memory and disk utilization?**

Install CloudWatch Agent on ASG instances to publish memory and filesystem utilization with consistent dimensions, including AutoScalingGroupName where configured. Create an aggregate metric or metric math representing per-instance utilization and use target tracking when metric scales proportionally with capacity, or step scaling alarms otherwise. Disk fullness may require storage expansion/cleanup rather than adding instances if data is local. Configure warmup, cooldown and min/max bounds. Test scaling under load and monitor missing metrics.

**27. How do you roll out a new AMI using an Auto Scaling group launch template?**

Build and test a new AMI, create a new launch template version referencing it, and update ASG to the explicit version. Start instance refresh with minimum healthy percentage, warmup, checkpoints and alarms/rollback settings where supported. Example: aws autoscaling start-instance-refresh --auto-scaling-group-name GROUP. Verify new instances boot, register healthy and serve traffic before old capacity drains. Retain previous AMI/template and roll back if metrics degrade. Ensure capacity quotas and compatible data migrations.

**28. How do you handle slow EC2 initialization and premature replacement during Auto Scaling?**

Measure boot and application readiness using cloud-init logs, ASG activities and target health. Increase health check grace period and default instance warmup based on measured initialization; use lifecycle hooks to hold instances in Pending:Wait until bootstrap completes, with heartbeat and timeout handling. Bake dependencies into AMIs, use reliable private artifact access and avoid slow startup downloads. Configure meaningful readiness checks and monitor failures. Do not mask genuine unhealthy instances with unlimited grace periods.

**29. How do you design a serverless application using AWS Lambda? Give a real-world Lambda use case.**

Example: an order-processing API uses API Gateway for authenticated requests, Lambda for validation and business logic, DynamoDB for durable records, SQS for asynchronous fulfillment and SNS for notifications. Use conditional writes/idempotency keys, least-privilege execution roles, encryption and DLQ/redrive. Deploy with Terraform/SAM, publish versions and aliases, configure concurrency and alarms. Use Step Functions for multi-step workflows and S3 for large payloads. Load-test quotas and retry behavior; avoid claiming exactly-once execution.

**30. How do you shift traffic between EKS clusters in different regions during an outage?**

Deploy independent EKS clusters and ALBs in two regions, with replicated images/configuration and a data strategy that supports failover. Route 53 failover/weighted aliases or Global Accelerator direct traffic to healthy regional endpoints. Monitor application-level health rather than only cluster status. During outage fence writes if necessary, promote data tier, confirm secondary capacity and shift traffic. Validate errors, latency and data consistency. Restore replication and perform controlled failback; DNS caching can delay convergence.

**31. How do you optimize AWS Lambda cold starts?**

Reduce package size and initialization work, reuse SDK clients outside handler, avoid unnecessary network calls and choose suitable memory/architecture. Use provisioned concurrency for latency-critical predictable traffic or SnapStart for supported runtimes/configurations after checking compatibility. Monitor Init Duration and p95/p99 latency; tune memory with benchmarks. Keep connections resilient to reuse and initialization snapshots. VPC connectivity and downstream latency should be measured separately. Balance latency gains against provisioned concurrency cost.

**32. How do you transfer payloads between Lambda functions in different AWS accounts?**

For synchronous cross-account calls grant caller role lambda:InvokeFunction on target ARN and target resource policy permission for the authorized principal/account, or assume a scoped role in destination. For asynchronous decoupling use cross-account EventBridge bus, SNS/SQS or S3 with resource policies and KMS permissions. Pass small payloads directly and large payloads via authorized S3 references. Validate schema, correlation IDs, idempotency and retries. Avoid broad account-wide trust and log sensitive payloads only when approved.

**33. How do you diagnose an unreachable EC2 instance after ruling out security groups?**

Check EC2 system/instance status, subnet route table, NACLs, public IP/IGW or VPN/TGW connectivity, DNS and host firewall. Verify SSH daemon or application listener and CPU/memory/disk pressure. Use SSM Session Manager, EC2 serial console where supported, or instance console output for diagnosis. VPC Reachability Analyzer can identify configuration path issues but not application health. Inspect flow logs and return routing. For boot failure snapshot root volume and use controlled recovery.

**34. How do you troubleshoot intermittent external API connectivity from a Lambda payment application while preventing duplicate payments?**

Check Lambda errors, duration, timeout, DNS, NAT gateway metrics, VPC routes, security controls and external API status. Set bounded connect/read timeouts and exponential backoff with jitter. Use a durable payment idempotency key passed to provider, conditional database writes and transaction state machine; on ambiguous timeout query provider status before retrying. Queue retries and route unresolved cases to reconciliation/DLQ. Never blindly retry non-idempotent charges. Monitor duplicate attempts, latency and payment ledger consistency.

**35. Explain a highly available three-tier architecture in AWS. Include security protocols for each tier.**

Use Route 53 and CloudFront/WAF where appropriate, public ALB across AZs with ACM HTTPS, private app ASG/ECS/EKS and private Multi-AZ RDS. Permit client-to-ALB TCP 443, ALB-to-app only on required port with TLS where required, app-to-DB only engine port with TLS. Use security group references, IAM roles, Secrets Manager, KMS, private endpoints and controlled egress. Add autoscaling, backups, CloudWatch alarms and deployment rollback. Test AZ failure and recovery.

**36. Design a two-tier application architecture in AWS.**

A two-tier design can combine web/application logic on private EC2 or containers behind public ALB, with a separate private RDS data tier. Deploy across AZs, use HTTPS, restricted SGs, IAM roles and encrypted storage. Scale application tier horizontally and use Multi-AZ DB plus replicas as needed. Externalize sessions and secrets, monitor health and backups. For a small internal application an internal ALB may suffice; avoid exposing database directly.

**37. How do you design disaster recovery with RTO, RPO, failover and traffic redirection?**

Define business RTO (maximum acceptable recovery time) and RPO (maximum acceptable data loss). Choose backup/restore, pilot light, warm standby or multi-site active-active accordingly. Replicate artifacts, infrastructure definitions, secrets and data to recovery region; use Route 53/Global Accelerator for traffic redirection. Document failover order, primary fencing, data promotion, capacity and validation. Test regularly, measure actual recovery and plan failback. Maintain independent immutable backups for corruption scenarios.

**38. Explain AWS Elastic Disaster Recovery architecture, failover and failback.**

AWS Elastic Disaster Recovery replicates source server block data through an agent to a low-cost staging area in AWS, using replication servers and staging EBS volumes. Configure source connectivity, launch settings, IAM and recovery subnets. Monitor replication lag, run non-disruptive recovery drills and launch recovery instances at chosen recovery points during disaster. Redirect traffic after validation. Failback uses supported reverse replication/failback procedures and requires source readiness and controlled cutover. DRS does not automatically guarantee application-consistent recovery across all servers.

**39. How do you recover application traffic when a region hosting an AWS load balancer fails?**

A regional ALB cannot itself survive complete regional outage. Preprovision another region with independent ALB and application capacity, replicate data and configure Route 53 failover or Global Accelerator endpoints. On outage verify secondary application and data readiness, promote database if needed and redirect traffic. Monitor health and client DNS caching; retain primary fencing to avoid split brain. Test regional failover regularly and automate recovery steps with approval controls.

**40. How do you securely access multiple AWS accounts without access keys?**

Use IAM Identity Center for workforce SSO and permission sets mapped to accounts; use short-lived STS AssumeRole credentials for automation and cross-account access. CI can use OIDC federation with repository/branch-scoped trust conditions. EC2/ECS/EKS workloads use appropriate roles or workload identity. Enforce MFA, least privilege, SCPs and CloudTrail auditing. Example aws sso login --profile prod-readonly followed by aws sts get-caller-identity --profile prod-readonly. Avoid long-lived access keys.

**41. How do you troubleshoot SQS processing slowness?**

Inspect ApproximateAgeOfOldestMessage, visible/not-visible messages, send/receive/delete rates and consumer errors. Check consumer capacity, batch size, long polling, visibility timeout and downstream latency. Scale consumers based on backlog per worker, tune concurrency and use partial batch failure handling where supported. For FIFO check message group distribution and ordering bottlenecks. Configure DLQ/redrive for poison messages and idempotent processing. Do not purge queue to fix slowness.

**42. How do you configure cross-account AWS resource access and network connectivity? Scenario: connect 200 EC2 instances across ten accounts.**

Use Organizations with dedicated networking account and share TGW through AWS RAM; attach each account VPC with nonoverlapping CIDRs, segmented TGW route tables and approved propagation. Configure workload subnet routes, security groups and centralized DNS/inspection as needed. Use IAM cross-account roles and resource policies separately for API access. Inventory 200 instances, test connectivity by segment and monitor flow logs. Avoid full mesh peering complexity and unrestricted east-west traffic.

**43. How do AWS landing zones, Control Tower, guardrails and service control policies work together?**

A landing zone establishes multi-account structure, identity, logging, security and network baselines. Control Tower automates supported landing-zone setup and account enrollment with controls. Preventive controls can use SCPs or other mechanisms; detective controls evaluate compliance, and proactive controls can check supported provisioning requests. SCPs limit maximum available permissions but do not grant access. Organize OUs by environment/risk, centralize audit logs and manage exceptions. Test controls before broad rollout.

**44. How would you design a highly available application for Black Friday traffic?**

Use CloudFront caching, WAF rate controls, multi-AZ ALB and autoscaling application capacity with pre-scaling for known demand. Use queues to absorb asynchronous spikes, cache hot reads, optimize database and connection pools, and provision quotas ahead of event. Load-test realistic traffic and failure modes, implement graceful degradation and circuit breakers. Monitor business and technical metrics with on-call runbooks. Use staged deployments and rollback; protect checkout idempotency and inventory consistency.

**45. How do you connect on-premises infrastructure to AWS for secure file transfers?**

Use Site-to-Site VPN for encrypted connectivity or Direct Connect for predictable private bandwidth, with encryption where required. For file transfers use AWS Transfer Family SFTP, DataSync for managed bulk/incremental transfer, or S3 APIs over secure connectivity. Configure IAM, SSH keys/certificates, bucket policies, KMS and audit logs. Verify integrity, throughput, retry behavior and retention. Use redundant links for critical transfers and avoid exposing unrestricted file servers.

**46. How do you control AWS costs for ML training and inference workloads?**

Select appropriate CPU/GPU/accelerator instance types through benchmarks. Use Spot for checkpointable training, managed training jobs that stop after completion, autoscaling inference endpoints or serverless/asynchronous inference where compatible. Optimize model size, batching and utilization; use commitments for stable demand. Apply S3 lifecycle, budgets, tags and idle endpoint cleanup. Monitor cost per training run/inference and latency/accuracy constraints. Preserve checkpoints and avoid interrupting critical non-resumable jobs.

**47. How do you migrate an on-premises application to AWS?**

Discover dependencies, inventory data and classify migration strategy (rehost, replatform, refactor, etc.). Build landing zone, network connectivity, IAM and security baselines. Use Application Migration Service for supported server rehosting, DMS for databases and DataSync for files. Pilot and test performance, security and recovery. Replicate changes, schedule cutover, validate and retain rollback path. Modernize incrementally after stabilization and decommission source only after approval.

**48. Automate EC2 log delivery to S3 and send a CloudWatch CPU alarm notification.**

Attach an EC2 role permitting required CloudWatch Logs/metrics and S3 operations. Install CloudWatch Agent for application logs and use a supported delivery/export pipeline or Fluent Bit S3 output for archival with buffering and encryption. Create SNS topic/subscription and confirm it, then configure alarm on AWS/EC2 CPUUtilization with InstanceId dimension, threshold and evaluation periods, alarm action SNS ARN. Test log arrival and alarm delivery; configure retention, least privilege and missing-data behavior.

**49. Design availability, scalability and security for a trading application onboarded to AWS.**

Design across AZs with low-latency application paths, resilient load balancing, appropriately sized compute and durable transactional storage. Use private networking, TLS, IAM, KMS, WAF/DDoS protections and audited access. Separate order ingestion from asynchronous processing where latency allows; enforce idempotency, sequence integrity and reconciliation. Monitor p99 latency, throughput, errors and business correctness. Define RTO/RPO and test regional recovery, capacity and failover. Meet applicable financial compliance and data residency requirements; avoid claiming zero latency or zero loss without evidence.

**50. Design a highly available, fault-tolerant AWS system, including ECS on Fargate or EKS.**

Use Route 53, CloudFront/WAF and multi-AZ ALB feeding ECS Fargate services or EKS workloads distributed across AZs. Configure autoscaling, health/readiness checks, deployment rollback, private subnets and scoped workload identities. Use Multi-AZ RDS or suitable DynamoDB design, SQS for decoupling and ElastiCache where justified. Add encrypted backups, Secrets Manager, CloudWatch/Prometheus, alarms and IaC. For regional DR replicate data/artifacts and provision secondary capacity according to RTO/RPO. Test AZ failure, dependency outages and recovery; distinguish high availability from disaster recovery.

> Coverage: 179 of 179 question groups.
