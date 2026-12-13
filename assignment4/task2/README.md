# Task 2 - Helm: NGINX Ingress, Monitoring, Metrics Server and Grafana

## Objective
Install and configure the NGINX Ingress Controller as a DaemonSet, Prometheus, metrics-server and Grafana using Helm. Import a Kubernetes dashboard from the official Grafana repository and configure it to use Prometheus as its data source.

## Components
- Helm v4.3.0
- NGINX Ingress Controller deployed as a DaemonSet
- NGINX Ingress NodePorts: HTTP 30080 and HTTPS 30443
- Prometheus monitoring stack
- metrics-server
- Grafana
- Kubernetes dashboard JSON: `k8s-dashboard.json`

## Deployment and Configuration

### 1. Install Helm
Installed Helm v4.3.0 and verified the installation.

### 2. Install NGINX Ingress Controller as a DaemonSet
Installed the NGINX Ingress Helm chart with the controller configured as a DaemonSet and the service exposed through NodePorts 30080 (HTTP) and 30443 (HTTPS).

The Helm release used:
- Release name: `nginx-ingress`
- Namespace: `nginx-ingress`
- Chart: `nginx-stable/nginx-ingress`
- Controller kind: `daemonset`

### 3. Install metrics-server
Installed metrics-server using a Helm chart in the `kube-system` namespace.

### 4. Install Prometheus
Installed Prometheus using Helm in the `monitoring` namespace.

### 5. Install Grafana
Installed Grafana using Helm in the `monitoring` namespace.

### 6. Configure Prometheus as Grafana data source
Added Prometheus as a data source in Grafana and tested the connection. Grafana confirmed that the Prometheus API query was successful.

### 7. Import the Kubernetes dashboard
The Kubernetes dashboard JSON is included in this folder as `k8s-dashboard.json`. The dashboard was selected from the Grafana dashboard repository (dashboard ID 15757) for import into Grafana.

## Verification
```bash
helm list -A
kubectl get daemonset -n nginx-ingress
kubectl get pods -n nginx-ingress
kubectl get pods -n kube-system
kubectl top nodes
kubectl get pods -n monitoring
```

Also verify in the Grafana interface that:
- Prometheus is configured as a data source and its connection test succeeds.
- The Kubernetes dashboard is imported.
- Dashboard panels display Kubernetes metrics from Prometheus.

## Files
- `k8s-dashboard.json` - Kubernetes dashboard JSON used for the Grafana dashboard import.

## Result
Helm was used to deploy the NGINX Ingress Controller as a DaemonSet, Prometheus, metrics-server and Grafana. Prometheus was configured as Grafana's data source. The Kubernetes dashboard JSON was prepared for import into Grafana.
