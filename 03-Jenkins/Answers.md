# Jenkins — Answers

### Beginner

**1. What is a webhook, and how is it used in CI/CD?**

A webhook is an HTTP callback emitted by a source system when an event occurs. GitHub sends a push or pull-request event to Jenkins, which validates the request and schedules the appropriate job or branch indexing. Configure the GitHub webhook endpoint (commonly `/github-webhook/` with the GitHub plugin), choose events, and use HTTPS and a shared secret where supported. Check delivery status in GitHub and Jenkins logs. Unlike polling, webhooks normally trigger work promptly without repeated repository queries.

**2. Compare declarative and scripted Jenkins pipelines.**

Declarative Pipeline uses a structured `pipeline { agent any; stages { ... } }` syntax, with built-in `when`, `post`, `options` and validation. Scripted Pipeline uses Groovy control flow, typically `node { stage('Build') { sh 'make' } }`, allowing more dynamic logic. Declarative is easier to standardize; scripted is useful for complex orchestration. Both use Pipeline steps and the CPS execution engine. Use shared libraries for complex reusable logic rather than large script blocks.

**3. What is a publisher in Jenkins?**

A publisher is a post-build action that reports or distributes build results, such as JUnit test reports, archived artifacts or notifications. In freestyle jobs configure Post-build Actions; in Pipeline use steps such as `junit 'target/surefire-reports/*.xml'` and `archiveArtifacts artifacts: 'target/*.jar', fingerprint: true`. Place reporting in `post { always { ... } }` where appropriate, so failed tests still produce reports. Publishing artifacts is distinct from deploying them.

**4. What is Jenkins Blue Ocean?**

Blue Ocean is an alternative Jenkins interface for visualizing Pipeline stages, parallel branches and build results. It makes pipeline failures easier to locate but does not replace the underlying Pipeline engine or Jenkinsfile. It is not the focus of active feature development; use maintained alternatives such as Pipeline Graph View when appropriate. Access controls remain those of Jenkins.

**5. What is Jenkins?**

Jenkins is an extensible automation server commonly used for CI/CD. A controller schedules jobs and manages configuration, while agents execute builds in workspaces. Pipelines are usually stored as Jenkinsfiles in Git. A typical workflow checks out code, compiles, tests, scans, publishes an immutable artifact and deploys it. Plugins integrate SCM, credentials and deployment systems. Secure the controller, use isolated agents and back up configuration.


### Intermediate

**1. Explain your end-to-end Jenkins CI/CD pipeline.**

An end-to-end example starts with a GitHub PR webhook, checks out the exact commit, restores dependency caches, builds and runs unit tests, publishes reports, runs SonarQube and dependency scans, builds a container, scans it and pushes its immutable digest to ECR. Deploy to staging, run smoke tests, then approve production promotion of the same digest through GitOps. Monitor health and revert the Git change on failure. Use credentials binding and post-build cleanup. Describe actual project experience separately from this illustrative design.

**2. How do you configure branch-specific deployments? Explain setting up a GitHub multibranch pipeline.**

Create a Multibranch Pipeline with GitHub Branch Source, configure repository credentials and discovery of branches/PRs, and commit a Jenkinsfile. Use `when { branch 'develop' }` for development and `when { branch 'main' }` for release stages. PR builds should test without receiving production secrets. Protect main and require approval before promotion. Configure GitHub webhooks and verify branch indexing. Branch conditions apply to multibranch jobs; a normal pipeline may need explicit branch parameters.

**3. How do you configure a Jenkins multibranch pipeline, and why choose it over a normal SCM pipeline?**

A multibranch job automatically discovers branches containing a Jenkinsfile and creates independent child jobs. Install the relevant branch-source plugin, add the repository and credentials, configure discovery and orphaned-item retention, and run Scan Multibranch Pipeline Now. Webhooks trigger indexing or builds. Unlike a single Pipeline from SCM job, it tracks branch-specific Jenkinsfiles and PR metadata without manually creating jobs. Restrict untrusted fork builds and avoid exposing credentials to PR code.

**4. Write a declarative Jenkins pipeline and explain agent, environment and post blocks. Explain the agent and detailed CI/CD stages.**

