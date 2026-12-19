# Docker — Answers

### Beginner

**1. What is the difference between CMD and ENTRYPOINT?**

CMD provides default arguments or a default executable; ENTRYPOINT defines the main executable. With exec-form ENTRYPOINT ["python","app.py"] and CMD ["--port","8080"], running the image without arguments uses both; supplying --port 9090 replaces CMD. Use --entrypoint to override ENTRYPOINT itself. Prefer JSON exec form so the application receives termination signals directly. Shell form invokes a shell and can complicate argument handling and signal forwarding.

**2. What is the difference between COPY and RUN?**

COPY transfers files from the build context or another build stage into the image. RUN executes a command during the build and records filesystem changes in a layer. For example, COPY requirements.txt /app/ followed by RUN pip install -r /app/requirements.txt installs dependencies. Neither is a runtime instruction. Use .dockerignore to exclude secrets and unnecessary files, and order stable dependency steps before frequently changing source code.

**3. Compare Dockerfile COPY and ADD.**

COPY is the predictable choice for transferring local files or files from another stage. ADD also supports automatic extraction of recognized local tar archives and remote URL or Git sources in supported builders. ADD does not automatically extract remote tar archives. Prefer COPY unless ADD's additional behavior is explicitly needed; verify checksums for remote content and pin versions to make builds reproducible.

**4. Which registry does docker pull use by default, and how do you pull from a private registry?**

Docker defaults to Docker Hub when an image name has no registry hostname; nginx typically resolves to docker.io/library/nginx:latest. For a private registry, authenticate and use the fully qualified image name:
```bash
docker login registry.example.com
docker pull registry.example.com/team/app:1.0
```
Use scoped tokens or credential helpers, and prefer immutable digests for production. For authentication failures check registry hostname, permissions, token expiration and TLS trust.

**5. Compare a Docker image and a container.**

An image is an immutable packaged filesystem and configuration used to create containers. A container is an instance of that image with runtime configuration and a writable layer. Multiple containers can share the same image layers while maintaining independent writable state. Example: docker pull nginx downloads an image; docker run -d nginx creates and starts a container. Store durable data in volumes rather than relying on the writable layer.

**6. How do you remove Docker containers and images?**

Stop and remove a container using docker stop myapp followed by docker rm myapp. Remove an unused image with docker image rm app:1.0. Use docker ps -a and docker images to identify resources first. An image referenced by a container may not be removable without removing the dependent container. Avoid force removal and broad prune operations until dependencies and persistent data are verified.

**7. What is the difference between Docker and Kubernetes?**

Docker builds and runs containers on a host; Kubernetes orchestrates containerized workloads across a cluster, handling scheduling, desired replica counts, service discovery, rolling updates and recovery. Docker images can run on Kubernetes through OCI-compatible runtimes such as containerd. Kubernetes does not require Docker Engine on worker nodes. A typical pipeline builds an image with Docker, pushes it to ECR, and deploys it to EKS.

**8. Compare virtual machines and Docker containers, including kernel sharing.**

A VM virtualizes hardware and runs its own guest kernel and operating system. Linux containers isolate processes using namespaces and cgroups while sharing the host Linux kernel. Containers usually start faster and consume less overhead, but kernel sharing creates a different isolation boundary. VMs are useful for stronger workload separation or different guest kernels. Docker Desktop commonly runs Linux containers inside a Linux VM on non-Linux hosts.

**9. Compare docker run and docker exec.**

docker run creates and starts a new container from an image. docker exec launches an additional process inside an already running container. For example, docker run -d --name web nginx starts a new service, while docker exec -it web sh opens a shell in that container. Exec requires a running container and an available executable. Changes made interactively are not a reproducible deployment strategy; rebuild the image instead.

**10. Which Docker commands list running and stopped containers?**

Use docker ps (or docker container ls) for running containers and docker ps -a for all containers, including exited and created containers. Filter with docker ps -a --filter status=exited. Use docker inspect NAME to examine exit status and configuration, and docker logs NAME to investigate failures. docker images lists images, not containers.

**11. What is the purpose of Docker?**

Docker packages application code, dependencies and runtime configuration into portable images. This improves consistency across development, testing and production and enables repeatable CI/CD. Docker Engine manages images, networks, volumes and containers. A typical workflow is docker build -t app:1.0 ., docker run --rm -p 8080:8080 app:1.0, then push the tested image to a registry. Containers still require security updates, resource limits and persistent storage planning.


