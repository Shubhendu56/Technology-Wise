# Kubernetes

### Beginner

1. Explain Deployment, ReplicaSet, DaemonSet and StatefulSet. Compare a ReplicaSet and a Deployment. Explicitly compare ReplicaSet and DaemonSet. Explicitly compare DaemonSet and StatefulSet. Explicitly compare Deployment and StatefulSet. Define a Deployment. Name default DaemonSets in a typical cluster.
2. Compare PersistentVolumes and PersistentVolumeClaims.
3. Compare a pod and a container.
4. Compare a standalone Pod and a Deployment.
5. Explain Kubernetes control plane components. Explain worker components as well as control plane components and their uses. Explain controller manager responsibilities. Discuss creating clusters with Terraform.
6. Compare ClusterRole and ClusterRoleBinding.
7. Compare labels and annotations.
8. Explain Kubernetes Service types.
9. What are Kubernetes namespaces? Describe the namespace count in your project.
10. What is a ConfigMap?
11. Compare Kubernetes control plane and data plane.
12. Compare Kubernetes ConfigMaps and Secrets.
13. What is defined in a Helm values.yaml file?
14. What is a Kubernetes Service and why is it used?
15. What is a Kubernetes PersistentVolume?
16. Compare PersistentVolume and PersistentVolumeClaim in Kubernetes.
17. Which basic kubectl commands do you use daily?
18. What is a Kubernetes pod?

### Intermediate

