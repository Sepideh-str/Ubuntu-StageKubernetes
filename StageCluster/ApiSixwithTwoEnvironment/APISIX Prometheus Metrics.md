# APISIX Prometheus Metrics Integration

## 1. Overview

APISIX provides a Prometheus metrics endpoint that allows Prometheus to collect monitoring information from the API Gateway.

The integration uses the following architecture:

- **APISIX:** Generates and exposes metrics.
- **Prometheus:** Collects and stores metrics from APISIX.
- **Grafana:** Can be used to visualize the collected metrics through dashboards.

The APISIX metrics endpoint is:

```text
http://<APISIX-POD-IP>:9091/apisix/prometheus/metrics
```

The metrics endpoint is separate from the regular APISIX Gateway traffic port.

| Component | Port | Purpose |
|---|---:|---|
| APISIX Gateway | 9080 or configured Gateway port | Handles API requests |
| APISIX Admin API | 9180 | APISIX administration |
| APISIX Prometheus Metrics | 9091 | Exposes Prometheus metrics |

## 2. Enable Prometheus Metrics in APISIX

APISIX Prometheus metrics are configured through the Helm chart values.

Add the following configuration under the `apisix` section of the APISIX Helm values file:

```yaml
apisix:
  prometheus:
    enabled: true
    path: /apisix/prometheus/metrics
    metricPrefix: apisix_
    containerPort: 9091
```

### Configuration description

| Parameter | Description |
|---|---|
| `enabled` | Enables the APISIX Prometheus metrics endpoint. |
| `path` | Defines the HTTP path used to retrieve metrics. |
| `metricPrefix` | Defines the prefix for exported metric names. |
| `containerPort` | Defines the port on which APISIX exposes metrics. |

## 3. Apply the Helm Configuration

After updating the Helm values file, upgrade the existing APISIX release.

Example for the Develop environment:

```bash
helm upgrade apisix-develop apisix/apisix \
  -n apisix-develop \
  --version 2.18.0 \
  -f apisix-develop-current.yaml
```

Check the APISIX pods after the upgrade:

```bash
kubectl get pods -n apisix-develop -o wide
```

Ensure that the APISIX Gateway pods are in the `Running` state.

## 4. Verify the Metrics Endpoint

APISIX exposes metrics on port `9091`.

First, identify the APISIX Gateway pods and their IP addresses:

```bash
kubectl get pods -n apisix-develop -o wide
```

Example output:

```text
NAME                              READY   STATUS    IP
apisix-develop-85568b66bd-82c65   1/1     Running   10.0.3.98
apisix-develop-85568b66bd-g2hcr   1/1     Running   10.0.4.163
```

Use `curl` to access the metrics endpoint:

```bash
curl -i http://10.0.3.98:9091/apisix/prometheus/metrics
```

Test the second Gateway pod as well:

```bash
curl -i http://10.0.4.163:9091/apisix/prometheus/metrics
```

If the configuration is working correctly, APISIX returns Prometheus-formatted metrics.

Example:

```text
# HELP apisix_http_status HTTP status codes
# TYPE apisix_http_status counter

# HELP apisix_http_requests_total The total number of HTTP requests
```

The actual metrics and values depend on APISIX traffic and configuration.

## 5. Integrate APISIX with the Existing Prometheus Server

The APISIX metrics endpoint does not automatically register itself in Prometheus.

The existing Prometheus server must be configured to scrape the APISIX metrics endpoint.

### 5.1. Make the Metrics Port Reachable

The metrics listener uses container port `9091`.

Before configuring Prometheus, verify whether the APISIX Kubernetes Service exposes this port:

```bash
kubectl get svc -n apisix-develop
```

If the Service does not expose port `9091`, create a dedicated internal `ClusterIP` Service for metrics.

Use the actual labels of the APISIX Gateway pods when defining the Service selector:

```bash
kubectl get pods -n apisix-develop \
  --show-labels
```

Example Service structure:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: apisix-develop-metrics
  namespace: apisix-develop
  labels:
    app: apisix-metrics
spec:
  type: ClusterIP
  selector:
    # Replace with the actual APISIX Gateway pod labels.
    app.kubernetes.io/instance: apisix-develop
    app.kubernetes.io/name: apisix
  ports:
    - name: metrics
      protocol: TCP
      port: 9091
      targetPort: 9091
```

Apply the Service:

```bash
kubectl apply -f apisix-develop-metrics-service.yaml
```

Verify it:

```bash
kubectl get svc apisix-develop-metrics -n apisix-develop
```

**Important:** Verify that the selector matches only the APISIX Gateway pods, not the etcd or ingress-controller pods.

### 5.2. Add the APISIX Scrape Job

Add the following job to the existing Prometheus `scrape_configs` configuration:

```yaml
- job_name: 'apisix-develop'
  scrape_interval: 30s
  metrics_path: /apisix/prometheus/metrics
  static_configs:
    - targets:
        - 'apisix-develop-metrics.apisix-develop.svc.cluster.local:9091'
      labels:
        environment: develop
```

This configuration tells Prometheus to:

- Scrape APISIX every 30 seconds.
- Retrieve metrics from `/apisix/prometheus/metrics`.
- Connect to the internal Kubernetes Service.
- Assign the `environment="develop"` label to the collected metrics.

After updating the Prometheus configuration, reload or restart Prometheus using the deployment's configured reload mechanism.

## 6. Verify Metrics Collection in Prometheus

Open the Prometheus web interface and execute the following query:

```promql
up{job="apisix-develop"}
```

Expected result:

```text
apisix-develop  1
```

A value of `1` indicates that Prometheus successfully scraped the target.

A value of `0` indicates that Prometheus could not successfully scrape the endpoint.

You can also query APISIX metrics directly:

```promql
{__name__=~"apisix_.*"}
```

## 7. Useful Troubleshooting Commands

### Check APISIX pods

```bash
kubectl get pods -n apisix-develop -o wide
```

### Check APISIX Services

```bash
kubectl get svc -n apisix-develop
```

### Check the metrics endpoint

```bash
curl -i http://<APISIX-POD-IP>:9091/apisix/prometheus/metrics
```

### Check the metrics Service endpoints

```bash
kubectl get endpoints apisix-develop-metrics \
  -n apisix-develop
```

The endpoints should contain the IP addresses of the APISIX Gateway pods.

### Check Prometheus targets

Open:

```text
http://<PROMETHEUS-SERVER>/targets
```

Find the `apisix-develop` job and check its health.

## 8. Security Considerations

- Keep the APISIX metrics endpoint accessible only within the Kubernetes cluster.
- Use an internal `ClusterIP` Service for metrics collection.
- Do not expose port `9091` through public Gateway API routes or external load balancers.
- Ensure that only authorized monitoring components can access the metrics endpoint, using appropriate Kubernetes network policies where required.

## 9. Integration Summary

The integration consists of three main steps:

1. Enable the Prometheus metrics endpoint in the APISIX Helm configuration.
2. Expose port `9091` through an internal Kubernetes Service.
3. Configure the existing Prometheus server to scrape the APISIX metrics endpoint.

This approach allows APISIX metrics to be collected by the existing Prometheus infrastructure without deploying an additional Prometheus instance.