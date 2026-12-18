# SET B — ESE Question Paper SSED (AI316B)

## Task: Deployment of Fullstack Applications in Kubernetes

| Particular | Details |
|---|---|
| Task | Deployment and Monitoring of an Online Food Ordering System |
| Duration | 3 Hours |
| Maximum Marks | 100 |
| Questions | 2 (50 marks each) |

## General Instructions

1. Attempt both questions. Both questions are based on the **same Online Food Ordering application** supplied in the Set B starter project.
2. Use Minikube, Kind, or any available Kubernetes cluster.
3. Build and push application images to Docker Hub or another accessible container registry.
4. Use standard Kubernetes resources and YAML manifests. Do not use cloud-provider-specific services.
5. Use Ingress where available; otherwise use NodePort or `kubectl port-forward`.
6. Use the supplied Angular frontend, Java Spring Boot backend, and MySQL database as the application baseline.
7. You may modify the supplied source code and configuration to complete the tasks.
8. Submit source code, Dockerfiles, Kubernetes manifests, Prometheus configuration, Grafana dashboard export, screenshots, and a README containing commands and URLs.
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

# Q1. Containerization and Kubernetes Deployment of the Online Food Ordering System (50 Marks)

## Scenario

A food delivery company wants to deploy an Online Food Ordering System. Customers can browse a sample menu, select food items, and place demo orders.

The supplied starter application contains:

- **Frontend:** Angular application.
- **Backend:** Java Spring Boot REST API.
- **Database:** MySQL configuration and service.
- **API endpoints:** `/api/menu`, `/api/orders`, `/health`, and `/actuator/prometheus`.

Your task is to containerize the application and deploy it on Kubernetes.

### Part A — Docker Containerization (10 Marks)

1. Review the supplied Angular and Spring Boot source code.
2. Create or optimize Dockerfiles for the Angular frontend and Spring Boot backend.
3. Use multi-stage builds to separate build-time and runtime environments.
4. Build and tag both images.
5. Push both images to Docker Hub or another accessible registry.
6. Configure the backend's MySQL connection using environment variables.

### Part B — Kubernetes Deployment (30 Marks)

Create and apply Kubernetes manifests to deploy the application.

1. Create a Namespace named `food-ordering`.
2. Create Deployments for frontend, backend, and MySQL.
3. Create ClusterIP Services for backend and MySQL.
4. Expose the frontend using Ingress or NodePort.
5. Create a ConfigMap for non-sensitive configuration such as database host, database name, and application port.
6. Create a Secret for MySQL credentials.
7. Create a PVC for MySQL data persistence.
8. Configure CPU and memory requests and limits for frontend and backend.
9. Configure liveness and readiness probes for the Spring Boot backend using `/health`.
10. Configure the backend to use Kubernetes Service DNS to connect to MySQL.
11. Verify that the frontend can retrieve the menu and submit a demo order through the backend.

### Verification

- `kubectl get pods -n food-ordering` shows the application Pods Running/Ready.
- `kubectl get svc -n food-ordering` shows the expected Services.
- `kubectl get pvc -n food-ordering` shows the database PVC Bound, where dynamic provisioning is available.
- The frontend is accessible through the configured URL or port-forward.
- The menu loads and a demo order request returns a successful response.

### Q1 Deliverables

- Angular and Spring Boot Dockerfiles.
- Docker image names and registry links.
- Namespace, Deployment, Service, ConfigMap, Secret, PVC, and Ingress/NodePort manifests.
- Screenshots or command output showing successful deployment.
- Application URL and test evidence for menu retrieval and demo order submission.

**Expected Outcome:** The Online Food Ordering frontend, backend, and MySQL database are containerized and deployed on Kubernetes, with working service connectivity, configuration, health probes, and persistent database storage.

### Q1 Marking Scheme

| Component | Marks |
|---|---:|
| Frontend and backend Dockerfiles/builds | 6 |
| Image tagging and registry push | 4 |
| Namespace, Deployments and Services | 10 |
| ConfigMap and Secret | 4 |
| MySQL PVC and persistence configuration | 4 |
| Ingress/NodePort and application connectivity | 4 |
| Resource requests/limits and health probes | 4 |
| Demonstration and deployment evidence | 4 |
| Documentation and submission quality | 4 |
| **Total** | **50** |

---

# Q2. Performance Monitoring, Dashboarding and Alerting for the Online Food Ordering System (50 Marks)

## Scenario

