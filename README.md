# oswapdevops-sec

A full-stack DevSecOps application that demonstrates a React/TypeScript frontend, an Express/JavaScript backend, container deployment, Kubernetes delivery, and automated security scanning.

## Table of Contents

- [Overview](#overview)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Local Development](#local-development)
- [Environment Configuration](#environment-configuration)
- [Docker](#docker)
- [Kubernetes with Kustomize](#kubernetes-with-kustomize)
- [CI/CD Security Pipeline](#cicd-security-pipeline)
- [Testing and Formatting](#testing-and-formatting)
- [Security Considerations](#security-considerations)
- [Troubleshooting](#troubleshooting)

## Overview

This repository contains a two-service web application:

- A Vite-based React frontend written in TypeScript.
- An Express REST API written in JavaScript.
- MongoDB and Redis support in the backend configuration.
- Dockerfiles and Kustomize manifests for local and Kubernetes deployment.
- A Jenkins pipeline for source analysis and security scanning.

## Technology Stack

| Area | Technologies |
| --- | --- |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, React Router, React Hook Form, Zod |
| Backend | Node.js, Express, Mongoose, Redis, JWT, bcryptjs |
| Testing | Jest, React Testing Library, Supertest |
| Containers | Docker |
| Kubernetes | Kustomize, kubectl |
| CI/CD | Jenkins |
| Code and Dependency Security | SonarQube, OWASP Dependency-Check, Trivy |

## Repository Structure

```text
.
├── backend/                 # Express API
│   ├── api/                 # API entry/configuration files
│   ├── controllers/         # Request handlers
│   ├── routes/              # Express routes
│   ├── models/              # Mongoose models
│   ├── services/            # Service-layer logic
│   ├── config/              # Application configuration
│   ├── tests/               # Backend tests
│   └── Dockerfile
├── frontend/                # React + TypeScript application
│   ├── src/                 # Application source code
│   ├── public/              # Static assets
│   └── Dockerfile
├── k8s/
│   ├── base/                # Shared Kubernetes resources
│   └── overlays/dev/        # Development Kustomize overlay
├── JenkinsFile              # Jenkins security pipeline
├── package.json             # Root scripts for running both services
└── package-lock.json        # Root npm lock file
```

## Prerequisites

Install the following tools for local development:

- Node.js 18 or later
- npm
- Docker and Docker Compose, if using containers
- kubectl and access to a Kubernetes cluster
- Jenkins, SonarQube, OWASP Dependency-Check, and Trivy for the full pipeline

## Local Development

### 1. Clone the repository

```bash
git clone https://github.com/Dee-Tech001/oswapdevops-sec.git
cd oswapdevops-sec
```

### 2. Install all dependencies

```bash
npm run installer
```

This installs dependencies for the root project, backend, and frontend.

### 3. Configure environment variables

Create `backend/.env` using `backend/.env.sample` as a starting point.

Do not commit secrets or credentials.

### 4. Start both services

```bash
npm start
```

The root script starts the frontend and backend concurrently:

- Frontend development server: usually `http://localhost:5173`
- Backend server: check `backend/server.js` or the console output for the configured port

To run each service independently:

```bash
npm run start-backend
npm run start-frontend
```

### 5. Build the frontend

```bash
cd frontend
npm run build
```

## Environment Configuration

See `backend/.env.sample` for the available backend variables. Configure database connections, JWT settings, Redis, and external service URLs according to your environment.

The Kubernetes manifests also contain application configuration and a JWT placeholder. Before any non-disposable deployment:

1. Replace all placeholder secrets.
2. Store credentials in Kubernetes Secrets or an external secret manager.
3. Use environment-specific manifests or overlays.
4. Never commit real secrets to Git.

## Docker

Build each service from the repository root:

```bash
docker build -t oswapdevops-frontend:local ./frontend
docker build -t oswapdevops-backend:local ./backend
```

Run the backend container:

```bash
docker run --rm -p 5000:5000 --env-file backend/.env oswapdevops-backend:local
```

Run the frontend container:

```bash
docker run --rm -p 8080:80 oswapdevops-frontend:local
```

Adjust host ports and container ports if the application files use different values.

## Kubernetes with Kustomize

Preview the development resources:

```bash
kubectl kustomize k8s/overlays/dev
```

Deploy the development overlay:

```bash
kubectl apply -k k8s/overlays/dev
```

Inspect the deployment:

```bash
kubectl get all -n oswapdevops-sec
kubectl get secrets -n oswapdevops-sec
```

The development overlay exposes the frontend through a NodePort on port `30080`. Access it using:

```text
http://<node-address>:30080
```

Only use NodePort or placeholder credentials in a disposable development cluster unless you have secured the cluster and configuration.

Delete the development deployment:

```bash
kubectl delete -k k8s/overlays/dev
```

## CI/CD Security Pipeline

`JenkinsFile` defines a Jenkins pipeline that performs:

1. Source checkout.
2. SonarQube project analysis.
3. OWASP Dependency-Check dependency scanning.
4. SonarQube quality-gate evaluation.
5. Trivy filesystem scanning.
6. Kubernetes deployment of the development overlay.

The Jenkins instance must provide:

- A SonarQube server named `sonar`.
- A Sonar scanner tool named `sonar`.
- An OWASP Dependency-Check installation named `owasp`.
- A Jenkins credential named `nvd-api-key`.
- A Git credential named `oswap`.
- `trivy` and `kubectl` available on the Jenkins agent.
- Access to the target Kubernetes cluster.

Run Jenkins with the repository’s `JenkinsFile`. The quality gate is currently configured not to abort the pipeline immediately, so review quality-gate results separately before promoting a release.

## Testing and Formatting

Run frontend tests:

```bash
cd frontend
npm test
npm run lint
npm run format
```

Run backend tests:

```bash
cd backend
npm test
npm run check
npm run format
```

## Security Considerations

- Do not use placeholder JWT values outside development.
- Pin application images to immutable tags or digest values instead of `latest` for reproducible deployments.
- Scan container images and source dependencies in every deployment pipeline.
- Keep Jenkins credentials in Jenkins Credential Manager; never hard-code API keys or passwords.
- Restrict Kubernetes RBAC, network access, and NodePort exposure.
- Review generated dependency and vulnerability reports before deployment:
  - SonarQube quality gate
  - `dependency-check-report.xml`
  - `trivy-fs-report.html`
- Use a dedicated secret manager or Kubernetes Secrets for production credentials.

## Troubleshooting

### Kubernetes resources do not appear

Confirm the active cluster context and namespace:

```bash
kubectl config current-context
kubectl get namespace oswapdevops-sec
kubectl get pods -n oswapdevops-sec
```

### Frontend is not reachable

Verify the service and NodePort:

```bash
kubectl get service -n oswapdevops-sec
```

Confirm that the cluster nodes permit traffic on port `30080`.

### Jenkins cannot find tools or credentials

Verify the exact Jenkins tool and credential IDs:

- Sonar scanner: `sonar`
- OWASP Dependency-Check: `owasp`
- SonarQube environment: `sonar`
- NVD API key credential: `nvd-api-key`
- Git credential: `oswap`

## Contributing

1. Create a feature branch.
2. Make and test your changes.
3. Run formatting and available test suites.
4. Open a pull request with a clear description of the change and any security implications.

## License

No license has been specified for this repository. Add a license before the project is reused or redistributed publicly.
