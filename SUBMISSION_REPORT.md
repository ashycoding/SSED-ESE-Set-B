# SET B — ESE SSED (AI316B): Online Food Ordering System — Verification & Submission Report

## 1. Submission Overview

| Field | Value |
|---|---|
| **Student Name** | Ashok Gangwar |
| **University Roll Number** | `202401100400057` |
| **Course / Exam** | SET B — ESE Question Paper SSED (AI316B) |
| **Application** | Online Food Ordering System (`Campus Eats` — Angular 18 + Spring Boot 3.3.5 + MySQL 8.0.40) |
| **Forked GitHub Repository** | `https://github.com/ashycoding/SSED-ESE-Set-B` |
| **Upstream Repository** | `https://github.com/atindeRR/SSED-ESE-Set-B` |
| **Docker Hub Images** | [`ashycoding/food-ordering-backend`](https://hub.docker.com/r/ashycoding/food-ordering-backend) (`:1.0.1`, `:1.0.0`) · [`ashycoding/food-ordering-frontend`](https://hub.docker.com/r/ashycoding/food-ordering-frontend) (`:1.0.0`) |
| **Kubernetes Cluster** | Docker Desktop Kubernetes (`desktop-control-plane`, Kubernetes `v1.36.1`) |
| **Namespaces** | `food-ordering` (app + DB), `monitoring` (Prometheus + Grafana) |
| **Access URLs (`port-forward`)** | Frontend: `http://localhost:8081/` · Menu API: `http://localhost:8081/api/menu` · Orders API: `http://localhost:8081/api/orders` · Backend Health: `http://localhost:18080/health` · Actuator Health: `http://localhost:18080/actuator/health` · Metrics: `http://localhost:18080/actuator/prometheus` · Prometheus: `http://localhost:19090/targets` · Grafana Dashboard: `http://localhost:13000/d/food-ordering-perf/food-ordering-application-performance` · Grafana Alert Rule: `http://localhost:13000/alerting/grafana/food-ordering-high-p95-latency/view` |
| **In-Cluster Service DNS** | Backend: `http://backend.food-ordering.svc.cluster.local:8080` · MySQL: `mysql.food-ordering.svc.cluster.local:3306` · Prometheus: `http://prometheus.monitoring.svc.cluster.local:9090` · Grafana: `http://grafana.monitoring.svc.cluster.local:3000` |

---

## 2. Q1 Part A — Docker Containerization & Registry Push

### Implementation Summary
- **Backend (`backend/Dockerfile`):** Multi-stage build using pinned `maven:3.9.9-eclipse-temurin-17-alpine` (builder with `/root/.m2` BuildKit cache) and `eclipse-temurin:17-jre-alpine` runtime running as non-root `app` user.
- **Frontend (`frontend/Dockerfile`):** Multi-stage build using pinned `node:20.18.1-alpine` (lockfile-aware `npm ci` / `npm install`, `ng build --configuration=production` outputting to `dist/food-ui/browser`) and `nginx:1.27.3-alpine`.
- **Nginx Reverse Proxy (`frontend/nginx.conf`):** Routes `/api/`, `/actuator/`, and `/health` to Kubernetes Service DNS `backend:8080` with `Host`, `X-Real-IP`, `X-Forwarded-For`, and `X-Forwarded-Proto` headers.
- **Environment-Based MySQL Config (`backend/src/main/resources/application.properties`):** Parameterized `SERVER_PORT`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, and `SPRING_DATASOURCE_*` (including `useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC`).
- **Secrets Hygiene:** `.gitignore` excludes `.env`, `target/`, `dist/`, and `node_modules/`; `.env.example` provides non-sensitive templates only.

### Docker Hub & Compose Verification
- Both images built cleanly and pushed to Docker Hub (`ashycoding/food-ordering-backend:1.0.0` / `:1.0.1`, `ashycoding/food-ordering-frontend:1.0.0`).
- Local `docker compose up -d` verified healthy `mysql:8.0.40`, `/health` (`200`), `/actuator/health` (`{"status":"UP","groups":["liveness","readiness"]}`), `/actuator/prometheus`, `/api/menu`, and `POST /api/orders`.

---

## 3. Q1 Part B — Kubernetes Deployment (`food-ordering` Namespace)

### Deployed Resources
- `k8s/00-namespace.yaml`: `food-ordering` Namespace.
- `k8s/01-configmap.yaml`: `food-ordering-config` (`SERVER_PORT=8080`, `MYSQL_HOST=mysql.food-ordering.svc.cluster.local`, `MYSQL_PORT=3306`, `MYSQL_DATABASE=food`).
- `k8s/02-secret.yaml`: Placeholder template (`mysql-secret` created on-cluster from local gitignored `.env`).
- `k8s/03-database-pvc.yaml`: `mysql-pvc` (`1Gi`, `ReadWriteOnce`, cluster default `standard` StorageClass).
- `k8s/04-database.yaml`: `mysql` Deployment (`mysql:8.0.40`, `Recreate` strategy, `mysqladmin ping` probes) + `ClusterIP` Service (`3306`).
- `k8s/05-backend.yaml`: `backend` Deployment (`ashycoding/food-ordering-backend:1.0.1`, CPU/memory requests & limits, `/health` liveness & readiness probes) + `ClusterIP` Service (`8080`).
- `k8s/06-frontend.yaml`: `frontend` Deployment (`ashycoding/food-ordering-frontend:1.0.0`, CPU/memory requests & limits) + `NodePort` Service (`80:30088`).
- `k8s/07-ingress.yaml`: Standard `Ingress` manifest (cluster has no IngressClass installed, so `kubectl port-forward -n food-ordering svc/frontend 8081:80` / `NodePort` is used).

### Kubernetes & API Verification Evidence

![Q1 Kubernetes and API Verification](screenshots/03-q1-k8s-verification.png)

- **Pods (`food-ordering`):** `backend`, `frontend`, and `mysql` all `1/1 Running` (`0` restarts).
- **PVC:** `mysql-pvc` `Bound` (`1Gi`, `RWO`, `standard`).
- **Service DNS & MySQL JDBC:** Resolved `backend.food-ordering.svc.cluster.local` (`10.96.107.149`) and `mysql.food-ordering.svc.cluster.local` (`10.96.42.216`) inside the cluster; backend HikariCP connected cleanly to MySQL and `/actuator/health` returned `UP`.

### Live Frontend UI Screenshots (`Campus Eats`)

**Menu Loaded from `/api/menu` via Frontend Nginx Proxy:**

![Frontend Menu UI](screenshots/01-frontend-menu.png)

**Demo Order Submitted via `POST /api/orders` (`Demo order received — FOOD-1797585658598`):**

![Frontend Order Confirmation UI](screenshots/02-frontend-order-placed.png)

---

## 4. Q2 Part A — Application Metrics & Prometheus

### Spring Boot Actuator & Histogram Metrics (`/actuator/prometheus`)
- Enabled `management.metrics.distribution.percentiles-histogram.http.server.requests=true` and `management.metrics.distribution.slo.http.server.requests=50ms,100ms,250ms,500ms,1s,2s,5s` in `backend/src/main/resources/application.properties` so `http_server_requests_seconds_bucket` series are emitted for percentile queries.

![Actuator Prometheus Metrics](screenshots/04-q2-actuator-prometheus.png)

### Prometheus Scrape Target Verification (`food-ordering-spring` = `UP`)
- Deployed `prom/prometheus:v2.55.1` in `monitoring` namespace (`k8s/monitoring/01-prometheus.yaml`) scraping `backend.food-ordering.svc.cluster.local:8080/actuator/prometheus` every `15s`.

![Prometheus Targets UP](screenshots/05-prometheus-targets.png)

### Three PromQL Queries & Explanations

1. **Query 1 — HTTP Request Rate:**
   ```promql
   sum(rate(http_server_requests_seconds_count[5m]))
   ```
   Calculates the total incoming HTTP requests per second across all endpoints and response codes averaged over a 5-minute window.

   ![PromQL Query 1 Request Rate](screenshots/06-promql-query1-rate.png)

2. **Query 2 — 95th Percentile HTTP Response Latency:**
   ```promql
   histogram_quantile(
     0.95,
     sum by (le) (
       rate(http_server_requests_seconds_bucket[5m])
     )
   )
   ```
   Aggregates histogram bucket rates across all routes and computes the 95th percentile response duration in seconds (showing normal ~0.05s baseline, controlled 1.40s test spike, and recovery).

   ![PromQL Query 2 p95 Latency](screenshots/07-promql-query2-p95.png)

3. **Query 3 — HTTP 5xx Response Rate:**
   ```promql
   sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
   ```
   Measures server-side `5xx` error rate per second. With zero `5xx` responses on the healthy deployment, Prometheus correctly returns an empty result (and the Grafana dashboard appends `or on() vector(0)` to render `0 req/s`).

   ![PromQL Query 3 5xx Rate](screenshots/08-promql-query3-5xx.png)

---

## 5. Q2 Part B — Grafana Dashboard (`Food Ordering Application Performance`)

- Deployed `grafana/grafana:11.4.0` in `monitoring` namespace (`k8s/monitoring/02-grafana.yaml`) with provisioned Prometheus datasource (`http://prometheus.monitoring.svc.cluster.local:9090`) and exported dashboard [`grafana/food-ordering-dashboard.json`](grafana/food-ordering-dashboard.json).
- **Panels Included:**
  1. **HTTP Request Rate Over Time** (`sum(rate(http_server_requests_seconds_count[5m]))`, `req/s`)
  2. **95th Percentile HTTP Response Latency** (`histogram_quantile(0.95, ...)`, `s`, red threshold line at `1s`)
  3. **HTTP 5xx Response Rate** (`sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) or on() vector(0)`, `req/s`)
  4. **Backend Service Availability (Scrape Target UP)** (`up{job="food-ordering-spring"}`, `UP` / `DOWN` stat panel). *Note per Examiner Note 4: `kube-state-metrics` is not installed in the `docker-desktop` cluster, so availability tracks Prometheus target `up` instead of `kube_pod_status_ready`.*

![Grafana Dashboard](screenshots/09-grafana-dashboard.png)

---

## 6. Q2 Part C — Latency Alert Rule & Controlled Test

- **Rule Name:** `High p95 HTTP Latency (> 1s for 2m)` (`grafana/alert-rule.yaml`, folder `Food Ordering`, evaluation interval `30s`, `for: 2m`).
- **Zero-Traffic / False-Alert Guard:**
  - Query `A` (p95 latency) is reduced via `last` (`replaceNN(0)`) into `B`.
  - Query `C` (total HTTP request rate) is reduced via `last` (`replaceNN(0)`) into `D`.
  - Alert condition `E`: `($B > 1) && ($D > 0.05)` with `noDataState: OK` and `execErrState: OK`. When traffic is absent (`histogram_quantile` returns `NaN`), `$D > 0.05` evaluates to false, preventing false alerts.

![Grafana Alert Rule UI](screenshots/10-grafana-alert-rule.png)

- **Controlled Breach Demonstration:** Sending `GET /api/menu?delayMs=1400` triggered `p95 > 1s` (`1.28s–1.40s`) with active traffic (`0.32–0.90 req/s`), transitioning the Grafana alert rule `Normal` → `Pending` (`t=40s..140s`) → **`firing` / `Alerting`** (`t=160s`, after 2 consecutive minutes).

![Controlled Alert Firing Evidence](screenshots/11-q2-alert-firing-evidence.png)

---

## 7. Deliverables Checklist

| Deliverable | File / Evidence |
|---|---|
| Dockerfiles (multi-stage, pinned tags) | `backend/Dockerfile`, `frontend/Dockerfile`, `docker-compose.yml` |
| Kubernetes manifests (`food-ordering`) | `k8s/00-namespace.yaml` – `k8s/07-ingress.yaml` |
| Prometheus config & K8s manifests | `prometheus/prometheus.yml`, `k8s/monitoring/00-namespace.yaml`, `01-prometheus.yaml` |
| Grafana K8s manifest & dashboard JSON | `k8s/monitoring/02-grafana.yaml`, `grafana/food-ordering-dashboard.json` |
| Grafana alert rule config | `grafana/alert-rule.yaml` |
| Setup & PR documentation | `README.md`, `SUBMISSION_REPORT.md` |
| Verification & UI screenshots | `screenshots/01-frontend-menu.png` – `screenshots/11-q2-alert-firing-evidence.png` |
