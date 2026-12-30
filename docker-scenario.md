**Your Docker container was running fine yesterday, but today it is continuously restarting. How will you troubleshoot?******
First, I would check the container status to understand whether it is restarting continuously or exiting immediately.
docker ps -a
Then I would check the container logs:docker logs -f <container_name>
  If the logs don't provide enough information, I would inspect the container:docker inspect <container_name> I would investigate the following possible reasons:
1. Application startup failure.
2. Incorrect environment variables.
3. Missing dependencies.
4. Database connectivity issues.
5. Incorrect CMD or ENTRYPOINT.
6. Memory exhaustion.
7. Incorrect health-check configuration.
I would also check the container's exit code and restart policy.
Once I identify the root cause, I would fix the application or container configuration and recreate the container.
Interviewer follow-up: What if the container exits with exit code 137?
Exit code 137 generally indicates that the process was terminated by SIGKILL. One common reason is an out-of-memory termination. I would verify the OOMKilled field using docker inspect and check host kernel logs before concluding that memory was the cause.

**Your container is showing as running, but the application is not accessible from the browser. What will you check?**
A running container doesn't necessarily mean the application inside it is functioning properly.
I would troubleshoot at different levels.
Step 1: Check container status:docker ps
Step 2: Check port mapping:docker port <container_name>
Step 3: Check application log:docker logs <container_name>
Step 4: Check whether the application is listening inside the container:docker exec -it <container_name> sh
Step 5: Check application binding address
Step 6: Check infrastructure networking

**Your Docker container starts successfully but exits immediately. What could be the reason?**
A container continues running as long as its main process is running.
If the main process completes or exits, the container stops.
Possible reasons include:
- Incorrect CMD instruction.
- Application process terminating.
- Shell script completing without starting a foreground process.
- Application startup error.
- Missing configuration.

**Your container is frequently going into an unhealthy state. How will you troubleshoot?**
First, I would inspect the container health status.
I would specifically check the Health section and health-check logs.

Then I would verify:
1. Whether the health-check command is correct.
2. Whether the application is listening on the expected port.
3. Whether the health endpoint is returning a successful response.
4. Whether the configured timeout is sufficient.
5. Whether the application requires more startup time.
For example, if the health check uses /health but the application exposes /status, the container may become unhealthy even though the application is running.
I would correct the health-check configuration.
Important: Docker health checks identify unhealthy containers but do not automatically restart them.

**Your container is running, but Docker logs are empty. What will you do?**
Docker logs generally capture the container's stdout and stderr output.
If the application writes logs only to files inside the container, docker logs may not show them.
I would check the application logging configuration.
I would prefer configuring applications to write logs to stdout and stderr so Docker logging drivers can capture them.
If necessary, I would inspect application log files using:docker exec -it <container_name> sh

**. Your Docker image size is 2 GB, and your manager asks you to reduce it. What will you do?**
irst, I would identify which layers and packages are contributing to the image size.docker images
would inspect the image history::docker history <image_name>
Then I would optimize the Dockerfile.

My approach would be:
1. Use a lightweight base image where compatible.
2. Implement multi-stage builds.
3. Avoid unnecessary dependencies.
4. Use .dockerignore.
5. Install only production dependencies.
6. Remove package-manager caches in the same build step.
7. Copy only required application files.
For example, in a Node.js application, I would use a build stage for compilation and a separate production stage containing only the required runtime files.
This reduces image size, improves image transfer time and reduces the attack surface.

**Your Docker image build takes 15 minutes every time, even when only one application file changes. How will you optimize it?**
I would investigate Docker layer caching.
A common mistake is copying the entire source code before installing dependencies.
For example, this is not ideal:
COPY . .
RUN npm install
Instead, I would structure the Dockerfile like this
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
CMD ["npm", "start"]
Now, when only application source files change, Docker can reuse the dependency installation layer.
I would also use BuildKit and .dockerignore to optimize the build process further.

**You modified the application code, rebuilt the image, but the container is still running the old application version. Why?**
Building a new image does not automatically update an existing container.

