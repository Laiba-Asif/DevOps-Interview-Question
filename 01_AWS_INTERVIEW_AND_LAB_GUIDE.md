# AWS Interview and Hands-on Lab Guide

**Priority: Very high for the Hybytes Junior DevOps Engineer role**

This guide covers AWS fundamentals, practical console/CLI tasks, interview questions and safe lab exercises. You should be able to explain and perform the core tasks, not just recognise service names.

## 1. AWS fundamentals

### Q1. What is AWS?
Amazon Web Services is a cloud platform providing on-demand services such as compute, storage, networking, databases, identity, monitoring and managed containers. Customers pay according to service usage and pricing model.

### Q2. What is the difference between a Region and an Availability Zone?
A Region is a separate geographic area. An Availability Zone (AZ) is an isolated location within a Region, generally made up of one or more data centres. Deploying across AZs can improve availability.

### Q3. What is the shared responsibility model?
AWS is responsible for security **of** the cloud (physical facilities, hardware and underlying managed infrastructure). The customer is responsible for security **in** the cloud, such as IAM permissions, data, OS patching on EC2, network rules and application configuration. The split varies by service.

### Q4. What is the difference between scalability and elasticity?
Scalability is the ability to handle increased workload by adding resources. Elasticity is automatically or dynamically adjusting resources as demand changes.

## 2. IAM — identity and access management

### Q5. What are IAM users, groups and roles?
- **User:** An identity that can represent a person or workload, often with long-term credentials.
- **Group:** A collection of IAM users to which permissions can be attached.
- **Role:** An identity with permissions that trusted principals can assume to obtain temporary credentials.

Prefer roles and temporary credentials for workloads instead of embedding long-term access keys.

### Q6. What is an IAM policy?
A JSON document defining permissions. Common elements include `Effect`, `Action`, `Resource`, and sometimes `Condition` and `Principal` (for resource-based policies).

### Q7. What is least privilege?
Grant only the permissions required to perform a task, only on the necessary resources, for the necessary period.

### Q8. What is the difference between an identity-based and resource-based policy?
Identity-based policies attach to users, groups or roles. Resource-based policies attach to a resource, such as an S3 bucket, and specify who can access it.

### Hands-on IAM practice
1. Inspect IAM users, roles and policies in a sandbox account.
2. Read an existing policy and identify allowed actions and resources.
3. Create a role for an EC2 workload only if the lab account permits it.
4. Attach a narrowly scoped policy and verify access.
5. Explain why an access-denied error occurs.

Never create root access keys. Enable MFA for privileged human access. Do not paste credentials into chat, terminal screenshots or Git.

## 3. EC2 — virtual servers

### Q9. What is EC2?
Elastic Compute Cloud provides resizable virtual server instances. You choose an AMI, instance type, network, storage and security configuration.

### Q10. What is an AMI?
An Amazon Machine Image is a template used to launch an instance. It includes the OS and may include configured software.

### Q11. What is an instance type?
A hardware profile defining CPU, memory, networking and other capacity characteristics.

### Q12. What is EBS?
Elastic Block Store provides persistent block storage volumes for EC2. Volumes have performance and cost characteristics and can persist independently of an instance depending on configuration.

### Q13. What is user data?
A script or configuration supplied at launch, commonly used for initial bootstrapping. On Linux EC2, cloud-init often processes user data.

### Q14. How do you connect to a Linux EC2 instance?
Use SSH with the correct private key, username, reachable network path and security-group rule. Example:

```bash
chmod 400 lab-key.pem
ssh -i lab-key.pem ubuntu@PUBLIC_IP
```

The username depends on the AMI (for example, `ubuntu` for many Ubuntu AMIs and `ec2-user` for Amazon Linux).

### Q15. An EC2 instance is running but SSH fails. What do you check?
1. Correct public IP/DNS and instance state.
2. Security group allows TCP 22 from my current public IP.
3. Network ACL permits inbound SSH and return traffic.
4. Public subnet route table has a route to an Internet Gateway.
5. Instance has a public IPv4 address or another reachable path.
6. Correct username and private key permissions.
7. OS firewall, SSH service and instance status checks.
8. Check system log or use a supported recovery method if necessary.

