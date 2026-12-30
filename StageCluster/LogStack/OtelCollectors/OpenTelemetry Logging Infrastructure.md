# OpenTelemetry Logging Infrastructure
## Architecture and Implementation Documentation

**Date:** December 28, 2026  
**Project:** New Kuber and MyDocumentation  
**Status:** Infrastructure preparation and HA cluster configuration completed; cluster not yet started.

---

# 1. Purpose

The objective is to build an external, highly available OpenTelemetry Collector infrastructure for Kubernetes logging and telemetry.

The Kubernetes environment will send telemetry to external OpenTelemetry Collectors. Three Ubuntu servers will host the Collectors and provide a highly available endpoint through HAProxy and a floating Virtual IP (VIP).

The design also includes Node Exporter on all three servers so Prometheus can monitor their operating-system metrics.

The broader logging architecture will eventually integrate with the Elasticsearch infrastructure.

## Main objectives

- Run OpenTelemetry Collector on three external Ubuntu servers.
- Provide a highly available OTLP endpoint for Kubernetes.
- Use HAProxy to distribute incoming telemetry traffic.
- Use Pacemaker and Corosync to manage HAProxy and the floating VIP.
- Use Node Exporter to monitor the external servers.
- Integrate the Collectors with the Elasticsearch logging infrastructure.

---

# 2. Overall Architecture

## 2.1 Architecture overview

The architecture consists of three external OpenTelemetry Collector servers.

Each server runs:

- Ubuntu Server 26.04.1 LTS
- OpenTelemetry Collector (planned)
- HAProxy
- Pacemaker
- Corosync
- PCS
- Node Exporter (planned)

Pacemaker and Corosync provide cluster coordination. HAProxy and the VIP are managed as cluster resources.

The OpenTelemetry Collector processes remain independent on all three servers. They are not managed as Pacemaker resources.

## 2.2 Logical architecture

```text
                    Kubernetes Cluster
                            |
                            |
                  Kubernetes OTel Agents
                            |
                            |
                  OTLP gRPC / TCP 4317
                            |
                            |
                 VIP: 172.25.97.189
                            |
                            |
                +-----------------------+
                |   Pacemaker Cluster   |
                |       otel-ha         |
                |                       |
                |   Corosync / PCS      |
                +-----------------------+
                            |
                            |
                  HAProxy on VIP Owner
                            |
             +--------------+--------------+
             |              |              |
             |              |              |
       +-----------+  +-----------+  +-----------+
       |    F1     |  |    F2     |  |    F3     |
       |           |  |           |  |           |
       | OTel      |  | OTel      |  | OTel      |
       | Collector |  | Collector |  | Collector |
       |           |  |           |  |           |
       | HAProxy   |  | HAProxy   |  | HAProxy   |
       |           |  |           |  |           |
       | Node      |  | Node      |  | Node      |
       | Exporter  |  | Exporter  |  | Exporter  |
       +-----------+  +-----------+  +-----------+
             |              |              |
             +--------------+--------------+
                            |
                            |
                  Elasticsearch / Logstash
                     (integration planned)
```

**Important:** The diagram represents the intended architecture. The Collector, Node Exporter, HAProxy resource configuration, and Elasticsearch integration have not all been completed yet.

## 2.3 High-availability behavior

The three servers form one Pacemaker cluster named `otel-ha`.

The intended behavior is:

1. All three servers run their own OpenTelemetry Collector.
2. Pacemaker selects one server to own the VIP.
3. HAProxy starts on the VIP-owning server.
4. Kubernetes Agents connect to the VIP rather than individual Collector IP addresses.
5. HAProxy distributes incoming connections to the three Collector servers.
6. If the active HAProxy server fails, Pacemaker moves the VIP and HAProxy to another available server.

The Collector services remain independent. A failure of one Collector must be handled through HAProxy health checks and backend availability.

**Important distinction:** The VIP provides a highly available entry point. It does not automatically replicate Collector state or guarantee delivery of telemetry during every failure scenario.

---

# 3. Server Inventory

All three servers are VMware virtual machines.

| Property | F1 | F2 | F3 |
|---|---|---|---|
| Hostname | OTelCollectorF1 | OTelCollectorF2 | OTelCollectorF3 |
| IP address | 172.25.97.186 | 172.25.97.187 | 172.25.97.188 |
| Operating system | Ubuntu 26.04.1 | Ubuntu 26.04.1 | Ubuntu 26.04.1 |
| Network interface | ens34 | ens34 | ens34 |
| Kernel | 7.0.0-56-generic | 7.0.0-56-generic | 7.0.0-56-generic |

