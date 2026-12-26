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

**52. What is the purpose of an Azure Log Analytics workspace?**

An Azure Log Analytics workspace is a central logical store for Azure Monitor Logs. Diagnostic settings, agents and data collection rules route telemetry into tables, which you query using Kusto Query Language (KQL). Example: `Heartbeat | summarize LastSeen=max(TimeGenerated) by Computer`. Configure retention, RBAC, ingestion budgets and alerts; a workspace is not itself an agent.

**53. What is PDP in Kubernetes? (Original acronym unclear; may refer to PDB.)**

PDP is not a standard Kubernetes workload resource acronym. If the interviewer means PodDisruptionBudget (PDB), it limits voluntary evictions using minAvailable or maxUnavailable. Example: `kubectl create pdb api --selector=app=api --min-available=2`. Check `kubectl get pdb` before draining. If PDP means policy decision point, it evaluates authorization policies; clarify the context rather than conflating the two.

**54. Compare Azure Application Gateway and Front Door.**

Application Gateway is a regional layer-7 HTTP(S) reverse proxy with routing and optional WAF, commonly deployed into a virtual network. Front Door is a global edge HTTP(S) service providing global routing, acceleration, caching and optional WAF. Use Front Door for multi-region public applications and Application Gateway for regional ingress or private backend integration. They can be combined; validate origin security, health probes and TLS.

**55. What is Azure Boards and what components does it contain?**

Azure Boards tracks work using work items, backlogs, Kanban boards, sprint taskboards, queries and dashboards. Work item types depend on process template (Agile, Scrum, Basic or CMMI). For example, link a bug to a pull request and build, assign it to a sprint and track acceptance criteria. Configure area paths for teams and iteration paths for scheduling.

**56. What are deployment groups in Azure DevOps?**

Deployment groups in Azure DevOps classic release pipelines are collections of target machines registered with deployment agents. Tags select subsets of machines for rollout. Install the agent using the generated registration script and appropriate scoped credentials, then configure a deployment group job. For YAML pipelines, prefer environments with VM resources and deployment jobs where applicable. Protect production approvals and agent identities.

**57. What is Maven and what types of repositories does it use?**

Maven is a Java build and dependency-management tool driven by pom.xml. It uses a local repository (usually ~/.m2/repository), remote repositories such as Maven Central, and private hosted or proxy repositories such as Nexus. `mvn dependency:tree` shows resolved dependencies; `mvn clean verify` builds and verifies the project. Configure private mirrors and credentials in settings.xml rather than committing secrets.

**58. Explain the Maven build lifecycle.**

Maven has clean, default and site lifecycles. Default phases include validate, compile, test, package, verify, install and deploy. Invoking a phase runs earlier phases in that lifecycle; plugin goals implement actual work. `mvn clean verify` cleans previous outputs and runs verification; `mvn deploy` additionally publishes to a configured remote repository. A test failure should stop publication.

**59. Explain pre-build, build and post-build stages and when to publish artifacts to Nexus or Artifactory.**

Pre-build validates source, restores dependencies and checks configuration. Build compiles, tests and packages a versioned artifact. Post-build performs integration/security checks, publishes reports and promotes approved artifacts. Publish a JAR to Nexus or Artifactory after required checks using `mvn deploy` with configured distributionManagement and credentials. Promote the same immutable artifact rather than rebuilding per environment.

**60. Explain the Maven release process.**

Choose a release version, ensure a clean working tree and passing tests, update version metadata, create a tag, publish signed or verified artifacts and advance the development version. Maven Release Plugin supports `mvn release:prepare` and `mvn release:perform`; configure SCM and credentials first. Alternatively use CI-controlled versioning and `mvn deploy`. Never overwrite an immutable release; fix failures with a new version or approved rollback.

**61. What is the purpose of dependencyManagement in a Maven POM?**

dependencyManagement centralizes dependency versions, scopes and exclusions inherited by child modules; it does not add a dependency by itself. A child declares the dependency under dependencies without a version when managed. Import a BOM with type pom and scope import to align library versions. Inspect `mvn help:effective-pom` and `mvn dependency:tree` to verify resolution. Plugin versions belong in pluginManagement.

**62. What is artifact management and which tools have you used?**

Artifact management stores, versions, secures and distributes build outputs such as JARs, container images and packages. Nexus Repository and JFrog Artifactory are common examples; ECR is a container registry. A practical workflow publishes a versioned artifact with checksum, scans it, promotes it and deploys by immutable version or digest. Describe only tools actually used in an interview; these examples are illustrative.

**63. What is JFrog Xray?**

JFrog Xray analyzes artifacts and dependencies for known vulnerabilities and license-policy violations, integrating with Artifactory and CI. Configure watches and policies, scan build information or repositories, and block promotion according to severity and approved exceptions. Investigate dependency paths and fixed versions; rescan after remediation. Scanning is not proof that an artifact has no vulnerabilities.

**64. Compare a GitHub source repository with a JFrog artifact repository.**

GitHub source repositories store version-controlled source, history, branches and pull requests. JFrog Artifactory repositories store distributable binaries and packages, supporting formats such as Maven and Docker, retention and promotion. CI checks out source, builds and publishes a versioned artifact; CD consumes that artifact. GitHub also offers package hosting, but source Git repositories and binary repositories serve different purposes.

**65. Explain pipeline types, variables, agents and parallel jobs.**

In Azure Pipelines, YAML pipelines define stages/jobs/steps as code; classic build/release pipelines use UI definitions. Variables provide configuration, with secret variables protected and runtime versus compile-time syntax distinguished. Agents execute jobs on Microsoft-hosted or self-hosted machines. Parallel jobs determine concurrent execution capacity; independent jobs may run simultaneously when capacity permits. Use dependencies and conditions for ordering, and inspect agent pool and job quota when jobs queue.

**66. Explain CI/CD briefly.**

