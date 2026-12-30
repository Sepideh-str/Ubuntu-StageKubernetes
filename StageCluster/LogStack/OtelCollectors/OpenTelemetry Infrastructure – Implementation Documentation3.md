# OpenTelemetry Infrastructure – Implementation Documentation
## Continuation – 30 December 2026

## 1. Scope of This Update

This document continues the existing OpenTelemetry infrastructure documentation.

It records the work completed after the previous documentation, including:

- Finalizing the three external OpenTelemetry Collector servers.
- Installing OpenTelemetry Collector Contrib 0.167.0.
- Configuring the Collector service on all three servers.
- Enabling OTLP gRPC and HTTP receivers.
- Exposing Collector internal metrics for Prometheus.
- Configuring the Collector health-check extension.
- Validating the Collector services and listening ports.
- Recording the current HAProxy integration status and remaining work.

The initial telemetry destination is the **debug exporter**. Elasticsearch integration will be implemented in a later phase.

---

## 2. Infrastructure Overview

### 2.1 OpenTelemetry Collector Servers

| Hostname | IP address | Operating system |
|---|---|---|
| OTelCollectorF1 | 172.25.97.186 | Ubuntu 26.04.1 LTS |
| OTelCollectorF2 | 172.25.97.187 | Ubuntu 26.04.1 LTS |
| OTelCollectorF3 | 172.25.97.188 | Ubuntu 26.04.1 LTS |

All three servers use:

- Network interface: `ens34`
- Network: `172.25.97.184/29`
- Gateway: `172.25.97.185`
- Kernel: `7.0.0-56-generic`
- Architecture: `amd64`

### 2.2 High Availability Address

| Setting | Value |
|---|---|
| Virtual IP | 172.25.97.189 |
| Network interface | ens34 |
| Netmask | /29 |
| VIP management | Pacemaker |
| HAProxy frontend | VIP 172.25.97.189 |

The VIP was checked for existing usage using `arping` before it was assigned.

### 2.3 High Availability Architecture

The three servers run:

- Corosync
- Pacemaker
- PCS
- HAProxy
- OpenTelemetry Collector Contrib

The OpenTelemetry Collector service runs independently on all three servers.

Pacemaker manages only:

1. The virtual IP.
2. The HAProxy service.

It does not move or cluster the OpenTelemetry Collector processes or their data.

---

## 3. OpenTelemetry Collector Package

### 3.1 Selected Distribution

The selected distribution is:

`otelcol-contrib`

Collector Contrib was selected because it provides an extended set of receivers, processors, exporters, and extensions compared with the core Collector distribution.

### 3.2 Version

| Component | Version |
|---|---|
| OpenTelemetry Collector Contrib | 0.167.0 |
| Package | otelcol-contrib_0.167.0_linux_amd64.deb |
| Architecture | amd64 |

Official release:

https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.167.0

### 3.3 Package Verification

The SHA256 checksum of the downloaded Debian package was verified:

`2e4ef4cf8de3249834de36409ea2b58b0acc77910630a1bbc6a60f89ef92f943`

The package was downloaded separately and transferred to the servers.

The package was installed using:

```bash
apt install /tmp/otelcol-contrib_0.167.0_linux_amd64.deb
```

The installed version can be checked with:

```bash
otelcol-contrib --version
```

Expected version:

```text
otelcol-contrib version 0.167.0
```

### 3.4 Package Repository Clarification

The official OpenTelemetry Ubuntu repository is:

https://packages.opentelemetry.io/ubuntu/

However, this repository is intended for OpenTelemetry Linux auto-instrumentation packages. It does not contain the `otelcol-contrib` Debian package used in this implementation.

Therefore, the Collector Contrib package was obtained from the official GitHub release assets and transferred manually.

A Nexus APT proxy for this repository is not required for the current Collector installation.

---

## 4. OpenTelemetry Collector Service

The Debian package installs a systemd service:

```text
otelcol-contrib.service
```

The service configuration is stored at:

```text
/etc/otelcol-contrib/config.yaml
```

The service runs using:

```text
User=otelcol-contrib
Group=otelcol-contrib
```

The systemd unit uses the following executable:

```text
/usr/bin/otelcol-contrib
```

The service is enabled to start automatically.

Useful service commands:

```bash
systemctl status otelcol-contrib --no-pager
```

