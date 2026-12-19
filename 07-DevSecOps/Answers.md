# DevSecOps — Answers

### Beginner

**1. What is a personal access token and how should it be secured?**

A personal access token (PAT) is a credential issued to a user for API or Git operations. Unlike a password it can be scoped and revoked independently. Prefer fine-grained permissions, short expiration, and organization-approved tokens; store them in a credential manager or CI secret store. Never put a PAT in a repository, command-line URL or logs. Rotate and revoke exposed tokens immediately and review audit logs. For automation prefer an application identity or short-lived federation over a human PAT.

**2. Compare HTTP and HTTPS from a transport security perspective.**

HTTP sends application data without transport encryption. HTTPS wraps HTTP in TLS, providing confidentiality, integrity and server authentication through certificate validation; mutual TLS can additionally authenticate clients. HTTPS does not itself prevent SQL injection or broken authorization. Enforce TLS 1.2 or newer according to policy, redirect HTTP to HTTPS, configure HSTS after testing, and validate certificates and hostnames. Never disable certificate verification to fix connectivity.

**3. What is a web application firewall (WAF)?**

A WAF inspects HTTP requests at layer 7 and applies rules to block, count or challenge suspicious traffic. It can mitigate common injection patterns, malicious requests and excessive request rates. AWS WAF can protect supported resources such as ALB, CloudFront and API Gateway REST APIs. Start managed rules in count mode, review false positives and tune exclusions narrowly before blocking. A WAF complements secure application code, authentication and DDoS protection rather than replacing them.

**4. What is SonarQube and why is it used?**

SonarQube performs static analysis of source code for maintainability, reliability and security issues and imports coverage reports from test tools. A quality gate evaluates configured metrics, often focusing on new code. In CI run the scanner after compiling and testing as required by the language, then wait for the gate before publishing or deploying. SonarQube is not a replacement for dependency, container or runtime scanning.


### Intermediate

**1. How have you used HashiCorp Vault for secrets management? How do you store and retrieve secrets in HashiCorp Vault, and what authentication methods and injectors are available?**

Vault centralizes secrets and can issue short-lived dynamic credentials. In a lab, enable KV v2 with `vault secrets enable -path=app kv-v2`, write a non-sensitive example with `vault kv put app/demo color=blue`, and retrieve it with `vault kv get app/demo`. Production policies should grant only necessary paths and capabilities. Authentication options include Kubernetes, AWS, OIDC/JWT and AppRole; prefer workload identity over static tokens. Kubernetes workloads can use Vault Agent Injector, CSI integration or an approved secrets operator. Enable audit devices, HA storage, TLS, lease renewal and tested recovery. Describe actual experience accurately rather than claiming a lab was production.

**2. How do you configure AWS IAM permissions for Kubernetes service accounts? How do you grant an EKS pod least-privilege access to an S3 bucket? How do you configure an EKS workload identity to access both S3 and Lambda with least privilege? Describe service account setup end to end and IAM role selection.**