Continuous integration automatically builds and tests changes frequently. Continuous delivery keeps validated artifacts ready for release, often with production approval; continuous deployment automatically releases every qualifying change. Example: commit triggers tests, image build, scan, registry push, staging deployment and smoke tests, followed by approved production rollout. Monitor deployment health and roll back to a known-good immutable version if needed.

**67. What are best practices for pipeline as code in large distributed teams?**

Store pipeline definitions alongside code, require pull-request review and CODEOWNERS for shared templates, pin dependencies and action revisions, and version reusable workflows. Separate build from deployment, promote immutable artifacts, use short-lived OIDC credentials and environment approvals. Isolate runners by trust boundary, cache only reproducible dependencies, and publish test/security evidence. Measure lead time and failure rate; roll out shared template changes gradually with compatibility tests.

**68. What is an application pipeline?**

An application pipeline automates the path from source changes to a deployable and validated application. Typical stages are checkout, dependency restore, lint, unit tests, build, security checks, artifact publication, staging deployment, smoke tests and production promotion. For example Maven `mvn verify` produces a tested Java artifact, Docker packages it and a GitOps change promotes its digest to Kubernetes. Fail early and retain logs and artifacts for diagnosis.

**69. What is a matrix strategy in GitHub Actions?**

A matrix expands one job into combinations of parameters. In GitHub Actions set `strategy.matrix` to e.g. `os: [ubuntu-latest, windows-latest]` and `node: [20, 22]`, then use `runs-on: ${{ matrix.os }}` and pass `matrix.node` to setup-node. This produces four jobs. Use include/exclude, max-parallel and fail-fast to control coverage and cost; avoid concurrent deployment jobs targeting the same environment.

**70. Explain the structure of a GitHub Actions workflow file.**

Workflow YAML lives in `.github/workflows/`. Top-level keys include name, on, permissions, env, concurrency and jobs. Each job declares runs-on, optional needs, strategy and steps. Steps use `uses` for actions or `run` for shell commands. Example trigger `on: [push, pull_request]`; a build job checks out code and runs tests. Use explicit least-privilege permissions, environment protection and pinned action SHAs. Inspect logs in the Actions tab.

**71. What is CyberArk and how do you integrate it into CI/CD pipelines?**

CyberArk provides privileged access and secrets management. A pipeline can authenticate a workload identity to an approved CyberArk secrets service (such as Conjur), retrieve only the necessary secret at runtime and use it without persisting it in source, logs or artifacts. Configure policy mapping, TLS, audit and rotation; prefer short-lived credentials where available. Test unauthorized retrieval and rotation. Exact integration depends on the deployed CyberArk product and authentication method.

**72. What is GitHub Actions and how does it work?**

GitHub Actions is event-driven automation integrated with GitHub. Events such as pushes, pull requests and workflow_dispatch trigger workflows; jobs execute on hosted or self-hosted runners, with steps running commands or reusable actions. Jobs can exchange artifacts and outputs and depend on one another via needs. For CI, run tests on PRs and publish an image only after approved merges; use environments and OIDC for deployment. Diagnose failures from job logs and exit codes.

**73. Explain GitLab CI rules and your GitLab experience.**

GitLab CI `rules` evaluates entries in order and uses the first match to decide whether a job is included and with what attributes. Example `rules: [{if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH', when: manual}, {when: never}]` makes a job manual on the default branch only. Use workflow:rules to avoid duplicate pipelines, and changes to select affected components. A practical example is testing merge requests and deploying protected branches with approvals; describe only experience actually performed.

**74. Explain pipeline steps for Angular, Java or .NET applications.**

Angular: `npm ci`, lint/test, `npm run build`, publish dist output or package in an Nginx image. Java: `mvn -B verify` or Gradle build, publish JAR and package in a runtime image. .NET: `dotnet restore`, `dotnet test`, `dotnet publish -c Release`, package published output. In each case pin SDK versions, scan dependencies and images, publish immutable artifacts, deploy to staging, test health and promote the same artifact to production.

**75. What is MongoDB and how does replica-set high availability work?**

MongoDB is a document database storing BSON documents. A replica set elects a primary for writes and replicates its oplog to secondaries. A voting majority is needed to elect a primary; deploy three data-bearing members across failure domains where practical. Use majority write concern when durability requires it, configure clients with replica-set discovery and retry behavior, and monitor replication lag. Inspect `rs.status()` and `rs.printSecondaryReplicationInfo()` in mongosh. Replication does not replace backups.

**76. What is Identity-Aware Proxy (IAP) in GCP?**

GCP Identity-Aware Proxy enforces identity-based access to supported applications and TCP resources without exposing them directly to the public internet. Enable IAP on the supported backend, grant authorized users/groups the appropriate IAP role and restrict direct backend access. For VM SSH use `gcloud compute ssh VM --zone=ZONE --tunnel-through-iap` with appropriate IAM and firewall configuration. Validate denied access and application authorization separately.

**77. Explain VPC connectivity in GCP (source wording: VPC connect).**

GCP VPCs are global networks with regional subnets. Connect networks using VPC Network Peering for private connectivity (non-transitive), Shared VPC for centralized network administration, Cloud VPN or Interconnect for hybrid connectivity, and Private Service Connect for private service endpoints. Select based on routing, ownership, overlap and security requirements. Inspect `gcloud compute networks peerings list --network=NETWORK` and routes/firewall policies. Avoid overlapping CIDRs and verify DNS resolution.

**78. What are git stash and git stash pop?**

`git stash push -m 'work in progress'` temporarily saves tracked working-tree and index changes; add `-u` to include untracked files. `git stash list` shows entries; `git stash apply stash@{0}` restores without removing the entry, while `git stash pop` applies and drops it on success. Conflicts may leave the stash intact; resolve them before dropping it. Stash is local and not a substitute for a durable commit.

**79. Compare git pull and git fetch, including their internal operations.**

`git fetch origin` downloads objects and updates remote-tracking refs without integrating changes into the current branch. `git pull` fetches then integrates the configured upstream using merge or rebase depending on flags/configuration; `git pull --ff-only` refuses divergent histories. Inspect `git log HEAD..origin/main --oneline` after fetch. Prefer fetch when reviewing incoming changes before modifying your working branch.

