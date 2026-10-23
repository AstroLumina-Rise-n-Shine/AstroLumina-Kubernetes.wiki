# AstroLumina Kubernetes — Wiki

Kubernetes manifests for the AstroLumina platform (frontend, astrology, booking
and payment APIs) across three environments, rendered with **Kustomize**. No
templating, no cluster-side state: what you review in git is what the cluster
receives.

The manifests mirror the logic of `AstroLumina-DockerCompose` and are packaged a
second time as a Helm chart in `AstroLumina-Helm`. The two renderings are kept
deliberately in parity — see [Helm-vs-Kustomize](Helm-vs-Kustomize).

## Pages

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | Components, namespaces, label contract, secrets flow, scheduling, delivery |
| [Environments](Environments) | development / staging / production differences, boot order, image tags |
| [Blue-Green](Blue-Green) | `variant` selectors, the live-color switch, promotion and rollback |
| [RBAC-and-Access](RBAC-and-Access) | Developer/tester roles, OIDC group mapping, what needs cluster-admin |
| [OOMKill](OOMKill) | Kernel OOM killer, exit 137, QoS, diagnosis against the real limits |
| [CPU-Throttling](CPU-Throttling) | Requests vs limits, CFS quota, throttling metrics |
| [Probes](Probes) | Liveness/readiness/startup semantics and the current timings |
| [Cheatsheet](Cheatsheet) | Day-2 commands (logs, exec, port-forward, diffs, secret inspection) |
| [Helm-vs-Kustomize](Helm-vs-Kustomize) | Why both exist, parity rules, pitfalls |
| [Tools-Overview](Tools-Overview) | Helm, Kustomize, and monitoring concepts and trade-offs |
| [Development-Deployment](Development-Deployment) | Ordered development deployment runbook |
| [Staging-Deployment](Staging-Deployment) | Ordered staging deployment and blue-green practice |
| [Production-Deployment](Production-Deployment) | Ordered production deployment and blue-green promotion |

## Repository layout

```text
development/          # one Deployment per service, NodePort, no ingress
staging/
  blue/ green/        # 4 Deployments per color
  51-middlewares.yaml
  52-ingressroute.yaml
  53-live-services.yaml   # the 4-line traffic switch
  80-rbac.yaml
production/           # same shape as staging + TLS + dashboard auth, no RBAC
  01-doppler-secrets.yaml in each env # 4 DopplerSecret objects
  README.md in each env              # one-line pointer to the Wiki runbook
```

## Environments at a glance

| Aspect | development | staging | production |
|---|---|---|---|
| Namespace | `astrolumina-development` | `astrolumina-staging` | `astrolumina-production` |
| Replicas per Deployment | 1 | 1 | 3 |
| Colors | single | blue + green | blue + green |
| Live color | — | blue | blue |
| Exposure | NodePort 30080 / 30301 / 30302 / 30303 | Traefik `IngressRoute`, HTTP | Traefik `IngressRoute`, HTTPS |
| Host | node IP | `staging.k8s.astrolumina.ro` | `production.k8s.astrolumina.ro` |
| HPA per color | 1 → 3 | 1 → 3 | 3 → 5 |
| Human RBAC | developers (write) + testers | read-only developers + testers | none |

## Non-negotiables

- **Secrets never enter git.** The Doppler operator creates the `env-*` Secrets;
  the GHCR pull secret and the Doppler token are created imperatively once per
  cluster rebuild.
- **Blue-green is a selector flip, not a re-render.** Only `53-live-services.yaml`
  decides which color serves traffic.
- **Production has no human RoleBinding.** No RBAC file exists under
  `production/`; see [RBAC-and-Access](RBAC-and-Access).
- **Sync is manual.** ArgoCD applies what is committed; no `automated` sync
  policy is configured.
- **Read the environment runbook first**: [Development-Deployment](Development-Deployment),
  [Staging-Deployment](Staging-Deployment), or [Production-Deployment](Production-Deployment).
  They list commands in order, expected output, and failure checks.

## Related repositories

- `AstroLumina-Helm` — the same platform packaged as a chart.
- `AstroLumina-ArgoCD` — ApplicationSets and the manual-sync bootstrap.
- `AstroLumina-Monitoring` — Prometheus/Grafana, ServiceMonitors, dashboards.
- `AstroLumina-DockerCompose` — the single-host reference implementation.