## Network configuration

| Property | Value |
|---|---|
| Network | 172.25.97.184/29 |
| Gateway | 172.25.97.185 |
| F1 | 172.25.97.186 |
| F2 | 172.25.97.187 |
| F3 | 172.25.97.188 |
| Planned VIP | 172.25.97.189 |
| Network interface | ens34 |

The VIP `172.25.97.189` was selected for the HAProxy endpoint.

Before enabling it, the address must be confirmed as unused and reserved with the network team. VMware networking must also allow the VIP to move between the three VMs.

---

# 4. Software Installation

The following packages were installed on all three servers:

| Package | Purpose |
|---|---|
| haproxy | Load balancing and proxying |
| pacemaker | Cluster resource management |
| corosync | Cluster communication and membership |
| pcs | Cluster administration |
| resource-agents-base | Base cluster resource agents |
| resource-agents-common | Common resource agent components |
| resource-agents-extra | Additional resource agents |

The installed versions verified on F1 were:

| Component | Version |
|---|---|
| HAProxy | 3.2.25-0ubuntu0.26.04.2 |
| Corosync | 3.1.9 |
| Pacemaker | 3.0.1 |
| PCS | 0.12.1 |

The Ubuntu package repository did not provide the old combined `resource-agents` package name, so the available split packages were installed instead.

## PCS daemon

The `pcsd` service was enabled and started on all three servers.

It listens on TCP port `2224` and provides the management interface used by PCS.

The `hacluster` account was configured, and the three nodes were successfully authenticated.

---

# 5. Hostname and Name Resolution

The same hostname mappings were configured in `/etc/hosts` on all three servers:

```text
172.25.97.186 OTelCollectorF1
172.25.97.187 OTelCollectorF2
172.25.97.188 OTelCollectorF3
```

The localhost entry was retained:

```text
127.0.0.1 localhost
```

The incorrect/default `127.0.1.1` hostname mappings were removed.

Name resolution was tested successfully:

```bash
getent hosts OTelCollectorF1
getent hosts OTelCollectorF2
getent hosts OTelCollectorF3
```

The expected results are:

```text
172.25.97.186 OTelCollectorF1
172.25.97.187 OTelCollectorF2
172.25.97.188 OTelCollectorF3
```

This ensures that all three servers can resolve each other's hostnames consistently.

---

# 6. Firewall and Network Ports

UFW is enabled on the servers.

The cluster requires the following communication:

| Port | Protocol | Purpose |
|---|---|---|
| 22 | TCP | SSH administration |
| 2224 | TCP | PCS daemon communication |
| 5405 | UDP | Corosync KNET communication |
| 4317 | TCP | OTLP gRPC |
| 4318 | TCP | OTLP HTTP, if enabled |
| 9100 | TCP | Node Exporter |
| 8888 | TCP | Collector metrics, if configured |
| 13133 | TCP | Collector health check, if configured |

The cluster communication ports should be restricted to the three OTel server IP addresses wherever possible.

The following Corosync firewall rules were used:

```bash
ufw allow from 172.25.97.186 to any port 5405 proto udp
ufw allow from 172.25.97.187 to any port 5405 proto udp
ufw allow from 172.25.97.188 to any port 5405 proto udp
```

PCS authentication initially failed because TCP 2224 was blocked by UFW.

A rule was added on the affected server:

```bash
ufw allow from 172.25.97.186 to any port 2224 proto tcp
```

After correcting the connectivity, PCS authentication succeeded.

**Remaining task:** Verify that the required TCP 2224 and UDP 5405 rules exist on all three servers. The firewall configuration has not yet been fully verified across all nodes.

---

# 7. PCS Authentication

The following command was executed on F1:

```bash
pcs host auth \
  OTelCollectorF1 \
  OTelCollectorF2 \
  OTelCollectorF3 \
  -u hacluster
```

Successful output:

```text
OTelCollectorF3: Authorized
OTelCollectorF2: Authorized
OTelCollectorF1: Authorized
```

This confirms that PCS can authenticate to all three servers using the `hacluster` account.

---

# 8. Removal of the Default Cluster Configuration

