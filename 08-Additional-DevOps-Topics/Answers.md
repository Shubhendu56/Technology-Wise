# Additional DevOps Topics — Answers

### Beginner

**1. What is Ansible Tower?**

Ansible Tower is the former commercial web/API management layer for Ansible, now represented by automation controller in Red Hat Ansible Automation Platform. It provides RBAC, credentials, inventories, job templates, schedules and audit logs. AWX is the upstream project. Create an inventory and project, associate a credential with a job template, and launch a playbook; review job output and limit execution to authorized hosts.

**2. Compare static and dynamic Ansible inventories.**

Static inventory explicitly lists hosts in INI or YAML; dynamic inventory queries a provider such as AWS EC2 and groups hosts by tags. Static works for stable labs; dynamic avoids stale IPs in elastic environments. Use `ansible-inventory -i inventory.ini --graph` or configure an amazon.aws.aws_ec2 inventory plugin and run `ansible-inventory -i aws_ec2.yml --graph`. Grant read-only discovery permissions.

**3. Compare Terraform and Ansible and explain how they work together.**

Terraform provisions infrastructure through declarative resources and state; Ansible configures systems through tasks and modules, typically over SSH or APIs. Provision EC2 and networking with Terraform, export instance identifiers or discover tags dynamically, then run `ansible-playbook -i aws_ec2.yml configure.yml`. Keep ownership distinct to avoid conflicting changes; protect Terraform state and Ansible credentials.

**4. Compare Ansible and Salt (SaltStack), including practical experience.**

Ansible commonly uses agentless SSH and YAML playbooks; Salt supports master/minion event-driven management and also agentless modes. Salt is useful for rapid event-driven operations across large fleets; Ansible is straightforward for provisioning workflows. A lab comparison could run `ansible all -m ping` versus `salt '*' test.ping`. This is an illustrative comparison, not a claim of personal experience.

**5. What is an Ansible inventory file and how do you group hosts?**

Inventory defines managed hosts, groups and variables. Example INI: `[web]` followed by `web1 ansible_host=10.0.1.10`, then `[db]` and `db1 ansible_host=10.0.2.10` on separate lines. Use group_vars/web.yml for shared settings. Run `ansible web -i inventory.ini -m ping`; keep passwords in Vault or an approved secret store.

**6. Compare import and include in Ansible.**

Imports are statically expanded during parsing; includes are dynamically evaluated at execution time. Use `import_tasks: common.yml` for fixed structure and `include_tasks: '{{ ansible_os_family }}.yml` for runtime selection. Dynamic includes support loops; tag and conditional propagation differ. Check `ansible-playbook site.yml --list-tasks` and test both branches.

**7. Explain Ansible block, rescue and always; clarify the source term release_on.**

A block groups tasks and common directives; rescue runs after a task failure in the block; always runs regardless of block/rescue outcome in normal execution. Example: deploy inside block, restore previous configuration in rescue, remove temporary files in always. Unreachable hosts and invalid task definitions are not ordinary rescued failures. `release_on` is not a standard block directive; clarify the intended module or product.

**8. What is a service connection and how does it differ from a connection string?**

A service connection is a managed CI/CD identity and endpoint configuration, such as Azure DevOps connecting to Azure via workload identity federation. A connection string contains endpoint and possibly credentials used by an application or client to connect to a service. Prefer short-lived identity over embedded secrets; authorize only required pipelines and scope access.

**9. What is an ideal error-budget burn rate?**

Burn rate equals observed bad-event fraction divided by allowed bad-event fraction. A rate of 1 consumes budget exactly over the SLO window; below 1 preserves budget. For 99.9% SLO, 1% errors means 10x burn. There is no universal ideal alert threshold: use multi-window alerts and business impact to distinguish fast incidents from slow degradation.

**10. Compare IPv4 and IPv6; explain IPv4 address ranges.**

IPv4 uses 32-bit addresses, IPv6 128-bit addresses. IPv4 private ranges are 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16; 127.0.0.0/8 is loopback, 169.254.0.0/16 link-local. IPv6 supports much larger addressing and uses neighbor discovery instead of ARP. Inspect `ip -4 addr`, `ip -6 addr`, and routes; use CIDR rather than legacy classful assumptions.

**11. Explain the OSI model.**