### Intermediate

**1. Write a three-stage Dockerfile. Include basic Dockerfile instructions and reasons for multistage builds.**

A three-stage build separates compilation, verification and runtime. Example for a Maven project with a single executable JAR:
```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY pom.xml .
COPY src ./src
RUN mvn -B -DskipTests package
FROM build AS test
RUN mvn -B verify
FROM eclipse-temurin:21-jre AS runtime
WORKDIR /app
COPY --from=test /src/target/*.jar app.jar
USER 10001:10001
EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]
```
FROM selects a base, WORKDIR sets the directory, COPY transfers files, RUN executes build commands, USER sets runtime identity and ENTRYPOINT starts the app. The final stage depends on the test stage, ensuring tests execute. Adapt the artifact path if multiple JARs exist. Pin approved base digests and scan the final image.

**2. How are Docker image layers created?**

Images consist of ordered, content-addressed filesystem layers plus configuration metadata. RUN, COPY and ADD commonly produce filesystem layers; instructions such as ENV and CMD modify image configuration. Layers are shared across images when their digests match. At runtime the storage driver presents a merged view with a writable container layer. Deleting a file in a later layer does not remove its bytes from earlier layers, so avoid adding secrets or large temporary files in the first place.

**3. What happens when multiple CMD or ENTRYPOINT instructions are defined?**

Only the last CMD and last ENTRYPOINT in a Dockerfile stage take effect. Multiple declarations do not execute sequentially. Combine an exec-form ENTRYPOINT with CMD default arguments, or use a startup script that finishes with exec "$@" to preserve signal handling. Inspect the effective settings with docker image inspect IMAGE. For multiple independent services, use separate containers rather than stacking startup commands.

**4. How do you pass environment variables during Docker builds?**

Use ARG for build-time parameters and ENV for values that should persist in image configuration and runtime defaults.
```dockerfile
ARG APP_VERSION=1.0
ENV APP_VERSION=$APP_VERSION
```
Build with docker build --build-arg APP_VERSION=2.0 -t app:2.0 . and override runtime environment using docker run -e APP_VERSION=3.0 app:2.0. ARG scope is stage-specific. Never pass credentials through ARG or ENV during builds; use BuildKit secret mounts such as RUN --mount=type=secret,id=token and docker build --secret id=token,src=token.txt .

**5. How do you build, tag and push an image to Docker Hub?**

Create a Docker Hub repository, authenticate with a scoped access token, build and push:
```bash
docker login
docker build -t myuser/myapp:1.0 .
docker push myuser/myapp:1.0
docker pull myuser/myapp:1.0
```
To retag an existing image use docker tag app:1.0 myuser/myapp:1.0. In CI use --password-stdin and a secret store. Scan before publishing, use commit-based tags, and deploy by digest where possible.

**6. How do you manage container images during CI?**

CI should build once, test the exact artifact, scan it, generate an SBOM and publish an immutable tag or digest. Use commit SHA tags and optionally release tags; avoid relying on mutable latest. Promote the same digest across environments rather than rebuilding. Authenticate using short-lived credentials, configure registry retention policies and preserve rollback images. Sign images and verify signatures at deployment where supported. Clean ephemeral runner caches without deleting required artifacts.

**7. How do you reduce Docker image size? How do you optimize container images for fast cold starts?**

Use multi-stage builds, a minimal compatible runtime base, .dockerignore and production-only dependencies. Combine package installation and cache cleanup in the same RUN instruction; avoid copying build tools into the runtime. Prefer slim or distroless images where compatible; Alpine may introduce musl compatibility issues. Optimize startup separately through lazy initialization, dependency reduction and application profiling. Measure compressed image size, pull time and readiness latency; smaller images alone do not guarantee faster application initialization.

**8. How do you troubleshoot Docker image build failures?**

Reproduce the build with docker build --progress=plain -t app:debug . and identify the failing instruction. Check build context, .dockerignore, file paths, permissions, base image architecture, registry authentication, DNS and dependency availability. Use --target to isolate a build stage and --no-cache selectively to diagnose stale cache. For package failures inspect exact error output and lockfiles. Avoid disabling TLS or security checks as a workaround; fix the underlying cause and rerun CI.

**9. How do you manage image versions and tags in Amazon ECR?**

