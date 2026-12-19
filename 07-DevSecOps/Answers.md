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

> Coverage: 22 of 106 question groups. Remaining questions are pending.
