# SET A — ESE Question Paper SSED (AI316B)

## Task: Deployment of Fullstack Applications in Kubernetes

| Particular | Details |
|---|---|
| Task | Deployment and Monitoring of an Online Bookstore |
| Duration | 3 Hours |
| Maximum Marks | 100 |
| Questions | 2 (50 marks each) |

## General Instructions

1. Attempt both questions. Both questions are based on the **same Online Bookstore application** supplied in the Set A starter project.
2. Use Minikube, Kind, or any available Kubernetes cluster.
3. Build and push application images to Docker Hub or another accessible container registry.
4. Use standard Kubernetes resources and YAML manifests. Do not use cloud-provider-specific services.
5. Use Ingress where available; otherwise use NodePort or `kubectl port-forward`.
6. Use the supplied React frontend, Node.js/Express backend, and PostgreSQL database as the application baseline.
7. You may modify the supplied source code and configuration to complete the tasks.
8. Submit source code, Dockerfiles, Kubernetes manifests, Prometheus configuration, Grafana dashboard export, screenshots, and a README containing URLs.
9. **Fork the Repository:** Before cloning the starter project, students must fork the official Set A repository into their own GitHub account.

10. **Clone Your Fork:** Clone the forked repository to your local system. Do not directly clone the instructor's original repository.

11. **Work on Your Fork:** Complete all tasks, including Dockerfiles, Kubernetes manifests, Prometheus configuration, Grafana dashboard exports, and documentation, within your forked repository.

12. **Commit and Push:** Commit your changes regularly with meaningful commit messages and push them to your forked GitHub repository.

13. **Create a Pull Request:** Once all tasks are completed, create a Pull Request (PR) from your forked repository to the original instructor repository.

14. **PR Documentation:** Include your name, university roll number, deployment details, application URL, and a summary of completed tasks in the Pull Request description.

15. **Final Submission:** Submit the following on Moodle:
    - GitHub repository URL (forked repository).
    - Pull Request URL.
    - Completed project source code and configuration files.
    - Screenshots and evidence of successful deployment and monitoring.
    - README.md containing setup instructions, application URLs, and verification steps.

**Important:** Submission through a GitHub Pull Request is mandatory. Submissions without a valid Pull Request will be considered incomplete.

---

# Q1. Containerization and Kubernetes Deployment of the Online Bookstore (50 Marks)

## Scenario

A university wants to deploy an Online Bookstore where students can browse books, view book details, and place demo orders.

The supplied starter application contains:

- **Frontend:** React with Vite.
- **Backend:** Node.js/Express REST API.
- **Database:** PostgreSQL.
- **API endpoints:** `/api/books`, `/api/orders`, `/health`, and `/metrics`.

Your task is to containerize the application and deploy it on Kubernetes.

### Part A — Docker Containerization (10 Marks)

1. Review the supplied frontend and backend source code.
2. Create or optimize Dockerfiles for the React frontend and Node.js backend.
3. Use a multi-stage build for the frontend and an appropriately optimized backend image.
4. Build and tag both images.
5. Push both images to Docker Hub or another accessible registry.
6. Ensure the backend receives its PostgreSQL connection string through environment variables.

### Part B — Kubernetes Deployment (30 Marks)

Create and apply Kubernetes manifests to deploy the application.

1. Create a Namespace named `bookstore`.
2. Create Deployments for frontend, backend, and PostgreSQL.
3. Create ClusterIP Services for backend and PostgreSQL.
4. Expose the frontend using Ingress or NodePort.
5. Create a ConfigMap for non-sensitive configuration such as database host, database name, and application port.
6. Create a Secret for PostgreSQL username and password.
7. Create a PVC for PostgreSQL data persistence.
8. Configure CPU and memory requests and limits for frontend and backend.
9. Configure liveness and readiness probes for the backend using `/health`.
10. Configure the application to use Kubernetes Service DNS for backend-to-database communication.
11. Verify that the frontend can retrieve the book catalogue and submit a demo order through the backend.