**80. What is git cherry-pick and how do you use it?**

`git cherry-pick SHA` applies the changes introduced by a selected commit onto the current branch, creating a new commit. Example: switch to a release branch, cherry-pick a tested bugfix from main, resolve conflicts and run `git cherry-pick --continue`, or cancel with `--abort`. Use `-x` to record provenance for public backports. Avoid duplicating changes unnecessarily; merge commits require explicit mainline selection.

**81. Compare Git merge and rebase; explain when to use rebase, with main and feature branch examples.**

Merge integrates histories, creating a merge commit when needed; rebase replays commits onto a new base, producing new commit IDs. Example `git switch feature; git fetch origin; git rebase origin/main` updates a private feature branch; resolve conflicts with `git rebase --continue`. Alternatively `git merge origin/main` preserves history. Avoid rebasing shared published branches without agreement; if necessary use `--force-with-lease` only on authorized feature branches.

**82. What is Git squash?**

Squashing combines multiple commits into one logical commit. On a private feature branch use `git rebase -i HEAD~3`, keep the first commit as pick and mark subsequent commits squash or fixup. Alternatively `git merge --squash feature` stages combined changes for a new commit. This improves review history but loses individual commit boundaries in the resulting branch. Do not rewrite shared history without coordination.

**83. What is git checkout and how is it used?**

`git checkout` switches branches or restores paths depending on arguments. `git checkout feature` switches to feature; `git checkout -b feature` creates and switches; `git checkout -- file` discards unstaged changes to that file. Modern commands `git switch` and `git restore` separate these operations. Check `git status` before restoring; checking out a commit directly produces detached HEAD.

**84. Explain AWS CodeCommit workflow and the purpose of appspec.yml in deployment.**

CodeCommit is an AWS managed Git repository service. With an existing authorized repository, configure supported Git authentication, clone, branch, commit, push and open a pull request; CI can consume repository events. `appspec.yml` belongs to CodeDeploy rather than Git itself: for EC2/on-premises deployments it defines files, permissions and lifecycle hooks; ECS deployments describe target task definition and traffic routing information. Validate platform-specific schema and hook failures in CodeDeploy logs.

**85. Explain Git push and pull commands.**

`git push origin feature` uploads local commits and updates the remote branch if permitted; `git push -u origin feature` also configures upstream tracking. `git pull --ff-only` fetches and fast-forwards the current branch when possible. Non-fast-forward push rejection means remote history has diverged; fetch and integrate rather than blindly force pushing. Protect main and use reviewed pull requests.

**86. What are Git tags used for?**

Tags identify specific commits, commonly release versions. Create an annotated tag with `git tag -a v1.2.0 -m 'Release 1.2.0'` and publish with `git push origin v1.2.0`. Lightweight tags are simple refs; annotated tags include metadata and can be signed. CI can trigger on version tags to publish artifacts. Treat released tags as immutable and verify signed tags with `git tag -v` where required.

**87. Explain types of Git branches and trunk-based development.**

Common conventions include main (integration), feature (short-lived changes), release (stabilization) and hotfix (urgent fixes). Git itself does not assign branch types. Trunk-based development integrates small changes into main frequently, using short-lived branches, automated checks and feature flags. For example, `git switch -c feature/healthcheck`, commit a small change and open a reviewed PR. Protect main and keep it deployable.

**88. Compare git push --force-with-lease and --force.**

`--force` overwrites a remote ref even if another contributor updated it. `--force-with-lease` checks the expected remote ref before overwriting; prefer it after rebasing a personal branch. Example: `git fetch origin` then `git push --force-with-lease origin feature`. For stronger protection specify the expected SHA explicitly, because background fetches can change tracking refs. Never rewrite shared main without coordination.

**89. What is a stale Git branch?**

A stale branch is a branch no longer actively maintained or substantially behind its integration branch; Git has no universal age threshold. Inspect `git branch -r --merged origin/main` and `git log -1 origin/feature`. Confirm ownership and whether changes were merged or superseded before deleting with `git push origin --delete feature`. A branch with old commits may still support a release.

**90. What are Git submodules and why are they used?**

Submodules embed a reference to a specific commit in another repository. Use `git submodule add URL libs/shared`, commit the gitlink and .gitmodules, and clone with `git clone --recurse-submodules URL`. Existing clones can run `git submodule update --init --recursive`. Pinning helps reproducibility but requires explicit dependency updates and CI credentials for private submodules.

**91. Compare git pull and git clone.**

`git clone URL` creates a new local repository, downloads history and configures origin. `git pull` updates an existing repository by fetching and integrating the selected upstream into the current branch. Prefer `git pull --ff-only` when unexpected merge commits are undesirable. Check `git status` before pulling to avoid conflicts with local work.

**92. What is git merge?**

`git merge` integrates another branch into the current branch. It may fast-forward or create a merge commit. Example: `git switch main; git merge feature`. Resolve conflicts, stage resolutions and commit; use `git merge --abort` to abandon an in-progress merge. In protected repositories use a reviewed PR rather than directly modifying main.

**93. Compare Python sets and lists.**

Lists preserve order, permit duplicates and support indexing; sets contain unique hashable elements and have no guaranteed iteration order. Example: `list([1,1,2])` gives `[1,1,2]`, while `set([1,1,2])` contains 1 and 2. Sets offer average constant-time membership and support union/intersection; lists are suitable for ordered deployment steps.

**94. What are the results of Python 5/2 and 5//2?**

In Python 3, `5/2` returns floating-point `2.5`; `5//2` returns integer `2` because floor division rounds toward negative infinity. For example, `-5//2` is `-3`, not `-2`. Use floor division for integer bucket calculations, not for precision-sensitive financial arithmetic.

**95. What is a leap second in Linux and how can it affect systems?**

