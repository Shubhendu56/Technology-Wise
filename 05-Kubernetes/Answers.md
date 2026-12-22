# Kubernetes — Answers

### Beginner

**1. Explain Deployment, ReplicaSet, DaemonSet and StatefulSet. Compare a ReplicaSet and a Deployment. Explicitly compare ReplicaSet and DaemonSet. Explicitly compare DaemonSet and StatefulSet. Explicitly compare Deployment and StatefulSet. Define a Deployment. Name default DaemonSets in a typical cluster.**

A Deployment manages ReplicaSets and declarative rollouts for interchangeable pods. A ReplicaSet maintains a specified replica count; unlike a DaemonSet it does not guarantee one pod per eligible node. A DaemonSet runs node-local agents on eligible nodes, whereas a StatefulSet maintains stable ordinal identities and per-replica storage. Deployments suit stateless APIs; StatefulSets suit replicated databases requiring stable identities. Typical DaemonSets include kube-proxy (where used), CNI agents and log collectors; actual defaults depend on distribution. Inspect kubectl get deploy,rs,ds,sts -A.

**2. Compare PersistentVolumes and PersistentVolumeClaims.**

A PV represents provisioned storage with capacity, access modes and reclaim policy. A PVC requests storage in a namespace and binds to a compatible PV, often dynamically through a StorageClass. Pods reference the PVC rather than the underlying disk. Inspect kubectl get pv,pvc -A and describe the claim for binding events. Deleting a PVC can delete its underlying volume depending on reclaim policy; back up important data.

**3. Compare a pod and a container.**

A container is an isolated process environment running an image. A pod is Kubernetes' smallest scheduling unit and contains one or more containers sharing network namespace, IP and optionally volumes. Containers in one pod can communicate via localhost. Pods are scheduled and replaced as units; individual containers may restart independently. Use multiple containers only for tightly coupled functions.

**4. Compare a standalone Pod and a Deployment.**

A standalone Pod has no Deployment controller to recreate it after deletion or node failure. A Deployment declares replica count and pod template, manages ReplicaSets, replaces failed pods and supports rollout/rollback. Use standalone pods for limited debugging and Deployments for continuously available stateless services. kubectl rollout status deployment/web monitors a rollout.

**5. Explain Kubernetes control plane components. Explain worker components as well as control plane components and their uses. Explain controller manager responsibilities. Discuss creating clusters with Terraform.**

The API server authenticates and serves API requests; etcd stores cluster state; scheduler selects nodes; controller manager reconciles desired state; cloud controller manager integrates cloud resources where used. Workers run kubelet, CRI runtime and networking agents such as kube-proxy/CNI. Terraform can provision VPC, managed control plane, IAM and node groups, then configure add-ons in a separate stage. Verify kubectl get nodes and system pods; managed EKS hides control-plane hosts.

**6. Compare ClusterRole and ClusterRoleBinding.**

ClusterRole defines permissions at cluster scope or reusable permissions for namespaced resources. ClusterRoleBinding grants those permissions to subjects cluster-wide; RoleBinding can grant a ClusterRole's namespaced permissions within one namespace. Neither role grants anything until bound. Use kubectl auth can-i list pods --as=system:serviceaccount:dev:reader -n dev to verify. Avoid wildcard permissions.

**7. Compare labels and annotations.**

Labels are indexed key/value identifiers used for selectors, scheduling and grouping, e.g. app=web. Annotations store non-identifying metadata such as controller configuration or build information and are not ordinary label selectors. Use kubectl get pods -l app=web and kubectl annotate pod NAME example.com/build=123. Do not put secrets in either.

**8. Explain Kubernetes Service types.**

ClusterIP provides internal virtual IP access; NodePort exposes a port on nodes; LoadBalancer requests an external/internal load balancer through an implementation; ExternalName returns a DNS alias. Headless Services use clusterIP: None for direct endpoint discovery. Select according to access needs; use Ingress/Gateway for HTTP routing and restrict external exposure.

**9. What are Kubernetes namespaces? Describe the namespace count in your project.**

Namespaces scope names and many resources, RBAC, quotas and policies within a cluster. They do not automatically isolate network traffic or cluster-scoped objects. Example lab namespaces: dev, qa, prod, monitoring and ingress-system, plus system namespaces. Use kubectl get ns to report actual count; do not invent project experience. Separate clusters/accounts for stronger trust boundaries.

**10. What is a ConfigMap?**

ConfigMap stores nonsecret configuration as key/value data or files. Create with kubectl create configmap app-config --from-literal=LOG_LEVEL=info; consume via envFrom, configMapKeyRef or volume mount. Environment variables require pod replacement to update; mounted files update eventually except subPath mounts. Applications must reload changed files. Use Secrets for sensitive values.

**11. Compare Kubernetes control plane and data plane.**

Control plane manages desired state, scheduling and reconciliation through API server, etcd and controllers. Data plane runs workloads on nodes with kubelet, runtime and network/storage integrations. Existing workloads can often continue temporarily during control-plane outage, but scheduling and reconciliation are impaired. Managed Kubernetes operates control-plane infrastructure separately.

**12. Compare Kubernetes ConfigMaps and Secrets.**

ConfigMaps hold nonsecret settings; Secrets hold sensitive data such as credentials. Secret data is base64-encoded in manifests, not inherently encrypted by encoding. Enable encryption at rest, scoped RBAC and external secret management where appropriate. Both can be mounted or exposed as environment variables; avoid logging or committing secret values. Rotate credentials and restart/reload consumers as required.

**13. What is defined in a Helm values.yaml file?**

values.yaml defines default chart inputs such as replicaCount, image repository/tag, resources, service ports, ingress and environment settings. Templates reference .Values; override with -f env.yaml or --set. Validate rendered manifests with helm template and chart schema where available. Do not store plaintext credentials in values files.

**14. What is a Kubernetes Service and why is it used?**

A Service provides stable discovery and networking for changing pod endpoints. Its selector typically matches pod labels and EndpointSlices track ready backends. ClusterIP is the default internal access type. Example kubectl expose deployment web --port=80 --target-port=8080. Verify service selectors, endpoints and port mapping when traffic fails.

**15. What is a Kubernetes PersistentVolume?**

A PersistentVolume is a cluster-scoped storage resource representing a disk, filesystem or other supported backend. It specifies capacity, access modes, storage class and reclaim policy. A PVC binds to it and pods mount the claim. PV lifetime can outlast pods. Inspect CSI driver and reclaim policy before deleting claims.

**16. Compare PersistentVolume and PersistentVolumeClaim in Kubernetes.**

PV is the actual storage representation; PVC is a namespaced request for that storage. Dynamic provisioning creates PVs through a StorageClass when claims are submitted. A pod references claimName, not PV name. Binding depends on capacity, access mode, class and topology. Use kubectl describe pvc to diagnose pending claims.

**17. Which basic kubectl commands do you use daily?**

Daily commands include kubectl get pods -A -o wide, describe pod NAME, logs NAME -c CONTAINER, logs NAME --previous, exec -it NAME -- sh, get events --sort-by=.lastTimestamp, top pods, apply -f FILE, rollout status deployment/NAME and rollout undo deployment/NAME. Always verify context and namespace before mutations; use diff and server-side dry-run for changes.

**18. What is a Kubernetes pod?**

A pod is the smallest deployable Kubernetes object, containing one or more tightly coupled containers with shared network and volumes. It has an assigned node and usually a cluster IP. Pods are ephemeral; controllers recreate them when needed. Define resource requests, probes and security context; use a Service for stable access rather than relying on pod IPs.

### Intermediate

**1. What is the purpose of CNI?**

CNI (Container Network Interface) defines how runtimes invoke networking plugins to attach and detach pod interfaces and allocate IP addresses. Plugins implement routing or overlays; some also enforce NetworkPolicy. On EKS, Amazon VPC CNI normally assigns VPC addresses to pods. Inspect `kubectl get ds -n kube-system`, CNI logs and node IP capacity when pod sandbox creation fails.

**2. How do you implement Kubernetes network policies?**

