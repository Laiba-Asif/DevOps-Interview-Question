# FinOps, Monitoring, Alerting and Troubleshooting Guide

## 1. FinOps fundamentals

### Q1. What is FinOps?
FinOps is a collaborative practice combining engineering, finance and business teams to understand, manage and optimise cloud spending while maintaining business value.

### Q2. Why does FinOps matter in DevOps?
Cloud resources can be created quickly and may continue to cost money when idle. Engineers can improve cost efficiency by right-sizing, scheduling, tagging, selecting suitable architectures and removing unused resources.

### Q3. What is an underutilised resource?
A resource whose capacity is consistently much greater than workload demand. Examples include an oversized EC2 instance or an unattached volume. Assess workload patterns before changing it.

### Q4. What is right-sizing?
Selecting resource capacity that matches actual workload needs while preserving performance, resilience and headroom.

### Q5. What is the difference between cost optimisation and cost cutting?
Cost optimisation improves value and efficiency without blindly reducing capacity. Cost cutting may reduce spend but can damage reliability or performance if done without analysis.

## 2. Practical AWS cost awareness

Review:
- EC2 instance hours and instance family/size.
- EBS volumes, snapshots and unattached volumes.
- NAT Gateway hourly and data-processing charges.
- Load balancer hourly and capacity-related charges.
- Public IPv4 address charges where applicable.
- S3 storage class, requests and data transfer.
- Data transfer between regions/AZs and to the internet.
- Managed Kubernetes and other service-specific charges.

### Q6. How would you identify unused resources?
Use billing reports and cost tools alongside resource inventory. Check ownership tags, utilisation metrics, age, attachments, traffic and application dependencies. Confirm with the owner before deletion.

### Q7. What is a tag strategy?
A consistent set of metadata keys such as `Environment`, `Owner`, `Project`, `CostCenter` and `ManagedBy`. Tags support ownership, filtering, automation and cost allocation.

### Q8. What is a budget alert?
A notification when actual or forecasted spend reaches a configured threshold. It does not automatically stop resources unless a separate control/automation is deliberately configured.

### Q9. What is the risk of deleting an apparently unused resource?
It may be required for disaster recovery, scheduled workloads, backups, failover or another team's dependency. Validate ownership and impact before deletion.

## 3. Monitoring fundamentals

### Q10. What is monitoring?
Collecting and evaluating system signals to understand health, performance and availability.

### Q11. Metrics vs logs vs traces?
- Metrics: numeric time-series values, such as CPU or request rate.
- Logs: timestamped event records.
- Traces: follow a request across components and show timing/dependencies.

### Q12. What is an alert?
A notification generated when a monitored condition meets a defined rule. Good alerts should be actionable and have an owner/runbook.

### Q13. What is the difference between availability and reliability?
Availability is whether a service is usable at a given time. Reliability is the ability to perform correctly over time, including handling failures and maintaining expected behaviour.

### Q14. What are SLIs, SLOs and SLAs?
- SLI: measured indicator, such as successful request percentage.
- SLO: target for an SLI over a period.
- SLA: formal service commitment, often with consequences if not met.

## 4. Alert response process

When an alert arrives:
1. Acknowledge and identify severity.
2. Check whether users are affected.
3. Check dashboards, recent deployments and related alerts.
4. Follow the runbook.
5. Mitigate safely within your authority.
6. Escalate promptly if impact is high or the fix is uncertain.
7. Communicate status and record actions.
8. After resolution, document root cause and prevention work.

Do not silence or disable alerts just because they are noisy without understanding the impact.

## 5. Common troubleshooting scenarios

### Scenario A: CPU is high
Check process-level CPU, traffic, recent releases, scheduled jobs and system logs. Determine whether the cause is expected load, inefficient code or a runaway process. Scale only after understanding impact and options.

### Scenario B: Disk is full
```bash
df -h
df -i
sudo du -xhd1 /var 2>/dev/null | sort -h
sudo journalctl --disk-usage
```
Find the cause before deleting anything. Check logs, container storage, temporary files and inode usage. Do not delete unknown database or application files.

### Scenario C: Application is down
Check process/service status, logs, port listening, recent changes, dependencies, disk/memory, DNS, firewall and load-balancer health.

### Scenario D: Website returns 502
A reverse proxy or load balancer could not obtain a valid response from its upstream. Check upstream health, host/port, app process, network access, timeouts and logs.

### Scenario E: Deployment is failing
Check pipeline logs, image/tag, configuration/secrets, permissions, health checks, resource availability and whether the previous version can be restored safely.

## 6. Documentation and runbooks

A useful runbook includes:
- Service name, purpose and owner.
- Architecture and dependencies.
- Dashboard and alert links.
- Common symptoms and diagnostic commands.
- Safe mitigation steps.
- Escalation contacts/roles.
- Rollback instructions.
- Verification steps.
- Last reviewed date.

Do not put passwords, access keys or private tokens in documentation.

## 7. Practical checklist

- [ ] Explain FinOps in your own words.
- [ ] Identify common AWS cost sources.
- [ ] Explain how you would validate an unused resource.
- [ ] Explain tags and cost allocation.
- [ ] Distinguish metrics, logs and traces.
- [ ] Explain alert response and escalation.
- [ ] Diagnose high CPU, full disk, 502 and failed deployment.
- [ ] Write a short runbook for an Nginx service.
