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

### Intermediate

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

**21. Which Ansible modules have you used?**

Common modules are ansible.builtin.package, apt, yum/dnf, service, systemd_service, copy, template, file, user, group, command, and assert; use community.mysql and amazon.aws collections for specialized resources. Prefer idempotent modules over shell; demonstrate a package plus service task and use module documentation with ansible-doc. Describe only the modules you have actually used.

**22. How do you install a patch on more than 20 servers using Ansible?**

Put the servers into inventory groups (or discover them by tag). Check available disk and service health, then run a playbook with become: true, serial: 4, max_fail_percentage: 0 and appropriate apt/dnf patch tasks. Drain each batch, install approved updates, reboot only if required, validate service and restore traffic before proceeding. Test first on staging and keep rollback snapshots or equivalent backups.

**23. How do you run an Ansible playbook and what command-line options are available?**

Run ansible-playbook -i inventory.ini site.yml. Useful options include --limit web, --tags patch, --skip-tags reboot, --check, --diff, --syntax-check, --list-hosts, -e env=qa and -vvv. Use --ask-become-pass only when required; never pass secrets in plain command arguments. Check mode is not a guarantee every module supports dry run.

**24. How do you write an Ansible playbook based on client requirements? Explain a sample. Adapt a playbook to different requirements on two VMs.**

Translate requirements into inventory, variables, roles, desired state and acceptance checks. Example: a web role installs package {{ web_package }}, renders a template and starts {{ web_service }}; group_vars or host_vars specify nginx on VM1 and apache2 on VM2. Use when for OS-specific tasks and handlers for config changes. Validate syntax, run on staging, then apply rolling changes and curl health endpoints.

**25. Which Kubernetes, Docker and Ansible commands do you use?**

Kubernetes: kubectl get pods -A, describe pod, logs --previous, rollout status, get events. Docker: docker ps, images, logs, inspect, exec, build, pull. Ansible: ansible-inventory --graph, ansible all -m ping, ansible-playbook -i inventory site.yml --check. Scope to the correct namespace, host or container; avoid destructive commands during diagnosis.

**26. How do you execute Ansible tasks as root using privilege escalation?**

Set become: true at play or task level and optionally become_user: root; become_method: sudo on Linux. Example ad hoc: ansible web -b -m ansible.builtin.apt -a 'name=nginx state=present'. The remote user needs authorized sudo permissions; use a narrowly scoped sudo policy and protected credentials. Check effective identity using ansible.builtin.command: id.

**27. How do you pass registered task outputs between Ansible blocks and subsequent tasks?**

Register output using register: result on a task; subsequent tasks and blocks for the same host can reference result.stdout, result.rc or result.changed using Jinja expressions. With a loop, inspect result.results. Use when: result.rc == 0 where appropriate; failed/skipped tasks may lack fields, so guard with is defined/default. Across hosts use hostvars or explicitly persist data; registered variables are not automatically durable.

**28. What does idempotency mean in Ansible?**

Idempotency means repeatedly applying the same desired configuration produces no additional changes once that state exists. Use state: present, named services, copy/template checksums and handlers. For unavoidable commands use creates/removes or explicit changed_when; do not blindly suppress changes. Run the playbook twice and check the second recap shows changed=0 when expected.

**29. How do you structure pre-task checks, patching tasks and post-task validation?**

Use pre_tasks for connectivity, disk capacity, backup and service readiness assertions; roles/tasks for controlled patching; post_tasks for health checks, version checks, smoke tests and monitoring. Use serial, handlers and block/rescue for safe failure handling. Record before/after versions and stop subsequent batches if validation fails.

**30. How do you organize large inventories and name groups and hosts?**

Organize inventories by environment and groups such as region, role and tier, avoiding overlap that creates conflicting variables. Tag cloud resources and use dynamic inventory keyed by stable instance IDs or DNS names. Store common settings under group_vars, exceptions under host_vars, and encrypted secrets separately. Validate ansible-inventory --graph and use --list-hosts before changes.

**31. How do you use conditionals to make roles cloud-agnostic?**

Abstract provider-specific tasks behind roles and variables; use facts such as ansible_os_family and explicit provider variable. Example include_tasks: "{{ cloud_provider }}.yml" only after validating the supported values. Define a common interface for network/compute outputs and test each provider in CI. Avoid scattering provider-specific conditionals through application roles.

**32. How do you create an app registration?**

In Microsoft Entra ID open App registrations, New registration, name the app, select tenant audience and redirect URI if needed. Record application/client and tenant IDs; assign minimal API permissions and obtain admin consent if required. Use federated credentials or a certificate rather than a long-lived secret; add RBAC at resource scope if accessing Azure resources. Verify token audience and permissions.

**33. How do you parameterize a workflow so downstream jobs know the target environment?**

Define an input such as environment with allowed values dev/qa/prod; validate it early and expose it as a job output (GitHub Actions: write env=value to GITHUB_OUTPUT, declare job outputs, reference needs.prepare.outputs.env). Use environment-specific protection gates and secrets, not arbitrary path interpolation. For reusable workflows use typed workflow_call inputs.

**34. How do you implement optimistic locking in a REST update endpoint to prevent lost updates?**

Use a version number or HTTP ETag representing the resource state. Client reads ETag then sends PUT with If-Match. Server atomically updates only if the expected version matches (SQL UPDATE ... WHERE id=? AND version=?); increment version on success. Return HTTP 412 for mismatch and let the client reread/merge. Do not perform separate unguarded read/write operations.

**35. How do you measure node recovery time after failure or restart?**

Record failure time from monitoring or event timestamps, then detect recovery via node Ready, workload readiness and successful external synthetic requests. MTTR is service restoration time minus incident start, averaged over incidents; node recovery can be measured separately. Measure detection, replacement, scheduling and endpoint convergence intervals using Kubernetes events and monitoring, not merely instance boot.

**36. Find files larger than 1 GB using Unix commands.**

Use find /path -type f -size +1G -print (GNU find rounds units); use -size +1073741824c for strictly greater than 1 GiB in bytes. Add -xdev to stay on one filesystem and 2>/dev/null only if you accept hidden permission errors. Inspect with du -h before cleaning; never delete by size alone.

**37. Find the keyword ERROR in a text file using a case-insensitive search. Source wording about case sensitivity is ambiguous; explain both case-sensitive and case-insensitive searches.**

Use grep -in 'ERROR' app.log for case-insensitive matching with line numbers. grep -n 'ERROR' app.log is case-sensitive; grep -iF treats the search as literal text. Use -m 1 for first match, -C 2 for context. Quote the pattern and file path.

**38. Which command monitors disk reads and writes?**

iostat -xz 1 from sysstat shows per-device read/write throughput, IOPS, await and utilization; vmstat 1 gives broader system context. pidstat -d 1 identifies process I/O. High latency with queue growth and saturation suggests a bottleneck; compare SSD/EBS limits and workload baseline rather than interpreting utilization alone.

**39. Given a = [0] and b = {0}, what happens when evaluating a[0] and b[0]?**

a is a list, so a[0] returns integer 0. b is a set containing 0, and b[0] raises TypeError because sets are unordered and not subscriptable. Use 0 in b for membership, or next(iter(b)) to retrieve an arbitrary element if nonempty. A dictionary would be {0: value}.

**40. Describe a major production incident, performance issue or Kubernetes issue you resolved, including RCA and prevention. Describe Kubernetes production issues and preventive measures.**

Use a factual STAR narrative: describe impact and alert, isolate the failing layer with metrics/events/logs, mitigate through rollback or traffic shift, identify root cause, then add regression testing and monitoring. Example practice: rollout caused readiness failures, old replicas stayed healthy, rollback restored success rate, corrected dependency config and added smoke test. Report actual duration and measured impact only if verified.

**41. Describe production system sizing, provisioning, maintenance and decommissioning.**

Sizing starts with CPU/memory/I/O, concurrency, growth and SLA; choose instance/storage/network capacity from load tests. Provision via IaC and secure baseline, automate patching and backups, monitor utilization and cost, review scaling and resilience. Decommission only after dependency checks, data retention and approvals; drain traffic, revoke credentials, delete resources and verify billing.

**42. How do you collect worker-node logs when installing Filebeat on the nodes is prohibited?**

Use a centrally managed logging approach permitted by policy: Kubernetes DaemonSet or platform-managed collector reading container log paths if allowed, otherwise application stdout forwarded by managed log agent, sidecar or remote sink. For OS logs use approved cloud-native agent/remote syslog or provider diagnostics. Do not bypass node-installation restrictions; clarify whether hostPath access is permitted and verify ingestion and redaction.

**43. Describe Kubernetes automation you implemented and quantify the time saved.**

Structure a real example around a repeatable manual workflow, e.g. manifest validation, image update and deployment reconciliation with CI/GitOps. Compare median manual effort to automated effort across actual runs, including exceptions; time saved = difference × runs. Show script/pipeline, exit conditions and verification, but do not claim unmeasured savings or invented project history.

**44. Describe an application you containerized.**

Example lab: Java Spring Boot API with multi-stage Dockerfile (Maven builder, slim JRE runtime, nonroot user), externalized configuration, /actuator/health and immutable image tag. Build, scan, push to ECR, deploy on EKS using Deployment/Service and readiness probe, validate rollout and rollback. Replace with your actual app, dependencies and deployment steps in interview.

**45. What happens to sticky-session data when a pod fails, and how can an external session store help? Discuss Redis as an external session store.**

Load-balancer affinity does not preserve in-memory session data when its pod dies. Store session state in a shared service such as Redis with expiration, serialization, authentication, encryption and HA; use stateless tokens when appropriate. Configure the application to recover sessions on any replica. Redis itself needs failover and security; test pod termination and session continuity.

**46. How do you create three users and map them to prod, task and QA groups in one task?**

Define users as a list of mappings e.g. {name: alice, group: prod}, {name: bob, group: task}, {name: carol, group: QA}; create groups first using ansible.builtin.group, then ansible.builtin.user with name: "{{ item.name }}", groups: "{{ item.group }}", append: true, loop: "{{ users }}". Verify id USER; avoid unintentionally removing existing groups.

Example:

```yaml
- hosts: linux
  become: true
  vars:
    users:
      - {name: alice, group: prod}
      - {name: bob, group: task}
      - {name: carol, group: QA}
  tasks:
    - ansible.builtin.group:
        name: "{{ item.group }}"
        state: present
      loop: "{{ users }}"
    - ansible.builtin.user:
        name: "{{ item.name }}"
        groups: "{{ item.group }}"
        append: true
      loop: "{{ users }}"
```

**47. How do you include and pass parameters in a playbook?**

Use import_tasks for static expansion or include_tasks for dynamic inclusion with vars. Example include_role: name: deploy with vars app_port: 8080; use import_playbook for complete playbooks, not tasks. Supply values via inventory, vars_files or -e for overrides, validate variable types and keep secrets encrypted. Role defaults provide overrideable parameters.

**48. How do you access a VM with only a private IP address?**

Use Systems Manager Session Manager on AWS when agent, instance IAM role and SSM endpoint connectivity exist; or VPN/Direct Connect, authorized private access proxy/bastion or Azure Bastion. Restrict security groups/firewall and audit sessions. A private IP is not routable from the public internet; never add a public IP merely to troubleshoot.

**49. Which web and application server metrics indicate high availability?**

Track request success rate, latency p95/p99, traffic, error codes, backend target health, saturation, connections and queue length; resource metrics include CPU/memory/disk and database time. Use external synthetic probes from multiple locations and distinguish process uptime from user-visible availability. Set alert thresholds based on SLO and sustained impact.

**50. Which best practices keep systems highly available?**

Use multi-AZ replicas, health checks, autoscaling, redundant dependencies, immutable deployments with rollback, capacity headroom, backups with restore tests, disaster recovery runbooks, observability and least privilege. Avoid single points of failure including DNS and database. Define SLO and RTO/RPO, test AZ loss and dependency failure, and measure recovery.

**51. Have you provisioned RDS yourself or only managed existing instances?**

Answer honestly: distinguish creating subnet groups, security groups, parameter groups, instances and backups via IaC from operating existing RDS (metrics, patching, backup/restore and failover). If experience is lab-only, state that and describe a private Multi-AZ RDS lab with Terraform. Explain what you personally did.

**52. How do you identify whether an IP address is public or private? Classify the source examples 170.90.00.9/0 and 192.90.90.88/12, noting noncanonical notation and prefix ambiguity.**

RFC1918 private IPv4 ranges: 10/8, 172.16/12, 192.168/16. Other reserved ranges (loopback, CGNAT, link-local, documentation) are not globally routable either. 170.90.00.9 contains noncanonical leading zeros; normalize to 170.90.0.9 if intended, not RFC1918, /0 describes default route. 192.90.90.88 is not RFC1918; /12 identifies a broader network (192.80.0.0/12), not private simply because it starts 192.

**53. Describe a situation where you improved reliability of a critical system.**

Use an actual reliability story: describe baseline outage rate, dependency or bottleneck, action such as readiness probes, autoscaling, redundant AZs and alerting, then observed improvement in service SLIs. Show before/after window and tradeoffs, e.g. fewer failed requests and faster recovery. Label hypothetical examples and avoid invented metrics.

**54. Where and how do you check application performance metrics?**

View service dashboards in Grafana/CloudWatch/Datadog or APM: request rate, error ratio, latency histograms, resource utilization and dependency metrics. Use PromQL e.g. histogram_quantile(0.95, sum by(le) (rate(http_request_duration_seconds_bucket[5m]))). Correlate by deployment and trace ID with logs/traces; define consistent dimensions and time windows.

**55. Why are distributed traces needed when logs are already available?**

Logs give discrete events; distributed traces connect spans across service boundaries with timing, parent-child relationships and errors. They reveal slow downstream calls and critical path even if logs lack context. Propagate W3C traceparent, instrument via OpenTelemetry, sample responsibly and correlate trace IDs with structured logs and metrics. Do not log sensitive payloads.

**56. How do you set SLAs and SLOs from a business perspective and choose appropriate SLIs?**

Choose business journeys (checkout, login etc.) and measurable SLIs such as successful requests / valid requests or latency below threshold. Agree achievable SLO (e.g. 99.9% over 30 days), derive error budget and policy for burn, and establish external SLA with remedies and exclusions. Measure actual customer impact and revisit targets against cost.

**57. Which five technologies are your strongest?**

Choose five genuinely strongest areas and support each with a project or lab: e.g. AWS/EKS, Terraform, CI/CD, Linux and Kubernetes/Docker. For each discuss one concrete implementation, debugging example, security and limitation. Don't claim identical years of experience across tools.

**58. Describe the kinds of applications you deploy and deployment tools you use.**

A representative workflow builds Java/Node/Python services in CI, runs tests/scans, pushes OCI images, deploys versioned manifests/Helm to Kubernetes via GitOps, and observes readiness and metrics. Static web assets may be published to CDN/object storage. In interview identify actual app technologies and your responsibilities; distinguish example from production experience.

**59. How do you build and deploy only affected services in a monorepo?**

Detect changes against the merge base (git diff --name-only BASE HEAD), map changed paths plus shared-library dependency graph to impacted services, build/test a matrix for those services, and publish independently versioned artifacts. Shared dependencies trigger dependent builds. Ensure protected main builds and fallback full validation; avoid path filtering that misses changes.

**60. Which metrics validate a 10% canary release before full rollout, and how do you automate rollback? Which KPIs must be checked before removing old canary pods?**

Compare canary with stable at equivalent traffic: HTTP success, p95/p99 latency, saturation, retries, dependency errors and business conversion. Require sufficient sample and a bounded evaluation time, fail on error-budget burn/guardrails, and automate weight reversal using Argo Rollouts/Flagger or pipeline. Promote only after smoke tests/readiness and stable observation; drain old pods and retain artifact for rollback.

**61. How do you handle peak web application traffic after a product launch or during Black Friday while maintaining availability?**

Forecast with historical load and ramp tests; pre-scale bottlenecks, set HPA/ASG targets and limits, use CDN/cache, queue asynchronous work, optimize DB and connection pooling, protect with WAF/rate limits and backpressure. Monitor golden signals and error-budget burn. Have load shedding, feature flags and rollback plans; avoid unbounded scaling that overwhelms databases.

**62. How do on-premises users securely access cloud-hosted applications and code?**

Use private connectivity such as VPN/Direct Connect and private DNS for internal applications, or secure public HTTPS with SSO/MFA and device controls. Access Git via approved enterprise identity, short-lived PAT/SSH certificate and repository RBAC. Restrict network/identity trust, audit access and avoid exposing database ports or embedding credentials.

**63. Which build tools do you use for Java applications?**

Maven and Gradle are common; Maven uses pom.xml, phases and plugins, e.g. mvn clean verify, mvn package. Gradle uses build.gradle(.kts), wrapper ./gradlew clean build. Pin versions/dependencies, cache safely, run unit/integration tests and publish artifact with checksum to trusted repository; use JDK matching target.

**64. What happens when identical PUT requests are sent twice, and when the same name is sent with a different location? Explain idempotency and the role of resource identity.**

PUT is intended to replace or create state at a known resource URI and is idempotent when repeated with the same representation. Repeating identical PUT should leave state the same (status or audit may vary). If name identifies the same URI, different location replaces that resource; if URI uses a different identity it affects another resource. Use If-Match for concurrent updates.

**65. Write an algorithm to find the second-largest integer in an array.**

Track largest and second-largest distinct values initialized to None; for each x, if largest is None or x>largest, set second=largest then largest=x; else if x<largest and (second is None or x>second), set second=x. Return None when fewer than two distinct values. O(n) time/O(1) extra space; clarify duplicate semantics.

Example:

```python
def second_largest(values):
    largest = second = None
    for x in values:
        if largest is None or x > largest:
            second, largest = largest, x
        elif x < largest and (second is None or x > second):
            second = x
    return second
```

**66. How do you display the last ten lines of a large log file without opening it fully?**

tail -n 10 /path/app.log reads the end efficiently without loading the whole file. Use tail -F app.log for following across rotation, or journalctl -u SERVICE -n 10 for journald. In a pipeline grep can filter errors first but may scan the entire log.

**67. Which frontend and backend applications are deployed in your project?**

Explain actual front-end and backend stack, interfaces, deployment locations, dependency stores and how you supported them. Example architecture: React static SPA served by CDN, Spring Boot REST APIs deployed to EKS, PostgreSQL in private RDS; routing via ALB and monitoring via Prometheus. Only claim technologies you actually operated.

**68. How do you clone a remote repository and transfer changes between local and remote repositories?**

git clone URL, cd repo, git switch -c feature/name, edit, git add PATH, git commit -m 'message', git push -u origin feature/name. git fetch updates remote references; git pull --ff-only integrates changes without implicit merge. Review git status/diff and use PR/approved branch policy; never commit tokens.

**69. How do you diagnose application slowness reported by users? Variant: e-commerce application slowness. Variant: latency increases from 5 ms to five minutes; perform urgent RCA.**

Confirm impact, scope and start time using synthetic probes and p99/request error rate. Trace DNS/TLS/CDN/LB/app/dependency latency; compare recent deploys, saturation, thread pools, DB locks and connection pools. Mitigate via rollback, shed traffic or scale confirmed bottleneck. Capture traces and timeline for RCA, verify customer SLI, then add preventive action.

**70. How do you reduce excessive cloud billing for an existing application? Variant: AWS bill suddenly triples.**

Inspect Cost Explorer by service/account/region/tag and daily usage type; compare previous baseline and changes (NAT bytes, cross-AZ transfer, compute, logs, snapshots, data processing). Investigate suspicious spend with CloudTrail and security team. Stop verified idle resources only with owner approval; rightsize, autoscale and enforce budgets/anomaly alerts. Quantify savings with actual usage.

**71. How do you connect on-premises systems to AWS to share files?**

Create Site-to-Site VPN or Direct Connect with route tables, security rules and DNS. Choose S3 + DataSync for periodic transfers; Storage Gateway file gateway for SMB/NFS with backed S3; EFS/FSx for supported direct file access and network reachability. Secure encryption, IAM, bandwidth, checksum validation and retries. Don't expose file shares to internet.

**72. How do you monitor microservice health and enable Spring Boot Actuator?**

Add spring-boot-starter-actuator; expose health, readiness/liveness and prometheus endpoints only to authorized networks, e.g. management.endpoints.web.exposure.include=health,prometheus; include micrometer-registry-prometheus. Configure Prometheus scrape/ServiceMonitor with authentication where needed. Use synthetic probes, golden signals, logs and traces; avoid exposing env/config endpoints.

**73. How do you investigate high pod CPU usage when logs look normal?**

Compare CPU usage to requests and limits, inspect throttling and per-container CPU via kubectl top pods --containers and Prometheus. Correlate traffic, recent deploy, retries/GC/thread activity and node pressure. Use approved profiler and sample stacks; normal logs don't rule out busy loops. Mitigate by scaling or rollback; fix bottleneck rather than blindly raising limits.

**74. How do you load test an application?**

Use k6/JMeter/Locust in authorized staging with realistic traffic mix, ramp, steady-state and spike tests. Define users/RPS, dataset, SLO and stop thresholds. Observe throughput, p95/p99 latency, errors, resource saturation and dependency limits; validate capacity and recovery. Avoid unsanctioned production load tests; use representative test data.

**75. How do you integrate Okta for identity and access management?**

Register app in Okta, configure OIDC Authorization Code with PKCE for interactive clients or SAML where appropriate; set redirect URIs, group/role claims, scopes and MFA. Validate issuer, audience, signature and expiration at app/API. Use lifecycle provisioning via SCIM if needed, least privilege and logs; don't trust claims without token verification.

**76. How do you implement retries for failed API calls?**

Classify transient failures (429, some 5xx/network) vs permanent 4xx. Use bounded exponential backoff with jitter, timeout and Retry-After. For non-idempotent writes use idempotency keys or avoid automatic retries. Add circuit breakers and dead-letter handling for async work; monitor retry amplification and success.

**77. How do you handle a successful payment when order or shipping services fail?**

Use a saga: persist payment/order state durably, publish events using a transactional outbox, retry order/shipping processing with idempotent consumers and correlation IDs. If irreversible failure, compensate via refund/cancellation according to business rules. Reconcile ledger and order state, handle duplicates, alert stuck transactions; avoid assuming distributed ACID across services.

**78. Use Java streams to count duplicate colors in a list and create a map.**

Java example: Map<String,Long> counts = colors.stream().collect(Collectors.groupingBy(Function.identity(), Collectors.counting())); Map<String,Long> dup = counts.entrySet().stream().filter(e -> e.getValue()>1).collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue)); import java.util.function.Function and java.util.stream.Collectors. Define null handling.

**79. Remove duplicate colors from a list.**

Java: List<String> distinct = colors.stream().distinct().collect(Collectors.toList()); ordered streams retain first occurrence. Or new ArrayList<>(new LinkedHashSet<>(colors)). For case-insensitive uniqueness normalize with Locale.ROOT and decide whether to retain original spelling.

**80. Find all pairs in an array that sum to a specified number.**

Use a hash set while iterating: for x, complement=target-x; if seen contains complement, add normalized pair (min,max) to result set; then add x to seen. O(n) expected time and O(n) space. For every pair of indices including duplicates, store lists of prior indexes and emit all matches; clarify semantics.

**81. Describe a task or tool you built from scratch.**

Use STAR with a real tool: explain the recurring manual task, design and inputs, implementation (e.g. Python/Bash or Terraform module), error handling, logs, tests and rollout. Measure time saved or reliability against a baseline. Prepare a sanitized code sample, not proprietary material; if it was a lab, say so.

