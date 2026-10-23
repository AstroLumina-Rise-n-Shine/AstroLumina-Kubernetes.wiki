# Probes

Probes are the kubelet's only opinion about whether a container is alive and
whether it should receive traffic. They are HTTP GETs here — no exec, no TCP
socket — which keeps them cheap and independent of the image's shell.

## Semantics

| Probe | Question | On failure | On success |
|---|---|---|---|
| `startupProbe` | "has the process finished booting?" | restart the container after `failureThreshold` | stop probing; liveness and readiness take over |
| `livenessProbe` | "is the process still functioning?" | restart the container after `failureThreshold` | nothing (it stays running) |
| `readinessProbe` | "should this pod receive traffic?" | remove the pod from Service endpoints | add the pod back to endpoints |

Only readiness affects traffic. Only liveness (and startup) restarts. Readiness
failures are reversible and cost no restart; a readiness probe used as a liveness
probe is a common way to turn a dependency hiccup into a restart storm.

## The kubelet decision loop

```mermaid
flowchart TD
    A[Pod scheduled] --> B[initContainers run to completion]
    B --> C{startupProbe defined?}
    C -->|yes| D["startupProbe every periodSeconds<br/>max wait = periodSeconds x failureThreshold"]
    D -->|"failureThreshold reached"| K["SIGTERM, wait terminationGracePeriodSeconds,<br/>then SIGKILL"]
    D -->|"succeeds once"| E[startup gate released]
    C -->|no| E
    E --> F["readinessProbe loop<br/>period 15s, timeout 5s"]
    E --> G["livenessProbe loop<br/>period 30s, timeout 10s"]
    F -->|"failureThreshold (2) reached"| NR["NotReady<br/>removed from Service endpoints<br/>container keeps running"]
    F -->|"succeeds"| R["Ready<br/>serves traffic"]
    NR --> F
    R --> F
    G -->|"failureThreshold (3) reached"| K
    K --> B
```

## Current configuration

All workloads use HTTP GET probes: `/` for the frontend, `/health` for the three
APIs. `periodSeconds`, `timeoutSeconds` and `failureThreshold` are identical in
every environment; only the initial delays differ.

| Environment | Workload | Liveness (delay / period / timeout / threshold) | Readiness (delay / period / timeout / threshold) | Startup |
|---|---|---|---|---|
| development | frontend | 15 / 30 / 10 / 3 | 10 / 15 / 5 / 2 | none |
| development | APIs | 15 / 30 / 10 / 3 | 10 / 15 / 5 / 2 | none |
| staging | frontend | 10 / 30 / 10 / 3 | 5 / 15 / 5 / 2 | none |
| staging | APIs | 15 / 30 / 10 / 3 | 10 / 15 / 5 / 2 | none |
| production | frontend | 10 / 30 / 10 / 3 | 5 / 15 / 5 / 2 | none |
| production | APIs | 40 / 30 / 10 / 3 | 30 / 15 / 5 / 2 | none |

`successThreshold` is the default `1` everywhere. No manifest in either
repository defines a `startupProbe`.

Effective time to first liveness kill, from container start:

| Workload | First probe | Kill after third failure |
|---|---|---|
| development / staging API | 15 s | ~75 s |
| production API | 40 s | ~100 s |
| frontend | 10 s | ~70 s |

That is the entire boot budget. It is a **blind** budget: the kubelet does not
care whether the process is making progress.

## What failure looks like

| Event | Visible as | Consequence |
|---|---|---|
| Liveness failure ×3 | `kubectl describe pod`: `Liveness probe failed`; `RESTARTS` climbing | Container killed (137 if it ignores SIGTERM), rescheduled, possible `CrashLoopBackOff` |
| Readiness failure ×2 | `READY 0/1`, `kubectl get endpoints` empty | Pod removed from the live Service; with all replicas unready the route returns 503 |
| Startup failure (when added) | `Startup probe failed` | Killed before liveness ever runs — the correct behaviour for a truly stuck boot |

Two details that cause most false alarms:

- **`READY 0/1` is not a crash.** The container may be running fine while its
  readiness probe fails; check `kubectl describe` and the probe endpoint directly.