A leap second is an adjustment to UTC to account for Earth's irregular rotation. Linux time behavior depends on kernel, NTP configuration and provider policies; a repeated second or clock smear can affect timestamps, ordering and timeout logic. Use monotonic clocks for durations, synchronize hosts consistently and inspect `chronyc tracking`. Avoid mixing smear and non-smear sources.

**96. Explain the Linux boot sequence and what restarts during a reboot.**

Firmware (BIOS/UEFI) initializes hardware and loads a bootloader such as GRUB; the bootloader loads kernel and initramfs; the kernel initializes drivers, mounts the root filesystem and starts PID 1 (typically systemd). systemd starts services according to dependencies and targets. Reboot terminates processes and restarts kernel and userspace; persistent disks remain. Inspect `journalctl -b -1` and `systemd-analyze critical-chain`.

**97. Explain Linux machine or process states (source wording is ambiguous).**

Interpret machine states as systemd targets (multi-user, graphical, rescue, emergency), inspected using `systemctl get-default` and `systemctl list-units --type=target`. Process states include R running/runnable, S interruptible sleep, D uninterruptible sleep, T stopped and Z zombie. Inspect `ps -eo pid,ppid,stat,comm`; persistent D may indicate I/O issues, while zombies require the parent to reap children.

**98. What is cron and how is it used to schedule jobs? Write a cron expression for a scheduled job.**

Cron schedules recurring commands using minute, hour, day-of-month, month and day-of-week fields. `0 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1` runs daily at 02:00 in the configured timezone. Edit with `crontab -e`, inspect with `crontab -l`. Use absolute paths, suitable permissions and locking to prevent overlap; check cron service logs.

**99. What is stored in /var and /opt in Linux?**

`/var` holds variable data such as logs, caches, spools and application state (e.g. /var/log and /var/lib). `/opt` commonly holds optional third-party application packages. Use `du -xh /var | sort -h | tail` to investigate growth, and configure log rotation rather than deleting active logs. Keep persistent application data backed up.

**100. Explain metrics, logs and traces and the tools used for each.**

Metrics are numerical time series (Prometheus, CloudWatch), logs are event records (Loki, Elasticsearch), and traces track requests across services (Jaeger, Tempo). OpenTelemetry can instrument and export all three. Example: alert on HTTP error rate, inspect logs for a trace ID, then follow the trace to identify a slow database span. Control cardinality and avoid recording secrets.

**101. What is email signing and how is it used?**

Email signing can mean DKIM domain authentication or end-user cryptographic signing via S/MIME or OpenPGP. DKIM signs selected headers and body using a private key; recipients verify against a DNS public key at selector._domainkey. S/MIME signs messages using certificates. DKIM is not encryption; combine it with SPF and DMARC for domain authentication and monitor alignment.

**102. What is hash-based deployment? (Source does not specify the mechanism.)**

Hash-based deployment commonly means identifying an immutable artifact by a content digest or commit SHA. Build and scan once, publish an image, then deploy `image: registry.example/app@sha256:<digest>` across environments. Verify the digest and provenance, and roll back to the prior digest. Hashes detect content changes but alone do not prove trusted authorship; use signatures. The term may also refer to hash-based traffic routing, a different mechanism.

**103. Compare hard and symbolic links in Linux; give the command to create a symbolic link.**

A hard link is another directory entry for the same inode and normally cannot cross filesystems or link directories. A symbolic link stores a target path and may cross filesystems or become dangling. Create with `ln -s /opt/app/current /usr/local/bin/app` (choose a suitable target). Inspect `ls -li` and `readlink -f`. Removing one hard link does not remove data while other links exist.

**104. What is iptables in Linux?**

iptables configures Linux Netfilter packet filtering and NAT rules. Inspect with `sudo iptables -S` and `sudo iptables -t nat -S`. Chains include INPUT, OUTPUT and FORWARD; rules match protocol, addresses and ports. Modern systems may use nftables or iptables-nft. Avoid flushing rules on remote servers; preserve SSH access and use the distribution's persistent firewall management.

**105. Explain how Linux servers connect to each other.**

Servers communicate through network interfaces, IP routing, DNS and transport protocols such as TCP or UDP. For SSH, a client resolves the hostname, routes to port 22, establishes TCP and authenticates using a key. Diagnose with `ip addr`, `ip route`, `getent hosts HOST`, `nc -vz HOST 22` and `ssh -v user@HOST`. Check host firewalls, cloud security groups and return routes.

**106. What are Linux ulimits, and how do you fix a too many open files error?**

ulimit exposes per-process resource limits such as open file descriptors. Inspect `ulimit -Sn`, `ulimit -Hn`, `/proc/PID/limits` and `ls /proc/PID/fd | wc -l`. Investigate descriptor leaks first. For a systemd service configure `LimitNOFILE=65536` in a drop-in, run `systemctl daemon-reload` and restart during an approved window. Shell limits do not automatically change running services; verify after restart.

**107. What is the purpose of /proc in Linux?**

`/proc` is a virtual filesystem exposing kernel and process information, not ordinary disk files. `cat /proc/meminfo`, `cat /proc/cpuinfo`, and `cat /proc/PID/status` help diagnose resource usage; `/proc/PID/fd` lists open descriptors. `/proc/sys` exposes tunables, some writable by privileged users. Prefer `sysctl` for controlled changes and avoid exposing process environment secrets.

**108. What is sed used for, and how do you remove the first and last lines of a file with it?**

`sed` is a stream editor for substitutions, filtering and transformations. `sed '1d;$d' input.txt` prints all except the first and last lines; redirect to a separate file to preserve the original. `sed 's/old/new/g' input.txt` replaces matches. Test before using GNU sed `-i.bak` for in-place editing.

**109. What is NFS and how is it used?**

NFS provides shared network filesystem access. On Ubuntu install `nfs-common`, then mount an authorized export using `sudo mount -t nfs -o vers=4 server:/export /mnt/shared`. Configure persistent mounts with appropriate network dependencies in fstab. In Kubernetes use a supported NFS CSI driver for shared RWX storage. Check permissions, UID/GID mapping, firewall, latency and server availability; restrict exports and avoid unsafe root privileges.