### Verification

- `kubectl get pods -n bookstore` shows the application Pods Running/Ready.
- `kubectl get svc -n bookstore` shows the expected Services.
- `kubectl get pvc -n bookstore` shows the database PVC Bound, where dynamic provisioning is available.
- The frontend is accessible through the configured URL or port-forward.
- The book catalogue loads and a demo order request returns a successful response.

### Q1 Deliverables

- Frontend and backend Dockerfiles.
- Docker image names and registry links.
- Namespace, Deployment, Service, ConfigMap, Secret, PVC, and Ingress/NodePort manifests.
- Screenshots or command output showing successful deployment.
- Application URL and test evidence for listing books and placing a demo order.

### Q1 Marking Scheme

| Component | Marks |
|---|---:|
| Frontend and backend Dockerfiles/builds | 6 |
| Image tagging and registry push | 4 |
| Namespace, Deployments and Services | 10 |
| ConfigMap and Secret | 4 |
| PostgreSQL PVC and persistence configuration | 4 |
| Ingress/NodePort and application connectivity | 4 |
| Resource requests/limits and health probes | 4 |
| Demonstration and deployment evidence | 4 |
| Documentation and submission quality | 4 |
| **Total** | **50** |

---

# Q2. Monitoring, Dashboarding and Alerting for the Online Bookstore (50 Marks)

## Scenario

The Online Bookstore has been deployed successfully. The university now wants to monitor application traffic, HTTP errors, and backend resource usage so that operational problems can be identified quickly.

Continue working with the **same Online Bookstore deployment from Q1**. Do not create a different application.

### Part A — Application Metrics and Prometheus (20 Marks)

1. Verify that the backend exposes Prometheus-compatible metrics at `/metrics`.
2. If required, instrument the backend using a Prometheus client library.
3. Ensure that the metrics include HTTP request counts and process/container metrics where available.
4. Configure Prometheus to scrape the backend Service in the `bookstore` Namespace.
5. Verify that the backend scrape target is `UP`.
6. Execute and explain these PromQL queries. Adjust label names only when your instrumentation uses different names.

**Query 1 — HTTP request rate**
```promql
sum(rate(http_requests_total[5m]))
```

**Query 2 — HTTP requests grouped by status code**
```promql
sum by (status_code) (http_requests_total)
```

**Query 3 — CPU usage for containers in the bookstore namespace**
```promql
sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container!="", container!="POD"}[5m]))
```

### Part B — Grafana Dashboard (15 Marks)

Connect Grafana to Prometheus and create a dashboard named **Online Bookstore Monitoring**.

Include the following panels:

1. HTTP request rate over time.
2. HTTP requests grouped by status code.
3. Backend CPU usage.
4. Backend Pod availability or readiness, if kube-state-metrics is available.

For each panel, provide a meaningful title, correct query, and suitable visualization.

### Part C — Alerting (10 Marks)

Create one Grafana alert rule:

- Alert condition: HTTP 5xx error rate exceeds 5% for 2 consecutive minutes.
- Use a minimum-traffic condition or explain how you avoid false alerts when no requests are being served.
- Configure an alert evaluation interval and a meaningful rule name.
- Demonstrate the alert rule using a controlled test condition or simulated metric if necessary. External email delivery is not required.

An example error-rate expression, if the relevant metric labels are available:

```promql
(
  sum(rate(http_requests_total{status_code=~"5.."}[5m]))
  /
  clamp_min(sum(rate(http_requests_total[5m])), 0.001)
) * 100
```

### Part D — Verification and Documentation (5 Marks)

1. Demonstrate the Prometheus target status.
2. Demonstrate all dashboard panels with collected data.
3. Show the configured alert rule and its evaluation status.
4. Submit the Prometheus configuration, Grafana dashboard JSON export, screenshots, and PromQL queries.

### Q2 Deliverables

