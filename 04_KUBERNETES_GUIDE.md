# Kubernetes Interview and Hands-on Guide

## 1. Architecture and fundamentals

### Q1. What is Kubernetes?
Kubernetes is an open-source container orchestration platform used to deploy, scale, manage and recover containerised workloads.

### Q2. What is a cluster?
A Kubernetes cluster consists of a control plane and worker nodes. The control plane manages cluster state and scheduling; worker nodes run workloads.

### Q3. What are the main control-plane components?
- **API server:** Front door for Kubernetes API requests.
- **etcd:** Key-value store for cluster state.
- **Scheduler:** Assigns pending Pods to suitable nodes.
- **Controller manager:** Runs controllers that reconcile actual state with desired state.

### Q4. What runs on a worker node?
Common components include kubelet, a container runtime and networking components (implementation depends on Kubernetes version and cluster setup).

## 2. Workload resources

### Q5. What is a Pod?
The smallest deployable Kubernetes unit. It contains one or more closely related containers sharing network and storage context.

### Q6. What is a Deployment?
A controller that manages stateless application Pods through ReplicaSets and supports rolling updates and rollbacks.

### Q7. What is a ReplicaSet?
It maintains a specified number of matching Pod replicas. Deployments usually manage ReplicaSets for applications.

### Q8. What is a StatefulSet?
A workload controller for applications needing stable identities and/or persistent storage association, such as some databases.

### Q9. What is a DaemonSet?
Ensures a Pod runs on each selected node (or a matching subset), often used for logging, monitoring or node agents.

### Q10. What is a Job or CronJob?
A Job runs work to completion. A CronJob creates Jobs on a schedule.

## 3. Services and traffic

### Q11. Why do we need a Service?
Pods are replaceable and their IPs can change. A Service provides a stable virtual endpoint for a set of Pods.

Service types:
- `ClusterIP`: Internal cluster access (default).
- `NodePort`: Exposes a port on nodes.
- `LoadBalancer`: Requests an external load balancer where supported.
- `ExternalName`: Maps a Service name to a DNS name.

### Q12. What is Ingress?
An API resource describing HTTP/HTTPS routing into a cluster. It requires an Ingress controller to implement the rules.

### Q13. Service vs Ingress?
A Service provides stable access to Pods. Ingress provides HTTP/HTTPS routing rules and normally routes to Services.

## 4. Configuration and storage

### Q14. ConfigMap vs Secret?
ConfigMaps store non-confidential configuration. Secrets are intended for sensitive values, but base64 encoding is not encryption. Configure encryption at rest and RBAC, and avoid exposing secrets in logs or Git.

### Q15. What is a PersistentVolume?
A cluster storage resource. A PersistentVolumeClaim is a request for storage by a workload.

### Q16. What are requests and limits?
Requests influence scheduling and reserve resource expectations. Limits cap resource use for supported resources; CPU is throttled and memory-limit breaches can cause OOM termination.

## 5. Probes and scaling

### Q17. Liveness vs readiness vs startup probe?
- **Liveness:** Is the container healthy enough to keep running? Failure can cause restart.
- **Readiness:** Should the Pod receive traffic? Failure removes it from ready endpoints.
- **Startup:** Has a slow-starting application completed startup? It can defer other probes.

### Q18. What is HPA?
Horizontal Pod Autoscaler adjusts workload replica count based on metrics, commonly CPU or memory when metrics are available. Resource requests are important for utilisation-based scaling.

## 6. kubectl commands

```bash
kubectl version
kubectl cluster-info
kubectl get nodes -o wide
kubectl get namespaces
kubectl get pods -A
kubectl get deployments -A
kubectl get services -A
kubectl describe pod POD_NAME
kubectl logs POD_NAME
kubectl logs POD_NAME -c CONTAINER_NAME
kubectl exec -it POD_NAME -- sh
kubectl apply -f deployment.yaml
kubectl rollout status deployment/APP
kubectl rollout history deployment/APP
kubectl rollout undo deployment/APP
kubectl get events --sort-by=.metadata.creationTimestamp
```

## 7. Example Deployment and Service

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "64Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
```

Apply and inspect:

```bash
kubectl apply -f web.yaml
kubectl get deploy,pods,svc
kubectl describe deployment web
kubectl port-forward service/web 8080:80
```

## 8. Troubleshooting scenarios

### Q19. Pod is Pending. What do you check?
`kubectl describe pod`, events, node capacity, resource requests, taints/tolerations, node selectors/affinity, PVC binding and scheduling constraints.

### Q20. Pod is in CrashLoopBackOff. What do you check?
Current and previous logs, describe output, exit code, command/args, configuration, secrets, dependencies, probes and resource limits.

```bash
kubectl logs POD --previous
kubectl describe pod POD
```

### Q21. Pod is ImagePullBackOff. What do you check?
Image name/tag, registry availability, image pull secrets, IAM/registry permissions, network access and image architecture.

### Q22. Service has no working endpoints. What do you check?
Service selector labels, Pod labels, readiness status, target port and whether Pods are running.

### Q23. Application is slow or OOMKilled. What do you check?
CPU/memory usage, requests/limits, application logs, traffic, probes, node pressure and recent deployment changes.

## 9. Hands-on lab

Use a local Kubernetes cluster (such as kind or minikube) where possible to avoid cloud costs.

- [ ] Create a namespace.
- [ ] Deploy Nginx with two replicas.
- [ ] Expose it with ClusterIP.
- [ ] Use port-forward to test it.
- [ ] Scale to three replicas.
- [ ] Update the image and inspect rollout status.
- [ ] Roll back a deployment.
- [ ] Add ConfigMap configuration.
- [ ] Configure readiness and liveness probes.
- [ ] Cause a safe failure (wrong image tag) and diagnose it.
- [ ] Explain how an Ingress controller would expose the application.

## 10. Security basics

- Use RBAC and least privilege.
- Avoid privileged containers unless necessary.
- Run as non-root where possible.
- Use resource requests and limits.
- Store secrets securely; do not commit plaintext credentials.
- Restrict network communication where supported.
- Keep images patched and scanned.
- Use namespaces for organisation, not as a complete security boundary.