The existing container continues running from the image it was originally created with.

I would verify the new image:
docker images
Then I would stop and remove the old container and recreate it using the new image
docker stop myapp
docker rm myapp
docker run -d --name myapp -p 3000:3000 myapp:v2
In production, I would use an automated deployment process with versioned image tags and appropriate rollback mechanisms
**Your Docker build is failing with COPY failed: file not found. What could be the reason?**
This generally happens when the source file is not available inside the Docker build context or is excluded by .dockerignore.

I would verify:
- Whether the file exists.
- Whether the relative path is correct.
- Whether the Docker build command uses the correct context.
- Whether .dockerignore excludes the file.
- docker build -t myapp .
- Here, . represents the current directory as the build context.
A Dockerfile cannot normally COPY files from outside the build context using an ordinary relative path

**. Your Docker image works on your laptop but fails in the production environment. How will you troubleshoot?**
I would first verify whether the same image is being deployed in both environments.

Then I would check:
1. Base image and architecture compatibility.
2. Environment variables.
3. Application configuration.
4. Network connectivity.
5. External service connectivity.
6. File permissions.
7. Runtime dependencies.
8. CPU and memory constraints.
I would also check whether the production environment uses the exact same image digest as the tested image.

My preference is to build an image once and promote that same image across development, testing and production rather than rebuilding it separately in each environment.

**Two containers are running on the same EC2 instance, but they cannot communicate. What will you do?**
First, I would check whether both containers are attached to the same Docker network.
docker network ls
Then inspect their network configurations:
docker inspect cont1
docker inspect cont2
If they are on different networks, I would create a user-defined bridge network
docker network create mynetwork
Then connect both containers:
docker network connect mynetwork container1
docker network connect mynetwork container2
I would test connectivity using the container name rather than a hardcoded IP address.
docker exec -it container1 sh
then test:
curl http://container2:3000
I would also verify whether the destination application is listening on the expected port.

**Your application container cannot connect to the database container. How will you troubleshoot?**
I would check the following:
1. Whether both containers are running.
2. Whether both are connected to the same user-defined network.
3. Whether the database is listening on the expected port.
4. Whether the database credentials are correct.
5. Whether the application is using the correct hostname.
6. Whether the database is ready to accept connections.
For example, if the database container is named mongodb, the application should use:
mongodb://mongodb:27017/mydb
It should not use localhost, because inside the application container, localhost refers to that container itself.
I would also implement retry logic because the application may start before the database is ready.
**You mapped port 8080 to container port 80, but users still cannot access the application. Why?**
I would verify the mapping first.
docker run -d -p 8080:80 nginx
Here, 8080 is the host port and 80 is the container port.
I would check:
docker ps
docker port <container_name>
Then I would check whether the application is listening on port 80 inside the container.
If Docker is hosted on EC2, I would verify that the EC2 Security Group allows inbound TCP traffic on port 8080.
I would also check host firewall rules and the application's bind address.
**Q14. Your Docker container cannot access the internet. What will you check?**
I would troubleshoot the Docker network first.
docker network inspect bridge
Then I would check:
- Whether the Docker bridge interface is configured correctly.
- Whether the host has internet connectivity.
- Whether DNS resolution is working.
- Whether host firewall or iptables rules are blocking traffic.
- Whether the EC2 instance has an appropriate internet route.
- Whether the EC2 Security Group permits outbound traffic.
I would test both IP connectivity and DNS resolution to distinguish network issues from DNS issues.
** **A container's IP address changes after restarting it, and the application stops communicating. How will you fix it?****
Container IP addresses can change when containers are recreated or restarted with different network configurations.
I would avoid hardcoding container IP addresses
Instead, I would use a user-defined Docker network and communicate through container names or network aliases.
Docker provides DNS resolution for containers connected to the same user-defined network.
This makes communication more reliable even when container IP addresses change.