The seven layers are physical (signals), data link (frames/MAC), network (IP routing), transport (TCP/UDP), session (dialogue), presentation (encoding/encryption concepts), application (HTTP/DNS). Troubleshoot bottom-up: link, `ip route`, `ping`, `ss -lnt`, then `curl -v`. Real protocols do not always map perfectly to the conceptual layers.

**12. Compare a directory and a mount point.**

A directory is a filesystem namespace entry; a mount point is a directory where another filesystem is attached. Mounting hides existing directory contents until unmounted. Use `findmnt`, `lsblk -f`, `df -h` and `mount` to inspect. Use UUIDs in /etc/fstab for persistent mounts and validate with `mount -a` after review.

**13. What is a process ID (PID)?**

A PID identifies a process within a PID namespace. Linux can reuse PIDs after exit. Inspect `ps -p PID -o pid,ppid,cmd` and `/proc/PID/status`. Send SIGTERM with `kill PID` for graceful shutdown; SIGKILL only if needed. Containers can have different PID mappings from the host.

**14. Compare IaaS and SaaS deployment models in your project.**

IaaS supplies virtual infrastructure (e.g. EC2), leaving OS and application management to the customer. SaaS delivers a managed application (e.g. hosted issue tracking). An illustrative project runs application workers on EC2 while using hosted collaboration tools. Compare patching responsibility, control, cost and compliance; do not claim this as actual project experience.

**15. Explain Apache Hadoop and its ecosystem.**

Hadoop is a distributed data processing ecosystem. HDFS stores replicated blocks, YARN manages resources, and MapReduce processes data in parallel. Hive provides SQL-like analytics; Spark can run on YARN. Inspect `hdfs dfs -ls /` and `yarn application -list`. Protect data with authentication, authorization and encryption; replication is not a substitute for backups.

**16. What is a personal access token (PAT) in source control?**

A PAT is a revocable credential for API or Git operations. Prefer fine-grained tokens limited to necessary repositories and permissions, with expiry. Store in credential manager or CI secret store, never in URLs committed to Git. For automation prefer workload identity or GitHub App tokens where supported; revoke exposed tokens immediately.

**17. What is log rotation and how does a logrotate job work?**

Log rotation limits disk consumption by renaming, compressing and deleting old logs. logrotate reads rules under /etc/logrotate.conf and /etc/logrotate.d, commonly invoked by a timer or cron. Configure daily, rotate 7, compress and appropriate create/postrotate behavior. Test `logrotate -d /etc/logrotate.conf`; ensure the application reopens logs or use supported rotation mechanisms.

**18. What is A/B testing?**

A/B testing randomly assigns users to variants to compare a predefined outcome such as conversion. Maintain stable assignment, sample size, guardrails and statistical analysis. A canary primarily reduces deployment risk; A/B primarily tests a hypothesis. Use feature flags and track variant-specific metrics, privacy and rollback conditions.

**19. Compare reverse and forward proxies.**

A forward proxy acts on behalf of clients, often controlling outbound access; a reverse proxy fronts servers, providing routing, TLS termination and load balancing. Example: corporate egress proxy versus NGINX in front of an API. Test with `curl -x http://proxy:3128 https://example.com` for a forward proxy and `curl -I https://api.example.com` for reverse proxy behavior.

**20. Explain platform as a service (PaaS); source does not specify further questions.**

PaaS provides a managed application runtime and deployment platform, reducing OS and infrastructure management. Examples include Azure App Service and Google App Engine. Deploy code or an image, configure environment and scaling, monitor health and logs. Trade-offs include platform constraints and portability; customer still owns application security and data.

**21. What is chaos engineering?**

Chaos engineering tests resilience through controlled experiments with a hypothesis, steady-state metrics, limited blast radius and stop conditions. For example, in staging delete one replica and verify latency and error-rate SLOs while the controller replaces it. Start small, obtain authorization, and document findings and remediation.

**22. Explain stdin, stdout and stderr.**

Linux file descriptors 0, 1 and 2 are stdin, stdout and stderr. Example `command < input.txt > output.log 2> error.log`; `command > all.log 2>&1` combines output streams. Pipes connect stdout to another command's stdin. Preserve stderr for troubleshooting and avoid exposing secrets in logs.

**23. What is CORS (Cross-Origin Resource Sharing)?**