The Online Food Ordering System has been deployed successfully. The company wants to monitor API traffic, response latency, and server errors to ensure a responsive customer experience.

Continue working with the **same Online Food Ordering deployment from Q1**. Do not create a different application.

### Part A — Application Metrics and Prometheus (20 Marks)

1. Verify that the Spring Boot application exposes Prometheus-compatible metrics at `/actuator/prometheus`.
2. Ensure Spring Boot Actuator and the Micrometer Prometheus registry are enabled.
3. Configure Prometheus to scrape the backend Service in the `food-ordering` Namespace.
4. Verify that the backend scrape target is `UP`.
5. Execute and explain these PromQL queries. The metric names below are standard Micrometer HTTP server metric names; adapt them only if the deployed instrumentation differs.

**Query 1 — HTTP request rate**
```promql
sum(rate(http_server_requests_seconds_count[5m]))
```

**Query 2 — 95th percentile HTTP response latency**
```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_server_requests_seconds_bucket[5m])
  )
)
```

**Query 3 — HTTP 5xx response rate**
```promql
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
```

### Part B — Grafana Dashboard (15 Marks)

Connect Grafana to Prometheus and create a dashboard named **Food Ordering Application Performance**.

Include the following panels:

1. HTTP request rate over time.
2. 95th percentile HTTP response latency.
3. HTTP 5xx response rate.
4. Backend Pod availability or readiness, if kube-state-metrics is available.

For each panel, provide a meaningful title, correct query, and suitable visualization.

### Part C — Alerting (10 Marks)

Create one Grafana alert rule:

- Alert condition: 95th percentile HTTP response latency exceeds 1 second for 2 consecutive minutes.
- Use a minimum-traffic condition or explain how you avoid false alerts when there are no requests.
- Configure an alert evaluation interval and a meaningful rule name.
- Demonstrate the alert rule using a controlled test condition or simulated metric if necessary. External email delivery is not required.

### Part D — Verification and Documentation (5 Marks)

1. Demonstrate the Prometheus target status.
2. Demonstrate all dashboard panels with collected data.
3. Show the configured alert rule and its evaluation status.
4. Submit the Prometheus configuration, Grafana dashboard JSON export, screenshots, and PromQL queries.

### Q2 Deliverables

- Spring Boot metrics endpoint evidence.
- Prometheus scrape configuration.
- Three PromQL queries and their output screenshots.
- Grafana dashboard JSON export.
- Dashboard screenshots showing the required panels.
- Alert rule configuration and screenshot.
- Short README explaining how to reproduce the monitoring setup.

**Expected Outcome:** The deployed Online Food Ordering application is monitored through Prometheus, visualized in Grafana, and protected by a latency alert rule.

### Q2 Marking Scheme

| Component | Marks |
|---|---:|
| Spring Boot Actuator and Prometheus metrics | 6 |
| Prometheus scrape configuration and target verification | 6 |
| Three PromQL queries and interpretation | 8 |
| Grafana data source and dashboard panels | 15 |
| Alert rule configuration and demonstration | 10 |
| Documentation and evidence | 5 |
| **Total** | **50** |

---

## Examiner Notes

1. Students may use `kube-prometheus-stack` or manually deployed Prometheus and Grafana.
2. Prometheus must be able to reach the Spring Boot metrics endpoint through a Kubernetes Service or another documented in-cluster target.
3. Micrometer metric names and labels may vary with application versions and configuration. Accept equivalent working PromQL queries when students document the metrics exposed by their application.
4. Pod readiness metrics may require kube-state-metrics. If it is not available in the examination cluster, assess the application metrics panels and allow students to document the missing cluster-level exporter.
5. HPA is not required in this Set B paper.
6. Use the cluster's default StorageClass for PVC provisioning where available. If dynamic provisioning is unavailable, assess the PVC manifest and documented storage limitation fairly.
7. Award marks for working, verifiable configurations rather than the mere presence of YAML files.


---

# Implementation, Deployment & Monitoring Guide

## Repository Structure Added / Updated