1. What is the purpose of CNI?
2. How do you implement Kubernetes network policies?
3. How does Kubernetes service discovery work?
4. What are the roles of CoreDNS, kube-proxy and the scheduler? Explicitly compare CoreDNS and kube-proxy.
5. How do you verify that network policies are enforced by the cluster networking implementation?
6. Write microservice Deployment, Service and Ingress manifests.
7. How do you implement canary deployments in Kubernetes? How do you route 10% of traffic to a canary and evaluate its health before promotion? Include real-time monitoring and rollback.
8. How is traffic load-balanced across multiple pods?
9. How do you isolate communication between namespaces using NetworkPolicy? How do you securely enable communication between pods in different namespaces?
10. How does pod-to-pod communication work? How do you troubleshoot communication failure between two healthy pods when logs and events show no errors? Explain internal traffic routing.
11. What is a service mesh and how does it work?
12. What is Calico and how does it support Kubernetes networking?
13. How do you install and configure an Ingress controller?
14. Compare HTTP, TCP, exec and gRPC Kubernetes probes.
15. How do reverse proxies, load balancers, DNS and ingress work together to expose a three-tier application? Trace the request to the application pod.
16. How do you troubleshoot a healthy running pod that receives no user traffic?
17. Compare Ingress resources and Ingress controllers. Define Kubernetes Ingress.
18. How do you configure TLS certificates in an Ingress manifest?
19. How do you evaluate alternatives to ingress-nginx when planning a migration?
20. How do you design an Istio installation for a Kubernetes cluster?
21. Write a one-replica httpd:alpine Deployment with an exec readiness probe running stat /tmp/ready, initial delay 10 seconds and period 5 seconds.
22. When is Istio justified compared with simpler alternatives?
23. Compare Calico and AWS VPC CNI, including pod IP allocation and CIDR usage.
24. Compare Kubernetes Ingress and Gateway API.
25. Compare stateful and stateless workloads and explain how stateless applications manage data.
26. What is the Container Storage Interface (CSI)?
27. Compare static and dynamic persistent storage provisioning.
28. What name does a replacement StatefulSet pod receive when mongo-0 fails?
29. How does automatic persistent volume expansion work?
30. What is a StorageClass and how does it support dynamic provisioning?
31. Why would you deploy RabbitMQ as a StatefulSet rather than a Deployment? Why use a StatefulSet instead of a Deployment with a PVC for MySQL?
32. How do you troubleshoot a Pending pod caused by disk pressure or storage constraints?
33. How do you handle a cluster upgrade blocked by an incompatible storage plugin?
34. How do you troubleshoot a PVC stuck in Pending?
35. Why should direct writes to etcd be avoided in Kubernetes?
36. What are Kubernetes persistent volume access modes and when do you use each?
37. How do you schedule a stateful application on a specified Kubernetes node?
38. Does a StatefulSet guarantee that a replacement pod runs on the same node?
39. What limitations arise when using EBS volumes with EKS?
40. What type of database is etcd and why does Kubernetes use it?
41. How do you deploy MongoDB on EKS with persistent storage and availability?
42. What are node affinity and pod affinity? Include node anti-affinity.
43. Explain taints and tolerations. Explain why workers are tainted and how to prevent scheduling on a selected node.
44. Explain HPA and Cluster Autoscaler. Explain how to configure Cluster Autoscaler.
45. How do you limit resource usage at namespace level? Include storage quotas for five application teams.
46. How do you troubleshoot an HPA that suddenly stops scaling?
47. How do you identify and safely remove orphaned Kubernetes resources?
48. Which metrics can trigger HPA scaling?
49. Can workloads run on a Kubernetes control plane node, and what controls scheduling? Why are application pods normally not scheduled on control-plane nodes?
50. On a node with 8 vCPU and 32 GB RAM, how many pods requesting 2 vCPU and 10 GB RAM each can be scheduled, assuming no other reservations and a maximum of four replicas?
51. When should you use Vertical Pod Autoscaler?
52. Write an HPA manifest and explain its prerequisites.
53. How do you schedule recurring workloads using Kubernetes CronJobs?
54. What is CPU throttling in Kubernetes and how do you identify it?
55. How does Karpenter provision and consolidate worker nodes based on workload requirements? How do you provision Karpenter and configure node pools and resource constraints?
56. How do you troubleshoot scheduling failure due to insufficient memory?
57. How do you migrate workloads between GKE node pools safely?
58. Explain Kubernetes Guaranteed, Burstable and BestEffort QoS classes.
59. What is a PodDisruptionBudget?
60. Explain Helm chart folder structure. Describe chart contents and integration in your project. Define Helm chart.
61. How do you troubleshoot a pod stuck in Pending state?
62. How do you troubleshoot mismatched pod labels and selectors?
63. What Helm commands do you use to install or upgrade an application?
64. What is the purpose of Helm template, install and _helpers.tpl? How do you render Helm manifests and inspect the generated output?
65. Can a single running container belong to two pods?
66. What are init containers and when should you use them?
67. What happens internally when kubectl get pods runs?
68. How do you retrieve logs from a previous container instance after a restart?
69. How do you diagnose a failed Kubernetes manifest submission?
70. How do you troubleshoot failing liveness and readiness probes?
71. What is the pause container and what happens if it is removed?
72. How do you apply a Kubernetes manifest from standard input without saving a YAML file?
73. How do you deploy three images from ECR or ACR into Kubernetes using manifests?
74. Write a Deployment manifest for two Nginx replicas.
75. How do container restart policies work in Kubernetes?
76. Write a Deployment for nginx:1.25 with three replicas, container port 80 and app=web labels, and expose it through a NodePort Service with service port 8080.
77. What is the role of a container runtime in Kubernetes and how do you choose one?
78. How do you deploy one Tomcat pod on each eligible worker node?
79. Compare a Kubernetes Service and a Deployment.
80. When should multiple containers run in a single pod?
81. What happens to existing workloads and new deployments if control plane to worker connectivity fails?
82. How do you add labels and annotations to an existing pod using kubectl?
83. How do you list pods running on a particular node using kubectl?
84. Compare ReplicaSet and ReplicationController.
85. What happens when a liveness probe succeeds but a readiness probe fails?
86. How do you recover when a Kubernetes rollback itself fails?
87. Why do Deployment pod names contain a ReplicaSet hash and a generated suffix?
88. Which Kubernetes components typically run outside pods?
89. Compare init containers and sidecar containers.
90. What production-readiness settings should be included in a pod specification?
91. How do you troubleshoot CrashLoopBackOff?
92. How do you troubleshoot ImagePullBackOff?
93. How do you configure RBAC in EKS?
94. Explain rolling updates, maxSurge and maxUnavailable. Explain how rolling updates reduce deployment downtime.
95. How does Kubernetes API endpoint authentication work?
96. What happens internally when kubectl apply is executed?
97. How do you expose an application internally without NodePort or LoadBalancer?
98. How do you troubleshoot a node that cannot join a Kubernetes cluster?
99. How do you implement A/B testing for Kubernetes workloads?
100. How do you configure a stable external IP for a Kubernetes Service?
101. Compare Role and RoleBinding and configure namespace-scoped read-only access.
102. Compare Docker Swarm and Kubernetes for a three-tier application.
103. When would you choose on-premises Kubernetes rather than managed EKS?
104. When would you choose a NodePort Service instead of a LoadBalancer Service?
105. What is an OpenShift image pull secret?
106. What happens when targetPort is omitted from a Service?
107. How do you securely access a private EKS API endpoint using kubectl?
108. How do you bind Kubernetes RBAC permissions to a ServiceAccount?
109. Explain ExternalName and headless Services and their use cases.
110. What is a kubeconfig context and how do you switch between clusters?
111. How do Kubernetes resource requests and limits ensure pods receive appropriate resources? (Original assessment wording is ambiguous.)
112. What happens to stored database data when a database pod fails, with and without persistent storage?
113. How do you create and manage Kubernetes clusters across multiple regions? Include zero-downtime upgrades across regions.
114. Which command accesses a running pod, and how do you define or create a Kubernetes object?
115. Compare rolling, blue-green and canary deployments. Which would you choose for a mission-critical application and why? Explain redeployment without downtime.
116. Describe Kubernetes or EKS issues you encountered and how you resolved them.