CORS is a browser-enforced mechanism allowing cross-origin requests when servers return appropriate Access-Control-Allow-* headers. Some requests trigger an OPTIONS preflight. Configure explicit trusted origins, methods and headers; credentials cannot be combined with wildcard allowed origin. Test `curl -i -X OPTIONS -H 'Origin: https://app.example.com' -H 'Access-Control-Request-Method: POST' https://api.example.com`. CORS is not authentication.

**24. Compare ingress and egress traffic. Describe ingress and egress rules you configured.**

Ingress is incoming traffic and egress outgoing traffic relative to a boundary. Example AWS security group allows inbound TCP 443 from an ALB security group and outbound TCP 5432 to a database security group; stateful return traffic is allowed automatically. Kubernetes NetworkPolicy can restrict pod ingress and egress with a supporting CNI. These are illustrative rules, not claims of personal implementation.

**25. Explain disk I/O and how to assess it.**

Disk I/O is reading and writing storage. Assess IOPS, throughput, latency and queue depth with `iostat -xz 1`, `pidstat -d 1` and `df -h`. Compare with storage limits and application latency. High utilization alone is not proof of saturation on parallel devices; investigate slow queries, excessive logging or provisioned IOPS.

**26. What is CPU throttling?**

CPU throttling limits execution when a cgroup consumes its CPU quota. Inspect cgroup v2 `cpu.stat` for nr_throttled and throttled_usec and correlate with application latency. In Kubernetes compare throttled-period metrics and CPU limits. Right-size resources after load testing rather than removing limits indiscriminately.

**27. What is a scraper? (Source does not specify whether it means metrics scraping or another type.)**

In monitoring, a scraper periodically retrieves metrics from endpoints, e.g. Prometheus GET /metrics. Configure scrape targets and intervals, check `up` and scrape duration, and troubleshoot DNS, TLS and authentication. In other contexts a scraper extracts web content; the source question does not specify which, so clarify before assuming.

**28. What are microservices?**

Microservices split a system into independently deployable services around business capabilities, communicating via APIs or messaging. Benefits include independent scaling and release; costs include network failures, distributed data consistency and observability. Example order service publishes an event to inventory; use idempotency, timeouts, tracing and contract tests.

**29. Compare deployment strategies by cost.**

Recreate generally needs least duplicate capacity but causes downtime; rolling updates require surge capacity and careful compatibility; blue-green may temporarily double capacity; canary needs incremental capacity and traffic routing. Compare compute, load balancer, data migration and operational costs alongside outage risk. Choose based on SLO and rollback needs.

**30. What is an iteration limit? (Source does not specify context.)**

An iteration limit caps repetitions of a loop, retry, optimization or reconciliation process. For example, retry an API request at most five times with exponential backoff and jitter, then fail visibly. It prevents infinite loops and resource waste. The source lacks context, so clarify whether it refers to a specific tool or algorithm.

**31. What is a Terraform state file interpreter? Source terminology is unclear.**

Terraform has no standard component called a state file interpreter. Terraform reads state to map resource addresses to remote objects and attributes. Use `terraform state list`, `terraform state show ADDRESS` and `terraform show -json` for inspection. State can contain secrets; avoid manual edits and use supported state commands with locking and backups.

**32. Compare horizontal and vertical scaling.**

Horizontal scaling adds instances or replicas, distributing traffic through a load balancer; vertical scaling increases CPU or RAM on an existing instance. Horizontal scaling suits stateless APIs and improves redundancy but requires external session state and coordination. Vertical scaling is simpler for some databases but has hardware ceilings and may require downtime. In Kubernetes use `kubectl scale deployment api --replicas=5` for horizontal scaling; change resource requests and limits for vertical sizing. Measure latency, saturation and cost before choosing.

**33. What is a REST API?**

REST is an architectural style for resource-oriented network APIs, commonly using HTTP. Clients address resources such as `/orders/42` and use GET, POST, PUT, PATCH and DELETE according to their semantics. Requests should be stateless; responses use status codes and representations such as JSON. Example: `curl -i https://api.example.com/orders/42`. Use TLS, authentication, authorization, pagination and appropriate caching. GET is safe and idempotent; PUT and DELETE are idempotent in intended effect, while POST generally is not.

**34. What are the disadvantages of each Kubernetes deployment model?**

