DevOps Practice Project – Dist Directory

This repository contains the production-ready build files (dist folder) for DevOps practice and deployment exercises.

It is intentionally structured to help learners focus on CI/CD pipelines, hosting, containerization, and infrastructure setup rather than application development.

📁 What This Repository Contains

dist/ – Compiled and production-ready static files

HTML

CSS

JavaScript

Assets (images, fonts, etc.)

These files are ready to deploy to:

Web servers (Nginx / Apache)

Cloud platforms (AWS S3, Azure Blob, GCP Storage)

Containerized environments (Docker + Nginx)

Kubernetes clusters

CI/CD pipeline demonstrations

🎯 Purpose of This Repository

This repository is designed for:

DevOps beginners

CI/CD practice

Deployment pipeline testing

Docker & Kubernetes deployment exercises

Web server configuration practice

Reverse proxy and load balancer setup

The goal is to simulate real-world deployment scenarios using already built application files.

❓ Why is there NO package.json?

You may notice that this repository does not include:

package.json

node_modules

Source code (src/)

Build tools configuration

✅ Reason:

This repository only contains the final production build output (dist), not the development source code.

In a typical project:

Developers write source code.

The project is built using tools like:

Node.js

Webpack

Vite

React (or other frameworks)

A dist/ folder is generated.

Only the production build is deployed to servers.

This repository represents step 4 only.

Since this is already the compiled output:

No dependencies are required

No build process is required

No package.json is needed
## Phase 9 – GitHub Actions CI/CD Automation

### Objective
Automate Docker image building and Kubernetes deployment using GitHub Actions and a self-hosted runner on Ubuntu WSL.

### Tools Used
- GitHub Actions
- GitHub Self-hosted Runner
- Docker
- Minikube
- Kubernetes
- Ubuntu WSL

### Workflow Process
1. GitHub Actions triggers when changes are pushed to the `main` branch.
2. The self-hosted runner checks out the repository.
3. Docker builds the Brain Tasks application image.
4. The image is loaded into the local Minikube cluster.
5. Kubernetes deployment and service manifests are applied.
6. The deployment status, pods and services are verified.

### Kubernetes Deployment Verification

- Deployment: `brain-tasks-deployment`
- Desired replicas: 2
- Available replicas: 2
- Pod status: Running
- Service: `brain-tasks-service`
- Service type: NodePort
- NodePort: `30081`

### Application Verification

The application was tested successfully using curl.

```bash
curl -I http://127.0.0.1:45461
```

Result: `HTTP/1.1 200 OK`

### CI/CD Result

- GitHub self-hosted runner connected successfully.
- Three GitHub Actions deployment runs completed successfully.
- Docker image built successfully.
- Kubernetes deployment verified with two running pods.
- Application returned HTTP 200 OK.

**Note:** This implementation uses local Minikube and a self-hosted GitHub Actions runner instead of paid AWS EKS and AWS CodeBuild/CodePipeline infrastructure.