Example:
```groovy
pipeline {
  agent any
  environment { APP = 'parcel' }
  stages {
    stage('Build') { steps { sh 'mvn -B package -DskipTests' } }
    stage('Test') { steps { sh 'mvn -B test' } }
    stage('Archive') { steps { archiveArtifacts artifacts: 'target/*.jar', fingerprint: true } }
  }
  post { always { junit 'target/surefire-reports/*.xml' } }
}
```
Agent allocates execution capacity and workspace; environment defines scoped variables; stages organize work; post runs result-dependent actions. Production pipelines add scanning, artifact publication, deployment and verification. Use labeled agents with required tools.

**5. What are the different ways to trigger a Jenkins pipeline?**

Triggers include manual Build Now, SCM webhooks, scheduled `cron`, SCM polling `pollSCM`, upstream job completion, authenticated REST API requests and multibranch indexing. Example `triggers { cron('H 2 * * *') }` distributes nightly starts across the hour. Webhooks are preferred for commit-driven CI; polling is a fallback. Secure API tokens and avoid duplicate triggers. Scheduled builds should be idempotent.

**6. Write a Jenkins checkout stage using Git credentials.**

Example: `stage('Checkout') { steps { git branch: 'main', credentialsId: 'github-read', url: 'https://github.com/org/app.git' } }`. Store a scoped token as username/password credentials for HTTPS, or use an SSH private key with an SSH URL and host-key verification. For multibranch pipelines prefer `checkout scm` to preserve the discovered revision. Do not embed tokens in URLs or print them. Disable default checkout if performing an explicit checkout.

**7. How do you define, share and reference variables in Jenkins pipelines?**

Use `environment { APP = 'web' }` for pipeline-wide environment variables, stage-level environment for narrower scope, `params.NAME` for build parameters, and `env.BUILD_NUMBER` for Jenkins-provided values. Groovy local variables use `def`; use `env.VERSION = ...` for string values needed by later stages. Use `withEnv(['MODE=test'])` for temporary scope. In shell steps prefer single-quoted Groovy strings to allow shell expansion, particularly for credentials. Persist files with stash or artifact storage rather than relying on workspace continuity.

**8. How do you automatically trigger a downstream Jenkins pipeline after an upstream pipeline completes?**

Use the Pipeline `build` step after successful upstream work: `build job: 'deploy', parameters: [string(name: 'VERSION', value: env.BUILD_NUMBER)], wait: true, propagate: true`. Set wait false for asynchronous triggering when appropriate. Alternatively configure an upstream trigger in the downstream job. Pass immutable artifact identifiers, not workspace paths. Prevent circular triggers and decide whether downstream failure should fail the upstream build.

**9. How do you implement conditional or dynamic Jenkinsfile stages based on environment variables?**

Declarative stages can use `when { expression { env.DEPLOY_ENV == 'prod' } }` or `when { branch 'main' }`. Add `beforeAgent true` to avoid allocating an agent for skipped stages. For dynamic parallel work, construct a map of closures in a `script` block and call `parallel jobs`. Validate parameter values against an allowlist; never interpolate untrusted input directly into shell commands. Prefer predictable declarative stages for auditability.

**10. How do you configure a new Jenkins installation to connect to GitHub, including credentials and webhooks?**

Install Jenkins LTS and Git/GitHub Branch Source plugins, configure HTTPS, authentication and authorization, create a scoped GitHub credential, then create a Pipeline or Multibranch Pipeline pointing at the repository. Add a Jenkinsfile and configure a GitHub webhook to the Jenkins endpoint. Test checkout and webhook delivery, verify TLS and firewall reachability, and inspect branch indexing logs. Keep builds off the controller and restrict credentials by folder.

**11. How do you run pipeline stages in parallel? Write a parallel Jenkins pipeline example.**

Example:
```groovy
pipeline {
 agent none
 stages {
  stage('Checks') {
   parallel {
    stage('Unit') { agent { label 'linux' }; steps { sh 'make test' } }
    stage('Lint') { agent { label 'linux' }; steps { sh 'make lint' } }
   }
  }
 }
}
```
Parallel branches need independent workspaces or read-only shared inputs. Use `failFast true` on the containing stage if appropriate. Limit concurrency to available agents and publish each branch's reports separately.