Assuming deployment model means rollout strategy: Recreate causes downtime; RollingUpdate can expose incompatible versions simultaneously and needs spare capacity; blue-green duplicates infrastructure and complicates database compatibility; canary requires traffic control, reliable metrics and longer rollout management. Kubernetes Deployment directly supports Recreate and RollingUpdate; blue-green/canary usually use separate workloads and routing or a rollout controller. Inspect `kubectl rollout status deployment/api`; rollback with `kubectl rollout undo deployment/api` when application and schema compatibility permit.

**35. What are the disadvantages of EBS volumes in EKS?**

EBS volumes are zonal, so a pod using one cannot simply move to another AZ. Most EBS volumes support attachment to one instance at a time, and Kubernetes ReadWriteOnce does not imply one pod only. Attachment limits, provisioning delays, IOPS/throughput ceilings and snapshot costs matter. Use EBS CSI with WaitForFirstConsumer, inspect `kubectl describe pvc data` and pod events, and replicate application data across AZs for HA. Use EFS where shared multi-AZ filesystem semantics are appropriate.

**36. Compare stateless and stateful applications.**

Stateless applications do not rely on durable local state between requests; replicas are interchangeable and can be scaled behind a Service. Stateful applications need persistent data or stable identity, e.g. databases. Kubernetes Deployments suit stateless APIs; StatefulSets provide stable names and per-replica PVCs. Check `kubectl get deploy,sts,pvc`. StatefulSet alone does not provide database replication or backups; configure these separately. Externalizing sessions to a shared store can simplify horizontal scaling.

**37. What is Azure Application Gateway and how does it handle HTTP and HTTPS encryption?**

Azure Application Gateway is a regional layer-7 HTTP(S) load balancer with host/path routing, health probes and optional WAF. TLS can terminate at its HTTPS listener, then traffic can use HTTP or be re-encrypted to HTTPS backends. For end-to-end TLS configure backend HTTPS settings, trusted certificate chain and correct hostname/SNI. Inspect `az network application-gateway show-backend-health -g RG -n GW`; unhealthy probes, certificate mismatch or blocked network paths can cause 502 responses.

**38. Explain Azure hub-and-spoke topology.**

A hub VNet hosts shared connectivity and security services such as VPN/ExpressRoute gateways, Azure Firewall and DNS resolvers; spoke VNets host isolated workloads. Peer spokes to the hub and configure user-defined routes to approved inspection paths. Peering is not inherently transitive; gateway transit and forwarding must be configured where needed. Use `az network vnet peering list -g RG --vnet-name HUB` to inspect links. Avoid overlapping CIDRs and validate effective routes, DNS and firewall rules.

**39. What is an Azure service principal? Give an example.**

A service principal is an application identity in a Microsoft Entra tenant, used for noninteractive authentication and Azure RBAC. For example a CI pipeline may deploy resources using a service principal assigned Contributor only on its target resource group. Prefer workload identity federation over long-lived client secrets. Inspect `az ad sp show --id APP_ID` and `az role assignment list --assignee APP_ID`. An app registration defines the application; the service principal is its tenant-local identity.

**40. What is Azure Storage Explorer?**

Azure Storage Explorer is a desktop GUI for browsing and managing Azure Blob, Files, Queue and Table storage. Sign in with Entra ID and assign the relevant data-plane role, e.g. Storage Blob Data Reader; management-plane Reader alone is insufficient for blob contents. Connect to a storage account, select a container and upload/download or inspect objects. For private endpoints the client needs appropriate network connectivity and DNS. Avoid distributing account keys or broad SAS tokens.

**41. Explain Azure DevOps variable groups, environment variables and secrets.**

Azure DevOps variable groups centralize values across pipelines and can link to Azure Key Vault. YAML references them using `variables: [{group: app-prod}]`; ordinary variables can be referenced as `$(name)` and mapped to task environment variables. Secret variables should be explicitly mapped via `env:` and never echoed; masking is not a complete protection. Restrict group permissions and pipeline authorization, use approvals for protected resources, and rotate credentials.

**42. Compare Terraform, CloudFormation and Azure ARM templates and justify your preference.**

Terraform uses HCL and providers across clouds with explicit state; CloudFormation is AWS-native with managed stack state and AWS integration; ARM templates are Azure-native declarative JSON (Bicep offers a more concise authoring language). For multi-cloud standardization I would choose Terraform, with encrypted remote state and locking, reviewed plans and pinned providers. Native tools may suit cloud-specific governance. Example workflow: `terraform init`, `terraform plan -out=tfplan`, then approved `terraform apply tfplan`.