**Your database is running inside a Docker container. After deleting and recreating the container, all database data is lost. Why?**
The most likely reason is that database data was stored in the container's writable layer rather than persistent storage.
When the container is removed, its writable layer is removed as well.
To prevent this, I would configure a Docker volume.
Example:
docker volume create dbdata
docker run -d \
--name mysql \
-v dbdata:/var/lib/mysql \
mysql
Now, database files are stored in the Docker-managed volume and remain available even when the container is recreated.
For production databases, I would also implement regular database backups.

 **Your Docker volume is consuming too much disk space. How will you troubleshoot?**
First, I would identify Docker disk usage.
docker system df
Then list available volumes:
docker volume ls
I would inspect the volume:
docker volume inspect <volume_name>
Then I would check which data is consuming space.
I would identify whether the space is used by application logs, database files, backups or temporary data.
After validating backup and retention requirements, I would clean unnecessary data.
I would never blindly run docker volume prune in production because it may delete unused volumes containing data that could still be needed.

**Your application requires sharing files between the host machine and the Docker container. What will you use?**
I would use a bind mount.
For example:
docker run -d \
-v /home/user/app:/app \
nginx
This maps the host directory /home/user/app to /app inside the container.
Any changes made to the shared files are visible according to the mount's read/write configuration.
For development environments, bind mounts are especially useful because developers can modify source files on the host without rebuilding the image every time.

**** Your container was deleted, but you need to recover its application data. How will you do it?****
First, I would identify whether the container used a named volume, anonymous volume or bind mount.
If it used a named volume, I can create another container and mount the same volume.
If a backup exists, I can restore the data from that backup.
If the data existed only in the container writable layer and the container was removed without preserving it, recovery may not be possible through Docker itself.
That is why persistent data should always be stored in volumes or external storage.

 **Your Docker container is consuming 95% of the host memory. How will you troubleshoot?**
First, I would check the resource utilization of all containers.
docker stats
This identifies which container is consuming the most memory.
Then I would inspect the application inside that container and look for:
- Memory leaks.
- Excessive caching.
- High request volume.
- Large in-memory objects.
- Background processes.
I would also check whether the container has configured memory limits.
For example:
docker run -d \
--memory="512m" \
--memory-swap="512m" \
nginx
I would apply appropriate limits based on actual application requirements.


**** A Docker container is consuming 100% CPU. What will you do?****
I would first identify the container using:
docker stats
Then I would inspect the processes inside it:
docker exec -it <container_name> sh
top
I would check application logs and determine whether the high CPU usage is caused by an application issue, unexpected traffic or background processing.
If necessary, I would configure CPU limits and investigate whether horizontal scaling is required.

** **Your container is getting killed because of memory issues. How will you confirm it****
I would inspect the container:
docker inspect <container_name>
I would check the OOMKilled field.
If it shows true, the container was killed due to an out-of-memory event.
I would also inspect host kernel logs:
dmesg -T | grep -i oom
Then I would investigate application memory consumption and adjust memory limits if required.

**Multiple containers are running on one EC2 instance, and the host itself is becoming slow. What will you do?**
I would first identify whether the bottleneck is CPU, memory, disk or network.
I would use:
top
free -m
df -h
docker stats
Then I would identify resource-intensive containers.
I would apply suitable resource limits and investigate application-level issues.
If the workload consistently exceeds the EC2 instance's capacity, I would consider upgrading the instance type or distributing containers across multiple hosts using ECS or Kubernetes.

**You have three containers: frontend, backend and database. How will you start and manage them together?**
I would use Docker Compose because it allows us to define multiple related services in a single YAML file.

For example:
services:
  frontend:
    image: frontend:v1
    ports:
      - "80:80"
    depends_on:
      - backend

  backend:
    image: backend:v1
    environment:
      DB_HOST: database
    depends_on:
      - database

  database:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: example
    volumes:
      - dbdata:/var/lib/mysql

volumes:
  dbdata:


I would start all services using:
docker compose up -d
To check the status:
docker compose ps
To view logs:
docker compose logs -f
To stop the services:
docker compose down
In production, I would use secure secret management rather than hardcoding database passwords in the Compose file.

