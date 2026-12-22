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

### Advanced

**1. How do you troubleshoot slow Ingress traffic?**

Start by separating network/TLS time from application response time. Trace the path client → DNS/CDN/WAF → cloud load balancer → Ingress controller → Service → EndpointSlice → Pod → dependency. Compare the same URI, payload and Host header at each layer.

- Run curl -sS -o /dev/null -w 'dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n' https://app.example.com/.
- Inspect kubectl describe ingress web -n prod; kubectl get ingressclass; kubectl get endpointslice -n prod -l kubernetes.io/service-name=web. Test the service from a permitted debug pod or port-forward it and compare latency.
- Inspect controller access logs (upstream response time versus total request time), p95/p99, requests, saturation, retries, connection queues and backend response codes; check kubectl top pods -A and node/network metrics. Use traces for DB calls, DNS and connection pools.
- If only ingress is slow, investigate controller CPU throttling, overloaded LB, TLS overhead, upstream connections and traffic policy. If both are slow, profile the app/downstream. Scale or fix the bottleneck, then retest with equivalent traffic. Do not simply increase timeouts; it can hide overload.

**2. How do you implement blue-green deployments? How do you implement blue-green deployments in the same namespace and switch traffic using Service selectors?**

Maintain independent blue (current) and green (candidate) Deployments in one namespace, using distinct, non-overlapping selectors, e.g. app: checkout, color: blue versus app: checkout, color: green. Both use the same application contract but separate ReplicaSets and pod labels. Create a preview Service selecting green; test its readiness, load, schema compatibility and smoke tests. The public Service initially selects blue.

Example service (both Deployments expose named container port http):
    
    apiVersion: v1
    kind: Service
    metadata:
      name: checkout
      namespace: prod
    spec:
      selector:
        app: checkout
        color: blue
      ports:
      - port: 80
        targetPort: http

Promotion: kubectl patch svc checkout -n prod --type=merge -p '{"spec":{"selector":{"app":"checkout","color":"green"}}}'.
Verify kubectl get endpointslice -n prod -l kubernetes.io/service-name=checkout -o yaml and external synthetic checks. Roll back by changing color back to blue (or reverting the GitOps commit). Keep blue ready until error rate, latency and business transactions stabilize. Endpoint propagation is asynchronous and existing connections may drain later; plan terminationGracePeriod, session sharing and backward-compatible DB migrations. In GitOps make the change in Git rather than allowing live drift.

**3. How do you troubleshoot a canary deployment when half of requests return HTTP 502?**

A 502 means a proxy could not obtain a valid upstream response; 50% errors suggest a broken subset but do not prove exact weights or one bad pod. Pause promotion and reduce canary weight to zero if production SLO is threatened. Preserve logs.

1. Compare stable versus canary requests by version labels in proxy/app metrics and access logs. Verify actual traffic split and route status. Inspect kubectl get pods -n prod -l app=web -o wide; kubectl get endpointslice -n prod -l kubernetes.io/service-name=web-canary -o yaml.
2. Test both Services directly with the correct Host/SNI and path, then test individual ready endpoints. Inspect kubectl describe pod CANARY; kubectl logs CANARY -c app --previous (if restarted). Check targetPort/named port, protocol mismatch, readiness path, DNS, connection resets, mTLS and network policy.
3. If only canary fails, correct image/configuration, port or mesh policy; if only one node/zone fails, investigate network/node/LB target health. If both fail, investigate shared dependencies.
4. Restore canary gradually after smoke tests; gate on error ratio and latency versus stable. In GitOps revert bad revision or route weights; verify clients return 2xx.

**4. How do you isolate HTTP 403 errors affecting external users but not internal users?**

First determine which component generates the 403. External and internal calls may exercise different hosts, headers, DNS, identities and routes. Reproduce with curl -sv https://app.example.com/path and a known-good internal request using the identical Host, method, credentials and payload (avoid exposing tokens). Check response headers and request ID across CDN/WAF, gateway/controller and application logs.

- If no ingress access log: inspect WAF rule and policy logs, geo/IP allowlists, CDN/auth edge configuration, client certificates, source IP/NAT and rate limiting.
- If ingress logs 403 but upstream has no request: inspect Ingress authentication annotations, gateway authorization, Istio AuthorizationPolicy, external auth service and Host/path rules. Inspect kubectl get ingress,networkpolicy -n prod; istioctl proxy-config routes POD -n prod where applicable.
- If app returns 403: compare JWT issuer/audience/scope, RBAC roles, cookies/CSRF, and forwarded headers.
- Fix only the identified rule with least privilege; avoid disabling WAF/auth globally. Verify both authorized and unauthorized requests and monitor 403 rates. Network policy normally causes connectivity failure rather than HTTP 403, so don't confuse layers.

**5. During a two-replica rollout, one replacement pod is healthy and the other enters CrashLoopBackOff. Which endpoints receive traffic and why?**

Kubernetes Services usually send new requests to endpoints marked Ready by EndpointSlice conditions. A replacement that is Ready is eligible; the CrashLoopBackOff replacement is generally not Ready and should not receive new traffic. Old pods that still match selectors and are Ready may continue to serve, depending on maxSurge, maxUnavailable and rollout progress. Thus the actual set may be one new pod plus surviving old pod(s), not necessarily only one pod. Existing connections and implementations with publishNotReadyAddresses or special routing can differ.

Run:
    
    kubectl get deploy,rs,pods -n prod -l app=web
    kubectl get endpointslice -n prod -l kubernetes.io/service-name=web -o yaml
    kubectl rollout status deploy/web -n prod --timeout=2m
    kubectl describe pod BAD -n prod
    kubectl logs BAD -n prod --previous

Check readiness and last termination reason; distinguish OOMKilled, failed startup probe and application exit. If capacity/error SLO is at risk, revert the Deployment revision and restore healthy endpoints; then fix/test the new image. For zero-downtime intent set maxUnavailable: 0, enough surge capacity, readiness checks and graceful draining.

**6. How do you troubleshoot HTTP 404 from an application gateway when backend services are healthy?**

An Azure Application Gateway backend health probe is not proof that a real URL is routed correctly. A 404 may come from an unmatched listener/path or the selected backend's application.

Inspect the exact host, scheme and path externally: curl -sv https://app.example.com/orders/123. Check gateway access logs with request ID, backend status, listener/rule, rewrite set and selected backend. Compare live settings and Kubernetes resources:
    
    az network application-gateway show-backend-health -g RG -n APPGW
    kubectl get ingress -A -o wide
    kubectl describe ingress web -n prod
    kubectl get svc,endpointslice -n prod
    kubectl logs -n kube-system -l app=ingress-appgw --tail=200

(The AGIC label/namespace may differ by installation.) Check IngressClass, listener hostname, rule priority, pathType, URL rewrites, backend path and app virtual host. Verify the requested URI directly against the selected backend with the same Host header. If a default backend returns 404, fix routing/host matching; if the app returns 404, fix route/path rewriting. Confirm TLS, backend health and a representative real URL after reconciliation.

**7. How do you troubleshoot an AKS application across ingress, application and infrastructure layers when logs are incomplete?**

Treat this as layered triage, not a blind restart. Confirm business impact, timeframe, affected URL/version/region, and establish one synthetic probe with timestamps. Validate DNS and external gateway route, then service and pod reachability from the cluster; compare a healthy instance.

- Ingress: kubectl describe ingress web -n prod; kubectl get ingressclass; inspect controller/gateway metrics and Azure Application Gateway backend health if applicable. Use access logs and request IDs even if app logs are absent.
- Application: kubectl get pod -n prod -o wide; kubectl describe pod POD -n prod; kubectl logs POD -c app --previous; inspect readiness, exit code, rollout events, resource usage and dependencies.
- Infrastructure: kubectl get nodes; kubectl describe node NODE; inspect Azure Monitor platform/node metrics, VMSS health, NSGs, UDRs, DNS, CNI/IP capacity, node conditions and Azure Service Health. Use an approved ephemeral debug container to test DNS/TCP.
- Capture missing diagnostics securely: enable appropriate Container Insights, managed Prometheus, gateway logs/traces with retention and correlation. Restore via rollback or redirecting traffic if needed; validate SLO and record root cause and monitoring gaps.

**8. How does Istio traffic mirroring work?**

Istio mirrors (shadows) a copy of selected live requests to a secondary destination asynchronously; the primary response is returned to the user, and the mirrored response is not used. Unlike a canary, mirroring does not expose users to candidate responses. It still consumes resources and can trigger duplicate writes: use a read-only/shadow environment and sanitize sensitive traffic. Define stable and shadow Services (or DestinationRule subsets).

