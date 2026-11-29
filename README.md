# Wanderlust DevSecOps Platform

A full-stack Wanderlust application and DevSecOps delivery demo. It combines a React/TypeScript frontend and Express API with Kubernetes deployment manifests and a Jenkins pipeline for code quality and security checks. Jenkins is hosted on an AWS EC2 instance; the application cluster is shown separately because its hosting platform is not specified in this repository.

> **Repository naming:** This README uses the project title **Wanderlust DevSecOps Platform**. The repository slug is still `oswapdevops-sec`. To rename the GitHub repository, choose a preferred new slug (for example, `wanderlust-devsecops`); repository metadata cannot be changed through the file-editing capability used here.

## Architecture at a glance

The diagram reflects the checked-in Jenkins pipeline and Kubernetes manifests. It does not imply a build-and-push stage: the current pipeline scans the checked-out source and applies Kustomize, while the Kubernetes deployments reference images hosted in Docker Hub.

### Tool logos

These are the official project/product logos for the tools represented in the architecture. The Mermaid diagram below uses text labels so it remains renderable on GitHub; these logos provide the visual key.

| Tool | Logo | Role in this project |
| --- | --- | --- |
| AWS EC2 | ![Amazon EC2 logo](https://cdn.simpleicons.org/amazonec2/FF9900) | Host for the Jenkins setup |
| GitHub | ![GitHub logo](https://cdn.simpleicons.org/github/181717) | Source repository |
| Jenkins | ![Jenkins logo](https://cdn.simpleicons.org/jenkins/D24939) | Pipeline orchestration |
| SonarQube | ![SonarQube logo](https://cdn.simpleicons.org/sonarqube/4E9BCD) | Static analysis and quality gate |
| OWASP | ![OWASP logo](https://cdn.simpleicons.org/owasp/000000) | Dependency-Check scanning |
| Trivy | ![Trivy logo](https://cdn.simpleicons.org/trivy/1904DA) | Filesystem vulnerability scanning |
| Docker | ![Docker logo](https://cdn.simpleicons.org/docker/2496ED) | Container images |
| Kubernetes | ![Kubernetes logo](https://cdn.simpleicons.org/kubernetes/326CE5) | Application orchestration |
| React | ![React logo](https://cdn.simpleicons.org/react/61DAFB) | Frontend library |
| Node.js | ![Node.js logo](https://cdn.simpleicons.org/nodedotjs/5FA04E) | Backend runtime |
| NGINX | ![NGINX logo](https://cdn.simpleicons.org/nginx/009639) | Frontend serving and API proxy |
| MongoDB | ![MongoDB logo](https://cdn.simpleicons.org/mongodb/47A248) | Application database |
| Redis | ![Redis logo](https://cdn.simpleicons.org/redis/FF4438) | Application cache/service |
| Docker Hub | ![Docker Hub logo](https://cdn.simpleicons.org/docker/2496ED) | Registry referenced by Kubernetes image names |

### End-to-end architecture

```mermaid
flowchart LR
  Dev([Developer]) -->|push source| GH[GitHub repository<br/>Wanderlust application]

  subgraph AWS[Build and security environment]
    EC2[AWS EC2 instance<br/>Jenkins controller / agent]
    subgraph Pipeline[Jenkins pipeline from JenkinsFile]
      Checkout[Checkout main branch]
      Sonar[SonarQube analysis<br/>scanner + quality gate]
      ODC[OWASP Dependency-Check<br/>NVD API key credential]
      Trivy[Trivy filesystem scan]
      KubeCtl[kubectl apply -k<br/>k8s/overlays/dev]
      Checkout --> Sonar --> ODC --> Gate[Wait for quality gate<br/>abortPipeline: false] --> Trivy --> KubeCtl
    end
    EC2 --> Pipeline
    GH -->|Git checkout<br/>credential: oswap| Checkout
    Sonar -. configured SonarQube service .-> SQ[SonarQube server]
    ODC -. vulnerability data .-> NVD[NVD API]
  end

  subgraph Registry[Container image source]
    DH[Docker Hub<br/>jhayzee/wanderlust-frontend:latest<br/>jhayzee/wanderlust-backend:latest]
  end

  subgraph Target[Kubernetes target cluster - environment not specified]
    subgraph NS[Namespace: oswapdevops-sec]
      NodePort[Frontend NodePort Service<br/>port 30080]
      FE[Frontend Deployment<br/>2 replicas<br/>NGINX serves React SPA]
      BEsvc[Backend ClusterIP Service<br/>port 5000]
      BE[Backend Deployment<br/>2 replicas<br/>Express API]
      MongoSvc[MongoDB Service<br/>port 27017]
      Mongo[MongoDB Deployment<br/>1 replica]
      RedisSvc[Redis Service<br/>port 6379]
      Redis[Redis Deployment<br/>1 replica]
      Config[ConfigMap<br/>runtime settings]
      Secret[Kubernetes Secret<br/>JWT placeholder - replace]
      NodePort --> FE
      FE -->|/api/* proxy| BEsvc
      BEsvc --> BE
      BE --> MongoSvc --> Mongo
      BE --> RedisSvc --> Redis
      Config -. environment .-> BE
      Secret -. credentials .-> BE
    end
    KubeCtl -->|apply manifests| NS
    DH -->|imagePullPolicy: Always| FE
    DH -->|imagePullPolicy: Always| BE
  end

  Browser([User browser]) -->|HTTP :30080| NodePort
```

**Important implementation notes:** the Jenkinsfile checks out the source, runs SonarQube analysis, OWASP Dependency-Check, waits for the quality gate, runs Trivy filesystem scanning, and applies the dev Kustomize overlay. It currently does **not** build or push the Docker images. The cluster manifests pull the `latest` frontend and backend images from Docker Hub. Configure the image build/push and immutable version promotion steps if you want Jenkins to publish each release.

## Technology stack

| Area | Technologies |
| --- | --- |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, React Router, React Hook Form, Zod |
| Backend | Node.js, Express, Mongoose, Redis, JWT, bcryptjs |
| Testing | Jest, React Testing Library, Supertest |
| Containerization | Docker, Docker Hub images |
| Orchestration | Kubernetes, Kustomize, kubectl |
| CI/CD and security | Jenkins, SonarQube, OWASP Dependency-Check, Trivy |
| Jenkins host | AWS EC2 |

## Repository structure

```text
.
├── backend/                 # Express API
│   ├── api/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── tests/
│   └── Dockerfile
├── frontend/                # React + TypeScript application
│   ├── src/
│   ├── public/
│   └── Dockerfile
├── k8s/
│   ├── base/                # Namespace, config, workloads, and services
│   └── overlays/dev/        # Development Kustomize overlay
├── JenkinsFile              # Jenkins security and deployment pipeline
├── package.json             # Root development scripts
└── package-lock.json
```

## Prerequisites

For local development, install Node.js 18 or later and npm. For deployment, use Docker, `kubectl`, and a Kubernetes cluster. The Jenkins pipeline also requires an EC2-hosted Jenkins setup (as used in this project), configured tools/credentials, and network access to the GitHub repository, SonarQube, NVD, Docker Hub, and target cluster as appropriate.

## Local development

Clone the repository and install dependencies for the root project and both services:

```bash
git clone https://github.com/Dee-Tech001/oswapdevops-sec.git
cd oswapdevops-sec
npm run installer
```

Create `backend/.env` from `backend/.env.sample`. Configure valid MongoDB and Redis URLs for your environment; do not commit credentials.

Start the frontend and backend together:

```bash
npm start
```

The frontend development server is typically available at `http://localhost:5173`. The backend defaults to port `5000` in its Docker image; check the backend configuration and startup output for its local port.

Start either service separately:

```bash
npm run start-frontend
npm run start-backend
```

Build the frontend:

```bash
cd frontend
npm run build
```

## Docker

Build the service images from the repository root:

```bash
docker build -t wanderlust-frontend:local ./frontend
docker build -t wanderlust-backend:local ./backend
```

The frontend image serves the production build with NGINX on port `80` and proxies `/api/` requests to the backend service. The backend container listens on port `5000`. Provide backend environment configuration securely at runtime.

## Kubernetes deployment

The manifests use Kustomize. Preview the development resources:

```bash
kubectl kustomize k8s/overlays/dev
```

Apply the development overlay:

```bash
kubectl apply -k k8s/overlays/dev
```

The resources create namespace `oswapdevops-sec`. The frontend is exposed through NodePort `30080`; access it at `http://<node-address>:30080` if the cluster network permits NodePort traffic.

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

### Current development workload

- Frontend: 2 replicas, NGINX/React, Service exposed on NodePort `30080`.
- Backend: 2 replicas, Express API on port `5000`.
- MongoDB: 1 replica, port `27017`.
- Redis: 1 replica, port `6379`.
- Backend receives runtime configuration from a ConfigMap and Secret.

These manifests are a development example. Database persistence, high availability, production ingress/TLS, resource limits, and production-grade secrets management should be designed before production use.

## Jenkins pipeline setup

The checked-in `JenkinsFile` expects the following Jenkins configuration:

- SonarQube server/environment named `sonar`.
- Sonar scanner tool named `sonar`.
- OWASP Dependency-Check installation named `owasp`.
- Jenkins credential `nvd-api-key` for NVD API access.
- Jenkins Git credential `oswap` for repository checkout.
- `trivy` and `kubectl` installed and available to the Jenkins agent.
- Kubernetes credentials/context configured for the target cluster.

Pipeline stages are source checkout, SonarQube analysis, OWASP dependency scan, quality-gate wait, Trivy filesystem scan, and `kubectl apply -k k8s/overlays/dev`. The quality gate currently has `abortPipeline: false`; review its result and decide whether release promotion should be blocked on failure.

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

## Security and production-readiness checklist

- Replace the placeholder JWT signing value and keep all credentials out of Git.
- The Kubernetes secret manifest currently carries a placeholder value; use a secret manager or provision a Kubernetes Secret outside source control for real deployments.
- Replace `latest` image tags with immutable version tags or image digests; ensure the release process builds, scans, publishes, and deploys the same artifact.
- Restrict Jenkins credentials, agent permissions, Kubernetes RBAC, network access, and NodePort exposure.
- Add database persistence and backup/restore procedures before relying on the in-cluster MongoDB deployment.
- Review SonarQube, OWASP Dependency-Check, and Trivy results before release.
- Validate the quality gate and ensure failed security checks have the intended effect on deployment.

## Troubleshooting

### Frontend is not reachable in Kubernetes

Check service type, assigned port, pods, and cluster network access:

```bash
kubectl get svc,pods -n oswapdevops-sec
```

### Jenkins cannot find a configured tool or credential

Verify the exact names used in Jenkins global tools and Credentials Manager: `sonar`, `owasp`, `nvd-api-key`, and `oswap`. Confirm that the Jenkins agent has `trivy`, `kubectl`, and cluster access.

### API requests fail from the frontend

The frontend NGINX configuration proxies `/api/` to the Kubernetes Service `backend:5000`. Confirm the backend Service and pods are healthy:

```bash
kubectl get svc backend -n oswapdevops-sec
kubectl get pods -l app=backend -n oswapdevops-sec
```

## Contributing

1. Create a feature branch.
2. Make and test your change.
3. Run the relevant lint, test, and formatting checks.
4. Open a pull request describing the change and any security or deployment implications.

## License

No license is currently specified. Add a license before the project is reused or redistributed publicly.
