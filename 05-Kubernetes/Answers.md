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

> Coverage: 18 of 191 question groups. Remaining questions pending.