Use networking.k8s.io/v1 NetworkPolicy with a podSelector, policyTypes and allowed ingress/egress peers and ports. For example, select app=db and allow ingress from app=api on TCP 5432. Start with default deny (`podSelector: {}`, `policyTypes: [Ingress, Egress]`), then allow required DNS and dependencies. Policies are additive and require a supporting CNI. Test both allowed and denied flows.

**3. How does Kubernetes service discovery work?**

CoreDNS watches Services and EndpointSlices and resolves names such as `api.prod.svc.cluster.local`. A normal Service resolves to its virtual ClusterIP; a headless Service resolves to endpoint addresses. The service dataplane forwards connections to eligible endpoints. Diagnose using `kubectl get svc,endpointslice -n prod` and `nslookup api.prod.svc.cluster.local` from a diagnostic pod.

**4. What are the roles of CoreDNS, kube-proxy and the scheduler? Explicitly compare CoreDNS and kube-proxy.**

CoreDNS resolves DNS names; kube-proxy programs Service forwarding rules on nodes (or an alternative dataplane replaces it). The scheduler assigns unscheduled pods to nodes based on requests, constraints, affinity and scoring. It does not forward packets. Check `kubectl get pods -n kube-system` and `kubectl describe pod` for scheduling events; inspect DNS and service endpoints separately.

**5. How do you verify that network policies are enforced by the cluster networking implementation?**

Create test client pods with distinct labels and a server, verify connectivity before applying a policy, then test allowed and denied connections using `curl --connect-timeout 3` or `nc -vz -w 3`. Test both directions and cross-namespace cases, including DNS. Inspect CNI configuration and logs; API acceptance alone does not prove enforcement. Use new connections to avoid existing connection tracking effects.

**6. Write microservice Deployment, Service and Ingress manifests.**

Example (replace image and hostname with real values):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  selector:
    matchLabels: {app: api}
  template:
    metadata:
      labels: {app: api}
    spec:
      containers:
      - name: api
        image: nginx:1.28
        ports:
        - containerPort: 80
        readinessProbe:
          httpGet: {path: /, port: 80}
---
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector: {app: api}
  ports:
  - port: 80
    targetPort: 80
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api
spec:
  ingressClassName: nginx
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api
            port: {number: 80}
```

Use an installed controller matching the class (nginx is illustrative, not a recommendation for new ingress-nginx installations). Run `kubectl apply --dry-run=server -f app.yaml`, apply, check rollout and endpoints, then test the configured hostname.

**7. How do you implement canary deployments in Kubernetes? How do you route 10% of traffic to a canary and evaluate its health before promotion? Include real-time monitoring and rollback.**

Run stable and canary Deployments with separate Services. Use a Gateway API HTTPRoute with backendRefs weights 90 and 10, or a mesh traffic split. Replica ratios alone do not guarantee request ratios. Monitor per-version error rate, p95 latency, saturation and business metrics in Prometheus/Grafana; compare against baseline over a defined sample window. Promote gradually only when thresholds pass. On failure set canary weight to zero and revert the Git change; verify stable traffic and preserve logs.

**8. How is traffic load-balanced across multiple pods?**

A Service selects pods by labels and EndpointSlices record eligible endpoints. kube-proxy or an alternative dataplane implements forwarding to backends, generally per connection rather than per HTTP request. Readiness removes unhealthy endpoints from normal routing. Session affinity and long-lived connections can skew distribution. Check `kubectl get endpointslice -l kubernetes.io/service-name=api` and test multiple fresh connections.

**9. How do you isolate communication between namespaces using NetworkPolicy? How do you securely enable communication between pods in different namespaces?**

Apply default-deny ingress and egress in each namespace. Allow selected source namespaces using namespaceSelector (for example `kubernetes.io/metadata.name: frontend`) combined with podSelector in the same peer to require both. Permit destination port and matching egress from the source namespace, plus DNS where required. Verify using temporary clients in authorized and unauthorized namespaces. NetworkPolicy is L3/L4; use mTLS or application authorization for identity.

**10. How does pod-to-pod communication work? How do you troubleshoot communication failure between two healthy pods when logs and events show no errors? Explain internal traffic routing.**

Pods communicate using routable pod IPs through CNI-managed interfaces and routes or overlays; Services add stable virtual addresses. Test DNS, direct pod IP and Service IP separately from the source pod using `curl`, `nslookup` and `ip route`. Inspect NetworkPolicies, EndpointSlices, target listener and ports, CNI logs, node routes, security groups and MTU. Compare same-node versus cross-node traffic to isolate overlay or routing failures. Healthy probes do not establish reachability from other pods.

**11. What is a service mesh and how does it work?**

A service mesh adds a traffic-management and security layer between workloads. A control plane distributes routing and identity configuration to a data plane (sidecar proxies or ambient/node-level components). Features include mTLS, traffic splitting, telemetry and authorization. For Istio inspect `istioctl proxy-status` for sidecar deployments and use request metrics. Account for proxy overhead, certificate rotation and failure modes.

**12. What is Calico and how does it support Kubernetes networking?**

Calico provides Kubernetes networking and policy enforcement, with routing options including BGP and overlays depending on configuration. It supports Kubernetes NetworkPolicy and additional Calico policy resources. Inspect `kubectl get pods -A` for Calico components and check IP pools, routes, encapsulation and policy selectors. Test allowed/denied flows rather than assuming installed components imply enforcement.

**13. How do you install and configure an Ingress controller?**

Select a supported controller compatible with the cluster and cloud, such as a Gateway API implementation or AWS Load Balancer Controller on EKS. Install its pinned Helm chart following provider prerequisites, including IAM where needed. Create the appropriate IngressClass and Ingress with matching class, backend Service and TLS. Verify controller logs, `kubectl get ingressclass,ingress -A`, load balancer health and DNS. Avoid new deployments of retired ingress-nginx.

**14. Compare HTTP, TCP, exec and gRPC Kubernetes probes.**

HTTP probes succeed on HTTP status 200–399; TCP probes test connection establishment; exec probes run a command and require exit code zero; gRPC probes use the gRPC health checking protocol. Readiness controls traffic eligibility, liveness can restart a container, startup delays the other probes until initialization succeeds. Use realistic thresholds and avoid liveness checks that fail solely because a remote dependency is unavailable.

**15. How do reverse proxies, load balancers, DNS and ingress work together to expose a three-tier application? Trace the request to the application pod.**

DNS resolves the public hostname to a load balancer. The load balancer forwards to the ingress controller or provider-managed ingress dataplane, which matches host/path, terminates or forwards TLS, and routes to the frontend Service or its endpoints. Frontend calls backend via internal Service DNS; backend connects to a private database endpoint. Restrict database exposure, configure health checks and trace requests with correlation IDs.

**16. How do you troubleshoot a healthy running pod that receives no user traffic?**

Check readiness and labels, `kubectl get svc,endpointslice`, Service port/targetPort and application bind address. Test pod IP then Service from a diagnostic pod. Inspect ingress class, rules, controller logs, DNS, TLS and load balancer target health. Check NetworkPolicy and cloud firewall/security groups. A Running pod is not necessarily Ready or reachable; isolate the first failing hop.

**17. Compare Ingress resources and Ingress controllers. Define Kubernetes Ingress.**

Ingress is a declarative API resource defining HTTP(S) host/path routing to Services. An Ingress controller watches those resources and implements the rules using proxies or cloud load balancers. Creating Ingress alone does not expose traffic without a compatible controller. Inspect `kubectl get ingressclass` and `kubectl describe ingress NAME`; Gateway API offers richer routing capabilities.

**18. How do you configure TLS certificates in an Ingress manifest?**

Create a TLS Secret in the Ingress namespace using `kubectl create secret tls api-tls --cert=tls.crt --key=tls.key -n prod`. Configure `spec.tls` with hosts `[api.example.com]` and `secretName: api-tls`, and a matching rule host. Use cert-manager or provider-managed certificates where supported. Verify certificate chain, SAN, expiry and SNI using `openssl s_client -connect api.example.com:443 -servername api.example.com`. Never commit private keys.

**19. How do you evaluate alternatives to ingress-nginx when planning a migration?**

Inventory ingress-nginx annotations, rewrites, authentication, TLS, TCP/UDP exposure, rate limits and observability. Compare supported alternatives such as Envoy Gateway, Traefik, HAProxy or cloud-native controllers against these requirements and Gateway API support. Test feature parity, performance and failure behavior in staging. Run parallel endpoints, shift DNS or traffic gradually, monitor errors and retain rollback until validation completes.

**20. How do you design an Istio installation for a Kubernetes cluster?**

Choose supported Istio release and deployment mode (sidecar or ambient) based on workload and feature needs. Install base CRDs and control plane using pinned Helm charts or istioctl, configure ingress gateways, namespace enrollment, resource sizing, HA and revision-based upgrades. Apply PeerAuthentication and AuthorizationPolicy gradually; configure telemetry and certificate lifecycle. Run `istioctl analyze`, inspect workload enrollment and test mTLS, routing, failover and rollback in staging.


**21. Write a one-replica httpd:alpine Deployment with an exec readiness probe running stat /tmp/ready, initial delay 10 seconds and period 5 seconds.**

Use an apps/v1 Deployment with matching selector and template labels. The readiness probe runs inside the container; the file must actually exist before the pod receives Service traffic.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: httpd
spec:
  replicas: 1
  selector:
    matchLabels:
      app: httpd
  template:
    metadata:
      labels:
        app: httpd
    spec:
      containers:
      - name: httpd
        image: httpd:alpine
        readinessProbe:
          exec:
            command: [stat, /tmp/ready]
          initialDelaySeconds: 10
          periodSeconds: 5
```
Apply with `kubectl apply -f httpd.yaml`. For a demonstration only, run `kubectl exec deploy/httpd -- touch /tmp/ready`; production initialization should create the marker only when ready. Inspect `kubectl describe pod -l app=httpd`.

