# DevSecOps

### Beginner

1. What is a personal access token and how should it be secured?
2. Compare HTTP and HTTPS from a transport security perspective.
3. What is a web application firewall (WAF)?
4. What is SonarQube and why is it used?

### Intermediate

1. How have you used HashiCorp Vault for secrets management? How do you store and retrieve secrets in HashiCorp Vault, and what authentication methods and injectors are available?
2. How do you configure AWS IAM permissions for Kubernetes service accounts? How do you grant an EKS pod least-privilege access to an S3 bucket? How do you configure an EKS workload identity to access both S3 and Lambda with least privilege? Describe service account setup end to end and IAM role selection.
3. Compare IAM group policies, individual user policies, inline policies and managed policies.
4. What are IAM permissions boundaries and how do they restrict effective permissions?
5. What is an AWS IAM OIDC provider and how is it used for workload identity?
6. How do you integrate Okta for application identity and access management?
7. Compare IAM roles and policies and explain secure administrator onboarding.
8. How do you write a least-privilege IAM policy allowing only EC2 start and stop operations?
9. How do you identify IAM access keys unused for more than 90 days?
10. How do you audit and safely remediate overly permissive IAM inline policies?
11. Compare authentication and authorization.
12. How do you authenticate a Jenkins pipeline to AWS using a dedicated identity?
13. How does IAM evaluate conflicting explicit Allow and Deny statements?
14. How do you restrict an IAM user to only permitted EC2 and RDS operations?
15. How do you securely manage Kubernetes secrets? How do you encrypt Kubernetes Secrets at rest?
16. How do you securely access AWS Secrets Manager from EKS?
17. How do TLS certificates authenticate and secure communication between a client and server? Explain the TLS handshake.
18. Where should CI/CD credentials and application secrets be stored?
19. How do you pass AWS Secrets Manager secrets securely to a CI/CD pipeline?
20. How do you integrate Azure Key Vault with Jenkins or Azure Pipelines?
21. How do you manage AWS certificate renewal and respond to certificate expiration?
22. How do you issue and manage TLS certificates for multiple subdomains?
23. How do you configure Azure Key Vault access policies for CI/CD?
24. Compare AWS Secrets Manager and Systems Manager Parameter Store.
25. What are the different Kubernetes Secret types? Explain how to create a service-account token Secret when required.
26. How do you integrate CyberArk secrets management into a CI/CD pipeline?
27. What is AWS KMS and how is it used to protect cloud resources? Discuss experience with Secrets Manager as well as KMS.
28. How do you automate certificate request and conversion workflows involving CSR, CER and PFX files?
29. How do you retrieve AWS Secrets Manager secrets using Python and protect them with encryption and access controls?
30. How do you integrate SonarQube quality gates?
31. How do you configure code coverage thresholds?
32. How do you integrate SonarQube and Snyk into Azure Pipelines?
33. How do you interpret and remediate SonarQube code smells and vulnerabilities?
34. How do you scan application source code for vulnerabilities?
35. Compare code quality and code coverage and explain SonarQube default quality gates.
36. How do you harden Docker containers and images?
37. How do you remediate vulnerabilities found in Docker images?
38. How do you assess the security of third-party GitHub Actions before using them?
39. How do you verify Docker image and artifact integrity?
40. What are the tradeoffs of running SonarQube on pull requests versus every push?
41. How do you respond to a request to remove a slow code quality gate?
42. How do you enforce least privilege for CloudFormation and Terraform execution identities?
43. Which code validations should run before a commit and which should run in CI after a commit?
44. How do you maintain patched and vulnerability-scanned base images?
45. How do you enforce admission policies allowing only authorized container images?
46. What is JFrog Xray and how does it scan artifacts for vulnerabilities?
47. How do you identify, remediate and patch vulnerabilities on EC2 instances?
48. What are CVEs, and which tools identify and remediate them? Describe production CVEs you remediated and name five tools.
49. What is a web application firewall and how does it protect applications? Source also mentions AAF (Application Access Firewall); terminology unclear.
50. How do you harden an AWS load balancer and customize WAF rules?
51. How do you disable direct SSH root login securely? Specify the SSH configuration file and path.
52. How do you protect sensitive information stored in S3?
53. How do you secure Spring Boot Actuator endpoints?
54. How do you secure AWS Lambda functions?
55. Compare an Azure firewall and a network security group.
56. What is CORS and how do you securely enable cross-origin application requests?
57. Compare Azure managed identities and service principals.
58. How do you grant only one AKS workload access to an Azure storage account?
59. How do you contain and investigate a compromised EC2 instance?
60. How do you protect data on production EC2 instances?
61. Compare S3 bucket policies and access control lists.
62. How do you authenticate Jenkins securely to a container registry?
63. How do you provide an external vendor access to an AWS-hosted dashboard without requiring their own AWS account?
64. How do you restrict public access to standalone or GKE load balancers?
65. How do you protect an API Gateway endpoint?
66. How do you automate secure VM decommissioning and verify data sanitization?
67. How do you map an AWS IAM user to Kubernetes role-based access in EKS?
68. What cloud security best practices do you follow?
69. Have you deployed a security application on Kubernetes? Describe it.
70. What capabilities does an IAM role attached to EC2 grant, and how do you inspect its effective permissions?

