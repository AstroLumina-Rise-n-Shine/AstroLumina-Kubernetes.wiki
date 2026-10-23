# OOMKill

`OOMKilled` is the kernel refusing to give a container more memory than its
cgroup allows. It is not a Kubernetes scheduling failure and not an application
error — the process is killed before it can log anything.

## What actually happens

1. The kubelet sets the container's cgroup memory limit from
   `resources.limits.memory` (cgroup v2: `memory.max`).
2. The process allocates. The kernel first reclaims page cache; anonymous
   memory cannot be reclaimed.
3. When the cgroup cannot stay under `memory.max`, the kernel's **cgroup OOM
   killer** picks a task inside that cgroup and sends `SIGKILL`. Typically the
   largest RSS, which is not necessarily PID 1.
4. The container runtime reports exit code **137** = 128 + 9 (`SIGKILL`), and
   the kubelet records `Reason: OOMKilled`.
5. `restartPolicy: Always` restarts the container. Repeated kills produce
   `CrashLoopBackOff`, with the backoff doubling up to five minutes.

Because the kill is a `SIGKILL`, the application gets **no** chance to flush,
drain or log. The only evidence is the container status, the events and the
metrics history.

### 137 is not proof of OOM

Exit 137 also appears when:

| Cause | How to tell |
|---|---|
| Cgroup OOM | `lastState.terminated.reason: OOMKilled`, exit 137 |
| Liveness probe failure | `reason: Error`, exit 137; `kubectl describe` shows `Liveness probe failed` events and the restart counter climbing in probe-sized intervals |
| `kubectl delete` / rollout | pod disappears; no `lastState` on the replacement |
| Node-level OOM | node events (`SystemOOM`), other pods on the node also dying; `kube_node_status_condition` |

Always read `reason`, not just the exit code.

## Requests, limits and QoS

| Field | Enforced by | Used for |
|---|---|---|
| `requests.memory` | scheduler (bin-packing), eviction ranking, HPA utilization denominator | "this much is reserved for me" |
| `limits.memory` | cgroup `memory.max`, hard kill | "this much is the ceiling" |

Requests are a **guarantee**, limits are a **ceiling**. Neither is a prediction.
A pod can be scheduled with a 128Mi limit on a node with 100Mi free, and it will
be killed the moment it tries to use it.

QoS classes, in eviction order under node memory pressure:

| QoS | Condition | Eviction order |
|---|---|---|
| `BestEffort` | no requests, no limits | first |
| `Burstable` | requests < limits (any container) | second (those above requests first) |
| `Guaranteed` | requests == limits for CPU **and** memory in **every** container | last |

**Every AstroLumina pod is `Burstable`**: requests are well below limits in all
containers. That is deliberate on 2 GB workers — it lets both colors fit — but
it means a pod is the first eviction candidate once a node is under pressure.

## The real numbers

From `values.yaml` (Helm) and the Deployment manifests (Kustomize), which are in
parity on container resources:

| Workload | Container | Memory request | Memory limit |
|---|---|---|---|
| frontend | `frontend` | 16Mi | **64Mi** |
| frontend | `init-frontend-html` (Kustomize only) | 16Mi | **32Mi** |
| frontend | `nginx-metrics` (staging/production) | 16Mi | **32Mi** |
| astrology-api | `astrology-api` | 64Mi | **128Mi** |
| booking-api | `booking-api` | 64Mi | **128Mi** |
| payment-api | `payment-api` | 64Mi | **128Mi** |

Derived pod budgets:

| Pod | Memory request | Memory limit |
|---|---|---|
| frontend, development | 16Mi | 64Mi |
| frontend, staging/production | 32Mi | 96Mi (64 + 32 sidecar) |
| any API pod | 64Mi | 128Mi |

Sizing rationale, from the chart comments: the workers have 2 GB, actual usage
is roughly 100Mi per API pod and about 5Mi for nginx, so limits sit just above
reality and both colors plus ArgoCD and system components still fit.

Scale check for one production color (3 replicas × 4 Deployments = 12 pods):

| | Requests | Limits |
|---|---|---|
| Memory | 672Mi | 1440Mi |
| CPU | 555m | 3450m |

At HPA maximum (5 replicas per Deployment per color, 20 pods) memory limits reach
2400Mi for a single color. The limits are an overcommit guardrail; only requests
are scheduled. This is why an OOMKill is almost always **one container exceeding
its own limit**, not the node running out.

The frontend is the tightest budget: 64Mi for nginx plus the entrypoint's
`sed -i` rewrite of `env.js` / `index.html` into a writable `emptyDir`. An
unusually large `env.js` or an extra nginx worker process can be enough to cross
64Mi.

## Diagnosis

### 1. Confirmation