### Advanced

1. How do you troubleshoot slow Ingress traffic?
2. How do you implement blue-green deployments? How do you implement blue-green deployments in the same namespace and switch traffic using Service selectors?
3. How do you troubleshoot a canary deployment when half of requests return HTTP 502?
4. How do you isolate HTTP 403 errors affecting external users but not internal users?
5. During a two-replica rollout, one replacement pod is healthy and the other enters CrashLoopBackOff. Which endpoints receive traffic and why?
6. How do you troubleshoot HTTP 404 from an application gateway when backend services are healthy?
7. How do you troubleshoot an AKS application across ingress, application and infrastructure layers when logs are incomplete?
8. How does Istio traffic mirroring work?
9. How do you design multi-region Gateway API routing and avoid conflicting routing decisions?
10. How do you isolate resource consumption, networking and upgrade cycles in a multi-tenant Kubernetes platform?
11. How do you troubleshoot HTTP 504 Gateway Timeout errors in a containerized application?
12. How do you size and choose the number of service mesh control planes and data planes?
13. How do multiple pods share persistent storage across nodes?
14. How do you back up a Kubernetes cluster and restore etcd onto a replacement control plane? How do you back up Kubernetes workloads and persistent data?
15. Compare rolling updates for Deployments and StatefulSets.
16. How do you respond to an etcd outage in managed EKS?
17. How do you plan disaster recovery for stateful container workloads? Include Kubernetes disaster recovery management.
18. How does HPA work with StatefulSets and application-level metrics?
19. How can a newly scaled StatefulSet replica serve requests when its PVC is initially empty?
20. How do you design a stateful Kubernetes platform to survive an availability zone failure without data loss?
21. How does elevated etcd latency affect the API server, scheduler and controllers?
22. What happens when a Deployment sharing one PVC scales from one to three replicas?
23. Explain Custom Resources and CRDs.
24. How do you configure pod memory requests and limits and troubleshoot memory pressure or OOMKilled?
25. How would you configure CPU-based scaling at 70% utilization, distinguishing replica scaling from CPU allocation changes?
26. How do you troubleshoot a memory leak in a deployed service?
27. How do you investigate high pod CPU utilization when application logs show no errors?
28. How can a new deployment cause existing pods to fail through resource exhaustion, and how do you prevent it?
29. How can misconfigured HPA cause cascading failures and how do you prevent them?
30. Why can pods remain Pending after HPA scales a workload?
31. How do you securely inject secrets into Helm charts?
32. How does `kubectl rollout undo` work internally? How do you roll back a Deployment to a specific revision using kubectl?
33. Can a pod run with runAsNonRoot set to true and runAsUser set to 0?
34. How do you troubleshoot a database connection failure from a pod?
35. How do you troubleshoot a crashed application when you cannot exec into its pod?
36. How do you automate rollback of failed Kubernetes deployments?
37. Does a rolling restart of a single-replica Deployment cause downtime, and what determines the restart sequence?
38. How do you troubleshoot a failed or partially applied Helm release and roll it back safely?
39. How do you troubleshoot pods that cannot be evicted during a node drain?
40. Which KPIs should you validate before retiring old pods after a canary or blue-green deployment?
41. How do you investigate intermittent node-induced pod termination despite passing health probes?
42. How do you upgrade an EKS cluster without downtime? Include updating worker nodes. Include on-premises cluster upgrades and post-upgrade validation.
43. What are Kubernetes operators?
44. How do you respond to control plane or worker node failure?
45. How do you ensure high availability in Kubernetes?
46. How do you optimize AKS costs?
47. How do you coordinate startup dependencies between workloads?
48. What happens when one of three Kubernetes control plane nodes fails?
49. How do you troubleshoot an unhealthy EKS node group before deploying workloads? Include preventive steps after diagnosing an unhealthy node group.
50. How do you diagnose intermittent health check failures in AKS?
51. How do you investigate recurring ten-second latency spikes every fifteen minutes in AKS without recent code changes?
52. How do you perform zero-downtime database migrations in distributed applications?
53. How do you diagnose a NotReady worker node beyond basic kubectl checks when the other 29 nodes are healthy?
54. What prerequisites and infrastructure decisions are needed when migrating a monolith to Kubernetes microservices?
55. How do you troubleshoot a failing or terminating application pod in GKE during deployment?
56. Describe how you optimized Kubernetes deployment configurations and your role.
57. How do you troubleshoot an application inaccessible to end users despite configured Ingress?