**110. Explain why Istio is used with ingress and how Istio traffic mirroring works.**

Istio ingress gateways provide mesh-aware entry routing, TLS and traffic policy; Kubernetes Ingress alone does not provide all mesh features. An Istio VirtualService can route normal traffic to v1 and mirror a percentage to v2 using mirror and mirrorPercentage. Mirrored responses are discarded, but requests can still cause side effects, so use isolated test dependencies and sanitize sensitive data. Inspect `istioctl proxy-config routes POD -n NS` and destination telemetry.

**111. Compare Python lists and tuples.**

Lists are mutable sequences (`[1,2]`); tuples are immutable sequences (`(1,2)`). Both support indexing and iteration. A tuple is hashable only if all elements are hashable, so it can serve as a dictionary key in that case. Use lists for changing collections and tuples for fixed records or coordinates. A tuple can contain mutable objects.

**112. Explain inheritance in Python.**

Inheritance lets a subclass reuse or override base-class behavior. Example: `class Worker(BaseWorker):` followed by a method overriding `run`; use `super().__init__()` to initialize the parent. Python supports multiple inheritance with method resolution order (`Worker.mro()`). Prefer composition when the relationship is not genuinely an is-a relationship.

**113. What are Python decorators?**

Decorators wrap or transform functions/classes at definition time. For example `@retry` above a function is equivalent to assigning `func = retry(func)`. A wrapper accepts `*args, **kwargs`, invokes the original function and returns its result; use `functools.wraps` to preserve metadata. In automation, decorators can implement timing, logging or bounded retries with backoff; avoid retrying non-idempotent actions blindly.

**114. What are webhooks and where have you used them?**

A webhook is an event-triggered HTTP callback. Example project: configure a GitHub push webhook to a Jenkins endpoint, validate its HMAC signature, and trigger the appropriate pipeline. Return promptly, queue processing, deduplicate delivery IDs and handle retries. Inspect GitHub delivery history and Jenkins logs for failures. This is an illustrative workflow, not a claim of personal experience.

**115. What is a zombie process in Linux?**

A zombie is a terminated child whose parent has not collected its exit status with wait. It consumes a process table entry, not normal running CPU or memory. Identify with `ps -eo pid,ppid,stat,cmd` and look for Z state. Fix the parent reaping logic or restart the parent safely; killing the zombie itself cannot reap it. Containers should use a PID 1 that handles child reaping.

**116. Compare single ampersand and double ampersand in shell scripting.**

`cmd &` starts a command asynchronously in the shell; `$!` gives its PID and `wait` collects its status. `cmd1 && cmd2` executes cmd2 only if cmd1 succeeds. Example `terraform validate && terraform plan` prevents planning after validation failure. Background execution is not automatically persistent after logout; use a service manager for durable workloads.

**117. What is search in Python? Clarify whether re.search is intended.**

If regular expressions are intended, `re.search(pattern, text)` returns the first match anywhere in the string or None. Example `re.search(r'ERROR', line)` detects an error marker. `re.match` starts at the beginning and `re.fullmatch` requires the entire string. For literal substring tests use `'ERROR' in line`; for positions use `line.find('ERROR')`.

**118. Compare shallow copy and deep copy in Python.**

`copy.copy(obj)` creates a new outer object but shares nested references; `copy.deepcopy(obj)` recursively copies nested objects where supported. Example `a=[[1]]; b=copy.copy(a); b[0].append(2)` also changes a. Deep copy avoids that shared nested list but costs more memory and may be inappropriate for sockets or external resources.

**119. Compare find and sed in Linux.**

`find` traverses directory trees and selects files by criteria; `sed` transforms text streams. Example `find /var/log -type f -name '*.log'` locates logs, while `sed -n '1,10p' file.log` prints ten lines. Combine with `find ... -exec sed ... {} +` when appropriate; preview selections before destructive operations.

**120. What is monkey patching in Python?**

Monkey patching changes an attribute or behavior at runtime, e.g. assigning `module.func = replacement`. It is useful for scoped tests or compatibility work but can introduce global side effects and fragile dependencies. Prefer `unittest.mock.patch('module.func')` as a context manager, which restores the original automatically; patch where the symbol is looked up.

**121. What are Python libraries?**

Python libraries provide reusable modules and packages. Standard library examples include pathlib, json, subprocess and logging; third-party examples include requests, boto3 and PyYAML. Use `python -m venv .venv`, activate it and install pinned dependencies with `python -m pip install -r requirements.txt`. Scan dependencies and avoid installing untrusted packages.

**122. Explain the Linux filesystem hierarchy.**

The filesystem hierarchy organizes `/etc` configuration, `/var` variable data/logs, `/home` user files, `/usr` installed programs, `/tmp` temporary data, `/dev` devices, `/proc` process/kernel views, `/sys` kernel/device interfaces and `/run` runtime state. `/boot` holds boot files; `/opt` optional software. Use `df -h`, `lsblk`, and `du -sh` to diagnose storage, accounting for separate mounts.

**123. Compare SRE and DevOps.**

DevOps emphasizes collaboration, automation and rapid reliable delivery across development and operations. SRE applies software engineering to reliability using SLOs, error budgets, toil reduction and incident response. They overlap in CI/CD, IaC and observability. Example: DevOps automates deployment while SRE defines availability targets and uses error-budget burn to guide release risk.

**124. Define SLA, SLO and SLI and explain their importance.**

SLI is a measured indicator, e.g. successful requests divided by valid requests. SLO is its target, e.g. 99.9% over 30 days. SLA is a contractual commitment that may specify remedies. Define eligible requests, exclusions and measurement windows explicitly. Use SLOs to prioritize reliability work and avoid alerting on every transient infrastructure symptom.

**125. Compare monitoring and observability.**

Monitoring tracks known signals and alerts on defined conditions. Observability enables investigation of internal system behavior from telemetry, including unfamiliar failure modes. Metrics reveal trends, logs provide event details, and traces connect distributed requests. Example: a latency alert triggers investigation of trace spans and correlated logs to isolate a slow database call.

