# Jenkins

### Beginner

1. What is a webhook, and how is it used in CI/CD?
2. Compare declarative and scripted Jenkins pipelines.
3. What is a publisher in Jenkins?
4. What is Jenkins Blue Ocean?
5. What is Jenkins?

### Intermediate

1. Explain your end-to-end Jenkins CI/CD pipeline.
2. How do you configure branch-specific deployments? Explain setting up a GitHub multibranch pipeline.
3. How do you configure a Jenkins multibranch pipeline, and why choose it over a normal SCM pipeline?
4. Write a declarative Jenkins pipeline and explain agent, environment and post blocks. Explain the agent and detailed CI/CD stages.
5. What are the different ways to trigger a Jenkins pipeline?
6. Write a Jenkins checkout stage using Git credentials.
7. How do you define, share and reference variables in Jenkins pipelines?
8. How do you automatically trigger a downstream Jenkins pipeline after an upstream pipeline completes?
9. How do you implement conditional or dynamic Jenkinsfile stages based on environment variables?
10. How do you configure a new Jenkins installation to connect to GitHub, including credentials and webhooks?
11. How do you run pipeline stages in parallel? Write a parallel Jenkins pipeline example.
12. How do you supply environment-specific tfvars securely to a Jenkins pipeline? Discuss whether tfvars should be committed.
13. How do you schedule a Jenkins pipeline for a specific branch?
14. How do you implement manual approval gates before production deployment? How do you handle a production pipeline blocked by missing approvals when approvers are unavailable?
15. Design a CI/CD pipeline for a Node.js application. Justify CI/CD tool selection.
16. What happens if the fifth stage of a Jenkinsfile contains a syntax error? Distinguish parse-time and runtime errors.
17. Compare continuous integration, continuous delivery and continuous deployment.
18. At which pipeline stage should artifacts be published to Nexus or Artifactory, and why?
19. How do you integrate automated tests into CI/CD pipelines?
20. How do you design reusable Jenkins pipelines for ten frontend and ten backend microservices?
21. How do you troubleshoot a Jenkins pipeline that fails to push a Docker image to a registry?
22. When should you use one parameterized pipeline versus separate pipelines for three environments?
23. How do you automate provisioning of the deployment platform as part of CI/CD?
24. How do you configure a Jenkins pipeline for a Flask application?
25. Compare AWS CodePipeline and Jenkins and explain when to choose each.
26. How do you integrate feature toggles into deployment pipelines?
27. What are Jenkins executors, and how do they work?
28. What are the advantages and drawbacks of using Kubernetes pods as Jenkins agents?
29. How do you implement dependency and build caching in Jenkins?
30. How do you move build execution between Jenkins agents without losing required artifacts?
31. What are Jenkins shared libraries? Explain library structure, definition and invocation.
32. How do you integrate quality checks into Jenkins? How do you integrate SonarQube into Jenkins?
33. How do you manage SonarQube tokens securely?
34. How do you grant users view-only access to selected Jenkins jobs?
35. What are the tradeoffs of a standalone Jenkins server setup?
36. How do you deploy a Python application to AWS using Jenkins?
37. Which Jenkins plugins support AWS-based CI/CD and what are their roles?
38. Compare Jenkins and GitHub Actions.
39. How do you create a new Jenkins job by copying an existing job?
40. How do you establish connectivity and authentication between Jenkins and Kubernetes?
41. How do you integrate Jenkins monitoring with Nagios?

### Advanced

1. How do you troubleshoot a Jenkins pipeline that runs but does not build?
2. How would you reduce a Jenkins pipeline runtime from one hour to twenty minutes?
3. How do you troubleshoot intermittent kubectl apply timeouts during Jenkins deployment to EKS?
4. How do you diagnose memory issues in a Jenkins pipeline?
5. How do you investigate a pipeline that fails only on Tuesdays without code changes?
6. How do you manage CI/CD pipelines consistently across multiple cloud environments?
7. How do you trigger a Jenkins pipeline only after a specified number of commits have been pushed?
8. How do you design a CI/CD pipeline for both cloud and on-premises deployments?
9. How do you troubleshoot a Jenkins deployment that succeeds in development but fails in production?
10. How do you manage concurrent Jenkins builds without degrading performance?
11. How do you implement automatic rollback in CI/CD?
12. How do you troubleshoot a stuck Jenkins job?
13. How do you back up Jenkins jobs, configuration and authentication data?
14. How do you troubleshoot intermittent Jenkins artifact upload failures?
15. How do you troubleshoot and restore a failed Jenkins controller?
