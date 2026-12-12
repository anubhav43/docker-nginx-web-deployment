# Docker-Based Web Application Deployment Using Nginx

## Project Overview

This project demonstrates how to deploy a simple HTML web application inside a Docker container using the Nginx web server.

The application is containerized using the official Nginx Docker image and made publicly accessible over the internet using an AWS EC2 instance.

## Architecture

```text
             Internet Users
                   |
                   |
             HTTP (Port 80)
                   |
                   v
             AWS EC2 Instance
                   |
                   |
             Docker Port Mapping
                 80:80
                   |
                   v
             Docker Container
                   |
                   v
               Nginx Server
                   |
                   v
              index.html
```

## Technologies Used

- AWS EC2
- Ubuntu Linux
- Docker
- Docker Hub
- Nginx
- HTML
- Git & GitHub

## Project Implementation

### Step 1: Create Project Directory

```bash
mkdir my-docker-app
cd my-docker-app
```

### Step 2: Create HTML Application

Create an HTML file:

```bash
nano index.html
```

Add your HTML application code.

### Step 3: Pull Nginx Docker Image

```bash
docker pull nginx
```

### Step 4: Run Docker Container

```bash
docker run -d \
--name mywebsite \
-p 80:80 \
-v $(pwd)/index.html:/usr/share/nginx/html/index.html:ro \
nginx
```

### Step 5: Verify Running Container

```bash
docker ps
```

### Step 6: Test Application Locally

```bash
curl http://YOUR_EC2_PUBIC_IP
```

### Step 7: Configure AWS Security Group

Allow inbound HTTP traffic:

- Type: HTTP
- Protocol: TCP
- Port: 80
- Source: 0.0.0.0/0

### Step 8: Access Application Publicly

Open your browser and visit:

```text
http://YOUR_EC2_PUBLIC_IP
```

## Screenshots

### 1. Docker Images

![Docker Images](screenshots/01-docker-images.png)

### 2. Running Docker Container

![Docker Container](screenshots/02-container-running.png)

### 3. Local Application Test

![Localhost Test](screenshots/03-localhost-test.png)

### 4. Publicly Accessible Web Application

![Public Website](screenshots/04-public-website.png)

## Key Learnings

- Understanding Docker Images and Containers.
- Pulling images from Docker Hub.
- Running containers in detached mode.
- Docker port mapping.
- Bind mounts and read-only volumes.
- Deploying Nginx inside a Docker container.
- Hosting a web application on AWS EC2.
- Making containerized applications publicly accessible.

## Future Improvements

- Create a custom Docker image using Dockerfile.
- Push the custom image to Docker Hub.
- Configure HTTPS using SSL/TLS.
- Automate deployment using Jenkins CI/CD.

## Author

**Anubhav Sharma**

GitHub: https://github.com/anubhav43

---

If you found this project useful, feel free to ⭐ the repository!