```bash
systemctl restart otelcol-contrib
```

```bash
systemctl is-enabled otelcol-contrib
```

```bash
journalctl -u otelcol-contrib -n 100 --no-pager
```

---

## 5. Collector Configuration

### 5.1 Configuration Design

The same configuration structure is deployed on all three servers.

Only the server-specific IP address changes.

The configuration provides:

| Component | Configuration |
|---|---|
| OTLP gRPC receiver | TCP 4317 |
| OTLP HTTP receiver | TCP 4318 |
| Prometheus metrics endpoint | TCP 8888 |
| Health-check extension | TCP 13133, localhost only |
| Processor | Batch |
| Exporter | Debug |

The Collector accepts traces, metrics, and logs through the OTLP receiver.

For the initial implementation, all three pipelines export to the debug exporter.

### 5.2 F1 Configuration

Hostname: `OTelCollectorF1`

IP address: `172.25.97.186`

Configuration file:

`/etc/otelcol-contrib/config.yaml`

```yaml
extensions:
  health_check:
    endpoint: 127.0.0.1:13133

receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 172.25.97.186:4317
      http:
        endpoint: 172.25.97.186:4318

processors:
  batch:

exporters:
  debug:
    verbosity: basic

service:
  extensions: [health_check]

  telemetry:
    metrics:
      readers:
        - pull:
            exporter:
              prometheus:
                host: 172.25.97.186
                port: 8888
                without_scope_info: true
                without_type_suffix: true
                without_units: true

  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]

    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]

    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
```

### 5.3 F2 Configuration

Hostname: `OTelCollectorF2`

IP address: `172.25.97.187`

The configuration is identical to F1, with the server-specific IP address changed to `172.25.97.187`.

```yaml
extensions:
  health_check:
    endpoint: 127.0.0.1:13133

receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 172.25.97.187:4317
      http:
        endpoint: 172.25.97.187:4318

processors:
  batch:

exporters:
  debug:
    verbosity: basic

service:
  extensions: [health_check]

  telemetry:
    metrics:
      readers:
        - pull:
            exporter:
              prometheus:
                host: 172.25.97.187
                port: 8888
                without_scope_info: true
                without_type_suffix: true
                without_units: true

  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]

    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]

    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
```

### 5.4 F3 Configuration

Hostname: `OTelCollectorF3`

IP address: `172.25.97.188`

The configuration is identical to F1 and F2, with the server-specific IP address changed to `172.25.97.188`.

```yaml
extensions:
  health_check:
    endpoint: 127.0.0.1:13133

receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 172.25.97.188:4317
      http:
        endpoint: 172.25.97.188:4318

processors:
  batch:

exporters:
  debug:
    verbosity: basic

service:
  extensions: [health_check]

  telemetry:
    metrics:
      readers:
        - pull:
            exporter:
              prometheus:
                host: 172.25.97.188
                port: 8888
                without_scope_info: true
                without_type_suffix: true
                without_units: true

  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]

    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]

    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
```

---

## 6. Configuration Backup and Validation

Before replacing the original Collector configuration, a backup was created on each server:

```bash
cp -a /etc/otelcol-contrib/config.yaml \
/etc/otelcol-contrib/config.yaml.backup-20261230
```

Each configuration was validated before restarting the service:

```bash
otelcol-contrib validate --config=/etc/otelcol-contrib/config.yaml
```

The validation command completed successfully on F1, F2, and F3.

After validation, the service was restarted:

```bash
systemctl restart otelcol-contrib
```

The service status was checked:

```bash
systemctl status otelcol-contrib --no-pager
```

All three services were confirmed as:

```text
Active: active (running)
```

---

## 7. Collector Listening Ports

The following command was used to verify the listening ports:

```bash
ss -lntp | grep -E ':4317|:4318|:8888|:13133'
```

### 7.1 Expected Listening Addresses

| Host | OTLP gRPC | OTLP HTTP | Metrics | Health check |
|---|---|---|---|---|
| F1 | 172.25.97.186:4317 | 172.25.97.186:4318 | 172.25.97.186:8888 | 127.0.0.1:13133 |
| F2 | 172.25.97.187:4317 | 172.25.97.187:4318 | 172.25.97.187:8888 | 127.0.0.1:13133 |
| F3 | 172.25.97.188:4317 | 172.25.97.188:4318 | 172.25.97.188:8888 | 127.0.0.1:13133 |