**126. What is an error budget and how do you use SLO-based learning and alerting?**

An error budget is the permitted bad-event fraction, e.g. 0.1% for a 99.9% SLO. For one million eligible requests this permits 1,000 bad requests. Burn rate is observed bad-event fraction divided by allowed fraction. Use multi-window burn alerts to detect rapid and sustained consumption; review incidents and adjust release risk based on an agreed policy rather than treating the budget as permission to cause outages.

**127. Explain Prometheus, Grafana and Loki and their respective roles.**

Prometheus scrapes and stores time-series metrics and evaluates PromQL and alert rules; Grafana visualizes data from multiple sources and can alert; Loki aggregates logs indexed primarily by labels and queried with LogQL. Deploy collectors and dashboards, configure retention and access, and avoid high-cardinality labels. Example PromQL `rate(http_requests_total[5m])` shows request rate; correlate with Loki logs.

**128. What is Kibana and how do you set it up?**

Kibana is the web interface for Elasticsearch search, dashboards and analysis. Deploy compatible Elasticsearch and Kibana versions, configure TLS, authentication and Kibana connectivity, then ingest logs using Elastic Agent or another supported shipper. Create a data view matching the index or data stream and select its timestamp field. Verify ingestion in Discover and restrict access with roles.

**129. What are Elasticsearch indices in Kibana?**

Elasticsearch indices are logical collections of JSON documents distributed across shards. Kibana data views select indices, aliases or data streams for search and visualization. Define mappings for timestamps, keywords and numeric fields; use lifecycle policies for rollover and retention. Inspect `_cat/indices?v` in Dev Tools with appropriate permissions. Avoid excessive small shards and uncontrolled dynamic mappings.

**130. Explain EFK/ELK components, log filtering and Elasticsearch indexing. Describe ELK setup and collection agents.**

ELK comprises Elasticsearch (storage/search), Logstash (processing) and Kibana (visualization); EFK commonly substitutes Fluentd for Logstash. Fluent Bit or Elastic Agent can collect container logs and enrich them with Kubernetes metadata. Configure parsing, filtering and redaction before shipping over TLS to Elasticsearch data streams or indices. Use mappings and lifecycle retention, then create Kibana data views. Verify agent logs, ingestion errors and sample documents; monitor backpressure and avoid indexing secrets.

**131. What are your strongest DevOps/SRE skills and which technologies do you want to focus on next?**

Choose skills you can demonstrate rather than claiming unverified experience. An example interview response is: My strongest areas are AWS infrastructure, Terraform, CI/CD and Kubernetes troubleshooting. I can explain how I provision infrastructure, build pipelines and investigate failed deployments using events and logs. I want to deepen SRE practices, particularly SLOs, error budgets, distributed tracing and incident response. Support each claim with a real project or lab and distinguish production experience from practice.

**132. What is Nagios and how do you integrate Jenkins with it?**

Nagios monitors hosts and services using checks, thresholds and notifications. Jenkins can publish build health through a passive check submitted to Nagios via an authenticated integration, or Nagios can actively query a restricted Jenkins API endpoint. Map success to OK, unstable to WARNING and failure to CRITICAL as appropriate; configure freshness checks to detect missing reports. Keep credentials in Jenkins Credentials, use TLS and avoid exposing the controller. Test a failed build and confirm alert delivery and recovery.

**133. What is DNS?**

DNS is a distributed hierarchical naming system that maps names to records such as IP addresses and mail exchangers. Recursive resolvers cache answers; authoritative servers publish zone data. Run `dig example.com A` or `dig example.com NS` to inspect responses. DNS is not limited to address lookup and typically uses UDP or TCP port 53; encrypted resolver transports also exist.

**134. Compare TCP and UDP.**

TCP provides a connection-oriented reliable ordered byte stream with retransmission, flow and congestion control. UDP sends independent datagrams without built-in delivery or ordering guarantees. HTTPS over HTTP/1.1 or HTTP/2 generally uses TCP; DNS often uses UDP and HTTP/3 uses QUIC over UDP. Inspect sockets with `ss -tuna`; choose based on application semantics rather than assuming UDP is always faster.

**135. Explain HTTP request headers and HTTP methods.**

HTTP methods express request semantics: GET retrieves, HEAD retrieves headers, POST submits, PUT replaces, PATCH partially updates, DELETE removes, OPTIONS queries capabilities. GET and HEAD are safe; PUT and DELETE are idempotent by semantics. Headers carry metadata: Host selects authority, Authorization carries credentials, Accept negotiates response format, Content-Type describes body format and Cache-Control controls caching. Inspect with `curl -v -H 'Accept: application/json' https://example.com/`; avoid logging authorization tokens.

**136. Explain the SSL/TLS handshake.**

In a typical TLS 1.3 handshake the client sends ClientHello with supported parameters and key share; the server selects parameters and sends its key share. Both derive handshake keys. The server sends encrypted certificate and proof of possession, and Finished authenticates the transcript. The client validates hostname, trust chain and validity, then sends Finished; application traffic uses derived symmetric keys. Resumption and mutual TLS vary the flow. Inspect using `openssl s_client -connect example.com:443 -servername example.com -verify_hostname example.com -verify_return_error`.

**137. Explain DNS resolution step by step on a new system without cached records.**

The application asks the OS resolver, which checks local configuration such as hosts files and caches. A recursive resolver receives the query; on a cache miss it follows referrals from root to TLD to authoritative servers, follows aliases as needed and returns the answer with TTL. Negative answers may also be cached. `dig +trace example.com` illustrates iterative delegation, while `dig example.com` queries the configured recursive resolver. A fresh client does not imply the recursive resolver is uncached.

**138. Explain DNS A, AAAA, MX and CNAME records (source says AAA).**

