# Networking, Git, Bash and Python — Junior DevOps Guide

Use this alongside the existing Linux interview guide.

## 1. Networking fundamentals

### Q1. What is an IP address?
A logical address used to identify an interface on an IP network. IPv4 uses 32 bits; IPv6 uses 128 bits.

### Q2. What is a subnet mask or prefix?
It identifies which bits represent the network portion of an IP address. For example, `/24` means the first 24 bits are the network prefix.

### Q3. What is DNS?
Domain Name System translates names such as `example.com` into records such as IP addresses. Common records include A, AAAA, CNAME, MX and TXT.

### Q4. What is DHCP?
Dynamic Host Configuration Protocol automatically provides network configuration such as IP address, gateway and DNS servers.

### Q5. TCP vs UDP?
TCP provides a reliable, ordered byte stream with connection management. UDP is connectionless and has lower protocol overhead but does not guarantee delivery or ordering.

### Q6. What is the difference between HTTP and HTTPS?
HTTPS is HTTP protected by TLS, providing encryption, integrity and server authentication (and optionally client authentication).

### Q7. What is a port?
A transport-layer number identifying an application endpoint. Common examples: SSH 22, HTTP 80, HTTPS 443, DNS 53, PostgreSQL 5432.

### Q8. What happens when you enter a website URL?
The client resolves the domain, establishes a network connection (TCP and TLS for typical HTTPS), sends an HTTP request, and receives a response. DNS caching, proxies, CDNs and HTTP/3 can alter details.

### Useful commands

```bash
ip addr
ip route
ip neigh
ss -tulpen
ping -c 4 example.com
dig example.com
nslookup example.com
curl -I https://example.com
curl -v https://example.com
traceroute example.com
```

`ping` may be blocked even when a service is healthy. Test the actual service and port too.

## 2. Networking troubleshooting order

When a service is unreachable, work layer by layer:
1. Is the application running?
2. Is it listening on the expected IP and port?
3. Can the local machine connect?
4. Is host firewall allowing traffic?
5. Is the route correct?
6. Are cloud security groups/NACLs correct?
7. Does DNS resolve to the expected address?
8. Is the remote service healthy?

Useful commands:

```bash
systemctl status nginx
ss -lntp
curl -v http://127.0.0.1:8080
curl -v http://SERVER_IP:8080
getent hosts example.com
```

## 3. Git fundamentals

### Q9. What is Git?
A distributed version control system that tracks changes to files and supports collaboration.

### Q10. Git vs GitHub?
Git is the version-control tool. GitHub is a hosted platform for Git repositories and collaboration features.

### Q11. What is a commit?
A recorded snapshot of repository changes with metadata and a message.

### Q12. What is a branch?
A movable reference to a line of development, allowing work to happen independently.

### Q13. Merge vs rebase?
Merge combines histories and can create a merge commit. Rebase replays commits onto a new base, creating rewritten commit IDs. Avoid rebasing commits others are already using unless the team agrees.

### Common commands

```bash
git status
git add .
git commit -m "Add deployment configuration"
git log --oneline --graph --all
git branch
git switch -c feature/health-check
git switch main
git fetch
git pull
git push
git diff
git diff --staged
git restore FILE
```

### Q14. What is `.gitignore`?
A file listing untracked files/patterns Git should ignore, such as local environment files, build output and secrets. It does not automatically remove files already tracked.

### Q15. How do you handle a merge conflict?
Inspect conflict markers, understand both changes, edit the file to the intended result, run tests, stage the resolved file and complete the merge or rebase.

### Q16. A secret was committed. Is adding it to `.gitignore` enough?
No. Revoke/rotate the exposed secret immediately, remove it from the current code, and follow the team's history-cleanup and incident process. Treat it as compromised.

## 4. Bash scripting

### Q17. Why use Bash?
To automate repetitive command-line tasks, glue tools together and perform simple system administration.

Example:

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

APP_NAME="demo"
LOG_FILE="/tmp/${APP_NAME}.log"

echo "Starting check for ${APP_NAME}"
date | tee -a "$LOG_FILE"

if command -v docker >/dev/null 2>&1; then
  echo "Docker is installed"
else
  echo "Docker is not installed" >&2
  exit 1
fi
```

### Q18. What does `set -euo pipefail` do?
- `-e`: exit on many unhandled command failures.
- `-u`: treat unset variables as errors.
- `pipefail`: a pipeline fails if a command in it fails.

There are exceptions and edge cases; understand the script rather than treating this as perfect error handling.

### Q19. What are exit codes?
A process returns a status code. Conventionally `0` means success and non-zero indicates failure.

```bash
some_command
echo "$?"
```

### Q20. What is a cron job?
A scheduled command configured through cron syntax. Use absolute paths and redirect logs where appropriate.

## 5. Python scripting basics

### Q21. Why is Python used in DevOps?
It is useful for API calls, automation, data processing, cloud SDKs, validation and operational tooling.

Example: check whether a TCP port is accepting connections.

```python
import socket

host = "127.0.0.1"
port = 8080

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
    sock.settimeout(3)
    try:
        sock.connect((host, port))
        print(f"{host}:{port} is reachable")
    except OSError as exc:
        print(f"Connection failed: {exc}")
```

### Q22. What should a safe automation script include?
Input validation, clear logging, error handling, least-privilege credentials, idempotency where possible, and a dry-run or confirmation option for destructive actions.

## 6. Practical checklist

- [ ] Explain DNS resolution.
- [ ] Explain TCP vs UDP.
- [ ] Find a listening port using `ss`.
- [ ] Diagnose a local HTTP failure using curl.
- [ ] Create a Git branch and commit a change.
- [ ] Resolve a simple merge conflict.
- [ ] Explain why secrets must not be committed.
- [ ] Write a Bash script with arguments and exit codes.
- [ ] Write a small Python health-check script.