All expected listeners were verified.

The health-check extension is deliberately bound to localhost. It is not currently exposed to external systems.

### 7.2 Port Purposes

**4317 – OTLP gRPC**

The primary endpoint planned for Kubernetes OpenTelemetry Agents.

**4318 – OTLP HTTP**

An alternative OTLP ingestion endpoint for agents or applications using HTTP transport.

**8888 – Prometheus metrics**

Exposes the Collector's internal telemetry metrics for Prometheus scraping.

**13133 – Health check**

Provides a local health-check endpoint for the Collector process.

---

## 8. Collector Processing and Exporting

The current Collector pipelines are:

| Pipeline | Receiver | Processor | Exporter |
|---|---|---|---|
| Traces | OTLP | Batch | Debug |
| Metrics | OTLP | Batch | Debug |
| Logs | OTLP | Batch | Debug |

The debug exporter is being used temporarily to verify that telemetry can be received and processed.

It is not the final storage destination.

The planned future destination is Elasticsearch.

When Elasticsearch integration is implemented, the exporter and any required authentication, TLS, buffering, and retry settings will be configured according to the final Elasticsearch architecture.

### 8.1 Batch Processor Deprecation Warning

During startup, Collector 0.167.0 reported warnings indicating that the traditional `batch` processor is deprecated.

The current configuration remains valid and the Collector starts successfully.

This warning should be addressed before final production hardening by evaluating the recommended exporter-level batching or `queue_batch` processor for this Collector version.

No change has been made yet because the current objective is to complete and verify the three-node Collector deployment.

---

## 9. Current High Availability Integration

### 9.1 Pacemaker Resource Group

The existing Pacemaker resource group is:

`otel-ha-group`

It contains:

1. `otel-vip`
2. `haproxy`

The resource order ensures that the VIP is started before HAProxy.

The resources are colocated, so they run on the same cluster node.

### 9.2 Current Resource State

The last verified cluster status showed:

```text
Cluster name: otel-ha

Node List:
  Online: [ OTelCollectorF1 OTelCollectorF2 OTelCollectorF3 ]

Resource Group: otel-ha-group:
  otel-vip (ocf:heartbeat:IPaddr2): Started OTelCollectorF2
  haproxy (systemd:haproxy): Started OTelCollectorF2
```

The cluster has three online nodes and quorum.

### 9.3 HAProxy Management

HAProxy is installed on all three servers.

Its systemd service was disabled and stopped manually on all three nodes before Pacemaker integration:

```bash
systemctl disable haproxy
systemctl stop haproxy
```

The Pacemaker resource was created:

```bash
pcs resource create haproxy systemd:haproxy \
  op monitor interval=10s timeout=100s
```

The VIP and HAProxy were added to the same resource group:

```bash
pcs resource group add otel-ha-group otel-vip haproxy
```

HAProxy is therefore controlled by Pacemaker rather than independently starting on every node.

### 9.4 Migration Test

A controlled migration test was performed:

```bash
pcs resource move otel-ha-group OTelCollectorF2
```

The VIP and HAProxy successfully moved to F2.

The VIP was no longer present on F1 after migration.

The temporary placement constraint was cleared:

```bash
pcs resource clear otel-ha-group
```

The resource group remained on F2 afterward.

This verified controlled resource migration. It did not constitute a hard-failure or network-partition test.

---

## 10. Current Traffic Architecture

The intended telemetry ingestion path is:

```text
Kubernetes OpenTelemetry Agents
              |
              | OTLP gRPC :4317
              | Optional OTLP HTTP :4318
              |
              v
       172.25.97.189
          Virtual IP
              |
              v
           HAProxy
       Pacemaker managed
              |
       +------+------+
       |      |      |
       v      v      v
      F1     F2     F3
    .186   .187   .188
       |      |      |
       v      v      v
   OpenTelemetry Collectors
       4317 / 4318
       8888 Metrics
       13133 Local Health
```

The HAProxy frontend and backend configuration for OTLP traffic has not yet been deployed.

The diagram represents the intended architecture, not a completed end-to-end traffic test.

---

## 11. Firewall Considerations

The existing cluster communication rules allow the three cluster nodes to communicate using:

| Port | Protocol | Purpose |
|---|---|---|
| 2224 | TCP | PCS daemon |
| 5405 | UDP | Corosync/KNET cluster communication |

The rules are restricted to the three cluster node IP addresses.

The following application ports still require appropriate firewall rules for their intended clients:

| Port | Source | Purpose |
|---|---|---|
| 4317 | Kubernetes Agent source addresses | OTLP gRPC |
| 4318 | Kubernetes Agent source addresses, if used | OTLP HTTP |
| 8888 | Prometheus source address | Collector metrics |
| 9100 | Prometheus source address | Node Exporter metrics |

Do not expose these ports to unrestricted networks.

The health-check endpoint currently listens only on `127.0.0.1:13133`.

The required UFW rules for the application and monitoring traffic must be finalized after confirming the actual Kubernetes and Prometheus source addresses.

---

## 12. Current Implementation Status

| Component | Status |
|---|---|
| Three Ubuntu servers | Completed |
| Corosync installation and configuration | Completed |
| Pacemaker installation and configuration | Completed |
| PCS authentication and cluster setup | Completed |
| Three cluster nodes online | Verified |
| Quorum | Verified |
| Automatic cluster startup | Enabled |
| VIP 172.25.97.189 | Created and verified |
| HAProxy installation on all nodes | Completed |
| HAProxy Pacemaker resource | Completed |
| VIP and HAProxy resource group | Completed |
| Controlled resource migration | Tested successfully |
| Collector Contrib 0.167.0 installation | Completed |
| Collector configuration on F1 | Completed and verified |
| Collector configuration on F2 | Completed and verified |
| Collector configuration on F3 | Completed and verified |
| OTLP gRPC receiver | Listening on all nodes |
| OTLP HTTP receiver | Listening on all nodes |
| Prometheus Collector metrics endpoint | Listening on all nodes |
| Local health-check extension | Listening on all nodes |
| Debug exporter | Configured |
| HAProxy OTLP frontend/backend | Pending |
| OTLP application firewall rules | Pending |
| End-to-end Kubernetes Agent ingestion test | Pending |
| Node Exporter installation | Pending |
| Prometheus scrape configuration | Pending |
| Elasticsearch exporter integration | Future phase |

---

## 13. Important High Availability Consideration

STONITH/fencing is currently disabled:

```text
stonith-enabled=false
```

This was an intentional operational decision.

With fencing disabled, Pacemaker cannot forcibly isolate an unreachable node.

A network partition or certain node failures can therefore create a split-brain risk, including the possibility of duplicate VIP ownership.

This limitation must remain documented and considered during operational testing.

The current controlled migration test does not prove safe recovery from every failure scenario.

---

## 14. Next Implementation Steps

The next phase should proceed in the following order:

1. Configure HAProxy frontend listeners on VIP `172.25.97.189` for OTLP gRPC and HTTP.
2. Configure HAProxy backends pointing to the three individual Collector IP addresses.
3. Validate HAProxy configuration and confirm it works with Pacemaker resource management.
4. Configure restricted firewall rules for Kubernetes Agents and Prometheus.
5. Test OTLP connectivity through the VIP.
6. Install Node Exporter on all three Collector servers.
7. Configure Prometheus to scrape Node Exporter on port 9100.
8. Configure Prometheus to scrape Collector metrics on port 8888.
9. Deploy/configure Kubernetes OpenTelemetry Agents to send telemetry to the VIP.
10. Verify logs, metrics, and traces reach the Collector pipelines.
11. In a later phase, replace the debug exporter with the Elasticsearch exporter and configure the final storage architecture.

---

## 15. Final State at the End of This Update

As of 30 December 2026:

- Three external Ubuntu Collector servers are operational.
- Collector Contrib 0.167.0 is installed on the three nodes.
- Each Collector has its own server-specific configuration.
- All three services are active and enabled.
- OTLP gRPC and HTTP receivers are listening.
- Prometheus Collector metrics are exposed on port 8888.
- Health checks are enabled locally.
- The debug exporter is configured for initial testing.
- Pacemaker manages the VIP and HAProxy as a resource group.
- Controlled migration of the VIP and HAProxy has been verified.

**The next task is to configure HAProxy for OTLP traffic through the virtual IP `172.25.97.189`.**