**Your Docker Compose application starts the backend before the database is ready, causing connection errors. How will you fix it?**
The issue occurs because depends_on controls startup ordering but does not necessarily wait until the database is ready to accept connections.
I would configure a database health check and use the appropriate dependency condition.
Example:
services:
  backend:
    image: backend:v1
    depends_on:
      database:
        condition: service_healthy

  database:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: example
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5
I would also implement application-level database connection retries because dependencies can become unavailable even after startup.

**** You pushed a Docker image to Docker Hub, but your teammate cannot pull it. What will you check?****
Interview answer:
I would check:
1. Whether the image was pushed successfully.
2. Whether the repository name is correct.
3. Whether the image tag exists.
4. Whether the repository is public or private.
5. Whether the teammate has permission to access the private repository.
6. Whether the teammate is authenticated.
Commands:
docker login
docker pull username/myapp:v1
I would also verify the exact repository and tag to avoid pulling an older version.


**Your EC2 instance cannot pull an image from Amazon ECR. How will you troubleshoot?**
I would check the authentication, IAM permissions and network connectivity.
First, I would verify whether the EC2 instance has an IAM role with the required ECR pull permissions.
Then authenticate Docker with ECR:
aws ecr get-login-password --region us-east-1 |
docker login \
--username AWS \
--password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com
Then pull the image:
docker pull <account-id>.dkr.ecr.us-east-1.amazonaws.com/myapp:v1
I would verify:
- Correct AWS region.
- Correct repository URI.
- IAM permissions.
- ECR repository existence.
- Network connectivity to ECR endpoints.
- DNS resolution.
For a private subnet, I would check NAT Gateway access or the required ECR and S3 VPC endpoints.


** **Your Docker image is very large, and pushing it to ECR takes too long. How will you improve it?****
I would optimize the Docker image first.
I would use multi-stage builds, lightweight base images, remove unnecessary dependencies and configure .dockerignore.
I would also structure the Dockerfile to maximize layer caching.
Additionally, I would avoid rebuilding unchanged dependencies unnecessarily.
After optimizing the image, I would push a versioned image to ECR.



**You discovered that an application password is hardcoded inside the Dockerfile. What will you do?**
I would immediately remove the hardcoded password from the Dockerfile.
I would also consider the credential compromised, rotate it and check whether the image was pushed to any registry.
I would use a secure secrets-management solution such as AWS Secrets Manager or an appropriate Docker secret mechanism.
I would inject the secret at runtime rather than storing it inside the image.
I would also review the image history because deleting a secret in a later Dockerfile layer does not remove it from earlier image layers.

**Your security team reports vulnerabilities in your Docker base image. How will you handle it?**
First, I would identify the affected packages and vulnerability severity using an image scanning tool such as Trivy or Amazon ECR scanning.
Then I would:
1. Identify a patched base image version.
2. Update the Dockerfile.
3. Rebuild the image.
4. Run vulnerability scanning again.
5. Execute application tests.
6. Push the updated image to the registry.
7. Deploy it through the CI/CD pipeline.
I would prioritize critical and high-severity vulnerabilities according to organizational security policies.


**Why should you avoid using privileged mode for Docker containers?**
Privileged mode gives a container significantly broader access to host resources and Linux capabilities.
This increases the security risk because a compromised container may gain access to sensitive host resources.
I would avoid using:
docker run --privileged
unless there is a specific requirement.
Instead, I would grant only the minimum required capabilities and permissions.


Y**our Jenkins pipeline fails with permission denied while trying to connect to the Docker daemon socket. How will you fix it?**
This generally happens because the Jenkins user does not have sufficient permissions to access the Docker daemon socket.
First, I would check:
ls -l /var/run/docker.sock
Then:
groups jenkins
If the required permission is missing, I can add Jenkins to the Docker group:
sudo usermod -aG docker jenkins
Then I would restart Jenkins or its agent session and verify access.
sudo systemctl restart jenkins
I would also verify Docker service status.
From a security perspective, Docker group membership provides highly privileged access, so I would use a controlled, isolated build agent rather than granting this access broadly.