Use immutable ECR tags or deploy by image digest. Authenticate using aws ecr get-login-password --region REGION piped into docker login --username AWS --password-stdin ACCOUNT.dkr.ecr.REGION.amazonaws.com. Tag and push the image using the full repository URI. Inspect versions with aws ecr describe-images --repository-name app. Enable tag immutability where appropriate, scanning and lifecycle policies that retain approved rollback versions. Use IAM roles with repository-scoped permissions.

**10. Write a Dockerfile for a Java application.**

Example for an executable Maven-built Java application:
```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY pom.xml .
COPY src ./src
RUN mvn -B verify
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /src/target/*.jar app.jar
USER 10001:10001
EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]
```
Build with docker build -t java-app:1.0 . and run with docker run --rm -p 8080:8080 java-app:1.0. Adjust the JAR path and Java version to the project. Configure JVM memory appropriately for container limits, externalize secrets and add application health checks.

**11. What happens when the application listening port differs from the Dockerfile EXPOSE port or published host port?**

EXPOSE is image metadata; it does not publish a port or change the application's listening port. If the application listens on 8080, docker run -p 9090:8080 app maps host 9090 to container 8080 regardless of EXPOSE. Mapping to the wrong container port fails unless another process listens there. The app must normally bind to 0.0.0.0 rather than only localhost. Check docker port, docker logs and listening sockets with ss -lntp where available.

**12. What is a Docker base image and when can FROM scratch be used?**

A base image supplies the initial filesystem and runtime environment for subsequent instructions. FROM scratch starts with an empty filesystem and is suitable for self-contained binaries, such as statically linked Go programs. It contains no shell, package manager or CA certificates by default. Copy required certificates, timezone data or libraries explicitly, and use a numeric non-root UID. For dynamically linked applications choose a compatible minimal runtime image instead.

**13. How do you build, authenticate and push a Docker image to Azure Container Registry?**

Create an Azure Container Registry and authenticate with Azure CLI:
```bash
az login
az acr login --name myregistry
docker build -t myregistry.azurecr.io/app:1.0 .
docker push myregistry.azurecr.io/app:1.0
```
Use the actual login server returned by az acr show --name myregistry --query loginServer -o tsv. In CI prefer workload federation or managed identity and the appropriate repository push permissions. Avoid enabling the registry admin account unnecessarily; verify the pushed digest and scan the image.

**14. How do you create a non-root user in a Dockerfile and run the application as that user?**

For a Debian-based image:
```dockerfile
RUN groupadd -g 10001 app && useradd -u 10001 -g app -M app
WORKDIR /app
COPY --chown=10001:10001 . .
USER 10001:10001
```
Ensure the application can read its files and write only required directories. Use a non-privileged listening port such as 8080. Verify with docker run --rm --entrypoint id IMAGE if id exists. Non-root execution reduces impact of compromise but should be combined with dropped capabilities, read-only filesystems where feasible and runtime security controls.

**15. Explain Docker storage drivers.**

Storage drivers manage image layers and container writable layers. On Linux, overlay2 commonly uses OverlayFS to merge lower read-only layers with an upper writable layer; modern installations may instead use containerd snapshotters. Copy-on-write copies a file into the upper layer when modified. Inspect docker info for the active backend. Use volumes for write-intensive or persistent data because writable layers are tied to the container lifecycle. Changing storage backends requires migration planning.

**16. Explain Docker network types and how to isolate communication between containers. What is the default Docker network when running a standalone container?**

The default network for standalone docker run is bridge. User-defined bridge networks provide container-name DNS and better isolation. Host mode shares host networking, none disables normal network connectivity, overlay connects Swarm services across hosts, and macvlan/ipvlan provide specialized connectivity. Create separate networks with docker network create frontend and docker network create backend; attach only necessary services. Publish only required ports and enforce host firewall rules. Compose creates a project-specific network by default.

**17. How do you publish a Tomcat container port 8080 on host port 9090?**

Run docker run -d --name tomcat -p 9090:8080 tomcat:10.1. Access http://localhost:9090 and inspect docker port tomcat. Some official Tomcat images do not include a deployed ROOT application by default, so an HTTP 404 can indicate a working server without an application. Deploy the intended WAR and verify logs. Bind to 127.0.0.1:9090:8080 if access should be local only.

**18. Compare Docker volumes and explain safe use of docker prune. How do you investigate and reclaim excessive Docker disk usage without deleting required data?**

