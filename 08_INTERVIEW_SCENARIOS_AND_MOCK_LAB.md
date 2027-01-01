# Hybytes Junior DevOps — Interview Scenarios and Mock Lab

This guide brings the JD together. Practise answering clearly and demonstrating your reasoning. Do not claim professional experience with a tool if your exposure is from a personal lab or internship learning.

## 1. Introduction

Prepare a 60–90 second introduction covering:
- Your degree and relevant technical foundation.
- Your hands-on development/DevOps experience.
- Technologies you have used in projects or internships.
- One concrete project and what you personally implemented.
- Why you are interested in this junior DevOps role.

Be accurate about experience duration and distinguish production exposure from self-directed labs.

## 2. Questions about your experience

1. Walk me through a project you deployed.
2. What infrastructure did you personally configure?
3. What did you automate using Terraform?
4. How did you build and run your Docker containers?
5. Describe a deployment problem you faced and how you diagnosed it.
6. What did you learn from working with Linux servers?
7. Which AWS services have you actually used hands-on?
8. What would you like to learn next in DevOps?

Use this structure for experience answers: **Situation → Task → Action → Result → Learning**.

## 3. Technical scenario questions

### Scenario 1: A website is unreachable after deployment. What do you do?
Start by checking whether the application and service are running. Inspect logs, listening ports and local curl. Then check container/Pod health, reverse proxy, target health, DNS, firewall and cloud network rules. Compare recent changes and roll back if impact is significant and rollback is safe.

### Scenario 2: An EC2 instance is running but you cannot SSH into it.
Check instance address and state, SSH username/key, security group, subnet route, Internet Gateway, NACL, host firewall and SSH daemon. Avoid opening SSH to the whole internet as a quick fix.

### Scenario 3: A Kubernetes Pod is CrashLoopBackOff.
Use `kubectl describe pod`, current and previous logs, events, exit code, probes, configuration, secrets and resource limits. Identify the root cause before restarting repeatedly.

### Scenario 4: A Terraform plan wants to destroy a resource.
Stop and inspect the plan. Identify why replacement/destruction is proposed, check state and configuration, ask the owner if the resource is shared, and do not apply until the change is understood and approved.

### Scenario 5: Cloud costs suddenly increase.
Check cost breakdown by service, account, region and tags; compare with previous periods; identify new or growing resources and data transfer. Verify with owners and metrics before changing or deleting anything.

### Scenario 6: A CI pipeline fails.
Identify the failing job and exact step. Read the full error, compare environment and dependency versions, check secrets/permissions and reproduce locally if possible. Make the smallest fix and rerun relevant tests.

### Scenario 7: An alert fires outside working hours.
Follow severity and on-call procedures. Acknowledge, assess customer impact, inspect dashboards/logs, mitigate within authority, escalate and communicate. Record actions and hand over clearly.

## 4. Communication questions

**How do you handle something you do not know?**  
I clarify the expected outcome, inspect logs and documentation, break the problem into smaller checks, test safely and ask for help with the evidence I have collected if needed. I do not make risky production changes based on guesses.

**What if you make a mistake?**  
I report it promptly, focus on reducing impact, follow the incident process, help restore service and document what happened so it can be prevented.

**How do you prioritise tasks?**  
Customer and production impact, severity, security risk, urgency, dependencies and agreed deadlines.

## 5. Mock practical lab

Perform in a disposable local environment or an explicitly authorised cloud sandbox. Do not run these tasks in an employer's account unless the assessment explicitly authorises them.

### Part A — Linux and networking
- Check OS, CPU, memory and disk.
- Find a listening port.
- Check service status and logs.
- Test an HTTP endpoint with curl.

### Part B — Docker
- Build a small web image.
- Run it with a published port.
- Inspect logs.
- Diagnose an intentionally incorrect port mapping.

### Part C — AWS
- Identify account and region.
- Inspect VPC, subnet and security-group configuration.
- Explain how an EC2 web server becomes reachable.
- Explain IAM role use and least privilege.
- Inspect CloudWatch metrics.

### Part D — Terraform
- Format, initialise, validate and plan a small configuration.
- Explain each planned change.
- Do not apply unless the sandbox permits it.

### Part E — Kubernetes
- Deploy a web workload.
- Expose it through a Service.
- Inspect Pods and events.
- Diagnose an invalid image tag.
- Roll back a deployment.

### Part F — CI/CD
- Explain or create a workflow that checks out code, tests it and builds an artifact/image.
- Explain how secrets and deployment credentials are protected.

## 6. Self-assessment rubric

Rate each item:
- 0 = cannot explain yet
- 1 = can explain with notes
- 2 = can explain without notes
- 3 = can perform independently and troubleshoot

| Skill | Score (0–3) |
|---|---:|
| IAM and least privilege | |
| EC2 and SSH | |
| VPC and routing | |
| Security Groups and NACLs | |
| S3 | |
| CloudWatch | |
| Docker build/run/logs | |
| Docker networking/volumes | |
| Terraform workflow/state | |
| Kubernetes Deployments/Services | |
| Pod troubleshooting | |
| CI/CD pipeline | |
| Git | |
| Bash/Python basics | |
| FinOps and cost awareness | |
| Incident communication | |

Prioritise any essential JD topic scored 0 or 1.

## 7. Final readiness checklist

- [ ] I can explain every skill on my CV honestly.
- [ ] I can use AWS Console and CLI without blindly copying commands.
- [ ] I can explain VPC routing and security.
- [ ] I can launch and troubleshoot a basic Linux EC2 server.
- [ ] I can build and run a Docker image.
- [ ] I understand Terraform plan, state and safe changes.
- [ ] I can deploy and troubleshoot a basic Kubernetes workload.
- [ ] I understand a CI/CD workflow from commit to deployment.
- [ ] I can write a small Bash or Python automation.
- [ ] I understand basic cloud cost drivers.
- [ ] I can communicate uncertainty and escalate responsibly.
- [ ] I can complete a practical task without relying on an LLM, while following assessment rules.