- **A liveness kill is indistinguishable from an OOMKill if you only read exit
  137.** Always check `lastState.terminated.reason`: `OOMKilled` vs `Error`.
  See [OOMKill](OOMKill).

## Why a startup probe is recommended

The APIs validate their complete environment at startup (zod) and `exit 1` if a
key is missing; Node boot plus the first request can exceed the blind window
under three realistic conditions:

1. **CPU throttling during boot.** The API limit is 300m (30 ms of CPU per
   100 ms period). A cold start that compiles routes, loads modules and
   initialises clients can be stretched well past 15 s.
2. **Doppler roll races.** A synced secret change triggers a restart; if the
   operator is mid-sync, the container can be slow to reach a serving state.
3. **Node contention.** Blue and green are pinned to different workers; one
   worker running ArgoCD and monitoring will boot pods more slowly.

`initialDelaySeconds` cannot distinguish "slow" from "stuck". A startup probe
can: liveness is **disabled until the startup probe succeeds**, so a slow boot
never gets killed, while a genuinely stuck boot still fails within a bounded,
explicit budget.

### Recommended additions

API containers (boot budget 120 s):

```yaml
startupProbe:
  httpGet:
    path: /health
    port: http
  periodSeconds: 5
  timeoutSeconds: 3
  failureThreshold: 24      # 24 x 5s = 120s maximum boot
```

Frontend (boot budget 60 s; the entrypoint rewrites `env.js`/`index.html` before
nginx starts):

```yaml
startupProbe:
  httpGet:
    path: /
    port: http
  periodSeconds: 5
  timeoutSeconds: 3
  failureThreshold: 12      # 12 x 5s = 60s maximum boot
```

With a startup probe in place, the existing liveness timings become the
steady-state detector they were meant to be, and the `initialDelaySeconds` values
can stay as they are (they no longer carry the boot risk). The change must be
made in **both** repositories to preserve render parity.

## Timing fields

| Field | Applies to | Meaning | Trap |
|---|---|---|---|
| `initialDelaySeconds` | all | wait after container start before the first probe | a large value hides fast failures and delays recovery |
| `periodSeconds` | all | interval between probes | too small multiplies load; probes count against the request-rate metric |
| `timeoutSeconds` | all | per-attempt timeout; a timeout counts as a failure | must be below `periodSeconds` to avoid overlapping attempts |
| `successThreshold` | readiness only (must be 1 for liveness/startup) | consecutive successes to become Ready | raising it delays traffic restoration |
| `failureThreshold` | all | consecutive failures before action | for startup: `periodSeconds × failureThreshold` **is** the boot budget |
| `terminationGracePeriodSeconds` | pod spec, not a probe field | time between SIGTERM and SIGKILL | the default 30 s is why a liveness kill sometimes looks like a clean restart |

## Design rules

- **Liveness must not depend on downstreams.** If `/health` fails because the
  astrology provider is slow, every replica restarts simultaneously — the outage
  gets worse, not better. Liveness should answer "is this process wedged?".
- **Readiness should depend on what the route needs.** A pod that cannot serve
  should not be in the endpoint list; that is also what makes a blue-green flip
  safe.
- **Probe a dedicated endpoint where possible.** A separate `/ready` for
  dependency checks lets liveness stay strict. The images currently expose only
  `/health`; adding `/ready` is an application change, not a manifest change.
- **Keep probes cheap.** They hit the same process that serves traffic and, for
  the frontend, they are counted in `frontend_requests_per_minute` (~6/min floor
  per pod at the current timings).
- **Change both renderings.** A probe added only to Kustomize is a parity break;
  see [Helm-vs-Kustomize](Helm-vs-Kustomize).

## Checklist before adding a startup probe

- [ ] Measured worst-case cold start on the slowest worker (not on a laptop).
- [ ] Budget = `periodSeconds × failureThreshold`, with margin over that number.
- [ ] Liveness endpoint does not check downstreams.
- [ ] Change applied to Kustomize manifests and Helm values/templates.
- [ ] Rollout observed: `kubectl get pods -w`, no `Startup probe failed` on a
      healthy boot, and a `CrashLoopBackOff` still appears for a genuinely broken
      pod.
