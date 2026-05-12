# Grafana Observability K8s Setup

This repository contains Kubernetes manifests and Helm values for an observability stack built around:

- Grafana
- Loki
- Promtail
- Prometheus / Prometheus Operator
- Spring Boot metrics monitoring (via `ServiceMonitor`)
- Example fake log and metrics generator

## What is included

### `grafana-loki/loki-values.yaml`
Configures Loki in single-binary mode with filesystem storage.
- `auth_enabled: false`
- `storage.type: filesystem`
- writes chunks to `/var/loki/chunks`
- test schema enabled for quick local/dev usage

### `prometheus/prometheus-values.yaml`
Configures Grafana to add Loki as a data source.
- Data source URL: `http://loki-gateway.monitoring.svc.cluster.local`
- Configures `X-Scope-OrgID: fake`

NOTE: This file appears to be Helm values for a Grafana/Prometheus deployment and may need to be merged with your chart values if you deploy with Helm.

### `promtail/config.yaml`
Deploys Promtail as a `DaemonSet` under the `monitoring` namespace, including:
- scrape configuration for pods in the `ingress-basic` namespace
- JSON parsing pipeline stages
- host-path mounts for `/var/log`, `/var/lib/docker/containers`, and `/var/log/pods`
- `tenant_id: fake` to match Loki header requirements

### `service/app-service.yaml`
A Kubernetes `Service` for a Spring Boot app in namespace `ingress-basic`.
- Exposes port `8080`
- labeled `app: spring-metrics-monitor`
- used by the `ServiceMonitor`

### `service/app-servicemonitor.yaml`
A Prometheus `ServiceMonitor` that scrapes the Spring Boot actuator endpoint:
- `namespace: ingress-basic`
- `selector.matchLabels.app: spring-metrics-monitor`
- scrape path: `/actuator/prometheus`
- interval: `30s`
- requires Prometheus Operator / kube-prometheus-stack and a matching `release: prometheus` selector

## Service vs ServiceMonitor

A `Service` is a Kubernetes resource that exposes your application pods on a stable network endpoint. It defines ports and selectors so other services or users can reach your app.

A `ServiceMonitor` is a Prometheus Operator custom resource. It tells Prometheus:
- which `Service` to discover
- which port name to scrape
- which HTTP path to use
- how often to scrape
- which namespaces to search in

So the `Service` exposes the application, and the `ServiceMonitor` tells Prometheus how to scrape metrics from that service.

### Check the objects

Use these commands to inspect the resources:

```bash
kubectl get svc -n ingress-basic
kubectl get servicemonitor -n ingress-basic
kubectl get servicemonitor -A
```

`kubectl get svc` will show only Kubernetes Services, not ServiceMonitors.

### `ServiceMonitor` requirements in this repo

- Your service must have the label `app: spring-metrics-monitor`
- The service must expose a port named `metrics-port`
- The app must expose metrics on `/actuator/prometheus`
- Prometheus must be configured to watch `ServiceMonitor` resources labeled `release: prometheus`

### `generator/fake-metrics-logs.yaml`
Example workload for generating logs and Prometheus metrics.
Includes:
- PVC for logs storage
- `log-generator` deployment producing JSON logs
- Promtail deployment to ship generated logs to Loki
- `metrics-exporter` deployment exposing Prometheus metrics on port `8082`
- `ServiceMonitor` for `metrics-exporter`

## Recommended environment

This repository is intended for use with a Kubernetes cluster that has the following in place:

- `monitoring` namespace available
- Prometheus Operator or kube-prometheus-stack installed
- Grafana installed and able to add Loki as a data source
- Loki Gateway service available at `loki-gateway.monitoring.svc.cluster.local`
- `release: prometheus` label selector active on Prometheus `ServiceMonitor` resources

## Deployment steps

1. Create the namespaces if they do not exist:

```bash
kubectl create namespace monitoring
kubectl create namespace ingress-basic
```

2. Install Loki using the values file or your chart values.

Example with Helm (adjust chart name and repo as needed):

```bash
helm upgrade --install loki grafana/loki -n monitoring -f grafana-loki/loki-values.yaml
```

3. Install Prometheus / Prometheus Operator and Grafana.
Make sure the Prometheus operator is configured to select `ServiceMonitor` objects using the label `release: prometheus`.

4. Apply Promtail manifest:

```bash
kubectl apply -f promtail/config.yaml
```

5. Deploy the Spring Boot service and ServiceMonitor:

```bash
kubectl apply -f service/app-service.yaml
kubectl apply -f service/app-servicemonitor.yaml
```

6. (Optional) Deploy the fake logs/metrics generator for testing:

```bash
kubectl apply -f generator/fake-metrics-logs.yaml
```

## What to verify after deployment

- Prometheus discovers `ServiceMonitor` in `ingress-basic`
- Prometheus scrapes `/actuator/prometheus` on the Spring app
- Loki is receiving logs from Promtail
- Grafana has Loki configured and can query logs

### Useful checks

```bash
kubectl get pods -n monitoring
kubectl get svc -n monitoring
kubectl get servicemonitor -A
kubectl logs -n monitoring -l app=promtail-ingress-basic
kubectl get pods -n ingress-basic
```

## Customization notes

- If your Loki gateway service or namespace name differs, update all `http://loki-gateway.monitoring.svc.cluster.local` references.
- If you use a different Prometheus release label, update `release: prometheus` in the `ServiceMonitor` resources.
- The sample app service and ServiceMonitor assume metrics are exposed on port `8080` at `/actuator/prometheus`.

## Important caveats

- The manifests use `auth_enabled: false` for Loki and a fake `X-Scope-OrgID` header. This is fine for dev/test, but not secure for production.
- Promtail's `DaemonSet` uses hostPath mounts and assumes Kubernetes nodes expose logs under `/var/log`, `/var/lib/docker/containers`, and `/var/log/pods`.

## Recommended next steps

- Confirm the exact Helm chart names and versions you are using for Grafana, Loki, and Prometheus.
- Add a dedicated `values.yaml` or chart overlay for your production environment.
- Replace filesystem storage with object storage or a durable PVC for Loki and Prometheus if moving to production.