**22. When is Istio justified compared with simpler alternatives?**

Istio is justified when many independently deployed services need consistent workload identity, mutual TLS, authorization, traffic splitting and cross-service telemetry. For a small application, a Gateway controller, NetworkPolicy and application metrics may be enough. Compare operational staffing, proxy latency, memory overhead, certificate lifecycle and upgrade complexity. Pilot on representative traffic and measure p99 latency and error rates before broad adoption.

**23. Compare Calico and AWS VPC CNI, including pod IP allocation and CIDR usage.**

Calico supports multiple IPAM and routing modes, including allocating addresses from configured pod IP pools with BGP or encapsulation. AWS VPC CNI normally allocates VPC subnet addresses to pods through ENIs (or delegated prefixes), making pods directly routable in the VPC. Subnet IP availability and instance ENI limits matter on EKS. Calico can also be used for policy with AWS VPC CNI networking. Inspect `kubectl get pods -n kube-system` and VPC subnet available IP counts; avoid overlapping CIDRs and conflicting policy engines.

**24. Compare Kubernetes Ingress and Gateway API.**

Ingress defines HTTP(S) host/path rules with controller-specific annotations for advanced features. Gateway API separates infrastructure ownership (GatewayClass), listener configuration (Gateway), and application routing (HTTPRoute and other supported route kinds). HTTPRoute supports weighted backends and explicit attachment rules. Install a compatible implementation and CRDs, then inspect `kubectl get gateway,httproute -A` and Accepted/ResolvedRefs conditions. Cross-namespace backend references generally require ReferenceGrant.

**25. Compare stateful and stateless workloads and explain how stateless applications manage data.**

Stateless replicas are interchangeable and should not depend on local durable files or in-memory sessions. Store durable records in a database or object store and shared sessions in an external store or signed tokens. Stateful workloads require durable identity or storage, often using StatefulSets and PVCs. A stateless API can still modify persistent business data; the distinction is where state lives. Test by deleting an API pod and verifying session/data continuity.

**26. What is the Container Storage Interface (CSI)?**

CSI is a standardized interface between container orchestrators and storage drivers. Controller components handle provisioning and attachment; node components stage and mount volumes. On EKS, the EBS CSI driver provisions EBS volumes using appropriate AWS IAM permissions. Inspect `kubectl get csidrivers,storageclass` and PVC events; check driver controller/node logs for provisioning or mount failures.

**27. Compare static and dynamic persistent storage provisioning.**

Static provisioning means an administrator creates a PV pointing to existing storage, and a matching PVC binds to it. Dynamic provisioning creates storage on demand through the StorageClass provisioner when a PVC is submitted. Match capacity, access modes, class and topology. Inspect `kubectl get pv,pvc -A` and reclaimPolicy; Retain requires manual cleanup while Delete generally removes dynamically provisioned backing storage.

**28. What name does a replacement StatefulSet pod receive when mongo-0 fails?**

A StatefulSet recreates the failed ordinal as `mongo-0`, typically with the same PVC and stable DNS identity through its governing headless Service. Its pod UID and IP may change. Check `kubectl get pod mongo-0 -o wide` and `kubectl get pvc`. The controller must establish that the previous pod is gone before safely replacing it; avoid force deletion on an unreachable node without fencing.

**29. How does automatic persistent volume expansion work?**

Set `allowVolumeExpansion: true` on a StorageClass whose CSI driver supports expansion. Increase the PVC request, e.g. `kubectl patch pvc data -p '{"spec":{"resources":{"requests":{"storage":"20Gi"}}}}'`. The controller expands backing storage and the filesystem is resized by the driver/kubelet when supported; some drivers require remount or restart. Watch PVC conditions and verify `df -h` inside the pod. Shrinking is not supported; do not manually edit PV capacity to bypass the process.

**30. What is a StorageClass and how does it support dynamic provisioning?**

A StorageClass describes a storage provisioner, parameters, reclaim policy, binding mode and expansion support. For EBS use `ebs.csi.aws.com` with `type: gp3` and preferably `volumeBindingMode: WaitForFirstConsumer` to align volume AZ with scheduling. A PVC selects it using `storageClassName`. Inspect `kubectl get sc -o yaml` and PVC events if provisioning fails.

**31. Why would you deploy RabbitMQ as a StatefulSet rather than a Deployment? Why use a StatefulSet instead of a Deployment with a PVC for MySQL?**

RabbitMQ cluster members benefit from stable DNS identities and separate persistent volumes for node data. MySQL replicas similarly need distinct data directories and stable identities. A Deployment with one PVC may work for a single instance but scaling can cause attachment conflicts or unsafe shared writes. StatefulSet provides identity and per-replica claims, not database replication itself; use a supported operator or configure replication, quorum, backups and failover explicitly.

**32. How do you troubleshoot a Pending pod caused by disk pressure or storage constraints?**

Run `kubectl describe pod NAME`, `kubectl describe node NODE` and `kubectl describe pvc CLAIM`. FailedScheduling may show DiskPressure taints, insufficient ephemeral-storage, unbound claims or volume node affinity conflicts. Check node filesystem and inode usage with `df -h` and `df -i`; inspect kubelet image garbage collection and logs. Safely reclaim unused data, expand node capacity or add nodes; correct storage topology/class issues rather than tolerating DiskPressure blindly.

**33. How do you handle a cluster upgrade blocked by an incompatible storage plugin?**

Check target Kubernetes and CSI driver compatibility, deprecated APIs and provider add-on version matrix. Back up application data and test restore, then upgrade the driver to a version supported by both current and target clusters if available. Validate provisioning, attachment, expansion and rescheduling in staging. On EKS inspect `aws eks describe-addon --cluster-name CLUSTER --addon-name aws-ebs-csi-driver`. Do not bypass compatibility gates; postpone the control plane upgrade if no supported path exists.

**34. How do you troubleshoot a PVC stuck in Pending?**

Use `kubectl describe pvc CLAIM`, `kubectl get sc,pv` and `kubectl get events --sort-by=.lastTimestamp`. Check missing/default StorageClass, provisioner health, IAM, quota, requested access mode and capacity. WaitForFirstConsumer claims can remain Pending until a consuming pod is schedulable. Inspect CSI controller logs and pod scheduling events for topology conflicts. Correct the underlying issue; avoid deleting bound claims containing data.