### EC2 CLI quick reference

```bash
aws sts get-caller-identity
aws ec2 describe-instances --region ap-south-1
aws ec2 describe-security-groups --region ap-south-1
aws ec2 describe-vpcs --region ap-south-1
aws ec2 describe-subnets --region ap-south-1
```

Always verify the active account and region before making changes.

## 4. VPC and networking

### Q16. What is a VPC?
A logically isolated virtual network in AWS where you define IP ranges, subnets, routing and network controls.

### Q17. What is CIDR?
Classless Inter-Domain Routing notation represents an IP range. For example, `10.0.0.0/16` contains a larger range than `10.0.1.0/24`.

### Q18. What is a subnet?
A subnet is an IP range within a VPC and exists in one Availability Zone. A subnet is considered public when its route table provides a route to an Internet Gateway; an instance also needs suitable addressing and security rules to be reachable from the internet.

### Q19. What is an Internet Gateway?
A horizontally scaled VPC component that enables communication between a VPC and the internet when routes and addressing are configured.

### Q20. What is a NAT Gateway?
A managed service that allows resources in private subnets to initiate outbound internet connections without accepting unsolicited inbound internet connections. NAT Gateways incur charges; understand the cost before creating one.

### Q21. Security Group vs Network ACL?

| Feature | Security Group | Network ACL |
|---|---|---|
| Scope | Network interface/resource | Subnet |
| State | Stateful | Stateless |
| Rules | Allow rules | Allow and deny rules |
| Return traffic | Automatically allowed for permitted connections | Must be explicitly allowed |

### Q22. How does an instance in a public subnet reach the internet?
It needs a public IPv4 address or other suitable public addressing, a subnet route to an Internet Gateway, and security rules permitting the traffic. DNS and host firewall configuration may also matter.

### Q23. How does a private instance reach the internet for updates?
Typically through a NAT Gateway or NAT instance, with a default route from the private subnet to it. Some services can instead be reached privately through VPC endpoints.

### VPC troubleshooting checklist
- Is the IP range correct and non-overlapping?
- Is the subnet associated with the expected route table?
- Is the required route present and active?
- Is the IGW attached?
- Does the instance have a public IP if needed?
- Do security group and NACL rules permit traffic?
- Is the service listening on the expected port?
- Is the OS firewall blocking it?

## 5. S3 storage

### Q24. What is S3?
Amazon Simple Storage Service is object storage. Objects are stored in buckets and accessed through APIs and policies.

### Q25. What are common S3 use cases?
Static assets, backups, logs, data lakes, build artifacts and application uploads.

### Q26. How do you secure an S3 bucket?
Block public access by default, use least-privilege IAM and bucket policies, enable encryption, consider versioning and logging, and avoid embedding credentials in applications.

### Q27. What is S3 versioning?
It preserves multiple versions of an object, helping recover from accidental overwrite or deletion. It can increase storage costs.

### CLI practice

```bash
aws s3 ls
aws s3 mb s3://UNIQUE-LAB-BUCKET --region ap-south-1
aws s3 cp ./sample.txt s3://UNIQUE-LAB-BUCKET/
aws s3 ls s3://UNIQUE-LAB-BUCKET/
```

Only use a bucket name you control. Delete test objects and the bucket after practice.

## 6. Load balancing and Auto Scaling

### Q28. What is an Application Load Balancer?
An ALB operates at Layer 7 (HTTP/HTTPS) and routes requests to targets using rules such as host- or path-based routing.

### Q29. What is a target group?
A logical group of targets (such as EC2 instances, IP addresses or supported services) that a load balancer routes traffic to. Health checks determine target health.

### Q30. What is an Auto Scaling Group?
It maintains a desired number of instances and can scale based on policies. It can replace unhealthy instances and distribute instances across configured AZs.

### Q31. A target is unhealthy. What do you check?
Health-check path, port, protocol, application response, target security group, load-balancer security group, listener/rule configuration, application logs and whether the app binds to the correct interface.

## 7. CloudWatch and monitoring

