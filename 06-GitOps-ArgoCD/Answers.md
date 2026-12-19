# GitOps and Argo CD — Answers

### Beginner

**1. What is the difference between desired state and actual state?**

Desired state is the configuration declared in Git; actual state is the live configuration reported by Kubernetes. For example, Git declares three replicas but an operator scales the Deployment to five. Argo CD compares the rendered manifests with live resources and reports OutOfSync. Synchronization applies the desired configuration, while Kubernetes controllers reconcile the workloads. Sync status and health are independent: a synchronized application may still have unhealthy pods.


### Intermediate

**1. How do you implement GitOps in a Kubernetes environment?**

Install Argo CD, connect a protected Git repository containing Kubernetes manifests, and create an Application specifying source repository, revision, path, destination cluster and namespace. CI builds, tests and scans an immutable container image and opens a PR updating its digest in Git. After approval, Argo CD renders and synchronizes the manifests. Start with manual synchronization and enable automated sync, self-heal and prune according to risk. Verify using `argocd app get my-app` and `kubectl rollout status deployment/my-app -n production`. Use AppProjects and scoped credentials to enforce boundaries.

**2. Compare push-based and pull-based GitOps deployment approaches.**

Push-based delivery requires CI to authenticate to the destination and execute commands such as `kubectl apply` or `helm upgrade`. Pull-based delivery uses a controller that retrieves desired configuration from Git and reconciles the destination. Pull separates CI from production cluster credentials and provides continuous drift detection. Push is often simpler for small deployments but requires separate drift controls. Both require protected branches, scoped identities, immutable artifacts and deployment validation.

**3. Explain Argo CD architecture and the responsibilities of its core components.**

The API server exposes UI, CLI and API access and enforces authentication and authorization. The repository server fetches Git and renders Helm, Kustomize or plain manifests. The application controller compares desired and live resources and executes sync operations. ApplicationSet generates Applications from templates and generators. Redis provides caching; optional Dex integrates identity providers. Inspect repo-server logs for rendering failures and application-controller logs for reconciliation failures. Destination cluster permissions should be scoped.

**4. Compare GitHub Actions and Argo CD and explain their complementary roles.**

GitHub Actions automates CI tasks such as testing, building, scanning and publishing images. Argo CD handles Kubernetes continuous delivery and drift detection. For example, Actions publishes an image to ECR and opens a PR updating the deployment image digest in a GitOps repository. Argo CD deploys the approved change. CI does not need production kubeconfig in this architecture, reducing credential exposure.

**5. How do you create a Kustomize configuration?**

Create a base containing deployment.yaml, service.yaml and kustomization.yaml listing resources. Create overlays/dev and overlays/prod, each with a kustomization.yaml referencing `../../base` under resources and defining environment-specific patches, namespace or images. Preview using `kubectl kustomize overlays/prod`. Set Argo CD source.path to the appropriate overlay. Avoid duplicating complete manifests and keep patches narrowly scoped.

**6. How do you manage multiple environments using Argo CD?**

Create separate Applications for development, staging and production with distinct namespaces, paths and destination clusters. Use AppProjects to restrict sources and destinations and ApplicationSet to generate applications from environment metadata. Promote the same tested image digest through approved Git PRs. Enable automatic sync in development and use protected branches or sync controls in production. Keep secrets isolated and monitor health and sync status separately.

**7. Compare Argo CD and Flux as GitOps controllers.**

Both are pull-based Kubernetes GitOps controllers. Argo CD provides an application-centric UI, Application CRDs, centralized visibility and multi-cluster management. Flux uses composable controllers and resources such as GitRepository, Kustomization and HelmRelease, with optional image automation controllers. Flux integrates naturally with Kubernetes-native workflows; Argo CD is attractive for teams needing centralized application visibility. Both support reconciliation and require careful RBAC and secret management. Choose based on operating model, fleet size and team skills.

**8. Describe your practical experience using Argo CD and Helm.**

For a practice project, package a Deployment and Service in a Helm chart, store chart and values in Git, and configure an Argo CD Application pointing to the chart. Update image values through a PR and verify synchronization. Argo CD uses Helm to render manifests rather than managing Helm releases through the usual Helm lifecycle. Preview with `helm template` and inspect rollout health. In an interview, describe only experience actually gained; distinguish a lab from production work.

**9. How does Argo CD's pull-based deployment mechanism work?**