A maps a name to IPv4; AAAA maps to IPv6 (AAA is not the standard record type). MX specifies mail exchangers and preference; CNAME aliases a name to another DNS name. A CNAME generally cannot coexist with other ordinary records at its owner, making it unsuitable for a conventional zone apex. Verify using `dig example.com A`, `dig example.com AAAA`, and `dig example.com MX`.

**139. What is an API? Explain HTTP 501 and 504 errors. How do you debug client-reported HTTP 504 Gateway Timeout errors?**

An API defines how software components communicate. HTTP 501 means the server does not support functionality needed to fulfill the request; 504 means a gateway did not receive a timely upstream response. For 504 identify the gateway using response headers and request IDs, compare gateway and upstream logs, inspect latency, connection pools, DNS, network and backend saturation. In Kubernetes check `kubectl get endpointslices` and pod readiness; on AWS inspect ALB target health and access logs. Reproduce with `curl -v --max-time 30 URL`. Fix the slow dependency rather than blindly increasing timeouts.

**140. Explain DNS TTL, how it works and when to use it.**

TTL is the number of seconds a DNS record may be cached by resolvers. Lower TTL before a planned migration and wait for the previous TTL to expire; change the record, validate and restore normal TTL after stabilization. Higher TTL reduces query load but delays changes. `dig example.com A` displays remaining TTL. Resolver behavior, negative caching and application caches mean changes are not guaranteed to propagate simultaneously.

**141. Compare HTTP and HTTPS.**

HTTP defines request/response semantics; HTTPS carries HTTP over authenticated encrypted TLS transport. HTTPS protects confidentiality and integrity in transit and authenticates the server when certificate validation succeeds. Default ports are 80 and 443 respectively. Configure valid certificates, renewal, HTTP-to-HTTPS redirects and appropriate HSTS after testing. Use `curl -I https://example.com` and never treat disabling certificate validation as a production fix.

**142. What is a custom DNS resolver and how do you configure it?**

A custom resolver is a DNS service configured for organization-specific resolution, caching, forwarding or private zones. On Ubuntu with systemd-resolved configure DNS via Netplan or the appropriate network manager; inspect `resolvectl status` and test `resolvectl query internal.example`. In AWS Route 53 Resolver endpoints and forwarding rules can connect VPC and on-premises DNS. Restrict recursion to trusted clients, allow TCP and UDP 53 as needed, and deploy redundant resolvers. Avoid manually editing a managed resolv.conf symlink.

**143. Compare site-to-site VPN and ExpressRoute, including security, cost and banking-sector budget constraints.**

Site-to-site VPN uses IPsec tunnels over public or private connectivity; Azure ExpressRoute provides private connectivity via a provider with predictable capacity and generally more consistent latency. ExpressRoute is not inherently end-to-end encrypted; evaluate encryption requirements separately. Compare provider circuit fees, gateway charges, redundancy, throughput, SLA and compliance. A budget-constrained bank may use redundant VPNs for lower-volume workloads if risk and regulatory requirements permit, or ExpressRoute for critical predictable traffic with VPN backup. Validate failover, routing and security controls before selection.

**144. What is an OpenShift pull secret?**

An OpenShift pull secret contains registry authentication data used to pull container images, including credentials required for entitled platform images. The cluster-wide secret is commonly `pull-secret` in `openshift-config`; workloads can also use namespace-scoped imagePullSecrets linked to service accounts. Inspect metadata with `oc get secret pull-secret -n openshift-config` without exposing contents. For an application registry create a scoped docker-registry secret and link it using `oc secrets link SERVICEACCOUNT SECRET --for=pull -n PROJECT`. Rotate credentials securely and verify pod events for ImagePullBackOff.

undefined

**1. Which AWS or open-source services other than SageMaker can train ML models?**

Train on EC2 GPU instances with PyTorch or TensorFlow, orchestrate distributed jobs with AWS Batch, EKS/Kubeflow or Ray, and use S3 for datasets and checkpoints. AWS EMR with Spark MLlib suits distributed classical ML. Choose based on GPU utilization, orchestration overhead and reproducibility; track experiments with MLflow and pin container dependencies.

**2. How do you monitor ML models in production?**

Monitor infrastructure latency, errors, throughput and GPU utilization alongside model-specific input drift, prediction distributions, data quality and accuracy when labels arrive. Use Prometheus/Grafana and MLflow or Evidently; compare against a baseline and alert on sustained deviations. Investigate drift before retraining, validate candidate models on held-out data and deploy with canary rollback.

**3. How can AI improve developer productivity?**

AI can draft tests, explain unfamiliar code, suggest refactoring and summarize incident logs. Integrate suggestions into normal pull-request review, run unit tests and security scans, and avoid sending secrets or proprietary data to unapproved services. Measure lead time, defect rate and review effort rather than generated lines.

**4. How do you structure Ansible roles for a three-tier application?**

Separate roles into web, application and database, each with tasks, defaults, handlers and templates. Inventory groups map hosts to tiers; a site playbook applies roles in dependency order. Keep environment overrides in group_vars, credentials in Vault, and use handlers for service restarts. Validate with `ansible-playbook site.yml --syntax-check` and staging runs.

**5. How do you deploy an application to 100 servers using Ansible?**

Use inventory groups, SSH keys, idempotent roles and a rolling strategy such as `serial: 10`. Tune forks (`ansible-playbook -i inventory deploy.yml -f 20`), use health checks and `any_errors_fatal: true` when appropriate. Drain each batch from load balancers, deploy versioned artifacts, verify readiness and restore traffic. Keep rollback artifacts and avoid updating all servers simultaneously.

**6. Write an Ansible playbook to install Docker on nodes.**

Example for Ubuntu hosts using distribution packages:

```yaml
- hosts: docker_nodes
  become: true
  tasks:
    - ansible.builtin.apt:
        name: docker.io
        state: present
        update_cache: true
    - ansible.builtin.service:
        name: docker
        state: started
        enabled: true
```

Run `ansible-playbook -i inventory docker.yml`; verify with `ansible docker_nodes -b -m command -a 'docker version'`. For Docker CE use the approved upstream repository and pinned versions instead.

