# Hybytes Junior DevOps Engineer — Preparation Pack

A practical, question-and-answer study pack aligned with the supplied Junior DevOps Engineer job description.

## Study order

1. `01_AWS_INTERVIEW_AND_LAB_GUIDE.md` — highest priority
2. `02_DOCKER_GUIDE.md`
3. `03_TERRAFORM_IAC_GUIDE.md`
4. `04_KUBERNETES_GUIDE.md`
5. `05_CICD_GITHUB_ACTIONS_GUIDE.md`
6. `06_NETWORKING_GIT_BASH_PYTHON.md`
7. `07_FINOPS_MONITORING_TROUBLESHOOTING.md`
8. `08_INTERVIEW_SCENARIOS_AND_MOCK_LAB.md`

Keep using your existing `LINUX_INTERVIEW_GUIDE.md` for Linux administration.

## How to study each topic

For every topic:
- Understand the explanation; do not memorise blindly.
- Run the commands in a safe lab.
- Explain what each command changes and how to verify it.
- Practise troubleshooting one failure.
- Close the notes and reproduce the task from memory.

## Safety rules for cloud labs

- Prefer free-tier eligible resources where appropriate, but always verify current pricing.
- Set a small budget alert; alerts do not automatically stop spending.
- Never expose SSH, databases or admin ports to `0.0.0.0/0` unless a short-lived controlled test specifically requires it.
- Do not store access keys in Git or source code.
- Check region, instance type, storage and data-transfer costs before creating resources.
- Delete resources after each lab and verify that dependent resources are gone.
- NAT Gateways, load balancers, public IPv4 addresses, EBS volumes, snapshots and data transfer can incur charges.

## Suggested repository structure

```text
hybytes-junior-devops-preparation/
├── README.md
├── 01_AWS_INTERVIEW_AND_LAB_GUIDE.md
├── 02_DOCKER_GUIDE.md
├── 03_TERRAFORM_IAC_GUIDE.md
├── 04_KUBERNETES_GUIDE.md
├── 05_CICD_GITHUB_ACTIONS_GUIDE.md
├── 06_NETWORKING_GIT_BASH_PYTHON.md
├── 07_FINOPS_MONITORING_TROUBLESHOOTING.md
└── 08_INTERVIEW_SCENARIOS_AND_MOCK_LAB.md
```

## JD coverage

| JD requirement | Main file |
|---|---|
| AWS/cloud infrastructure | 01 |
| Docker | 02 |
| Terraform/IaC | 03 |
| Kubernetes | 04 |
| CI/CD | 05 |
| Linux, networking, Git, scripting | 06 + existing Linux guide |
| FinOps, monitoring, alerts | 07 |
| Troubleshooting, communication, lab | 08 |
