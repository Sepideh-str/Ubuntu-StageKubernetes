# APISIX Ingress Controller – Troubleshooting Runbook

## 1. Architecture Overview

We have two independent APISIX environments:

| Environment | Namespace | Helm Release | Controller Replicas |
|---|---|---|---:|
| Develop | `apisix-develop` | `apisix-develop` | 2 |
| Stage | `apisix-stage` | `apisix-stage` | 2 |

Both environments use APISIX Gateway API integration.

Cilium manages the external-facing Gateway (`shared-gateway`), while APISIX Ingress Controllers manage application Gateway API resources and publish routes into their respective APISIX instances.

## 2. Expected Controller Configuration

### Develop

```yaml
controller_name: apisix.apache.org/apisix-develop-ingress-controller
leader_election_id: apisix-develop-ingress-controller-leader
```

### Stage

```yaml
controller_name: apisix.apache.org/apisix-stage-ingress-controller
leader_election_id: apisix-stage-ingress-controller-leader
```

**Important:** These controller names must match the corresponding GatewayClass `spec.controllerName`.

## 3. Step 1 – Check Controller Pods

```bash
kubectl get pods -n apisix-develop | grep ingress-controller
kubectl get pods -n apisix-stage | grep ingress-controller
```

Expected: 2 replicas per environment, each showing `2/2 Running`.

Check Deployments:

```bash
kubectl get deployments -n apisix-develop
kubectl get deployments -n apisix-stage
```

## 4. Step 2 – Check GatewayClasses

```bash
kubectl get gatewayclass
```

Inspect Develop:

```bash
kubectl get gatewayclass apisix-develop -o yaml
```

Inspect Stage:

```bash
kubectl get gatewayclass apisix-stage -o yaml
```

Expected:

- Develop controllerName: `apisix.apache.org/apisix-develop-ingress-controller`
- Stage controllerName: `apisix.apache.org/apisix-stage-ingress-controller`
- Both should have `Accepted=True`.

## 5. Step 3 – Check IngressClasses

```bash
kubectl get ingressclass -o wide
```

Expected:

| Name | Controller |
|---|---|
| `apisix` | `apisix.apache.org/apisix-develop-ingress-controller` |
| `apisix-stage` | `apisix.apache.org/apisix-stage-ingress-controller` |

Check whether Develop is marked as the default:

```bash
kubectl get ingressclass apisix \
  -o jsonpath='{.metadata.annotations.ingressclass\.kubernetes\.io/is-default-class}{"\n"}'
```

An empty result means it is not marked as default.

Check Stage similarly:

```bash
kubectl get ingressclass apisix-stage \
  -o jsonpath='{.metadata.annotations.ingressclass\.kubernetes\.io/is-default-class}{"\n"}'
```

Note: IngressClass and GatewayClass are different resources. Application routing uses Gateway API HTTPRoutes.

## 6. Step 4 – Check Controller ConfigMaps

Develop:

```bash
kubectl get configmap apisix-develop-ingress-config \
  -n apisix-develop -o yaml
```

Stage:

```bash
kubectl get configmap apisix-stage-ingress-config \
  -n apisix-stage -o yaml
```

Verify that `controller_name` and `leader_election_id` match Section 2.

## 7. Step 5 – Check HTTPRoutes and Gateways

```bash
kubectl get gateway -A
kubectl get httproute -A
kubectl get gatewayclass
```

Check the application HTTPRoute status:

```bash
kubectl describe httproute crouseserviceloan -n crouseserviceloan-develop
```

For Stage:

```bash
kubectl describe httproute crouseserviceloan -n crouseserviceloan-stage
```

Check for:

- `Accepted=True`
- `ResolvedRefs=True`
- Correct ParentRef and GatewayClass association.

## 8. Step 6 – Check Controller Logs

Develop:

```bash
kubectl logs -n apisix-develop \
  deployment/apisix-develop-ingress-controller \
  --all-containers=true --since=15m
```

Stage:

```bash
kubectl logs -n apisix-stage \
  deployment/apisix-stage-ingress-controller \
  --all-containers=true --since=15m
```

Look for:

- GatewayClass reconciliation errors
- HTTPRoute reconciliation errors
- Forbidden / RBAC errors
- ADC synchronization errors
- Leader election problems
- Repeated sync messages with zero services or routes

## 9. Step 7 – Check APISIX Admin API Routes

Use the existing Admin API credentials and the same curl commands established for each environment.

Expected: The Admin API should return the configured routes.

If it returns:

```json
{"total":0,"list":[]}
```

but HTTPRoutes exist in Kubernetes, investigate the controller reconciliation and ADC synchronization.

Never paste Admin API passwords or keys into troubleshooting reports.

## 10. Step 8 – Check Helm Release Status and History

```bash
helm list -n apisix-develop
helm list -n apisix-stage
```

Check Develop history:

```bash
helm history apisix-develop -n apisix-develop
```

Check Stage history:

```bash
helm history apisix-stage -n apisix-stage
```

Inspect historical values:

```bash
helm get values apisix-develop \
  -n apisix-develop --revision 3 -a
```

Use the relevant revision number when investigating previous changes.

## 11. Important Lessons from the December 21, 2026 Incident

**Problem:** Both APISIX Ingress Controllers were configured with the generic controller name:

```yaml
controller_name: apisix.apache.org/apisix-ingress-controller
```

However, their GatewayClasses expected environment-specific controller names.

This configuration mismatch was corrected in both environments.

**Resolution:**

1. Checked that no Kubernetes Ingress resources existed.
2. Deleted the old IngressClass in each environment because its `spec.controller` field is immutable.
3. Upgraded each Helm release using explicit controller names and leader-election IDs.
4. Verified that both controller Deployments were healthy.
5. Verified that APISIX routes were being published.

The incident's exact original trigger was not established.

## 12. Future Helm Upgrade Commands

Use the following explicit settings when upgrading.

Develop:

```bash
helm upgrade apisix-develop apisix/apisix \
  --version 2.18.0 \
  -n apisix-develop \
  --reuse-values \
  --set ingress-controller.config.controllerName=apisix.apache.org/apisix-develop-ingress-controller \
  --set ingress-controller.config.leaderElection.id=apisix-develop-ingress-controller-leader
```

Stage:

```bash
helm upgrade apisix-stage apisix/apisix \
  --version 2.18.0 \
  -n apisix-stage \
  --reuse-values \
  --set ingress-controller.config.controllerName=apisix.apache.org/apisix-stage-ingress-controller \
  --set ingress-controller.config.leaderElection.id=apisix-stage-ingress-controller-leader
```

**Warning:** Do not automatically delete an IngressClass during troubleshooting. First check whether Ingress resources depend on it and confirm the exact immutable-field conflict.

---

## 13. Information to Send to ChatGPT During an Incident

When APISIX routing stops working, share this document and the following outputs:

1. `kubectl get pods -A | grep ingress-controller`
2. `kubectl get gatewayclass -o yaml`
3. `kubectl get ingressclass -o wide`
4. Both APISIX controller ConfigMaps.
5. Both controller logs (`--since=15m`).
6. `kubectl get gateway -A`
7. `kubectl get httproute -A`
8. Both Helm release histories.
9. APISIX Admin API route-list results (without credentials).

With these outputs, we can compare the current configuration with the known working configuration and troubleshoot systematically.