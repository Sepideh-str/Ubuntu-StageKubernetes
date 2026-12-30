# OpenTelemetry Logging Infrastructure
## Infrastructure Progress Update – 29 December 2026

### 1. Infrastructure Architecture

Three external Ubuntu servers are being configured to provide highly available OpenTelemetry telemetry ingestion.

| Server | Hostname | IP address |
|---|---|---|
| Collector 1 | OTelCollectorF1 | 172.25.97.186 |
| Collector 2 | OTelCollectorF2 | 172.25.97.187 |
| Collector 3 | OTelCollectorF3 | 172.25.97.188 |

Network configuration:

- Network interface: `ens34`
- Network subnet: `172.25.97.184/29`
- Default gateway: `172.25.97.185`
- Floating VIP: `172.25.97.189`

All three servers run Ubuntu 26.04.1 LTS with kernel `7.0.0-56-generic`.

All three servers are VMware virtual machines managed through VMware vCenter.

### 2. Installed Infrastructure Packages

The following packages have been installed on all three servers:

- HAProxy
- Pacemaker
- Corosync
- PCS
- resource-agents-base
- resource-agents-common
- resource-agents-extra

Installed versions verified on F1:

| Component | Version |
|---|---|
| HAProxy | 3.2.25 |
| Corosync | 3.1.9 |
| Pacemaker | 3.0.1 |
| PCS | 0.12.1 |

The `pcsd` service is active and enabled on all three servers.

### 3. Cluster Configuration

A three-node cluster named `otel-ha` has been created using PCS.

Cluster configuration:

- Cluster name: `otel-ha`
- Cluster UUID: `3b0244cfb4ec45c7a058acf2f1126704`
- Transport: KNET
- Encryption: AES-256
- Hash: SHA-256
- Quorum provider: `corosync_votequorum`

Node membership:

| Node | Node ID | Cluster IP |
|---|---:|---|
| OTelCollectorF1 | 1 | 172.25.97.186 |
| OTelCollectorF2 | 2 | 172.25.97.187 |
| OTelCollectorF3 | 3 | 172.25.97.188 |

All three nodes are online, and the cluster has quorum.

### 4. Firewall Configuration

UFW is enabled on all three servers.

The following inbound rules have been configured between the three cluster nodes:

| Port | Protocol | Purpose |
|---|---|---|
| 2224 | TCP | PCS daemon communication |
| 5405 | UDP | Corosync cluster communication |

Access is restricted to the three cluster node IP addresses.

### 5. Cluster Startup and Fencing

Automatic cluster startup has been enabled using:

`pcs cluster enable --all`

The following services are enabled on all three nodes:

- Corosync
- Pacemaker
- PCS daemon

STONITH has intentionally been disabled:

`pcs property set stonith-enabled=false`

This was a deliberate decision to avoid VMware fencing integration.

**Operational risk:** Without fencing, Pacemaker cannot forcibly isolate an unreachable node. A network partition can therefore cause duplicate VIP ownership. Quorum remains enabled, but it does not replace fencing.

### 6. Virtual IP Configuration

The VIP is managed through the Pacemaker resource agent:

`ocf:heartbeat:IPaddr2`

Resource configuration:

| Parameter | Value |
|---|---|
| Resource name | otel-vip |
| IP address | 172.25.97.189 |
| CIDR netmask | 29 |
| Network interface | ens34 |
| Monitoring interval | 10 seconds |

Before creating the resource, duplicate-address detection was performed:

`arping -D -I ens34 -c 5 172.25.97.189`

Result: Five probes were sent and zero responses were received.

The VIP was successfully assigned to F1 and verified using:

`ip addr show dev ens34`

### 7. HAProxy Configuration and Pacemaker Integration

HAProxy was installed on all three nodes.

Initially, its configuration contained only the default `global` and `defaults` sections. No OTLP frontend or backend had been configured.

HAProxy was initially enabled as a standalone systemd service. This was changed so that Pacemaker controls its lifecycle.

The following commands were executed on all three nodes:

`systemctl disable haproxy`

`systemctl stop haproxy`

The HAProxy Pacemaker resource was created:

`pcs resource create haproxy systemd:haproxy op monitor interval=10s timeout=100s`

### 8. Pacemaker Resource Group

The VIP and HAProxy were added to one resource group:

`pcs resource group add otel-ha-group otel-vip haproxy`

Current logical resource structure:

- Resource group: `otel-ha-group`
  - `otel-vip`
  - `haproxy`

The group ensures:

1. VIP starts before HAProxy.
2. HAProxy starts only after the VIP.
3. Both resources are colocated on the same node.
4. HAProxy stops before the VIP during resource shutdown or migration.
5. Both resources move together during controlled failover.

Only the VIP and HAProxy are managed by Pacemaker. The three OpenTelemetry Collector services will run independently.

### 9. Failover Testing

A controlled migration was performed:

`pcs resource move otel-ha-group OTelCollectorF2`

The test succeeded.

Verified results:

- `otel-vip` moved to F2.
- `haproxy` moved to F2.
- F1 no longer owned the VIP.
- All three cluster nodes remained online.
- Quorum remained available.

The temporary migration constraint was then removed:

`pcs resource clear otel-ha-group`

The resource group remained healthy on F2.

**Result:** Controlled resource migration between cluster nodes has been successfully verified. A full node-crash test has not yet been performed.

### 10. Automatic Startup of HAProxy

HAProxy's independent systemd startup has been disabled.

Pacemaker is now responsible for starting and stopping HAProxy.

After a cluster restart, Pacemaker will start the resource group, bring up the VIP, and then start HAProxy on the selected node.

### 11. Current Status

| Component | Status |
|---|---|
| Ubuntu servers | Installed and configured |
| Network configuration | Verified |
| Firewall rules | Configured |
| Corosync | Active |
| Pacemaker | Active |
| PCS | Active |
| Three-node cluster | Operational |
| Quorum | Available |
| VIP resource | Operational |
| HAProxy resource | Integrated with Pacemaker |
| Resource group | Configured |
| Controlled failover | Successful |
| OpenTelemetry Collector | Not installed yet |
| OTLP HAProxy frontend/backend | Not configured yet |
| Node Exporter | Not installed yet |

### 12. Next Implementation Phase

The next tasks are:

1. Create a Nexus APT proxy repository for the official OpenTelemetry Ubuntu package repository.
2. Configure all three servers to install packages through Nexus.
3. Install `otelcol-contrib` on all three servers.
4. Configure OTLP gRPC and HTTP receivers.
5. Configure Collector pipelines and Elasticsearch/Logstash export destination.
6. Configure HAProxy for OTLP traffic on ports 4317 and 4318.
7. Test telemetry ingestion through VIP `172.25.97.189`.
8. Install Node Exporter on all three servers.
9. Integrate the servers with Prometheus.
10. Perform further failover and recovery testing.

### 13. Intended Final Architecture

Kubernetes OpenTelemetry Agents will send telemetry to the stable VIP:

`172.25.97.189`

HAProxy will distribute incoming telemetry to the three independent Collector instances.

The three Collector instances will forward telemetry to the selected centralized logging backend.

Node Exporter will expose host metrics for Prometheus monitoring.

The VIP and HAProxy will remain managed by Pacemaker/Corosync/PCS, independently of the Collector processes.