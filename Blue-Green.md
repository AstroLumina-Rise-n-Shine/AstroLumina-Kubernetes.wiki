# Blue-Green

Staging and production always run **both** colors. Traffic is decided by four
`Service` selectors in `<env>/53-live-services.yaml`. `blue` is the live color
in every environment as committed.

## The switch

```mermaid
flowchart LR
    C[Client] --> T["Traefik IngressRoute<br/>one host"]
    T --> F["frontend-live<br/>selector: variant=blue"]
    T --> A["astrology-api-live"]
    T --> B["booking-api-live"]
    T --> P["payment-api-live"]

    F --> FB["frontend-blue (worker-01)"]
    A --> AB["astrology-api-blue"]
    B --> BB["booking-api-blue"]
    P --> PB["payment-api-blue"]

    F -.->|"flip selector to green"| FG["frontend-green (worker-02)"]
    A -.-> AG["astrology-api-green"]
    B -.-> BG["booking-api-green"]
    P -.-> PG["payment-api-green"]

    style FB fill:#dbeafe
    style AB fill:#dbeafe
    style BB fill:#dbeafe
    style PB fill:#dbeafe
    style FG fill:#dcfce7
    style AG fill:#dcfce7
    style BG fill:#dcfce7
    style PG fill:#dcfce7
```

A live Service looks like this — the only line that changes:

```yaml
spec:
  selector:
    app.kubernetes.io/name: frontend
    app.kubernetes.io/component: frontend
    variant: blue # LIVE: flip to green to switch traffic
```

`sessionAffinity: ClientIP` with a 3600 s timeout is set on all live Services,
matching the Compose behaviour. A selector flip is **not** a traffic drain:
established connections keep flowing to the old pods until they close. Plan for
a short overlap, not an instant cut.

## Layout

```text
staging/
  blue/kustomization.yaml   -> 4 Deployments, variant: blue,  worker-01
  green/kustomization.yaml  -> 4 Deployments, variant: green, worker-02
  53-live-services.yaml     -> 4 stable *-live Services, the switch
production/
  same, 3 replicas per Deployment, TLS at the ingress layer only
```

Both colors are listed in the environment `kustomization.yaml`, so a plain
`kubectl apply -k staging` reconciles both. There is no second cluster and no
separate release per color.

## Why it is built this way

- The Compose stack used router `service:` fields to pick a color; the Kubernetes
  translation is a Service selector. Same mental model, one indirection.
- An earlier design used three Ingress objects per host (blue, green, active),
  which routed traffic to both colors non-deterministically. The live-Service
  pattern removes that class of bug: exactly one color is in the endpoint set.
- Readiness gates the switch for free: a color whose pods are not `Ready` has no
  endpoints, so a premature flip produces 503s instead of half-broken traffic.

## Promotion (safe order)

```bash
# 0. Context
export K8S_CP_CONN=$(doppler secrets get K8S_CP_CONN --plain --project astrolumina --config stg)
NS=astrolumina-staging

# 1. Deploy the idle color first (images are already pinned in git)
ssh "$K8S_CP_CONN" -- "kubectl apply -k /mnt/k8s/staging"

# 2. The idle color must be fully Ready before anything else
ssh "$K8S_CP_CONN" -- "kubectl get pods -n $NS -l variant=green"
ssh "$K8S_CP_CONN" -- "kubectl rollout status deploy/frontend-green -n $NS --timeout=180s"

# 3. Smoke-test the idle color directly, bypassing Traefik
ssh -L 8080:localhost:8080 "$K8S_CP_CONN" -- kubectl port-forward -n $NS deploy/frontend-green 8080:8080

# 4. Flip the selector(s) and re-apply
ssh "$K8S_CP_CONN" -- "kubectl apply -k /mnt/k8s/staging"

# 5. Verify through the real entry point
curl -s -o /dev/null -w '%{http_code}\n' http://staging.k8s.astrolumina.ro/
```

Rules that matter more than the commands:

1. **Idle color first.** Never flip to a color that has not been deployed and
   verified.
2. **One service at a time is the safer default.** The Helm chart's notes say
   this explicitly; the Kustomize runbook flips all four at once. Flipping per
   service isolates a bad image to one route.
3. **Keep the previous color running** until the new one has proven healthy.
   Both colors stay deployed; "rollback" is only a selector change.
4. **Bump image and flip in the same commit** when promoting a build — otherwise
   the idle color is either stale or already carrying the new tag with no way to
   tell which commit moved traffic.
5. **Production and staging use different Doppler configs.** A flip that reveals
   `sk_test_` keys in production means the wrong config was synced, not a
   blue-green problem.

## Rollback

```bash
# Edit the four selectors back to the previous color, then:
ssh "$K8S_CP_CONN" -- "kubectl apply -k /mnt/k8s/staging"
ssh "$K8S_CP_CONN" -- "kubectl get endpoints -n astrolumina-staging frontend-live"
```

The rollback is fast because nothing is rebuilt: the pods of the previous color
are still running and ready. That is the entire point of keeping both colors
warm.

Rollback is a **git change plus sync**, never an imperative edit: an imperative
selector change is reverted by the next ArgoCD sync and leaves git lying about
what is live.

## Kustomize vs Helm rendering

| | Kustomize (`AstroLumina-Kubernetes`) | Helm (`AstroLumina-Helm`) |
|---|---|---|
| Color objects | `blue/` and `green/` sub-kustomizations, always rendered | `{{ range }}` over `blueGreen.colors`, both rendered when `blueGreen.enabled` |
| Object names | `frontend-blue`, `frontend-green` | same, from the `workloadName` helper |
| Live selection | literal `variant: blue` in `53-live-services.yaml` | `blueGreen.liveColors.<service>` in the values file |
| Switch mechanism | edit four lines, `kubectl apply -k` | edit one values line (or `--set`), `helm upgrade` / ArgoCD sync |
| Idle color image | pinned in `green/*-deployment.yaml` | `imageTags.green.<service>` |
| Rollback | flip the selector back | flip the values entry back / `helm rollback` if managed by Helm directly |

Both render the same object graph: two Deployments per service (staging and
production), one `*-live` Service per service, one HPA per Deployment. Parity is
maintained by hand and checked at review time — see
[Helm-vs-Kustomize](Helm-vs-Kustomize).

## Preconditions before any flip

- [ ] Idle color `Ready`, correct image tag, no `CrashLoopBackOff`.
- [ ] Doppler config for the environment synced (pod env is not stale).
- [ ] Smoke test on the idle color passed.
- [ ] Someone owns the verification window; the old color stays up.
- [ ] For production: change approved, and the same commit is what ArgoCD will
      sync (no out-of-band `kubectl edit`).