**82. What do you do in your free time?**

Give an honest answer demonstrating personality, e.g. hands-on AWS/EKS labs, Linux practice, reading technology blogs or family/hobbies. Mention what you enjoy rather than inventing achievements. A technical hobby can connect naturally to learning, but it need not be job-related.

**83. How do you manage code coverage, and how does it differ from code quality?**

Coverage measures executed lines/branches in tests, not correctness. Configure JaCoCo/coverage.py/nyc, publish reports, gate changed-code coverage and track gaps in important logic. Code quality also includes maintainability, complexity, security, style, duplication and review (SonarQube/lint/SAST). High coverage is insufficient without meaningful assertions and edge-case tests.

**84. How do you correct a VM clock that is behind the current time?**

Check timedatectl status and chronyc tracking/sources; confirm time zone versus actual UTC offset. Enable approved NTP (timedatectl set-ntp true where supported, or configure chronyd), verify source reachability and sync. For large skew coordinate time stepping with application owners; abrupt clock changes can affect databases, certificates and logs.

**85. How do you extract errors from log files?**

grep -inE 'error|exception|failed' app.log; for compressed logs zgrep -i ERROR app.log.gz. journalctl -u SERVICE --since '1 hour ago' -p err. Parse structured logs with jq, e.g. select(.level=="ERROR"). Correlate timestamps and request IDs; avoid treating every matching string as a genuine failure.

**86. Can a domain have multiple aliases?**

Yes; DNS names can have multiple aliases pointing to one canonical host via separate CNAME records; a single CNAME owner cannot generally have multiple targets or coexist with other record types. At zone apex use provider-specific ALIAS/ANAME or A/AAAA. For HTTP, configure host routing and TLS SANs for all approved names.

**87. How do you enable communication between applications on two different domains?**

Ensure DNS resolution, routes, firewall/security groups, TLS and API authentication. For browser-origin requests configure selective CORS allowed origins/methods/headers; server-to-server calls do not require CORS. Use private endpoints/VPN or public HTTPS as appropriate. Test DNS, curl, TLS and HTTP; don't disable TLS verification or allow arbitrary credentialed origins.

**88. How do you deploy ML workloads without disrupting running batch jobs?**

Separate batch job capacity from online serving (node pools, queues, quotas). Deploy versioned images with rolling/canary strategy for services, readiness and PodDisruptionBudget; do not terminate active training jobs; use checkpoints and graceful termination. Schedule new jobs on new image, drain older batch nodes only when safe. Monitor GPU, backlog and SLO.

**89. How do you manage and version ML container images in Amazon ECR?**

Build reproducible image with pinned base/dependencies, label model and code version, scan and push to ECR using immutable tag or digest. Store weights in versioned S3/model registry if large; track dataset and metadata separately. Use scoped IAM, lifecycle policies excluding deployed digests, replication if needed. Roll back to prior known image/model pair.

**90. What happens when mvn install runs?**

Maven executes lifecycle phases through install: validate, compile, test, package, verify and install (plugins bound as configured). Installs artifact/POM in local repository (~/.m2/repository) so other local projects can resolve it. It does not automatically deploy to remote artifact repo; use mvn deploy for configured publication.

**91. What is the difference between content and tuple in Terraform? (Original wording unclear; retained for verification.)**

Terraform tuple is an ordered structural type potentially containing different element types, e.g. tuple([string,number]). content is a nested block in a dynamic block defining generated body, not a Terraform collection type. If source meant list vs tuple: list has homogeneous element type, tuple has fixed per-position types. Verify intended wording before answering.

**92. How do you collect application-level metrics for autoscaling?**

Instrument application request rate, queue depth or business metric through OpenTelemetry/Prometheus; expose authenticated scrape endpoint, configure recording rules and metrics adapter for HPA custom/external metrics; KEDA can scale from queues. Set target and minimum/maximum replicas, account for lag/saturation, and test under load. Use CPU requests for CPU-based HPA.

**93. Which metrics indicate application availability and how do you quantify the number of users affected by an outage?**

Availability = successful valid requests / total valid requests over defined window (or successful synthetic intervals). Correlate failure logs, trace IDs, user/session identifiers (privacy-safe), geographic/cohort breakdown and unique impacted users; estimate when not all requests have identity and note uncertainty. Measure duration, error rate and business transactions, not machine uptime alone.

**94. When would you choose on-premises Kubernetes instead of EKS, and vice versa?**

Choose EKS for managed control plane, AWS integrations, scalable node groups and less operational burden; assess cloud cost, quotas, networking and compliance. On-premises suits data residency, established hardware, restricted connectivity or specialized control; team manages control plane, upgrades, HA, storage and security. Compare total ownership cost, portability, recovery and latency rather than features alone.

**95. Describe the microservices in your project, including their number, names and which ones you worked on.**

List genuine services and architecture: API gateway, domain services, databases/queues, count and owners; indicate which you deployed or maintained. Example lab: auth, catalog, order and payment services with REST/event interfaces on Kubernetes. Do not invent exact counts or names. Explain dependency map and a deployment or incident you handled.

**96. What did you learn at your previous company?**

Use a concrete reflection from real work: technical skill improved, teamwork/process change, incident lesson, mentoring or ownership. Explain how it changed your behavior and how you will apply it. Avoid criticizing employer or describing confidential client details.

**97. How many Kubernetes clusters do you manage and which add-ons have you deployed?**

Report actual number of clusters, environments and your access responsibilities. Typical EKS add-ons: VPC CNI, CoreDNS, kube-proxy, EBS CSI, metrics-server, AWS Load Balancer Controller and Prometheus/Grafana; distinguish managed add-ons from Helm-installed tools. Verify with aws eks list-clusters, aws eks list-addons and kubectl get deployments,daemonsets -A.

**98. In C++, which container would you choose to avoid duplicate values: list or set, and why?**

std::set guarantees unique ordered keys, with logarithmic insertion/lookup; std::list permits duplicates and sequential lookup. If ordering is unnecessary, std::unordered_set offers expected constant-time lookup but no order. Example std::set<int> unique(values.begin(), values.end()); clarify whether original insertion order matters.

**99. How do you print the last 15 lines of a file?**

tail -n 15 filename prints the last fifteen lines. For a rotating log use tail -F filename; to display recent service logs use journalctl -u service -n 15. Quote paths containing spaces.

**100. Describe operating system customizations you implemented for project requirements.**

Describe actual OS tuning, e.g. mount partitions, set systemd limits, configure time sync, logrotate, hardened SSH, approved packages and kernel settings. Apply through Ansible/image pipeline and validate via sysctl, systemctl, df, benchmarks and security scan. Explain why each setting is required, baseline, rollback and measurement.

**101. How do you handle a failed Apache Airflow job?**

Check DAG/task logs and state in Airflow UI; inspect scheduler/executor/worker logs, connection credentials, resource capacity and upstream dependencies. Fix root cause, then clear/retry only affected tasks or backfill specific data intervals. Ensure idempotency and prevent duplicate output; monitor downstream and failure alerts, configure retry delays and timeouts.

**102. How do you investigate a production RDS instance reaching 95 percent utilization? Source does not specify the metric.**

Identify metric first: CPUUtilization, FreeStorageSpace, FreeableMemory, DatabaseConnections, IOPS or latency. Compare CloudWatch and Performance Insights/Database Insights with baseline, active queries/waits, logs and recent changes. For storage, increase volume/autoscaling with headroom; CPU investigate queries and pools; memory tune workload/cache. Mitigate impact, verify SLI, alert early.

**103. What motivates you to pursue a cloud engineer role?**

Example structure: enjoyment of automating reliable infrastructure, practical learning with AWS/EKS, interest in scalability and security, and desire to apply operational experience. Give honest evidence (specific lab/work activity) and explain why the role matches your goals rather than a generic statement about cloud popularity.

**104. How do you ingest JSON data and extract its keys as structured fields?**

Validate schema, parse JSON using jq or application parser (Python json.loads), transform keys into typed fields, and route malformed records to a dead-letter store. Example jq -r '.user,.status' data.json; for logs use Fluent Bit JSON parser and index mapped fields in OpenSearch. Prevent unbounded field cardinality; mask PII and validate timestamps.

**105. How do you mitigate a sudden traffic surge that makes a web application unresponsive?**

Check SLI and traffic origin; rate-limit abusive traffic, serve cached content via CDN, scale verified application bottleneck, protect dependencies with queue/backpressure and connection limits. Consider pre-warmed capacity and temporarily disable expensive optional features. Monitor DB/queue/error rate throughout; restore policies after stabilization and investigate demand cause.

**106. Describe five infrastructure attack categories and their mitigations.**

Five common categories: credential compromise (MFA/short-lived credentials); network exposure (private subnets/segmentation); DDoS (rate limits, CDN, shield); vulnerable dependencies/images (patch/scan/sign); injection or misconfigurations (validation, WAF, least privilege, IaC review). Monitor audit and application signals; practice incident isolation and recovery without assuming tools alone eliminate risk.

**107. How would you rate your AWS proficiency out of five and justify it?**

Choose a truthful score and give evidence across AWS networking, IAM, compute, EKS, IaC, monitoring and security. Say which services you operate independently and where you need documentation or specialist help. For instance 3–4/5 may be defensible with practical troubleshooting and clear learning gaps; don't claim mastery of every service.

**108. Describe the toughest implementation challenge you faced and what you learned.**

Use STAR: specific constraint (e.g. service connectivity or failed rollout), why difficult, investigation and choices, measured outcome and lesson. Distinguish your contributions from team work; include preventive automation/test introduced. Practice example only if not a real incident.

**109. What immediate actions do you take when /var is 90% full?**

df -h /var and df -i identify capacity vs inode exhaustion; du -xhd1 /var | sort -h, journalctl --disk-usage and lsof +L1 find logs/deleted-open files. Rotate/archive verified logs, stop runaway writer or expand filesystem if safe. Do not rm database/docker files blindly. Validate free space and set retention/alerts.

**110. How do you ensure collaboration between development and operations under pressure?**

Declare incident severity, shared communication channel, incident commander and clear owners, prioritize restoring service, share evidence and decision log. Use agreed change/rollback procedure, short status updates and escalation. After resolution conduct blameless RCA and assign tracked remediation with deadlines. Build trust through documented ownership rather than blame.

**111. Describe reducing deployment time and your approach.**

Baseline build/deploy timestamps, identify critical path and manual waits. Apply dependency cache, parallel independent tests, prebuilt immutable images, affected-service builds, GitOps automation and rolling deployment. Compare p50/p95 across comparable releases and ensure tests/security gates remain. Report genuine measured improvement only.

**112. Describe a rollback during a major release, what went wrong and lessons learned.**

State actual release and symptom; stop promotion, compare stable/canary and revert using versioned artifact/manifests (kubectl rollout undo or GitOps revert as appropriate). Validate traffic and database compatibility, then RCA and improve tests/guardrails. If using a practice scenario, say so; don't invent production accident.

**113. Describe an automation strategy that failed and your corrective action.**

Example practice: automation used hard-coded hosts and failed after autoscaling. Pause job, revert changes, inspect logs, replace inventory with tag-based discovery, add scoped dry run and idempotency tests, roll out gradually. For personal experience state actual root cause, corrective action, measured outcome and learning.

**114. How do you ensure accountability and ownership during failures?**

Assign incident commander, communications lead, technical owners and escalation path. Maintain timeline, action log and clear handoffs; focus on service restoration and evidence. Document blameless corrective actions with one accountable owner and due date, verify closure through testing. Distinguish accountability for work from personal blame.

**115. Describe a successful DevOps transformation and your role in driving change.**

Describe a real transformation: baseline manual deployment/lead time, introduce CI/CD, IaC, versioned artifacts, monitoring, security gates, training and phased rollout. Measure deployment frequency, lead time, change failure rate and recovery time, plus customer SLIs. Explain your role versus team; do not present hypothetical quantified outcomes as real.

**116. How do you automate provisioning the deployment platform to eliminate manual intervention after CI builds a package?**

CI builds/tests/scans and publishes immutable artifact. Trigger infrastructure pipeline (Terraform plan/apply with environment approval and state locking), export validated outputs, bootstrap EKS/VM/ECS and deploy via Helm/GitOps or Ansible. Separate infrastructure lifecycle from frequent app releases; prefer preprovisioned platforms. Use workload identity, health gates and rollback.

**117. How do you decide which deployment environment is required and evaluate prerequisites through outputs for a new infrastructure project?**

Determine dev/test/staging/prod by business purpose, data sensitivity, SLO and deployment policy; define account, region, VPC/subnets, IAM, quotas, DNS, certificates and dependencies. Terraform outputs expose IDs/endpoints, not secrets; consume trusted outputs via pipeline with validation, remote state access controls and clear environment separation. Test preconditions before deploy.

**118. How do you grant access to a user? (Source does not specify the platform.)**

Identify requested platform/resources, role, access duration and approval. Use centrally managed identity, SSO/MFA and least-privilege group/role; avoid permanent admin credentials. AWS example IAM Identity Center permission set assigned to account; Linux example add authorized user to scoped group. Test effective access, audit grant and periodic revoke/review.

**119. Describe an automation initiative you contributed to in your organization.**

Use genuine example: automated repetitive deployment, monitoring, provisioning or patching. Describe inputs, design, failure handling, idempotence and CI validation, team adoption and measurable saved effort. If lab-only, distinguish it from workplace initiative and explain how to productionize.

**120. How do you manage a growing Terraform codebase of thousands of lines that becomes slow over time?**

Split code into reusable modules and independent state boundaries by lifecycle/ownership; avoid giant dependency chains and excessive data sources. Profile slow providers with logs and plan timings, pin versions, use remote state and CI parallelism across independent stacks. Avoid routine -target; migrate state carefully with moved blocks/backups and test each split.

**121. How do you provide dashboard access to an external VPN vendor manager who has no AWS account?**

Prefer identity federation/guest account in dashboard identity provider with scoped read-only RBAC and MFA, or Grafana managed workspace authorized external identity if supported. Put dashboard behind approved VPN/private proxy, restrict data sources and network access, time-limit authorization and audit. Do not share IAM passwords or unrestricted dashboard links.

**122. How do you reduce latency for international users accessing an application hosted in India?**

Use CDN/CloudFront with nearby edge caching, optimize payload/compression and TCP/TLS reuse; Route 53 latency-based routing only helps when multiple healthy regional endpoints exist. Global Accelerator can improve network path; replicate service/data to regions if write consistency and residency allow. Measure regional p95 and cache hit rate before/after.

**123. How do you patch a VM in a private subnet using apt update?**

Ensure outgoing route to approved NAT/proxy or internal APT mirror reachable over VPN/private network. Verify DNS, route, TLS and repository signing keys; run sudo apt update, review available upgrades and apply approved scope via SSM/Ansible. AWS service endpoints alone don't provide public Ubuntu repository access. Never expose SSH for patching.

**124. How do you perform regular patching?**

Inventory OS/application versions and CVEs, test approved updates in nonprod, take appropriate backup/snapshot, schedule maintenance and drain instances in batches. Use Patch Manager/Ansible, reboot as required, verify services and security baseline, monitor regression and rollback if needed. Record exceptions and track patch compliance.

**125. How do you prevent Terraform deployments to one environment while allowing another?**

Separate accounts, credentials, state backends and CI environment permissions. Apply policy/approval checks that permit dev but block prod, e.g. IAM deny updates in prod except release role or environment branch protection. Lock state, validate environment variable/account identity, and review plan; don't depend on naming conventions or workspace selection alone.

**126. How do you validate a completed blue-green deployment?**

Validate green health/readiness and synthetic/business smoke tests before switching traffic, then compare error rate, latency, throughput and DB compatibility after switch. Observe sufficient traffic and error budget; verify DNS/caching, session continuity and background jobs. Keep blue available for fast rollback until stable, then drain and decommission according to policy.

**127. Check whether a string is a palindrome using a for loop.**