```bash
NS=astrolumina-production
ssh "$K8S_CP_CONN" -- "kubectl get pods -n $NS -o wide"
# RESTARTS climbing, STATUS Running or CrashLoopBackOff

ssh "$K8S_CP_CONN" -- "kubectl describe pod -n $NS -l app.kubernetes.io/name=astrology-api" \
  | grep -E "Last State|Reason|Exit Code|Restart Count|Limits|Requests" -A1
```

Expected fingerprint:

```text
Last State:     Terminated
  Reason:       OOMKilled
  Exit Code:    137
Limits:
  memory:  128Mi
```

### 2. Events

```bash
ssh "$K8S_CP_CONN" -- "kubectl get events -n $NS --sort-by=.lastTimestamp" \
  | grep -Ei "oom|killing|back-off|unhealthy"
```

`Back-off restarting failed container` confirms repeated kills; `Liveness probe
failed` in the same window means probe and memory pressure may be related.

### 3. Machine-readable status (all containers at once)

```bash
ssh "$K8S_CP_CONN" -- "kubectl get pods -n $NS -o json" | python3 -c '
import json,sys
for p in json.load(sys.stdin)["items"]:
    for cs in p["status"].get("containerStatuses", []):
        last = cs.get("lastState", {}).get("terminated")
        if last and last.get("reason") == "OOMKilled":
            print(p["metadata"]["name"], cs["name"], last["exitCode"],
                  cs.get("restartCount"), last.get("finishedAt"))
'
```

### 4. Metrics (the only source of peak values)

`kubectl top` shows the current sample, not the peak that caused the kill.

```promql
# Last termination reason, per container
kube_pod_container_status_last_terminated_reason{
  namespace="astrolumina-production", reason="OOMKilled"
}

# Peak working set over the last hour vs the configured limit
max_over_time(
  container_memory_working_set_bytes{namespace="astrolumina-production", container!=""}[1h]
)
/
on(namespace, pod, container)
kube_pod_container_resource_limits{namespace="astrolumina-production", resource="memory"}

# OOM kill counter (cAdvisor), when exported by the stack
increase(container_oom_events_total{namespace="astrolumina-production"}[1h])

# Restart rate — a kill every few minutes looks like a staircase
increase(kube_pod_container_status_restarts_total{namespace="astrolumina-production"}[1h])
```

The dashboards in `AstroLumina-Monitoring` already chart
`container_memory_working_set_bytes` per app; compare it against the limit from
the table above rather than against the request.

### 5. Decide: spike or leak

| Pattern | Meaning | Action |
|---|---|---|
| Peak at a fixed point after start, then flat | startup/init or first-request warmup | add headroom; a `startupProbe` does not help memory — raise the limit |
| Steady climb over hours, resets on restart | leak | fix the leak; a bigger limit only buys time |
| Sawtooth tied to traffic | workload burst | raise limit and request proportionally, or reduce per-request memory |
| Killed immediately, never Ready | limit below the runtime's baseline | limit is simply too small for the image |

## Remediation ladder

1. **Confirm the reason** is `OOMKilled`, not a liveness kill (see table above).
2. **Raise the limit** only after looking at the peak. Doubling a limit without
   a request change moves the pod further from `Guaranteed` and changes nothing
   about scheduling.
3. **Raise the request with it**, keeping the request a realistic share of the
   limit; otherwise the HPA's utilization denominator stays misleadingly small
   and the pod stays eviction-prone.
4. **Reduce consumption** where the runtime allows it: Node.js heap ceilings
   (`--max-old-space-size` below the container limit), fewer nginx workers,
   smaller buffers. For this stack the API containers have no such flag today,
   so a Node process can legitimately try to grow past 128Mi.
5. **Re-measure** for at least a full traffic cycle. A fix that survives one hour
   on a lab cluster proves very little.

Do not "fix" an OOMKill by removing the memory limit. That converts a contained,
fast failure into node-level memory pressure, where the kubelet evicts arbitrary
Burstable pods — including the other color.

## Documented precedent

The platform has already hit this. `prometheus-adapter` (monitoring namespace)
was OOMKilled on its first live run under **250m / 192Mi**, with exit code 137
and liveness probe timeouts, while the HPAs depended on its custom metrics API.
It was raised to **100m / 128Mi requests, 500m / 512Mi limits**, and its
liveness probe was relaxed (timeout 10 s, failureThreshold 6) because `/healthz`
is served by the same process that answers metric queries. Two lessons transfer
directly:

- An OOMKill in a shared component cascades: the HPAs lost their metrics, so
  autoscaling stopped at the worst possible moment.
- Probe timeouts and OOMKills arriving together are usually one problem
  (memory pressure slowing the process), not two.

## Checklist

- [ ] `Reason: OOMKilled` and `Exit Code: 137` confirmed in `lastState`.
- [ ] Peak working set compared against the limit, not against the request.
- [ ] Spike vs leak classified.
- [ ] Limit and request changed together, in git, through review.
- [ ] Change observed for a full traffic cycle; restart counter flat.
- [ ] No limit removed, no `kubectl edit` left un-synced.
