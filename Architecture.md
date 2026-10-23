# Architecture

## Scope

Four workloads, three environments, one Kustomize tree. The repository is the
**day-1 platform definition**: it creates the namespace, the workloads, the
services, the routing objects, the network policy and the HPA bounds. It does
not create secret material — the Doppler operator and two imperative steps do.

```mermaid
flowchart LR
    subgraph Client
        B[Browser / curl]
    end

    subgraph Cluster["RKE2 cluster: 1 control plane + 2 workers"]
        T["Traefik<br/>(kube-system, Klipper ServiceLB)"]
        subgraph NS["namespace astrolumina-staging or -production"]
            LS["*-live Services<br/>ClusterIP + sessionAffinity"]
            BLUE["blue Deployments<br/>nodeAffinity worker-01"]
            GREEN["green Deployments<br/>nodeAffinity worker-02"]
        end
        DO["Doppler operator<br/>(doppler-operator-system)"]
        SEC["env-*-secrets<br/>4 Secrets per namespace"]
    end

    subgraph Laptop
        DP["doppler CLI<br/>source of values"]
    end

    B --> T
    T -->|"Host + /api/&lt;svc&gt;"| LS
    T -->|"Host /"| LS
    LS -->|variant=blue| BLUE
    LS -.->|"after flip"| GREEN
    DP -->|"service token (imperative)"| DO
    DO -->|sync| SEC
    SEC -->|secretKeyRef| BLUE
    SEC -->|secretKeyRef| GREEN
```

Development differs: no Traefik, no colors, NodePort Services reach the pods
directly.

## Workload identity

Every object carries the same label contract:

| Label | Values | Purpose |
|---|---|---|
| `app.kubernetes.io/name` | `frontend`, `astrology-api`, `booking-api`, `payment-api` | Service selector, log selector |
| `app.kubernetes.io/component` | same as name | Deployment selector |
| `app.kubernetes.io/part-of` | `astrolumina` | "everything in this stack" |
| `environment` | `development`, `staging`, `production` | metadata only |
| `variant` | `blue`, `green` (staging/production only) | **the blue-green switch** |

`environment` is deliberately **not** part of any selector: it is metadata, not
identity. Staging and production run identical selectors in different
namespaces. `variant` **is** part of the Deployment selector and of the pod
template, which is why changing a color means new objects, not a mutated rollout.

There are **no `commonLabels`** anywhere. Kustomize injects `commonLabels` into
selectors and into NetworkPolicy peers; a peer that asks for a label the target
does not carry matches nothing and traffic dies silently. Identity labels are
written explicitly in each manifest.

## Secrets

| Secret | Created by | Ships in git |
|---|---|---|
| `env-frontend-secrets`, `env-astrology-api-secrets`, `env-booking-api-secrets`, `env-payment-api-secrets` | Doppler operator, from `01-doppler-secrets.yaml` | Object definition only, no values |
| `doppler-token-dev` / `-stg` / `-prd` | Imperative `kubectl create secret` from the Doppler CLI | No |
| `ghcr-secret` (docker-registry) | Imperative, built from `GITHUB_USER` / `GITHUB_TOKEN` / `GITHUB_EMAIL` | No |
| `traefik-dashboard-auth` (production only) | Imperative, htpasswd line from Doppler | No |

100% of application configuration comes from Doppler — there are no ConfigMaps
in the runtime path. The APIs validate their full environment at startup (zod)
and `exit 1` when a key is missing, so a missing Doppler key is always a
`CrashLoopBackOff`, never a silent default.

Deployments carry `secrets.doppler.com/reload: "true"`, so a synced value change
rolls the pods without a redeploy.

## Route composition

| Environment | Entry point | Routing |
|---|---|---|
| development | NodePort | Per-service ports, no ingress, no path rewriting |
| staging | `web` (HTTP) | One host, `PathPrefix(/api/astrology\|booking\|payment)` with `strip-*-` middlewares; default host route to `frontend-live` |
| production | `websecure` (HTTPS) | Same routes with `security-headers` + `compress`; `letsencrypt` resolver; dashboard on its own host with `basicAuth` |

Middlewares mirror the Compose dynamic config: `security-headers`, `compress`,
`strip-api-*`, plus production-only `to-https` (mirror of the Compose `:80`
redirect; production serves no HTTP router) and `dashboard-auth`. `rate-limit`
is defined but attached to no router — exactly as in Compose.

An `IngressRoute` is ignored unless the Traefik ingress class is present; the
CRD in this cluster has no `spec.ingressClassName`, so the manifests use the
`kubernetes.io/ingress.class: traefik` annotation. Missing it produces a silent
404 on every route.

## Scheduling

- The control plane is tainted `NoSchedule` once per cluster rebuild; system
  pods tolerate it, application pods do not.
- Blue is pinned to worker-01, green to worker-02 via required `nodeAffinity`
  on `kubernetes.io/hostname`. A color therefore never competes with its peer
  for the same node, and a node failure takes out one color, not both.
- The scheduler only guarantees **requests**. The sum of limits per color is
  larger than a worker's allocatable memory by design; see
  [OOMKill](OOMKill) and [CPU-Throttling](CPU-Throttling).

## Delivery path

1. A human edits manifests on a branch (`deploy.yml` can bump image tags and
   flip the live selector as one PR).
2. CI validates: `yamllint`, `kustomize build` for all seven trees,
   `kubeconform`, `kube-linter`, Trivy config scan, gitleaks.
3. A human merges the PR.
4. ArgoCD syncs manually (`astrolumina-kubernetes-<env>` Application), or an
   operator runs `kubectl apply -k /mnt/k8s/<env>` on the control plane.

The applied artifact is plain YAML, so a PR diff shows exactly what the cluster
will receive.

## Prerequisites (not created by this repository)

| Prerequisite | Owner |
|---|---|
| RKE2 cluster, 1 CP + 2 workers, CP tainted | platform |
| Doppler operator + per-environment service token | platform |
| Doppler project `astrolumina` with configs `dev` / `stg` / `prd` and the full key set | platform |
| GHCR pull credentials (PAT with `read:packages`) | platform |
| Traefik CRDs (shipped with RKE2) and the `letsencrypt` `HelmChartConfig` (production) | platform, cluster-admin |
| metrics-server (RKE2 does not bundle it) | platform |
| prometheus-adapter + Prometheus (for the request-rate HPA metric) | platform |
| OIDC issuer and group claims (for human access) | cluster-admin + IdP admin |