Initially, the servers contained an automatically generated default Corosync configuration.

It was named `debian` and contained an incorrect local-only node configuration:

```text
cluster_name: debian
```

The node configuration used:

```text
ring0_addr: 127.0.0.1
```

This was not a valid configuration for our three-server cluster.

The old configuration was removed by executing:

```bash
pcs cluster destroy
```

The command was executed on all three servers.

After removal, the Corosync and Pacemaker services were inactive, and the old cluster configuration was removed.

This gave us a clean starting point for the new cluster.

---

# 9. Creation of the New Corosync Cluster

The new cluster was created from F1.

Command:

```bash
pcs cluster setup otel-ha \
  OTelCollectorF1 addr=172.25.97.186 \
  OTelCollectorF2 addr=172.25.97.187 \
  OTelCollectorF3 addr=172.25.97.188
```

PCS successfully distributed the following configuration and authentication files to all three servers:

- Corosync configuration
- Corosync authentication key
- Pacemaker authentication key

The cluster name is:

```text
otel-ha
```

## 9.1 Verified cluster configuration

The following command was used:

```bash
pcs cluster config
```

The configuration showed:

```text
Cluster Name: otel-ha

Transport: knet

Nodes:
  OTelCollectorF1
    Link 0 address: 172.25.97.186
    nodeid: 1

  OTelCollectorF2
    Link 0 address: 172.25.97.187
    nodeid: 2

  OTelCollectorF3
    Link 0 address: 172.25.97.188
    nodeid: 3
```

## 9.2 Corosync security

The generated configuration uses:

```text
transport: knet
crypto_cipher: aes256
crypto_hash: sha256
```

This means the cluster communication uses KNET with AES-256 encryption and SHA-256 authentication.

## 9.3 Quorum

The configuration uses:

```text
quorum {
    provider: corosync_votequorum
}
```

The three-node cluster will use Corosync vote-based quorum.

We intend to retain normal quorum behavior rather than disabling it.

---

# 10. HAProxy and VIP Design

HAProxy will be installed on all three servers, but it should run only on the server that currently owns the VIP.

The planned VIP is:

```text
172.25.97.189
```

HAProxy will listen on the VIP and forward traffic to the three Collector servers.

The intended backend addresses are:

```text
172.25.97.186
172.25.97.187
172.25.97.188
```

The backend must use the individual server addresses, not the VIP.

## Planned service flow

```text
Kubernetes OTel Agents
         |
         |
172.25.97.189:4317
         |
         |
      HAProxy
         |
    +----+----+
    |    |    |
    F1   F2   F3
```

Pacemaker will manage two resources:

1. The floating IP address.
2. The HAProxy service.

They will be configured so that:

- The VIP starts before HAProxy.
- HAProxy stops before the VIP is removed.
- Both resources run on the same cluster node.
- If the active node fails, the resources can move to another eligible node.

**Not completed yet:** HAProxy configuration, VIP resource creation, resource grouping, backend health checks, and failover testing.

---

# 11. VMware Fencing (STONITH)

We investigated fencing because Pacemaker needs a reliable way to handle situations where a node becomes unreachable but may still be running.

Without fencing, two nodes could potentially believe they own the same service or VIP.

This is known as split-brain.

The following command was executed:

```bash
stonith_admin --list-installed | grep -i vmware
```

The output was:

```text
external/vmware
```

The package search also showed available VMware fencing packages:

```text
fence-agents-vmware
fence-agents-vmware-rest
fence-agents-vmware-soap
```

We have not selected or configured the final fencing agent yet.

## Pending decision

We need to establish whether the three VMs are managed through:

- VMware vCenter
- Standalone ESXi hosts

This determines the appropriate fencing agent and its authentication requirements.

The intended production design is to keep fencing enabled and configure a VMware fencing mechanism before starting the cluster.

We have not disabled STONITH or changed the quorum policy.

---

# 12. Current Implementation Status

The following table distinguishes completed tasks from pending tasks.