- Backend metrics endpoint evidence.
- Prometheus scrape configuration.
- Three PromQL queries and their output screenshots.
- Grafana dashboard JSON export.
- Dashboard screenshots showing the required panels.
- Alert rule configuration and screenshot.
- Short README explaining how to reproduce the monitoring setup.

**Expected Outcome:** The deployed Online Bookstore is monitored through Prometheus, visualized in Grafana, and protected by an alert rule for elevated HTTP 5xx errors.

### Q2 Marking Scheme

| Component | Marks |
|---|---:|
| Backend metrics endpoint and instrumentation | 6 |
| Prometheus scrape configuration and target verification | 6 |
| Three PromQL queries and interpretation | 8 |
| Grafana data source and dashboard panels | 15 |
| Alert rule configuration and demonstration | 10 |
| Documentation and evidence | 5 |
| **Total** | **50** |

---

Best of Luck

---

# Submission: Setup, URLs and Verification

## Images (Docker Hub)

| Component | Image |
|---|---|
| Backend | `arnavbhardwaj123/bookstore-backend:1.0.1` |
| Frontend | `arnavbhardwaj123/bookstore-frontend:1.0.0` |

## Application URLs

| Component | URL | Exposed by |
|---|---|---|
| Online Bookstore | http://localhost:30080 | `frontend` Service (NodePort 30080) |
| Book API | http://localhost:30080/api/books | Nginx in the frontend proxies `/api` to the `backend` Service |
| Backend metrics | http://localhost:30080/metrics | Nginx proxy to `backend:3000/metrics` |
| Prometheus | http://localhost:30090 | `prometheus` Service (NodePort 30090) |
| Grafana | http://localhost:30030 (`admin` / `Bookstore2026`) | `grafana` Service (NodePort 30030) |
| Ingress | http://localhost/ | `bookstore-ingress`, needs an ingress-nginx controller |

Tested on Docker Desktop Kubernetes (kind provisioner), which does not publish NodePorts on the host. There, use port-forwarding on the same ports:

```bash
kubectl port-forward -n bookstore svc/frontend 30080:80
kubectl port-forward -n monitoring svc/prometheus 30090:9090
kubectl port-forward -n monitoring svc/grafana 30030:3000
```

## Project structure

| Path | Purpose |
|---|---|
| `frontend/Dockerfile` | Multi-stage build: `node:22-alpine` builds the Vite app, `nginx:1.27-alpine` serves it |
| `backend/Dockerfile` | `node:22-alpine`, production dependencies only, non-root `node` user, HEALTHCHECK |
| `k8s/00`–`08` | Namespace, ConfigMap, Secret, PVC, PostgreSQL, backend, frontend, Ingress, HPA |
| `prometheus/prometheus.yml` | Prometheus scrape configuration |
| `k8s/monitoring/` | Prometheus (with RBAC), kube-state-metrics, Grafana |
| `grafana/dashboards/online-bookstore-monitoring.json` | Grafana dashboard export |
| `grafana/provisioning/` | Grafana data source, dashboard provider and 5xx alert rule |
| `scripts/generate-traffic.sh` / `.ps1` | Demo traffic and controlled HTTP 5xx errors for the alert test |

## Q1: Build, push and deploy

```bash
# Build and push the images
docker build -t arnavbhardwaj123/bookstore-backend:1.0.1 ./backend
docker build -t arnavbhardwaj123/bookstore-frontend:1.0.0 ./frontend
docker push arnavbhardwaj123/bookstore-backend:1.0.1
docker push arnavbhardwaj123/bookstore-frontend:1.0.0

# Deploy
kubectl apply -f k8s/
```

- The backend gets its connection string only from the `DATABASE_URL` environment variable. It is built from ConfigMap `bookstore-config` (`DB_HOST=postgres.bookstore.svc.cluster.local`, `DB_PORT`, `DB_NAME`) and Secret `bookstore-db-secret` (`POSTGRES_USER`, `POSTGRES_PASSWORD`).
- Requests and limits are set for every container. The backend has liveness and readiness probes on `/health`.