Argo CD periodically refreshes Git revisions and can receive webhooks to accelerate refresh. The repository server renders the selected revision and the application controller compares it against live resources. When synchronization is requested or automated sync is enabled, the controller applies the desired manifests using destination Kubernetes API credentials. A webhook triggers refresh; it does not push manifests directly to Kubernetes.

**10. How does Argo CD detect configuration drift?**

The controller watches live Kubernetes objects and compares normalized live state against rendered Git manifests. Differences appear in the application diff and can set status to OutOfSync. Inspect with `argocd app diff my-app`. Enable self-heal to correct approved drift automatically. Configure ignoreDifferences narrowly for fields legitimately owned by another controller, such as HPA-managed replica counts, rather than suppressing all differences.

**11. What happens when auto-sync is disabled?**

Argo CD continues monitoring Git and live resources and reports OutOfSync when differences appear, but does not automatically deploy new desired revisions. An authorized operator can manually synchronize using the UI or `argocd app sync my-app`. Native Kubernetes controllers continue operating independently. Disabling auto-sync does not disable drift detection.

**12. What happens when someone manually changes the replica count?**

If Git declares three replicas and an operator manually scales to five, Argo CD normally detects the difference. With automated sync and self-heal enabled it can restore three replicas. Without self-heal the change may persist until another synchronization. When HPA owns replica counts, omit the replica field where appropriate or configure narrowly scoped ignore rules to prevent conflicting controllers.

**13. How do you implement rollback using GitOps?**

Prefer reverting the Git commit introducing a faulty image or configuration and let Argo CD synchronize the reverted desired state. Verify rollout, application health and service metrics. Argo CD also supports revision rollback, but automated sync must be considered and Git must ultimately reflect the intended state to prevent redeployment of the faulty revision. Database schema changes may require separate recovery plans.

**14. How do self-heal and prune work?**

Self-heal corrects live changes that diverge from Git when automated sync is configured. Prune deletes previously managed resources that are no longer declared in Git. Enable independently based on risk. Review deletion diffs, protect critical resources with appropriate sync options, enforce branch protection and maintain backups. Prune is not a backup mechanism.

**15. How do you integrate Jenkins with Argo CD?**

Jenkins checks out application code, runs tests and security scans, builds and publishes an immutable image, and updates the GitOps repository through an approved PR. Argo CD watches that repository and synchronizes the destination. Jenkins may query Argo CD health using a scoped token, but should not directly deploy to production in a pull-based model. Use Git webhooks for CI triggers and optional Argo CD refresh.


### Advanced

**1. If Git is the source of truth, why use Argo CD rather than deploying directly from CI with Helm or kubectl?**

Git records desired state but does not itself reconcile Kubernetes. Argo CD continuously compares Git and live state, provides drift and health visibility, supports controlled synchronization and separates CI from production deployment credentials. Direct CI deployment can work but needs additional drift detection, audit and recovery mechanisms. Argo CD introduces operational overhead, so assess governance and fleet complexity.

**2. How do you manage secrets securely without compromising GitOps workflows?**

Never commit plaintext or merely base64-encoded Kubernetes Secrets. Use External Secrets Operator with AWS Secrets Manager or Vault, Sealed Secrets, or SOPS with controlled decryption. Git stores references or encrypted ciphertext, while workload identity grants scoped access to the backend. Restrict access, rotate secrets and prevent decrypted values from appearing in CI logs or rendered artifacts. Verify secret readiness before dependent workloads start.

**3. How do you scope Argo CD deployments to selected workloads, clusters or regions without updating other destinations?**

Create separate Applications with explicit destination server, namespace and narrowly scoped source paths. ApplicationSet cluster generators select destinations using labels such as region or environment. AppProjects restrict allowed sources and destinations. Promote changes only to the intended overlay or revision and review shared configuration dependencies. Preview diffs and use staged rollout controls before wider promotion.

**4. How do you design GitOps for over 1000 clusters with drift detection, emergency hotfixes and controlled manual overrides?**

Partition the fleet by region, environment and trust boundary, using multiple Argo CD instances or controller shards to limit blast radius. Generate Applications from cluster labels using ApplicationSet and standardized templates. Promote immutable artifacts through rollout rings. Monitor reconciliation latency, queues, API rate limits, sync failures and health. Use scoped identities and protected branches. For emergencies, define audited break-glass access, temporarily suspend relevant reconciliation if necessary, record the hotfix in Git and restore self-heal after validation. Test disaster recovery and capacity regularly.

