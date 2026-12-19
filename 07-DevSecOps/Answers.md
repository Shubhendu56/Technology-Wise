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

> Coverage: 68 of 106 question groups. Remaining questions are pending.