**35. Why should direct writes to etcd be avoided in Kubernetes?**

Direct etcd writes bypass API authentication, authorization, admission, validation, version conversion and controller expectations. They can corrupt cluster invariants or expose secrets. Use the Kubernetes API through kubectl or clients. Restrict etcd access and use supported snapshot/restore procedures for recovery. For EKS the managed control plane datastore is not directly accessible to customers.

**36. What are Kubernetes persistent volume access modes and when do you use each?**

ReadWriteOnce (RWO) permits read-write mounting by one node, potentially multiple pods on that node. ReadOnlyMany (ROX) permits read-only mounting by many nodes. ReadWriteMany (RWX) permits read-write mounting by many nodes, e.g. EFS. ReadWriteOncePod (RWOP) restricts read-write access to one pod and requires compatible CSI support. Access modes depend on driver capability and do not replace application-level locking.

**37. How do you schedule a stateful application on a specified Kubernetes node?**

Label the intended node, e.g. `kubectl label node worker-1 workload=db`, then set the StatefulSet pod template `nodeSelector: {workload: db}` or required node affinity. Ensure taints, resource requests and PV node affinity are compatible. Prefer a dedicated node pool with multiple eligible nodes over pinning to one node, which creates a failure risk. Verify with `kubectl get pods -o wide`.

**38. Does a StatefulSet guarantee that a replacement pod runs on the same node?**

No. StatefulSet guarantees stable ordinal identity and associated claims, not placement on the same node. Scheduler selects an eligible node based on resources, affinity, taints and storage topology. An EBS-backed replacement generally needs a node in the volume's AZ. Check `kubectl describe pod NAME` and PV node affinity if rescheduling fails.

**39. What limitations arise when using EBS volumes with EKS?**

EBS volumes are AZ-scoped and ordinarily provide single-node read-write access in Kubernetes; they are not a general multi-node RWX filesystem. Attachment limits, IAM, CSI availability and subnet/node topology affect scheduling. Use WaitForFirstConsumer, adequate capacity in each AZ and separate claims for replicas. EBS snapshots support recovery, not synchronous cross-AZ replication. Use EFS for suitable shared filesystem workloads or application-level database replication.

**40. What type of database is etcd and why does Kubernetes use it?**

etcd is a distributed, strongly consistent key-value store using Raft consensus. Kubernetes persists API object state there, including configuration and Secrets (which require appropriate encryption-at-rest configuration). A majority of members is required for consensus; disk latency and network latency affect writes. Monitor quorum, database size and fsync latency, and maintain tested snapshots for self-managed clusters.

**41. How do you deploy MongoDB on EKS with persistent storage and availability?**

Use a supported MongoDB operator or StatefulSet with three replica-set members, a headless Service for stable DNS, and one PVC per member. On EKS install the EBS CSI driver with appropriate IAM permissions and a gp3 StorageClass using WaitForFirstConsumer. Spread members across availability zones using topology spread constraints; EBS volumes are zonal, so replication rather than shared disks provides availability. Configure authentication, TLS, backups and restore tests. Verify `kubectl get sts,pvc,pods -o wide` and `rs.status()` in mongosh. A PDB with minAvailable: 2 protects against voluntary disruptions, not all failures.

**42. What are node affinity and pod affinity? Include node anti-affinity.**

Node affinity selects nodes by labels: requiredDuringSchedulingIgnoredDuringExecution is mandatory, preferred is a scoring preference. Node anti-affinity is expressed through operators NotIn or DoesNotExist. Pod affinity selects topology domains containing matching pods; pod anti-affinity separates them, for example across kubernetes.io/hostname. Use `kubectl label node NODE workload=compute` and a node affinity matchExpressions entry with key workload, operator In, values [compute]. Inspect scheduler events if constraints cannot be satisfied.

**43. Explain taints and tolerations. Explain why workers are tainted and how to prevent scheduling on a selected node.**

Taints repel pods unless they have matching tolerations. NoSchedule blocks new placement, PreferNoSchedule is soft, NoExecute can also evict existing pods. Dedicated GPU or system nodes are often tainted to reserve capacity. Run `kubectl taint nodes NODE dedicated=gpu:NoSchedule`; authorized pods need a matching toleration. Tolerations permit but do not force placement; combine with affinity. For maintenance use `kubectl cordon NODE` and carefully drain if eviction is needed.

**44. Explain HPA and Cluster Autoscaler. Explain how to configure Cluster Autoscaler.**

HPA changes workload replica count using metrics; Cluster Autoscaler changes node-group size when pods are unschedulable or nodes can safely be removed. On EKS install a version-compatible Cluster Autoscaler with scoped IAM, configure ASG discovery tags and min/max capacity, and ensure node groups represent scheduling constraints. Inspect `kubectl logs -n kube-system deployment/cluster-autoscaler` and pending pod events. HPA requires metrics APIs and relevant resource requests. Avoid conflicting node autoscalers managing the same capacity.

**45. How do you limit resource usage at namespace level? Include storage quotas for five application teams.**

Use ResourceQuota per namespace to cap aggregate requests, limits, PVC counts and requested storage; use LimitRange for per-container defaults and bounds. For five teams create five namespaces, each with its own quota, e.g. `kubectl create quota team-quota --hard=requests.cpu=10,requests.memory=20Gi,requests.storage=100Gi,persistentvolumeclaims=10 -n team-a`. Repeat with approved budgets for each team. StorageClass-specific quota keys can constrain premium storage. Inspect `kubectl describe quota -n team-a`; quotas do not reserve physical capacity.

**46. How do you troubleshoot an HPA that suddenly stops scaling?**

Run `kubectl describe hpa NAME` and inspect ScalingActive, AbleToScale and ScalingLimited conditions. Check `kubectl top pods`, metrics API availability, adapter logs, target scale subresource, CPU/memory requests and min/max replicas. Missing metrics, changed selectors, stabilization windows or maxReplicas can prevent scaling. If replicas increase but remain Pending, inspect scheduling events and node capacity. Restore metrics or correct configuration through Git and validate with controlled load.

**47. How do you identify and safely remove orphaned Kubernetes resources?**

Inventory objects using `kubectl get all -A` plus PVCs, Secrets, ConfigMaps, RBAC and custom resources (get all is incomplete). Check ownerReferences, labels, Helm releases, GitOps ownership, Service selectors and workload references. Confirm with owners and inspect finalizers and storage reclaim policy. Export manifests securely, back up data, use `kubectl delete TYPE NAME -n NS --dry-run=server` before approved deletion. Never assume an unowned resource is unused; do not strip finalizers blindly.

**48. Which metrics can trigger HPA scaling?**

HPA supports Resource metrics (CPU/memory), ContainerResource metrics, Pods metrics (per-pod custom metrics), Object metrics and External metrics such as queue depth. Resource utilization is relative to requests; raw average values are also possible. Custom/external metrics require an adapter exposing the corresponding API. With multiple metrics HPA generally chooses the largest proposed replica count, subject to bounds and scaling behavior.

**49. Can workloads run on a Kubernetes control plane node, and what controls scheduling? Why are application pods normally not scheduled on control-plane nodes?**

Yes on self-managed clusters if the node is schedulable and the pod tolerates control-plane taints, commonly node-role.kubernetes.io/control-plane:NoSchedule. Application pods are normally excluded to protect API server, scheduler and etcd from resource contention and security exposure. Inspect `kubectl describe node NODE` for taints. Managed EKS control-plane machines are not customer worker nodes and cannot host ordinary customer pods.

**50. On a node with 8 vCPU and 32 GB RAM, how many pods requesting 2 vCPU and 10 GB RAM each can be scheduled, assuming no other reservations and a maximum of four replicas?**

