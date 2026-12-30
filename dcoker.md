**What is the difference between docker stop and docker kill?**
docker stop gracefully stops a container by sending SIGTERM and waiting for a configured timeout before sending SIGKILL if required.
docker kill sends SIGKILL by default, terminating the container immediately.
In production, I prefer docker stop because it gives the application an opportunity to complete ongoing operations and perform cleanup.

**What is Docker DNS?**
Docker provides automatic DNS resolution for containers connected to user-defined networks.
Instead of communicating using container IP addresses, containers can communicate using their names or network aliases.
For example, a frontend container can access the backend service using:
http://backend:3000
This is useful because container IP addresses can change when containers are recreated.