**12. How do you supply environment-specific tfvars securely to a Jenkins pipeline? Discuss whether tfvars should be committed.**

Commit non-secret environment tfvars when they are safe to review; never commit passwords, tokens or private keys. Store sensitive tfvars as Jenkins secret-file credentials or retrieve values from Vault/Secrets Manager. Example `withCredentials([file(credentialsId: 'prod-tfvars', variable: 'TFVARS')]) { sh 'terraform plan -var-file="$TFVARS" -out=tfplan' }`. Protect plan artifacts and remote state because they may contain secrets. Use separate environment roles, state and approval gates; validate the selected environment.

**13. How do you schedule a Jenkins pipeline for a specific branch?**

Configure a cron trigger only in the intended branch's Jenkinsfile, or create a dedicated scheduled Pipeline from SCM pinned to that branch. In multibranch jobs a Jenkinsfile trigger can be registered independently for each discovered branch; do not assume `when` prevents the build itself from being scheduled. Use `H 3 * * 1-5` for weekday execution and document controller timezone. Verify the branch job's trigger configuration and avoid duplicate schedules.

**14. How do you implement manual approval gates before production deployment? How do you handle a production pipeline blocked by missing approvals when approvers are unavailable?**

Use `input` with a restricted submitter group, timeout and recorded approver identity before production promotion. Example `timeout(time: 30, unit: 'MINUTES') { input message: 'Deploy approved digest?', submitter: 'release-managers' }`. Avoid holding an executor during long waits by using an agent-free approval stage. If approvers are unavailable, escalate to an authorized backup or follow documented emergency change policy; never bypass approvals silently. Abort or reschedule if authorization cannot be obtained.

**15. Design a CI/CD pipeline for a Node.js application. Justify CI/CD tool selection.**

Use a pinned Node.js agent or container, checkout, `npm ci`, lint, unit tests, coverage and dependency scanning, then build the production artifact or multi-stage image. Scan and push an immutable digest, deploy staging, smoke-test, and promote through approval or GitOps. Jenkins is suitable for existing self-hosted infrastructure and custom agents; GitHub Actions may be simpler for GitHub-hosted projects. Choose based on security, integration, operational overhead and runner requirements. Cache npm downloads keyed by lockfile, not unverified node_modules.

**16. What happens if the fifth stage of a Jenkinsfile contains a syntax error? Distinguish parse-time and runtime errors.**

Declarative syntax or Groovy compilation errors anywhere in the Jenkinsfile generally prevent the pipeline from starting, so earlier stages do not run. A runtime error in stage five occurs only after preceding stages execute; later stages are normally skipped unless error handling changes flow. Use Jenkins declarative linter and test branches before merge. Inspect the console for compilation versus step exceptions. Use `post` for cleanup and reporting, and `catchError` only when continuing is intentionally safe.

**17. Compare continuous integration, continuous delivery and continuous deployment.**

Continuous integration frequently merges code and validates it through automated builds and tests. Continuous delivery keeps every validated change deployable, with production release potentially requiring approval. Continuous deployment automatically releases every qualifying change to production. Example: PR tests are CI, publishing and staging an approved image is delivery, and automatic production promotion after gates is deployment. All require fast feedback and reliable rollback.

**18. At which pipeline stage should artifacts be published to Nexus or Artifactory, and why?**

Publish immutable artifacts after compilation and required tests and quality/security gates pass, before environment deployment. For example, upload a versioned Maven JAR to Nexus using the configured Maven deploy repository or publish an image to Artifactory. Snapshot repositories can receive explicitly labeled intermediate artifacts, but production promotion should reference a validated immutable version. Record checksums, provenance and retention. Avoid rebuilding per environment.

**19. How do you integrate automated tests into CI/CD pipelines?**

Run unit tests early, then integration and contract tests with isolated dependencies, followed by staging smoke/end-to-end tests. Example `sh 'mvn -B verify'` and `post { always { junit 'target/surefire-reports/*.xml' } }`. Configure coverage and quality gates, publish reports even on failures, and parallelize independent suites. Use deterministic test data and ephemeral services. Quarantine flaky tests only with ownership and remediation deadlines; do not silently ignore failures.

**20. How do you design reusable Jenkins pipelines for ten frontend and ten backend microservices?**