**Your Jenkins pipeline successfully builds the Docker image but fails while pushing it to Docker Hub. What will you check?**
I would check whether Docker authentication is successful.
Then I would verify:
- Docker Hub credentials.
- Jenkins credentials ID.
- Image repository name.
- Image tagging.
- Repository permissions.
- Network connectivity.
I would use Jenkins credentials binding instead of hardcoding Docker Hub credentials in the pipeline.

Y**our Docker build succeeds in Jenkins, but the container fails after deployment on EC2. What will you investigate?**
Interview answer:
I would first confirm whether Jenkins and EC2 are using the same image tag and digest.
Then I would check:
1. Container logs.
2. Environment variables.
3. Port mappings.
4. Application configuration.
5. IAM permissions if the application accesses AWS services.
6. Network connectivity.
7. Host resource availability.
8. Volume permissions.
I would also verify whether the production environment is missing any configuration that was available in the Jenkins test environment.


****Your Jenkins pipeline pushes an image using the latest tag, but the deployment server keeps running an older version. How will you resolve it?**
The problem may be related to mutable image tags and deployment caching
I would introduce unique image tags such as:
myapp:build-101
myapp:build-102
myapp:build-103
I would update the deployment process to pull the exact image tag and recreate the container.
docker pull myapp:build-103
This makes deployments traceable and avoids ambiguity around the latest tag.


**Your manager asks you to deploy a new Docker application version without downtime. What approach will you follow?**
I would prefer a rolling deployment or blue-green deployment depending on the infrastructure.
For a blue-green deployment:
1. Keep the existing application version running.
2. Deploy the new version in a separate environment.
3. Verify container health and application functionality.
4. Register the new instances with the Load Balancer.
5. Shift traffic to the new version.
6. Monitor application metrics and logs.
7. Roll back to the old version if any issue occurs.
This reduces downtime and provides a controlled rollback mechanism.

** **One container is consuming all available disk space because of logs. How will you fix it?****
First, I would check Docker disk utilization.
docker system df
Then I would identify whether container logs are consuming excessive disk space.
For the default json-file logging driver, I would configure log rotation.
Example:
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
This limits individual log file size and the number of rotated files.
I would also investigate why the application is generating excessive logs.
Note that Docker daemon logging configuration changes generally require a daemon restart and apply to newly created containers.
**Your EC2 instance is rebooted, and some Docker containers are not starting automatically. What will you do?**
I would check whether the containers have a restart policy configured.
For example:
docker run -d \
--restart unless-stopped \
nginx
Common restart policies include:
- no
- on-failure
- always
- unless-stopped
For an existing container, I can configure:
docker update --restart unless-stopped <container_name>
I would also verify that Docker Engine is enabled to start during system boot.
sudo systemctl enable docker


**You need to move a Docker container from one EC2 instance to another. How will you do it?**
I would not normally migrate the running container directly.
Instead, I would use the same Docker image to create a new container on the destination EC2 instance.
My approach would be:
1. Push the application image to ECR.
2. Configure Docker on the destination EC2 instance.
3. Authenticate with ECR.
4. Pull the same image version.
5. Configure environment variables and networking.
6. Attach persistent storage if required.
7. Start the container.
8. Validate application functionality.
If the application has persistent data, I would separately migrate the data using appropriate backup and restore mechanisms.


**Your Docker container is running, but after an EC2 reboot, application data is missing. Why?**
I would check whether the application data was stored in the container writable layer or a persistent volume.
If the application was using the writable layer, data could be lost when the container was removed or recreated.
I would configure named volumes or bind mounts for persistent storage.
I would also verify whether the host storage itself is persistent and whether the correct volume is being mounted when the container starts.
These are useful when an interviewer wants to test deeper practical understanding.

**You have 10 containers running on one EC2 instance. One container is not responding, but all others are working. What will you do?**

I would isolate the issue to that particular container.
First:
docker ps -a
Then:
docker logs <container_name>
I would check container health, resource utilization and network connectivity.
docker stats
docker inspect <container_name>
If it is an application issue, I would investigate its configuration and logs.
I would avoid restarting all containers because that could cause unnecessary service disruption.