CPU allows floor(8/2)=4 pods; memory allows floor(32/10)=3 pods; replica cap is four. Therefore only three pods fit, leaving 2 vCPU and 2 GB RAM. In real clusters use node allocatable rather than capacity, account for existing requests, pod overhead and other scheduling constraints. The fourth pod would remain Pending with insufficient memory.

**51. When should you use Vertical Pod Autoscaler?**

Use VPA for workloads whose resource requests are poorly sized or vary over time, especially when replica scaling is not the primary solution. Install VPA components and start with recommendation-only mode (updateMode: Off). Review recommended CPU/memory requests and apply changes deliberately. Automatic updates may recreate pods depending on mode and platform support; consider PDBs. Avoid HPA and VPA controlling the same CPU/memory utilization signal without careful design.

**52. Write an HPA manifest and explain its prerequisites.**

Example autoscaling/v2 manifest:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

Install Metrics Server or equivalent resource metrics provider, set CPU requests on containers, and ensure target supports scaling. Apply and inspect `kubectl get hpa -w` and `kubectl describe hpa api`. Test with controlled load.

**53. How do you schedule recurring workloads using Kubernetes CronJobs?**

Use batch/v1 CronJob with `schedule: '0 2 * * *'`, `timeZone: Etc/UTC`, concurrencyPolicy: Forbid, and jobTemplate containing a pod template with restartPolicy: Never or OnFailure. Set startingDeadlineSeconds, job history limits and backoffLimit as appropriate. Make tasks idempotent because duplicate or missed execution is possible. Test `kubectl create job --from=cronjob/backup backup-test` and inspect job logs.

**54. What is CPU throttling in Kubernetes and how do you identify it?**

CPU throttling occurs when a container exhausts its CPU quota within a scheduling period; it can occur even when node CPU is idle. Inspect Prometheus rates of container_cpu_cfs_throttled_periods_total and container_cpu_cfs_periods_total where exposed, plus latency and CPU usage. On cgroup v2 inspect cpu.stat (nr_throttled, throttled_usec). Tune requests and limits based on load tests; do not remove limits indiscriminately in shared environments.

**55. How does Karpenter provision and consolidate worker nodes based on workload requirements? How do you provision Karpenter and configure node pools and resource constraints?**

Karpenter watches unschedulable pods and selects suitable capacity based on requests, affinity, topology and NodePool constraints. On EKS install a compatible Karpenter release with controller IAM, node IAM, subnet/security-group discovery and interruption handling. Define a karpenter.sh/v1 NodePool referencing an EC2NodeClass, specify allowed instance categories, architectures, capacity types and resource limits. Configure disruption consolidation policy and budgets. Inspect `kubectl get nodepool,nodeclaim` and controller logs. Validate provisioning and disruption with test workloads; protect critical stateful services.

**56. How do you troubleshoot scheduling failure due to insufficient memory?**

Use `kubectl describe pod NAME` to confirm FailedScheduling and insufficient memory. Compare pod requests (including init containers and overhead) with node allocatable and allocated requests using `kubectl describe node`. Check affinity, taints and fragmentation; total cluster free memory does not guarantee one suitable node. Right-size requests using measured usage or add suitable capacity via autoscaler. Do not simply lower requests below safe workload needs.

**57. How do you migrate workloads between GKE node pools safely?**

Create a new GKE node pool with compatible labels, taints, machine type, zones and sufficient capacity. Verify workloads, PDBs, storage topology and affinity. Cordon old nodes and drain one at a time using `kubectl drain NODE --ignore-daemonsets` (review local data before allowing its deletion). Monitor readiness, endpoints and error rates; retain old pool for rollback until validated. Delete old pool only after workloads and dependencies are confirmed migrated.

**58. Explain Kubernetes Guaranteed, Burstable and BestEffort QoS classes.**

Guaranteed requires every container to have CPU and memory requests and limits with each request equal to its corresponding limit. BestEffort has no CPU or memory requests/limits on any container; Burstable is everything between. QoS influences eviction under node pressure, alongside priority and usage relative to requests. Inspect `kubectl get pod NAME -o jsonpath='{.status.qosClass}'`. Guaranteed is not immunity from OOM or eviction.

**59. What is a PodDisruptionBudget?**

A PDB limits voluntary disruptions through the eviction API, using minAvailable or maxUnavailable and a selector. Example `kubectl create pdb api-pdb --selector=app=api --min-available=2` for three replicas. Inspect `kubectl get pdb` before draining. PDBs do not prevent node crashes or direct pod deletion, and overly restrictive budgets can block maintenance. Deployment rollout availability is separately controlled by its strategy.

**60. Explain Helm chart folder structure. Describe chart contents and integration in your project. Define Helm chart.**

A Helm chart packages Kubernetes manifests and configuration. Chart.yaml contains metadata and dependencies; values.yaml defaults; templates/ rendered manifests and helpers; charts/ dependencies; crds/ optional CRDs; .helmignore excludes files. Typical integration: CI builds image, updates environment values or image tag, runs `helm lint` and `helm template`, then GitOps reconciles the chart or CI runs `helm upgrade --install api ./chart -f values-prod.yaml --atomic --wait`. Keep secrets outside plaintext values and pin dependencies. This is an illustrative project workflow, not a claim of personal experience.

**61. How do you troubleshoot a pod stuck in Pending state?**

Start with `kubectl describe pod POD -n NS` and inspect FailedScheduling events. If spec.nodeName is empty, investigate requests versus allocatable capacity, taints, affinity, topology, quotas and unbound PVCs. If assigned, inspect image pulls, CNI sandbox creation and volume attachment events. Use `kubectl get events -n NS --sort-by=.lastTimestamp` and `kubectl describe node NODE`. Fix the actual constraint, then verify the pod becomes Ready; deleting it alone rarely solves the issue.

**62. How do you troubleshoot mismatched pod labels and selectors?**

Compare `kubectl get pods --show-labels`, `kubectl get svc SVC -o yaml` and `kubectl get endpointslice -l kubernetes.io/service-name=SVC`. Service selectors must match pod labels in the same namespace; Deployment selectors must match template labels and are immutable after creation. Correct the Service selector or workload template in source control. Avoid changing controller ownership labels on live pods. Verify ready endpoints and test service DNS from a client pod.

**63. What Helm commands do you use to install or upgrade an application?**

Run `helm repo add bitnami https://charts.bitnami.com/bitnami` and `helm repo update` for repository charts, or use an approved local/OCI chart. Validate with `helm lint ./chart` and `helm template api ./chart -f prod.yaml`. Deploy with `helm upgrade --install api ./chart -n app --create-namespace -f prod.yaml --wait --timeout 5m` (Helm 3 supports --atomic for automatic rollback). Inspect `helm status api -n app`, `helm history api -n app` and workload readiness. Pin chart versions and review rendered changes before production.

**64. What is the purpose of Helm template, install and _helpers.tpl? How do you render Helm manifests and inspect the generated output?**

`helm template` renders locally without installing resources; `helm install` creates a release and submits rendered resources to Kubernetes. `_helpers.tpl` defines reusable named templates, such as common labels and full names, called using include. Run `helm template api ./chart -f prod.yaml --debug > rendered.yaml`, inspect output and run `kubectl apply --dry-run=server -f rendered.yaml` where appropriate. Rendering alone does not validate admission policies or guarantee runtime success. Protect rendered Secrets.

**65. Can a single running container belong to two pods?**

No. A container instance belongs to one pod sandbox and is managed by that pod's kubelet lifecycle. Two pods can run separate instances of the same image, communicate over Services, or share supported persistent storage. Containers within one pod share its network namespace and can share declared volumes. Use `kubectl get pods -o wide` and `kubectl describe pod POD` to inspect ownership and placement.

**66. What are init containers and when should you use them?**

Regular init containers run sequentially to successful completion before application containers start. Use them for bounded setup, configuration generation or dependency checks, with shared emptyDir volumes where needed. Example init container command: `['sh','-c','until nslookup db; do sleep 2; done']`; add a bounded timeout in production. Inspect `kubectl logs POD -c INIT` and initContainerStatuses. Do not put an indefinitely running process in a regular init container; native sidecars have distinct restart semantics.