Illustrative Istio VirtualService:
    
    apiVersion: networking.istio.io/v1
    kind: VirtualService
    metadata:
      name: checkout
    spec:
      hosts:
      - checkout
      http:
      - route:
        - destination:
            host: checkout-stable
        mirror:
          host: checkout-shadow
        mirrorPercentage:
          value: 10.0

Start at a small percentage; validate istioctl analyze, proxy route config, request counts, shadow logs and latency/CPU of both versions. Compare results offline, not through user responses. Ensure mesh configuration supports the traffic path. For write operations use idempotency/synthetic data or disable mirroring; monitor for privacy/side effects. See [Istio mirroring](https://istio.io/latest/docs/tasks/traffic-management/mirroring/).

**9. How do you design multi-region Gateway API routing and avoid conflicting routing decisions?**

Use a global DNS/traffic manager or global load balancer for regional selection (health, latency, failover or explicitly weighted regions), and a regional Gateway controller for L7 hostname/path/weighted backend routing. Standard Gateway API objects alone do not provide global routing. Declare one authoritative owner per layer and failover policy, avoid routing the same request back through the global endpoint, and keep independently deployable regional stacks.

- Provision regional GatewayClass/Gateway listeners with consistent TLS and hostnames; attach HTTPRoutes using parentRefs and restrict allowedRoutes to designated namespaces. Cross-namespace backend references need a ReferenceGrant in the destination namespace (where supported).
- Avoid duplicated overlapping route rules and conflicting global versus regional weights. Use deterministic explicit matches, admission/policy checks and GitOps review; use supported Multi-Cluster Services only if the chosen implementation explicitly supports them.
- Inspect kubectl get gateway,httproute -A -o yaml for Accepted, ResolvedRefs and Programmed status; validate global health probes and region-specific endpoints, certificate rotation, failover, data replication and DNS TTL behavior.
- Run regional isolation drills and monitor per-region latency, availability and traffic weights. Keep data writes consistent with the failover model.

**10. How do you isolate resource consumption, networking and upgrade cycles in a multi-tenant Kubernetes platform?**

Start with a threat model: teams within one trust boundary can share clusters; mutually untrusted or regulated tenants often require separate clusters/accounts/network boundaries. Namespace isolation is not equivalent to a dedicated cluster.

- Resource: one or more namespaces per tenant; ResourceQuota for CPU/memory/storage/pod counts and LimitRange defaults; enforce requests, reasonable limits, PriorityClasses and pod security admission by policy. Dedicated node pools with taints/tolerations and affinity may isolate noisy workloads; they are not a complete security boundary.
- Network: default-deny ingress/egress NetworkPolicies on an enforcing CNI, allow DNS and approved flows, separate ingress hosts/gateways and private endpoints, use workload identity and scoped RBAC/ServiceAccounts. Protect secrets and prohibit privileged/hostPath/hostNetwork unless specifically reviewed.
- Upgrade: separate clusters for independent control-plane schedules/versions; for shared clusters, use version-compatible node pools, staged upgrades, PDBs, canary tenants and maintenance windows. All tenants share control-plane version and cluster-scoped CRDs; coordinate CRD/webhook upgrades.
- Track tenant usage, SLOs and policy audit; validate network isolation with controlled allowed/denied tests and document platform ownership.

**11. How do you troubleshoot HTTP 504 Gateway Timeout errors in a containerized application?**

A 504 typically means a gateway waited too long for an upstream response. Identify which gateway returns it and whether it is an upstream timeout, connection timeout or a client disconnect. Compare proxy access logs and trace spans with exact request times.

1. Reproduce with curl -v --max-time 60 https://app.example.com/path; test the Service and direct pod with the same request from a permitted debug pod. Compare TTFB to configured layers.
2. Inspect kubectl get pods,svc,endpointslice -n prod; kubectl describe pod POD; kubectl top pods -n prod; controller logs/upstream latency; check readiness, network retransmits, DNS and connection failures.
3. Trace application dependency calls: slow DB query/lock, exhausted connection pool, queue backlog, retries, garbage collection, CPU throttling or a node/network problem. A health endpoint may remain fast while the real route times out.
4. Mitigate by rolling back, scaling bottleneck capacity, fixing dependency/query or applying bounded timeouts, circuit breakers and load shedding. Align timeout budgets (downstream operations shorter than upstream deadline), avoid indiscriminate retry/timeout increases and confirm P95/P99, errors and throughput under realistic traffic. Azure AppGW details: [504 troubleshooting](https://learn.microsoft.com/troubleshoot/azure/application-gateway/troubleshoot-http-504-gateway-timeout).

**12. How do you size and choose the number of service mesh control planes and data planes?**

Control-plane sizing depends on number of workloads/endpoints, configuration churn, connection count, certificate issuance and failure domains rather than an arbitrary pod ratio. For Istio, start with HA istiod across nodes/zones (e.g. 2–3 replicas for a production primary, validated with load tests), resources and autoscaling. Measure CPU/memory, xDS convergence, push latency, rejected updates and certificate latency; scale or shard/revise control planes when needed.

Data plane scales with workloads: sidecar mode has an Envoy proxy per injected pod, while ambient mode uses per-node ztunnel plus optional waypoint proxies; ingress/egress gateways scale separately by traffic/connections/TLS. Account for proxy CPU/memory overhead, node capacity and throughput. Configure HPA/PDB/topology spread for critical gateway/control plane deployments and validate failure scenarios.

For multi-cluster choose multi-primary for local autonomy and resilience or primary-remote for centralized operations with explicit network/control-plane dependency. Multi-network needs east-west connectivity and trust policy. Validate supported versions, certificate trust and cross-region latency. See [Istio deployment models](https://istio.io/latest/docs/ops/deployment/deployment-models/).

**13. How do multiple pods share persistent storage across nodes?**

Use a PVC backed by storage and a CSI driver supporting ReadWriteMany (RWX) for concurrent read/write mounts on multiple nodes, for example EFS CSI on EKS, Azure Files CSI on AKS, or an appropriate NFS/managed file service. ReadOnlyMany (ROX) serves shared read-only data. ReadWriteOnce (RWO) generally permits read/write attachment to one node (multiple pods on that node may mount it); ReadWriteOncePod limits access to a single pod for supported CSI storage.

Example claim (replace storageClassName with your configured RWX class):
    
    apiVersion: v1
    kind: PersistentVolumeClaim
    metadata:
      name: shared-data
    spec:
      accessModes:
      - ReadWriteMany
      storageClassName: efs-sc
      resources:
        requests:
          storage: 10Gi

Mount shared-data via spec.volumes[].persistentVolumeClaim.claimName in each pod, with volumeMounts. Verify kubectl get pvc,pv; kubectl describe pvc shared-data; test reads/writes from pods scheduled on separate nodes. RWX does not guarantee application locking, database write safety or performance: design concurrency, permissions, throughput, backup and availability. EBS is typically zonal block storage, not a generic cross-node RWX solution.

**14. How do you back up a Kubernetes cluster and restore etcd onto a replacement control plane? How do you back up Kubernetes workloads and persistent data?**

For self-managed control planes, etcd contains Kubernetes API objects (including Secrets), not filesystem/database contents. Take encrypted, access-controlled, off-cluster snapshots and verify them periodically. Example from an authorized etcd host; supply the actual TLS paths and endpoint:
    
    ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=CA --cert=CERT --key=KEY snapshot save snapshot.db
    etcdutl snapshot status snapshot.db -w table

For disaster restore, stop API servers and isolate the failed etcd cluster to avoid split-brain. Restore a verified snapshot into a fresh directory on each replacement member with unique names and correct peer URLs/initial-cluster membership; use matching etcd tooling/version. For Kubernetes watch caches, use a revision bump and mark compacted where supported, per etcd recovery docs. Point the static pod/service configuration to restored data and bring up etcd quorum, then API servers/controllers/scheduler; verify resources, node registration and reconciliation. Back up PKI, encryption config and infrastructure/bootstrap separately. Do not test a destructive restore on production.

For workload DR, keep manifests/IaC in Git, use Velero or provider-supported backup for Kubernetes objects, CSI snapshots/file backups, and application-consistent DB backups/PITR. Restore into an isolated cluster and test RPO/RTO. Managed EKS etcd is AWS-owned; use workload backups rather than direct etcd commands. [Kubernetes etcd operations](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/).

**15. Compare rolling updates for Deployments and StatefulSets.**

A Deployment replaces interchangeable Pods via old/new ReplicaSets. RollingUpdate uses maxSurge and maxUnavailable to control capacity (percentages or integers); multiple replicas can update in parallel. It progresses based on availability and can be paused/unpaused or rolled back using revision history. PVC handling is external to the Deployment.

A StatefulSet preserves stable ordinal names, network IDs and per-replica PVCs. Its default OrderedReady RollingUpdate proceeds from highest ordinal downward, waiting for readiness before the next; the partition field can hold lower ordinals at the old version for staged updates. OnDelete updates only when pods are deleted. ControllerRevision tracks revisions. An unhealthy update can block progress and sometimes requires manual deletion of broken pods after reverting the template.

Example checks: kubectl rollout status deploy/web; kubectl rollout history deploy/web; kubectl rollout status statefulset/db; kubectl get controllerrevisions; kubectl get pvc. Before DB rollout verify leader/quorum, replication lag, version compatibility, tested data backup and failover. PDBs protect eligible voluntary evictions, not necessarily the workload controller's rollout. [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/).

**16. How do you respond to an etcd outage in managed EKS?**

Amazon EKS runs the managed control plane, including etcd across AWS-managed infrastructure. Customers do not log into the managed etcd hosts or restore their snapshots. If etcd appears unhealthy, determine whether the problem is API server endpoint/network/IAM versus a control-plane issue: try kubectl get --raw='/readyz?verbose' if the API responds; compare failures across trusted clients/subnets, run aws eks describe-cluster --name CLUSTER, inspect EKS control-plane API/audit logs (if enabled), CloudWatch and AWS Health.

Communicate incident impact: existing pods and data-plane traffic can continue if dependencies do not require API writes, but scheduling, HPA, reconciliation and rollout may degrade. Pause changes, preserve state, avoid replacing healthy workers or recreating cluster blindly. Open an AWS support incident with timestamps/region/cluster ID/error evidence through authorized support, track recovery, and if RTO requires use pre-provisioned DR cluster from IaC/GitOps and application backups. After AWS recovery verify API CRUD in a test namespace, controller progress, node readiness, pod scheduling and workload SLOs. Keep tested cross-cluster workload/PV/DB recovery plans; do not assume AWS control-plane recovery restores deleted application data.

**17. How do you plan disaster recovery for stateful container workloads? Include Kubernetes disaster recovery management.**

Define required RPO (acceptable data loss) and RTO (time to service restoration) with business owners. Inventory stateful services, PVCs, StorageClasses, databases, secrets, CRDs and external dependencies, and decide what data is authoritative. Use replication for high availability plus independent backups for deletion/corruption/ransomware; replicas alone are not backups.

- GitOps/IaC provisions cluster, IAM, networking, CSI, operators, manifests and policies; securely manage secrets and certificates.
- Database-native consistent snapshots, WAL/binlog archives and point-in-time recovery; CSI snapshots and file-level backups for PVCs with application quiescing where required. Copy encrypted backups to independent account/region per policy, with retention and access controls.
- Choose warm standby, pilot light or active-active per RTO/cost and data consistency; use cross-region replication and explicit leader fencing to avoid dual writes.
- Document restore order (infra, CRDs/operators, storage/data, services, ingress/DNS), failover and failback. Velero/provider backup can restore Kubernetes objects but verify storage separately.
- Practice in another cluster: simulate AZ/region loss, restore and validate business transactions, checksums, replication lag and recovery timing. Track backup age, success and restore test evidence.

**18. How does HPA work with StatefulSets and application-level metrics?**

HPA can target a StatefulSet through its scale subresource (apps/v1 StatefulSet). It changes desired replica count, not individual resource requests. For stateful workloads use only if application supports safe member addition/removal, rebalance, and replication. Scaling down may preserve PVCs (default behavior, configurable); ordinals and application quorum matter.

For example using a per-pod application metric from Prometheus Adapter (metric name must be exposed by custom.metrics.k8s.io):
    
    apiVersion: autoscaling/v2
    kind: HorizontalPodAutoscaler
    metadata:
      name: worker
    spec:
      scaleTargetRef:
        apiVersion: apps/v1
        kind: StatefulSet
        name: worker
      minReplicas: 3
      maxReplicas: 9
      metrics:
      - type: Pods
        pods:
          metric:
            name: requests_per_second
          target:
            type: AverageValue
            averageValue: "100"
      behavior:
        scaleDown:
          stabilizationWindowSeconds: 300

Check kubectl describe hpa worker; kubectl get --raw /apis/custom.metrics.k8s.io/v1beta1 (if installed); verify replicas and app membership. CPU/resource metrics require relevant requests, and external metrics (queue depth) may align better than CPU. Use conservative rate limits, readiness after synchronization, and operator-native logic for databases requiring controlled scale-down.

**19. How can a newly scaled StatefulSet replica serve requests when its PVC is initially empty?**

A new StatefulSet replica gets its own PVC from volumeClaimTemplates (unless an existing ordinal claim is retained and reused). Kubernetes provisions/mounts the volume but does not populate application state. The application or operator must bootstrap the replica before it becomes Ready.

Typical pattern: a headless Service exposes stable addresses such as db-0.db.prod.svc.cluster.local. Existing leader or peers provide an initial snapshot/backfill; the new member joins using native replication, replays transaction logs and catches up. Alternatively restore a verified volume snapshot or seed from object storage using an init container/operator. Use unique identity and secure credentials; avoid starting a new independent primary or serving stale data.

Set a startup probe with realistic recovery tolerance and a readiness probe that checks the replica can safely serve the intended role (e.g. replication lag within threshold). A headless service may publish not-ready addresses for discovery; use a separate client-facing Service that selects ready serving replicas. Inspect kubectl get sts,pvc,pods; kubectl describe pod DB-3; check replication/cluster membership. Scale gradually and validate read/write correctness, failover and data consistency; never assume PVC creation automatically replicates data.

**20. How do you design a stateful Kubernetes platform to survive an availability zone failure without data loss?**

Design for AZ loss at the application and infrastructure layers. Place control plane and worker capacity across at least three AZs when feasible, spread replicas with topologySpreadConstraints/anti-affinity, allocate spare capacity, and use a highly available ingress/LB. Set PDBs for planned evictions, while acknowledging they cannot prevent AZ outages.

For state, use application-native synchronous quorum replication across zones (e.g. 3 voting members with majority writes) or a storage/database service with documented multi-AZ synchronous durability. Route write traffic only to a fenced leader/quorum; some systems must reject writes during partitions to preserve consistency. A single zonal EBS PVC cannot move across AZs; use independent zonal volumes and replicated data or appropriate multi-AZ storage. Verify storage topology via WaitForFirstConsumer and pod placement.

Define "no data loss" as RPO=0 for acknowledged commits under specified failure assumptions; asynchronous replication cannot promise it. Backup independently and test restore for correlated failure. Drill one-zone isolation, measure client errors, replication lag, quorum, capacity and data integrity. Ensure DNS, external dependencies, IAM and encryption are also resilient.

**21. How does elevated etcd latency affect the API server, scheduler and controllers?**

etcd is the persistent coordination store for Kubernetes API state. Slow fsync, saturated disk, peer-network latency, quorum loss or resource contention increases API-server storage request latency. Reads/writes and watches can become slow or fail; API-server in-flight requests/queues increase. The scheduler may struggle to list/watch Pods or persist bindings, while controllers' list/watch and reconciliation loops fall behind. Existing workloads often keep running but replacements, scaling and configuration changes may be delayed.

Check kube-apiserver request duration/error rates, etcd server leader changes, wal fsync and backend commit duration, peer RTT, disk IOPS/latency and DB size. For self-managed clusters use TLS-authorized etcdctl endpoint status --cluster -w table and endpoint health; investigate OS iostat -xz 1, disk space and network. Avoid running heavy snapshots/defragmentation during an outage without a plan; defrag members sequentially and only with healthy quorum. Fix disk provisioning/network/overload, limit excessive list/watch clients and remove unnecessary objects safely. For managed EKS inspect observable API/CloudWatch signals, escalate with provider rather than accessing etcd. Validate API latency, controller queue depth and scheduling recovery.

**22. What happens when a Deployment sharing one PVC scales from one to three replicas?**

When a Deployment scales from one to three, all replicas may mount the same PVC if the template references a fixed claim. Success depends on access mode, CSI driver, node placement and application concurrency.

- RWX: multiple nodes can mount read/write; app must safely coordinate writes (permission/locking/transaction semantics).
- RWO: typically one node can mount read/write. Multiple pods on the same node may work, but scheduling to different nodes can cause Multi-Attach or mount failures (zonal block storage also restricts placement).
- RWOP: only one pod can use the claim for supported CSI volumes; extra replicas cannot successfully schedule/mount.
- ROX: shared reads only, subject to implementation.

Inspect kubectl get pods -o wide; kubectl describe pod PENDING; kubectl get pvc,pv; kubectl get volumeattachment. Check events like FailedAttachVolume, access mode and zone affinity; do not force detach a live writer. If replicas require unique storage, switch to a StatefulSet with volumeClaimTemplates and migration/backup plan. If they require shared data choose RWX file storage or external service. Do not assume replica scaling copies or shards the data.

**23. Explain Custom Resources and CRDs.**

A CustomResourceDefinition (CRD) extends the Kubernetes API with a user-defined kind. A Custom Resource (CR) is an instance of that kind; the API server stores it and supports standard CRUD, validation, RBAC and watches. A controller/operator is optional but needed for active reconciliation into real workloads. Example schema:
    
    apiVersion: apiextensions.k8s.io/v1
    kind: CustomResourceDefinition
    metadata:
      name: backups.example.com
    spec:
      group: example.com
      scope: Namespaced
      names:
        plural: backups
        singular: backup
        kind: Backup
      versions:
      - name: v1
        served: true
        storage: true
        schema:
          openAPIV3Schema:
            type: object
            properties:
              spec:
                type: object
                properties:
                  schedule:
                    type: string

After applying the CRD, create apiVersion: example.com/v1, kind: Backup with metadata.name and spec.schedule. Inspect kubectl get crd backups.example.com; kubectl api-resources --api-group=example.com; kubectl get backups. A controller must implement backup behavior and report conditions. Use structural schemas, version conversion/migration and admission policies as needed; deleting a CRD can delete its custom objects, so back them up first.

**24. How do you configure pod memory requests and limits and troubleshoot memory pressure or OOMKilled?**

Set memory requests from observed working set and scheduling headroom; the scheduler uses requests for node fit. Limits constrain container memory via cgroups; exceeding the enforced limit can trigger OOM killing. A node under pressure may also evict pods (different mechanism), based on eviction thresholds, priority and consumption relative to requests.

Example container fragment:
    
    resources:
      requests:
        memory: "256Mi"
        cpu: "250m"
      limits:
        memory: "512Mi"
        cpu: "1"

Run kubectl describe pod POD; kubectl get pod POD -o jsonpath='{.status.containerStatuses[*].lastState.terminated.reason}'; kubectl top pods --containers; kubectl describe node NODE. Compare container_memory_working_set_bytes, RSS, limit, heap/GC and node available memory over time. OOMKilled/exit 137 can reflect a limit or node OOM (137 alone is not proof); eviction events/MemoryPressure indicate node-level issues. Tune heap below container limit (including native memory), fix leaks, right-size requests/limits and spread capacity. Verify load tests, restart count, latency, memory trends and node pressure; don't blindly increase limits.

**25. How would you configure CPU-based scaling at 70% utilization, distinguishing replica scaling from CPU allocation changes?**

Use a HorizontalPodAutoscaler with CPU utilization target 70%. Utilization is CPU usage divided by requested CPU, averaged over eligible pods, not percentage of the CPU limit or node cores. Set CPU requests on relevant containers and install/verify metrics-server.

    apiVersion: autoscaling/v2
    kind: HorizontalPodAutoscaler
    metadata:
      name: web
    spec:
      scaleTargetRef:
        apiVersion: apps/v1
        kind: Deployment
        name: web
      minReplicas: 2
      maxReplicas: 10
      metrics:
      - type: Resource
        resource:
          name: cpu
          target:
            type: Utilization
            averageUtilization: 70

For 4 replicas averaging 105% of request, rough desired replicas = ceil(4 x 105/70) = 6; tolerance, missing metrics and stabilization can alter it. Verify kubectl top pods; kubectl get hpa -w; kubectl describe hpa web and load test. HPA adjusts replica count; to change CPU per pod use resource-spec changes or VPA (avoid competing autoscalers on the same CPU signal unless designed together). Cluster Autoscaler/Karpenter handles node capacity when pods cannot fit. Remove conflicting fixed replica reconciliation from GitOps.

**26. How do you troubleshoot a memory leak in a deployed service?**

A memory leak is retained memory that grows across comparable traffic cycles and does not return to a steady baseline (not merely a high cache or JVM heap reservation). Compare multiple replicas and versions; plot memory working set, RSS, heap, GC, allocations, throughput and container limit over time. Check kubectl top pod POD --containers, kubectl describe pod POD, kubectl logs POD --previous and restart/termination reason.

If suspected, mitigate first: roll back recent release, scale out if helpful, or perform controlled rolling restarts with readiness and enough capacity; preserve diagnostic evidence. Avoid raising limits indefinitely and avoid heap dumps that expose user data or fill disk. In a safe environment reproduce load and use application-native profiling: JVM JFR/heap histogram/dump, Go pprof, Python tracemalloc, Node heap snapshots as appropriate. Compare retained objects and allocation stacks; check unbounded cache, connection leaks, references/listeners, native buffers, goroutines and memory fragmentation. Fix lifecycle or bound caches, test sustained load beyond previous failure window, confirm memory plateaus, GC latency and no OOM/restart. Tune limits to memory footprint plus headroom.

**27. How do you investigate high pod CPU utilization when application logs show no errors?**

High CPU without logged errors often reflects legitimate load, busy loops, inefficient queries/serialization, GC, TLS, retry storms or throttling; absence of errors is not evidence of health.

1. Quantify: kubectl top pods -n prod --containers; kubectl top nodes; compare per-version, node and container CPU to baseline, request rate and latency. Examine CPU usage rate, cgroup throttled periods, runnable threads, HPA status and downstream metrics. Distinguish CPU usage over requests from actual saturation at limits.
2. Check scope: one pod may be hot due to sticky sessions, partitions or a bad process; all pods may indicate traffic increase or common code/dependency. Compare current and prior revisions, rollout age and traffic.
3. Use approved low-overhead profiler/APM/traces (JVM JFR, Go pprof, perf where allowed) to find hot functions, busy loops, GC or retries. Use kubectl debug where authorized if container lacks tools; avoid heavy profiling on saturated pods.
4. Mitigate via scaling, limiting load, rollback or resource tuning; fix root cause, verify cost, CPU/request, p99 latency and error budget after realistic traffic. Don't treat increasing CPU as a permanent fix.

**28. How can a new deployment cause existing pods to fail through resource exhaustion, and how do you prevent it?**

A new Deployment can contend with existing pods during rolling surge or due to underestimated requests, missing limits, memory/ephemeral disk growth, IP exhaustion, CPU throttling or priority preemption. If node memory/disk/PID pressure rises, kubelet may evict workloads; CPU contention can increase latency and trigger aggressive liveness probes. A resource-heavy rollout can also exhaust downstream DB connections.

Check kubectl get events -A --sort-by=.metadata.creationTimestamp; kubectl describe node NODE; kubectl top nodes; kubectl top pods -A --containers; kubectl describe pod FAILED; inspect OOMKilled/Evicted/FailedScheduling and resource/time correlations. Pause/rollback the offending deployment, reduce load, add safe capacity if warranted. Prevent with realistic requests/limits, quotas/LimitRanges, rollout maxSurge sized to headroom, PDBs for eligible evictions, topology spread, HPA and node autoscaling. Reserve system resources, monitor node capacity including pod IPs and ephemeral storage. Separate critical node pools/priority and cap downstream concurrency. Validate concurrent surge load in staging and production canary before full rollout.

**29. How can misconfigured HPA cause cascading failures and how do you prevent them?**

HPA can amplify outages if targets are too aggressive, requests unrealistically low, metrics unreliable, maxReplicas too large, or scale-down too quick. For example, DB latency raises in-flight requests, CPU and retries; HPA adds many pods, each opens connections, exhausting the DB further. Alternatively, transient metric drops remove capacity and trigger oscillation.

Inspect kubectl describe hpa web; kubectl get hpa -w; metrics freshness, current/desired replicas, scaling events, CPU request/usage, downstream saturation and pending pods. Stabilize by limiting requests/retries, restoring backend capacity, capping autoscale range and adjusting scaling behavior; use a verified safe replica floor. Example behavior: scaleUp policies limit percent or pods per 60s; scaleDown stabilizationWindowSeconds: 300 and conservative rates. Configure HPA using a demand signal (RPS/queue or CPU with suitable requests), bounded connection pools and backpressure; never set a fixed replica count from competing GitOps reconciliation. Pair with node autoscaler and test spikes plus dependency failure. Alert on metric unavailable, HPA maxed out, error budget and pending pods.

**30. Why can pods remain Pending after HPA scales a workload?**

HPA computes and writes desired replicas; it cannot create physical capacity or bypass scheduler constraints. A Pending pod may be unschedulable or scheduled but stuck on image pulling, mounts or initialization.

Run:
    
    kubectl describe hpa web
    kubectl get pods -l app=web -o wide
    kubectl describe pod PENDING
    kubectl get events --sort-by=.metadata.creationTimestamp
    kubectl get nodes
    kubectl get pvc

Read FailedScheduling details: insufficient CPU/memory/ephemeral storage, node selector/affinity, taints, topology spread, pod limit, unbound PVC, zone constraint or unavailable extended resources. Check namespace quotas (may prevent pods being created) and autoscaler logs/events; ensure eligible node pools can expand, cloud quotas/IPs and maximum size permit it, and requests fit instance types. If nodeName exists, investigate ImagePullBackOff, CNI, CSI and init status. Fix the identified constraint rather than reducing resource requests blindly. Verify pods become Ready, autoscaler stabilizes, endpoint count and throughput increase, and no SLO impact remains.

**31. How do you securely inject secrets into Helm charts?**

Never commit plaintext credentials to values.yaml, chart templates, Git or CI logs, and avoid passing secret values on the shell command line. Prefer the chart to reference an existing Kubernetes Secret created by an approved external secret manager, e.g. External Secrets Operator with AWS Secrets Manager/Azure Key Vault/Vault or Secrets Store CSI Driver with workload identity. Use scoped service accounts and least privilege.

Chart values:
    
    existingSecret: db-credentials

Deployment template fragment:
    
    env:
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: {{ .Values.existingSecret | quote }}
          key: password

Alternatively mount a CSI secret file so the app can reload on rotation; check provider behavior. A GitOps encrypted secret tool (SOPS/Sealed Secrets) can work with restricted decryption keys. Base64 encoding is not encryption; enable encryption at rest, restricted RBAC, audit and rotation. Helm release metadata can store rendered manifests/values, so avoid rendering plaintext secrets through the chart. Verify secret existence/key names and pod readiness without printing secret data. Plan token rotation and app restart/reload without downtime.

**32. How does `kubectl rollout undo` work internally? How do you roll back a Deployment to a specific revision using kubectl?**

Deployment rollout history is typically represented by ReplicaSets and their revision annotations. A rollback selects a retained revision's pod template and reconciles the Deployment toward that template, reusing the old ReplicaSet when possible and updating revision history. It is not an etcd snapshot restore or a reversal of database migrations, Secrets, Services or external resources.

    kubectl rollout history deployment/web -n prod
    kubectl rollout history deployment/web -n prod --revision=3
    kubectl rollout undo deployment/web -n prod --to-revision=3
    kubectl rollout status deployment/web -n prod --timeout=5m
    kubectl get rs,pods -n prod -l app=web

Without --to-revision it rolls back to the previous retained revision. revisionHistoryLimit controls how many old ReplicaSets are retained; a deleted revision cannot be restored that way. Readiness and rolling strategy determine completion. Validate image digest, readiness and API/DB compatibility; revert associated configuration separately if required. In Argo CD/Flux, rollback by reverting Git to the known-good version or coordinating reconciliation (otherwise drift correction can restore the bad spec). Capture the faulty revision evidence before rollback.

**33. Can a pod run with runAsNonRoot set to true and runAsUser set to 0?**

No, if runAsNonRoot: true is effective and runAsUser: 0 is effective for a particular container, kubelet rejects container creation because UID 0 is root. The Pod object may exist (unless admission rejects it earlier), but the container won't start; describe events typically mention that runAsUser breaks the non-root policy. Container-level securityContext can override pod-level fields. If runAsNonRoot is true and image metadata cannot establish a numeric non-root UID, startup may also be rejected; use an explicit verified numeric UID and image permissions.

Correct example:
    
    securityContext:
      runAsNonRoot: true
      runAsUser: 10001
      runAsGroup: 10001
    containers:
    - name: app
      image: example/app:1.0
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]

Use kubectl describe pod POD; check pod and container security contexts. Build the image for non-root, grant needed directory ownership (fsGroup for supported volumes where appropriate), use unprivileged ports, and test readiness. Avoid disabling policy or using root to bypass file permissions.

**34. How do you troubleshoot a database connection failure from a pod?**

Diagnose from the actual workload network and identity, not just a laptop. Check exact exception category: DNS failure, timeout, connection refused, TLS/certificate failure, authentication denied, or too many connections. Inspect app logs and configuration references without displaying passwords.

1. kubectl get pod POD -o wide; kubectl describe pod POD; kubectl logs POD -c app; check effective host/port/database name and mounted secret key names.
2. From permitted debug container in the same pod/network context: getent hosts DB_HOST or nslookup DB_HOST; nc -vz DB_HOST 5432 (PostgreSQL example); openssl s_client -connect DB_HOST:PORT -servername DB_HOST if direct TLS applies. Use database-aware client to validate auth/TLS securely. Contrast a known working pod.
3. If in-cluster: kubectl get svc,endpointslice -n DB_NS; check NetworkPolicies and DNS. For RDS/Azure/GCP inspect private DNS, subnet routing, SG/NSG/firewall, DB listener/health and workload IAM. Check connection pools, max_connections, locks, certificate expiry and credentials rotation.
4. Fix least-privilege rule/config/service endpoint, use bounded retries/backoff, verify real query and transaction flow, latency and connection error rate. Never print secrets or open DB to all networks.

**35. How do you troubleshoot a crashed application when you cannot exec into its pod?**

When an app repeatedly crashes there may be no running container to exec into. Start with preserved evidence:
    
    kubectl get pod POD -n prod -o wide
    kubectl describe pod POD -n prod
    kubectl logs POD -n prod -c app --previous
    kubectl logs POD -n prod -c app
    kubectl get events -n prod --sort-by=.metadata.creationTimestamp
    kubectl get pod POD -n prod -o yaml

Check init containers, lastState.terminated.reason/exitCode, signal, args/entrypoint, resource limits, probe failures, missing ConfigMap/Secret, mounts, dependency access and image digest. Compare last working ReplicaSet. If still present, an authorized ephemeral container via kubectl debug -it POD --image=APPROVED_DEBUG_IMAGE --target=app can inspect shared network and supported namespaces, though it cannot attach to an exited process. Use kubectl debug --copy-to=web-debug with controlled labels/command or reproduce a copy in an isolated namespace; avoid live writes and production credentials where unnecessary. Mitigate with rollback, then fix image/config/resource/probe and validate fresh pods and logs.

**36. How do you automate rollback of failed Kubernetes deployments?**

Define rollback criteria from readiness/rollout deadline and application SLOs; a Kubernetes Deployment's ProgressDeadlineExceeded condition reports stalled rollout but does not automatically revert it. Use CI/CD orchestration or a progressive delivery controller such as Argo Rollouts/Flagger for metrics-gated promotion.

Example CI logic:
    
    if ! kubectl rollout status deployment/web -n prod --timeout=300s; then
      kubectl rollout undo deployment/web -n prod
      kubectl rollout status deployment/web -n prod --timeout=300s
      exit 1
    fi

Also run smoke/health checks and compare error ratio, latency and business metrics versus baseline. Only roll back an authorized, versioned deployment managed by that pipeline; ensure concurrent changes cannot cause wrong revision and choose known-good digest/revision explicitly in production. For GitOps prefer revert and re-sync the desired commit, or use controller abort to return stable traffic and then revert bad Git state. Preserve logs, notify incident owner, avoid automatic rollback loops, and handle database changes with expand/contract compatibility. Verify stable endpoints, SLOs, and document cause. Test rollback in staging repeatedly.

**37. Does a rolling restart of a single-replica Deployment cause downtime, and what determines the restart sequence?**

A single-replica Deployment can restart without an observable interruption, but it is not guaranteed. With default rolling settings (25% maxSurge rounds up to 1 and 25% maxUnavailable rounds down to 0 for one replica), the controller can create a new pod before removing the old one, provided the new one can schedule and become Available. Once available, the old one is terminated; endpoint updates and in-flight connections require graceful draining. With Recreate or maxUnavailable=1,maxSurge=0, old pod can be removed first, causing downtime.

Use:
    
    kubectl rollout restart deployment/web -n prod
    kubectl rollout status deployment/web -n prod --timeout=5m

For reliability choose multiple replicas across nodes, readiness/startup probes, minReadySeconds, terminationGracePeriodSeconds, maxUnavailable: 0 and maxSurge: 1 (with spare capacity). Confirm correct handling of shared volumes: a sole RWO volume may prevent overlap across nodes, and RWOP forbids overlap. Test external continuous requests; evaluate endpoint propagation, sticky sessions, shutdown/drain and startup duration. A PDB alone does not guarantee no downtime during controller rolling updates.

**38. How do you troubleshoot a failed or partially applied Helm release and roll it back safely?**

Inspect the release before changing it; a failed Helm revision can contain resources already created or changed since Helm is not a transactional database.

    helm list -n prod --all
    helm status web -n prod --show-resources
    helm history web -n prod
    helm get values web -n prod
    kubectl get pods,svc,pvc -n prod
    kubectl get events -n prod --sort-by=.metadata.creationTimestamp

Avoid printing secrets from release values/manifests; check RBAC, hooks/jobs, CRDs, scheduling, admission webhooks, chart values and target version. Render the corrected chart with helm template and use helm lint; inspect differences in a safe environment. If known-good revision 4 is retained and data/schema compatible:
    
    helm rollback web 4 -n prod --wait --timeout 5m
    helm status web -n prod

For upgrades use the Helm version's supported rollback-on-failure/atomic option and wait settings (check helm upgrade --help); validate hooks/health. CRDs, persistent data and outside changes may not revert; protect backups and never delete release metadata/PVCs to force success casually. In GitOps restore desired chart/values in Git. Verify readiness, smoke traffic and revision.

**39. How do you troubleshoot pods that cannot be evicted during a node drain?**

Drain respects the eviction API and can stall if a workload's PodDisruptionBudget has disruptionsAllowed=0, another replica is unready, or replacement capacity is unavailable. Also consider DaemonSets, unmanaged Pods, local emptyDir data, finalizers, long termination hooks, and volume detach.

    kubectl get pods -A --field-selector spec.nodeName=NODE
    kubectl get pdb -A
    kubectl describe pdb PDB -n NS
    kubectl describe pod POD -n NS
    kubectl get events -A --sort-by=.metadata.creationTimestamp

Check desiredHealthy/currentHealthy and replica distribution; restore sick pods, scale workload safely or add nodes, allow replacements to become ready. Cordon then use kubectl drain NODE --ignore-daemonsets --timeout=10m (emptyDir data may require explicit --delete-emptydir-data after checking impact). Unmanaged pods require reviewed handling; --disable-eviction bypasses PDB and --force is not a harmless default. If budget policy legitimately needs a temporary change, coordinate with application owners and restore it afterward; use supported unhealthyPodEvictionPolicy where appropriate. Verify workload availability, stateful data and node maintenance, then uncordon if returning node.

**40. Which KPIs should you validate before retiring old pods after a canary or blue-green deployment?**

Use release gates based on user-facing health rather than pods merely being Running. Compare candidate with stable under comparable traffic mix, region/tenant and time windows.

- Golden signals: success/error rates (5xx, 4xx changes, timeouts), p50/p95/p99 latency, throughput, saturation CPU/memory, throttling, queue lengths, connection pools and restart/readiness.
- Business KPIs: checkout/payment success, login, job completion, data consistency, dropped messages and database replication lag.
- Infrastructure: healthy target/endpoint count across AZs, mesh retry/circuit-breaker rates, LB resets and autoscaling headroom.
- Validate metrics over enough requests/time to detect regressions; synthetic smoke and baseline/error budget thresholds supplement real traffic. E.g. candidate p95 must meet the app SLO, error rate not materially higher than stable, and no business transaction degradation (choose actual thresholds with owner).

Promote canary incrementally, or switch blue-green traffic and retain old ready capacity for a defined observation/drain window. Verify long-lived connections and backward-compatible schema/session state. If gate fails abort or shift to stable and investigate; retire old pods only after both service and data-level checks pass.

**41. How do you investigate intermittent node-induced pod termination despite passing health probes?**

Health probes assess container/app health; they do not prevent node failures, evictions or preemption. Correlate failed pod UID/reason, affected node/zone and timestamps rather than relying on restarted pod name.

    kubectl get pods -A -o wide
    kubectl describe pod POD -n NS
    kubectl describe node NODE
    kubectl get events -A --sort-by=.metadata.creationTimestamp

Look for node Ready toggles, MemoryPressure/DiskPressure/PIDPressure, unreachable/not-ready taints, kubelet heartbeat gaps, OOM/eviction, VM termination or spot interruption, node upgrades and autoscaler scale-down. Check node kubelet/runtime logs and kernel OOM/I/O errors (journalctl -u kubelet, journalctl -u containerd, dmesg under authorized node access), cloud VM/maintenance events, CNI/CSI failures and disk/IP metrics. If pods from different services fail on same node, likely host/platform issue. Cordon unhealthy node, safely drain if workloads can relocate, add capacity or replace node after evidence; do not force evict stateful writers. Prevent via stable node pools, PDBs for planned disruptions, resources/topology spread and alerts on node conditions/termination. Validate sustained healthy node and application SLOs.

**42. How do you upgrade an EKS cluster without downtime? Include updating worker nodes. Include on-premises cluster upgrades and post-upgrade validation.**

An EKS upgrade should be a planned rolling change with no intended downtime, not a guarantee. Check target version, supported upgrade path (typically one minor version step), version skew rules, EKS upgrade insights, deprecated APIs, controllers/CRDs/CSI/CNI/CoreDNS/kube-proxy compatibility and subnet/IP/quota capacity. Back up workloads and data; test in staging. Set multi-replica workloads, readiness, topology spread, PDBs and enough surge capacity; check cluster health. EKS control-plane versions cannot ordinarily be downgraded.

1. Upgrade EKS control plane and monitor the provider operation:
    
    aws eks update-cluster-version --name CLUSTER --kubernetes-version TARGET
    aws eks describe-update --name CLUSTER --update-id UPDATE_ID
    aws eks describe-cluster --name CLUSTER

2. Upgrade managed node groups to compatible Kubernetes/AMI version (one group at a time):
    
    aws eks update-nodegroup-version --cluster-name CLUSTER --nodegroup-name GROUP --kubernetes-version TARGET

Use a new launch template version for custom AMIs as appropriate. Monitor drain/PDB/capacity/health. For self-managed worker groups create target-version nodes, cordon/drain old nodes, then remove after workload validation. Upgrade compatible add-ons following EKS's version-specific order; some need pre-upgrade changes.
3. On-prem kubeadm: back up etcd/PKI/config, run kubeadm upgrade plan, upgrade control planes sequentially with kubeadm upgrade apply/node per docs, then worker kubeadm/kubelet/kubectl via package manager; cordon/drain/uncordon each and respect version skew.
4. Validate kubectl get nodes -o wide, kubectl get pods -A, API readiness, DNS/CNI, storage attach, autoscaling, ingress and synthetic/real SLOs. Roll back workloads or traffic to DR if needed, not blindly the control plane. [EKS upgrade](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html), [Kubernetes cluster upgrade](https://kubernetes.io/docs/tasks/administer-cluster/cluster-upgrade/).

**43. What are Kubernetes operators?**

An operator is a Kubernetes controller that automates application-specific lifecycle using reconciliation. It commonly watches Custom Resources created from a CRD, compares desired spec with observed state and makes idempotent changes to workloads, services, storage or external systems. It may implement domain-specific tasks such as database bootstrap, replication, backup, failover and upgrades that a generic Deployment cannot manage.

Example: a PostgreSQL operator watches a PostgresCluster CR with spec.instances: 3, creates/maintains StatefulSets or Pods, PVCs and Services, configures primary/replicas and reports status.conditions. An operator should use leader election for HA, scoped RBAC, retries/backoff, owner references/finalizers, status/conditions and supported schema versions; not all operators provide the same features or guarantees.

Inspect kubectl get crd; kubectl api-resources; kubectl get CUSTOM_KIND -n prod -o yaml; kubectl logs deploy/OPERATOR -n OPERATOR_NS; review events and child objects. When a CR is stuck, check status/errors, operator health, permissions, webhooks and controller compatibility. Do not delete a CR/finalizer without understanding deletion semantics and backup implications.

**44. How do you respond to control plane or worker node failure?**

First determine whether failure affects the control plane or data plane; use monitoring, cloud health and independent clients. If an API endpoint is unreachable, rule out DNS/auth/network issues; check API readiness, control-plane components and etcd quorum for self-managed clusters. Existing scheduled workloads may continue while API writes, scheduling and controllers degrade. For managed EKS/AKS/GKE, escalate to provider with evidence and use established DR if availability target requires it. For self-managed, preserve quorum: repair/replace the failed member or recover etcd from verified snapshot only if quorum is lost and recovery procedure calls for it; do not rebuild remaining healthy members blindly.

For worker failure: kubectl get nodes; kubectl describe node NODE; kubectl get pods -A --field-selector spec.nodeName=NODE. Inspect VM health, kubelet/runtime/network/storage. Cordon/drain only as appropriate; when node is unreachable use provider-supported replacement and verify stateful fencing before forced detach. Replica controllers reschedule pods on eligible nodes when eviction/reconciliation occurs. Ensure capacity across zones, check endpoints, PVC attach, DNS and app SLO. Capture postmortem and implement alerts, spare capacity and tested recovery.

**45. How do you ensure high availability in Kubernetes?**

Design HA across system layers, not simply a high replica count.

- Control plane: use managed multi-AZ control plane or multiple API servers behind HA LB and odd-size etcd quorum across failure domains; ensure backup/restore and certificate rotation. One failure should not remove quorum.
- Data plane: multi-AZ node pools, topology spread/anti-affinity, enough spare capacity and cluster/node autoscaling; Critical Deployments have multiple replicas, appropriate requests, readiness/startup and graceful termination. Use PDBs for planned maintenance and controlled rolling updates (maxUnavailable/maxSurge).
- Networking/DNS/ingress: redundant CoreDNS and gateways, healthy target routing, resilient network paths, TLS and health checks, and protected IAM/dependencies.
- Storage: replicated databases or zone-resilient storage per consistency/RPO; backups and tested restores are separate from replication. Avoid single-instance dependencies and zonal PVC assumptions.
- Operations: monitor SLO, golden signals, capacity, etcd/API, node conditions, backups and dependencies. Run failure drills, including node and AZ loss, and verify continuous client transactions, RTO/RPO and recovery. Multi-region DR is needed when region failure exceeds accepted risk.

**46. How do you optimize AKS costs?**

Begin with Azure Cost Management export and per-namespace workload usage/requests, e.g. kubectl top nodes, kubectl top pods -A --containers plus historical Prometheus/Container Insights data. Attribute spend to node pools, AKS tier, managed disks, network egress/LBs, observability and idle capacity. Right-size based on P95/P99 utilization and SLO, not a single snapshot.

- Use requests informed by load testing and VPA recommendations; HPA/KEDA scales demand, Cluster Autoscaler scales eligible pools. Choose appropriate VM sizes/architecture and separate system and application pools. Use Spot pools only for interruption-tolerant workloads via taints/affinity, with reliable capacity for critical services. Consider reserved capacity/savings plans for predictable usage after verifying terms and actual utilization.
- Avoid idle dev/test pools and oversized disks, clean orphaned resources only after ownership and retention checks, tune disk tier/volume lifecycle, LB and cross-zone/region traffic, logging ingestion and retention.
- Review namespaces/quotas/showback and use scheduled scale-down for nonproduction while preserving required system services. Evaluate cost per request, node bin-packing, pending pods, p99 and error budget before and after, and commit sustainable configuration in IaC. No cost reduction should quietly weaken reliability or security.

**47. How do you coordinate startup dependencies between workloads?**

Kubernetes does not ensure arbitrary cross-Deployment startup order. Workloads should tolerate dependencies being unavailable at startup or later. Use DNS Services for stable names, client retry with exponential backoff/jitter and bounded timeouts, circuit breakers and readiness probes to keep unavailable replicas out of serving endpoints. Use startup probes for slow initialization and liveness for genuinely unrecoverable app failure, not transient remote dependency outage.

Init containers are appropriate for deterministic prerequisites such as waiting for a bounded migration result or local configuration; do not block forever:
    
    initContainers:
    - name: wait-for-db
      image: busybox:1.36
      command: ["sh", "-c", "for i in $(seq 1 30); do nc -z db 5432 && exit 0; sleep 2; done; exit 1"]

TCP availability alone is not proof of app/schema readiness; use app-specific authenticated health checks where appropriate. Run DB migrations as a separate versioned, idempotent Job with locking and appropriate CI/GitOps sync ordering; don't run non-idempotent migrations in every replica. StatefulSet OrderedReady controls ordinals within a set only. Inspect kubectl describe pod POD and init-container logs; test dependency restart/failover as well as initial deploy.

**48. What happens when one of three Kubernetes control plane nodes fails?**

If a three-member etcd cluster loses one member, two remain, which is a majority (quorum = floor(3/2)+1 = 2). A healthy two-member majority can elect/maintain its leader and accept writes; API traffic can continue through surviving API servers when the HA load balancer removes the failed one and other control-plane services retain leadership. If the failed node hosted an active leader, a short election interruption is possible. This assumes etcd members actually map to the three failure domains; external etcd layouts may differ.

Existing workers generally continue; monitor API availability, controller/scheduler leader elections, etcd endpoint status/leader changes and LB target health. With self-managed etcd check authorized etcdctl endpoint health --cluster and member list; repair the failed node or safely replace that member using documented procedure, keeping quorum. Do not remove healthy members or introduce duplicate identities; if another member fails, writes lose quorum and reconciliation usually stops. Keep etcd snapshots/PKI secured, test restore, and ensure capacity across failure domains. Managed control-plane repair belongs to the cloud provider.

**49. How do you troubleshoot an unhealthy EKS node group before deploying workloads? Include preventive steps after diagnosing an unhealthy node group.**

Check EKS managed node group status and issue codes before deploying:
    
    aws eks describe-nodegroup --cluster-name CLUSTER --nodegroup-name GROUP --query 'nodegroup.{Status:status,Issues:health.issues,ASG:resources.autoScalingGroups,Subnets:subnets}'
    kubectl get nodes -o wide
    kubectl get pods -n kube-system -o wide

If NodeCreationFailure or no nodes, inspect EC2/ASG activity, launch template AMI/user data/bootstrap logs, IAM node role and access entry/aws-auth authorization appropriate to cluster auth mode, endpoint access, subnet routes/NAT or VPC endpoints, security groups and DNS. Confirm free subnet IPs, instance quota/capacity and sufficiently compatible kubelet/AMI. For registered NotReady nodes inspect kubectl describe node NODE; aws-node/kube-proxy/CSI pods and kubelet/containerd logs, CNI capacity, time sync, disk and certificate errors. Validate nodes can join and pull images without broadening network/IAM excessively.

Remediate by correcting IaC, replacing bad instances/nodes with a compatible managed group after safe draining if necessary. Prevent with preflight subnet/IP/IAM/AMI checks, staging node group canary, alarms for nodegroup health, NotReady, CNI IP utilization and ASG launch errors. Confirm all intended nodes Ready across AZs, system DaemonSets ready, sample pod DNS/image/network/storage tests and autoscaling before production workloads.

**50. How do you diagnose intermittent health check failures in AKS?**

Correlate failures by probe type, endpoint, node and time. A Kubernetes readiness/startup/liveness probe is different from Azure Load Balancer or Application Gateway health checks; identify which is failing first. Check kubectl describe pod POD, kubectl logs POD -c app --previous, kube events, kubectl get endpointslice and node conditions. Examine probe path, timeout, interval, HTTP vs HTTPS, port and whether it depends on unstable remote services.

For external probes inspect Azure Monitor LB/AppGW backend health, probe config, NSG/UDR/firewall and CNI; test the exact probe path locally in pod and through Service/ingress using matching Host/SNI. Check AppGW with az network application-gateway show-backend-health -g RG -n APPGW; for AKS service LB inspect health probe annotations/config, healthCheckNodePort and externalTrafficPolicy: Local. Intermittent issues may correlate to one node/AZ, rolling termination, CPU throttling, GC pauses, DNS, SNAT exhaustion, or backend latency. Compare percentiles and trace samples. Fix health logic or bottleneck rather than blindly increase timeouts; set startup protection and realistic thresholds, run rolling-load tests and verify stable backend health, readiness and SLO.

**51. How do you investigate recurring ten-second latency spikes every fifteen minutes in AKS without recent code changes?**

A precise 15-minute periodicity suggests a scheduled or lifecycle event rather than assuming a new code deploy. Establish a baseline using timestamped p95/p99, request traces and per-zone/node/pod metrics. Determine if the 10-second spike is in gateway, service mesh, DNS, app, DB or network by comparing TTFB and trace spans; check if all routes/pods spike or a subset.

- Check kubectl get cronjob -A; jobs/events aligned to UTC timestamps, scheduled maintenance, backups, autoscaler, log/metrics collection, certificate/token refresh and DNS/cache TTL behavior. Compare Azure Activity Log, AKS node/VMSS events, Azure Monitor and dependency metrics.
- Inspect CPU throttling, memory/GC, disk I/O, network/SNAT connections, node drops, DNS failures, DB scheduled jobs/locks and connection pool renewal. Profile only where approved; capture traces before/after an expected spike.
- Validate hypotheses one at a time in staging or through safe isolation: stagger a known periodic job, adjust pool limits/cache or add capacity; don't disable maintenance/security based on correlation alone. If vendor network suspected, document timestamps, regions, node IDs and traces for support.
- Measure multiple 15-minute windows after mitigation, verify p99 and business transactions; document causal evidence and alerts.

**52. How do you perform zero-downtime database migrations in distributed applications?**

Use expand-and-contract and deploy schema changes separately from application versions so old and new code can run concurrently.

1. Expand: additive nullable columns/tables/indexes or compatible fields; use online DDL where the database supports it. Avoid long locks and destructive changes. Back up and test restore; rehearse on realistic data with lock/replication monitoring.
2. Migrate: deploy application version that tolerates both schemas, optionally dual-write with idempotency and consistency checks; backfill in throttled batches, checkpoint progress and compare row counts/checksums. For distributed systems handle event compatibility and transactional outbox/CDC when appropriate.
3. Cut over: use feature flags or staged canary/blue-green, route reads/writes carefully; verify data integrity, query latency, error rate, replication lag and business flows. Keep old path compatible during rollback window.
4. Contract only after all old clients are retired and verified (drop legacy column/index or remove old writes in later release). Use a versioned migration Job/pipeline with locking and least privilege, not a migration launched simultaneously in every Pod.

If deployment fails, revert application/feature flag against compatible schema; destructive schema rollback can lose data, so plan forward fix or tested PITR/restore with business owners. No zero-downtime claim without validation.

**53. How do you diagnose a NotReady worker node beyond basic kubectl checks when the other 29 nodes are healthy?**

One bad worker among 30 suggests a host-specific issue; establish comparison with healthy nodes in the same pool/zone. Inspect Ready reason, last heartbeat, lease, taints and conditions:
    
    kubectl describe node NODE
    kubectl get lease NODE -n kube-node-lease -o yaml
    kubectl get pods -A --field-selector spec.nodeName=NODE
    kubectl get events -A --sort-by=.metadata.creationTimestamp

If authorized for node access, collect:
    
    systemctl status kubelet containerd
    journalctl -u kubelet --since "-30min"
    journalctl -u containerd --since "-30min"
    df -h; df -i; free -m; uptime
    dmesg -T | tail -100
    ip addr; ip route

Use crictl info/ps to check runtime. Check certificate expiration/time sync, connectivity/TLS to API endpoint and DNS, CNI logs/IP allocation, storage IO/pressure and VM NIC/syslog/cloud health. Compare kubelet/runtime versions, routes/security rules and resource use. Cordon node, gracefully drain after checking PDB/local data and stateful fencing; repair or replace using node-group procedure, not blind restarts of all 30 nodes. Verify node Ready, network/runtime health, workload rescheduling and events; monitor recurrence.

**54. What prerequisites and infrastructure decisions are needed when migrating a monolith to Kubernetes microservices?**

Before migration, inventory the monolith's boundaries, dependency graph, database ownership, traffic profiles, session/storage, release coupling, security/compliance and SLO/RPO/RTO. Decide whether splitting is justified versus first containerizing the monolith; Kubernetes does not automatically make microservices reliable.

- Platform: select managed EKS/AKS/GKE or on-prem based on operational needs, regions and account/VPC topology; private subnets/CNI/IP sizing, node types/autoscaling, registry, ingress/Gateway/TLS/DNS, RBAC/workload identity, secrets, policy, network segmentation, storage/CSI and DR.
- Application: define bounded services/APIs, ownership, resilience (timeouts, idempotency, retries), externalize sessions, dependency discovery, independent data migration/consistency, queues where helpful, resource requests/limits and probes.
- Delivery: IaC, versioned images, CI quality/security scans/SBOM, Helm/Kustomize, GitOps, progressive delivery and rollback. Build observability (logs/metrics/tracing and per-service SLO), on-call/runbooks and cost controls.
- Migration: strangler pattern, route selected features through new services gradually; compare functionality/performance/data, canary and keep compatible rollback. Test staging, load/chaos, schema migration and DR. Avoid big-bang cutover or shared database disruption without explicit plan.

**55. How do you troubleshoot a failing or terminating application pod in GKE during deployment?**

On GKE inspect failing pod and Deployment revision before changing it:
    
    kubectl get pods -n prod -o wide
    kubectl describe pod POD -n prod
    kubectl logs POD -n prod -c app --previous
    kubectl get events -n prod --sort-by=.metadata.creationTimestamp
    kubectl describe deployment web -n prod
    kubectl rollout status deployment/web -n prod --timeout=2m

For Pending check FailedScheduling, node capacity, affinity/taints and PVC. For ImagePullBackOff check image digest/Artifact Registry permissions and network. CrashLoopBackOff: examine termination reason/exit code, config, dependencies, entrypoint and probes; OOMKilled compare memory metrics/limits. For Terminating, inspect deletionTimestamp, finalizers, preStop/terminationGracePeriod, volume detach and node reachability; avoid force deletion, especially stateful pods, until writer is fenced. Review GKE Cloud Logging and Metrics (kubelet/container logs, node pool events), IAM/Workload Identity Federation, CNI and GKE release/upgrade events. Standard versus Autopilot changes node access and resource policy. Mitigate by rolling back known-good image/config or safely replacing unhealthy node through GKE. Verify readiness, endpoints, external calls and stability. [GKE CrashLoopBackOff guidance](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/crashloopbackoff-events).

**56. Describe how you optimized Kubernetes deployment configurations and your role.**

Use STAR (Situation, Task, Action, Result) and describe only work you actually performed; the following is a practice scenario to adapt, not claimed personal experience.

Situation: An application experienced slow deployments and latency spikes because resource settings were inconsistent, readiness inaccurate and replicas unevenly distributed. Task: improve rollout safety and capacity utilization without reducing reliability. Action: collect workload metrics and baseline deployment time, p95 latency, error rate, restarts and resource usage. Set right-sized requests/limits; add startup/readiness probes, graceful shutdown, rolling strategy maxSurge: 1/maxUnavailable: 0 and enough capacity; distribute pods across nodes/zones, add HPA and PDB, and standardize Helm values by environment. Commit via reviewed GitOps workflow, test load and rollback, and monitor rollout metrics. Commands: kubectl top pods --containers; kubectl describe hpa web; kubectl rollout status deploy/web; kubectl get endpointslice. Coordinate with app owners and SREs on thresholds and rollback.

Result: compare measured before/after values for deployment duration, error ratio, p95, OOM/restarts and resource cost; cite actual measured figures only. Explain what you personally owned, one challenge, trade-off and what you would improve next. If this was a lab, say so directly.

**57. How do you troubleshoot an application inaccessible to end users despite configured Ingress?**

Trace every hop from public client to app. "Ingress configured" does not ensure controller exists, load balancer provisioned, route accepted or backend healthy.

    dig +short app.example.com
    curl -sv https://app.example.com/path
    kubectl get ingress -n prod -o wide
    kubectl describe ingress web -n prod
    kubectl get ingressclass
    kubectl get svc,pods,endpointslice -n prod
    kubectl get events -n prod --sort-by=.metadata.creationTimestamp

Check DNS points to correct public LB and port 443/80 is reachable; test with curl --resolve app.example.com:443:LB_IP https://app.example.com/path when IP known. Confirm certificate/SNI/hostname, rules/pathType/rewrite and correct IngressClass/controller reconciliation. Inspect cloud target health, SG/NSG/firewall/WAF, subnet scheme and LB listeners. Validate Service selector/ports/targetPort, ready EndpointSlices and app binds correct address. From permitted debug pod curl the Service and Pod with the real path/Host; review NetworkPolicy, mesh mTLS, DNS and backend logs. 404 often route mismatch; 502/503 often upstream/endpoint issue; 504 timeout; 403 auth/WAF; connection timeout may be firewall/routing. Fix only failing hop, reconcile GitOps, check external and internal synthetic tests, TLS, metrics and business transactions.

> Coverage: 191 of 191 question groups. Complete (18 Beginner, 116 Intermediate, 57 Advanced).

#### Additional official technical references

- [Kubernetes debugging pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)
- [Horizontal pod autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- [Pod disruptions and eviction](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)
- [Istio multicluster traffic management](https://istio.io/latest/docs/ops/configuration/traffic-management/multicluster/)
- [Azure Application Gateway ingress troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/azure/application-gateway/ingress-controller-troubleshoot)
- [Amazon EKS managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html)