**7. Describe your Ansible experience and use cases.**

An interview example, to adapt only to actual experience: use Ansible for repeatable OS configuration, package installation, service management and application deployment. Organize inventory by environment and roles by responsibility; use templates for configuration, handlers for restarts and Vault for secrets. Validate idempotency by rerunning and checking changed counts.

**8. Which Ansible module ensures a package such as nginx is installed on a new server?**

Use `ansible.builtin.package` with `name: nginx` and `state: present` for a portable package operation. Use apt or dnf for distribution-specific options. A separate service task enables and starts nginx. Verify with `ansible web -b -m package -a 'name=nginx state=present'`.

**9. How do you install Ansible on Ubuntu and Red Hat and start services?**

On Ubuntu use `sudo apt update && sudo apt install ansible`; on supported Red Hat systems use approved repositories and `sudo dnf install ansible-core`, or an isolated pipx environment if needed. Verify `ansible --version` and `ansible all -i inventory -m ping`. Ansible itself is agentless and needs no daemon; start managed services using `ansible web -b -m service -a 'name=httpd state=started enabled=true'`.

**10. What are Ansible roles, and how do they differ from templates? What are templates used for? Explain Jinja2 templates.**

A role is a reusable directory structure bundling tasks, defaults, handlers, files and templates. A template is a Jinja2-rendered file, e.g. nginx.conf.j2 containing `server_name {{ domain }};`. Use `ansible.builtin.template` with src and dest, notify a handler when content changes, and validate configuration before restart. Variables and loops allow environment-specific configuration.

**11. How do you initialize a role and publish it to Ansible Galaxy?**

Run `ansible-galaxy role init my_role`, populate tasks/defaults/README/meta, test with Molecule or a staging inventory, and push to a versioned Git repository. For a standalone role use the Galaxy role import workflow with the repository owner/name and authenticated token; for collections use `ansible-galaxy collection build` then `ansible-galaxy collection publish artifact.tar.gz`. Never commit tokens.

**12. How do you encrypt a playbook with Ansible Vault and execute an encrypted file? How do you store credentials securely, including alternative approaches?**

Use `ansible-vault encrypt secrets.yml` and execute `ansible-playbook site.yml --ask-vault-pass` or `--vault-id prod@prompt`. Prefer encrypting variable files instead of whole playbooks for reviewability. Use separate vault IDs per environment, restrict password-file permissions, and use `no_log: true` on sensitive tasks. Alternatives include external secret managers with short-lived workload credentials.

**13. How do you use environment variables for passwords in Ansible?**

Read a controller environment variable using `lookup('ansible.builtin.env', 'DB_PASSWORD')` and pass it to a module parameter with `no_log: true`. Inject it from a CI secret store, validate it is nonempty, and avoid printing it or passing it on a shell command line. Environment variables are not encrypted storage; limit process access and lifetime.

**14. How do you create a MySQL dump using an Ansible playbook with encrypted data or credentials?**

Use `community.mysql.mysql_db` with `state: dump`, `name: appdb`, `target: /secure/appdb.sql`, and login credentials from an encrypted vars file. Install required MySQL client/Python dependencies on the execution host. Use `no_log: true`, restrictive file permissions, encrypted backup storage and a restore test. Vault protects credentials at rest, not the generated dump; encrypt the dump separately.

**15. How do you shut down servers using an Ansible ad-hoc command?**

After approval and workload drain, use `ansible maintenance -i inventory -b -m community.general.shutdown` with a narrowly scoped group and installed collection. Check inventory using `--list-hosts` first. A command-module alternative is `shutdown -h +1` on Linux; schedule carefully because connectivity will disappear. Confirm redundancy and recovery access before shutdown.

**16. How do you reduce execution time on RDBMS servers using Ansible?**

Profile tasks with callback timing, reduce unnecessary fact gathering, enable SSH pipelining where supported, use package lists instead of loops, and tune forks conservatively. For databases use rolling batches, avoid simultaneous heavy maintenance and use native database tools for bulk operations. Measure replication lag, locks and I/O before increasing concurrency.

**17. How do you debug playbook errors and increase Ansible debug verbosity? Variant: a playbook times out on one of twenty hosts; what do you check? How do you view logs during playbook execution?**

Use `ansible-playbook site.yml -vvv` for SSH and task detail, `--syntax-check`, `--limit failinghost`, and `--step` when safe. Check connectivity, DNS, SSH authentication, sudo, Python interpreter, disk space and task-specific timeouts. Configure a protected log_path in ansible.cfg or use CI job logs; redact secrets. Compare failing host facts with healthy hosts before retrying idempotent tasks.

**18. Write an Ansible playbook to install Apache on a VM.**

Example for Ubuntu:

```yaml
- hosts: web
  become: true
  tasks:
    - ansible.builtin.apt:
        name: apache2
        state: present
        update_cache: true
    - ansible.builtin.service:
        name: apache2
        state: started
        enabled: true
```

On RHEL use package/service httpd. Run with `ansible-playbook -i inventory apache.yml` and verify HTTP with curl from an authorized network.

**19. How do you store variables in Ansible across different environments?**

Use separate inventories such as inventories/dev and inventories/prod, with group_vars/all.yml, group-specific vars and host_vars for exceptions. Put reusable defaults in roles/defaults/main.yml and secrets in encrypted files or a secret manager. Understand variable precedence; extra vars override most other sources. Inspect effective inventory using `ansible-inventory -i inventories/dev --graph` without exposing secrets.

**20. How do you execute a single Ansible ad-hoc command without a playbook? Give syntax.**

Syntax: `ansible HOST_PATTERN -i INVENTORY -m MODULE -a 'ARGUMENTS'`. For example `ansible web -i inventory -m ansible.builtin.ping` tests Ansible connectivity, and `ansible web -i inventory -b -m ansible.builtin.service -a 'name=nginx state=started'` starts a service. Prefer idempotent modules over shell commands and scope the host pattern carefully.

> Coverage: 164 of 643 question groups. Remaining questions pending.