For IRSA, associate the cluster OIDC issuer with IAM, create an IAM role trusting that provider with audience sts.amazonaws.com and subject system:serviceaccount:app:worker, and annotate the Kubernetes service account with eks.amazonaws.com/role-arn. Set serviceAccountName: worker in the pod spec. Attach only s3:GetObject on arn:aws:s3:::example-bucket/input/* and lambda:InvokeFunction on the exact approved function ARN if needed; add s3:ListBucket with a prefix condition only if listing is required. EKS Pod Identity is an alternative using an association and the Pod Identity agent with a role trusting pods.eks.amazonaws.com. Verify the SDK supports the chosen identity and use aws sts get-caller-identity inside a diagnostic pod. Check trust conditions, namespace, service account and CloudTrail on failure; avoid relying on the node role.

**3. Compare IAM group policies, individual user policies, inline policies and managed policies.**

IAM groups collect IAM users and grant shared permissions through attached policies; users may also have individual policies. Inline policies belong to one identity and are deleted with it. Managed policies are reusable standalone policies, either AWS-managed or customer-managed. Prefer customer-managed policies for repeatable least-privilege access and groups for legacy IAM user management. For workforce access prefer IAM Identity Center and permission sets. Group policies contribute to a user's effective permissions; groups cannot contain roles or other groups.

**4. What are IAM permissions boundaries and how do they restrict effective permissions?**

A permissions boundary is a managed policy defining the maximum permissions an IAM identity can receive from identity-based policies. It does not grant permissions by itself. An identity policy allowing EC2 and S3 combined with a boundary permitting only S3 generally restricts identity-based access to S3. Explicit denies, SCPs, session policies and resource-policy evaluation also matter; certain direct resource-based grants have special evaluation behavior. Use boundaries for delegated role creation and prevent delegates from removing or replacing them without authorization.

**5. What is an AWS IAM OIDC provider and how is it used for workload identity?**

An IAM OIDC provider establishes trust in an external OpenID Connect issuer. A role trust policy permits sts:AssumeRoleWithWebIdentity and constrains token claims such as audience and subject. For EKS IRSA, the projected service-account JWT is exchanged for temporary AWS credentials. For GitHub Actions, constrain the repository and branch or protected environment. Validate issuer, audience and subject; avoid broad wildcard trust. Inspect STS and CloudTrail when federation fails.

**6. How do you integrate Okta for application identity and access management?**

Register the application in Okta using OIDC or SAML according to its capabilities. Configure exact redirect URIs, issuer, client ID and approved scopes; for confidential clients protect the client secret. Assign users/groups, require MFA and configure lifecycle provisioning with SCIM where appropriate. Validate token signature, issuer, audience, expiry and nonce/state as applicable; enforce application authorization separately. Test login, logout, deprovisioning and denied access. Do not treat an ID token as an API access token.

**7. Compare IAM roles and policies and explain secure administrator onboarding.**

An IAM role is an assumable identity with a trust policy and temporary credentials; a permissions policy specifies allowed or denied actions and resources. For administrators use IAM Identity Center, MFA, approved permission sets and short sessions instead of shared root or long-lived administrator keys. Separate routine operations from elevated access, require approval for privileged roles, log activity in CloudTrail and maintain a controlled break-glass procedure. Review and remove unused permissions regularly.

**8. How do you write a least-privilege IAM policy allowing only EC2 start and stop operations?**

Attach a policy such as `{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":["ec2:StartInstances","ec2:StopInstances"],"Resource":"arn:aws:ec2:ap-south-1:123456789012:instance/i-0123456789abcdef0"}]}`. Replace the example account and instance ID. Add DescribeInstances on Resource * only if discovery is required. Use resource tags or explicit ARNs to constrain scope. Test with the IAM policy simulator and an authorized test role; ensure other attached policies do not grant broader access.

**9. How do you identify IAM access keys unused for more than 90 days?**

Generate the IAM credential report using `aws iam generate-credential-report` and retrieve it with `aws iam get-credential-report --query Content --output text | base64 -d`. Review access_key_1_last_used_date and access_key_2_last_used_date alongside creation dates and active status. For individual keys use `aws iam get-access-key-last-used --access-key-id KEY_ID`. Treat never-used keys separately, confirm owner and dependencies, disable before deletion, and monitor for breakage. Prefer migration to temporary credentials.

**10. How do you audit and safely remediate overly permissive IAM inline policies?**

Inventory inline policies with `aws iam list-user-policies`, `list-role-policies` and `list-group-policies`; retrieve each with the corresponding get command. Use IAM Access Analyzer policy validation, CloudTrail and last-accessed information to identify wildcard actions, broad resources and risky trust. Last-accessed data is not proof a permission is unnecessary. Draft narrower policies, test representative operations, obtain approval and roll out incrementally. Retain a rollback version and monitor denied requests. Avoid deleting policies blindly.

**11. Compare authentication and authorization.**

Authentication establishes who or what is making a request, for example verifying an OIDC token or MFA login. Authorization determines whether that identity can perform a particular action on a resource. A valid Kubernetes user may authenticate successfully yet receive Forbidden when trying to delete a Deployment without RBAC permission. Apply least privilege and deny by default, and log both authentication failures and authorization decisions.

**12. How do you authenticate a Jenkins pipeline to AWS using a dedicated identity?**

Prefer a dedicated Jenkins agent workload identity: an EC2 instance profile, EKS Pod Identity/IRSA or a trusted federation integration. Grant permission to assume a narrowly scoped deployment role with STS; use separate roles per environment. Verify with `aws sts get-caller-identity` before deployment. If static credentials are unavoidable, store them in Jenkins Credentials, scope access to trusted jobs and rotate them. Never embed keys in Jenkinsfiles or print them. Use CloudTrail to audit role sessions.

**13. How does IAM evaluate conflicting explicit Allow and Deny statements?**

IAM starts from implicit deny. An applicable explicit Deny overrides an Allow. Identity and resource policies can grant access subject to their evaluation rules, while SCPs, boundaries and session policies can restrict it. For example, an S3 allow does not override an explicit deny for non-TLS requests. Troubleshoot by checking the principal, action, resource, conditions and all applicable policy layers, using CloudTrail and policy simulation where supported.

**14. How do you restrict an IAM user to only permitted EC2 and RDS operations?**

Create a customer-managed policy listing only required actions, for example ec2:StartInstances, ec2:StopInstances and rds:StartDBInstance on approved instance and DB ARNs. Add read-only Describe actions with Resource * where the API requires it. Restrict region and tags where supported, and avoid broad ec2:* or rds:* grants. A permissions boundary or SCP can enforce a maximum scope if other policies may be attached. Validate actual API permissions in a test account.

**15. How do you securely manage Kubernetes secrets? How do you encrypt Kubernetes Secrets at rest?**

Kubernetes Secrets are base64-encoded, not encrypted by encoding. Restrict get/list/watch with RBAC, isolate namespaces, avoid committing plaintext manifests and prefer external secret stores. For self-managed Kubernetes configure API server encryption at rest with an EncryptionConfiguration and preferably a KMS provider, then rewrite existing secrets and verify storage encryption. Managed EKS/AKS settings depend on provider and version; verify actual cluster encryption configuration. Protect etcd backups and audit access. Mount secrets only into required containers and rotate them.

**16. How do you securely access AWS Secrets Manager from EKS?**

Use an EKS workload identity role with secretsmanager:GetSecretValue on the exact secret ARN and kms:Decrypt on the relevant customer-managed key when needed. Configure the service account through IRSA or Pod Identity. Retrieve via the AWS SDK or use Secrets Store CSI Driver with the AWS provider; alternatively use External Secrets Operator with scoped access. Ensure private connectivity via VPC endpoints or approved egress. Check IAM trust, key policy, secret resource policy and region on AccessDenied. Plan refresh and application reload for rotation.

**17. How do TLS certificates authenticate and secure communication between a client and server? Explain the TLS handshake.**

TLS authenticates a server using a certificate chain trusted by the client and matching the requested hostname. In a typical TLS 1.3 handshake the client and server exchange supported parameters and ephemeral key shares, the server proves possession of its certificate private key, and both derive symmetric traffic keys and verify handshake integrity. Application data is then encrypted and authenticated. Mutual TLS adds client certificate authentication. Troubleshoot using `openssl s_client -connect example.com:443 -servername example.com` and check chain, hostname, expiry and protocol compatibility.

**18. Where should CI/CD credentials and application secrets be stored?**

Store CI credentials in the platform's scoped secret store or an external vault; prefer short-lived federation for cloud access. Store application secrets in a dedicated service such as AWS Secrets Manager, Azure Key Vault or Vault and retrieve them using workload identity. Do not bake secrets into images, Git, Terraform state where avoidable, or build artifacts. Restrict access by environment, rotate credentials, audit retrieval and prevent logging. Treat masking as defense in depth, not a guarantee.

**19. How do you pass AWS Secrets Manager secrets securely to a CI/CD pipeline?**

Authenticate the runner using a short-lived IAM role (for example GitHub OIDC or an EC2 agent instance role). Grant secretsmanager:GetSecretValue only on the required secret ARN and kms:Decrypt on its customer-managed key if applicable. Retrieve at the point of use with the AWS SDK or CLI, disable shell tracing, and pass the value directly to the consuming process through a protected environment or temporary file. Do not echo the response, archive it, or persist it in a shared workspace. Clean up temporary files and audit retrieval through CloudTrail. Prefer workload identity at runtime instead of injecting production application secrets into CI.

**20. How do you integrate Azure Key Vault with Jenkins or Azure Pipelines?**

Create an Entra identity for the runner or Azure DevOps service connection, preferably using workload identity federation. Grant Key Vault Secrets User at the narrowest practical scope under Azure RBAC. Azure Pipelines can use AzureKeyVault@2 with an authorized service connection and explicit SecretsFilter; Jenkins can authenticate with Azure CLI or an approved integration and retrieve only required values. Restrict network access using private endpoints where appropriate and ensure agent DNS and routing work. Mask output, avoid command-line secret arguments, and rotate or revoke identities independently.

**21. How do you manage AWS certificate renewal and respond to certificate expiration?**

Inventory certificates, owners, endpoints and expiry dates. ACM-issued certificates associated with supported AWS services can renew automatically when validation and eligibility requirements remain satisfied; preserve DNS validation records. Imported certificates require external renewal and reimport. Monitor ACM renewal status, EventBridge expiry events and external TLS probes. If expired, obtain or renew a valid certificate, attach it to the affected listener or distribution, validate the chain and hostname externally, and investigate why alerts or renewal failed. Never disable TLS verification to restore service.

**22. How do you issue and manage TLS certificates for multiple subdomains?**

Choose individual certificates, SAN certificates or a wildcard such as *.example.com based on ownership and blast radius. A wildcard covers one label, not the apex or nested names; include example.com separately if needed. Use ACM DNS validation for AWS endpoints or ACME DNS-01 for automated wildcard issuance elsewhere. Restrict DNS update permissions, protect private keys, track expiry and automate renewal and deployment. Separate certificates across unrelated trust boundaries so one key compromise does not affect every service.

**23. How do you configure Azure Key Vault access policies for CI/CD?**

Determine whether the vault uses Azure RBAC or legacy access policies. Prefer RBAC and assign Key Vault Secrets User to the CI identity at the appropriate scope; do not grant administrator permissions merely to read secrets. In legacy mode grant only necessary secret Get and, if required by the integration, List permissions. Management-plane Contributor does not automatically imply secret read access under RBAC. Verify identity, tenant, vault firewall/private endpoint connectivity and audit logs when access fails.

**24. Compare AWS Secrets Manager and Systems Manager Parameter Store.**

Secrets Manager focuses on secret lifecycle, version staging and managed or Lambda-based rotation; Parameter Store supports hierarchical configuration and SecureString encryption, with standard and advanced tiers. Parameter Store is useful for configuration and simpler secret storage, while Secrets Manager is generally preferable for rotating database credentials. Compare API limits, size, cost and rotation requirements. Both require least-privilege IAM, appropriate KMS permissions and secure retrieval; neither automatically updates an application that caches an old value.

**25. What are the different Kubernetes Secret types? Explain how to create a service-account token Secret when required.**

Kubernetes supports Opaque, kubernetes.io/tls, kubernetes.io/dockerconfigjson, basic-auth, ssh-auth and service-account-token among other types. Prefer short-lived projected service-account tokens or kubectl create token my-sa. For a legacy integration requiring a persistent token, create a Secret with type kubernetes.io/service-account-token and annotation kubernetes.io/service-account.name: my-sa in the same namespace; the controller populates the token. Restrict access, never commit the populated Secret and delete it when no longer needed. Base64 is encoding, not encryption.

**26. How do you integrate CyberArk secrets management into a CI/CD pipeline?**

Use the approved CyberArk integration for the deployment, such as a credential provider or Secrets Manager/Conjur integration. Register the CI workload identity, map it to a narrowly scoped policy and retrieve the secret at runtime over authenticated TLS. Avoid copying credentials into Jenkins global variables or Git. Use short-lived credentials where supported, mask logs, audit retrieval and test rotation and outage behavior. Exact authentication and plugin configuration depend on the CyberArk product and version; do not assume all products use the same API.

**27. What is AWS KMS and how is it used to protect cloud resources? Discuss experience with Secrets Manager as well as KMS.**

KMS manages cryptographic keys and performs authorized cryptographic operations. AWS services commonly use envelope encryption: a data key encrypts data and KMS protects the data key. Configure key policies, IAM permissions, rotation where supported and CloudTrail auditing. Secrets Manager stores and versions secret values encrypted using KMS; KMS itself is not a general secret database. For example, grant a workload GetSecretValue on one secret and Decrypt on the relevant customer-managed key, constrained by service and encryption context where appropriate. Describe actual lab or production experience accurately.

**28. How do you automate certificate request and conversion workflows involving CSR, CER and PFX files?**

Generate a private key securely and a CSR containing the required SANs, submit the CSR to an approved CA, verify the issued certificate and package it only if the destination needs PKCS#12. Example commands: `openssl req -new -newkey rsa:3072 -keyout app.key -out app.csr -addext 'subjectAltName=DNS:app.example.com'`; `openssl x509 -inform DER -in app.cer -out app.pem` (only for DER input); `openssl pkcs12 -export -inkey app.key -in app.pem -certfile chain.pem -out app.pfx`. Protect keys and PFX passwords, automate expiry checks and validate certificate/key matching before deployment. Do not log private keys.

**29. How do you retrieve AWS Secrets Manager secrets using Python and protect them with encryption and access controls?**

Use boto3 with the default credential chain backed by a workload role. Example: `import boto3, json; r = boto3.client('secretsmanager', region_name='ap-south-1').get_secret_value(SecretId='prod/app/db'); secret = json.loads(r['SecretString'])`. Handle SecretBinary separately if used. Grant GetSecretValue on the specific ARN and KMS decrypt only when required. Use TLS, avoid logging secret values, cache with a bounded lifetime and refresh after rotation. Handle access denied, throttling and missing secrets without exposing credentials in errors.

**30. How do you integrate SonarQube quality gates?**

Configure the SonarQube server, scanner and scoped analysis token in CI. Run tests and generate coverage reports before analysis. In Jenkins use withSonarQubeEnv and then `timeout(time: 10, unit: 'MINUTES') { waitForQualityGate abortPipeline: true }` with a configured webhook. Block promotion when the gate fails; publish the analysis link and remediate the relevant new-code issues. Check task IDs, webhook delivery and scanner configuration if the gate hangs. Use reviewed exceptions with expiry rather than silently bypassing failures.

**31. How do you configure code coverage thresholds?**

Generate coverage with the language-specific test tool and enforce a threshold in CI. For Python, `pytest --cov=app --cov-report=xml --cov-fail-under=80` fails below the chosen threshold. For Java use JaCoCo verification rules and import the XML report into SonarQube. Define line and branch coverage separately where useful and prioritize new-code coverage to improve legacy projects incrementally. Verify exclusions are justified; coverage measures execution, not assertion quality or absence of defects.

**32. How do you integrate SonarQube and Snyk into Azure Pipelines?**

Use an authorized SonarQube service connection and the appropriate Prepare, Analyze and Publish tasks for the project's scanner mode. Run tests and produce coverage before analysis. Configure a Snyk service connection or scoped token and run dependency, code or container scans appropriate to the artifact. Enforce failure policies explicitly: publishing a SonarQube result alone may not block deployment, so require the quality gate through a supported check or verified API integration. Pin task versions, protect credentials and publish findings without leaking secrets.

**33. How do you interpret and remediate SonarQube code smells and vulnerabilities?**

Distinguish maintainability issues (code smells), reliability defects and security vulnerabilities or hotspots according to the configured SonarQube version and mode. Inspect the rule, affected code path, severity and exploitability. Fix root causes such as unsafe input handling or duplicated complex logic, add regression tests and rerun analysis. Review security hotspots in context rather than treating every hotspot as a confirmed vulnerability. Document justified false positives or accepted risks with approval and expiry; avoid disabling entire rule categories to pass a gate.

**34. How do you scan application source code for vulnerabilities?**

Use SAST tools such as CodeQL, Semgrep or SonarQube security analysis to inspect source code without executing it. Add software composition analysis for vulnerable dependencies, secret scanning for exposed credentials and IaC scanning for misconfiguration. Run fast checks on pull requests and deeper scans on protected branches. Triage by exploitability, exposure and severity, assign owners, fix and retest. Complement static analysis with authorized DAST and manual review because no scanner detects every vulnerability.

**35. Compare code quality and code coverage and explain SonarQube default quality gates.**

Code quality includes maintainability, reliability, security and readability; coverage measures which code is exercised by tests. A high-coverage project can still have poor assertions or vulnerabilities. SonarQube's built-in Sonar way gate generally emphasizes new-code ratings/issues, reviewed security hotspots, coverage and duplication; exact conditions depend on version and configuration. Inspect the actual project gate rather than assuming universal thresholds. Combine coverage with meaningful tests, review and security analysis.

**36. How do you harden Docker containers and images?**

Use a minimal supported base pinned by digest, multi-stage builds, non-root USER, and only necessary packages. Keep secrets out of layers using BuildKit secret mounts. At runtime drop capabilities, avoid privileged mode and host socket mounts, set resource limits and use a read-only root filesystem where compatible. Apply seccomp and mandatory access controls, scan and sign images, and enforce approved registries. Example: `docker run --read-only --cap-drop=ALL --security-opt=no-new-privileges --tmpfs /tmp IMAGE` after testing application write requirements.

**37. How do you remediate vulnerabilities found in Docker images?**

Identify the vulnerable package, installed version, fixed version and whether it is reachable in the deployed workload. Update the base image or dependency lockfile, rebuild from reviewed source and scan the resulting immutable digest. Test compatibility and deploy through staged rollout. If no fix exists, remove the dependency or apply documented compensating controls and time-limited risk acceptance. Do not patch running containers as the durable solution; replace them with rebuilt images. Track affected deployments and verify remediation after rollout.

**38. How do you assess the security of third-party GitHub Actions before using them?**

Review the action's source, publisher, maintenance history, dependencies and requested permissions. Pin to a reviewed full commit SHA rather than a mutable tag, and use minimal workflow permissions such as contents: read. Avoid exposing secrets to untrusted pull-request code, especially with pull_request_target. Restrict allowed actions at organization level, use Dependabot or equivalent to review updates, and isolate self-hosted runners. Treat an action as executable third-party code, not merely configuration.

**39. How do you verify Docker image and artifact integrity?**

Use SHA-256 digests to identify exact content and signatures to authenticate provenance. For example, verify an OCI image with Cosign using an approved public key or keyless identity and issuer constraints; deploy the verified digest rather than a mutable tag. Generate and verify attestations for build provenance and SBOMs where required. Store artifacts in access-controlled registries with immutability and audit logs. A checksum alone is insufficient if an attacker can replace both the artifact and checksum.

**40. What are the tradeoffs of running SonarQube on pull requests versus every push?**

PR analysis provides early feedback and focuses on proposed changes, reducing wasted compute and preventing regressions before merge. Analysis on every push provides broader branch visibility but can duplicate work and increase queue time. A practical policy is PR analysis for merge gates, protected-branch analysis after merge, and scheduled deeper scans. Cancel superseded runs where safe. Check SonarQube edition support for branch and PR analysis and ensure required checks cannot be bypassed.

**41. How do you respond to a request to remove a slow code quality gate?**

Measure the gate's duration and identify whether scanner execution, queueing, test generation or webhook waiting is responsible. Optimize caching, parallelize independent checks and cancel superseded builds. Preserve mandatory security and compliance gates; move only non-blocking checks off the critical path with policy approval. If a temporary exception is necessary, document risk, scope, compensating controls, approver and expiry. Compare before/after pipeline latency and defect escape rates rather than removing the gate solely for speed.

**42. How do you enforce least privilege for CloudFormation and Terraform execution identities?**

Use separate deployment roles per environment and stack, with narrowly scoped resource ARNs, actions and conditions. CloudFormation can assume a service role; restrict who can pass that role using iam:PassRole and restrict stack operations because subsequent stack operators can indirectly use its permissions. Terraform uses provider credentials, preferably short-lived federation, with separate state-backend permissions. Review plans/change sets, use permissions boundaries and SCPs as guardrails, and use CloudTrail and IAM Access Analyzer to refine permissions. Avoid granting broad IAM creation privileges without boundaries.

**43. Which code validations should run before a commit and which should run in CI after a commit?**

Before commit, run fast formatting, linting, secret detection and focused unit tests using pre-commit hooks. After commit, enforce authoritative checks in CI: full tests, SAST, dependency and license scanning, IaC policy, container scanning and artifact signing. Example: pre-commit run --all-files and terraform fmt -check -recursive locally; CI runs terraform validate and policy checks against a saved plan. Local hooks can be bypassed, so protected branches must require CI checks. Run periodic rescans for newly disclosed vulnerabilities.

**44. How do you maintain patched and vulnerability-scanned base images?**

Maintain approved base images in a controlled registry, pin versions or digests, and rebuild regularly from patched upstream releases. Scan with Trivy or registry scanning, generate SBOMs and sign approved digests. Use automated dependency-update PRs and test application compatibility before promotion. Rebuild downstream applications when base images change; patching a registry tag does not patch running containers. Track deployed digests, vulnerability exceptions and end-of-life distributions. Remove old images only after checking rollback retention.

**45. How do you enforce admission policies allowing only authorized container images?**

Use admission control such as Kyverno, Gatekeeper or a validating admission policy to restrict registries and require digest-pinned images; use a signature-verification controller to verify trusted signing identities and attestations. Apply checks to Pods, including init and ephemeral containers, and test controller-generated workloads. Start in audit mode, then enforce after remediation. Protect policy administration and define tightly scoped exceptions. Registry allowlists alone do not prove image integrity; verify signatures and provenance as well.

**46. What is JFrog Xray and how does it scan artifacts for vulnerabilities?**

JFrog Xray analyzes artifacts and their dependency graphs in the JFrog platform, identifying known vulnerabilities and license-policy violations. Configure watches and policies for repositories, builds or release bundles, and integrate scanning with CI to block disallowed artifacts. Investigate affected components, dependency paths and available fixes, then rebuild and promote a corrected artifact. Rescan existing artifacts as vulnerability intelligence changes. Xray findings are risk inputs, not proof that an application is exploitable or secure.

**47. How do you identify, remediate and patch vulnerabilities on EC2 instances?**

Inventory EC2 instances using Systems Manager and assess vulnerabilities with Amazon Inspector or an approved scanner. Prioritize internet-facing and exploitable findings, verify package versions and vendor advisories, and test patches in staging. Use Systems Manager Patch Manager maintenance windows or replace instances with patched immutable AMIs. Drain traffic and preserve rollback capability before disruptive updates. Verify patch compliance, rescan and check application health. Record exceptions with owners and expiry; do not rely on security groups as a substitute for patching.

**48. What are CVEs, and which tools identify and remediate them? Describe production CVEs you remediated and name five tools.**

A CVE is a public identifier for a disclosed vulnerability, not a severity score. Five useful tools are Amazon Inspector, Trivy, Grype, Snyk and Nessus; their coverage differs. Prioritize by exploitability, exposure, asset criticality and available fixes, not CVSS alone. Example interview scenario: a scanner identifies a vulnerable library in a Java image; update the dependency, rebuild, test, rescan and deploy the corrected digest. Confirm the vulnerable version is absent from running workloads. Describe this as a hypothetical or lab unless you actually remediated it in production.

**49. What is a web application firewall and how does it protect applications? Source also mentions AAF (Application Access Firewall); terminology unclear.**

A WAF inspects HTTP(S) requests at the application layer and applies rules for patterns such as SQL injection, cross-site scripting, malicious bots and excessive request rates. AWS WAF can protect supported resources such as ALB, CloudFront and API Gateway. Start managed rules in count mode, examine sampled requests and logs, tune false positives and then enforce. WAF complements secure application code, authentication and network controls. AAF is not a universally standardized firewall term; clarify the product or meaning with the interviewer.

**50. How do you harden an AWS load balancer and customize WAF rules?**

Use an HTTPS listener with ACM certificates and an approved TLS security policy, redirect HTTP where appropriate, and restrict target security groups to traffic from the ALB security group. Attach AWS WAF with managed rules, scoped custom rules and rate-based controls. Test custom rules in Count mode and review WAF logs before blocking. Enable ALB access logs, monitoring and appropriate deletion protection. For internal services use an internal load balancer. AWS WAF integrates with ALB, not directly with NLB; select controls appropriate to the load balancer type.

**51. How do you disable direct SSH root login securely? Specify the SSH configuration file and path.**

Edit /etc/ssh/sshd_config or an applicable file under /etc/ssh/sshd_config.d/ and set PermitRootLogin no. Ensure a separate authorized administrator account with working SSH keys and sudo exists first. Run sudo sshd -t to validate syntax and sudo sshd -T to inspect effective settings; reload the appropriate ssh or sshd service. Keep the existing session open and test a new login before disconnecting. Consider disabling password authentication after confirming key access, and prefer Systems Manager Session Manager where feasible.

**52. How do you protect sensitive information stored in S3?**

Enable S3 Block Public Access, bucket-owner-enforced Object Ownership, least-privilege IAM and bucket policies, and encryption at rest with SSE-KMS where key control is required. Deny insecure transport using aws:SecureTransport and scope KMS permissions separately. Use VPC endpoints and endpoint policies where appropriate, versioning and Object Lock for retention requirements. Enable CloudTrail data events selectively for sensitive buckets, monitor access and use Macie to discover sensitive data. Test authorized and unauthorized access; encryption alone does not prevent authorized data exfiltration.

**53. How do you secure Spring Boot Actuator endpoints?**

Expose only necessary Actuator endpoints, typically health and info, and avoid publicly exposing env, heapdump, configprops or shutdown. Configure management.endpoints.web.exposure.include=health,info and restrict health details. Use Spring Security authorization for management endpoints and a private management listener or network boundary where appropriate. Verify both application and management security filter chains; a separate port is not authentication. Monitor access and ensure secrets are not returned by custom endpoints.

**54. How do you secure AWS Lambda functions?**

Use a least-privilege execution role, separate invocation permissions, encrypted environment variables and Secrets Manager for sensitive values. Validate inputs and authorize callers, pin dependencies, scan deployment packages and use code signing where supported. Configure VPC access only when needed for private dependencies, restrict egress and use private endpoints where practical. Set timeouts, concurrency limits and CloudWatch alarms. Review resource policies for unintended public invocation and use versions/aliases for controlled deployment and rollback.

**55. Compare an Azure firewall and a network security group.**

Azure Firewall is a managed centralized stateful network security service supporting network and application rules, NAT and additional features depending on tier. An NSG filters inbound and outbound traffic at subnet or NIC scope using stateful layer 3/4 rules. Use NSGs for workload segmentation and Azure Firewall for centralized transit and egress inspection. Route traffic through the firewall with appropriate user-defined routes and avoid asymmetric routing. Review effective security rules and flow logs when troubleshooting.

**56. What is CORS and how do you securely enable cross-origin application requests?**

CORS is a browser mechanism governing whether scripts from one origin may read responses from another origin. Configure explicit allowed origins, methods and headers; handle OPTIONS preflight requests and use Vary: Origin for dynamic origin responses. Do not combine wildcard origins with credentialed requests. Validate origins against an exact allowlist, not substring matching. CORS is not authentication or CSRF protection; enforce authorization server-side and use appropriate cookie and CSRF controls. Test allowed and disallowed origins with browser developer tools.

**57. Compare Azure managed identities and service principals.**

A service principal is an application identity in Microsoft Entra ID that can authenticate using certificates, secrets or federation. A managed identity is a special service principal whose credential lifecycle Azure manages. System-assigned identities follow a resource lifecycle; user-assigned identities can be reused across resources. Prefer managed identity for supported Azure workloads and workload federation for external CI. Assign narrowly scoped Azure RBAC roles and distinguish management-plane permissions from data-plane permissions. Avoid long-lived client secrets where possible.

**58. How do you grant only one AKS workload access to an Azure storage account?**

Enable AKS OIDC issuer and workload identity. Create a dedicated user-assigned managed identity, federate it to the exact Kubernetes service account subject system:serviceaccount:NAMESPACE:NAME and grant Storage Blob Data Reader or Contributor at the required container scope. Annotate the service account with azure.workload.identity/client-id and label the pod azure.workload.identity/use: 'true'. Use Azure Identity SDK DefaultAzureCredential. Restrict who can create pods using that service account and configure storage private endpoints/firewall if needed. Verify access from the intended pod and denial from another identity.

**59. How do you contain and investigate a compromised EC2 instance?**

Declare an incident and isolate the instance using a quarantine security group or other approved containment controls while preserving forensic access. Existing tracked connections may persist, so validate containment. Preserve EBS snapshots, relevant logs and volatile evidence using authorized forensic procedures; avoid rebooting or terminating before evidence collection unless necessary to stop harm. Revoke or constrain compromised credentials, investigate CloudTrail, GuardDuty and network logs, and identify lateral movement. Rebuild from a trusted patched AMI, rotate secrets and validate recovery before restoring traffic.

**60. How do you protect data on production EC2 instances?**

Encrypt EBS volumes and snapshots with controlled KMS keys, enforce IMDSv2, use least-privilege instance roles and restrict administrative access through SSM or approved bastions. Patch operating systems, harden services and enable endpoint monitoring. Store application secrets in a managed secret store rather than user data or local plaintext. Use encrypted backups, test restores and restrict snapshot sharing. Protect data in transit with TLS and monitor access and configuration changes. Disk encryption does not protect data from a compromised running process.

**61. Compare S3 bucket policies and access control lists.**

Bucket policies are resource-based JSON IAM policies supporting principals, actions, resources and conditions. ACLs are older grants with limited permission types and less expressive controls. Prefer bucket-owner-enforced Object Ownership, which disables ACLs, and manage access using IAM and bucket policies. Review explicit denies, SCPs, Block Public Access and KMS policies when troubleshooting. Cross-account access generally requires appropriate authorization on both sides; do not enable public ACLs as a workaround.

**62. How do you authenticate Jenkins securely to a container registry?**

Use a dedicated short-lived identity for registry authentication. For ECR, run aws ecr get-login-password --region REGION | docker login --username AWS --password-stdin ACCOUNT.dkr.ecr.REGION.amazonaws.com using an agent IAM role. For other registries use scoped tokens from Jenkins Credentials or federation. Avoid Groovy interpolation, command tracing and plaintext passwords in arguments. Use isolated agents and a temporary DOCKER_CONFIG, clean up after the build and grant push access only to intended repositories. Verify registry hostname and token scope if authentication fails.

**63. How do you provide an external vendor access to an AWS-hosted dashboard without requiring their own AWS account?**

Provide application-level authentication using an identity provider such as Cognito or an ALB OIDC integration, with vendor users federated from their organization or invited into a controlled directory. Enforce MFA, dashboard-specific authorization, tenant isolation and expiry of access. For private dashboards consider a supported identity-aware access solution or VPN with scoped access. Do not create shared IAM users or expose an unauthenticated dashboard. If the dashboard is a specific AWS service, use its supported external-sharing mechanism and audit access.

**64. How do you restrict public access to standalone or GKE load balancers?**

For GKE use an internal load balancer or internal Gateway/Ingress when public access is unnecessary; configure private networking and appropriate firewall rules. For a public load balancer restrict permitted clients using supported source ranges, firewall policies or Cloud Armor depending on load balancer type. Require authentication and TLS; source IP filtering alone is insufficient. For standalone deployments bind private interfaces and restrict upstream firewalls. Verify actual frontend IP, backend exposure and health-check allowances, then test access from allowed and denied networks.

**65. How do you protect an API Gateway endpoint?**

Use TLS, authentication and authorization appropriate to the API type: JWT authorizers for supported HTTP APIs, Cognito or Lambda authorizers for REST APIs, or IAM SigV4 for trusted AWS clients. Validate issuer, audience, expiration and scopes; enforce object-level authorization in the backend. Configure throttling, request validation where supported, access logging with sensitive fields excluded, and AWS WAF on supported REST API stages or an appropriate upstream edge. API keys identify usage-plan consumers but are not authentication. For private REST APIs use interface VPC endpoints and restrictive resource policies. Test expired tokens, cross-tenant access and rate limits.

**66. How do you automate secure VM decommissioning and verify data sanitization?**

Inventory the VM, attached disks, snapshots, backups, identities and DNS records; obtain owner approval and check legal holds. Drain traffic, revoke credentials, remove monitoring and network access, then delete the VM and explicitly handle retained disks and snapshots according to retention policy. For cloud storage use provider-supported deletion and cryptographic erasure where appropriate; destroying a dedicated encryption key requires checking all dependent resources and recovery obligations. For physical media follow an approved sanitization standard such as NIST SP 800-88. Record resource IDs, deletion events, key status and exceptions. Verify absence through inventory APIs and audit logs rather than claiming physical overwrite of cloud media.

**67. How do you map an AWS IAM user to Kubernetes role-based access in EKS?**

Prefer federated roles rather than permanent IAM users. On EKS clusters with access entries enabled, create an entry for the principal and map it to a Kubernetes group:
```bash
aws eks create-access-entry --cluster-name demo --principal-arn arn:aws:iam::123456789012:role/Developer --kubernetes-groups app-readers
kubectl create role pod-reader --verb=get,list,watch --resource=pods -n app
kubectl create rolebinding app-readers --role=pod-reader --group=app-readers -n app
```
The same access-entry mechanism supports eligible IAM user ARNs, but roles are preferred. Legacy clusters may use aws-auth ConfigMap mappings; migrate carefully. Test with the actual assumed identity and kubectl auth can-i list pods -n app. IAM authentication and Kubernetes authorization are separate.

**68. What cloud security best practices do you follow?**

Apply defense in depth: federated identities and MFA, least privilege, short-lived workload credentials, private networking and narrowly scoped firewall rules, encryption in transit and at rest, managed secrets, hardened images and patching. Enforce infrastructure policy through IaC review and organization guardrails. Enable centralized audit logs, vulnerability detection and alerting; maintain tested backups and incident response. In AWS, examples include IAM Identity Center, SCPs, CloudTrail, Config, GuardDuty and Security Hub. Track measurable controls such as public exposure, credential age, patch SLA and restore success. Adapt controls to workload classification rather than treating a checklist as proof of security.

**69. Have you deployed a security application on Kubernetes? Describe it.**

A suitable hands-on example is deploying Falco to a test Kubernetes cluster using its official Helm chart. Review chart values, driver compatibility and required privileges, install into a dedicated namespace, and forward alerts to a controlled monitoring destination. Verify pods and logs with kubectl get pods -n falco and kubectl logs -n falco -l app.kubernetes.io/name=falco --tail=50 (adjust labels to the release). Generate a benign authorized test event matching a rule, validate alert delivery and tune false positives. Restrict access to security telemetry and review resource overhead. In an interview distinguish this lab design from actual production experience; do not claim deployment experience you do not have.

**70. What capabilities does an IAM role attached to EC2 grant, and how do you inspect its effective permissions?**

An EC2 instance profile exposes temporary credentials for its associated IAM role through the instance metadata service. Applications using the AWS SDK default credential chain can call permitted AWS APIs without static keys. Require IMDSv2 and restrict metadata access from untrusted workloads. Inspect the instance profile and role using aws ec2 describe-instances, aws iam get-instance-profile, aws iam list-attached-role-policies and aws iam list-role-policies. Effective access also depends on resource policies, permission boundaries, SCPs, session policies and explicit denies. Use aws sts get-caller-identity on the instance to confirm identity and IAM simulation plus authorized test calls to validate access; simulation is not a complete substitute for real authorization evaluation.

### Advanced

**1. How do you implement identity federation? Include Azure AD and AWS IAM federation.**

Federation exchanges trusted identity assertions for temporary access. For workforce access, configure Microsoft Entra ID as a SAML identity provider for AWS IAM Identity Center, assign users/groups to permission sets and provision identities through supported SCIM integration. Users authenticate with Entra MFA and obtain temporary AWS role credentials. For workloads use OIDC federation with a narrowly scoped trust policy validating issuer, audience and subject. In Azure, configure an app registration or managed identity federated credential and assign least-privilege Azure RBAC. Test token claims, role assignment and expiration; avoid broad wildcard trust and maintain emergency access procedures.

**2. How do you secure AKS and integrate Microsoft Entra ID authentication?**

Enable managed Microsoft Entra integration for AKS and choose Azure RBAC for Kubernetes authorization or native Kubernetes RBAC as appropriate. Assign groups scoped permissions, disable local accounts where feasible, and use kubelogin for supported client authentication. Use private API endpoints or restricted authorized IP ranges, network policies, workload identity, Key Vault CSI integration, approved images and Azure Policy. Enable audit/diagnostic logs and Defender capabilities as appropriate. Verify access using az aks get-credentials and kubectl auth can-i under the intended identity. Separate cluster administration from workload deployment and regularly review role assignments.

**3. Compare long-lived IAM user credentials, GitHub Actions OIDC roles and Terraform workload identity federation.**

Long-lived IAM access keys persist until revoked and create storage, rotation and leakage risks. GitHub Actions OIDC obtains a signed job identity token and exchanges it through AWS STS for temporary role credentials; restrict trust to the intended repository, branch or protected environment and audience sts.amazonaws.com. Terraform workload federation similarly exchanges a trusted runner identity for short-lived cloud credentials, for example HCP Terraform dynamic provider credentials or an OIDC-enabled CI runner. Terraform itself is not an identity provider. Scope plan/apply roles separately, avoid credentials in state or logs, and test trust-policy conditions and token expiry.

**4. How do you enforce tenant isolation at the API layer in a multi-tenant application?**

Derive tenant identity from a verified authentication token or server-side membership lookup, not an arbitrary client-supplied header. Enforce tenant authorization on every object access and operation, including list, export and background jobs. Scope database queries by tenant and consider row-level security or separate databases for stronger isolation. Include tenant identity in cache keys, queues and audit records. Use deny-by-default policies and automated cross-tenant tests, including attempts to access another tenant's object ID. Rate-limit per tenant and prevent sensitive information in errors. Gateway authentication alone cannot enforce backend object ownership.

**5. How do AKS workloads consume Azure Key Vault secrets and handle secret rotation?**

Enable AKS OIDC issuer and workload identity, create a managed identity with a federated credential bound to the exact service-account subject, and grant Key Vault Secrets User at the narrowest practical scope. Configure the Secrets Store CSI Driver and Azure provider with a SecretProviderClass referencing the vault and identity. Mount secrets as files; enable supported rotation polling. Applications must reload changed files, while environment variables sourced from synchronized Kubernetes Secrets generally require pod restart. Test rotation, permission denial and vault connectivity; avoid storing secret values in manifests or Terraform state.

**6. How do you privately integrate a MySQL workload with Azure Key Vault without public traffic?**

Use a private endpoint for Key Vault, disable public network access when supported by the design, and link the private DNS zone privatelink.vaultcore.azure.net to the workload VNet. Run the MySQL-consuming application in a connected subnet and authenticate to Key Vault using managed identity or AKS workload identity. Retrieve database credentials through SDK or CSI integration; MySQL itself does not automatically retrieve arbitrary vault secrets. Use private database connectivity and TLS. Verify DNS resolves the vault hostname to its private IP from the workload, then test authorized retrieval and denied public access. Check routing, DNS forwarding and RBAC if retrieval fails.

**7. How do you respond when a developer accidentally commits AWS credentials to Git? How do you detect and remediate hardcoded passwords committed to a repository through CI security controls?**

Treat committed credentials as compromised even if the repository is private. Immediately disable or revoke the exposed key, issue replacement credentials only where necessary, and investigate CloudTrail and other relevant logs for misuse. Preserve incident evidence and notify the security owner. Remove the secret from current code and coordinate history cleanup with git-filter-repo or an approved process; history rewriting does not revoke copies in forks or caches. Enable secret scanning, push protection and pre-commit/CI scanning such as Gitleaks. Block verified secret findings, use short-lived federation and a secret manager, and document remediation. Never print the detected secret in CI output.

**8. How do you rotate Azure Key Vault secrets and PFX certificates used by Application Gateway and AKS ingress?**

Create a new secret or certificate version in Key Vault and validate it before retiring the old version. For Application Gateway v2 use a supported user-assigned managed identity and a versionless Key Vault secret URI for the TLS certificate; ensure network access and secret-read permissions. Application Gateway periodically checks for newer versions. For AKS ingress use a supported CSI or certificate synchronization mechanism and confirm the ingress controller reloads the updated TLS secret. Validate certificate chain, SAN, expiry and served certificate using openssl s_client against the approved endpoint. Keep overlap for rollback and monitor expiry. Rotation behavior depends on the ingress implementation.

**9. How do you implement dynamic secret rotation in Azure DevOps pipelines?**

Use Azure DevOps service connections with workload identity federation rather than stored client secrets. Link a Key Vault-backed variable group or retrieve required secrets at runtime with AzureKeyVault@2 using a scoped service connection. Rotate the secret in Key Vault through an approved automation workflow, update dependent systems with overlap where possible, and validate the next pipeline run. Avoid pinning old secret versions unless explicitly required. Never echo secret variables; restrict variable-group and pipeline permissions. For truly dynamic database credentials use a supported broker with short TTL and revoke after use; Key Vault retrieval alone does not generate dynamic credentials.

**10. How do you respond when credentials appear in CI/CD pipeline logs?**

Stop affected jobs and restrict access to exposed logs. Revoke or rotate the credential immediately, investigate its use and identify all copies in artifacts, log aggregation, notifications and caches. Preserve necessary forensic evidence under restricted access before sanitizing logs according to policy. Correct the pipeline using credential bindings, secret variables, workload federation and disabled shell tracing around sensitive operations. Avoid passing secrets in command-line arguments or interpolated strings. Test with a dummy secret and verify masking and downstream log handling. Masking cannot guarantee protection against transformed or deliberately printed secrets.

**11. How do you troubleshoot secret retrieval when a pod hosting Vault is unavailable?**

Determine whether Vault is unavailable or only one pod has failed. Check kubectl get pods, describe pod, service endpoints, PVC health and Vault status from an authorized client. In an HA deployment verify active/standby status, storage quorum and seal state; restore failed replicas using the documented recovery procedure. Check DNS, TLS, Kubernetes auth configuration and token leases. Applications should retry with bounded backoff and handle expired credentials safely. Do not bypass authentication or expose cached secrets. For single-node Vault restore from a tested backup if necessary; design HA, auto-unseal with scoped KMS permissions and regular recovery drills.

**12. How do you design an end-to-end DevSecOps pipeline? How do you integrate security checks into CI pipelines? Include fintech PCI-DSS and security tool integrations.**

Design a pipeline with protected PRs, code review, secret scanning, SAST, dependency/SCA scanning, unit tests, IaC policy checks, container scanning, SBOM generation and artifact signing. Publish immutable artifacts only after required gates; deploy through approved GitOps or scoped release identities. Run DAST against authorized staging endpoints, enforce admission policies and monitor runtime threats. For PCI DSS scope the cardholder-data environment, segregate duties, protect audit evidence, enforce access controls and track vulnerability remediation under applicable requirements. Example tools: Gitleaks, SonarQube, Trivy, Checkov, Cosign and OPA/Kyverno. Define exception owners and expiry; passing tools does not itself certify compliance.

**13. How do you scan container images throughout CI/CD?**

Scan dependencies and base images during development, then scan the final built image in CI before publishing. Example: trivy image --severity HIGH,CRITICAL --exit-code 1 app:commit-sha. Generate an SBOM, sign the approved digest and enable registry rescanning to detect newly disclosed CVEs. Enforce admission policies for approved registries/signatures and monitor running workloads. Define severity, exploitability, fix availability and time-bound exceptions rather than ignoring all unfixed findings. Rebuild from patched bases and redeploy immutable digests; verify the deployed digest matches the scanned artifact.

**14. How do you sign Helm charts?**

For packaged Helm charts use provenance signing with a protected OpenPGP signing key:
```bash
helm package ./mychart --sign --key 'Release Signing Key' --keyring /secure/signing-keyring.gpg
helm verify mychart-1.0.0.tgz --keyring /trusted/public-keyring.gpg
```
This creates a .prov file that must accompany the chart. Keyring format and signing configuration depend on Helm/GPG versions. For OCI charts consider an OCI-compatible signing and verification workflow such as Cosign where supported. Protect signing keys in CI, distribute trusted public keys independently, pin chart digests and enforce verification before deployment. Signing a chart does not automatically sign its referenced container images.

**15. How do you enforce infrastructure security policy to prevent Terraform from applying an unrestricted security group rule?**

Run Terraform plan in CI, export JSON with terraform show -json tfplan, and evaluate policy using OPA/Conftest, Sentinel or a supported IaC scanner. Deny ingress from 0.0.0.0/0 or ::/0 for prohibited ports such as SSH and RDP, including standalone security-group rule resources and inline rules. Account for unknown plan values and require review of exceptions. Apply only the approved saved plan using a restricted deployment role. Add preventive cloud guardrails where supported and AWS Config detection for out-of-band changes. Test both compliant and violating plans; protect plan files because they may contain sensitive values.

**16. How do you enforce Azure tag and location policies using Terraform at scale?**

Define Azure Policy initiatives for required tags and allowed locations, assign them at management-group or subscription scope through Terraform azurerm_policy_assignment resource variants appropriate to the scope, and use deny for prohibited locations. Use modify or append effects for supported tag scenarios, with a managed identity and remediation tasks for existing resources where required. Roll out in audit mode first, assess exceptions and then enforce. Store policy definitions and assignments in version control, use least-privilege deployment identities and monitor compliance. Terraform tags alone do not prevent resources created outside Terraform.

**17. How do you harden Kubernetes control plane components?**

For self-managed Kubernetes restrict API server exposure, enforce TLS and strong authentication, disable anonymous access where appropriate, use RBAC and Node authorization, enable audit logging and encrypt sensitive etcd data at rest. Restrict etcd network access and require mutual TLS; secure scheduler/controller-manager endpoints and kubelet authentication. Protect control-plane certificates and backups, patch supported versions and review CIS benchmark findings. For EKS/AKS/GKE the provider manages many control-plane settings; focus on supported endpoint, logging, identity and encryption controls. Test changes in staging to avoid locking out administrators.

**18. How do you implement runtime threat detection using Falco or Sysdig?**

Deploy Falco or a supported Sysdig runtime sensor using an approved configuration, with only required privileges and compatible kernel/eBPF support. Define rules for suspicious shell execution, unexpected sensitive-file access and abnormal process/network behavior. Route structured alerts to SIEM with workload identity and namespace metadata, tune expected activity and test using benign authorized events. Monitor sensor coverage and dropped events. Runtime alerts are detective controls; integrate incident triage, workload isolation and evidence preservation through approved response procedures. Avoid automatic destructive actions based on a single noisy rule.

**19. How do you enforce GDPR, HIPAA or PCI-DSS compliance in CI/CD?**

Translate applicable legal and contractual obligations into scoped controls with compliance owners. GDPR emphasizes lawful processing, minimization and privacy safeguards; HIPAA requires applicable administrative, physical and technical safeguards; PCI DSS specifies controls for payment-account data environments. In CI/CD enforce reviewed changes, least privilege, secret handling, vulnerability gates, encryption configuration and audit evidence. Use synthetic test data rather than regulated production data. Track exceptions, retention and access reviews; maintain required agreements and incident procedures. Automated checks support compliance but cannot establish legal compliance or certification on their own.

**20. How do you secure a publicly exposed API in an on-premises environment?**

Place a reverse proxy or API gateway in a DMZ and keep application servers and databases on restricted networks. Terminate TLS with approved certificates, re-encrypt upstream traffic, enforce OAuth 2.0/OIDC access tokens with issuer, audience and expiry validation, and authorize each resource operation. Apply WAF rules, request size limits, schema validation, per-client quotas and rate limits. Restrict backend access to gateway identities and necessary ports. Centralize sanitized access logs and alerts; test authentication, object-level authorization and certificate renewal. Use upstream DDoS protection through the ISP or a suitable edge provider because a local firewall cannot prevent saturation of the internet link.

**21. How do you secure multiple microservices and their backend API communications?**

Assign each service a distinct workload identity and use short-lived credentials or mutual TLS for service authentication. Enforce authorization at the receiving service, including tenant and resource ownership checks; do not trust a request merely because it originates internally. Use default-deny network policies with explicit service dependencies, restrict egress, and isolate databases by service identity. Validate request schemas and propagate trace IDs without leaking tokens. Rotate certificates automatically, monitor denied requests and test service-to-service access from an unauthorized workload. A gateway protects external traffic but does not replace east-west authorization.

**22. How do you protect a cloud web application against OWASP Top 10 risks?**

Use OWASP Top 10 as a risk framework, not a WAF rule checklist. Address broken access control with server-side object and role checks; injection with parameterized queries and validation; cryptographic failures with TLS, managed keys and data minimization; insecure design with threat modeling; misconfiguration with hardened IaC; vulnerable components with SCA and patching; authentication failures with MFA and secure session handling; integrity failures with signed artifacts and protected CI; logging failures with centralized alerts; and SSRF with destination allowlists and restricted egress. Map controls to the applicable OWASP edition and API-specific risks. Add managed WAF and DDoS protection as defense in depth, then verify with authorized security testing and remediation tracking.

**23. Do security groups, WAF and DDoS protection alone stop malicious bots? What additional controls are needed?**

No. Security groups filter network traffic, WAF inspects application requests, and DDoS protection primarily addresses availability attacks. Bots can use valid HTTPS requests and distributed addresses. Add managed bot detection, per-account and per-endpoint rate limits, risk-based challenges, credential-stuffing detection, MFA, breached-password controls and behavioral anomaly monitoring. Protect expensive endpoints with quotas and caching. Tune against legitimate automation and accessibility needs, monitor false positives, and avoid relying exclusively on IP blocks or CAPTCHA. Verify that the origin cannot be reached directly to bypass edge controls.

**24. How do you mitigate a production application vulnerability when a permanent fix will take months? Include immediate production mitigation, a Python application with a six-month fix timeline, and applicable standards.**

Treat the vulnerability as a tracked risk with an accountable owner, severity, exploitability assessment and remediation deadline. Immediately restrict exposure, disable the vulnerable feature if feasible, apply vendor-supported mitigations, enforce gateway/WAF rules where effective, tighten workload privileges and increase detection. For a Python dependency requiring six months of migration, isolate the affected endpoint, consider a compatible patched dependency or supported backport, pin and scan dependencies, and test compensating controls against the actual vulnerable behavior. Use staged deployment and rollback. Document residual risk, formal time-limited exception approval and periodic review; escalate or suspend the service if residual risk is unacceptable. NIST SP 800-40 supports patch management planning; PCI DSS and other applicable requirements may impose deadlines that a six-month plan cannot override. Verify obligations with compliance owners; a WAF is not automatically an acceptable compensating control.

**25. How do you configure Azure Application Gateway with WAF for a sensitive banking application?**

Deploy Application Gateway WAF_v2 in a dedicated subnet with a WAF policy, HTTPS listener and approved certificate (for example from Key Vault using managed identity). Configure backend HTTPS with certificate validation, health probes and restricted backend network access. Enable managed rules in detection during controlled tuning, then prevention; scope exclusions narrowly and document them. Add custom rate limits or other supported rules as needed, restrict administrative access, and send access and firewall logs to Azure Monitor/SIEM with appropriate retention. Consider upstream DDoS protection and private backend endpoints where supported. Validate failover, certificate rotation, legitimate banking flows and blocked test requests before production. WAF does not replace application authorization or banking compliance controls.

**26. How do you contain and remediate malware in a client environment and rebuild securely?**

Activate the incident response plan and obtain authorization from the client. Isolate affected hosts using approved EDR or network controls while preserving evidence; avoid wiping systems before forensic requirements are assessed. Collect relevant logs, snapshots and indicators with chain of custody, determine scope and affected identities, revoke compromised sessions and rotate credentials from a clean system. Rebuild from trusted, patched images and verified backups rather than trusting a cleaned compromised host. Restore in a segmented environment, validate integrity and functionality, monitor for recurrence, and reconnect gradually. Coordinate legal, privacy and contractual notification obligations with incident leadership. Document root cause and improve preventive controls.

**27. How do you prevent unauthorized provisioning or misuse of AWS ML services?**

Use AWS Organizations SCPs to deny unapproved ML service actions or regions for member accounts, and IAM policies to grant only required SageMaker or other ML service operations. Restrict iam:PassRole to approved execution roles and services; constrain network access, instance types and resource tags where supported by service-specific condition keys. Use private endpoints, encryption, scoped S3 access and approved model/data sources. CloudTrail and EventBridge can detect unauthorized attempts or unexpected provisioning; AWS Budgets and quotas help manage cost but are not substitutes for authorization. Test policies in a sandbox and account for service-linked roles and management-account SCP limitations.

**28. How do you apply repository security policies programmatically using the Azure DevOps REST API?**

Use Azure DevOps Policy Configurations REST API with a scoped identity authorized to manage repository policies. Retrieve repository ID and available policy types, then create or update a policy configuration scoped to the exact repository and branch. Example endpoint: POST https://dev.azure.com/ORG/PROJECT/_apis/policy/configurations?api-version=7.1. Send JSON containing isEnabled, isBlocking, type.id and settings appropriate to the discovered policy type, including scope with repositoryId, refName (refs/heads/main) and matchKind (Exact) where applicable. Use GET to compare existing policies before writing, update by configuration ID to avoid duplicates, and verify effective branch policies. Protect credentials, log changes and test in a nonproduction repository. Restrict bypass permissions separately.

**29. How do you secure and audit an S3 bucket accidentally made public?**

Contain exposure by enabling S3 Block Public Access at bucket and account level as appropriate, removing unintended public policy/ACL grants and checking access points. Preserve policy and audit evidence before changes when feasible without delaying containment. Inspect IAM Access Analyzer, AWS Config history, CloudTrail management events and S3 data events or access logs if previously enabled. Determine which objects and time windows were exposed; absence of historical data logs does not prove no access occurred. Rotate exposed secrets, assess notification obligations and restore legitimate access through scoped roles or CloudFront OAC. Add preventive SCPs/configuration checks and alert on public-access changes. Verify using authorized access tests.

**30. How do you respond when a developer accidentally makes a private subnet public?**

First determine what changed: route-table association, internet gateway route, public IP assignment, security group or NACL. A route to an internet gateway alone does not make every instance internet-reachable. Preserve CloudTrail and AWS Config evidence, restrict unintended inbound access immediately, and restore the approved private route table or remove public addressing through a controlled change. Check NAT-dependent outbound connectivity and avoid disrupting legitimate workloads. Investigate exposure using available VPC Flow Logs, load balancer logs and host telemetry; rotate potentially compromised credentials. Reconcile Terraform state/configuration and add policy checks for private subnet routes, public IP assignment and ingress rules.

**31. How do you implement zero-trust Kubernetes networking without a service mesh?**

Use a CNI that actually enforces Kubernetes NetworkPolicy. Apply default-deny ingress and egress policies per namespace, then allow explicit flows using podSelector, namespaceSelector and ports. Permit required DNS to the cluster DNS service and necessary external destinations through controlled egress. Example default-deny policy: apiVersion networking.k8s.io/v1, kind NetworkPolicy, spec podSelector: {}, policyTypes: [Ingress, Egress], with no allow rules. Test both allowed and denied flows from representative pods before rollout. NetworkPolicy is generally L3/L4 and does not provide application identity, encryption or HTTP authorization; add application TLS, workload identity and resource-level authorization independently.

**32. What security policies should be implemented in a service mesh?**

Require mutual TLS between workloads with automated certificate rotation and enforce strict mode after compatibility testing. Define default-deny authorization policies based on authenticated service identity, namespace and permitted operations; apply ingress and egress restrictions and validate JWTs where appropriate. Limit control-plane administration with RBAC, secure trust roots and monitor certificate expiry. Configure rate limits and timeouts according to service needs, collect sanitized telemetry and audit policy changes. For Istio, PeerAuthentication STRICT and narrowly scoped AuthorizationPolicy resources are typical building blocks; verify semantics for the installed version and data plane. Test denied identities and permitted traffic, and retain Kubernetes network policies as complementary controls.
