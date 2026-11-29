# Wanderlust DevSecOps Platform

A full-stack application and DevSecOps delivery demo: React/TypeScript frontend, Express API, Kubernetes manifests, and a Jenkins security/deployment pipeline. Jenkins is hosted on an AWS EC2 instance. The Kubernetes target cluster's hosting provider is not specified in the repository.



### What the current pipeline does—and does not do

The checked-in `JenkinsFile` checks out the repository, runs SonarQube analysis, OWASP Dependency-Check, waits for the quality gate, runs Trivy filesystem scanning, and applies the development Kustomize overlay. The quality-gate step is configured with `abortPipeline: false`.

**The current pipeline does not build, scan as an image, or push Docker images.** The Kubernetes manifests pull the existing `latest` frontend and backend images from Docker Hub. Add explicit build, image scan, registry push, and immutable-tag promotion stages if you want Jenkins to produce and publish deployment artifacts.

## Technology stack

| Area | Technologies |
| --- | --- |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, React Router, React Hook Form, Zod |
| Backend | Node.js, Express, Mongoose, Redis, JWT, bcryptjs |
| Tests | Jest, React Testing Library, Supertest |
| Containers | Docker, Docker Hub |
| Deployment | Kubernetes, Kustomize, kubectl |
| CI/CD and security | Jenkins, SonarQube, OWASP Dependency-Check, Trivy |
| Jenkins host | AWS EC2 |

## Repository structure

```text
.
├── backend/                 # Express API
│   ├── api/ config/ controllers/ models/ routes/ services/ tests/
│   └── Dockerfile
├── frontend/                # React + TypeScript application
│   ├── src/ public/
│   └── Dockerfile
├── k8s/
│   ├── base/                # Namespace, configuration, workloads, and services
│   └── overlays/dev/        # Development Kustomize overlay
├── JenkinsFile              # Jenkins security and deployment pipeline
├── package.json             # Root development scripts
└── package-lock.json
```

## Prerequisites

For local development, install Node.js 18 or later and npm. For deployment, use Docker, `kubectl`, and a Kubernetes cluster. The Jenkins setup also needs the configured scanners, credentials, cluster access, and network access to GitHub, SonarQube, NVD, and Docker Hub.

## Local development

```bash
git clone https://github.com/Dee-Tech001/oswapdevops-sec.git
cd oswapdevops-sec
npm run installer
```

Create `backend/.env` from `backend/.env.sample` and configure valid MongoDB and Redis URLs. Keep credentials out of Git.

Start both services:

```bash
npm start
```

The frontend development server is typically available at `http://localhost:5173`. The backend container defaults to port `5000`; check backend configuration and startup output for its local port.

Run either service separately with `npm run start-frontend` or `npm run start-backend`. Build the frontend with `cd frontend && npm run build`.

## Docker

Build images from the repository root:

```bash
docker build -t wanderlust-frontend:local ./frontend
docker build -t wanderlust-backend:local ./backend
```

The frontend image serves the production build with NGINX on port `80` and proxies `/api/` requests to the backend Service. The backend container listens on port `5000`.

## Kubernetes deployment

Preview and apply the development Kustomize overlay:

```bash
kubectl kustomize k8s/overlays/dev
kubectl apply -k k8s/overlays/dev
```

The manifests create namespace `oswapdevops-sec`. The frontend is exposed through NodePort `30080`; access it at `http://<node-address>:30080` if the cluster network permits NodePort traffic.

Inspect resources and logs:

```bash
kubectl get all -n oswapdevops-sec
kubectl get pods -n oswapdevops-sec
kubectl logs -n oswapdevops-sec deployment/backend
```

Remove the development deployment:

```bash
kubectl delete -k k8s/overlays/dev
```

The development manifests configure 2 frontend replicas, 2 backend replicas, 1 MongoDB replica, and 1 Redis replica. Database persistence, high availability, production ingress/TLS, resource limits, and production-grade secrets management are not represented here and should be addressed before production use.

## Jenkins pipeline setup

The checked-in `JenkinsFile` expects:

- SonarQube server/environment named `sonar` and scanner tool named `sonar`.
- OWASP Dependency-Check installation named `owasp`.
- Jenkins credential `nvd-api-key` for NVD access.
- Jenkins Git credential `oswap` for checkout.
- `trivy` and `kubectl` installed and available to the Jenkins agent.
- Kubernetes credentials/context configured for the target cluster.

The Jenkinsfile does not declare a GitHub webhook trigger. Configure the Jenkins job trigger separately if webhook-triggered runs are desired.

## Tests, lint, and formatting

Frontend:

```bash
cd frontend
npm test
npm run lint
npm run format
```

Backend:

```bash
cd backend
npm test
npm run check
npm run format
```

## Security checklist

- Replace the JWT placeholder; do not commit real secrets. Use an external secret manager or provision Kubernetes Secrets outside source control.
- Replace `latest` image tags with immutable tags or digests for reproducible releases.
- Restrict Jenkins credentials, agent permissions, Kubernetes RBAC, network access, and NodePort exposure.
- Add database persistence and backup/restore procedures before relying on the in-cluster MongoDB deployment.
- Review SonarQube, OWASP Dependency-Check, and Trivy results. Decide whether failed quality/security checks should block deployment.

## License

No license is currently specified. Add a license before the project is reused or redistributed publicly.