**Your Docker container cannot resolve a database hostname. What could be the reason?**
I would check whether both containers are connected to the same user-defined network.
Then I would verify the hostname or network alias configured in the application.
I would also check DNS resolution from inside the container.
docker exec -it <container_name> sh
Then:
nslookup database
If the containers are connected to different networks, I would connect them to a common user-defined bridge network.

**Your Docker container is using an older version of a library even though the Dockerfile has been updated. What will you do?**
I would first check whether Docker is reusing cached layers.
I would inspect the image history and verify the dependency files included in the image.
If required, I would rebuild without cache:
docker build --no-cache -t myapp:v2 .
Then I would verify the installed dependency version inside the new container.
I would also check whether the package lock file contains the expected dependency version.

**You have a container with important data, but you need to recreate it with a new image. How will you ensure data is not lost?**
Before removing the existing container, I would identify its volume mounts.
docker inspect <container_name>
If the data is stored in a named volume, I can recreate the container using the same volume.
I would also take a backup if the data is critical.
Then I would create the new container using the updated image and validate that the application can access the existing data.

 **Your container has the correct port mapping, but the application is still inaccessible from another container. Why?**
Port mapping is mainly used to expose a container port through the Docker host.
Container-to-container communication on the same user-defined bridge network generally uses the container name and internal application port.
I would verify the Docker network and ensure that the destination service is listening on the correct port.
I would also check whether the application is bound to 127.0.0.1 instead of 0.0.0.0.


**Q46. Your container is using 500 MB of memory, but the application is supposed to use only 100 MB. What will you investigate?**
I would first check whether the application has a memory leak or excessive caching.
I would use:
docker stats
Then inspect application processes inside the container.
For a Node.js application, I would investigate heap usage and memory profiling.
I would also check whether the application has background processes or large objects retained in memory.
After identifying the cause, I would optimize the application and configure suitable container memory limits.


**Q47. You need to run different versions of the same application on one EC2 instance. How will you achieve it?**
I would use separate Docker containers with different image tags and host port mappings.
For example:
docker run -d \
--name app-v1 \
-p 8081:3000 \
myapp:v1
docker run -d \
--name app-v2 \
-p 8082:3000 \
myapp:v2
Both containers can run simultaneously because they have separate container identities and different host ports.

**Q48. Your Docker daemon is not starting after an EC2 reboot. How will you troubleshoot?**
I would first check the Docker service status.
sudo systemctl status docker
Then check service logs:
sudo journalctl -u docker -xe
I would investigate:
- Invalid daemon configuration.
- Disk space exhaustion.
- Filesystem issues.
- Docker storage driver problems.
- Permission issues.
- Network configuration problems.
Once the root cause is fixed, I would start Docker again:
sudo systemctl start docker
Then verify:
docker info


**Q49. You have a Docker image that works on an Intel EC2 instance but fails on an ARM-based EC2 instance. Why?**
This can happen because the Docker image was built for a different CPU architecture.
For example, an image built for linux/amd64 may not run natively on an ARM-based linux/arm64 instance.
I would check the image architecture:
docker image inspect myapp
I would build a multi-platform image using Buildx:
docker buildx build \
--platform linux/amd64,linux/arm64 \
-t myapp:v1 \
--push .
This allows the registry to store a multi-platform image manifest, so the appropriate image can be pulled for the target architecture.


**Q50. Your organization wants to migrate from Docker containers running directly on EC2 to Kubernetes. What changes would you make?**
I would first understand the existing container architecture and application dependencies.
Then I would:
1. Containerize each application properly.
2. Push images to a registry such as Amazon ECR.
3. Create Kubernetes Deployments for application workloads.
4. Configure Services for internal communication.
5. Configure Ingress or an AWS Load Balancer for external access.
6. Use ConfigMaps and Secrets for configuration.
7. Configure resource requests and limits.
8. Implement readiness and liveness probes.
9. Configure Horizontal Pod Autoscaling where appropriate.
10. Set up monitoring and centralized logging.
I would also plan the migration in stages, validate functionality and maintain a rollback strategy.
