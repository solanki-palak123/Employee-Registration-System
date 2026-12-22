# Employee Registration System — End-to-End DevSecOps CI/CD & Kubernetes Deployment

An end-to-end containerized **Three-Tier Employee Registration System** built with **React**, **Spring Boot**, and **MySQL**, automated with a **Jenkins DevSecOps CI/CD pipeline** featuring **SonarQube** static code analysis, **OWASP Dependency-Check** vulnerability scanning, **GitHub Container Registry (GHCR)** publishing, and zero-downtime deployment onto **Kubernetes** with **Traefik Ingress** routing.

---

## Architecture & DevSecOps Pipeline Flow

```text
Developer (Git Push)
       │
       ▼
Jenkins Declarative Pipeline (7 Stages)
  ├── 1. Build                   ──▶ Maven build (`./mvnw clean package -DskipTests`)
  ├── 2. Test                    ──▶ Automated unit/integration tests with DB credentials
  ├── 3. SonarQube Analysis      ──▶ Static code quality & bug/code-smell analysis
  ├── 4. OWASP Dependency Check  ──▶ CVE vulnerability scanning & HTML/XML report publishing
  ├── 5. Docker Build            ──▶ Multi-stage builds (Backend Spring Boot + Frontend React/Nginx)
  ├── 6. Publish                 ──▶ Push images securely to GitHub Container Registry (ghcr.io)
  └── 7. Deploy to Kubernetes    ──▶ Apply K8s manifests & trigger zero-downtime rollout restart
                                          │
                                          ▼
                               Kubernetes Cluster
                        ┌─────────────────────────────────┐
                        │       Traefik Ingress           │
                        │    (http://employee.local)      │
                        └───────────┬─────────────────────┘
                                    │
                  ┌─────────────────┴─────────────────┐
                  │ (Path: /)                         │ (Path: /user, /users)
                  ▼                                   ▼
         Frontend Service (ClusterIP)        Backend Service (ClusterIP)
         React + Nginx Pod (1x)              Spring Boot Pods (2x)
                                                      │
                                                      ▼
                                             MySQL Service (ClusterIP)
                                             MySQL Pod + Persistent Volume
```

---

## Tech Stack

* **Frontend:** React, Axios, NGINX (Multi-stage Docker build)
* **Backend:** Java 17, Spring Boot, Maven (Multi-stage Docker build)
* **Database:** MySQL
* **Code Quality & Security (DevSecOps):** SonarQube, OWASP Dependency-Check (NVD API)
* **Containerization & Registry:** Docker, BuildKit, GitHub Container Registry (`ghcr.io`)
* **CI/CD Automation:** Jenkins (Declarative Pipeline, Credentials Binding, SonarQube Scanner, Dependency-Check, Kubernetes CLI Plugin)
* **Orchestration & Ingress:** Kubernetes (Deployments, ClusterIP Services, **Traefik Ingress Controller**, Health Probes, Secrets)

---

## Project Structure

```text
Employee-Registration-System-/
├── Backend/
│   └── Employee Registration/
│       └── Employee-Registration/   # Spring Boot source, pom.xml & Dockerfile
├── Frontend/
│   └── fullstack-front/             # React source, package.json & multi-stage Dockerfile
├── Jenkinsfile                      # 7-stage DevSecOps CI/CD pipeline
├── compose.yaml                     # Local multi-container Docker Compose setup
├── mysql-deployment.yaml            # MySQL database deployment manifest
├── mysql-service.yaml               # Internal ClusterIP service for MySQL
├── backend-deployment.yaml          # Spring Boot deployment with startupProbe & GHCR pull secret
├── backend-service.yaml           # Internal ClusterIP service for Backend API
├── frontend-deployment.yaml         # React/Nginx deployment with Always pull policy
├── frontend-service.yaml          # Internal ClusterIP service for Frontend
└── employee-ingress.yaml            # Traefik Ingress path & host-based routing rules
```

---

## Key DevSecOps & Kubernetes Highlights

