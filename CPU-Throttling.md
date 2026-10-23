# CPU Throttling

CPU is compressible: a container that exceeds its CPU limit is not killed, it is
**slowed down**. The symptom is latency and timeouts while `kubectl top` reports
modest usage — which is exactly why throttling is easy to miss.

## Requests, limits and the CFS

| Field | Meaning | Enforced by |
|---|---|---|
| `requests.cpu` | share of CPU the scheduler reserves; also the HPA utilization denominator | scheduler / CFS shares |
| `limits.cpu` | hard ceiling per accounting period | cgroup CPU quota |

The Linux **Completely Fair Scheduler** enforces the limit as a quota per
period. Default period is 100 ms.

| Limit | Quota per 100 ms period | Interpretation |
|---|---|---|
| `10m` | 1 ms | init container and metrics sidecar |
| `25m` | 2.5 ms | frontend request |
| `50m` | 5 ms | API request |
| `200m` | 20 ms | frontend limit |
| `300m` | 30 ms | API limit |

When a container burns its quota before the period ends, it is **throttled**:
descheduled until the next period. It does not matter that the average over a
minute is low. A 100 ms burst that would finish instantly on a full core takes
roughly 500 ms at a `200m` limit, because it is spread across five periods.

This is why "CPU usage is only 30m, so the limit cannot be the problem" is wrong:
usage is an average, throttling is a per-period event.

## The real numbers

| Workload | Container | CPU request | CPU limit |
|---|---|---|---|
| frontend | `frontend` | 25m | **200m** |
| frontend | `init-frontend-html` (Kustomize only) | 10m | **50m** |
| frontend | `nginx-metrics` (staging/production) | 10m | **50m** |
| astrology-api | `astrology-api` | 50m | **300m** |
| booking-api | `booking-api` | 50m | **300m** |
| payment-api | `payment-api` | 50m | **300m** |

HPA targets **70 % of the request**, per Deployment, per color:

| Deployment | Target usage | Meaning |
|---|---|---|
| frontend | 17.5m | scales up as soon as the pod sustains ~18m |
| APIs | 35m | scales up as soon as the pod sustains ~35m |

With requests this small, the utilization percentage is noisy: a brief burst
trips the threshold, and the HPA reacts long before the limit (200m/300m) is
anywhere near saturated. Conversely, at `maxReplicas` a container can still be
throttled if its own limit is the bottleneck — scaling out cannot fix a
per-container quota.

Node context: both workers are 2 GB lab VMs, and the monitoring fit check
measured roughly 775–975m CPU free per worker. One production color requests
555m and limits 3450m, so CPU is heavily overcommitted on purpose. Limits, not
requests, are what protect the node from a runaway container.

## Diagnosis

### 1. Current usage per container

```bash
NS=astrolumina-production
ssh "$K8S_CP_CONN" -- "kubectl top pods -n $NS --containers --sort-cpu"
```

`kubectl top` shows a recent average (metrics-server resolution, tens of
seconds). It **cannot** show throttling. Use it only to see whether usage is
close to the request or the limit.

### 2. Throttling ratio (the decisive metric)

```promql
# Fraction of CFS periods in which the container was throttled
sum by (namespace, pod, container) (
  rate(container_cpu_cfs_throttled_periods_total{namespace="astrolumina-production", container!=""}[5m])
)
/
sum by (namespace, pod, container) (
  rate(container_cpu_cfs_periods_total{namespace="astrolumina-production", container!=""}[5m])
)
```

| Ratio | Reading |
|---|---|
| < 0.05 | normal background noise |
| 0.05 – 0.25 | worth watching if latency matters |
| > 0.25 | the limit is shaping behaviour; investigate |
| > 0.5 sustained | the container is effectively starved for a large part of every period |

Also useful:

```promql
# Absolute throttled time — grows in steps, easy to spot on a graph
rate(container_cpu_cfs_throttled_seconds_total{namespace="astrolumina-production"}[5m])

# Usage vs limit, per container
sum by (pod, container) (rate(container_cpu_usage_seconds_total{namespace="astrolumina-production", container!=""}[5m]))
/
sum by (pod, container) (kube_pod_container_resource_limits{namespace="astrolumina-production", resource="cpu"})
```

### 3. Correlate with the symptom

- Compare the throttling window with p99 latency, 5xx rate and probe timeouts.
  A liveness probe that times out at `timeoutSeconds: 10` under throttling
  produces restarts that look like a crash loop with no application error.
- Check the HPA: `kubectl get hpa -n $NS`. If it sits at `maxReplicas` while
  throttling is high, the limit is the constraint, not the replica count.
- Check the node: `kubectl describe node <worker>` — if allocatable CPU is
  exhausted by requests, the problem is scheduling density, not the quota.

### 4. Rule out the neighbours

Throttling is per cgroup. A pod can be throttled while the node is idle, and a
busy node does not by itself throttle a container that stays under its quota
(the CFS gives it its share; contention shows up as longer run-queue latency
instead). Distinguish:

| Observation | Likely cause |
|---|---|
| High throttled ratio, low node usage | limit too low for bursty work |
| Low throttled ratio, high node usage, high latency | CPU contention / too many requests packed on the node |
| High throttled ratio only during startup | image entrypoint work (nginx `sed`, Node boot) |
| High throttled ratio at constant traffic | limit below sustained need |

## Remediation

1. **Quantify first.** A throttling ratio without a latency symptom is not a
   problem worth a production change.
2. **Raise the limit** for burst tolerance (for example frontend 200m → 500m,
   APIs 300m → 500m) while keeping the request honest. Node.js is
   single-threaded, so a limit above one core only helps with GC and startup
   bursts.
3. **Raise the request only if the workload genuinely needs the CPU.** It changes
   scheduling, the HPA denominator and eviction ranking at the same time.
4. **Do not remove the limit** on this cluster. Without limits, a single busy
   pod can consume a worker and starve the other color, ArgoCD and the Doppler
   operator.
5. **Re-check the HPA target** after changing requests: utilization is a
   percentage of the request, so a request change silently changes the scaling
   curve.
6. **Verify** with the throttling ratio and a latency panel over a full traffic
   cycle, not with `kubectl top` alone.

## Common traps

- **"Usage is below the limit, so we are fine."** Usage is an average; quota is
  per 100 ms.
- **"The HPA will scale it away."** A per-container limit is not fixed by adding
  replicas.
- **"More replicas means more CPU."** Only if the node has allocatable CPU and
  the request fits; otherwise new pods stay `Pending`.
- **`kubectl top` as evidence.** It reports neither throttling nor peaks.
- **Probe timeouts treated as application bugs.** Under throttling, a healthy
  process can miss `timeoutSeconds`; check the CFS metrics before changing code.

## Checklist

- [ ] Throttling ratio computed per container, not per pod.
- [ ] Symptom (latency, 5xx, probe failure) correlated with the same window.
- [ ] HPA state checked: below, at, or above target; at `maxReplicas`?
- [ ] Node allocatable vs requests checked before blaming the quota.
- [ ] Change made in git (request and limit together), reviewed, synced.
- [ ] Post-change ratio and latency verified over a full traffic cycle.
