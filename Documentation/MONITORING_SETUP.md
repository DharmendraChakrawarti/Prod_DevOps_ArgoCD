# 📊 Monitoring & Observability Implementation Guide — DC Music

> Production-grade observability stack guide for **Prometheus**, **Grafana**, **Alertmanager**, and Spring Boot Micrometer metrics on AWS EKS (`dcmusic-eks`).

---

## 📑 Table of Contents

1. [Observability Architecture](#1-observability-architecture)
2. [Stack Components & Prerequisites](#2-stack-components--prerequisites)
3. [Prometheus Helm Stack Configuration](#3-prometheus-helm-stack-configuration)
4. [Automated Installation (`monitoring/install.sh`)](#4-automated-installation)
5. [Spring Boot Backend Metric Scraping (ServiceMonitor)](#5-spring-boot-backend-metric-scraping)
6. [Custom Alerting Rules Explained](#6-custom-alerting-rules-explained)
7. [Grafana Dashboard Provisioning](#7-grafana-dashboard-provisioning)
8. [Accessing UIs & Verification](#8-accessing-uis--verification)
9. [Production Alert Routing (Slack / Email)](#9-production-alert-routing)
10. [Observability Runbook & Troubleshooting](#10-observability-runbook--troubleshooting)

---

## 1. Observability Architecture

The monitoring architecture collects, stores, visualizes, and alerts on metrics from Kubernetes nodes, system pods, and the DCMusic application:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                AWS EKS CLUSTER: dcmusic-eks                           │
│                                                                                        │
│  ┌── NAMESPACE: dcmusic ────────────────────────────────────────────────────────────┐  │
│  │   • Backend (Spring Boot 3 + Actuator on :8080/actuator/prometheus)              │  │
│  │   • ServiceMonitor: dcmusic-backend-monitor (Scrape interval: 15s)               │  │
│  │   • Frontend (React + Vite + Nginx Alpine)                                       │  │
│  │   • MySQL Service / External RDS endpoint connection                             │  │
│  └──────────────────────────────────────────────────────────────────────────────────┘  │
│                                        ▲                                               │
│                         Scrapes Metrics│                                               │
│                                        │                                               │
│  ┌── NAMESPACE: monitoring ────────────┴─────────────────────────────────────────────┐ │
│  │  • kube-prometheus-stack (Operator)                                               │ │
│  │  • Prometheus Server (TSDB metrics storage, 7-day retention)                      │ │
│  │  • Alertmanager (Alert evaluation, deduplication, and routing)                   │ │
│  │  • Node Exporter (Host CPU, RAM, Disk, Network)                                   │ │
│  │  • kube-state-metrics (Pod phases, deployments, restarts, HPAs)                   │ │
│  │  • Grafana (Pre-loaded DC Music Application Dashboard via ConfigMap sidecar)      │ │
│  └───────────────────────────────────────────────────────────────────────────────────┘ │
│               ▲                                                                        │
│               │ AWS Classic / Network LoadBalancer (Port 80)                           │
│       ┌───────┴───────┐                                                                │
│       │ Grafana UI    │ ──> http://<GRAFANA_ELB_HOST>:80                               │
│       └───────────────┘                                                                │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

| Component | Namespace | Source | Access Method | Credentials |
|---|---|---|---|---|
| **Grafana** | `monitoring` | `kube-prometheus-stack` | AWS LoadBalancer (Port 80) | `admin` / `admin` |
| **Prometheus** | `monitoring` | Native Operator TSDB | `kubectl port-forward` (Port 9090) | Internal / No Auth |
| **Alertmanager** | `monitoring` | Native Alertmanager | `kubectl port-forward` (Port 9093) | Internal / No Auth |

---

## 2. Stack Components & Prerequisites

### 2.1 Cluster Connectivity
Execute these commands from your **EC2 Bastion Host** or **local CLI**:
```bash
aws eks update-kubeconfig --name dcmusic-eks --region ap-south-1
kubectl get nodes -o wide
```

### 2.2 CLI Requirements
- `kubectl` >= v1.28
- `helm` >= v3.12
- `aws-cli` >= v2.15

---

## 3. Prometheus Helm Stack Configuration

The configuration in [monitoring/prometheus/values.yaml](file:///home/dc/Desktop/Prod_DevOps/monitoring/prometheus/values.yaml) is optimized for stability, AWS cost efficiency, and fast dashboard provisioning:

```yaml
grafana:
  adminUser: admin
  adminPassword: admin
  service:
    type: LoadBalancer
  resources:
    requests:
      cpu: 100m
      memory: 256Mi
    limits:
      cpu: 500m
      memory: 768Mi
  sidecar:
    dashboards:
      enabled: true
      label: grafana_dashboard
      labelValue: "1"
      searchNamespace: ALL
    datasources:
      enabled: true
      defaultDatasourceEnabled: true
      uid: prometheus

prometheus:
  prometheusSpec:
    retention: 7d
    serviceMonitorSelectorNilUsesHelmValues: false
    serviceMonitorSelector: {}
    serviceMonitorNamespaceSelector: {}
```

- **LoadBalancer Service:** Exposes Grafana publicly without requiring an Ingress Controller or Route53 domain.
- **Sidecar Auto-Discovery:** Grafana automatically imports any ConfigMap with the label `grafana_dashboard: "1"`.
- **Global ServiceMonitor Selector:** Allows Prometheus to discover ServiceMonitors in the `dcmusic` namespace.

---

## 4. Automated Installation

Run the dedicated setup script:
```bash
chmod +x monitoring/install.sh
./monitoring/install.sh
```

### What `install.sh` Performs:
1. Adds and updates the `prometheus-community` Helm repository.
2. Creates the `monitoring` namespace.
3. Installs `kube-prometheus-stack` with tuned values.
4. Applies custom Prometheus alerting rules (`monitoring/prometheus/alerting-rules.yaml`).
5. Imports the DC Music Application Dashboard ConfigMap (`monitoring/grafana/app-dashboard.json`).
6. Restarts the Grafana deployment so the dashboard loads immediately.

---

## 5. Spring Boot Backend Metric Scraping

### 5.1 Backend Actuator Properties
In `backend/src/main/resources/application-aws.properties`:
```properties
management.endpoints.web.exposure.include=health,info,prometheus,metrics
management.endpoint.health.show-details=always
management.endpoint.prometheus.enabled=true
management.metrics.export.prometheus.enabled=true
management.metrics.distribution.percentiles-histogram.http.server.requests=true
management.metrics.distribution.percentiles.http.server.requests=0.5,0.95,0.99
```

### 5.2 Kubernetes ServiceMonitor
Managed via [helm/dcmusic/templates/backend-servicemonitor.yaml](file:///home/dc/Desktop/Prod_DevOps/helm/dcmusic/templates/backend-servicemonitor.yaml):
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: dcmusic-backend-monitor
  namespace: dcmusic
  labels:
    release: prometheus
spec:
  selector:
    matchLabels:
      app.kubernetes.io/component: backend
  endpoints:
    - port: http
      path: /actuator/prometheus
      interval: 15s
      scrapeTimeout: 10s
```

---

## 6. Custom Alerting Rules Explained

Custom rules are defined in [monitoring/prometheus/alerting-rules.yaml](file:///home/dc/Desktop/Prod_DevOps/monitoring/prometheus/alerting-rules.yaml):

| Alert Name | Condition (PromQL) | Severity | Description |
|---|---|---|---|
| **DCMusicBackendDown** | `up{job=~".*dcmusic.*backend.*"} == 0` for 1m | `critical` | Backend pod is unreachable or failing health checks. |
| **DCMusicHighErrorRate** | `sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) / sum(...) > 0.05` | `critical` | Server error rate exceeds 5% over a 5-minute window. |
| **DCMusicHighLatency** | `histogram_quantile(0.95, sum(rate(..._bucket[5m])) by (le)) > 2` | `warning` | 95% of API requests take longer than 2 seconds. |
| **DCMusicHighCpuUsage** | Pod CPU usage > 85% of limit for 5m | `warning` | Backend container is approaching CPU saturation. |
| **DCMusicHighMemoryUsage** | Pod RAM usage > 85% of limit for 5m | `warning` | Backend container is approaching memory limit. |
| **DCMusicPodCrashLooping** | `rate(kube_pod_container_status_restarts_total[15m]) * 60 > 0.5` | `critical` | Container restarts repeatedly. |

---

## 7. Grafana Dashboard Provisioning

The **DC Music Application Dashboard** (`dcmusic-app-dashboard`) is defined in [monitoring/grafana/app-dashboard.json](file:///home/dc/Desktop/Prod_DevOps/monitoring/grafana/app-dashboard.json).

### Dashboard Panels:
1. **HTTP Request Rate:** `sum(rate(http_server_requests_seconds_count{namespace="dcmusic"}[1m])) by (method, uri)`
2. **Response Time (P50 / P95 / P99):** Tracks latencies with fallback to average response time.
3. **Error Rate (5xx):** Handled with zero-fallback (`or * 0`) so it renders cleanly as **0%** when healthy.
4. **JVM Memory Usage:** Live heap and non-heap memory tracking.
5. **JVM CPU Usage:** Process vs system CPU percentage.
6. **Active JVM Threads:** Live thread count and daemon threads.
7. **Database Connection Pool:** HikariCP active and idle connections to RDS MySQL.

---

## 8. Accessing UIs & Verification

### 8.1 Access Grafana
```bash
# Retrieve public LoadBalancer URL
kubectl get svc prometheus-grafana -n monitoring -o jsonpath='{.status.loadBalancer.ingress[0].hostname}' ; echo

# Credentials
# Username: admin
# Password: admin
```

### 8.2 Access Prometheus UI
```bash
kubectl port-forward svc/prometheus-kube-prometheus-prometheus 9090:9090 -n monitoring
```
Visit `http://localhost:9090/targets` to verify all scrape targets are `UP`.

### 8.3 Access Alertmanager UI
```bash
kubectl port-forward svc/prometheus-kube-prometheus-alertmanager 9093:9093 -n monitoring
```
Visit `http://localhost:9093` to review active alerts and silences.

---

## 9. Production Alert Routing

To route critical alerts to Slack, update the Alertmanager config in `monitoring/prometheus/values.yaml`:

```yaml
alertmanager:
  config:
    global:
      resolve_timeout: 5m
      slack_api_url: "https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK"
    route:
      group_by: ['alertname', 'namespace']
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 4h
      receiver: 'slack-notifications'
      routes:
        - match:
            severity: critical
          receiver: 'slack-notifications'
    receivers:
      - name: 'slack-notifications'
        slack_configs:
          - channel: '#devops-alerts'
            send_resolved: true
            title: '{{ .Status | toUpper }} — {{ .CommonLabels.alertname }}'
            text: >-
              *Description:* {{ .CommonAnnotations.description }}
              *Namespace:* {{ .CommonLabels.namespace }}
              *Severity:* {{ .CommonLabels.severity }}
```

Apply the updated configuration:
```bash
helm upgrade prometheus prometheus-community/kube-prometheus-stack -n monitoring -f monitoring/prometheus/values.yaml
```

---

## 10. Observability Runbook & Troubleshooting

### Q: Why is Grafana showing "No data" on Error Rate (5xx)?
**Fix:** Prometheus returns an empty vector when there are 0 server errors. The panel query must include zero fallback:
```promql
(sum(rate(http_server_requests_seconds_count{namespace="dcmusic",status=~"5.."}[1m])) or (sum(rate(http_server_requests_seconds_count{namespace="dcmusic"}[1m])) * 0)) / sum(rate(http_server_requests_seconds_count{namespace="dcmusic"}[1m]))
```

### Q: Why does Response Time (P50/P95/P99) show "No data"?
**Fix:** Verify that percentile histograms are enabled in `backend/src/main/resources/application-aws.properties`:
```properties
management.metrics.distribution.percentiles-histogram.http.server.requests=true
```

### Q: How to manually reload the dashboard without re-running Helm?
```bash
kubectl create configmap dcmusic-dashboard \
    --from-file=dcmusic-app.json=monitoring/grafana/app-dashboard.json \
    -n monitoring \
    --dry-run=client -o yaml | kubectl apply -f -

kubectl rollout restart deployment prometheus-grafana -n monitoring
```
