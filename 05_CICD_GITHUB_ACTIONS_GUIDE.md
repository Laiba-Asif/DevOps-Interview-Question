# CI/CD and GitHub Actions — Interview and Practical Guide

## 1. Fundamentals

### Q1. What is CI?
Continuous Integration means developers frequently merge changes into a shared repository and automated checks build and test those changes.

### Q2. What is CD?
Continuous Delivery keeps software ready for release through automated validation. Continuous Deployment automatically releases validated changes to production. Teams sometimes use CD to mean either; clarify the intended meaning.

### Q3. What are common pipeline stages?
Checkout → install dependencies → lint → test → build → scan → package → publish artifact/image → deploy → verify.

### Q4. Why use CI/CD?
It makes delivery repeatable, provides fast feedback, reduces manual errors and improves traceability.

## 2. GitHub Actions concepts

- **Workflow:** YAML automation file under `.github/workflows/`.
- **Event/trigger:** What starts a workflow, such as push, pull request or manual dispatch.
- **Job:** A group of steps running on a runner.
- **Step:** An individual action or shell command.
- **Runner:** Machine that executes a job.
- **Action:** Reusable unit of workflow functionality.
- **Artifact:** Output retained or passed between jobs.
- **Secret:** Protected value made available to a workflow when permitted.

## 3. Basic workflow

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Show runtime
        run: |
          echo "CI job started"
          uname -a
```

For real projects, pin actions to trusted versions or immutable commit SHAs according to organisation policy, and grant only required permissions.

## 4. Build and test example

A Node.js example:

```yaml
name: Node CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: npm
      - run: npm ci
      - run: npm test --if-present
      - run: npm run build --if-present
```

Use the version supported by the project; do not blindly copy example versions into a production pipeline.

## 5. Secrets and authentication

### Q5. How should pipeline secrets be handled?
Store secrets in the platform's secret store, restrict access, avoid printing them, rotate them, and never commit them to Git.

### Q6. What is OIDC in CI/CD?
OpenID Connect can allow a workflow to obtain short-lived cloud credentials by exchanging an identity token with a trusted cloud provider. This can avoid long-lived AWS access keys. Configure trust conditions carefully.

### Q7. Why are pull-request permissions important?
Untrusted code may run in a workflow. Grant minimal permissions and do not expose deployment secrets to untrusted pull requests.

## 6. Docker pipeline concept

A common flow:
1. Checkout source.
2. Run tests.
3. Build Docker image.
4. Scan image.
5. Authenticate to ECR securely.
6. Push a versioned image.
7. Deploy through an approved process.
8. Verify deployment health.

Use commit SHA or release version tags rather than relying only on `latest`.

## 7. Deployment strategies

- **Rolling deployment:** Gradually replace old instances/Pods.
- **Blue-green:** Maintain two environments and switch traffic.
- **Canary:** Release to a small subset first, observe, then expand.
- **Recreate:** Stop old version before starting new version; simplest but may cause downtime.

## 8. Pipeline troubleshooting

### Q8. Pipeline fails but code works locally. What do you check?
Runtime versions, environment variables, dependency lockfiles, permissions, working directory, network access, OS differences, test assumptions and runner logs.

### Q9. Deployment succeeded but site is unavailable. What do you check?
Deployment status, target health, service/port mapping, ingress/load balancer, DNS, TLS, security rules, application logs and health endpoint.

### Q10. How do you make a pipeline safer?
Use branch protection, required reviews, least-privilege tokens, protected environments, approvals for production, dependency and image scanning, immutable artifacts and rollback procedures.

## 9. Hands-on checklist

- [ ] Create a workflow triggered by push and pull request.
- [ ] Run a simple shell step.
- [ ] Add project tests.
- [ ] Add a build step.
- [ ] Store a dummy non-sensitive setting as a variable.
- [ ] Explain how secrets differ from variables.
- [ ] Read and diagnose a failed workflow log.
- [ ] Describe a secure ECR push and deployment workflow.
- [ ] Explain rollback and deployment verification.