- **Containerization (Q1 Part A):**
  - `backend/Dockerfile`: Multi-stage build (`maven:3.9.9-eclipse-temurin-17-alpine` → `eclipse-temurin:17-jre-alpine`, non-root `app` user).
  - `frontend/Dockerfile`: Multi-stage build (`node:20.18.1-alpine` → `nginx:1.27.3-alpine`, lockfile-aware `npm ci`/`npm install`, copies `dist/food-ui/browser`).
  - `frontend/nginx.conf`: Proxies `/api/`, `/actuator/`, and `/health` to Kubernetes Service DNS `backend:8080` with `Host`, `X-Real-IP`, `X-Forwarded-For`, and `X-Forwarded-Proto`.
  - `backend/src/main/resources/application.properties`: Environment-driven configuration (`SERVER_PORT`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, `SPRING_DATASOURCE_*`) plus `management.metrics.distribution.percentiles-histogram.http.server.requests=true`.
  - `docker-compose.yml`: Local multi-container verification stack (`mysql:8.0.40`, backend, frontend).
- **Docker Hub Images:**
  - `ashycoding/food-ordering-backend:1.0.1` (`1.0.0` initial Stage 1 image; `1.0.1` adds Micrometer HTTP histogram buckets & optional `delayMs` test param)
  - `ashycoding/food-ordering-frontend:1.0.0`
- **Kubernetes Manifests (`food-ordering` Namespace, Q1 Part B):**
  - `k8s/00-namespace.yaml`, `k8s/01-configmap.yaml`, `k8s/02-secret.yaml` (template only — real credentials created from gitignored `.env`), `k8s/03-database-pvc.yaml`, `k8s/04-database.yaml`, `k8s/05-backend.yaml`, `k8s/06-frontend.yaml`, `k8s/07-ingress.yaml`.
- **Observability (Q2):**
  - `prometheus/prometheus.yml` and `k8s/monitoring/` (`00-namespace.yaml`, `01-prometheus.yaml`, `02-grafana.yaml`).
  - `grafana/food-ordering-dashboard.json` (**Food Ordering Application Performance** dashboard export).
  - `grafana/alert-rule.yaml` (**High p95 HTTP Latency (> 1s for 2m)** alert rule with zero/low-traffic guard).

---

## Reproducing Q1 & Q2 Locally (Git Bash / Docker Desktop Kubernetes)

### 1. Prepare `.env` (Never Commit `.env`)

```bash
cp .env.example .env
```

### 2. Deploy Application (`food-ordering` Namespace)

```bash
kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-configmap.yaml
kubectl create secret generic mysql-secret -n food-ordering \
  --from-env-file=.env --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f k8s/03-database-pvc.yaml -f k8s/04-database.yaml \
  -f k8s/05-backend.yaml -f k8s/06-frontend.yaml -f k8s/07-ingress.yaml

kubectl get pods,svc,pvc,ingress -n food-ordering
```

### 3. Deploy Prometheus & Grafana (`monitoring` Namespace)

```bash
kubectl apply -f k8s/monitoring/00-namespace.yaml
kubectl apply -f k8s/monitoring/01-prometheus.yaml

kubectl create secret generic grafana-secret -n monitoring \
  --from-env-file=.env --dry-run=client -o yaml | kubectl apply -f -
kubectl create configmap grafana-dashboard -n monitoring \
  --from-file=food-ordering-dashboard.json=grafana/food-ordering-dashboard.json \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl create configmap grafana-alerting -n monitoring \
  --from-file=alert-rule.yaml=grafana/alert-rule.yaml \
  --dry-run=client -o yaml | kubectl apply -f -

kubectl apply -f k8s/monitoring/02-grafana.yaml
kubectl get pods,svc -n monitoring
```

### 4. Access URLs (`kubectl port-forward`)

*(Host ports `8081`, `18080`, `19090`, and `13000` avoid conflicts with existing local ports `80`, `3000`, `3306`, and `9090`.)*

- **Frontend UI:** `http://localhost:8081/` (`kubectl port-forward -n food-ordering svc/frontend 8081:80`)
- **Backend Health / Metrics:** `http://localhost:18080/health` and `http://localhost:18080/actuator/prometheus` (`kubectl port-forward -n food-ordering svc/backend 18080:8080`)
- **Prometheus UI & Targets:** `http://localhost:19090/targets` (`kubectl port-forward -n monitoring svc/prometheus 19090:9090`)
- **Grafana UI:** `http://localhost:13000` (`kubectl port-forward -n monitoring svc/grafana 13000:3000`, credentials from `.env` `GF_SECURITY_ADMIN_USER` / `GF_SECURITY_ADMIN_PASSWORD`)

---

## PromQL Queries & Interpretation

1. **HTTP Request Rate:**
   ```promql
   sum(rate(http_server_requests_seconds_count[5m]))
   ```
   Computes the aggregate incoming HTTP request rate (requests/second) across all Spring Boot endpoints and status codes over a 5-minute rate window.