Create a versioned Jenkins shared library with common checkout, build, test, scan, publish and deploy functions. Each service keeps a thin Jenkinsfile calling a library entry point with language, artifact and deployment configuration. Use separate frontend and backend templates where needed, standard agent images, consistent credential scopes and immutable artifact promotion. Multibranch jobs discover service branches. Test library changes against representative services and pin library versions to avoid breaking all twenty simultaneously.

**21. How do you troubleshoot a Jenkins pipeline that fails to push a Docker image to a registry?**

Check the exact error and verify the image tag includes the correct registry/repository. Confirm `docker image ls`, registry login, token expiry, push permissions, repository existence, DNS, TLS and disk space. For ECR refresh credentials with `aws ecr get-login-password --region REGION | docker login --username AWS --password-stdin ACCOUNT.dkr.ecr.REGION.amazonaws.com`. Check tag immutability and architecture if relevant. Retry transient network failures with bounded backoff, not authorization errors. Avoid logging secrets.

**22. When should you use one parameterized pipeline versus separate pipelines for three environments?**

Use one parameterized pipeline when environments share the same release process and differ only in validated configuration. Use separate jobs when permissions, approval policies, networks or operational ownership differ substantially. A common pattern is one CI pipeline producing an immutable artifact and separate environment promotion jobs using shared library logic. Restrict production parameters and credentials, maintain separate state, and prevent arbitrary users from selecting production.

**23. How do you automate provisioning of the deployment platform as part of CI/CD?**

Use Terraform or another IaC tool in a dedicated infrastructure pipeline. Run formatting, validation, security checks and plan, require approval for sensitive environments, then apply the reviewed plan using scoped credentials and remote state locking. Export necessary outputs to deployment configuration. Separate infrastructure and application lifecycles to avoid recreating infrastructure on every code commit. Detect drift, enforce policy and verify platform readiness before deploying applications.

**24. How do you configure a Jenkins pipeline for a Flask application?**

Use a Python agent with a pinned version. Create a virtual environment, install locked dependencies, run lint and pytest, build a wheel or container, scan it and publish to a registry. Example `sh 'python -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/pytest --junitxml=reports/tests.xml'`. Run Flask through a production WSGI server such as Gunicorn, not the development server. Deploy to staging, verify health, then promote the same artifact.

**25. Compare AWS CodePipeline and Jenkins and explain when to choose each.**

AWS CodePipeline is a managed orchestration service integrating with CodeBuild, CodeDeploy and AWS IAM. Jenkins is self-managed and highly extensible across clouds and on-premises environments. CodePipeline reduces controller maintenance and fits AWS-native workflows; Jenkins offers custom plugins, agents and pipeline flexibility but requires upgrades, security and backups. Compare total cost, compliance, integration and portability rather than assuming one is universally better.

**26. How do you integrate feature toggles into deployment pipelines?**

Feature toggles separate deployment from feature release. Deploy code with the feature disabled, enable it for internal users or a small cohort, observe metrics, then expand gradually. Store toggle configuration in an audited system such as AWS AppConfig or a feature management service. Pipeline stages can validate flag configuration and enforce approvals. Provide a kill switch, test both flag states and remove stale flags. Do not use flags as a substitute for authorization.

**27. What are Jenkins executors, and how do they work?**

An executor is a Jenkins execution slot on a node. A node with four executors can generally run four executor-requiring tasks concurrently, subject to resource constraints. Pipeline orchestration and some waiting steps do not require an executor. Configure agent labels and executor counts based on CPU, RAM and I/O. Set controller executors to zero for isolation. Use queue metrics to distinguish insufficient capacity from label or provisioning problems.

**28. What are the advantages and drawbacks of using Kubernetes pods as Jenkins agents?**

Kubernetes agents provide ephemeral, isolated build pods, elastic capacity and reproducible tool images. The Kubernetes plugin provisions pods on demand and removes them after builds. Drawbacks include image pull latency, cluster scheduling limits, ephemeral workspaces, networking issues and privileged-build risks. Use pod resource requests/limits, scoped service accounts, approved images, external caches and artifact storage. Prefer rootless builders over mounting the host Docker socket.

> Coverage: 33 of 61 question groups. Remaining questions are pending.
