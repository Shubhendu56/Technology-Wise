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

> Coverage: 31 of 643 question groups. Remaining questions pending.