### Verification

```bash
kubectl get pods -n bookstore      # all Pods Running and READY 1/1
kubectl get svc -n bookstore       # backend and postgres ClusterIP, frontend NodePort 30080
kubectl get pvc -n bookstore       # postgres-pvc Bound

curl http://localhost:30080/api/books
curl -X POST http://localhost:30080/api/orders -H "Content-Type: application/json" -d '{"bookIds":[1]}'
# -> {"message":"Demo order accepted","bookIds":[1],"orderId":"ORD-..."}

# Persistence: data survives a PostgreSQL Pod restart
kubectl delete pod -n bookstore -l app=postgres
kubectl wait --for=condition=Ready pod -l app=postgres -n bookstore --timeout=120s
curl http://localhost:30080/api/books
```

## Q2: Reproduce the monitoring setup

```bash
kubectl apply -f k8s/monitoring/00-namespace.yaml
kubectl create configmap prometheus-config -n monitoring --from-file=prometheus/prometheus.yml
kubectl create configmap grafana-datasources -n monitoring --from-file=grafana/provisioning/datasources/
kubectl create configmap grafana-dashboard-provider -n monitoring --from-file=grafana/provisioning/dashboards/
kubectl create configmap grafana-alerting -n monitoring --from-file=grafana/provisioning/alerting/
kubectl create configmap grafana-dashboards -n monitoring --from-file=grafana/dashboards/
kubectl apply -f k8s/monitoring/
kubectl get pods -n monitoring
```

- **Metrics:** the backend exposes `http_requests_total{method, route, status_code}` and the default process metrics (prom-client) at `/metrics`.
- **Scraping:** Prometheus discovers the `backend` Service endpoints in the `bookstore` namespace. Check http://localhost:30090/targets: `bookstore-backend` should be 2/2 UP. Prometheus also scrapes kubelet cAdvisor and kube-state-metrics.
- **Grafana:** the data source, the **Online Bookstore Monitoring** dashboard and the alert rule are provisioned automatically from the files in `grafana/`.

### PromQL queries

| Query | Meaning |
|---|---|
| `sum(rate(http_requests_total[5m]))` | Total backend requests per second, averaged over 5 minutes |
| `sum by (status_code) (http_requests_total)` | Cumulative request count for each HTTP status code since the Pods started |
| `sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container!="", container!="POD"}[5m]))` | CPU cores used by all bookstore containers. The filters drop the Pod-level series and the pause container. |

### Dashboard panels

1. HTTP request rate
2. HTTP requests by status code
3. Backend CPU usage
4. Backend Pod availability (kube-state-metrics)
5. Request rate by status code
6. HTTP 5xx error rate (%)

### Alert: "Bookstore API - HTTP 5xx error rate above 5%"

- **Condition:** the 5xx error rate is above 5% **and** user traffic is above 0.1 req/s. The traffic guard avoids false alerts when the service is idle. `/metrics` and `/health` are excluded from both the error rate and the traffic.
- **Timing:** evaluated every 1m, with a pending period of 2m, so the condition must hold for 2 consecutive minutes.
- **Demonstration:** `GET /api/simulate-error` returns HTTP 500. Send traffic where 30% of requests go to that endpoint:

```bash
BASE_URL=http://localhost:30080 ERROR_PERCENT=30 DURATION=330 sh scripts/generate-traffic.sh
# PowerShell: .\scripts\generate-traffic.ps1 -ErrorPercent 30 -Seconds 330
```

In Grafana → Alerting → Alert rules, the rule moves Normal → Pending → Firing. It returns to Normal once the errors stop.

## Cleanup

```bash
kubectl delete namespace bookstore monitoring
kubectl delete clusterrole,clusterrolebinding prometheus kube-state-metrics
```