**67. What happens internally when kubectl get pods runs?**

kubectl loads kubeconfig and context, discovers the API resource and sends an authenticated HTTPS GET/list request to the API server. Authentication and authorization occur before the server returns permitted objects, typically from its watch cache or backing storage. The API server may return server-side Table output; kubectl formats it. No direct kubelet or etcd connection is needed. `kubectl get pods -v=8` shows request diagnostics; avoid sharing sensitive verbose output.

**68. How do you retrieve logs from a previous container instance after a restart?**

Run `kubectl logs POD -n NS -c CONTAINER --previous` (or `-p`) to retrieve logs from the immediately preceding terminated instance when retained by the kubelet. Inspect `kubectl describe pod POD` for Last State, exit code and restart count. This does not retrieve arbitrary historical instances or deleted pods; use centralized logging for durable history. Add timestamps with `--timestamps`.

**69. How do you diagnose a failed Kubernetes manifest submission?**

Run `kubectl apply --dry-run=client -f app.yaml` to catch basic parsing issues, then `kubectl apply --dry-run=server -f app.yaml` for server validation and admission. Inspect apiVersion, kind, indentation, field types, namespace, CRD availability and RBAC (`kubectl auth can-i create deployments -n NS`). Read the exact error; immutable fields may require a controlled replacement rather than force. After successful apply, inspect rollout status and events because API acceptance is not application health.

**70. How do you troubleshoot failing liveness and readiness probes?**

Inspect `kubectl describe pod POD` for Unhealthy events, compare probe path/port/scheme with actual application listener, and test from the pod or a suitable debug environment. Check startup time, CPU throttling and dependency latency. Readiness failure removes the pod from normal Service traffic; liveness failure triggers restart after threshold. Use startupProbe for slow startup, and avoid liveness checks that depend on transient external services. Verify recovery with endpoint and restart metrics.

**71. What is the pause container and what happens if it is removed?**

The pause or infrastructure container traditionally holds the pod sandbox network namespace so application containers share IP and ports. Implementation varies by runtime. Removing the sandbox disrupts networking and may cause kubelet to recreate the sandbox and containers, interrupting the pod. Do not manually delete it. Inspect `crictl pods` and `crictl inspectp SANDBOX_ID` on authorized nodes and investigate runtime/kubelet logs if sandbox creation fails.

**72. How do you apply a Kubernetes manifest from standard input without saving a YAML file?**

Use a shell heredoc, for example:

```sh
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: demo
data:
  mode: test
EOF
```

The dash means read standard input. You can also pipe `helm template` output to kubectl, but that does not create a Helm-managed release. For production keep the declarative source in Git and validate with server dry-run.

**73. How do you deploy three images from ECR or ACR into Kubernetes using manifests?**

Create three separate Deployments for independently scalable services, each referencing its fully qualified image, and Services for those needing network access. EKS ECR pulls normally use node IAM (or Fargate execution role); AKS ACR pulls use authorized kubelet identity, or appropriate imagePullSecrets for other registries. Example container images: `ACCOUNT.dkr.ecr.REGION.amazonaws.com/api:TAG`, `.../web:TAG`, `.../worker:TAG`. Pin immutable tags or digests, configure resources and probes, apply manifests and verify `kubectl rollout status deployment/api` and image pull events.

**74. Write a Deployment manifest for two Nginx replicas.**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
```

Apply with `kubectl apply -f nginx.yaml`; verify `kubectl rollout status deployment/nginx` and `kubectl get pods -l app=nginx`. Add resource requests and probes for production.

**75. How do container restart policies work in Kubernetes?**

Pod restartPolicy controls kubelet restart of ordinary containers: Always restarts after termination, OnFailure restarts nonzero exits, Never does not restart. Deployments require Always; Jobs permit OnFailure or Never. Repeated failures trigger backoff. Container restart is distinct from controller replacement of a failed/deleted pod. Native sidecar init containers use restartPolicy Always independently. Inspect restartCount and lastState with `kubectl describe pod POD`.

**76. Write a Deployment for nginx:1.25 with three replicas, container port 80 and app=web labels, and expose it through a NodePort Service with service port 8080.**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: NodePort
  selector:
    app: web
  ports:
  - port: 8080
    targetPort: 80
```

Apply and inspect `kubectl get svc web`; access an authorized reachable node IP at the allocated nodePort, not necessarily 8080. The requested image is illustrative; use a supported patched version in production.

**77. What is the role of a container runtime in Kubernetes and how do you choose one?**

The runtime implements CRI operations requested by kubelet: pull images, create pod sandboxes, start/stop containers and report status. containerd and CRI-O are common choices. Select a supported runtime based on distribution compatibility, security updates, operational expertise and features; Docker Engine requires an adapter such as cri-dockerd. Inspect `kubectl get nodes -o wide` or `crictl info` on a node. OCI runtimes such as runc execute containers beneath the CRI runtime.

**78. How do you deploy one Tomcat pod on each eligible worker node?**

Use an apps/v1 DaemonSet with selector and template labels `app: tomcat`, container image `tomcat:10.1` and containerPort 8080. Label eligible workers `kubectl label node NODE workload=tomcat` and set template.spec.nodeSelector to `workload: tomcat`; add only necessary tolerations. DaemonSet controller maintains one pod per eligible node, including new nodes. Verify `kubectl get ds tomcat` and `kubectl get pods -l app=tomcat -o wide`. Consider whether a Deployment is better for ordinary application scaling.

**79. Compare a Kubernetes Service and a Deployment.**

A Deployment manages desired replicas, rollout and replacement of stateless pods via ReplicaSets. A Service provides a stable network identity and routes to matching ready endpoints; it does not create pods. Example `kubectl create deployment web --image=nginx --replicas=3` followed by `kubectl expose deployment web --port=80`. Inspect Deployment rollout and Service EndpointSlices separately. A Service can also target StatefulSet pods or manually managed endpoints.

**80. When should multiple containers run in a single pod?**

Use multiple containers when processes need tightly coupled lifecycle, localhost communication or shared files, such as an application plus log shipper, proxy or configuration reloader. They share pod IP and declared volumes but have separate images and resource settings. Avoid combining unrelated microservices because they cannot scale or schedule independently. Inspect each container with `kubectl logs POD -c NAME` and set independent probes and resource requests.

**81. What happens to existing workloads and new deployments if control plane to worker connectivity fails?**

Existing containers generally continue running under kubelet and the runtime, but reconciliation, new scheduling and API-driven changes cannot reliably reach isolated workers. The node controller may mark nodes Unknown and evict pods after toleration periods; replacement pods may run elsewhere, so consider fencing for stateful workloads. If only API-server-to-kubelet traffic fails, logs/exec may fail while scheduling still works. Check `kubectl get nodes`, node leases, kubelet logs, TCP 443/6443 and 10250 as appropriate, routing and security groups. Restore connectivity and verify endpoints and workload consistency.

**82. How do you add labels and annotations to an existing pod using kubectl?**

Use `kubectl label pod api-123 team=payments --overwrite` and `kubectl annotate pod api-123 example.com/owner=platform --overwrite`. Remove with `kubectl label pod api-123 team-`. Labels support selection; annotations store non-selector metadata. Update the owning Deployment template for durable changes, because replacement pods otherwise lose manual edits. Avoid changing labels that controllers or Services depend on.

**83. How do you list pods running on a particular node using kubectl?**

Run `kubectl get pods -A --field-selector spec.nodeName=worker-1 -o wide`. The field selector filters server-side by assigned node; Pending unassigned pods are excluded. Use `kubectl describe node worker-1` for allocated requests and pod inventory. Useful before draining or investigating node-specific failures.

**84. Compare ReplicaSet and ReplicationController.**

Both maintain a desired replica count. ReplicationController is the older core/v1 controller with equality-based selectors; apps/v1 ReplicaSet supports set-based label selectors and is normally owned by a Deployment. Neither directly provides Deployment-style rollout history. Inspect `kubectl get rs,rc -A`; use Deployments for new stateless workloads and avoid overlapping selectors.