Python: s=input().strip(); ok=True; for i in range(len(s)//2): compare s[i] with s[-1-i]; if different set ok=False and break. Print ok. O(n) time/O(1) extra space; optionally normalize case and remove nonalphanumeric characters if specified.

Example:

```python
def palindrome(s):
    for i in range(len(s) // 2):
        if s[i] != s[-1 - i]:
            return False
    return True
```

**128. Count occurrences of Hello in the string Hello World Hello.**

Python: text='Hello World Hello'; print(text.count('Hello')) returns 2. For whole words use len(re.findall(r'\bHello\b', text)); specify case sensitivity. count finds nonoverlapping substring occurrences; a word boundary prevents counting 'HelloWorld'.

**129. Extract the full line containing the first occurrence of a pattern in a file.**

grep -m 1 -F 'pattern' file.txt prints the first matching full line, and grep -n -m 1 -F adds line number. Use grep -E for regex or -i for case-insensitive matching. Check exit status 1 for no match and 2 for error.

**130. Find files recursively modified more than five hours ago but still within today.**

GNU find: find . -type f -newermt 'today' ! -newermt '5 hours ago' -print. This selects files newer than today's local midnight and at/before cutoff. If now is before 05:00 no files match. Clarify inclusive boundaries and timezone; use -xdev if required.

**131. Validate an integer of at least two digits; classify divisibility by 3, 5 or both; otherwise test primality and list nontrivial divisors.**

Parse input as integer only if regex ^[0-9]{2,}$ (define signed numbers separately). If n%15==0 report both, else test n%3 and n%5. Otherwise enumerate i from 2 through isqrt(n), collect i and n//i whenever divisible, deduplicate; no nontrivial divisors means prime (n>=2). O(sqrt n); validate large inputs.

Example:

```python
from math import isqrt

def classify(s):
    if not s.isascii() or not s.isdecimal() or len(s) < 2:
        raise ValueError("Enter at least two digits")
    n = int(s)
    if n % 15 == 0:
        return "divisible by both 3 and 5"
    if n % 3 == 0:
        return "divisible by 3"
    if n % 5 == 0:
        return "divisible by 5"
    if n < 2:
        return "neither prime nor composite"
    divisors = {d for i in range(2, isqrt(n) + 1) if n % i == 0
                for d in (i, n // i)}
    return sorted(divisors) if divisors else "prime"
```

**132. Validate a single uppercase alphabet input; for matching letter-number records in a file calculate min, max and sum, then delete matching lines.**

Validate letter with regex ^[A-Z]$. Parse each line as letter and numeric value; gather matching values and compute min/max/sum when nonempty. Preserve nonmatching original lines in temporary file; review and atomically replace source only after backup, preserving permissions. Handle malformed lines and file locking; never delete while another process writes.

**133. Extract unique IP addresses and their count from a continuously updated application log.**

For structured logs extract source IP using jq, validate IPv4/IPv6 via Python ipaddress and count in a set; tail -F app.log feeds a streaming process. For historical logs sort -u and wc -l after extraction. Avoid counting proxy IP instead of trusted client-IP field; use bounded windows/state for large streams.

**134. How do you proactively detect issues after a new web deployment before users notice?**

Run post-deploy synthetics on critical journeys, compare golden signals and business KPIs against baseline, watch canary versus stable, readiness and dependency latency. Alert on multi-window SLO burn and high-confidence anomalies with rollout version labels. Automatically pause/roll back on guardrails, confirm through external probes before declaring success.

**135. How do you decide between rollback and a hotfix during a production issue?**

Prefer rollback when regression is tied to recent deploy, last version known good and schema/data compatible. Hotfix if rollback unsafe (irreversible migration/security urgent) and a small well-tested correction restores faster. Compare impact, risk, recovery time and evidence; pause rollout, get incident-owner approval, validate and record decision.

**136. How do you diagnose RDS slowness and relieve memory pressure without resizing or downtime?**

Inspect CloudWatch/Database Insights active sessions, waits, FreeableMemory, SwapUsage, connections and query plans. Reduce excessive connection pools, cancel only verified offending queries with authorization, optimize slow SQL/indexes safely and shift read load to existing replica if available. Tune application cache/throttle work; avoid online parameter changes that require reboot; verify SLI.

**137. What checks occur after deployment to each environment before promotion to the next?**

After dev: unit/integration/contract tests, lint and security scans. QA: functional/regression, test data and smoke checks. Staging: production-like load, security, migration and rollback rehearsals. Prod canary: health, latency/errors and business metrics. Gate promotions on immutable artifact digest and required approvals; log evidence and rollback.

**138. How do real-time multiplayer games or streaming applications handle heavy concurrent sessions with low latency?**

Distribute sessions geographically, use edge routing and autoscaled regional servers; prefer UDP-based protocols for latency-sensitive games when appropriate, adaptive bitrate/CDN for streaming. Keep real-time state near clients, partition/shard sessions and use reliable persistence for critical operations. Monitor RTT, jitter, packet loss, concurrency and capacity; handle reconnects/backpressure.

**139. How does traffic flow between two applications behind public ALBs in the same VPC, and how does cost compare with internal ALBs?**

Calling public ALB DNS resolves public addresses; VPC clients require outbound reachability (often NAT for private subnet) and traffic may incur NAT/public/cross-AZ processing costs. Internal ALB resolves private IPs and routes privately, avoiding internet/NAT path; ALB hourly/LCU and applicable cross-AZ fees still apply. Use internal endpoints for service-to-service, and verify routes, SGs and pricing.

**140. Should app registration precede App Service deployment? Clarify identity requirements.**

Not necessarily: App Service can be deployed first; for Entra authentication register the app before configuring OAuth redirect URI/client ID, or use App Service authentication creation workflow. For workload access to Azure resources, enable system/user-assigned managed identity and grant RBAC, often no separate app registration needed. Distinguish user login app identity from workload identity.

**141. How do you handle a failed rollback?**

Freeze promotion and repeated retries; declare incident. Compare actual state to previous immutable artifacts/config and identify rollback failure (schema incompatibility, missing image, permissions or capacity). Route traffic to stable environment or use a tested forward fix. Recover from data backup only under recovery plan; verify customer SLI and preserve evidence.

**142. How do you investigate intermittent external API connectivity failures in a Lambda payment application while protecting payment consistency?**

Correlate Lambda request IDs, external API codes, TLS/DNS timing, NAT metrics, concurrency and provider status. Retry transient errors with bounded backoff/jitter and idempotency keys; persist payment state, reconcile ambiguous outcomes before charging again, and use async DLQ/destination. Never log payment secrets.

**143. How do you investigate a failing production instance?**

Check blast radius and drain/replace instance if redundant. Review status checks, CloudWatch, SSM OS logs, resource saturation, network and recent changes; compare healthy peers. Preserve snapshot if needed for RCA, recover from known-good AMI/config, verify target health. Do not terminate sole copy of data.

**144. Which AWS CDK commands do you use?**

cdk init app --language typescript; cdk synth generates CloudFormation; cdk diff previews changes; cdk bootstrap prepares account/region; cdk deploy applies reviewed stack, cdk list shows stacks, cdk destroy removes resources (confirm). Pin CLI/library versions and review IAM changes.

**145. How do you delete old or untagged ECR images?**

Use ECR lifecycle policy for untagged images older than N days or tagged images beyond retained count. Preview with aws ecr start-lifecycle-policy-preview before applying policy. Retain active and rollback digests, confirm replication requirements; avoid indiscriminate batch-delete-image.

**146. How do you enforce tenant isolation at the API layer in a multitenant application?**

Derive tenant identity from validated token/server lookup; authorize every endpoint and scope DB queries, cache/queue keys and storage by tenant. Use row-level security or separate storage for stronger boundaries. Rate limit and audit per tenant, test cross-tenant IDOR. Never trust arbitrary tenant headers/UI filtering.

**147. How do you automate secure VM decommissioning, including data shredding?**

Drain workload, validate migration and retain required backups/legal holds, revoke access, remove DNS and dependencies. Encrypted disks may use approved cryptographic erasure/provider sanitization (file shredding is unreliable on SSD/snapshots). Delete authorized disks/snapshots, verify inventory/billing and document audit evidence.

**148. How do you determine the number of service mesh control planes and data planes?**

Control plane count depends on primary/remote or multi-primary architecture, cluster topology and trust/HA boundaries. Data plane proxies/ambient components correspond to participating workloads/nodes; inspect actual config, istioctl proxy-status, cluster workloads. Evaluate failure domains, identity and latency.

**149. How are requests for new cloud resources received, reviewed and fulfilled?**

Ticket/self-service catalog captures owner, business purpose, environment, data classification, capacity, cost and expiry. Platform/security review policy/quotas and IaC plan; apply approved request with scoped identity, tag and monitor. Return outputs and assign lifecycle owner/decommission schedule.

**150. How do you provision an EC2 instance for a developer's local deployment requirements?**

Gather OS, workload, CPU/memory, storage, ports and budget. Terraform approved AMI, private subnet, encrypted EBS, scoped instance role/SG and SSM access; bootstrap packages with Ansible/cloud-init. Tag owner/expiry, monitor and auto-stop dev resources when safe. Avoid open SSH.

**151. How do you securely communicate between pods in different namespaces?**

Use Service DNS service.namespace.svc.cluster.local, allow required ports via ingress/egress NetworkPolicy with supported CNI, authenticate workloads and use mTLS as needed. Inspect svc/endpointslice/networkpolicy and test from authorized pod. Namespaces alone don't isolate network.

**152. Why might Kubernetes be needed even when Docker volumes are available? Original question wording is uncertain.**

Docker volumes preserve data but don't handle multi-node orchestration, replicas, failover, rollout or discovery. Kubernetes adds PV/PVC, CSI and StatefulSet abstractions plus scheduling. Use standalone Docker for simple host and Kubernetes when cluster requirements justify complexity.

**153. How do you share custom plugins across roles?**

Place custom plugins in versioned Ansible collection plugins/modules, filter, lookup, inventory etc.; reference FQCN and install via requirements.yml. Role-local library/filter_plugins also supported. Test collection in CI, publish approved artifact and avoid global path hacks/embedded credentials.

**154. How do you configure Azure Monitor alerts?**

Select Azure resource/Log Analytics scope, signal, threshold, evaluation window/dimensions; create action group and alert rule with severity and notification. Test firing and recovery, tune sustained thresholds against SLO and use policy/IaC for consistency.

**155. What types of VNet peering are available?**

Regional VNet peering links same-region VNets; global peering spans regions. Configure reciprocal links, nonoverlapping CIDRs and permissions. Gateway transit/forwarded traffic only where needed; peering isn't transitive. Assess data transfer cost and UDR/NVA transit.

**156. How do you evaluate Azure Application Gateway versus a network gateway for cost and functional requirements?**

Application Gateway is HTTP(S) L7 with path/host routing, TLS/WAF; VPN/ExpressRoute gateway provides network connectivity, not reverse proxy. Azure Load Balancer handles L4. Compare protocol, WAF, throughput, availability, capacity/hourly/data charges; choose by actual requirement.

**157. How do you analyze logs across 100 applications?**

Collect structured logs via Fluent Bit/agents/OTel to centralized Log Analytics/OpenSearch/Loki. Label app/env/version/trace ID; query across time and correlate metrics/traces. Protect PII, enforce retention/RBAC, monitor ingestion and avoid unbounded indexing cardinality.

**158. Which tool automates configuration management and deployment across VMs and containers?**

Ansible manages VM config/deployment and Docker/Kubernetes through collections/API. Terraform provisions infrastructure, Helm/GitOps manages app desired state. Use Ansible OS/package tasks and immutable container builds; don't patch containers by SSH.

**159. Describe your experience across Dev, QA and Prod.**

Explain real dev rapid build/test, QA integration/regression and prod controlled release, monitoring and rollback. Promote same digest with environment-specific config and restricted prod identities. Distinguish actual operational access and responsibilities from lab experience.

**160. How do you pass variables and parameterize an Azure pipeline? How do you reference an output variable from a previous stage? How do you manage Terraform pipeline variables for dev, live and feature environments?**

Azure Pipelines parameters compile-time; $(name) macro variables and $[...] runtime expressions. Emit ##vso[task.setvariable variable=foo;isOutput=true]value in named step; later stage uses stageDependencies.Build.Job.outputs['step.foo']. Use protected variable groups/templates, per-env tfvars/state/service connections; don't output secrets.

**161. How do you implement centralized logging across multiple clouds and environments?**

Use OTel/Fluent Bit and cloud-native exports to centrally managed platform; tag cloud/account/region/environment, timestamp and trace ID. Encrypt, use scoped workload identity and access controls, retention and redaction. Buffer outages and manage cross-cloud egress/data residency; verify all sources.

**162. How do you configure workload identity federation between GitHub Actions and Google Cloud or Azure?**

GitHub workflow permissions id-token: write, contents: read; define OIDC trust scoped to repo/ref/environment. GCP workload identity pool/provider and SA impersonation, Azure Entra federated credential plus azure/login. Scope cloud roles to resources, verify issuer/audience/subject, avoid persistent secrets.

**163. Which basic Azure services have you used or would you select?**

Typical Azure services: VNet/NSG, VM/Scale Sets, Blob, SQL/PostgreSQL, AKS/ACR, App Service, Functions, Key Vault, Monitor, Entra ID. Describe concrete use cases and only claim hands-on services actually used.

**164. Describe an end-to-end Azure deployment you implemented.**

Example lab: Terraform provisions RG, VNet, ACR, AKS identities; CI tests/scans and pushes image, deploys Helm, exposes Application Gateway, Key Vault secrets and Azure Monitor. Validate readiness, smoke/rollback and cost. Describe actual implementation only if real.

**165. How do you connect a three-tier .NET application using Azure App Service, Function Apps and Service Bus?**

App Service frontend calls HTTPS API backend; backend stores data in private database and publishes Service Bus queue/topic. Function App consumes events idempotently with retry/dead-letter. Use managed identities, Key Vault, VNet/private endpoints and Application Insights correlation; monitor queue lag.

**166. Which Azure storage components have you used? Explain Azure storage types.**

Storage account services Blob (object; block/append/page), Files (SMB/NFS), Queue (messages), Table (NoSQL); managed disks are VM block storage; Data Lake Gen2 adds hierarchical namespace. Choose tiers, LRS/ZRS/GRS, endpoints and access; describe actual usage.

**167. Which Azure or on-premises backup services have you used and what challenges did you encounter? Explain Azure Recovery Services vault and backup strategies.**

Recovery Services vault retains supported VM/workload backup points and Site Recovery scenarios; Backup vault supports selected workloads. Set policies, retention, RPO/RTO, soft delete/immutability, encryption, restore tests. On-prem agent or native backups; discuss actual challenges like bandwidth/consistency.

**168. How do you rotate Azure Key Vault secrets and deploy a PFX certificate to Application Gateway with AKS ingress? Which Application Gateway setting is used to upload the SSL certificate and why? Describe automation of CSR, CER and PFX certificate operations.**

Generate CSR/key securely; CA issues CER; bundle key+chain into password-protected PFX when needed. Store cert in Key Vault or upload to Application Gateway HTTPS listener TLS certificate; managed identity access for supported vault integration. AKS ingress controller reconciles routing; backend TLS separate. Rotate before expiry, validate hostname/chain; never log private key.

**169. Write a sample YAML CI/CD pipeline showing its overall structure. Write an Azure pipeline structure.**

Azure YAML: trigger main; stages Build (checkout, compile, test, scan, publish artifact), DeployStaging (dependsOn Build, deployment job environment, download immutable artifact, deploy, smoke), Prod (protected environment, canary, verify, rollback). Use pool, jobs, steps and templates; service connections and protected secrets.

**170. How do you integrate Azure Key Vault with Jenkins or Azure Pipelines, including access policies? Explain authentication and network connectivity between Azure DevOps and Key Vault.**

Grant workload identity/service connection Key Vault Secrets User or legacy minimal access policy Get/List. AzureKeyVault@2 or Jenkins supported vault plugin fetches at runtime. Private endpoint requires agent VNet/DNS reachability. Use federated identity, mask logs, troubleshoot permission/firewall separately.

**171. How would you choose between AWS and Azure?**

Compare workload fit, existing contracts/skills, regions/residency, IAM/networking, HA/DR and TCO. Test proof-of-concept cost/latency/operations. AWS fits an EKS estate, Azure may fit Microsoft/Entra integration; avoid simplistic service counts.

**172. How do you investigate periodic ten-second latency spikes every fifteen minutes in AKS without code changes?**

Compare periodic timing with CronJobs, node maintenance, GC, cache refresh, DNS TTL, DB jobs and autoscaler. Trace latency spans and monitor throttling, node pressure, dependency and LB health. Reproduce suspected periodic task safely; mitigate verified bottleneck and observe multiple cycles.

**173. What lessons can you learn from recent AWS and Azure outages?**

Consult official postmortems for named outages; general lessons: shared dependencies, retry storms, control-plane vs data-plane, DNS/recovery sequencing. Design AZ redundancy and regional DR per RTO/RPO, test failover and external SLI/independent alerts; multi-region alone doesn't guarantee recovery.

**174. How do you implement transaction management across two databases and ensure rollback on exceptions?**

Compatible databases may use XA/coordinated two-phase commit, with latency/availability tradeoffs. Prefer saga/outbox for distributed services: local transactions, durable events, idempotent consumers, compensating actions and reconciliation. Local rollback does not undo remote committed state.

**175. How do you debug intermittent health-check failures in AKS end to end?**

Trace DNS→App Gateway/LB→Service/EndpointSlice→pod/dependencies. Verify probe path/protocol/host/source/timeout, pod readiness/events/logs and rollout, backend health and NSG/UDR. Test from same network, isolate failing layer and validate sustained health.

**176. How do you implement secure dynamic secret rotation in Azure DevOps pipelines?**

Federated service connection fetches Key Vault secret at runtime; rotate by creating new credential/version, updating consumers during overlap, validating and revoking old. Scope RBAC, mask logs, don't persist secrets in artifacts. Prefer managed identity over rotating password where supported.

**177. How do you use Azure Application Gateway with WAF for a sensitive banking application?**

Use Application Gateway WAF v2, zonal redundancy where supported, TLS cert, private backend and optional HTTPS re-encryption; restrict NSG and tune managed WAF rules detection→prevention, narrow exceptions. Monitor access/WAF logs, DDoS controls, failover tests and regulatory requirements.

**178. What causes intermittent DNS resolution failures during Azure deployments?**

Check CoreDNS/custom resolver, VNet private DNS links, endpoint records and TTL, UDP/TCP 53, conditional forwarding and search domains. Compare nodes/pods with dig/nslookup; look at resolver saturation, rollout and endpoint propagation. Fix evidenced problem not blanket DNS retries.

**179. How do you detect and resolve Azure Functions throttling?**

Monitor 429/5xx, execution duration/concurrency and backlog; identify plan quota, scaling limits, trigger backlog or downstream throttling. Tune concurrency/batch, bounded retries, queue and plan capacity when justified. Ensure idempotency and verify latency/backlog recovery.

**180. Plan blue-green deployment with rollback on Azure using Terraform and pipelines.**

Terraform builds blue/green slots or parallel targets and stable route; pipeline deploys immutable green, backward-compatible migrations, readiness/load/smoke checks then traffic shift/slot swap. Observe SLI and rollback routing to blue. Protect state, approval and artifact retention; don't destroy stable before validation.

**181. Write Terraform code to create an Azure App Service.**

Terraform skeleton: azurerm provider features {}, resource group, azurerm_service_plan with os_type="Linux", sku_name="B1", RG/location, azurerm_linux_web_app with unique name, RG/location/service_plan_id and site_config {}. Configure identity/TLS; fmt, validate and plan, remote state before apply.

Example:

```hcl
terraform {
  required_providers {
    azurerm = {
      source = "hashicorp/azurerm"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "app" {
  name     = "rg-app-demo"
  location = "Central India"
}

resource "azurerm_service_plan" "app" {
  name                = "asp-app-demo"
  location            = azurerm_resource_group.app.location
  resource_group_name = azurerm_resource_group.app.name
  os_type             = "Linux"
  sku_name            = "B1"
}

variable "app_name" {
  type = string
}

resource "azurerm_linux_web_app" "app" {
  name                = var.app_name
  location            = azurerm_resource_group.app.location
  resource_group_name = azurerm_resource_group.app.name
  service_plan_id     = azurerm_service_plan.app.id
  https_only          = true

  identity {
    type = "SystemAssigned"
  }

  site_config {}
}
```

**182. How do you build three images, push them to Azure Container Registry and deploy to AKS using Kubernetes manifests?**

docker build -t REG.azurecr.io/svc:SHA path for each image, authenticate via az acr login or federated CI and push. Grant AKS kubelet identity appropriate pull role. Deployment/Service per app with digest, probes and limits; kubectl apply -f manifests and rollout status. Don't use latest.

**183. How do you export existing Azure resources into Terraform code?**

Inventory via az resource list/resource graph, write corresponding resource blocks, terraform import or import blocks with IDs; plan -generate-config-out can assist supported resources. Compare plan for unintended changes, then refactor modules. State import alone isn't full code; protect secrets.

**184. How do you enforce Azure Policy tag and location restrictions using Terraform at scale?**

Assign Azure Policy definitions/initiative for allowed locations/tags at management group/subscription via Terraform. Test audit then deny/modify, managed identity and remediation for pre-existing resources. Define expiring exceptions and verify compliance; avoid accidentally blocking critical operations.

**185. How do you monitor Azure VM memory and alert above 80 percent?**

Collect guest memory with Azure Monitor Agent/data collection rule/VM Insights rather than assuming platform metric. Use Log Analytics query or guest metric for >80% sustained, action group and alert test. Correlate swap, cache and workload baseline.

**186. Which CI/CD, artifact storage, vulnerability scanning and registry tools would you choose for hybrid on-premises and Azure infrastructure?**

CI Jenkins/GitHub/Azure with private self-hosted agents, Nexus/Artifactory/Azure Artifacts; registry ACR/private OCI; Trivy/SonarQube/SAST/SBOM/signing. Shared templates and digest-based promotion, identity and vaulted secrets. Choose by compliance, network and licensing.

**187. How do you manage AWS and Azure with a single DevOps process while controlling security and cost?**

Common CI, Terraform provider modules, OCI and Helm; separate account/subscription state and identities. Central policy/security checks, tags/budgets and unified observability; avoid unnecessary cross-cloud egress. Use provider-native capabilities when justified.

**188. Which cloud platforms or services other than AWS and Azure are you familiar with?**

GCP Compute Engine/GKE/Storage/IAM, OCI Compute/OKE/Object Storage, OpenStack/private cloud and on-prem Kubernetes are examples. Describe equivalents and differences; distinguish actual hands-on from conceptual knowledge.

**189. How do you renew an expired TLS certificate on Azure Application Gateway?**

Renew cert including hostname/full chain, store new version in Key Vault or import PFX in listener cert configuration. Update listener reference as needed; verify managed identity access and backend TLS independently. Test openssl s_client/curl, monitor expiration, retain previous valid cert until confirmed.

**190. Is Azure Application Gateway a Layer 4 or Layer 7 service?**

Azure Application Gateway is primarily L7 HTTP(S) with routing, TLS termination/WAF. Azure Load Balancer handles L4 TCP/UDP; VPN gateway network tunnels. Verify feature/protocol fit rather than using HTTP gateway for all traffic.

**191. What is SCP? (Nitor source does not expand the acronym; AWS service control policy or secure copy may be intended.)**

AWS SCP limits maximum permissions for Organizations member accounts/OUs but never grants permissions. Secure copy scp transfers files over SSH (recent implementations use SFTP by default), e.g. scp file user@host:/path. Clarify context.

**192. Why use self-hosted runners instead of default hosted runners? Explain runs-on and runner configuration. Compare Microsoft-hosted and self-hosted Azure agents.**

Hosted agents fresh and managed, but limited private connectivity/custom HW. Self-hosted runner accesses private network/tools, requires patching, isolation and safe handling of untrusted PRs. GitHub runs-on: [self-hosted, linux]; Azure pool: name: PrivatePool. Prefer ephemeral instances and scoped identities.

**193. Write a Terraform dynamic block skeleton for an Azure resource.**

Azure NSG dynamic "security_rule" { for_each=var.rules; content { name=security_rule.value.name; priority=security_rule.value.priority; direction="Inbound"; access="Allow"; protocol="Tcp"; source_port_range="*"; destination_port_range=security_rule.value.port; source_address_prefix=security_rule.value.cidr; destination_address_prefix="*" } }. Typed inputs and unique priorities; validate.

Example:

```hcl
variable "rules" {
  type = map(object({
    priority = number
    port     = string
    cidr     = string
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
      source_address_prefix      = security_rule.value.cidr
      destination_address_prefix = "*"
    }
  }
}
```

**194. How do you pass a subnet ID output from a VNet module into a VM module?**

Module vnet output subnet_id = azurerm_subnet.app.id; root module vm passes subnet_id=module.vnet.subnet_id; child declares type string and sets network_interface ip_configuration.subnet_id. Implicit dependency, no hardcoded ID.

**195. How do you recover a deleted Azure DevOps pipeline and prevent accidental deletion?**

YAML pipeline recover from Git and recreate pointing to correct branch/connections/variables. Deleted pipeline restore UI/API depends on Azure DevOps feature and retention; verify current capabilities before claiming history. Restrict delete permission, protect repo and audit configs.

**196. Can a pod requesting 500 MB with a 4 GiB limit be scheduled in a 32 GB AKS cluster already using 30 GB? Explain scheduling, HPA and VPA.**

Scheduler uses allocatable per-node capacity minus requests, not actual cluster usage. If one node can fit 500 MB request with constraints, pod can schedule; 4 GiB limit may cause pressure/OOM. HPA changes replicas on metrics, VPA recommends/updates requests. Inspect describe nodes/pod.

**197. How are pipeline logs stored in Azure DevOps?**

Azure Pipelines task stdout/stderr and timeline logs stored per run, view/download UI/API subject to retention/RBAC. Artifacts/tests separate retention. Mask secrets, export audit logs as required and distinguish local agent diagnostics.

**198. How do you connect VMs in different Azure VNets?**

Configure reciprocal VNet peering nonoverlapping CIDRs or VPN/hub transit. Verify UDR, NSG, firewall, DNS and gateway transit; peering not inherently transitive. Network Watcher connection troubleshoot and authorized private IP tests; don't open public ports.

**199. How do you build an image and push it to Azure Container Registry?**

az acr login --name REG; docker build -t REG.azurecr.io/app:SHA .; docker push REG.azurecr.io/app:SHA. CI federated identity with appropriate push permission; scan, record digest, verify repository metadata; avoid admin password/latest.

**200. Write automation to list running EC2 instances across five AWS accounts using STS.**

Use read-only cross-account IAM role with trust and ec2:DescribeInstances. Iterate five IDs/regions, STS assume-role, temporary credentials isolated per invocation, aws ec2 describe-instances --filters Name=instance-state-name,Values=running. Paginate and report account/region/ID/tags; handle denied/expired roles and never log keys.

Example:

```python
import boto3
from botocore.exceptions import ClientError

def inventory(account_ids, regions):
    sts = boto3.client("sts")
    for account_id in account_ids:
        creds = sts.assume_role(
            RoleArn=f"arn:aws:iam::{account_id}:role/Inventory",
            RoleSessionName="inventory"
        )["Credentials"]
        session = boto3.Session(
            aws_access_key_id=creds["AccessKeyId"],
            aws_secret_access_key=creds["SecretAccessKey"],
            aws_session_token=creds["SessionToken"],
        )
        for region in regions:
            try:
                ec2 = session.client("ec2", region_name=region)
                pages = ec2.get_paginator("describe_instances").paginate(
                    Filters=[{"Name": "instance-state-name", "Values": ["running"]}]
                )
                for page in pages:
                    for reservation in page["Reservations"]:
                        for instance in reservation["Instances"]:
                            print(account_id, region, instance["InstanceId"])
            except ClientError as exc:
                print(account_id, region, exc.response["Error"]["Code"])
```

**201. Which Azure Monitor metrics do you use for Kubernetes?**

Monitor container CPU usage/throttling, memory working set/OOM, restart count, pod readiness and pending pods, node condition/saturation, disk/IO, network, request error/latency and HPA. Azure Monitor Managed Prometheus/container insights collect telemetry; use Grafana or Azure dashboards, SLO alerts and compare requested vs actual resources.

**202. Which Azure DevOps tools have you used and where do you publish CI pipeline output using Azure Artifacts? Define Azure Artifacts.**

Azure DevOps includes Repos, Pipelines, Boards, Test Plans and Artifacts. Azure Artifacts feeds store versioned packages (NuGet, npm, Maven, Python, Universal Packages) and upstream sources; publish build output with appropriate task/tool and feed authentication. Pipeline artifacts are run-associated files, not identical to package feeds. Explain actual tools used.

**203. How do you enable communication between Azure subscriptions?**

Use reciprocal VNet peering across subscriptions with correct RBAC and nonoverlapping CIDRs, hub/network gateway if needed. Private endpoints may expose specific PaaS service privately. Configure route tables, NSGs, private DNS and tenant identity permissions, test reachability. Subscription boundary is management/billing, not inherently a routing connection.

**204. How do you retrieve, analyze and present changing data from Azure Data Factory, including pipeline automation?**

Use ADF linked services/datasets and parameterized Copy Data/Mapping Data Flow to ingest from source with incremental watermark or CDC as supported. Store raw/curated data, transform with SQL/Databricks, publish to Power BI or analytics service. Schedule triggers, retries, error sink and monitoring; protect credentials via managed identity, validate schema/counts.

**205. How do you protect AKS endpoints and which AKS networking model do you use?**

Choose AKS network model based on IP capacity and connectivity: Azure CNI overlay reduces VNet IP use; flat Azure CNI integrates pod addresses with network; verify current options. Restrict control-plane access/private cluster, NSGs, NetworkPolicy, workload identity, private registry/Key Vault; protect external ingress with TLS/WAF and scoped authentication.

**206. How do you block a particular domain in Azure Application Gateway?**

For inbound host filtering use multi-site listener with allowed hostnames and a WAF custom rule matching Host header for blocked domain, action Block; test rule order and logging before enforcement. For outbound domain blocking use Azure Firewall/proxy/DNS policy, not Application Gateway ingress rules. Host rules alone aren't authentication.

**207. Estimate the effort to write IaC and deploy an Azure App Service.**

Estimate from prerequisites: approved subscription/network/identity and template reuse, App Service plan/app config, private endpoint/DNS, cert, pipeline, logging/tests and approval. Simple lab may take hours; hardened production several days depending on integrations. Break effort into discovery, code, review, deploy and validation; avoid promising exact time without scope.

**208. How do you scale an Azure SQL database when CPU exceeds 75%?**

Alert sustained Azure SQL CPU >75%, examine Query Store/top queries, waits, indexes and connections first. Scale database compute/service tier or elastic pool capacity via approved action/automation if needed; serverless autoscaling may fit compatible workloads. Test cost/performance, cooldown and rollback; scaling doesn't fix bad queries.

**209. How do you deploy to AKS using Helm charts?**

Package chart with Deployment/Service/Ingress, requests, probes, values per environment, immutable image digest. Connect to AKS using scoped identity; helm lint, helm template, helm upgrade --install app ./chart -n app --create-namespace -f values-prod.yml --atomic --timeout 10m (verify behavior). Check rollout, smoke test, helm history/rollback; GitOps source should remain authoritative.

**210. How do you securely store credentials in Azure Pipelines?**

Use protected variable groups linked to Key Vault or runtime Key Vault fetch and federated service connections, not plain YAML. Scope environment access, mask logs and avoid secrets in command args/artifacts. Rotate credentials, use managed identities, restrict pipeline permissions; verify masking is not protection for transformed values.

**211. What types of Azure subscriptions are available?**

Subscriptions organize Azure resource management, access and billing; offers may include pay-as-you-go, enterprise/Microsoft Customer Agreement, CSP, dev/test and student/free. Offer eligibility/pricing varies. Use management groups for governance and separate subscriptions for prod/nonprod or teams, not different subscription offers as security mechanisms.

**212. How do you integrate SonarQube with Azure DevOps? Deploy a shared file for two customers to Kubernetes and on-premises systems.**

Azure Pipelines SonarQube extension/service connection: Prepare analysis, build/test, Analyze, Publish quality gate; block promotion on policy. For shared file use one versioned artifact/config, deploy with namespace-specific ConfigMap/volume or object store in Kubernetes, and Ansible copy/template to on-prem. Separate customer credentials/config, checksum and permissions; test both.

**213. How do you extract the tenth word from a file? Specify whether counting is per line or across the file.**

Per line: awk '{if(NF>=10) print $10}' file. Across entire file: awk '{for(i=1;i<=NF;i++) if(++n==10){print $i; exit}}' file. Default blank-delimited fields; define punctuation/CSV semantics separately.

**214. How do you onboard a new project from source code to release management across Dev, QA and Prod?**

Discover app build/test/runtime, dependencies, environments and owners; create repo/branch protections, CI compile/test/security scans and artifact publish; IaC for environments and CD with staged approvals. Configure monitoring/secrets, test rollback, promote same artifact dev→QA→prod with env config. Document ownership/runbooks and release gates.

**215. Which Azure DevOps services would you like to learn next and why?**

Choose relevant next learning goals honestly, e.g. AKS networking and workload identity to complement EKS, Azure Policy for governance, or Azure Pipelines for multi-cloud releases. Explain practical lab you would build and how it improves reliability/security; don't claim training equals production.

**216. How do you route requests to healthy backend pods across three regions if one fails?**

Use global traffic manager/Front Door/Route 53 with multi-region healthy regional endpoints, health probes and failover/routing policy. Within each region LB routes to ready pods; ensure independent capacity, data replication/consistency, DNS caching and session handling. Test regional failure, failback and RTO/RPO; region health should reflect actual service.

**217. How do you prevent miscommunication among multilingual stakeholders in email threads?**

Use simple clear language, explicit action owner/deadline/timezone and summarize decisions in shared thread. Avoid idioms, use translation with review of technical terms if needed; ask stakeholders to confirm agreement and capture unresolved points. Use diagrams/examples for complex issues, protect sensitive content.

**218. What career achievement are you most satisfied with? Can simple improvements count?**

Small improvements count if measurable and useful. Use real STAR example: removed repetitive manual step, improved alert or documentation, reduced lead time/error. Give baseline, your action and verified impact; share learning and teamwork instead of inventing a dramatic achievement.

**219. Introduce yourself and describe your role and experience.**

Concise intro: current role/relevant tenure, core technology strengths, one genuine implementation/outcome and reason for target role. Example template: “I'm a DevOps engineer focused on AWS, CI/CD and Kubernetes; I have worked on [actual project]. I automate [actual tasks] and troubleshoot [actual scope].” Keep dates and experience truthful.

**220. Describe infrastructure administration experience including licensing, billing, cost reduction and security.**

Describe actual infrastructure inventory, licensing/renewal compliance, chargeback/tagging, cost analysis and security patch/IAM governance. Explain rightsizing, utilization and backup monitoring. Distinguish owning budgets/licensing decisions from providing reports; report measured savings only.

**221. Describe your hands-on Docker and Terraform deployment experience.**

Example practical flow: Terraform VPC/IAM/EC2 or EKS, remote state and plan review; Dockerfile multi-stage build, image scan, tag/push and deployment verification. Demonstrate commands terraform plan/apply (approved), docker build/push and rollback; explain what you personally implemented versus lab.

**222. Describe your Java coding experience.**

State actual Java ability: reading Spring Boot build/config/logs, Maven/Gradle, writing scripts/tests or Java code if real. If primarily DevOps, describe supporting Java applications without claiming backend development. Explain a practical build/debug task and what you learned.

**223. Describe your day-to-day DevOps tasks and Kubernetes and Terraform integration experience.**

Typical activities: review alerts, investigate incidents, maintain CI/CD, approve IaC plans, provision EKS/IAM/VPC and manage manifests/Helm/GitOps. Keep state and workloads separate, validate terraform plan and kubectl rollout. Distinguish actual hands-on daily tasks and team responsibilities.

**224. Describe your application and infrastructure deployment experience and primary technology stack.**

Explain real architecture: cloud provider, compute/orchestrator, IaC, CI/CD, registry, monitoring/security and storage. Example AWS EKS + Terraform + Jenkins + Docker/ECR + Prometheus. Describe app deployment and infrastructure lifecycle separately and identify your ownership.

**225. Describe your production deployment experience and deployment frequency.**

Provide actual release frequency and prod responsibility; describe change ticket, build/test/security evidence, immutable artifact, approval, canary/rolling rollout, monitoring and rollback. If prod exposure limited, state it clearly. Avoid invented release counts or unrestricted access.

**226. How do you protect data and recover backups if an entire region and multiple cloud providers experience outages?**

Define critical datasets, RPO/RTO; encrypt versioned backups in separate security accounts, geographic regions and permitted independent provider/offline media. Preserve keys and recovery credentials separately, immutability and access separation. Test restore and failover, verify checksums and recovery dependencies. Multi-cloud backups alone don't guarantee running service.

**227. What experience do you have with Kafka or other messaging systems?**

Describe genuine Kafka/message service experience, distinguishing producer/consumer operation and platform administration. Concepts topics/partitions, consumer groups, offsets, retries, DLQ and idempotency; monitor lag, retention, replication and broker health. For AWS SQS/SNS compare queues vs pub/sub; don't claim Kafka operation if lab-only.

**228. Describe your client industry, project tools and number of pods managed.**

Identify actual client industry and permitted project description, tools and responsibilities. Report pod count from kubectl get pods -A --no-headers | wc -l for a specific cluster/time, distinguish replicas vs services and avoid confidential details. State scope and scale accurately.

**229. Describe your team management and client proposal experience.**

Explain real team size, responsibilities, coordination, mentoring and proposals. For client proposal gather requirements, compare technical options and estimates, document risks/cost/benefits, validate with stakeholders. Distinguish contributing vs owning decisions; don't claim people management if not actual.

**230. Describe a recent challenging task and how you manage pressure or competing deadlines. How do you manage team workload and expectations under tight deadlines?**

Use STAR for a real challenge: competing tasks rank by customer impact, deadlines and dependencies; negotiate scope/owners, timebox investigation, escalate blocked tasks and give concise updates. During incident delegate according to skills and maintain shared action log. Describe outcome and learning, no fabricated specifics.

**231. How do you work with a technically inexperienced or difficult team member or lead?**

Assume good intent; align on outcome, explain technical tradeoff with evidence and diagrams, pair or mentor privately, agree next action. For persistent disagreement document options/risks and involve appropriate lead. Avoid blame; respect safety and change controls. Give real example if available.

**232. What questions would you ask your interviewer?**

Ask role-specific questions: how are deployments/incident ownership organized? What are key SLOs and current reliability bottlenecks? What EKS/IaC/security stack and scale? What would success in first 90 days look like? Ask compensation/notice expectations at suitable stage.

**233. Describe bare-metal servers and enterprise storage experience (HP/Dell); source gives no specific questions.**

Bare-metal administration includes rack/server lifecycle, BIOS/firmware, iLO/iDRAC, RAID, SAN/NAS, monitoring, patching and vendor support. Discuss provisioning and redundancy conceptually if no experience; specify actual HP/Dell hardware/storage and tasks only when true. Avoid guessing model/count.

**234. Describe your RDS MySQL data volume and primary/replica topology.**

Report actual dataset size and measured growth, RDS engine, instance type, storage and primary/replica/Multi-AZ topology. Query AWS RDS console/CloudWatch FreeStorageSpace and allocated storage, read-replica list/lag, DB size query. Multi-AZ standby for HA is different from read replica; don't invent numbers.

**235. How do you handle a severity-1 incident or failed production deployment causing downtime? Explain stakeholder and team management during a failed deployment.**

Declare Sev1, incident commander, stop releases, assess customer impact, communicate cadence and owners, gather telemetry and mitigate fastest safe way (rollback/traffic switch/restore). Verify services and business transactions, document timeline, then RCA and corrective actions. Preserve evidence, avoid blame and use authorized changes.

**236. Describe introducing a new DevOps tool or practice and obtaining team buy-in.**

Describe real pain point, compare tool options, run controlled proof of concept, measure value, present migration/training/security risks, get owner approval and roll out incrementally. Gather feedback and document runbooks. A small change is valid; state real role rather than inventing adoption.

**237. Describe a cross-functional team conflict and how you resolved it.**

Use STAR: disagreement over release risk or ownership, listen to interests, review shared evidence/SLO and agree decision criteria, escalate unresolved risk to decision owner, document action and result. Don't blame colleagues. Provide actual example only.

**238. How do you communicate technical issues to nontechnical stakeholders?**

Lead with user/business impact, severity, scope and ETA/uncertainty; avoid jargon, explain current mitigation, next update and decision needed. Example “checkout intermittently fails; we have reverted the release and are verifying transactions; next update in 15 minutes.” Share deeper evidence with technical responders separately.

**239. How do you mentor junior DevOps engineers while delivering projects on time?**

Pair on representative tasks, provide clear runbooks, review PRs with explanation, assign bounded work and safe nonprod practice. Protect deadlines through milestones and escalation; progressively increase ownership. Use feedback and learning goals instead of micromanagement; retain peer review for risky production changes.

**240. Describe your experience with Docker Swarm.**

Docker Swarm uses manager/worker nodes, services/replicas, overlay networking and rolling updates. Commands docker swarm init, docker node ls, docker service ls/ps, docker stack deploy; maintain manager quorum and secure secrets. Compare Kubernetes ecosystem and operational complexity; state lab vs production familiarity.

**241. How do you use Nexus or Artifactory to store artifacts and dependencies? Explain JFrog repository types and use cases.**

Nexus/Artifactory host packages (Maven/npm/PyPI), proxy/cache external repositories, and group/virtual repos aggregate approved sources. JFrog local stores internal artifacts, remote proxies and virtual combines. Configure build credentials scoped to repo, checksums, immutability, retention and vulnerability scans; publish using Maven deploy/CI.

**242. What happens internally during a Maven build when dependencies are fetched from repositories?**

Maven reads POM, resolves parent and dependency graph, chooses versions by dependency management/mediation, checks local ~/.m2 cache then configured remote or mirror repositories (with auth/checksums). Downloads POM/JAR and transitive dependencies, runs lifecycle plugins. mvn dependency:tree diagnoses conflicts; pin versions and use approved mirrors.

**243. Where is pom.xml located in a Maven project? Explain the purpose of pom.xml.**

pom.xml resides at project root; multi-module projects have root parent POM and module POMs. Defines groupId/artifactId/version, dependencies, plugins, packaging, properties and profiles. Maven reads it to build lifecycle/dependency graph; mvn help:effective-pom shows inherited effective config.

**244. How do you build, test and deploy a containerized application to Kubernetes using GitHub Actions?**

Workflow triggers PR/main; checkout, test, build OCI image, scan/SBOM, authenticate via OIDC, push immutable SHA/digest to registry. Deployment job depends on tested build, protected environment and scoped kube access; helm upgrade or GitOps manifest PR, verify rollout and smoke. Never deploy untrusted PR with prod secret.

**245. Write a YAML pipeline to test and deploy from Dev to UAT.**

YAML outline: trigger branch; stage Dev build/test/publish; deploy dev and smoke; stage UAT dependsOn Dev, download same artifact, deployment job environment UAT, approval and integration tests. Use variables/templates for env config, scoped service connections and failure/rollback steps; no rebuild on promotion.

**246. Explain the stages of a CI/CD pipeline. Explain the role of continuous integration and your end-to-end CI/CD process.**

CI checkout, lint, unit/integration tests, compile/package, security scans and publish versioned artifact. CD deploys to dev/QA/staging, validates and promotes through approvals/canary/rolling; observe and rollback. CI provides rapid feedback and integration confidence, CD repeatable release. Keep artifact immutable and credentials scoped.

**247. Describe a CI/CD pipeline you built independently.**

Explain actual pipeline ownership: trigger/branch, build agent, dependencies, tests, security, registry/artifact, IaC and deployment approval, smoke/rollback and alert. Show syntax or repo with sanitized data and measured result. If only lab pipeline, clearly indicate that.

**248. Which CI/CD tools have you used?**

Compare Jenkins declarative/scripted, GitHub Actions workflow, GitLab CI and Azure Pipelines, plus GitOps (Argo CD) for deployment. Explain actual use and one pipeline pattern, plugin/runner security, artifact promotion and rollback; don't list as production tools if just learned.

**249. How do you dynamically provision ephemeral dev/test environments through pipelines?**

Pipeline creates unique environment ID from PR, Terraform separate workspace/backend or namespace, deploy immutable image, seed sanitized test data, run tests, expose temporary private endpoint. TTL automation and PR-close cleanup with owner tags, quotas and approval for expensive resources. Avoid shared state/concurrent collisions and never clone sensitive prod data unrestricted.

**250. Describe your experience with Databricks pipelines.**

Databricks Jobs/Workflows orchestrate notebooks, SQL, Spark tasks and dependencies; deploy jobs via Bundles/Terraform and CI, parameterize environment, use managed identity/secret scopes and cluster/job compute. Monitor task runs and data validation, retry idempotent writes. Clarify actual experience vs conceptual example.

**251. Describe your team size, support versus project work, responsibilities and QA/UAT pipelines.**

Report factual team size, split support/project work, responsibilities and environment access. Explain QA/UAT pipeline artifact promotion, approval, smoke/regression tests, rollback and issue tracking. Distinguish working within a team from leading it; no invented headcount.

**252. How do you ensure cost-efficient infrastructure autoscaling under heavy CI/CD workloads?**

Use ephemeral autoscaled runners with workload-specific instance types, queue-based scaling, max replica/quota budgets and spot capacity for retryable builds. Cache trusted dependencies, use incremental builds and parallelism only when beneficial. Monitor build latency/cost per run, idle agents and capacity; protect critical workloads from CI spikes.

**253. Where do you write and store pipeline YAML or code?**

Store Jenkinsfile, .github/workflows/*.yml, .gitlab-ci.yml or azure-pipelines.yml in version-controlled repo; reusable templates in protected shared repo/package. Use CODEOWNERS, PR reviews and branch protection, pin action versions and lint. Avoid secrets in YAML; store external secret references.

**254. How do you schedule a validated pipeline for a stage or main branch?**

Configure GitHub Actions on.schedule with UTC cron (runs default branch), Azure Pipelines schedules cron + branches include/main and always as intended, Jenkins cron trigger. Ensure branch/environment and tests approved, use concurrency/locking and protected credentials. Document timezone and monitor missed runs; manual dispatch for controlled rerun.

**255. How do you configure approval gates in a CD pipeline?**

Use protected CD environments with authorized reviewers, branch restrictions and required checks. Azure environment Approvals and checks, GitHub environment required reviewers, Jenkins input step with authorized submitters. Separate build/deploy permissions and record approvals; require same artifact digest, timeout and escalation; never bypass gates.

**256. How do you monitor end-to-end SLA for a payments pipeline?**

Measure successful payment completion ratio, end-to-end latency p95/p99, queue age and failed/ambiguous transactions, not just service uptime. Propagate correlation/idempotency IDs across stages; monitor traces, metrics and reconciliation against ledger. Alert on sustained SLO burn, failures and stuck transactions while protecting sensitive data.

**257. What do you do when a production pipeline is blocked by missing approvals and stakeholders are unavailable?**

Do not bypass production approval. Notify incident/change owner through escalation policy and identify authorized backup approver; provide evidence and impact, pause safely or use approved emergency process if genuine emergency. Keep rollback option, document delay and resume after recorded approval.

**258. How do you configure job dependencies and prevent concurrent runs in GitHub Actions? Compare needs and concurrency.**

needs defines job dependency and output access; independent jobs run concurrently unless dependencies. concurrency groups serialize workflow/job runs, e.g. group: deploy-prod, cancel-in-progress: false for deployments; group per PR with cancellation for stale tests. Beware pending runs may be replaced; protect shared environment via appropriate deployment locks.

**259. How do you review a GitHub Actions workflow snippet for incorrect or missing steps?**

Check YAML syntax/indentation, trigger/branches, permissions, runs-on, checkout, required tool install, tests and artifact transfer, job dependencies, correct secrets and environment approvals. Validate with actionlint, dry CI on test branch; ensure failures block deployment, no untrusted PR secret access and pinned actions. Ask for snippet for exact diagnosis.

**260. How do you handle parallel execution in CI/CD workflows?**

Use job matrix or independent jobs with no needs; Jenkins parallel stages or Azure matrix strategy. Partition tests/services, isolate workspaces/artifacts and avoid racing shared infra/state. Limit max-parallel by runner capacity and cost; aggregate results and fail promotion if any required job fails. Serialize deployment to shared environment.

**261. How do you deploy a Python application on AWS using a Jenkins pipeline?**

Jenkinsfile stages checkout, create Python venv/install pinned dependencies, pytest/lint, build Docker image, scan, authenticate to ECR using instance/assumed role, push SHA digest, deploy ECS/EKS with Helm or update task definition, verify smoke/health and rollback. Use scoped prod approval, no long-lived AWS keys, and retain artifact.

**262. How do you integrate automated testing into pipelines to ensure code quality?**

Integrate unit tests on PR, integration tests with temporary dependencies, contract and end-to-end suites, security/lint/coverage gates and report publication. Fail fast on required checks, parallelize where safe, quarantine flaky tests with owner/deadline rather than ignoring failures. Test immutable artifact and block promotion if critical regression detected.

**263. Describe the types of CI/CD pipelines you have worked on.**

Discuss actual pipelines: CI build/unit tests/package, CD staged promotion, IaC plan/apply, container build/scan, GitOps sync, security or patch pipelines. Explain trigger, agent, artifact, approval, failure handling and metrics for one real pipeline. Distinguish workflows you maintained versus observed or practiced.

**264. Write a GitHub Actions or GitLab CI pipeline deploying three microservices in parallel.**

GitHub Actions outline: matrix strategy service: [api, orders, users], build job checkout/test/build/push each service image with SHA; deploy job needs: build, same matrix and protected environment, update each service using image digest, verify rollout. If deploys share database/schema or namespace state use ordering/locks. Aggregate required job failures and pin actions.

**265. Configure pipeline triggers for specific branches, excluded branches and pull requests.**

GitHub Actions on.push.branches: [main, 'release/**']; branches-ignore or negated patterns as appropriate (don't combine conflicting filters), on.pull_request.branches: [main]. Filter paths only if dependency graph accounted for. GitLab rules: if CI_COMMIT_BRANCH == 'main' or CI_PIPELINE_SOURCE == 'merge_request_event'; final when: never. Test expected trigger in nonprod.

**266. How do you configure a manual trigger in GitHub Actions?**

Set on: workflow_dispatch in .github/workflows/deploy.yml; add typed inputs (environment choices, artifact version), permissions and protected environment. Run workflow from Actions UI or gh workflow run deploy.yml -f environment=dev. Validate inputs and require prod approval; workflow must exist on default branch for manual trigger availability.

**267. Write a GitHub Actions workflow to build and push a Docker image; explain workflow steps and AWS integration.**

Workflow PR tests; push to main build job: checkout, configure AWS credentials via OIDC role, ECR login, docker build -t REG/app:SHA ., scan, docker push and record image digest. Permissions contents:read,id-token:write, role restricted to repo/ref and ECR push. Use pinned actions, nonroot image and immutable tags; separate deploy approval.

**268. How would you respond to a developer requesting removal of slow code-quality checks from a pipeline?**

Identify slow checks with timing and compare risk. Keep required quality/security gates; optimize caching, parallelism, changed-code analysis and fast PR vs fuller main suites where policy allows. Discuss evidence with developers/security owner, pilot and measure speed without regression. Never silently disable mandatory checks.

**269. How do you prioritize multiple critical issues during a CI/CD failure?**

Declare incident scope; rank by production impact, security/data risk, critical release path and dependencies. Freeze unsafe deploy, isolate/root-cause using pipeline logs, assign owners and communicate cadence. Restore essential CI/CD via safe rollback/retry, verify gates, then address lower-priority issues. Record timeline and preventative changes.

**270. Describe detecting and responding to a pipeline security vulnerability.**

Example: scanner or audit detects vulnerable runner/dependency or leaked secret. Pause affected workflow, isolate runner, revoke/rotate credentials, determine affected builds/artifacts, patch and rebuild from trusted source, scan/sign and validate. Notify security owner, review audit logs and add dependency pinning/secret scanning. Describe actual case if available.

**271. How do you implement rollback capability in a CI/CD pipeline? Explain automatic rollback triggers and CI/CD versus Kubernetes responsibility.**

Keep immutable previous digest/manifests and rollback command/traffic switch. Pipeline gates canary metrics, readiness, smoke and SLO; on failure stop/pause and revert Git desired state or helm rollback. Kubernetes Deployment reconciles and reports progress but doesn't automatically undo every failed rollout; controller/pipeline handles promotion/rollback. Ensure DB compatibility.

**272. Do you use separate pipelines for three environments or one shared pipeline? Write a Groovy build, test and deploy pipeline.**

Prefer reusable pipeline template with separate protected environment config/permissions and same artifact promotion; separate pipelines if isolation/compliance requires. Jenkins skeleton: pipeline { agent any; stages { stage('Build'){steps{sh './build.sh'}} stage('Test'){steps{sh './test.sh'}} stage('Deploy'){steps{input 'Approve?'; sh './deploy.sh'}} } post { failure { echo 'Investigate/rollback per runbook' } } }. Use environment-specific approved identity.

**273. How does caching work in GitHub Actions?**

GitHub Actions cache stores reusable dependencies by key (OS, tool version, lockfile hash) with restore-keys fallback; save on successful job as configured. Use setup-java/setup-node cache or actions/cache, e.g. key hashFiles('**/pom.xml'). Cache isn't artifact promotion; never cache secrets or untrusted executable content across trust boundary.

**274. Write a GitHub Actions workflow to build and test a Java Maven application, create a JAR artifact and upload it; where is the workflow stored?**

Store .github/workflows/maven.yml. Trigger on push/PR; job runs-on ubuntu-latest, checkout, setup-java with correct JDK and Maven cache, run mvn -B clean verify, upload-artifact with path target/*.jar (or explicit module path). Verify tests and checksum; publish to repository on approved main/release only.

**275. How do you automate iOS builds in a CI/CD pipeline?**

Use macOS runner with pinned Xcode/iOS SDK; checkout, resolve dependencies, run xcodebuild test on simulator, archive and export signed IPA. Secure signing certificates/provision profiles in keychain/approved secret store, use App Store Connect API scoped key and fastlane if needed. Separate test distribution/TestFlight and production approval; clean ephemeral runner.

**276. How do you securely manage application environment variables in CI/CD?**

Externalize config using environment-scoped variables and vault/secret manager; retrieve runtime secret via workload identity, don't embed into image/build logs. Use approved variable groups/Kubernetes Secrets or External Secrets, restrict RBAC, rotate and validate missing values. Masking doesn't prevent disclosure through transformed output; never pass secrets in visible CLI.

**277. How do you respond when credentials appear in CI/CD logs?**

Treat as compromise: stop job, restrict affected log access, revoke/rotate exposed credential immediately, inspect audit/use since exposure and notify security incident owner. Remove secret from source/history only under policy, redact/delete logs if authorized, rebuild with new credentials. Add secret scanning, workload identity and no-echo controls; don't merely mask future logs.

**278. How do you implement feature toggles in deployment pipelines?**

Use centrally managed feature flags separated from deployments (AppConfig/LaunchDarkly/open-source). Create flag default off, deploy compatible code, enable test cohort/percentage, monitor business SLI and turn off if regression. Audit and scope flag changes, define expiry/removal, avoid flags for authorization bypass; handle schema compatibility.

**279. Which policies do you enforce in CI/CD pipelines?**

Enforce PR review, protected branches, unit/integration/coverage and quality gates, SAST/SCA/secret/image/IaC scans, SBOM/signature, least privilege and immutable artifacts. Protect prod approvals, segregate environments/state, audit releases and verify smoke/rollback. Exceptions require owner, rationale and expiry; avoid policy that hides failures.

**280. Given Customers(customer_id, customer_name) and Orders(order_id, customer_id, order_date, amount), write SQL to find customers with more than three orders in the last 90 days.**

PostgreSQL: SELECT c.customer_id,c.customer_name,COUNT(*) AS order_count FROM Customers c JOIN Orders o ON o.customer_id=c.customer_id WHERE o.order_date >= CURRENT_DATE - INTERVAL '90 days' GROUP BY c.customer_id,c.customer_name HAVING COUNT(*)>3; use DATEADD(day,-90,GETDATE()) in SQL Server. Clarify timestamp boundary and index Orders(customer_id,order_date).

Example:

```sql
SELECT c.customer_id, c.customer_name, COUNT(*) AS order_count
FROM Customers c
JOIN Orders o ON o.customer_id = c.customer_id
WHERE o.order_date >= CURRENT_DATE - INTERVAL '90 days'
GROUP BY c.customer_id, c.customer_name
HAVING COUNT(*) > 3;
```

**281. How do you execute a playbook on all database servers except one?**

Use ansible-playbook -i inventory db.yml --limit 'db:!db03' (quote shell pattern), or hosts: 'db:!db03' in play. Run --list-hosts first and use serial for maintenance. Verify exact inventory names; don't rely on IP pattern if hosts are aliases.

**282. How do you handle database connections when a client application has no connection pooling?**

Introduce application connection pool if possible (HikariCP etc.), or RDS Proxy/PgBouncer with compatible transaction/session behavior. Set maximum concurrency, timeouts and retry budget; monitor DB connections/CPU/waits. Avoid unlimited new connections per request, verify session variables and transactions when pooling.

**283. Explain best practices for provisioning EC2, RDS and MongoDB resources, including database-specific considerations.**

EC2: rightsize, private subnet/SSM, encrypted EBS, scoped role/SG, backups, monitoring. RDS: private DB subnet group, Multi-AZ as needed, parameter group, secret rotation, storage autoscaling, backup restore and query metrics. MongoDB: replica set/sharding as needed, indexes, TLS/auth, disk/backup consistency, monitor replication lag. Provision with Terraform and separate data lifecycle.

**284. How do you reclaim storage space from a MongoDB database dump? Clarify whether the goal is compression, filtering or database compaction.**

For smaller backup use mongodump --gzip --archive=backup.gz, filter collection/query if retention allows; test mongorestore to isolated target. Deleting documents doesn't necessarily return disk space to OS. Compact or resync replica under supported MongoDB procedures and maintenance constraints; snapshot/backup first. Clarify whether reducing dump or live storage.

**285. How do you restrict access to a database in a private subnet to authorized users?**

Private DB subnet, no public endpoint; SG allows DB port only from authorized application SG or VPN/proxy/SSM access path. Require DB role with least privilege, TLS and secret rotation/IAM auth where supported, audit and time-bound access. Restrict network and DB independently; no broad 0.0.0.0/0.

**286. How do frontend API requests reach the correct backend and database using host/path routing rather than only Kubernetes Services?**

DNS directs host to LB/Ingress/Gateway; listener rules route host/path (api.example.com/orders) to correct Service/target group and endpoints. Backend application uses configured private database endpoint/credentials, not routing SQL directly by HTTP path. Verify TLS host, path rewrite, Service readiness and DB connectivity; isolate authorization by service.

**287. Is etcd a SQL or NoSQL database and why?**

etcd is a distributed strongly consistent key-value store (NoSQL, not relational SQL); uses Raft consensus for replicated state, revision/watch and transactions. Kubernetes stores API object state in etcd. It doesn't support arbitrary SQL joins; protect quorum, latency, backups and access. Managed EKS control plane hides etcd.

**288. How do you horizontally and vertically scale an RDS database? Explain the steps.**

Vertical: monitor CPU/memory/IO, select compatible larger DB class, modify with planned maintenance/failover, verify and rightsize. Horizontal: read replicas for read traffic and endpoints/routing; Aurora reader autoscaling where applicable, write scaling requires architecture/sharding or appropriate engine. Multi-AZ standby is HA not general read scaling. Test replication lag, failover and cost.

**289. How do you reduce Google Cloud Storage bucket costs?**

Analyze GCS billing by storage class, operations, egress and retention. Apply lifecycle transitions/deletion, choose region/tier (consider retrieval/min duration), remove obsolete object versions and avoid unneeded cross-region copies. Use caching/compression and storage analytics; preserve compliance/restore needs and test lifecycle rule before broad delete.

**290. Which Git commands do you use daily?**

git status, diff, log --oneline, fetch, pull --ff-only, switch -c, add, commit, push, branch, stash, rebase/merge under team policy and revert. Explain fetch vs pull and staged vs unstaged. Prefer PR review and non-destructive undo on shared branches; avoid force pushes.

**291. Explain your branching strategy, why it was chosen, how it supports environments, releases and hotfixes, and how you prevent merges from breaking a release branch. Explain branch-specific deployment, PR checks and approvals. Explain feature-branch triggers and developer-to-deployment workflow. What is Git and what branching strategy do you use? Include pipeline creation mechanism.**

Trunk-based (short-lived features, protected main, tags and release branches as needed) suits frequent CI; GitFlow suits scheduled releases with more overhead. CI PR checks/test/security, CODEOWNERS and approvals; branch-specific env target with separate protected prod promotion using same immutable digest. Prevent direct push, require up-to-date checks and branch protection, cherry-pick approved hotfix to releases and main; Git is distributed version control.

**292. Which Git commands stage, commit and push a locally modified file to a remote repository?**

git status; git diff -- path; git add path; git diff --cached; git commit -m 'Describe change'; git push -u origin feature/branch (or git push if upstream set). Use PR to merge protected branch. Avoid git add . blindly when secrets/unrelated edits may exist.

**293. What happens internally in the Git object database and index when git add runs?**

git add hashes file contents and stores blob object (content-addressed, compressed), updates index/staging area with path, mode and object ID. It does not create commit or update branch. Commit creates tree from index and commit metadata/parent; inspect git diff --cached and git ls-files --stage.

**294. How do you resolve merge conflicts and inspect source and target commit history? How can conflict resolution be automated safely? Discuss automatic conflict resolution and its risks.**

Fetch target and inspect git log --graph --oneline --all, git diff target...source. Merge/rebase branch per policy, inspect conflicts via git status and markers, understand both changes, manually resolve, add and continue; run tests and PR review. Rerere can reuse known conflict resolution; automated ours/theirs can silently discard changes, use only with verified semantics.

**295. How do you recover a main branch lost after a force push and safely push the recovered branch to the remote?**

Stop writes and notify team. Find old tip via reflog (git reflog show main), other clones, GitHub PR/commit refs or backups; create recovery branch at verified SHA (git branch recovered SHA), inspect log/diff and preserve current remote tip separately. Restore through approved PR or carefully authorized --force-with-lease after fetch; verify remote history. Never blindly force.

**296. How do you remove the last two Git commits, considering whether they have been shared?**

If shared, git revert HEAD~1..HEAD or revert the two commits in correct reverse order, preserving history; resolve conflicts/test. If private/unpushed, git reset --soft HEAD~2 keeps staged changes, --mixed unstages, --hard discards (only with explicit intent). Preserve backup branch and verify state before rewriting.

**297. Which GitHub validations do you perform before and after a commit?**

Before commit: git status/diff, tests, lint/format, secret scanning and intended files only. After commit/push: verify SHA and PR diff, required CI/security checks, approvals, branch protection, artifact and deployment status. Ensure no credentials/unrelated files and correct target branch; use signed commits if policy.

**298. How do you extract all Git commits from the last three days?**

git log --since='3 days ago' --oneline (current branch), add --all for all refs; --format='%h %ad %an %s' --date=iso for details. If exact 72-hour boundary desired use timestamp. Note author vs committer dates; git log defaults to commit history timestamp semantics.

**299. How do you compare changes between two Git commits?**

git diff SHA1 SHA2 compares snapshots; git diff --stat SHA1 SHA2 summarizes; git log SHA1..SHA2 shows commits reachable from SHA2 not SHA1. For PR-style diff use git diff BASE...HEAD (merge base). Use -- path to restrict files.

**300. How do you undo changes from one developer among ten contributors without removing unrelated commits?**

Identify target commits with git log --author and review patches; git revert specific SHA(s) in reverse chronological order on new branch, handle dependencies/conflicts and test. For merge commits specify correct mainline only after review. Avoid rewriting shared history or reset that removes unrelated contributors' changes.

**301. How does Python's GIL affect multithreaded web services and what alternatives exist?**

CPython traditional GIL permits one thread executing Python bytecode at time; I/O-bound threads still useful, CPU-bound often limited. Use asyncio for cooperative I/O, multiprocessing/process workers or native extensions that release GIL; free-threaded CPython builds may differ and need compatibility testing. Benchmark workload and avoid unbounded concurrency.

**302. How do you schedule a task every 15 minutes using Windows PowerShell and Linux cron?**

Linux crontab: */15 * * * * /usr/bin/python3 /path/task.py >> /var/log/task.log 2>&1; use absolute paths, lock to prevent overlap and timezone. Windows Task Scheduler New-ScheduledTaskAction powershell.exe with script args; New-ScheduledTaskTrigger -Once -At (Get-Date) -RepetitionInterval (New-TimeSpan -Minutes 15), Register-ScheduledTask scoped account; configure duration/run policy.

**303. Which Linux command changes file permissions? Explain Linux file permission types and Windows/Linux experience.**

chmod changes permissions, e.g. chmod 640 file (owner rw, group r, others none) and chmod u+x script. Read=4/write=2/execute=1; directory execute allows traversal, write controls entries (with execute). chown changes owner/group, ACL via setfacl. Windows uses NTFS ACLs; state real OS experience, avoid chmod 777.

**304. Which Linux command mounts a filesystem?**

mount attaches filesystem: sudo mount /dev/sdb1 /mnt/data after lsblk -f and mkdir -p /mnt/data; verify findmnt/df -h. Persistent /etc/fstab uses UUID, filesystem type and options; test mount -a carefully. Never format existing disk without checking data; unmount before removal.

**305. Write a script to validate an IPv4 address.**

Python ipaddress: import ipaddress; def valid(s): try: return isinstance(ipaddress.ip_address(s),ipaddress.IPv4Address); except ValueError: return False. Python syntax requires try/except indented on separate lines. Test 192.168.1.1 true, 256.1.1.1 false, ::1 false; define leading-zero policy (stdlib strict).

Example:

```python
import ipaddress

def is_ipv4(value):
    try:
        return isinstance(ipaddress.ip_address(value), ipaddress.IPv4Address)
    except ValueError:
        return False
```

**306. Where do you store a user's SSH public key to grant server access?**

Place public key in target user's ~/.ssh/authorized_keys (or configured AuthorizedKeysFile/central directory), not private key. Ensure ownership and typical perms chmod 700 ~/.ssh, chmod 600 authorized_keys; review sshd config and SELinux context as needed. Grant least privilege, test new session before revoking old access.

**307. Where are password hashes stored on modern Linux?**

Local password hashes in /etc/shadow (root/restricted readable), /etc/passwd stores account metadata and usually x placeholder. External LDAP/SSO may store credentials elsewhere. Use passwd/chage to manage authorized accounts; never expose hashes or copy to unsecured logs.

**308. Write a Python script to monitor a directory and print new filenames every minute.**

Python: from pathlib import Path; import time; root=Path('/watch'); seen={p.name for p in root.iterdir() if p.is_file()}; loop: sleep(60); current={...}; print each sorted(current-seen); seen=current. Catch OSError, handle file creation completion and persistent state if restarts matter; inotify/watchdog for event-driven.

Example:

```python
from pathlib import Path
import time

root = Path("/watch")
seen = {p.name for p in root.iterdir() if p.is_file()}
while True:
    time.sleep(60)
    try:
        current = {p.name for p in root.iterdir() if p.is_file()}
    except OSError as exc:
        print("Watch error:", exc)
        continue
    for name in sorted(current - seen):
        print(name)
    seen = current
```

**309. Write a Python function returning job IDs with FAILED status from a list of job-log dictionaries.**

def failed_ids(logs): return [job['job_id'] for job in logs if job.get('status')=='FAILED' and 'job_id' in job]. Define missing key behavior and case sensitivity; example [{'job_id':1,'status':'FAILED'},{'job_id':2,'status':'OK'}] returns [1]. Test empty list and malformed records.

Example:

```python
def failed_ids(jobs):
    return [job["job_id"] for job in jobs
            if job.get("status") == "FAILED" and "job_id" in job]
```

**310. Describe scripting tools you have used and an automation you implemented. Describe your most recent script.**

Describe real Bash/Python/PowerShell scripting with inputs, tool/API, logging/error handling and tests. Example practical: inventory EC2 by tags, generate report and notify on failure with scoped IAM; use argparse, pagination and structured logs. Explain what was automated and actual time/error savings if known.

**311. How do you list and inspect Linux processes? How do you inspect processes without ps or top?**

ps aux, ps -ef, top/htop, pgrep -af NAME, pstree; inspect /proc/PID/status, cmdline, fd and cgroup (permission required). Without ps/top iterate numeric /proc directories, read status/stat and use systemd-cgls or pidstat if available. Don't expose arguments containing secrets.

**312. How do you check system load in Linux? Explain load averages, their calculation and output format.**

uptime, cat /proc/loadavg, top show 1/5/15-minute exponentially smoothed averages of runnable and uninterruptible tasks. Compare to CPU cores (nproc), but I/O wait can increase load even low CPU. /proc/loadavg also shows running/total tasks and last PID. Use vmstat/iostat to identify bottleneck.

**313. Where are Linux kernel logs stored?**

Kernel messages in ring buffer accessible via dmesg (permission restrictions), journalctl -k and journalctl -k -b for current boot; persistent distro logging may include /var/log/kern.log or /var/log/messages. Check journald retention; not all distros use same files.

**314. How do you terminate a running Linux process? Compare kill and kill -9; how do you determine available signals?**

kill PID sends SIGTERM, allowing graceful cleanup; kill -9 PID sends SIGKILL, cannot be caught and may leave incomplete writes. Verify process identity (ps -p PID), prefer service manager systemctl stop, wait and escalate only if necessary. kill -l lists signal names/numbers; use pkill scoped carefully.

**315. What information does the Linux top command display?**

top shows uptime/load, task counts/states, CPU breakdown, memory/swap and process PID, user, priority, virtual/resident memory, CPU%, elapsed CPU time and command. Sort P CPU/M memory, press 1 per-core, H threads. Compare trends and use pidstat/iostat for precise diagnosis.

**316. Write a Python script to list running EC2 instances tagged PROD.**

Python boto3: ec2=boto3.client('ec2'); paginator=ec2.get_paginator('describe_instances'); for pages with Filters [{'Name':'instance-state-name','Values':['running']},{'Name':'tag:Environment','Values':['PROD']}], iterate Reservations/Instances and print InstanceId. Clarify actual tag key/value, region and pagination; use read-only role, no hardcoded keys.

Example:

```python
import boto3

ec2 = boto3.client("ec2")
for page in ec2.get_paginator("describe_instances").paginate(
    Filters=[
        {"Name": "instance-state-name", "Values": ["running"]},
        {"Name": "tag:Environment", "Values": ["PROD"]},
    ]
):
    for reservation in page["Reservations"]:
        for instance in reservation["Instances"]:
            print(instance["InstanceId"])
```

**317. Write Python code to separate strings starting with a or b, using the example abc, vca, abc, bca.**

Python: xs=['abc','vca','abc','bca']; a=[x for x in xs if x.startswith('a')]; b=[x for x in xs if x.startswith('b')]; gives ['abc','abc'] and ['bca']; 'vca' excluded. Use tuple startswith(('a','b')) for combined or lower() for case-insensitive if needed.

**318. Write a script to monitor a directory and automatically copy new files to a remote server using SCP.**

Watch new complete files via inotifywait close_write/moved_to or periodic polling; for each quoted path, scp -o BatchMode=yes -- "$file" user@host:/approved/path/ using scoped SSH key and verified host key. Retry boundedly and record checksum/success, avoid copying partial files twice; consider rsync for resume and use staging/atomic move remote.

**319. Write a shell script to copy /nobackup from an Ubuntu VM to another VM using SSH key authentication.**

Shell: set -euo pipefail; rsync -a -e 'ssh -o BatchMode=yes' /nobackup/ user@remote:/approved/nobackup/ (trailing slash copies contents); or scp -r -i /secure/key /nobackup user@remote:/approved/. Verify host key, remote space/permissions, checksum or rsync dry-run; avoid --delete unless authorized.

**320. How do you automate AWS service backups using shell scripting and decide where to store backup logs?**

Use AWS Backup policies for supported services, or script scoped aws ec2 create-snapshot/ rds create-db-snapshot etc. with tags, pagination, wait status, retry and retention policy. Log timestamp/account/region/resource ID/result to CloudWatch Logs or encrypted S3 in separate backup/audit account; alert failures, validate restore and never log credentials.

**321. Describe your Linux experience and installations performed.**

State actual Linux distributions and tasks (Ubuntu/RHEL, package installs, disks, users, systemd, ssh, Docker, Kubernetes tools, logs and patching). Give a specific example: install approved package using apt/dnf, configure service, verify systemctl and health. Distinguish VM/lab installations from production maintenance.

**322. Which Linux command reports the number of CPU cores?**

nproc reports processing units available to current process; lscpu reports architecture, sockets, threads/core, cores/socket and logical CPUs. Physical cores often sockets × cores/socket, but VM topology may be virtualized. cat /proc/cpuinfo for details; check cgroup CPU limits in containers.

**323. How do you determine the size of a particular file in Linux?**

stat -c '%s' file gives exact bytes (GNU), ls -lh shows human-readable apparent size, du -h shows allocated disk blocks, du -h --apparent-size gives logical size. Sparse files differ substantially. Quote path and verify permissions.

**324. Write a script accepting test.log as an argument and saving error and warning matches into separate files.**

Bash: set -euo pipefail; f=${1:?Usage: script test.log}; test -r "$f"; grep -i 'error' "$f" > errors.log || test $? -eq 1; grep -i 'warn' "$f" > warnings.log || test $? -eq 1. Quoted paths, separate outputs, exit 1 means no matches; don't overwrite source.

Example:

```bash
#!/usr/bin/env bash
set -euo pipefail
f=${1:?Usage: script test.log}
[[ -r "$f" ]]
grep -i 'error' "$f" > errors.log || [[ $? -eq 1 ]]
grep -i 'warn' "$f" > warnings.log || [[ $? -eq 1 ]]
```

**325. Describe your experience writing Groovy scripts from scratch.**

Groovy Jenkins declarative pipeline includes agent, stages/steps, environment, options and post; scripted uses node and stage blocks. Example shared-library function validates environment and calls sh with controlled input. Describe actual script authored and debugging/validation; prefer sandboxed trusted shared libraries, no secrets in console.

**326. Which source code management tools have you used?**

Git with GitHub/GitLab/Bitbucket/Azure Repos is typical distributed SCM; SVN centralized. Explain real tools used, branching, PRs, hooks, permissions and CI integration. Git is VCS; GitHub/GitLab host and collaborate. Don't claim access to tools only studied.

**327. How do you enforce CPU and memory limits on a Linux machine?**

Use cgroups v2 (systemd service CPUQuota=50%, MemoryMax=512M) or container resource limits; inspect systemctl show and cgroup metrics. ulimit sets per-process limits but not equivalent to aggregate physical RAM/CPU quotas. Apply to scoped service, test load and OOM/throttling before prod.

**328. How do you disable SSH root login on a server? Specify the configuration file and path.**

Edit sshd_config or /etc/ssh/sshd_config.d/*.conf to PermitRootLogin no, understand Include/Match precedence. Ensure another authorized sudo user works, sudo sshd -t and sshd -T | grep permitrootlogin, reload ssh/sshd (distro-specific) then test separate session before closing existing. No passwordless root access.

**329. Describe Python scripting use cases and tasks you implemented.**

Use Python for AWS inventory (boto3), API checks (requests), log parsing (json/re), report generation, backups automation and CI utilities. Implement argparse/config, structured logs, retries/timeouts, pagination and tests, use temporary identity. Explain actual script and validated impact, not generic claimed experience.

**330. Write a script to delete files older than ten days. Variant: find and delete files older than 30 days.**

GNU find /approved/path -type f -mmin +14400 -print for >10 days (minutes rounded); for >30 days use -mmin +43200. Preview and confirm before changing -print to -delete; add -xdev and file type/pattern to limit scope. mtime measures modification, not creation. Back up retention-critical files.

Example:

```bash
#!/usr/bin/env bash
set -euo pipefail
dir=${1:?Provide approved directory}
days=${2:-10}
[[ "$days" =~ ^[0-9]+$ ]] || exit 1
# Preview before considering deletion.
find "$dir" -xdev -type f -mmin "+$((days * 1440))" -print
# Only after validating retention and authorizing the exact scope:
# find "$dir" -xdev -type f -mmin "+$((days * 1440))" -delete
```

**331. Which Spring Boot starters have you used?**

Spring Boot starters bundle dependencies: web (MVC), actuator (health/metrics), data-jpa, security, test, validation, jdbc, data-redis etc. Explain actual starters used in pom.xml and configuration (actuator health/Prometheus); avoid claiming developer experience solely from deploying Java apps.

**332. Which serialization and deserialization frameworks have you used, and where do you register Avro schemas?**

Jackson/Gson for JSON, Java serialization legacy (security concerns), Avro/Protobuf for compact schema-based events. Register Avro schemas in approved schema registry (e.g. Confluent Schema Registry or AWS Glue Schema Registry) with subject/version and compatibility policy. Serialize producers and deserialize consumers with compatible schema, validate evolution; state actual tools.

**333. Which Java concurrency APIs have you used, and how do you combine responses from three APIs?**

ExecutorService/Future and CompletableFuture support concurrent calls. CompletableFuture.supplyAsync(() -> callA(), executor), similarly B/C, then allOf(a,b,c).orTimeout(...).thenApply(v -> combine(a.join(),b.join(),c.join())). Use bounded executor, individual timeout, exception handling and cancellation; don't use unbounded parallelism against downstream.

**334. How can two candles be used to measure 45 minutes without cutting or measuring them? Source omits burn-duration assumptions.**

Classic puzzle assumes two ropes/candles each burns exactly 60 minutes but nonuniformly, and both ends can be ignited. Ignite A both ends and B one end; A finishes at 30 min, then ignite B other end, remaining burn time 15 min: total 45. Without assumptions (including safe burn from both ends) impossible to guarantee.

**335. Write a script to monitor a service, restart it on failure and log the actions.**

Prefer systemd Restart=on-failure with RestartSec and StartLimitBurst; for script check systemctl is-active --quiet app, log timestamp and retry restart only if authorized with bounded cooldown, then health probe and alert if still failing. Use flock to prevent overlapping runs, avoid endless restart loops or masking root cause.

**336. Write Python code to find a missing file (source does not specify the expected filename set).**

Define expected filenames e.g. expected={'a.txt','b.txt'}; from pathlib import Path; actual={p.name for p in Path('/path').iterdir() if p.is_file()}; missing=expected-actual; print(sorted(missing)). If checking one path, Path(path).is_file(); clarify expected set and case sensitivity.

**337. How do you restart an HTTP service on a Linux VM?**

Identify service name Apache apache2/httpd or nginx; validate config sudo nginx -t or apachectl configtest, sudo systemctl restart nginx (reload if supported for lower disruption), systemctl status and journalctl -u nginx -n 50, curl health endpoint. Drain traffic/approval if production; don't blindly restart.

**338. Describe whether your work is client-based or focused on deployment.**

Answer truthfully: client-based assignment vs platform/deployment role, delivery model, specific responsibilities and client interaction, scope and environment. Deployment work can occur within client projects; distinguish production access and team ownership. Avoid confidential client data or misrepresenting experience.

**339. Write a script to count processes running under the Linux user ubuntu.**

ps -u ubuntu -o pid= | wc -l counts processes by effective UID selection; pgrep -u ubuntu -c '.*' alternative (exit 1 if none). Use ps -U ubuntu for real UID if that is intended; process count changes momentarily. Check user exists with id ubuntu.

**340. Write Python code to reverse a string and slice it from index 0 to 4. Variants: reverse using a for loop; reverse without loops, slicing or built-in functions.**

Python reverse=s[::-1]; result=reverse[0:5] for indices 0 through 4 inclusive (or [0:4] excludes 4). Loop: out=''; for c in s: out=c+out. Without loops/slicing/built-ins, recursion on index using s[i] and explicit terminating index supplied by caller; clarify length assumption. Recursion can hit stack limit.

Example:

```python
def reverse_loop(s):
    result = ""
    for ch in s:
        result = ch + result
    return result

def reverse_recursive(s, index):
    if index < 0:
        return ""
    return s[index] + reverse_recursive(s, index - 1)

s = "abcdef"
print(s[::-1][:5])
print(reverse_loop(s))
print(reverse_recursive(s, len(s) - 1))
```

**341. Create a custom Python module that prints Hello, World.**

Create greetings.py with def hello(): print("Hello, World"). In main.py use import greetings; greetings.hello(). Add if __name__ == "__main__": hello() only if direct execution desired. Put files in same project or package and test python main.py; avoid module names shadowing stdlib.

**342. Reverse the words from a given list using Python.**

If reverse list order: words[::-1] or list(reversed(words)); if reverse characters of each word: [w[::-1] for w in words]. For sentence reverse word sequence: ' '.join(sentence.split()[::-1]). Clarify intended meaning; split collapses whitespace.

**343. Remove the first duplicate element from a Python list.**

Track seen=set(); loop enumerate(xs), if x in seen: del xs[i]; break; else seen.add(x). Removes first later occurrence of a duplicate, preserving first value. O(n) expected for hashable elements. If meant remove first earlier occurrence instead, locate index of prior match and delete it.

**344. How do you mount and unmount a filesystem in Linux?**

lsblk -f identifies device and existing filesystem; mkdir -p /mnt/data; sudo mount /dev/sdb1 /mnt/data; findmnt/df. Before unmount stop users, lsof +f -- /mnt/data or fuser -vm, sudo umount /mnt/data. Persistent fstab using UUID; test carefully, don't force unmount active DB or format unknown disk.

**345. How do you create a Linux user without SSH access?**

sudo useradd --no-create-home --shell /usr/sbin/nologin svcuser (or system user with -r as appropriate), lock password sudo passwd -l svcuser, deny via sshd DenyUsers/group policy if necessary. Validate sshd -t/reload and service function. No interactive shell keys; restrict sudo and intended service permissions.

**346. Write a shell script to record names of newly created files in a directory into another file.**

Use inotifywait -m -e create,moved_to --format '%f' /watch piped into while IFS= read -r name; do printf '%s %s\n' "$(date -Is)" "$name" >> /path/newfiles.log; done. Keep log outside watch, handle unusual filenames safely (NUL-capable approach), rotation and startup scan/persistence.

**347. Write a script to compress logs older than 30 days and delete logs older than 90 days; schedule daily with cron.**

Daily script preview find /logs -type f -name '*.log' -mtime +30 -print; gzip only closed/rotated logs with approved retention. Delete archived logs >90 days after policy check (mtime may change on compression; preserve or choose original timestamp). Use logrotate for active logs, cron 0 2 * * * /path/script and flock/logging.

**348. Which Linux commands show CPU details, network details and traffic flows?**

CPU lscpu/top/mpstat; interfaces ip addr/ip link, routes ip route; sockets ss -tulpen, ip neigh; traffic iftop/nload, sar -n DEV, tcpdump restricted filter with authorization, mtr traceroute. Compare interface drops/errors, DNS and latency; avoid collecting sensitive payloads.

**349. Write a Bash script for log analysis, including total line count and count of ERR matches.**

Bash: f=${1:?file}; test -r "$f" || exit 2; total=$(wc -l < "$f"); errors=$(grep -cF 'ERR' "$f" || test $? -eq 1); printf 'Total lines: %s\nERR matches (lines): %s\n' "$total" "$errors". For occurrences not lines use grep -oF ERR | wc -l; define case.

Example:

```bash
#!/usr/bin/env bash
set -euo pipefail
f=${1:?Usage: script logfile}
[[ -r "$f" ]]
total=$(wc -l < "$f")
errors=$(grep -cF 'ERR' "$f" || [[ $? -eq 1 ]])
printf 'Total lines: %s\nERR matching lines: %s\n' "$total" "$errors"
```

**350. Which Linux commands do you commonly use?**

Daily commands ls/cd/pwd/find/grep/awk/sed, cat/less/tail, df/du/lsblk, ps/top/free/vmstat/iostat, ip/ss/curl/dig, chmod/chown, systemctl/journalctl, ssh/scp/rsync, tar/gzip, apt/dnf. Explain a troubleshooting sequence with specific examples, avoid destructive rm/chmod broad use.

**351. Why might a filesystem with 50% space usage refuse writes when df -ih shows full inode usage?**

Filesystem may run out of inodes (metadata entries per file) even with free data blocks, typically many tiny files/cache. df -ih, find directories with large file count, identify owner, clean approved old files or recreate/extend filesystem according to type. Backup before cleanup; separate small-file workload and monitor inode usage.

**352. Write a script to rename all .txt files by appending the current date.**

Bash: stamp=$(date +%F); shopt -s nullglob; for f in *.txt; do dest="${f%.txt}_${stamp}.txt"; if [[ ! -e "$dest" && "$f" != *_"$stamp".txt ]]; then mv -- "$f" "$dest"; fi; done. Preview before move, quote names, skip collision and already renamed files.

Example:

```bash
#!/usr/bin/env bash
set -euo pipefail
shopt -s nullglob
stamp=$(date +%F)
for f in *.txt; do
  [[ "$f" == *_"$stamp".txt ]] && continue
  dest="${f%.txt}_${stamp}.txt"
  [[ -e "$dest" ]] && continue
  printf 'Rename %s -> %s\n' "$f" "$dest"
  mv -- "$f" "$dest"
done
```

**353. How do you identify IAM users with access keys unused for over 90 days?**

List IAM users and access keys via IAM credential report or aws iam list-access-keys --user-name USER; aws iam get-access-key-last-used --access-key-id ID. Compare LastUsedDate to now-90 days, account for never-used/create date and reporting latency. Report owner and rotate/deactivate after approval; don't delete automatically.

**354. How do you recover SSH access when locked out without root access?**

Use authorized recovery path: SSM Session Manager, cloud console serial access if enabled, authorized admin resetting key, or offline root volume mount from rescue instance with backup and permissions. If no privilege/recovery access contact system owner, don't bypass auth. Repair authorized_keys/sshd config and test; preserve evidence and audit.

**355. How do you extend /opt by 50 GB using LVM without downtime?**

Inspect lsblk, df -T /opt, pvs/vgs/lvs; ensure VG has 50 GiB free (extend EBS/partition/PV if needed with approved procedure). Back up; sudo lvextend -r -L +50G /dev/VG/LV expands LV+supported filesystem. Alternatively xfs_growfs /opt or resize2fs LV by type. Verify df and application; don't shrink/format.

**356. Write a shell script to sum integers from 1 through 100.**

Bash: sum=0; for ((i=1;i<=100;i++)); do ((sum+=i)); done; echo "$sum" prints 5050. Formula 100*101/2 gives same. For set -e use sum=$((sum+i)) to avoid arithmetic status issues with zero.

Example:

```bash
sum=0
for ((i=1; i<=100; i++)); do
  sum=$((sum+i))
done
echo "$sum"
```

**357. Write a shell script accepting integer N and printing a triangular pattern of consecutive numbers, reversing each row and increasing row length by one.**

Bash read N; [[ $N =~ ^[1-9][0-9]*$ ]] || exit 1; start=1; for ((r=1;r<=N;r++)); do end=$((start+r-1)); for ((i=end;i>=start;i--)); do printf '%d ' "$i"; done; printf '\n'; start=$((end+1)); done. N=3 yields 1 / 3 2 / 6 5 4. Bound N if needed.

Example:

```bash
read -r N
[[ "$N" =~ ^[1-9][0-9]*$ ]] || exit 1
start=1
for ((r=1; r<=N; r++)); do
  end=$((start+r-1))
  for ((i=end; i>=start; i--)); do
    printf '%d ' "$i"
  done
  printf '\n'
  start=$((end+1))
done
```

**358. Which SonarQube edition have you used and which application languages did you scan?**

Explain actual SonarQube edition/version and languages scanned, e.g. Java via Maven scanner, JS/TS via CLI; Community versus commercial editions may differ in branch/PR and security capabilities. Verify installed version/edition and report quality gates/coverage honestly rather than assuming enterprise experience.

**359. Write a shell script to back up logs from the last seven days and remove older logs.**

Archive approved rotated logs modified within last 7 days using find -type f -mtime -7 -print0 piped to tar --null -T - -czf /backup/logs-DATE.tar.gz (use correct working directory). Verify archive checksum/list/restore and retention; preview older logs with find -mtime +7, delete only after owner-approved backup policy. Do not delete active logs.

**360. Find the length of the longest substring without repeated characters in Python (abcabcbb -> 3, bbbbb -> 1, pwwkew -> 3).**

Sliding window: left=0; last={}; best=0; for right,c in enumerate(s): if c in last and last[c]>=left: left=last[c]+1; last[c]=right; best=max(best,right-left+1). Return best. O(n) time/O(k) map space; examples abcabcbb=3, bbbbb=1, pwwkew=3; empty=0.

Example:

```python
def longest_unique(s):
    left = best = 0
    last = {}
    for right, ch in enumerate(s):
        if ch in last and last[ch] >= left:
            left = last[ch] + 1
        last[ch] = right
        best = max(best, right - left + 1)
    return best
```

**361. Find and replace a name in a file using Bash or Python.**

For literal replace safely Python pathlib: read_text, new=text.replace(old,new), preview diff and write to temp then atomic replace with backup/permissions. Bash GNU sed 's/old/new/g' file previews regex replacement; sed -i.bak only after reviewing/escaping pattern and replacement. Define case, whole words and encoding.

**362. Explain Linux commands finger, comm, netstat, jq, yq, at, atq, shuf, lsblk, less, last, nc, mtr, iftop, lsof, blkid, mkfs and nice.**

finger user info; comm compares sorted files; netstat legacy sockets (ss preferred); jq JSON, yq YAML; at schedules once, atq lists; shuf randomizes lines; lsblk block devices; less pager; last login history; nc TCP/UDP connectivity; mtr route/loss; iftop bandwidth; lsof open files; blkid UUID/type; mkfs creates filesystem (destructive); nice adjusts priority. Check man pages/permission.

**363. How do you check available space on a Linux mount point?**

df -h /mount reports filesystem capacity/used/available, df -ih inode capacity; findmnt /mount verifies actual mount (not parent). du -xhd1 /mount shows directory usage; reserved blocks/deleted-open files explain difference. Don't clean until identify owner and filesystem.

**364. How do you assign and print a variable in Bash?**

Bash variable: name="Shubhendu" (no spaces around =); printf '%s\n' "$name" or echo "$name". export name for child processes and readonly name to prevent reassignment. Single quotes literal vs double expansion; default ${name:-fallback}; quote expansion to avoid splitting.

**365. How do you monitor Linux system performance?**

Use uptime/load, top/mpstat for CPU, free/vmstat for memory/swap, iostat -xz for disk, df/inodes, ss/sar for network, pidstat for per-process resource. Observe baseline/trends, correlate systemd/journal logs and app latency. Monitor through node exporter/cloud agent with sustained threshold alerts.

**366. How do you diagnose a Python program failing due to memory issues?**

Identify RSS growth, OOMKilled/exit code, cgroup limits and host memory with ps, free, journalctl/dmesg. Profile tracemalloc for Python allocations, memory_profiler/approved profiler, check data batches/caches/leaks and native libraries. Reproduce safely, fix retention/stream data, validate; raising limit alone may hide leak.

**367. Write a script to check external API reachability before sending a request.**

Use actual endpoint and bounded timeout: curl --fail --silent --show-error --connect-timeout 3 --max-time 8 https://api.example/health before sending required request; distinguish DNS/TLS/network/status with logs. Prefer single real request with retry when health probe unreliable; protect API key and use idempotency for writes. Avoid ICMP as proof of API availability.

**368. Is Linux an operating system or a kernel? Explain the distinction.**

Linux strictly is the kernel managing CPU, memory, drivers and syscalls; a Linux distribution combines kernel, GNU/userland tools, package manager and services into usable OS (Ubuntu/RHEL etc.). Commonly “Linux OS” refers to distribution. Check uname -r and cat /etc/os-release.

**369. What types of variables exist in Linux shell environments?**

Shell variables local to shell, exported environment variables inherited by child processes, positional parameters $1/$@, special variables $?/$$/PID context, arrays/associative arrays in Bash, readonly and local within functions. Use env/printenv or declare -p but avoid printing secrets.

**370. What types of alerts are available in Dynatrace?**

Dynatrace detects problems via causal analysis/anomaly detection; alert types include availability, error rate, slowdown, resource saturation, custom metric/log events and synthetic failures. Configure problem notifications/workflows and alerting profile/filter/severity. Exact taxonomy varies by product version; align with SLO and avoid duplicate alerts.

**371. How do you install and use Dynatrace OneAgent?**

Obtain authorized Dynatrace tenant and deployment token; use tenant-provided OneAgent installer for supported OS or operator for Kubernetes. Verify checksum/signature and network endpoints/proxy; install with approved privileges and scope, restart services only if required. Confirm host/process/service entities and metrics; protect token and review footprint/privacy.

**372. Describe a project where Docker, Grafana, Prometheus and CI/CD were critical.**

Example lab: Docker packages app; CI tests/scans/pushes image, deploys Kubernetes; Prometheus scrapes app/node metrics, Grafana visualizes latency/error/CPU and alerts. Show Dockerfile, pipeline, deployment and incident check; identify real work vs illustrative example. Quantify only measured results.

**373. Which monitoring agents have you deployed and for which customers?**

Agents may include CloudWatch Agent, node exporter, Fluent Bit/Filebeat, OpenTelemetry Collector, Dynatrace OneAgent or Azure Monitor Agent. Explain actual hosts/clusters, metrics/logs, configuration, identity, network, overhead and verification. Use anonymized customer industry and actual scope, avoid confidential names and invented deployment claims.

**374. Describe your alerting, logging and incident resolution experience.**

Describe genuine alert→triage→mitigation→validation flow: SLO alarm, metrics/logs/traces, severity, rollback/scale only confirmed bottleneck, communication and RCA. Explain tools and alert tuning, dashboards and evidence. Include actual MTTR or outcomes only if measured; label practice scenario otherwise.

**375. Which observability tools and dashboards have you used or created? Include configured Grafana alerts and monitored metrics.**

Examples Grafana/Prometheus/CloudWatch/ELK/Dynatrace dashboards for request rate/error/latency, CPU/memory/pods, disk, DB and queue. Grafana alert rule queries metric and sustained threshold, contact point/routing, test firing/recovery. Explain exact dashboards and alerts you built versus used; use meaningful thresholds from baseline.

**376. How do you configure dashboards and alerts using the four golden signals?**

Latency p95/p99 histogram, traffic requests/sec, errors failed/total and saturation CPU/memory/queue/connection limits. Grafana panels from Prometheus recording rules, by service/region/version; multi-window burn-rate alerts for error SLO, capacity trends for saturation. Route to owners, include runbook and test notifications.

**377. How do you implement blameless postmortems and reduce recurring critical incidents?**

Blameless postmortem documents customer impact, timeline, contributing factors, detection/response, what worked and gaps. Assign prioritized prevention/detection/recovery actions with owners and deadlines, track verification and trends (recurrence/MTTR). Focus system/process not individual blame; share learnings appropriately.

**378. What automation have you implemented to reduce MTTR?**

Examples alert enrichment with runbook links, automated log/context collection, safe rollback via GitOps, scaling and known remediation with guardrails. Measure time from detection to verified restore before/after across comparable incidents. Use cooldown, least privilege and human approval for high-risk changes; describe actual automation.

**379. What observability capabilities are needed for an application, including monitoring, alerting, logging and remediation?**

Instrument metrics (golden signals), structured logs, distributed traces and synthetics; central collection with correlation IDs and retention/privacy. Define SLO alerts, routing/on-call/runbooks and dashboards, deploy-aware analysis, approved auto-remediation and audit. Verify customer service restoration, not just agent health.

**380. What proactive monitoring solutions have you implemented?**

Describe real solutions: synthetic journeys, capacity forecasts, error-budget alerts, certificate expiry, backup age/restore tests and deployment canary monitoring; automate routing and runbooks, test alerts and tune noise. Explain signal, threshold, action and verified result. Practice examples not production claims.

**381. Which metrics do you monitor using Prometheus?**

Prometheus scrapes app request counters, latency histograms, error ratios, queue depth and runtime metrics; node exporter CPU/memory/disk/network, kube-state-metrics object status, kubelet/cAdvisor container usage/throttling. Use rate() for counters, histogram_quantile for histograms, gauges directly, and scope by service/namespace. Monitor Prometheus own health/scrape failures.

**382. How do you integrate Grafana with Prometheus?**

Install Grafana and Prometheus, add Prometheus data source URL reachable from Grafana (e.g. http://prometheus-server.monitoring.svc:9090), authenticate/TLS if configured and Save & test. Build PromQL panels and variables, import trusted dashboards matching metric labels. Set contact points/alert rules and test; secure both endpoints.

**383. How do you prioritize hundreds of production alerts using customer-defined thresholds?**

Deduplicate by incident/service and correlate root-cause alerts, honor customer SLO/severity and business impact, group/suppress dependent alerts via Alertmanager inhibition. Prioritize active customer failures, data/security risks and high burn; assign owners/escalate per SLA. Tune noisy thresholds with customer agreement, maintain runbook and postmortem.

**384. How are logs segregated in an ELK stack?**

Use ECS-compatible structured metadata (environment, service, tenant, host, timestamp). Logstash/Beats/Agent routes to distinct data streams/indices or namespaces with ILM and RBAC; Kibana spaces/data views are UI organization, not sole security boundary. Mask PII, enforce tenant-specific index access and retention; avoid one index per tiny source.

**385. How does Prometheus collect metrics and how do you configure it to monitor Kubernetes clusters?**

Prometheus pull scrapes HTTP /metrics on configured interval using static configs or service discovery, stores time series and evaluates rules. Kubernetes install kube-prometheus-stack, configure RBAC, ServiceMonitor/PodMonitor or scrape config, node exporter, kube-state-metrics, kubelet/cAdvisor. Check Targets up and labels, persistent storage/retention and restricted scrape access.

**386. What data sources do Grafana and Kibana use?**

Grafana supports multiple data sources such as Prometheus, Loki, Elasticsearch, CloudWatch and SQL; Kibana primarily queries Elasticsearch indices/data streams. Grafana combines metrics/logs/traces; Kibana explores Elastic logs/analytics. Configure authenticated endpoint, data view/time field and RBAC.

**387. How do you configure and receive monitoring alerts? Explain custom alert creation.**

Define signal and threshold/window, e.g. Prometheus rule expr rate(errors[5m]) / rate(requests[5m]) > .02 for 5m with labels severity/service and annotations runbook. Alertmanager groups/routes to email/Slack/PagerDuty; Grafana unified alert uses rule evaluation/contact point/notification policies. Test synthetic firing and resolution; tune missing data/noise.

**388. How do you respond to disk and CPU alerts?**

Disk: df -h/-i, du, lsof +L1, log growth, identify filesystem; rotate/archive or expand safely. CPU: top/pidstat/load/vmstat, compare requests/throttling/traffic and process profile. Mitigate service impact (scale/rollback) before RCA; confirm metrics and SLI normal, add capacity and alerts. Don't kill arbitrary process/delete data.

**389. How do you set up Prometheus dashboards and configure Grafana alerts? Explain Prometheus and Grafana installation and CPU metric monitoring in Grafana.**

Install kube-prometheus-stack via Helm or standalone Prometheus/Node Exporter/Grafana with approved versions; verify Targets. Grafana Prometheus data source, CPU panel 100*(1-avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m]))), threshold >80 sustained, contact point/action and test. Secure, persist and configure retention.

**390. Which agents and components are typically installed with Prometheus and what does each do?**

Prometheus server scrapes/stores/query/rules; exporters translate app/system metrics into exposition format (node exporter OS, kube-state-metrics K8s object state, kubelet/cAdvisor container usage). Alertmanager routes/group/inhibits alerts; Grafana dashboards. Pushgateway for appropriate short-lived batch metrics (not generic replacement for scraping). Prometheus Operator manages config.

**391. Write a Python script to check disk usage and send an alert above a threshold. Variant: at 80% usage, log details and email an alert.**

Python shutil.disk_usage(path); pct=100*usage.used/usage.total; if pct>=80: logging.warning with safe path/pct/free bytes and email via approved SMTP TLS relay (credentials from vault) or monitoring webhook; catch errors and rate-limit repeated alerts. Schedule or use exporter; avoid logging credentials. Test threshold with mock usage and notification.

Example:

```python
import shutil
import logging

def check_disk(path, notify, threshold=80):
    usage = shutil.disk_usage(path)
    pct = 100 * usage.used / usage.total
    if pct >= threshold:
        message = f"{path}: {pct:.1f}% used, {usage.free} bytes free"
        logging.warning(message)
        notify(message)  # Approved, rate-limited email/alert transport.
    return pct
```

**392. Why do you use Prometheus and where have you deployed it?**

Prometheus offers pull discovery, dimensional time series, PromQL and alert rules; works well with Kubernetes and exporters. Explain actual deployment (EKS via Helm, VM or lab), scrape targets/storage and alert/Grafana integration. Know limits of local retention and HA; remote write when needed. Don't claim production if only lab.

**393. How do you configure a Grafana dashboard?**

Add authenticated data source, new dashboard/panel, choose query and units/time range/legend, variables for namespace/service and thresholds. Example rate(http_requests_total[5m]); test labels and compare raw metric. Save in folder with RBAC, version dashboard JSON/provisioning, add actionable alerts and runbook links.

**394. How do you create extensions or plugins in Grafana?**

Grafana plugins include panel/data-source/app types; use official create-plugin scaffold (Node/TypeScript, optional Go backend), develop/test against local Grafana, implement query/UI and permission/security validation. Build/sign and distribute approved plugin, install in controlled env, restart/provision as required. Verify version compatibility and never allow arbitrary unsigned plugins in prod.

**395. Parse timestamped logs and alert when an identical error occurs more than three times; source timeout example is inconsistent with threshold.**

Parse each timestamp/level/message (structured JSON preferred); normalize stable error key (e.g. timeout code, not full request ID). Maintain deque of timestamps per key, remove older than window, alert when len>3 (fourth event), rate-limit once per incident. If source says 3 threshold clarify >3 vs >=3, account for out-of-order timestamps.

**396. Write a PromQL expression to alert when any node CPU usage exceeds 80%.**

PromQL: 100 * (1 - avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m]))) > 80. Alert rule for: 5m if sustained desired, label instance/cluster. Node exporter CPU counter; container CPU percent needs different denominator. Check scrape availability and baseline; idle excludes nonidle I/O wait semantics.

**397. Configure an alert when CPU usage exceeds 90% for five minutes and running pod count is below five; specify metric scope.**

Scope both metrics by cluster or namespace explicitly. Example cluster-level: (100*(1-avg by(cluster)(rate(node_cpu_seconds_total{mode="idle"}[5m])))>90) and on(cluster) (sum by(cluster)(kube_pod_status_phase{phase="Running"})<5); for: 5m. Requires cluster labels, handles absent series separately; running phase not identical to Ready.

**398. Write a YAML snippet showing how Kibana connects to Elasticsearch.**

kibana.yml example: server.host: "0.0.0.0"; elasticsearch.hosts: ["https://elasticsearch.internal:9200"]; elasticsearch.ssl.certificateAuthorities: ["/etc/kibana/ca.crt"]; elasticsearch.serviceAccountToken: "${KIBANA_TOKEN}" (secure keystore/env injection). Use TLS verification and restricted Kibana service identity; don't use elastic superuser or expose UI publicly.

Example:

```yaml
server.host: "0.0.0.0"
elasticsearch.hosts:
  - "https://elasticsearch.internal:9200"
elasticsearch.ssl.certificateAuthorities:
  - "/etc/kibana/ca.crt"
elasticsearch.serviceAccountToken: "${KIBANA_TOKEN}"
```

**399. How do you investigate user complaints when monitoring metrics show healthy systems?**

Confirm exact user journey, location/device/time and request ID; external synthetic/curl trace DNS/TLS/CDN/WAF/LB to app, compare p99/cohort vs average dashboards, dependencies and browser logs. Check telemetry gaps, sampling and SLIs. Reproduce safely, fix verified layer and validate with affected users; improve customer-centric instrumentation.

**400. How can AI assist with cloud infrastructure monitoring?**

AI can cluster noisy alerts, summarize logs/traces, detect anomalous patterns, forecast capacity and suggest runbooks/RCA hypotheses. Validate against raw telemetry, monitor false positives/drift and protect secrets/PII. Human approval for impactful remediation unless bounded preapproved controls; don't treat generated RCA as verified.

**401. How do you check firewall protection?**

Inspect perimeter/cloud SG/NACL/WAF/host firewall rules, effective route and logs (iptables -S/nft list ruleset/ufw status where appropriate). Check approved source/dest/port and least privilege; test from authorized location with curl/nc and verify rejected/allowed paths. Don't scan third-party networks or disable firewall to test; use flow logs/audit.

**402. What happens behind the scenes when you enter google.com in a browser? Draw the network request flow for www.clarify.com.**

Browser parses URL, checks caches/HSTS, resolves DNS via resolver/root/TLD/authoritative (if uncached), connects TCP+TLS or QUIC, validates cert, sends HTTP request to CDN/LB/server, backend retrieves data, returns response, browser renders and fetches assets. Flow for www.clarify.com: client→resolver→authoritative DNS→resolved edge/server→backend→response; actual infrastructure unknown.

**403. How do you extract HTTP 200 status entries from a log file?**

For common access-log format status is often field 9: awk '$9==200' access.log; verify actual format before using. Structured JSON: jq 'select(.status==200)' log.json; if status string compare "200". Avoid grep 200 matching bytes/status elsewhere. For gzipped logs zcat then parse.

**404. How do you create TLS certificates covering multiple subdomains?**

Request SAN certificate including app.example.com/api.example.com or wildcard *.example.com (one label only, not apex or nested). DNS/email/HTTP validation per CA; DNS-01 required for Let's Encrypt wildcard. Install correct full chain and private key securely, verify with openssl s_client -servername HOST; expiry monitoring and renewal.

**405. How do you obtain and renew TLS certificates using Certbot, Let's Encrypt or AWS certificate services?**

Certbot with Let's Encrypt HTTP-01 or DNS-01 (wildcards) validates domain, installs cert/chain and private key; certbot renew --dry-run tests automation, reload service after renewal. AWS ACM request cert in relevant region (CloudFront us-east-1), DNS validate and attach to supported service; managed renewal requires validation/use conditions. Monitor expiry and never expose private key.

**406. How does global server load balancing (GSLB) work?**

GSLB chooses healthy regional endpoint by DNS or global proxy based on latency, geography, weights and health. DNS TTL/client caches delay failover; proxy can shift traffic more rapidly. Design independent capacity, data replication/session and failback, DNS health checks reflecting service. Test regional outage against RTO/RPO.

**407. How do you associate a domain name with an application service and create DNS records? Describe DNS usage in your project.**

Register/manage domain, create hosted zone and set authoritative NS at registrar; add A/AAAA/alias to LB/CDN or CNAME for subdomain, appropriate TLS cert and host routing. Verify dig +trace, dig NAME, curl HTTPS. Use private DNS for internal services. Describe actual DNS records and not hypothetical project specifics.

**408. Where do you store Application Gateway TLS certificates?**

Application Gateway TLS listener cert can be uploaded as PFX or referenced from Azure Key Vault secret/certificate using supported v2 managed identity integration. Store keys in Key Vault, grant minimal access and private connectivity if needed; backend TLS trust/config separate. Monitor expiry and rotate/test chain; never store PFX password in repo.

**409. How do you integrate a global load balancer with Kubernetes?**

Expose each Kubernetes region via LB/Ingress/Gateway with health checks and TLS, then register endpoints with global DNS or global proxy (Route 53, Global Accelerator/Front Door depending provider). Regional LB routes to ready pods; global health routes around failures. Maintain capacity/data consistency, automate DNS/IaC and test failover.

**410. How do you calculate CIDR membership? Test 10.11.7.44 in 10.11.0.0/16 and 10.11.44.76 in 10.1.0.0/16; explain /32.**

IPv4 CIDR prefix fixes first n bits. 10.11.0.0/16 range 10.11.0.0–10.11.255.255, so 10.11.7.44 belongs. 10.1.0.0/16 covers 10.1.x.x, not 10.11.44.76. /32 denotes one IPv4 IP (host route); Python ipaddress.ip_address(x) in ip_network(cidr) verifies.

**411. Describe the request flow from a website URL through DNS and load balancing to an ECS Fargate task.**

Browser DNS resolves Route 53 alias to ALB (optionally CloudFront/WAF), TLS listener terminates HTTPS, ALB rule selects target group IP targets registered by ECS service, routes over VPC to Fargate task ENI/container port. SG permits ALB→task, task accesses private dependencies; response returns through ALB. Check target health and task events.

**412. How do you configure AWS DNS subdomains for a domain registered with a third-party registrar?**

Create Route 53 public hosted zone for parent or delegated subdomain. If full domain transfer DNS only, update registrar NS to zone NS; for subdomain delegation add NS records in existing authoritative parent. Create alias/CNAME/A for application, DNS validation cert and TLS. Verify propagation/dig; keep existing MX/TXT records.

**413. Write a playbook to install Nginx, start the service and enable it at boot; explain how to manage secrets.**

Playbook: hosts: web; become: true; tasks: ansible.builtin.package name=nginx state=present, ansible.builtin.service name=nginx state=started enabled=true. Use OS-appropriate package repo/config template handler; validate nginx -t and curl. Manage credentials in Ansible Vault/external secret store, no_log for sensitive tasks; no plaintext in Git.

Example:

```yaml
- hosts: web
  become: true
  tasks:
    - ansible.builtin.package:
        name: nginx
        state: present

    - ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - ansible.builtin.uri:
        url: http://127.0.0.1/
        status_code: 200
```

**414. Should Spring Boot Actuator endpoints be accessible without authentication?**

Only minimal health info may be public if operationally required; protect sensitive endpoints (env, configprops, heapdump, loggers, mappings, metrics depending data) behind auth/RBAC and internal network. Configure management.endpoints.web.exposure.include=health,prometheus as needed, secure Prometheus scrape. Avoid exposing details and test external access.

**415. How do you configure passwordless authentication between two servers?**

Generate SSH key on client (ssh-keygen -t ed25519, passphrase/agent recommended); install public key using ssh-copy-id or approved authorized_keys management; verify remote host key and permissions, test ssh -o BatchMode=yes user@host. Use scoped account, certificates/short-lived identities if possible; never copy private key or disable host checks.

**416. How do you assess security of third-party GitHub Marketplace actions?**

Check verified publisher, source/repo history, recent security advisories, dependencies and permissions; pin reviewed full commit SHA, inspect code and release provenance, use allowlist, minimal GITHUB_TOKEN permissions and isolate untrusted PRs. Avoid secrets in third-party actions unless necessary; keep updates reviewed and monitor advisories.

**417. Describe organizational password security best practices.**

Use unique long passphrases/password manager, MFA/passkeys, SSO and conditional access, password breach checks, rate limits and secure hashing (Argon2id/bcrypt as appropriate). Avoid shared credentials; prefer short-lived workload identities, rotate compromised secrets immediately, revoke departures and audit access. Follow organizational policy and minimize unnecessary periodic user resets.

**418. How do you safely identify and remove overly permissive inline IAM user policies containing wildcards?**

List users and inline policies (aws iam list-user-policies/get-user-policy), decode policy document and review wildcard Action/Resource with Access Analyzer and CloudTrail usage; wildcards not always unsafe (some actions require *). Propose least privilege replacement, simulate/test with owner, backup policy and remove only after approval. Verify no breakage and audit.

### Advanced

**1. Explain Ansible, its architecture and playbooks.**

Ansible is declarative automation using control node, managed nodes, inventory, modules, plugins and YAML playbooks; commonly SSH/WinRM with agentless execution. Plays target host groups, tasks invoke idempotent modules, handlers react to changes, roles package reusable config. Use ansible-inventory --graph, ansible all -m ping and ansible-playbook -i inventory site.yml --check; protect credentials and scope hosts.

**2. How do you troubleshoot an Ansible playbook that runs for two to three hours?**

Profile task durations via callbacks/logs, identify slow hosts, SSH/transfer bottlenecks, facts, repeated package loops, serial settings, API rate limits and hung commands. Optimize forks/pipelining cautiously, reduce fact gathering, batch package installs, async/poll for safe long operations. Run --limit failinghost -vvv and compare; never increase concurrency beyond DB/network limits.

**3. Why might an Ansible yum or apt task report command not found, and how do you troubleshoot it?**

Check target OS/distribution and Python interpreter; apt only Debian-family, yum/dnf RHEL-family, minimal image may lack tool. Use ansible.builtin.package or OS-conditional module, ensure required bindings/repo and become permissions, check PATH/SSH interpreter. ansible -m setup and -vvv reveal actual failure. Don't install wrong package manager.

**4. Describe experience automating and optimizing deployments across large infrastructure using AWS, Terraform and Ansible.**

Describe real workflow: Terraform modules and remote state for VPC/compute/IAM, Ansible roles and tag-based dynamic inventory for OS/app setup, CI plan/test/approved deploy, rolling batches and health gates. Track duration/failure before/after, audit and protected secrets. Distinguish actual scale/results from practice architecture.

**5. How do you identify the root cause of a cloud application outage?**

Declare impact, timestamp and scope using external SLI; trace DNS→edge→LB→app→dependency, correlate deploys, metrics/logs/traces and cloud events. Compare healthy/unhealthy regions and isolate failing layer; mitigate by rollback/traffic switch/scale proven bottleneck. Verify business recovery, then 5 Whys/timeline and corrective action. Preserve evidence.

**6. Describe an on-premises-to-cloud migration and its challenges.**

Inventory app/data/dependencies, classify rehost/replatform/refactor, design landing zone/IAM/network/DR, establish VPN/Direct Connect, replicate via MGN/DMS/DataSync, pilot/test, sync data and cut over with rollback. Challenges IP overlap, latency, downtime, schema, licenses/compliance and skills. Describe genuine migration role and validated outcomes.

**7. Describe infrastructure changes, optimizations and challenges you handled.**

Use actual changes (IaC refactor, rightsizing, private subnets, rolling deploy, security controls) with baseline and constraint. Explain plan review, staged rollout, monitoring/performance tests, rollback and measured result. Discuss dependency/permissions/compatibility issue and learning rather than inventing project details.

**8. How would you design a two-tier application architecture? Compare two-tier and three-tier architectures.**

Two-tier client/web application directly talks to DB (UI/business logic together), simpler but less isolation/scaling. Three-tier separates presentation, application and DB for independent scaling/security. AWS example public ALB→private app replicas→private Multi-AZ RDS; static UI/CDN can form presentation tier. Use SG least privilege, TLS, backups and monitoring.

**9. Describe cost optimization you implemented in your project. How do you reduce infrastructure costs without compromising performance? Quantify savings and discuss Reserved Instances and Savings Plans.**

Analyze cost by service/tag/usage, rightsize based on p95 and headroom, autoscale, remove verified idle resources, optimize storage/egress/log retention. Savings Plans commit hourly spend for eligible compute; RIs offer specific usage discounts/reservation attributes depending product. Commit only stable baseline, use Spot for interruptible, validate SLO and savings net of commitments. Quantify actual baseline/post-cost only.

**10. Describe a disaster recovery strategy including RTO, RPO, failover and traffic redirection, including Kubernetes DR. Discuss regional outages and practical difficulties of multiregion infrastructure. What if users cannot access the application during disaster recovery? How do you structure disaster recovery and data-center/DR setup for an application? Include Azure DR scenarios.**

Define per-service RTO (restore time) and RPO (acceptable data loss); choose backup/restore, pilot light, warm standby or active-active with cost tradeoff. Replicate DB/data/images and IaC to permitted region, independent identities/keys/DNS/observability, Kubernetes cluster manifests/PV backups and tested restore. Fail over traffic via Route 53/Front Door, verify data lag and business journeys. If users fail, trace DNS TTL/TLS/health/routes/capacity/data and restore stable endpoint; test failback avoiding split brain. Azure Site Recovery/Backup plus regional deployment where supported.

**11. How do you optimize storage account costs for continuously growing 24/7 recording data, including hot-to-cool tier changes at scale?**

Inventory Blob recording rate/access pattern, lifecycle transition blobs to cool/cold/archive tiers after N days, expire according to legal retention. Select redundancy/accounts and partition prefixes, use management policy not per-object manual moves; consider minimum retention/retrieval/rehydration costs and recording write tier. Monitor storage/operations/egress, test restore and forecast.

**12. What is land job activity in migration? (Original wording unclear.)**

“land job activity” is not standard migration terminology; may mean landing-zone activity or data migration job. Clarify source. Landing zone establishes accounts/subscriptions, identity, network, security, logging and governance before workload migration. Data transfer job tracks source/target, validation, retries, cutover and reconciliation. Avoid asserting unsupported definition.

**13. Design an application architecture for a new customer with over five million users.**

Clarify five million registered vs peak concurrent/RPS, regions, latency, data consistency and compliance. Size from load tests, CDN/WAF/DNS, multi-AZ load balancer and autoscaled stateless app, cache, partitioned DB/read replicas, queue async, object storage. Use IaC/CI, observability/SLO, least privilege and backups/DR. Test peak/failure, estimate cost and bottleneck capacity; plan growth.

**14. How do you troubleshoot a service with a memory leak?**

Verify rising RSS/heap versus normal cache and pod limits; compare version, traffic and garbage collection. Capture approved heap/profile, allocations, retained references and native memory; identify leak rather than only raising limit. Mitigate rolling restart/rollback/scaling with PDB while preserving evidence; fix unbounded cache/reference and load/soak test.

**15. How do you design disaster recovery for stateful containerized applications?**

Inventory state and consistency: DB-native replication/backups, application quiesce or snapshots, encrypted off-region storage, manifest/Helm/GitOps and secrets/keys. Restore StatefulSets/PVCs with compatible CSI and stable identity, verify checksum, replication lag and schema, fence old primary before promotion. Define RTO/RPO and test backup/restore plus cross-region DNS failover.

**16. Design a cost-optimized architecture for a nightly reporting app with three-year log retention.**

Nightly batch use scheduled Lambda/Step Functions for bounded work or AWS Batch/Fargate/Spot for longer jobs; process input from S3, write reports to S3, shut down compute after job. Send logs to CloudWatch with shorter hot retention and archive encrypted logs to S3 lifecycle Glacier as appropriate for 3 years; verify searchable/restore obligations. Monitor completion/dead-letter, usage and access.

**17. Design a web application for fluctuating traffic and low latency; explain request flow.**

Route DNS→CDN/WAF→multi-AZ ALB→autoscaled app replicas→cache/DB/queues. Choose region near users; CDN cache static content, optimize persistent connections, scale on RPS/CPU/queue, bound DB connections and shed excess load. Health/readiness and canary, monitor p95/p99/success and test spikes; multi-region if latency/RTO warrants.

**18. How do you design a fault-tolerant cloud architecture?**

Avoid single points: redundant AZs, health-checked routing, stateless replicas, autoscaling, Multi-AZ database, queues/backpressure, retries with jitter/idempotency and circuit breakers. Secure IAM/TLS, observability and backups. Regional DR according to RTO/RPO; run failure tests and capacity checks. Fault tolerance doesn't imply no data loss or zero downtime.

**19. How do you optimize and control cloud costs for ML workloads?**

Tag experiments/endpoints and monitor GPU utilization/cost per training/inference; rightsize compute/accelerators, spot for checkpointable jobs, stop idle notebooks/endpoints, autoscale asynchronous/serverless where appropriate. Optimize batch/model, use S3 lifecycle and data locality. Reserve stable baseline only; compare accuracy/latency and SLA, set budgets/quotas.

**20. How do you troubleshoot server performance problems?**

Confirm customer symptom, load and baseline. Check CPU/run queue/throttling, memory/swap/OOM, disks latency/IOPS/inodes, network errors/latency, processes and logs; use uptime, top, vmstat, iostat, pidstat, ss and traces. Identify saturation/dependency/changes, mitigate safely, measure after fix; avoid treating high CPU alone as root cause.

**21. How would you design an Istio setup for Kubernetes?**

Install compatible Istio via istioctl/Helm with managed lifecycle, multi-AZ control plane and resource limits, select namespaces for sidecar or ambient mode. Configure ingress Gateway/VirtualService or Gateway API, DestinationRule, mTLS PeerAuthentication, AuthorizationPolicy least privilege, telemetry and tracing. Canary/test policy, verify proxy sync, avoid blanket injection and plan upgrades/failure modes.

**22. Which ingress controller alternatives would you consider when migrating away from ingress-nginx?**

Evaluate maintained Gateway API or Ingress controllers based on features, support, TLS/WAF, annotations, traffic splitting and cloud integration. Options include Envoy Gateway, Traefik, HAProxy, cloud-specific ALB controller and Istio ingress for mesh. Inventory IngressClasses/annotations and translate policies; deploy parallel controller/IP, test routing/TLS/auth/canary and shift DNS gradually, retain rollback. Verify current lifecycle/version compatibility.

**23. How do you respond to a production outage during peak hours?**

Declare severity and incident commander, stop unrelated changes, assess business impact and affected regions, gather metrics/traces/logs and recent deploys. Restore via known-good rollback, traffic failover, capacity or load shedding with approval; communicate regularly, preserve evidence. Validate core user transactions, then RCA and corrective action. Avoid speculative multiple changes.

**24. Compare monolithic and microservices architectures.**

Monolith ships unified process/artifact with simpler deployment and transactions but shared scaling/failure and release coupling. Microservices independent domain services, scaling/deployment and fault isolation with distribution costs (network, consistency, testing, observability). Choose modular monolith until scale/team boundaries justify separation; migrate incrementally with APIs, data ownership and tracing.

**25. How do you troubleshoot a slow terraform apply?**

Use terraform plan timing and provider logs (TF_LOG selectively, protect sensitive data), inspect API throttling, resource provisioning dependencies, waits, state lock and network. Split independent lifecycle stacks, optimize data sources, parallelism only within quotas, pin provider versions. Don't cancel blindly during writes; reconcile state vs remote after interruption and rerun reviewed plan.

**26. How do you communicate with a customer when a service has been unavailable for more than two weeks, troubleshoot it and prevent recurrence?**

Treat two-week outage as major escalation: acknowledge impact, be transparent about confirmed status and uncertainty, establish decision owner and update cadence. Check historic timeline, dependencies, restore options and escalation to vendor, prioritize safe service/data recovery and workaround. Verify users can access service; agree RCA and dated preventive actions, avoid promises not supported by evidence.

**27. Which Kubernetes architecture components do not run as pods?**

Depends on distribution: kubelet and container runtime run as node services, not pods; some control-plane components are processes/managed services (kube-apiserver, scheduler, controller-manager, etcd). kubeadm commonly runs control plane as static pods; cloud-managed EKS/AKS hides those. kube-proxy/CNI often DaemonSet pods but implementation varies. Inspect systemctl and kubectl where authorized.

**28. How do you handle service discovery during migration from a monolith to microservices?**

Map domains/dependencies and introduce stable API gateway/reverse proxy routing to monolith or new service (strangler pattern). Kubernetes Service DNS or registry for internal service discovery, health/endpoints and retries; old clients use stable DNS/API contracts. Migrate one path at time and keep rollback, version schemas/contracts, ensure mesh adds value and observe trace flows.

**29. How do you design an AKS cluster for high availability?**

Use availability zones for AKS node pools/VMSS where supported, separate system/user pools, autoscaler and HPA, topology spread/PDB, resource requests and min replicas. Private cluster/network as needed, Azure LB/App Gateway zone redundancy, ACR and DB HA; managed identities, Key Vault, monitoring. Validate upgrade/drain, AZ failure, capacity and regional DR per RTO/RPO.

**30. How do you design a scalable, highly available CI/CD system for microservices across multiple teams?**

Central CI templates/runner pools with isolated ephemeral agents, parallel/matrix builds, trusted artifact registry and immutable digests. Per-team repos, codeowners/RBAC, OIDC, shared policy gates, dependency caching and queue autoscaling. GitOps per environment with approval/canary/rollback, audit and dashboards. Design runners/registry/controller HA, backup config and avoid shared deployment race.

**31. Describe resource or data migrations from on-premises to Azure or Azure to Azure, including prechecks.**

Inventory resources/dependencies, supported region/subscription moves, quotas, identity/DNS/cert/firewall, data residency/RTO and cost. Azure Migrate discovers/rehosts VMs, Database Migration Service/native replication for DBs and AzCopy/Data Box for data. Between subscriptions/regions use supported move or redeploy/IaC plus replication; dry run prechecks, sync/cutover rollback and verify integrity.

**32. How do you monitor and troubleshoot pod or node failures using cluster and external monitoring tools? Include AKS troubleshooting commands.**

kubectl get nodes,pods -A -o wide; describe node/pod, logs --previous, events sorted by timestamp, top nodes/pods, get endpointslice and rollout status. AKS az aks show, az aks nodepool list and Azure Monitor/Container Insights, Activity Log, Network Watcher. Diagnose scheduling, CNI, node pressure, probes and dependencies; drain/replace only safely, verify external SLI.

**33. Design a highly available logging system for 100+ microservices across three regions.**

Use regional collectors (Fluent Bit/OTel) with structured app stdout, durable buffer/queue, regional ingestion endpoints and replicated backend (OpenSearch/Loki/managed platform) per residency. Central query/federated dashboards, tenant RBAC, TLS, retention hot/cold and redaction. Scale by ingest rate, monitor dropped/lagged logs, backpressure and disaster recovery. Include trace IDs and region/service labels.

**34. How do you troubleshoot incomplete logs across AKS, ingress, application and infrastructure?**

Trace log path from app stdout/file→node collector/DaemonSet→buffer→ingestion→index/query. Verify kubectl logs, previous containers, timestamps/rotation, agent status/config/permissions, filters/parsers, queue backpressure, network/DNS and retention. Check AKS diagnostics, App Gateway access/WAF logs and Azure Activity Log separately. Compare known event ID end-to-end; avoid logging sensitive payloads.

**35. How do you assess Azure DevOps migration readiness and plan the transition?**

Inventory repositories/history, pipelines/templates, service connections/identities, agents/private networking, work items, artifacts and policies. Map target capabilities/unsupported tasks, security/compliance and permissions. Pilot one app, validate migration history/build/digest, parallel run and cutover date, account for freeze/delta sync and rollback. Train teams, audit after switch.

**36. How do you use Azure DevOps REST APIs to apply security policies programmatically to all repositories?**

Use authorized PAT/OAuth identity with minimum Azure DevOps project policy permissions; enumerate projects/repos via REST pagination, inspect existing policy configurations, create/update only required policies (minimum reviewers, build validation, branch scope) through documented policy endpoint/API version. Dry-run diff, idempotent updates, handle 429 and audit, pilot one repo; never blanket overwrite exceptions.

**37. How do you configure Azure VM CPU and memory alerts, action groups and monitoring automation? Include basic KQL troubleshooting in Log Analytics. Variant: CPU or memory exceeds 75%.**

Azure platform CPU metric Percentage CPU; guest memory via Azure Monitor Agent/DCR and VM Insights or Log Analytics. Create alert >75% sustained with action group, severity, dimensions, auto-resolution, ARM/Terraform and test. Example KQL Perf | where ObjectName == "Memory" and CounterName == "% Committed Bytes In Use" | summarize avg(CounterValue) by Computer, bin(TimeGenerated,5m) (counter depends on OS/DCR). Inspect Heartbeat and collection gaps.

**38. Design an automated pipeline to transfer a file from Azure Blob Storage to Google Cloud Storage.**

Trigger from Azure Blob creation or schedule, fetch with scoped managed identity/SAS if necessary, stream/copy to GCS using workload federation or short-lived service credential (avoid embedded keys), e.g. Azure Function/ADF custom connector or controlled job with AzCopy/gsutil staging. Verify checksum/size and idempotent destination key, retry transient failures, dead-letter + alert, protect egress and PII, delete source only per policy.

**39. Design a highly available and redundant three-tier architecture in Azure.**

Azure Front Door/CDN/WAF or Application Gateway routes HTTPS to zonal App Service/AKS/VMSS presentation and private app tier; database Azure SQL/PostgreSQL HA with private endpoint and backups. Hub/spoke, NSG/private DNS, managed identity/Key Vault, autoscale and zone spread, Monitor/App Insights. Regional DR with replicated data and global failover; test RTO/RPO.

**40. Design a three-tier Azure application with React frontend and Node.js backend; select appropriate services.**

React static assets on Azure Static Web Apps or Storage+Front Door/CDN with TLS/WAF; Node.js backend App Service/Container Apps or AKS if complexity warrants, private Azure SQL/PostgreSQL/Cosmos based on data model. API routes, Entra auth, CORS allowlist, Key Vault managed identity, Service Bus for async. CI deploy same digest/artifact, App Insights and backups.

**41. Which Azure services would you use for data-center disaster recovery?**

Azure Site Recovery for supported VM replication/failover, Azure Backup/Recovery Services vault, geo-redundant storage and database-native geo replication/failover groups. Azure Migrate for migration planning, Front Door/Traffic Manager for global redirection, VPN/ExpressRoute dual connectivity. Define RTO/RPO and validate restore, failover and failback; costs/residency.

**42. Describe your cloud architecture and organizational deployment setup. Draw end-to-end project architecture and explain personal responsibilities and SLA measures. Describe an e-commerce project.**

Use actual architecture diagram: client→DNS/CDN/WAF→LB/Ingress→app pods/services→private DB/cache/queue; CI repo→build/test/scan→registry→GitOps deploy; Terraform network/cluster, monitoring and IAM/secret vault. For e-commerce example add catalog/cart/order/payment boundaries, idempotent payment and queue. Explain actual personal scope, SLI/SLA/MTTR data and not invented client scale.

**43. How do you migrate a monolithic application to a containerized architecture? What prerequisites must development and technical teams provide before migration to microservices?**

Inventory monolith dependencies/data, runtime, OS, build/test, health endpoints, storage/session, config/secrets, ports/protocols, licenses, resource needs and SLA. Containerize first with immutable images/nonroot, externalize state/config, validate performance/rollback. Split domains using strangler/API contracts and data ownership, event/outbox where needed; dev team supplies Docker/build/test, migration and compatibility plans. Avoid big-bang rewrite.

**44. Explain service mesh architecture and your experience using it. When is a service mesh justified versus alternative tools?**

Data plane proxies enforce traffic/mTLS/telemetry, control plane configures routing, certificates and policy. Istio/Linkerd or Gateway API integration; use for many services needing consistent identity, traffic splitting and observability. For simple apps ingress + libraries/network policy may suffice. Evaluate latency, resources, operational skills and failure domain; describe actual use or lab honestly.

**45. How do you design a CI/CD workflow from application source code through Dev, QA and Prod?**

Source protected Git PR triggers CI lint/test/SAST/SCA, build OCI/JAR and scan/sign/SBOM, publish immutable digest. Dev deploy automatic, smoke; QA integration/regression; staging load and migration rehearsal; Prod approval plus canary/rolling/GitOps, SLO checks and rollback. Use environment-specific config/secrets and scoped workload identity; monitor and audit.

**46. How do you migrate a Git repository from GitHub to GitLab while preserving commit history?**

Create empty GitLab repo, freeze writes or plan delta sync; git clone --mirror OLD, cd repo.git, git push --mirror NEW (only to approved empty target; mirror can delete refs). Verify branches/tags/history and LFS git lfs fetch --all/push --all; migrate issues/PRs/permissions/pipelines separately via supported import. Update remotes/webhooks, test CI and keep source read-only rollback.

**47. Design a CI/CD pipeline for a Node.js application and justify your tool selection.**

Node CI uses pinned Node version/npm ci, lint, unit/integration and npm audit/scanner, build assets/OCI multi-stage nonroot, push immutable image to registry. Deploy Helm/ECS/App Service based on platform, staged smoke/canary and rollback. GitHub Actions/GitLab/Jenkins select by source integration, private runner and governance; cache lockfile, protect OIDC/secrets.

**48. Design an end-to-end CI/CD pipeline for ML models.**

Version code/data references/model configs, validate schema and tests, train reproducibly in scoped GPU/CPU jobs, log metrics/lineage (MLflow/model registry), evaluate accuracy/bias/performance/security, approve model. Build serving image/digest, stage shadow/canary, monitor drift, latency and business metrics, roll back model/image. Use separate data/model governance, no leakage of training/test.

**49. How do you troubleshoot a pipeline that fails only on Tuesdays despite no code changes?**

Compare Tuesday timing and logs vs successful runs, scheduled maintenance/patch/reboot, credentials weekly rotation/expiry, cron resource collision, cache cleanup, runner autoscale and external rate limits. Verify timezone, dependencies/artifact readiness and network. Reproduce isolated under controlled conditions, fix evidenced schedule/dependency and monitor next Tuesdays. Don't dismiss because no code change.

**50. Describe specific pipeline optimizations that improved CI/CD efficiency by 60 percent (interviewer scenario). Variant: shorten a 45-minute pipeline.**

Measure critical path of 45 min; target 60% reduction means 18 min (27 min saved). Parallelize independent tests, cache by lockfile, use affected-service builds, prebuilt agents and efficient image layers; optimize external waits and avoid duplicate builds. Preserve security/test gates. Benchmark p50/p95 comparable runs; report 60% only if measured, otherwise target.

**51. Design reusable pipeline templates for 50 different applications.**

Create versioned templates/shared library with typed inputs (language/build/test, artifact, deploy target/env), standard stages/security gates and extension points. Central approvals/pinning and per-app config, matrix where appropriate, CI test templates and pilot migration. Avoid monolithic template conditionals; record ownership/deprecation and health/failure metrics. Keep per-app secrets separate.

**52. Design a CI/CD pipeline deploying to both cloud and on-premises servers.**

Build/test/scan once, publish immutable package/image in accessible approved registry with replication/mirror. Use cloud OIDC runner and scoped on-prem self-hosted runner over VPN/private network, deploy via Helm/Ansible/agent, staged approvals and env vars/secrets. Verify both sites independently, handle network outage with queued retry and rollback; no public SSH or shared admin key.

**53. Describe CI/CD challenges, troubleshooting ownership and how you resolved them.**

Discuss actual failing pipeline (dependency fetch, credential expiry, flaky test, runner resource, failed deployment). Identify scope/log stage, compare known-good run, reproduce, mitigate/revert, fix root cause with tests and monitoring. Clarify what you owned vs escalated, quantify real improvement only.

**54. Explain the AWS architecture diagram involving CodePipeline, CodeBuild, CodeDeploy, CloudFormation and CloudWatch; original diagram not supplied.**

Typical flow source change→CodePipeline orchestrates stages→CodeBuild compiles/tests via buildspec→artifact S3/ECR→CloudFormation provisions/updates infra via change set→CodeDeploy applies application revision (appspec for supported platform)→CloudWatch Logs/metrics/alarms support observability/rollback. IAM service roles and KMS protect artifacts. Original diagram absent; don't assert exact topology.

**55. How do you troubleshoot database logs that are not being written?**

Identify DB engine/log type, logging parameter settings and destination; check disk/inodes/permissions/rotation, DB process and system logs, recent config changes. RDS parameter group and log exports to CloudWatch if supported; verify apply/restart needs and retention. Generate safe test event and inspect timestamp; avoid enabling verbose sensitive query logging indiscriminately.

**56. How do you perform zero-downtime database migrations in a distributed application? Variant: RDS migration with minimal downtime. Variant: migrate an on-premises PostgreSQL database to cloud; specify its default port.**

Plan compatible schema expand/migrate/contract, backup and test; use native logical replication or AWS DMS CDC to managed PostgreSQL/RDS (default TCP 5432), validate schema/extensions/roles and network/TLS. Initial copy then continuous changes, monitor replication lag/checksums, short write freeze or coordinated dual write with idempotency at cutover, switch endpoint, verify queries. Retain rollback strategy and reverse replication where supported; zero downtime not guaranteed.

**57. How do you detect data loss when switching back between databases after failover? How do you preserve writes during database failover?**

Compare replication log positions (LSN/GTID), transaction IDs, checksums/counts and business reconciliation before failback. Fence old primary to prevent split brain, wait replica catch-up or assess RPO, redirect clients and retry idempotent writes. Durable queues/outbox and synchronous replication when required vs async lag. Do not simply promote stale primary; resolve divergent writes and verify consistency.

**58. Compare AWS and GCP VPC architecture.**

AWS VPC is regional, subnets AZ-specific, IGW/NAT and route tables subnet-associated; GCP VPC global with regional subnets and global routing model, Cloud NAT/router and firewall rules at VPC scope. Both private addressing, peering, endpoints/private service connectivity and IAM. Compare security semantics (SG stateful vs GCP firewall), subnet size, connectivity and egress; don't assume equivalents exact.

**59. How do you migrate workloads from one GKE node pool to another?**

Create new GKE node pool with desired version/machine type, labels/taints, workload identity/security and capacity. Verify nodes Ready, schedule test, cordon old pool, drain nodes respecting PDB, DaemonSets, local data and zonal PV constraints. Confirm workloads/SLI and autoscaling on new pool, then delete old with approval; retain rollback and avoid force eviction.

**60. How do you log into a Linux machine for the first time and troubleshoot failed access?**

Obtain authorized hostname/IP, username and public key/SSH cert, verify host fingerprint, ssh -i key user@host (private path permission 600). Private hosts via VPN/SSM/bastion authorized. If failed inspect ssh -vvv, DNS/route/port/SG, sshd status/log, authorized_keys ownership/config/SELinux, user account; use console/recovery path with approval. Don't disable auth.

**61. Which Linux commands do you use to troubleshoot a system outage?**

Start uptime, top, free -h, vmstat 1, df -h/-i, lsblk, iostat -xz 1, ps/pidstat, ip addr/route, ss -tulpen, curl/dig, systemctl --failed and journalctl -p err --since. Correlate customer impact and recent changes, compare healthy system, isolate CPU/memory/disk/network/app; avoid indiscriminate restart/kill.

**62. Describe automation scripts you wrote for cost optimization and measures to reduce infrastructure costs by 20%.**

Examples read-only boto3 inventory unattached disks/idle EC2, tagged schedules for dev auto-stop, rightsizing reports from metrics, S3 lifecycle proposals and budget anomalies. Require owner approval before deleting/stopping resources, log action/result. 20% target compare normalized cost baseline to post-change including commitments/egress; validate performance. Only claim actual savings if measured.

**63. Describe a Linux root cause analysis you performed.**

Use genuine RCA with symptom, time, impact, commands (df/du/lsof, vmstat, journalctl etc.), evidence identifying root cause, mitigation and validation. Example lab disk filled from runaway logs: rotate approved logs, fix logging rate and logrotate retention, add alert. Explain preventive owner and recurrence; don't claim invented production incident.

**64. How do you troubleshoot a user unable to connect through SSH?**

Confirm user/host/path and auth method; ssh -vvv, DNS/route, nc -vz host 22 (authorized), SG/NACL/firewall, sshd service/listener, auth logs and account lock/expiry. Check key format/ownership ~/.ssh 700/authorized_keys 600, Match/AllowUsers and SELinux. Recover via SSM/console/authorized admin, test separate session, do not disable auth/host verification.

**65. Explain observability architecture and how it supports site reliability.**

Instrument metrics, logs, traces and synthetics with OTel/exporters, collect regionally with secure buffering, store/query via Prometheus/Loki/ELK/tracing and dashboards. Correlation ID/version labels support causality; SLIs/SLO burn alerts route to on-call/runbooks, controlled remediation and RCA. Retention/privacy and telemetry health are critical; measure user-visible reliability.

**66. How do you use monitoring tools to optimize infrastructure costs?**

Analyze CPU/memory/IO requests vs utilization, instance/node idle and pod overprovision, autoscaling, storage growth and log ingests; correlate Cost Explorer/billing tags with workload metrics. Rightsize/cap HPA/ASG, turn off approved dev idle, tune cache/egress and retention; validate p95/error/SLO and cost per transaction before/after. Avoid reducing redundancy blindly.

**67. Design a three-tier microservices architecture, selecting tools, database, orchestration (Docker Swarm or Kubernetes), load balancing, reverse proxy, DNS, TLS, CI/CD, image updates and alerting. Explain security considerations for a highly available three-tier application. Compare managed databases versus StatefulSets and static frontend hosting versus pods; justify IP sizing and security. Design a microservices estate with service mesh and load balancing.**

DNS→CDN/WAF/TLS→public ALB/Ingress reverse proxy→private Kubernetes services/pods by domain→private managed Multi-AZ RDS/DynamoDB/cache, queues for async. Static SPA on object storage+CDN reduces pods; server-rendered UI on pods if needed. Managed DB lowers backup/HA burden, StatefulSet when genuine control requirements justify operational effort. Kubernetes for autoscale/ecosystem vs simpler Swarm; plan nonoverlapping VPC/subnet/pod IPs for peak replicas/AZ headroom. CI tests/scans/signs pushes digest, Helm/GitOps canary and rollback. IAM/NetworkPolicy/mTLS mesh if justified, secrets vault, private endpoints, monitoring/alerts, backups/DR and load/failover tests.

**68. How do you troubleshoot excessive Prometheus memory growth?**

Inspect process_resident_memory_bytes, Go heap, prometheus_tsdb_head_series, scrape samples and query load. Find high-cardinality labels (user ID, URL) via TSDB status and topk(count by(__name__)({__name__=~".+"})), scrape duplicates/targets and expensive queries. Drop unnecessary labels/metrics safely, adjust interval/retention, recording rules and shard/remote write or rightsize. Verify cardinality and no lost critical metric.

**69. How do you design alerts to avoid false positives, noise and alert fatigue?**

Alert customer SLO multi-window burn and actionable failure signals, sustained for windows with hysteresis, group/dedupe and inhibit downstream alerts, route by team/severity and maintenance windows. Avoid page on every CPU spike; use ticket for capacity trend. Include runbook and expected action; measure alert precision, acknowledgement and missed incidents, iterate.

**70. Explain software architecture components including load balancers, web servers, application servers, databases and integrations.**

DNS/edge sends requests to load balancer distributing healthy targets; web server serves static content/TLS/reverse proxy; app server handles business logic/API; database stores durable state, cache accelerates reads and queue/event bus decouples processing; external integrations via authenticated APIs. Separate availability/security boundaries, observability and failure handling; choose tiers based on workload.

**71. Under what circumstances does an application return HTTP 503, and how do you troubleshoot it?**

503 Service Unavailable typically no healthy upstream, overload/maintenance, pod not Ready or application dependency exhausted. Identify response origin by headers/logs, compare LB target health, EndpointSlices, probes, resources, queue/DB and recent deploy. Mitigate rollback/scale/load shed or restore dependency, verify SLI and retry behavior; don't increase timeouts blindly.

**72. How do you troubleshoot a web application outage when networking and ports are already verified? Include web server service status, memory, DNS and TLS checks.**

Even verified network/port, check systemctl status web/app server, journalctl, logs, curl localhost/health and correct host/path. Check free -h, top, df/inodes, OOM and worker/thread limits, dependency DB/cache; DNS resolve and openssl s_client cert/SNI/expiry. Compare app vs proxy error and recent changes, rollback/fix evidence then validate externally.

**73. How does DNS failover work when one IP address becomes unreachable?**

Health-check monitors each endpoint and authoritative DNS failover policy returns healthy alternative after failure threshold. Resolver/client TTL cache can delay switch and existing connections may persist; ensure secondary capacity/data and correct endpoint cert. Test failover/failback, monitor health and external probes, not all users instantly shift. Global proxy alternative reduces DNS dependence.

**74. How do you troubleshoot external HTTP 403 errors when internal users can access the application?**

Compare same host/path/auth/request from internal vs external, capture request IDs/headers. Identify 403 layer WAF/CDN/LB/mesh/app auth via logs, security policy, source IP, geo, header/JWT/CORS (browser CORS errors not necessarily HTTP 403). Fix narrow false-positive or authorization issue, never disable broad WAF/auth. Validate external permitted and unauthorized rejected.

**75. How do you troubleshoot HTTP 502 errors affecting half of canary traffic?**

Pause promotion, route canary weight to zero or stable if customer impact. Compare 502 from proxy vs app, stable/canary target health, endpoints, image/config digest, upstream protocol/TLS, timeouts and logs/traces. Test direct service with same host/path, correct mismatched port/probe/dependency. Reintroduce low canary weight only after smoke and sustained metric parity.

**76. How do you troubleshoot an Application Gateway returning HTTP 404 when backend services are healthy?**

Distinguish default/backend 404 via App Gateway access/backend logs. Verify exact scheme/Host/path, listener and rule priority, path map/wildcard, rewrite, backend HTTP settings host override and AKS ingress/AGIC reconciliation. Healthy backend probe proves only probe path. Curl actual host/path from approved network, fix route/app path and verify.

**77. How do you troubleshoot an unavailable EC2 application behind a load balancer?**

Check DNS/ALB listener and target group health reason, SG ALB→instance port/NACL/routes, app bind/address and health probe code/path/timeout. EC2 status and SSM logs, systemctl, resource/port, dependency and recent deploy. Compare healthy targets and curl localhost, direct private endpoint. Replace or rollback unhealthy replica after drain; verify ALB traffic and SLI.

**78. How do you troubleshoot HTTP 403, 404 and 503 errors when Kubernetes pods are running?**

Running pod may not be Ready or have right port. 403 trace auth/WAF/mesh/RBAC at relevant layer; 404 host/path/rewrite or app route; 503 no ready endpoints/overload/dependency. kubectl get svc,endpointslice,ingress, describe pod, logs and events; check readiness labels/selector, ingress logs and direct authorized curl. Isolate response origin before changing config.

**79. How do you troubleshoot a load balancer that does not accept HTTPS? Distinguish HTTP-to-HTTPS redirection from TLS termination and certificate requirements.**

HTTPS requires TLS listener on 443 with valid cert matching hostname (correct region for ACM service), policy/protocol and reachable SG/NACL; client→LB TLS tested with openssl s_client -servername HOST. HTTP listener 80 may redirect to HTTPS, but doesn't itself provide certificate. Verify backend protocol/cert/target health, DNS/SNI and firewall; LB termination separate from end-to-end encryption.

**80. How do you troubleshoot unavailable secrets when a Vault pod fails?**

Check Vault service endpoints/pod events/logs, readiness, sealed/active/standby status via vault status, storage quorum and leader, network/DNS, auth/lease and token expiry. HA replicas across AZ with Raft/approved storage, unseal mechanism and snapshots; restore quorum via supported runbook, never expose secrets or force unsafe reinit. Consumers retry boundedly and use approved cached lease only within TTL. Verify secret access/audit.

**81. Which security policies should be implemented in a service mesh?**

Enforce workload identity and mTLS (strict where migration complete), least-privilege AuthorizationPolicy default deny + explicit service identities, ingress authentication/JWT validation and egress allowlist. Complement with NetworkPolicy, namespace RBAC, cert rotation, secret isolation, TLS gateway config, telemetry/audit and rate limiting as supported. Test authorized/denied paths, stage policies and avoid unrestricted sidecar bypass.

> Coverage: 643 of 643 question groups. All questions answered.