* **Shift-Left Security & Code Quality:** Integrates **SonarQube** for static code analysis and **OWASP Dependency-Check** (authenticated with NVD API key) to detect known CVEs in Maven dependencies before containerization.
* **Multi-Stage Docker Builds:** Separates build tools (Maven / Node.js) from lightweight runtime images to reduce image size and security footprint.
* **Traefik Ingress Path-Based Routing:** Routes external HTTP traffic (`employee.local`) to the Frontend (`/`), while forwarding API calls (`/user`, `/users`) internally to the Spring Boot Backend service without CORS issues.
* **Zero-Downtime Rolling Updates:** Uses `imagePullPolicy: Always` paired with `kubectl rollout restart` to replace running pods smoothly without downtime.
* **Self-Healing Health Probes:** Tuned `startupProbe` thresholds on Spring Boot pods to accommodate JVM and Hibernate connection-pool initialization.

---

## Real-World Challenges & Troubleshooting

During setup and deployment across WSL2, Docker Desktop, and constrained mobile hotspot connectivity, several infrastructure and networking issues were diagnosed and resolved:

1. **Frontend-to-Backend API Connectivity (`axios.post` Routing):**
   * *Root Cause:* Hardcoded `http://localhost:8080` API URLs in React (`axios.post`) failed inside Kubernetes because browser requests could not directly reach internal `ClusterIP` backend pods.
   * *Fix:* Replaced hardcoded localhost URLs with relative API paths (`/user`, `/users`) and configured **Traefik Ingress** path-based routing rules to forward backend API endpoints directly to `backend-service:8080`.
2. **Docker Build `ECONNRESET` & Network Timeouts (`npm ci`):**
   * *Root Cause:* Mobile hotspot MTU packet fragmentation and high parallel socket concurrency during `npm ci`.
   * *Fix:* Configured Docker Engine `"mtu": 1350`, throttled npm sockets with `--maxsockets=2`, and enabled BuildKit cache mounts (`--mount=type=cache`).
3. **GHCR Image Push Header Timeouts:**
   * *Root Cause:* Parallel layer uploads saturating mobile upload bandwidth (`timeout awaiting response headers`).
   * *Fix:* Limited Docker daemon `"max-concurrent-uploads": 1` and re-authenticated prior to frontend image push in Jenkins.
4. **Containerized Jenkins to Kubernetes API Connectivity:**
   * *Root Cause:* Loopback `127.0.0.1` inside `kubeconfig` unreachable from inside the Jenkins container, plus TLS SAN mismatch.
   * *Fix:* Flattened `kubeconfig` (`--raw --flatten`), routed traffic via `host.docker.internal`, and stored it securely as a Jenkins `Secret file` (`kubeconfig-cred`).
5. **Backend Pod `CrashLoopBackOff` on Startup:**
   * *Root Cause:* Kubernetes `startupProbe` terminated Spring Boot pods before JVM and MySQL connection pool warm-up completed (`Client.Timeout exceeded`).
   * *Fix:* Adjusted `startupProbe` (`timeoutSeconds: 5`, `failureThreshold: 18`, `periodSeconds: 10`) to provide a 180-second startup window.

---

## Prerequisites & Jenkins Credentials

To run this pipeline in Jenkins, configure the following credentials under **Manage Jenkins > Credentials**:

| Credential ID | Type | Purpose |
| :--- | :--- | :--- |
| `mysql-db-password` | Secret text | Database password injected during Maven `./mvnw test` |
| `nvd-api-key` | Secret text | NVD API key for OWASP Dependency-Check vulnerability database updates |
| `ghcr-credentials` | Username with password | GitHub username & PAT (`write:packages`) for pushing images to `ghcr.io` |
| `kubeconfig-cred` | Secret file | Flattened `kubeconfig` for deploying manifests to Kubernetes |

Additionally, create the image pull secret inside your Kubernetes cluster:
```bash
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username=<YOUR_GITHUB_USERNAME> \
  --docker-password=<YOUR_GITHUB_PAT>
```

---

## How to Run Locally

### Option 1: Using Docker Compose
```bash
docker compose up --build -d
```

### Option 2: Deploying on Kubernetes (with Traefik)
```bash
kubectl apply -f mysql-deployment.yaml -f mysql-service.yaml
kubectl apply -f backend-deployment.yaml -f backend-service.yaml
kubectl apply -f frontend-deployment.yaml -f frontend-service.yaml
kubectl apply -f employee-ingress.yaml
```
Add `127.0.0.1 employee.local` to your local `hosts` file and access the app via Traefik (`http://employee.local`).

---
*Note: Base full-stack application source code was cloned for DevOps implementation; all multi-stage Dockerfiles, Jenkins DevSecOps pipeline, GHCR integration, and Kubernetes/Traefik manifests were configured end-to-end.*
