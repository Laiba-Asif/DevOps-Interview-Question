# Docker Interview and Hands-on Guide

## 1. Fundamentals

### Q1. What is Docker?
Docker is a platform and set of tools for building, distributing and running applications in containers.

### Q2. What is a container?
A container is an isolated process (or group of processes) that shares the host OS kernel while using isolation and resource controls. It packages an application with its dependencies.

### Q3. Container vs virtual machine?
A VM virtualises hardware and runs a guest OS kernel. A container shares the host kernel and isolates processes, so containers are generally lighter and start faster. They do not provide the same kernel boundary as separate VMs.

### Q4. Image vs container?
An image is an immutable template made of layers. A container is a running or stopped instance created from an image.

### Q5. What is a Dockerfile?
A text file containing instructions to build an image, such as `FROM`, `WORKDIR`, `COPY`, `RUN`, `ENV`, `EXPOSE` and `CMD`.

## 2. Essential commands

```bash
docker version
docker info
docker images
docker ps
docker ps -a
docker pull nginx:alpine
docker run -d --name web -p 8080:80 nginx:alpine
docker logs web
docker exec -it web sh
docker inspect web
docker stop web
docker start web
docker rm web
docker rmi nginx:alpine
```

`EXPOSE` documents a container port; it does not publish the port. `-p HOST:CONTAINER` publishes it.

## 3. Build an image

Example project:

```text
hello-docker/
├── Dockerfile
└── index.html
```

`index.html`:

```html
<h1>Hello from Docker</h1>
```

`Dockerfile`:

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

Build and run:

```bash
docker build -t hello-docker:v1 .
docker run -d --name hello -p 8080:80 hello-docker:v1
curl http://localhost:8080
```

## 4. Important concepts

### Q6. What are Docker layers?
Image instructions create reusable layers. Docker can cache unchanged layers to speed up builds.

### Q7. What is a volume?
A Docker-managed persistent storage location. Volumes are useful when data must survive container replacement.

```bash
docker volume create appdata
docker run -d --name db -v appdata:/var/lib/postgresql/data postgres
```

Only run a database container with a proper password and lab-only settings.

### Q8. Bind mount vs volume?
A bind mount maps a specific host path into a container. A volume is managed by Docker and is usually preferable for persistent application data.

### Q9. What is a Docker network?
A virtual network that allows containers to communicate. User-defined bridge networks provide container-name DNS resolution.

```bash
docker network create app-net
docker run -d --name web --network app-net nginx:alpine
docker network inspect app-net
```

### Q10. What is Docker Compose?
A tool for defining and running multi-container applications using a YAML file.

Example:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
```

```bash
docker compose up -d
docker compose ps
docker compose logs
docker compose down
```

## 5. Dockerfile best practices

- Use a trusted, minimal base image.
- Pin versions deliberately; understand update trade-offs.
- Use `.dockerignore`.
- Use multi-stage builds for compiled applications.
- Run as a non-root user where practical.
- Do not bake secrets into images.
- Keep layers and build context small.
- Scan images for vulnerabilities.
- Set health checks where appropriate.
- Use explicit tags; avoid relying on `latest` in controlled deployments.

### Q11. What is a multi-stage build?
A Dockerfile uses multiple `FROM` stages. Build tools and source can stay in a builder stage, while only required runtime artifacts are copied into a smaller final image.

## 6. Troubleshooting

### Q12. Container exits immediately. What do you check?
```bash
docker ps -a
docker logs CONTAINER
docker inspect CONTAINER
```
Check the main process, command, configuration, missing dependencies and exit code. A container stays alive only while its main process runs.

### Q13. Port is not reachable. What do you check?
- Is the container running?
- Is the app listening inside the container on the expected port?
- Is `-p` mapping correct?
- Is the app bound to `0.0.0.0` inside the container rather than only `127.0.0.1`?
- Is the host firewall or cloud security group blocking traffic?

### Q14. Container cannot reach another container by name.
Check that both containers are attached to the same user-defined network and that the service is listening on the expected port.

### Q15. Container disk usage is high.
Inspect images, stopped containers, volumes and build cache:

```bash
docker system df
docker image ls
docker container ls -a
docker volume ls
docker builder du
```

Do not blindly run `docker system prune --volumes`; it can remove data.

## 7. Registry and ECR

Typical workflow:
1. Build image.
2. Tag image with registry/repository and version.
3. Authenticate using the registry's supported method.
4. Push image.
5. Deploy the image by immutable tag or digest.

Never put registry credentials in a Dockerfile or Git repository.

## 8. Hands-on checklist

- [ ] Pull and run Nginx.
- [ ] Publish a port and test using curl.
- [ ] Build an image from a Dockerfile.
- [ ] Read logs and inspect a container.
- [ ] Use a volume and explain persistence.
- [ ] Create a user-defined network.
- [ ] Write and run a Compose file.
- [ ] Diagnose a broken port mapping.
- [ ] Explain image layers and multi-stage builds.
- [ ] Explain how you would push an image to ECR.