2. **95th Percentile HTTP Response Latency:**
   ```promql
   histogram_quantile(
     0.95,
     sum by (le) (
       rate(http_server_requests_seconds_bucket[5m])
     )
   )
   ```
   Aggregates Prometheus histogram bucket rates across all routes and computes the 95th percentile response duration in seconds (95% of requests complete at or below this latency). Enabled in Spring Boot via `management.metrics.distribution.percentiles-histogram.http.server.requests=true`.

3. **HTTP 5xx Response Rate:**
   ```promql
   sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
   ```
   Measures server-side error throughput (HTTP `500–599` responses/second). In the Grafana dashboard, `or on() vector(0)` is appended so the panel displays `0` cleanly when no `5xx` error series exist.

4. **Backend Availability / Readiness Note:**
   `kube-state-metrics` is not installed in the `docker-desktop` cluster, so Panel 4 monitors `up{job="food-ordering-spring"}` (scrape target availability). If `kube-state-metrics` is added, `kube_pod_status_ready{namespace="food-ordering",pod=~"backend-.*",condition="true"}` can be used directly.

---

## Latency Alert Rule & Controlled Test

- **Rule (`grafana/alert-rule.yaml`):** `High p95 HTTP Latency (> 1s for 2m)`, evaluated every `30s`, `for: 2m`.
- **No-traffic guard:** Reduces `A` (p95 latency) → `B` and `C` (total request rate) → `D` using `last` with `replaceNN(0)`, then evaluates `($B > 1) && ($D > 0.05)` with `noDataState: OK`. When traffic is zero (`histogram_quantile` returns `NaN`), `$D > 0.05` is false, preventing false alerts.
- **Controlled Trigger Test:** Send repeated requests with `delayMs=1400` (`GET /api/menu?delayMs=1400`) for ~2.5 minutes:
  ```bash
  for i in $(seq 1 90); do
    curl -s "http://localhost:8081/api/menu?delayMs=1400" >/dev/null
  done
  ```
  Grafana transitions `Normal` → `Pending` → `Firing` (`Alerting`) once `p95 > 1s` holds for 2 consecutive minutes.

---

## Pull Request Description

- **Student Name:** `Ashok Gangwar`
- **University Roll Number:** `202401100400057`
- **Forked Repository:** `https://github.com/ashycoding/SSED-ESE-Set-B`
- **Target Upstream:** `https://github.com/atindeRR/SSED-ESE-Set-B`
- **Docker Hub Images:**
  - `https://hub.docker.com/r/ashycoding/food-ordering-backend` (`ashycoding/food-ordering-backend:1.0.1`, `:1.0.0`)
  - `https://hub.docker.com/r/ashycoding/food-ordering-frontend` (`ashycoding/food-ordering-frontend:1.0.0`)
- **Deployment Details:** Docker Desktop Kubernetes (`food-ordering` and `monitoring` namespaces; MySQL `ClusterIP` + `1Gi` PVC, backend `ClusterIP` with `/health` probes and `ConfigMap`/`Secret`, frontend `NodePort 30088` + `port-forward`, Prometheus `v2.55.1`, Grafana `11.4.0`).
- **Working URLs (`kubectl port-forward` & In-Cluster DNS):**
  - Frontend UI: `http://localhost:8081/` (`GET /api/menu`, `POST /api/orders`, `/actuator/prometheus`)
  - Backend Health & Metrics: `http://localhost:18080/health`, `http://localhost:18080/actuator/health`, `http://localhost:18080/actuator/prometheus`
  - Prometheus UI & Targets: `http://localhost:19090/` and `http://localhost:19090/targets`
  - Grafana Dashboard: `http://localhost:13000/d/food-ordering-perf/food-ordering-application-performance`
  - Grafana Alert Rule: `http://localhost:13000/alerting/grafana/food-ordering-high-p95-latency/view`
  - In-cluster DNS: `http://backend.food-ordering.svc.cluster.local:8080`, `mysql.food-ordering.svc.cluster.local:3306`, `http://prometheus.monitoring.svc.cluster.local:9090`
- **Summary of Tasks Completed:** Q1 Part A multi-stage Dockerization & Docker Hub push; Q1 Part B Kubernetes manifests, persistence, Service DNS, probes & API verification; Q2 Prometheus scraping, 3 PromQL queries, **Food Ordering Application Performance** Grafana dashboard export, and guarded `p95 > 1s` for `2m` latency alert rule verified via controlled load test.
