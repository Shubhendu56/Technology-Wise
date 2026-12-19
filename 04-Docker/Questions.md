# Docker

### Beginner

1. What is the difference between CMD and ENTRYPOINT?
2. What is the difference between COPY and RUN?
3. Compare Dockerfile COPY and ADD.
4. Which registry does docker pull use by default, and how do you pull from a private registry?
5. Compare a Docker image and a container.
6. How do you remove Docker containers and images?
7. What is the difference between Docker and Kubernetes?
8. Compare virtual machines and Docker containers, including kernel sharing.
9. Compare docker run and docker exec.
10. Which Docker commands list running and stopped containers?
11. What is the purpose of Docker?

### Intermediate

1. Write a three-stage Dockerfile. Include basic Dockerfile instructions and reasons for multistage builds.
2. How are Docker image layers created?
3. What happens when multiple CMD or ENTRYPOINT instructions are defined?
4. How do you pass environment variables during Docker builds?
5. How do you build, tag and push an image to Docker Hub?
6. How do you manage container images during CI?
7. How do you reduce Docker image size? How do you optimize container images for fast cold starts?
8. How do you troubleshoot Docker image build failures?
9. How do you manage image versions and tags in Amazon ECR?
10. Write a Dockerfile for a Java application.
11. What happens when the application listening port differs from the Dockerfile EXPOSE port or published host port?
12. What is a Docker base image and when can FROM scratch be used?
13. How do you build, authenticate and push a Docker image to Azure Container Registry?
14. How do you create a non-root user in a Dockerfile and run the application as that user?
15. Explain Docker storage drivers.
16. Explain Docker network types and how to isolate communication between containers. What is the default Docker network when running a standalone container?
17. How do you publish a Tomcat container port 8080 on host port 9090?
18. Compare Docker volumes and explain safe use of docker prune. How do you investigate and reclaim excessive Docker disk usage without deleting required data?
19. Can Docker run inside a container? Compare Docker-in-Docker and socket mounting.
20. How do you troubleshoot packet loss inside a container when the application is accessible externally?
21. Compare Docker bind mounts and managed volumes.
22. Explain Linux cgroups and namespaces in Docker. Source term C name is ambiguous; clarify whether cgroups is intended.
23. What is Docker Compose and how do you use it for multi-container applications? Compare Docker and Docker Compose.
24. Which alternative container registries can you use when Docker Hub access fails, and how do you authenticate and push?
25. How do you containerize a legacy monolithic application?
26. How does Docker Compose depends_on work and how do you account for service readiness?
27. How do you retrieve Docker container logs?
28. Explain Docker architecture, including client, daemon and container runtime.
29. How do you roll back a failed standalone Docker container deployment?
30. How do you stream logs from a specific path inside a Docker container to S3?
31. What does privileged mode in Docker do, and what risks does it introduce?

### Advanced

1. What happens to intermediate images in a multi-stage build?
2. How do you scan Docker images during build and at registry level?
3. How do you configure Docker build caching and explain what happens to layers 6–10 when layer 5 changes?
4. Why might a container exit immediately in production even though the application works locally?