**43. Compare scaling strategies for compute-intensive and I/O-intensive workloads in Azure.**

Compute-intensive workloads benefit from CPU-optimized VM families, parallel workers and scaling on CPU or queue depth. I/O-intensive workloads require analysis of disk IOPS/throughput, network and latency; use suitable managed disks, caching, batching or partitioning. Azure VM Scale Sets can scale replicas using Azure Monitor metrics. Inspect CPU, disk latency, throttling and queue metrics before scaling; adding CPU will not resolve a saturated disk. Load-test and account for VM-level as well as disk-level limits.

**44. Compare Azure Firewall and network security groups.**

Azure Firewall is a managed centralized stateful network security service with network/application rules, NAT and tier-dependent advanced inspection. NSGs are distributed stateful layer-3/4 allow/deny rules attached to subnets or NICs. Use NSGs for segmentation and Azure Firewall for centralized ingress/egress policy where appropriate. Inspect effective NSG rules and route tables; a firewall rule does not override a blocking NSG. Enable diagnostics and validate allowed and denied flows.

**45. Compare YAML and classic build pipelines in Azure DevOps, including practical advantages.**

YAML pipelines are versioned alongside code, support review, templates and reproducibility; classic pipelines use a GUI and can be convenient for legacy teams but configuration changes are less naturally reviewed in Git. YAML example: `trigger: [main]` with a pool and steps running tests and publishing artifacts. Protect production environments with approvals/checks independent of pipeline YAML. Choose YAML for new projects unless a specific classic-only requirement applies.

**46. Compare Azure managed identity and service principal.**

Managed identity is an Azure-managed service principal whose credentials are managed by Azure; system-assigned identity follows resource lifecycle, user-assigned identity is independent and reusable. A conventional service principal supports external workloads but may require certificate, secret or federated authentication. On an Azure VM use `az login --identity`; assign only required RBAC permissions. For external CI prefer workload identity federation rather than storing client secrets.

**47. Compare build artifacts and pipeline artifacts in Azure DevOps; when would you choose each?**

Build artifacts are the older Azure Pipelines artifact mechanism, supporting Azure Pipelines and file-share destinations. Pipeline artifacts are optimized for Azure DevOps Services and generally faster for pipeline-to-pipeline or stage transfer. Use `PublishPipelineArtifact@1` and `DownloadPipelineArtifact@2` for modern cloud pipelines; use build artifact tasks for Azure DevOps Server or required legacy/file-share workflows. Publish immutable versioned outputs and distinguish artifacts from dependency caches.

**48. Compare stakeholder and administrator access in Azure DevOps.**

Stakeholder is an access level offering limited features, commonly for work-item participation; administrator is a permissions role, not an equivalent access level. Project or collection administrators can manage settings and permissions within their scope, subject to access level and policy. Assign Basic access where repository/pipeline features are required and grant narrowly scoped permissions through groups. Audit membership in Project Settings > Permissions; avoid granting administrator merely to resolve licensing restrictions.

**49. Explain Azure private endpoints.**

An Azure private endpoint creates a private IP network interface in a VNet for a supported PaaS resource via Private Link. Configure the target subresource, approval and private DNS zone linked to client VNets; for Storage Blob the zone is typically privatelink.blob.core.windows.net. Verify `nslookup ACCOUNT.blob.core.windows.net` from the client and test authenticated access. Disable public access separately if required. Private endpoints do not replace data-plane authorization.

**50. Explain Azure ExpressRoute.**

ExpressRoute provides private connectivity between on-premises networks and Microsoft cloud through a connectivity provider, using BGP and redundant connections. It avoids ordinary public internet routing but is not inherently end-to-end encrypted. Configure a circuit, private peering, gateway and VNet connection; validate BGP routes and failover. Compare with site-to-site VPN for cost, provisioning time and bandwidth; use encryption overlays or supported MACsec options where required.

**51. What are the steps to create an Azure DevOps pipeline?**

In Azure DevOps create a project, connect a Git repository, choose Pipelines > New pipeline, select repository and YAML template, then review and commit azure-pipelines.yml. Configure an agent pool, triggers, build/test steps and artifact publishing. For deployment configure a least-privilege service connection, environment approvals and separate deployment stage. Example first step: `script: echo Build started`. Run manually, inspect logs and validate branch policies and secret handling before enabling production deployment.

> Coverage: 51 of 643 question groups. Remaining questions pending.