**85. What happens when a liveness probe succeeds but a readiness probe fails?**

The container remains running because liveness succeeds, but the pod becomes NotReady and normally stops receiving new Service traffic through ready endpoints. Readiness failure alone does not restart it. Existing connections may persist; publishNotReadyAddresses changes endpoint behavior. Check `kubectl describe pod POD`, probe events and `kubectl get endpointslice -l kubernetes.io/service-name=api`. Fix dependency health or probe configuration rather than disabling readiness.

**86. How do you recover when a Kubernetes rollback itself fails?**

Inspect `kubectl rollout status deployment/api`, `kubectl rollout history deployment/api`, ReplicaSets, pod events and logs. Rollback can fail if an old image was deleted, configuration changed, capacity is unavailable or database schema is incompatible. Restore the known-good immutable image and compatible config from Git, correct underlying errors and redeploy. For GitOps revert the desired revision rather than fighting reconciliation. Validate readiness and application metrics; database recovery requires a separate tested plan.

**87. Why do Deployment pod names contain a ReplicaSet hash and a generated suffix?**

A Deployment creates ReplicaSets whose names include a hash derived from the pod template; the ReplicaSet creates pods with generated suffixes for uniqueness. Template changes usually create a new ReplicaSet, while scaling the same template does not. Inspect `kubectl get rs,pods -l app=api` and ownerReferences. Do not rely on generated names for stable discovery; use Services or StatefulSet identities.

**88. Which Kubernetes components typically run outside pods?**

Kubelet and the container runtime normally run as host services, as do some OS/network agents. In kubeadm clusters API server, scheduler, controller manager and local etcd typically run as static pods managed by kubelet; kube-proxy and CNI agents often run as DaemonSets. Managed control planes may be outside the visible worker cluster. Check `systemctl status kubelet containerd` on a Linux worker and `kubectl get pods -n kube-system`.

**89. Compare init containers and sidecar containers.**

Ordinary init containers run sequentially to completion before application containers start, for example preparing configuration. Sidecars run alongside the application for ongoing functions such as log forwarding. Native sidecars are initContainers with restartPolicy: Always on supported Kubernetes versions; traditional sidecars are regular containers. Native sidecars have special startup/shutdown ordering. Inspect `kubectl logs POD -c init-config` and pod initContainerStatuses when startup is blocked.

**90. What production-readiness settings should be included in a pod specification?**

Set measured resource requests and appropriate limits, startup/readiness/liveness probes, non-root securityContext, dropped capabilities, seccomp RuntimeDefault, read-only root filesystem where feasible, explicit serviceAccountName and immutable image references. Configure graceful termination, topology spread, and appropriate volumes. Use controller-level replicas and PDBs plus NetworkPolicy separately. Validate with `kubectl apply --dry-run=server -f deployment.yaml` and load/failure tests.

**91. How do you troubleshoot CrashLoopBackOff?**

CrashLoopBackOff means repeated container exits or failed startup/liveness checks trigger restart backoff. Run `kubectl describe pod POD`, `kubectl logs POD -c app --previous`, and inspect lastState.terminated for exit code and reason. OOMKilled suggests memory pressure or limit; exit code 1 often indicates application/config errors. Check command, environment, mounts, dependencies and probes. Fix the owning workload in Git and monitor `kubectl rollout status deployment/api`; deleting pods alone rarely solves it.

**92. How do you troubleshoot ImagePullBackOff?**

Inspect `kubectl describe pod POD` for registry error details. Verify image repository/tag/digest, registry reachability, DNS, credentials and architecture. For EKS ECR pulls check node role permissions (or Fargate execution role), repository policy and ECR/S3 connectivity. For private registries use a namespace-local imagePullSecret referenced by pod or ServiceAccount. Avoid exposing credentials in logs. Verify new pods reach Running after correction.

**93. How do you configure RBAC in EKS?**

Use EKS access entries for IAM principals where supported, mapping to Kubernetes groups or EKS access policies. For group-based RBAC create Role/ClusterRole and RoleBinding/ClusterRoleBinding with least privilege. Example `aws eks create-access-entry --cluster-name demo --principal-arn ARN --kubernetes-groups developers`; bind developers to namespace Role. Check `aws eks update-kubeconfig --name demo` and `kubectl auth can-i get pods -n dev`. Legacy aws-auth mappings may exist depending on authentication mode; avoid removing administrator access during migration.

**94. Explain rolling updates, maxSurge and maxUnavailable. Explain how rolling updates reduce deployment downtime.**

RollingUpdate replaces old replicas gradually. maxSurge caps extra pods above desired replicas; maxUnavailable caps unavailable replicas during rollout. For four replicas, maxSurge: 1 and maxUnavailable: 0 allows a fifth pod while keeping four available, assuming capacity and healthy readiness. Configure under Deployment spec.strategy. Use `kubectl rollout status deployment/api` and `kubectl rollout undo deployment/api` if appropriate. Readiness, graceful shutdown and compatible database changes are essential; zero downtime is not guaranteed by strategy alone.

**95. How does Kubernetes API endpoint authentication work?**

The API server authenticates requests using configured mechanisms such as client certificates, bearer tokens, OIDC or service-account tokens; EKS IAM authentication uses a signed token generated by AWS CLI. Authentication identifies the caller, authorization (e.g. RBAC) checks permissions, and admission evaluates eligible requests before persistence. TLS protects transport. Inspect `kubectl auth whoami` and `kubectl auth can-i list pods`; 401 usually indicates authentication failure, 403 authorization or admission denial.

**96. What happens internally when kubectl apply is executed?**

kubectl reads manifests, resolves API resources and sends authenticated requests to the API server. Client-side apply computes a patch using desired, live and last-applied configuration; server-side apply (`kubectl apply --server-side -f app.yaml`) sends intent and tracks field ownership in managedFields. API server validates, authorizes, runs admission and persists accepted state; controllers reconcile asynchronously. Use `kubectl diff -f app.yaml` and server dry-run first. Apply success does not imply workload readiness.

**97. How do you expose an application internally without NodePort or LoadBalancer?**

Use a ClusterIP Service: `kubectl expose deployment api --port=80 --target-port=8080 --type=ClusterIP`. Clients inside the cluster can resolve `api.namespace.svc.cluster.local` (assuming default cluster domain). For local troubleshooting use `kubectl port-forward svc/api 8080:80`. Check Service selectors, EndpointSlices and NetworkPolicy. ClusterIP is not normally directly accessible from the public internet.

**98. How do you troubleshoot a node that cannot join a Kubernetes cluster?**

Check kubelet logs (`journalctl -u kubelet -b`), runtime health, DNS, time synchronization, API endpoint reachability and certificates/bootstrap credentials. For kubeadm verify join token and CA hash; for EKS verify node IAM access, bootstrap configuration, subnet routing, security groups and compatible AMI. If registered but NotReady inspect `kubectl describe node NODE` and CNI health. Fix the actual cause before retrying; do not bypass TLS verification.

**99. How do you implement A/B testing for Kubernetes workloads?**

Deploy variants A and B independently with distinct labels and Services. Use an ingress controller, Gateway API HTTPRoute weighted backendRefs or service mesh to split traffic, e.g. 90/10, with sticky assignment or header routing when experiment consistency matters. Measure conversion, latency and errors separately, ensure compatible schemas, and define rollback thresholds. Kubernetes Service alone does not guarantee precise weighted or user-sticky experiments.

**100. How do you configure a stable external IP for a Kubernetes Service?**

Use provider-supported static addresses with a LoadBalancer Service. On AWS, an internet-facing NLB can use preallocated Elastic IPs per subnet through supported AWS Load Balancer Controller annotations (e.g. service.beta.kubernetes.io/aws-load-balancer-eip-allocations); ensure matching subnet count and controller configuration. On bare metal use a configured MetalLB address pool. Do not assume spec.loadBalancerIP is portable (deprecated). Verify `kubectl get svc` and provider allocation; DNS is often preferable to hardcoded IPs.

**101. Compare Role and RoleBinding and configure namespace-scoped read-only access.**

