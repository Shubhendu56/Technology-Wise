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

> Coverage: 39 of 179 question groups. Remaining questions pending.