### Q32. What is CloudWatch?
AWS monitoring and observability service for metrics, logs, alarms and dashboards.

### Q33. What is the difference between metrics and logs?
Metrics are numerical time-series measurements, such as CPU utilisation. Logs are timestamped event records, such as application errors.

### Q34. What is a CloudWatch alarm?
An alarm evaluates a metric or expression against a threshold over evaluation periods and can trigger configured actions.

### Q35. What would you monitor on an EC2 application server?
CPU, memory (with an agent where needed), disk utilisation, network traffic, status checks, application health, HTTP error rate and latency. CPU and basic EC2 metrics are available by default at standard monitoring intervals; memory generally requires an agent.

## 8. Containers and managed AWS services

### Q36. What is ECR?
Elastic Container Registry is a managed registry for storing and retrieving container images.

### Q37. ECS vs EKS?
ECS is AWS's container orchestration service. EKS is managed Kubernetes. Choose based on platform requirements, existing skills, ecosystem and operational complexity.

### Q38. What is Fargate?
A serverless compute option for running containers with ECS or EKS without managing the underlying EC2 worker instances.

### Q39. What is RDS?
A managed relational database service. AWS handles many administrative tasks, but customers still manage data, access, configuration choices and application-level resilience.

## 9. AWS CLI and credentials

```bash
aws --version
aws configure list
aws sts get-caller-identity
aws configure get region
aws ec2 describe-regions --output table
```

Use named profiles for separate environments:

```bash
aws configure --profile lab
aws sts get-caller-identity --profile lab
aws s3 ls --profile lab
```

Prefer IAM Identity Center or role-based temporary credentials where available. Do not commit `~/.aws/credentials`.

## 10. Practical AWS lab sequence

Complete these in a sandbox account with permission to create resources.

### Lab A — inspect before changing
- Identify account and region.
- List VPCs, subnets, route tables and security groups.
- Explain which subnet is public and why.
- Identify any resources that may incur ongoing cost.

### Lab B — EC2 deployment
- Launch a small permitted instance using an approved AMI.
- Restrict SSH to your current IP.
- Connect with SSH.
- Install Nginx or Docker.
- Deploy a simple static page.
- Verify with `curl` and a browser.
- Inspect service logs if it fails.

### Lab C — S3
- Create a private bucket with a unique name.
- Upload and retrieve a harmless test file.
- Inspect access controls and encryption.
- Remove test data and bucket after practice.

### Lab D — monitoring
- Inspect EC2 metrics.
- Explain why memory may require an agent.
- Create a test alarm only if permitted.
- Remove the alarm and any paid resources after the lab.

### Lab E — networking diagnosis
Given a web server that cannot be reached, check route, public addressing, security group, NACL, host firewall, service state and listening port in a logical order.

## 11. Common interview questions

**Q40. Why should an application use an EC2 IAM role instead of access keys?**  
The role provides temporary credentials automatically and avoids storing long-lived secrets on the server.

**Q41. What is the difference between stopping and terminating EC2?**  
Stopping shuts down the instance while normally retaining attached EBS volumes. Terminating deletes the instance; EBS deletion depends on the volume's delete-on-termination setting.

**Q42. What is high availability?**  
Designing a system to remain available despite component or AZ failures, using redundancy, health checks and appropriate failover.

**Q43. What is disaster recovery?**  
A strategy to restore services after a major disruption, with defined recovery time objective (RTO) and recovery point objective (RPO).

**Q44. What is an AWS VPC endpoint?**  
A way to privately connect a VPC to supported AWS services without requiring internet or NAT access for that service path.

**Q45. What is the difference between a public and private IP?**  
A public IP is internet-routable; a private IP is used within private network ranges and is not directly routed over the public internet.

## 12. Before finishing any AWS lab

- Confirm the correct AWS account and region.
- Record resources created.
- Check cost implications.
- Remove temporary instances, load balancers, NAT Gateways, unattached volumes, snapshots, elastic IPs/public IPv4 resources and other lab resources as appropriate.
- Verify no resources remain unintentionally.
- Never delete resources belonging to another person or shared environment.