Named volumes are Docker-managed persistent storage; anonymous volumes receive generated names. Bind mounts expose a host path. Start investigation with docker system df -v, docker ps -a, docker volume ls and docker builder du where supported. Identify unused images, stopped containers, build caches and large logs. Use targeted docker image prune or docker builder prune after reviewing impact. docker system prune removes unused resources; -a broadens image deletion and --volumes can remove unused anonymous volumes. Never prune required data volumes without verified backups and dependency checks. Configure log rotation and registry retention.

**19. Can Docker run inside a container? Compare Docker-in-Docker and socket mounting.**

Docker-in-Docker runs a separate daemon inside a container, often requiring privileged mode or a carefully configured rootless alternative. Socket mounting gives a container access to the host daemon through /var/run/docker.sock; it shares host images and containers and effectively grants powerful host control. Neither is safe for untrusted builds by default. Prefer isolated ephemeral runners, rootless BuildKit or remote builders with scoped access. Avoid exposing an unauthenticated Docker API.

**20. How do you troubleshoot packet loss inside a container when the application is accessible externally?**

First establish whether loss affects real application traffic or only ICMP. Compare host and container tests using ping, curl, ip route and ip -s link where available. Inspect docker network inspect, bridge interfaces, MTU mismatch, DNS, firewall/NAT rules, conntrack exhaustion and host CPU pressure. Use authorized packet captures on relevant interfaces and compare retransmissions. External accessibility does not rule out intermittent internal routing issues. Correct the identified MTU, routing or resource problem and retest under representative load.

**21. Compare Docker bind mounts and managed volumes.**

A bind mount maps a specific host path into a container, useful for local development and host configuration. A named volume is managed by Docker and is generally easier to migrate and manage for persistent application data. Example: docker run -v appdata:/data IMAGE versus docker run --mount type=bind,src=/srv/config,dst=/config,readonly IMAGE. Bind mounts depend on host layout and may expose sensitive files; volumes still require backups and access controls.

**22. Explain Linux cgroups and namespaces in Docker. Source term C name is ambiguous; clarify whether cgroups is intended.**

Namespaces isolate process views of resources such as PID, network, mount, IPC, UTS and user IDs. Cgroups account for and constrain resource consumption such as CPU and memory. For example, docker run --memory=512m --cpus=1 IMAGE applies resource limits. Namespaces provide isolation while cgroups provide resource governance; neither alone is a complete security boundary. The term C name is ambiguous and could mean DNS CNAME, which is unrelated; clarify the interviewer’s intended term.

**23. What is Docker Compose and how do you use it for multi-container applications? Compare Docker and Docker Compose.**

Docker Compose defines multi-container applications in YAML and manages their lifecycle using Docker Engine. Example:
```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
  redis:
    image: redis:alpine
    volumes:
      - redisdata:/data
volumes:
  redisdata:
```
Run docker compose up -d, docker compose ps and docker compose logs. Services share a project network and resolve each other by service name. docker compose down removes containers and networks; avoid -v unless data deletion is intended. Compose is not a multi-node orchestrator.

**24. Which alternative container registries can you use when Docker Hub access fails, and how do you authenticate and push?**

Alternatives include Amazon ECR, Azure ACR, Google Artifact Registry, GitHub Container Registry and self-hosted Harbor. Authenticate using the provider's scoped token or workload identity, tag the image with the registry hostname and push. Example: docker login ghcr.io, docker tag app:1.0 ghcr.io/org/app:1.0, docker push ghcr.io/org/app:1.0. Ensure CI and deployment environments trust and can reach the alternative registry. Mirror approved base images and verify digests, licenses and scan results.

**25. How do you containerize a legacy monolithic application?**

Inventory runtime dependencies, configuration, ports, filesystem writes, scheduled jobs and external services. Build a reproducible image using a compatible base and run the application in the foreground. Externalize configuration and secrets, move persistent data to volumes or managed services, and emit logs to stdout/stderr. Add health checks, resource limits and non-root execution where possible. Test integration, load, shutdown and recovery before migrating traffic gradually. Containerization does not require immediately splitting the monolith into microservices.

**26. How does Docker Compose depends_on work and how do you account for service readiness?**

Short-form depends_on controls startup ordering, not application readiness. Long-form depends_on with condition: service_healthy waits for a dependency's configured healthcheck; service_completed_successfully can gate on a one-shot job. For example, configure a PostgreSQL healthcheck using pg_isready and set the application dependency condition to service_healthy. Applications still need connection retries and backoff because dependencies can fail after startup. Validate with docker compose ps and logs.

**27. How do you retrieve Docker container logs?**