| Component / Task | Status |
|---|---|
| Ubuntu installation on F1, F2, F3 | Completed |
| Static IP configuration | Completed |
| Hostname configuration | Completed |
| `/etc/hosts` configuration | Completed |
| HAProxy package installation | Completed |
| Corosync installation | Completed |
| Pacemaker installation | Completed |
| PCS installation | Completed |
| Resource agent package installation | Completed |
| PCS daemon enabled and running | Completed |
| `hacluster` authentication | Completed |
| PCS host authentication | Completed |
| Removal of default cluster | Completed |
| Creation of `otel-ha` configuration | Completed |
| Corosync KNET configuration | Completed |
| AES-256 / SHA-256 configuration | Completed |
| Cluster start | Not started |
| Full firewall verification | Pending |
| VMware fencing selection | Pending |
| VMware fencing configuration | Pending |
| VIP configuration | Pending |
| HAProxy configuration | Pending |
| Pacemaker resource configuration | Pending |
| HAProxy failover testing | Pending |
| OpenTelemetry Collector installation | Pending |
| OpenTelemetry Collector configuration | Pending |
| Node Exporter installation | Pending |
| Prometheus integration | Pending |
| Elasticsearch / Logstash integration | Pending |

---

# 13. Important Design Decisions

The following decisions have been made:

1. Three external Ubuntu servers will host OpenTelemetry Collectors.
2. HAProxy runs on the same three servers; there is no separate HAProxy VM.
3. Pacemaker and Corosync manage HAProxy and the floating VIP.
4. The cluster name is `otel-ha`.
5. The selected VIP is `172.25.97.189`.
6. The network interface is `ens34`.
7. The cluster uses KNET transport.
8. Corosync uses AES-256 and SHA-256.
9. OpenTelemetry Collector services run independently on each server.
10. The Collector services and their data are not moved between nodes by Pacemaker.
11. Kubernetes Agents will use the VIP as their OTLP endpoint.
12. Node Exporter will run on all three servers.
13. VMware fencing will be evaluated before starting the cluster.

---

# 14. Next Implementation Steps

We will continue in the following order.

## Phase 1 — Complete cluster preparation

1. Confirm whether the VMs are managed through vCenter or standalone ESXi.
2. Select the appropriate VMware fencing agent.
3. Configure and validate fencing for all three nodes.
4. Verify UFW rules on all three servers.
5. Confirm that the VIP is unused and reserved.

## Phase 2 — Start and validate the cluster

1. Start the `otel-ha` cluster.
2. Enable the cluster services on all three servers.
3. Check Corosync membership.
4. Check Pacemaker quorum.
5. Confirm that all three nodes are online.
6. Confirm that fencing is working.

## Phase 3 — Configure HAProxy and VIP

1. Configure HAProxy on all three servers.
2. Configure OTLP gRPC frontend on port 4317.
3. Configure OTLP HTTP frontend on port 4318 if required.
4. Configure the three Collector backend servers.
5. Configure backend health checks.
6. Create the Pacemaker VIP resource.
7. Create the HAProxy resource.
8. Group and order the resources correctly.
9. Test VIP movement and HAProxy failover.

## Phase 4 — Install OpenTelemetry Collector

1. Install the Collector on F1, F2, and F3.
2. Configure OTLP receivers.
3. Configure the required processors.
4. Configure exporters for the selected logging destination.
5. Configure Collector health checks and internal metrics.
6. Test telemetry ingestion on each Collector.

## Phase 5 — Monitoring

1. Install Node Exporter on all three servers.
2. Configure Prometheus scraping.
3. Verify CPU, memory, disk, network, and system metrics.
4. Add Collector metrics to Prometheus if required.
5. Add the infrastructure dashboards to Grafana.

## Phase 6 — Logging backend integration

1. Finalize the Elasticsearch and/or Logstash topology.
2. Configure the Collector exporters.
3. Validate log ingestion.
4. Verify retries, batching, queues, and failure handling.
5. Test the complete Kubernetes-to-logging-backend flow.

---

# 15. Final Architecture Summary

The intended solution is a three-node external OpenTelemetry infrastructure.

The three Ubuntu servers run independent OpenTelemetry Collectors. HAProxy provides the shared OTLP endpoint, while Pacemaker and Corosync manage the VIP and HAProxy failover.

The Kubernetes environment sends telemetry to one stable address:

```text
172.25.97.189:4317
```

This avoids configuring Kubernetes Agents with individual Collector server addresses.

The infrastructure is currently at the cluster configuration stage. The `otel-ha` configuration has been created and distributed successfully, but the cluster has not yet been started. VMware fencing, firewall verification, VIP configuration, and application-level services remain to be implemented.

**This document describes the current verified state and the agreed target architecture.**