### Advanced

1. How do you implement identity federation? Include Azure AD and AWS IAM federation.
2. How do you secure AKS and integrate Microsoft Entra ID authentication?
3. Compare long-lived IAM user credentials, GitHub Actions OIDC roles and Terraform workload identity federation.
4. How do you enforce tenant isolation at the API layer in a multi-tenant application?
5. How do AKS workloads consume Azure Key Vault secrets and handle secret rotation?
6. How do you privately integrate a MySQL workload with Azure Key Vault without public traffic?
7. How do you respond when a developer accidentally commits AWS credentials to Git? How do you detect and remediate hardcoded passwords committed to a repository through CI security controls?
8. How do you rotate Azure Key Vault secrets and PFX certificates used by Application Gateway and AKS ingress?
9. How do you implement dynamic secret rotation in Azure DevOps pipelines?
10. How do you respond when credentials appear in CI/CD pipeline logs?
11. How do you troubleshoot secret retrieval when a pod hosting Vault is unavailable?
12. How do you design an end-to-end DevSecOps pipeline? How do you integrate security checks into CI pipelines? Include fintech PCI-DSS and security tool integrations.
13. How do you scan container images throughout CI/CD?
14. How do you sign Helm charts?
15. How do you enforce infrastructure security policy to prevent Terraform from applying an unrestricted security group rule?
16. How do you enforce Azure tag and location policies using Terraform at scale?
17. How do you harden Kubernetes control plane components?
18. How do you implement runtime threat detection using Falco or Sysdig?
19. How do you enforce GDPR, HIPAA or PCI-DSS compliance in CI/CD?
20. How do you secure a publicly exposed API in an on-premises environment?
21. How do you secure multiple microservices and their backend API communications?
22. How do you protect a cloud web application against OWASP Top 10 risks?
23. Do security groups, WAF and DDoS protection alone stop malicious bots? What additional controls are needed?
24. How do you mitigate a production application vulnerability when a permanent fix will take months? Include immediate production mitigation, a Python application with a six-month fix timeline, and applicable standards.
25. How do you configure Azure Application Gateway with WAF for a sensitive banking application?
26. How do you contain and remediate malware in a client environment and rebuild securely?
27. How do you prevent unauthorized provisioning or misuse of AWS ML services?
28. How do you apply repository security policies programmatically using the Azure DevOps REST API?
29. How do you secure and audit an S3 bucket accidentally made public?
30. How do you respond when a developer accidentally makes a private subnet public?
31. How do you implement zero-trust Kubernetes networking without a service mesh?
32. What security policies should be implemented in a service mesh?