Use docker logs --tail 100 --timestamps CONTAINER for recent output and docker logs -f CONTAINER to follow it. Use --since 10m to narrow the time window. Compose supports docker compose logs -f SERVICE. Docker logs normally reads stdout/stderr through a compatible logging driver; files written only inside a container may not appear. Configure structured logging, rotation and centralized collection, and avoid printing secrets.

**28. Explain Docker architecture, including client, daemon and container runtime.**

The Docker CLI communicates with dockerd over a Unix socket or secured remote API. The daemon manages images, containers, networks and volumes and delegates container lifecycle operations to containerd, which typically uses an OCI runtime such as runc. The runtime configures namespaces, cgroups and mounts before starting the process. Registries store and distribute images. Inspect docker version and docker info to diagnose client/daemon connectivity and runtime configuration.

**29. How do you roll back a failed standalone Docker container deployment?**

Keep the previous known-good image digest and deployment configuration. If the new container fails, inspect logs and health, then stop or remove only the failed instance and recreate the previous version with the same approved ports, environment, networks and volumes. For minimal downtime, start the previous version on an alternate port and switch a reverse proxy after validation. Confirm data/schema compatibility before rollback. Never assume reverting an image reverses database migrations.

**30. How do you stream logs from a specific path inside a Docker container to S3?**

Prefer having the application write to stdout/stderr and using a collector such as Fluent Bit to deliver logs to S3. For an existing file path, mount the log directory into a collector read-only, configure a tail input with persistent offset tracking, buffering and S3 output, and grant scoped IAM permissions. Use encryption, retention policies and retry handling. Alternatively send logs to CloudWatch Logs and configure an appropriate delivery pipeline to S3. Avoid embedding AWS keys or relying on periodic docker cp for reliable streaming.

**31. What does privileged mode in Docker do, and what risks does it introduce?**

--privileged grants broad Linux capabilities, device access and relaxes several default isolation controls. It can enable operations that compromise the host, particularly when combined with sensitive mounts. Use only for explicitly justified trusted workloads. Prefer specific --cap-add permissions, --device mappings, rootless containers and restricted seccomp/AppArmor or SELinux policies. Never grant privileged mode to arbitrary CI jobs or untrusted images.


### Advanced

**1. What happens to intermediate images in a multi-stage build?**

Multi-stage builds produce a final image containing only the selected final stage and artifacts explicitly copied from earlier stages. Earlier stages and their layers may remain in the builder cache but are not necessarily tagged standalone images or included in the final image. BuildKit can skip unused stages. Use docker build --target build to export a specific stage and docker builder prune to reclaim unused cache after checking impact. Do not assume secrets are safe merely because a stage is excluded; use secret mounts.

**2. How do you scan Docker images during build and at registry level?**

Scan the final image in CI using a tool such as Trivy:
```bash
trivy image --severity HIGH,CRITICAL --exit-code 1 app:1.0
```
Define a policy for fix availability, exceptions and expiration. Generate an SBOM and scan application dependencies as well as OS packages. Enable registry scanning, for example ECR basic or enhanced scanning depending on requirements, to detect newly disclosed vulnerabilities after publication. Remediate by updating dependencies/base images, rebuilding and redeploying immutable artifacts. Scan results do not prove absence of vulnerabilities; combine with signing and runtime controls.

**3. How do you configure Docker build caching and explain what happens to layers 6–10 when layer 5 changes?**

Build cache keys depend on instructions, inputs and preceding state. In a linear Dockerfile, changing layer 5 normally invalidates cache reuse for dependent steps 6–10; independent BuildKit stages may still reuse cache, and identical resulting content can be deduplicated. Put stable dependency installation before frequently changing source files, use .dockerignore and BuildKit cache mounts. Example: RUN --mount=type=cache,target=/root/.m2 mvn -B package. For CI use buildx --cache-from and --cache-to with an approved registry cache. Never cache secrets in image layers.

**4. Why might a container exit immediately in production even though the application works locally?**

A container exits when its main process exits. Check docker ps -a, docker logs and docker inspect --format '{{json .State}}' CONTAINER for exit code, OOMKilled and errors. Common causes include a backgrounded process, wrong ENTRYPOINT/CMD, missing environment or secrets, permission failures, architecture mismatch, dependency connectivity and memory limits. Compare production image digest and configuration with local execution. Exit 137 indicates SIGKILL and may be OOM; confirm rather than assume. Reproduce with matching limits and configuration, fix the image or deployment, and validate readiness before restoring traffic.