Role defines namespaced permissions; RoleBinding grants those permissions to subjects within its namespace. A RoleBinding may also reference a ClusterRole but grants its namespaced permissions only locally. Example: `kubectl create role reader --verb=get,list,watch --resource=pods,services -n app` followed by `kubectl create rolebinding reader --role=reader --user=alice -n app`. Verify using `kubectl auth can-i list pods -n app --as=alice` with impersonation privileges. Do not grant Secret access unless required.

**102. Compare Docker Swarm and Kubernetes for a three-tier application.**

Swarm provides simple Docker-native service orchestration, overlay networks and rolling updates; Kubernetes offers richer scheduling, controllers, policy, storage integrations and ecosystem at higher operational complexity. For a three-tier application use separate frontend/backend services and a persistent database, restrict network access, and expose only frontend. Kubernetes equivalents are Deployments, Services, NetworkPolicies and StatefulSet/PVC or managed database. Choose based on availability, team skills and operational requirements, not container count alone.

**103. When would you choose on-premises Kubernetes rather than managed EKS?**

Choose on-premises when data residency, disconnected operation, specialized hardware, latency to local systems or existing infrastructure economics require it. Account for HA control planes, etcd backups, upgrades, networking, storage, security and staffing. EKS offloads control-plane operations and integrates AWS IAM and networking but incurs service and infrastructure costs. Compare total cost and recovery objectives. Hybrid options may satisfy constraints without maintaining every component yourself.

**104. When would you choose a NodePort Service instead of a LoadBalancer Service?**

NodePort exposes a port on eligible node addresses and is useful for lab environments, an existing external load balancer or bare-metal routing. LoadBalancer requests provider-managed external or internal load balancing and is usually preferable for production cloud ingress. NodePort does not itself provide a stable public IP, TLS or health-aware external routing. Restrict firewall access; use `kubectl get svc` to inspect allocated ports.

**105. What is an OpenShift image pull secret?**

An image pull secret stores registry credentials used by kubelet to authenticate image pulls. In OpenShift create a namespace-local docker-registry secret using `oc create secret docker-registry registry-auth --docker-server=REGISTRY --docker-username=USER --docker-password=TOKEN` (avoid exposing real tokens in shell history). Link with `oc secrets link default registry-auth --for=pull` or reference imagePullSecrets in the pod. Check service account and events for authentication failures. Rotate credentials.

**106. What happens when targetPort is omitted from a Service?**

If targetPort is omitted, Kubernetes defaults it to the Service port. For example port 8080 without targetPort forwards to backend port 8080, not automatically to the container's declared port 80. Set targetPort: 80 explicitly or use a named container port. Check `kubectl get svc NAME -o yaml` and EndpointSlices when diagnosing connectivity.

**107. How do you securely access a private EKS API endpoint using kubectl?**

Run kubectl from a network with private connectivity to the EKS VPC, such as VPN, Direct Connect or an SSM-managed instance. Ensure private endpoint DNS resolution, routing and security-group TCP 443 access. Use `aws eks update-kubeconfig --region REGION --name CLUSTER --role-arn ROLE_ARN` and authenticate through IAM with an EKS access entry or configured legacy mapping and appropriate authorization. Verify `kubectl auth can-i get pods -A`. Avoid opening the public endpoint merely for convenience.

**108. How do you bind Kubernetes RBAC permissions to a ServiceAccount?**

Create a ServiceAccount, Role and RoleBinding in the namespace. Example `kubectl create sa reader -n app`; `kubectl create role reader --verb=get,list --resource=pods -n app`; `kubectl create rolebinding reader --role=reader --serviceaccount=app:reader -n app`. Set serviceAccountName: reader in pod spec. Verify `kubectl auth can-i list pods --as=system:serviceaccount:app:reader -n app`. Use projected short-lived tokens and disable automount when API access is unnecessary.

**109. Explain ExternalName and headless Services and their use cases.**

ExternalName maps a Service DNS name to an external DNS name using CNAME; it does not proxy traffic or create a virtual IP. HTTP Host and TLS names may need special handling. A headless Service uses clusterIP: None and returns endpoint addresses via DNS, useful for StatefulSet peer discovery. Example `kubectl create service externalname external-db --external-name=db.example.com`; for headless use a selector and clusterIP: None in YAML. Verify DNS from a test pod.

**110. What is a kubeconfig context and how do you switch between clusters?**

A context combines cluster, user credentials and optional default namespace in kubeconfig. Run `kubectl config get-contexts`, `kubectl config current-context`, `kubectl config use-context NAME`. Set default namespace with `kubectl config set-context --current --namespace=app`. For automation use explicit `--context` and `-n` to prevent accidental production changes. Protect kubeconfig because it may contain credentials or executable authentication configuration.

**111. How do Kubernetes resource requests and limits ensure pods receive appropriate resources? (Original assessment wording is ambiguous.)**

Requests drive scheduling against node allocatable resources; CPU requests also influence relative CPU shares under contention. Limits constrain runtime usage: CPU is throttled, memory over-limit can trigger OOM termination. Example requests cpu: 250m, memory: 256Mi; limits cpu: 1, memory: 512Mi. Observe `kubectl top pods` and historical metrics to right-size. Requests do not guarantee application performance, and memory limits are not reservations. Use quotas and LimitRanges for shared namespaces.

**112. What happens to stored database data when a database pod fails, with and without persistent storage?**

Container writable-layer data is lost when the container is recreated; emptyDir survives container restarts within the same pod but is deleted when the pod is removed. A PVC backed by durable storage can be mounted by a replacement pod, subject to access mode and topology. StatefulSet provides stable PVC association. Persistent storage alone does not guarantee database consistency or backup; use database-native replication, backups and restore testing. Check `kubectl get pvc,pv` before deleting anything.

**113. How do you create and manage Kubernetes clusters across multiple regions? Include zero-downtime upgrades across regions.**

Provision independent regional clusters using reusable Terraform modules and separate state, deploy common configuration through GitOps, and use global DNS or traffic management with health checks. Replicate data according to RPO/RTO and handle write consistency explicitly. Upgrade a non-serving or low-traffic region first, validate APIs, nodes and application SLOs, shift traffic gradually, then upgrade other regions. Maintain spare capacity and rollback routing. Kubernetes does not automatically replicate state across clusters.

**114. Which command accesses a running pod, and how do you define or create a Kubernetes object?**

Use `kubectl exec -it POD -c CONTAINER -- /bin/sh` for a running container with a shell; use ephemeral debugging when appropriate for shell-less images. Define objects using apiVersion, kind, metadata and spec in YAML, then `kubectl apply -f object.yaml`. Imperative creation is also possible, e.g. `kubectl create deployment web --image=nginx`. Inspect with `kubectl get deployment web -o yaml`. Prefer declarative version-controlled configuration.

**115. Compare rolling, blue-green and canary deployments. Which would you choose for a mission-critical application and why? Explain redeployment without downtime.**

Rolling replaces replicas incrementally; blue-green keeps two environments and switches routing; canary gradually increases traffic to a new version. For a mission-critical service choose canary with automated SLO gates when traffic splitting and observability are available, or blue-green when rapid full rollback is more important and capacity permits. Use readiness probes, spare capacity, graceful termination and backward-compatible database changes. Zero downtime is an objective to validate, not a guarantee. Roll back routing or revision when thresholds fail.

**116. Describe Kubernetes or EKS issues you encountered and how you resolved them.**

Illustrative interview scenario (adapt to actual experience): an EKS deployment had Pending pods due to resource requests and zonal PVC constraints. Inspect `kubectl describe pod`, `kubectl get nodes -L topology.kubernetes.io/zone`, PVC events and autoscaler logs. Correct node-group capacity in the required zone or use appropriate dynamic provisioning; verify readiness and service endpoints. Another common scenario is ImagePullBackOff caused by registry permissions; validate image tag and node IAM or pull secret. Explain measured impact and prevention without inventing personal achievements.

> Coverage: 134 of 191 question groups. Remaining questions pending.
