# Environments

Three namespaces, identical workload code, different composition.

## Matrix (values as rendered from the manifests)

| Aspect | development | staging | production |
|---|---|---|---|
| Namespace | `astrolumina-development` | `astrolumina-staging` | `astrolumina-production` |
| Deployments | 4 (`frontend`, `*-api`) | 8 (`*-blue`, `*-green`) | 8 (`*-blue`, `*-green`) |
| Replicas per Deployment | 1 | 1 | 3 |
| Pods when both colors run | 4 | 8 | 24 |
| Live color | — | blue | blue |
| Exposure | NodePort | `IngressRoute` on `web` | `IngressRoute` on `websecure` |
| Host | node IP + 30080 / 30301 / 30302 / 30303 | `staging.k8s.astrolumina.ro` | `production.k8s.astrolumina.ro` |
| TLS | none | none | `letsencrypt` certResolver |
| Dashboard | none | HTTP, no auth | HTTPS + `basicAuth` |
| NetworkPolicy | permissive (default-deny + same-namespace allow) | strict | strict |
| HPA (per Deployment) | 1 → 3, CPU 70% + frontend memory 75% | 1 → 3, CPU 70% + 20 req/min per pod | 3 → 5, CPU 70% + 20 req/min per pod |
| Human RBAC | developer (write) + tester (read) | developer (read) + tester (read) | none |
| Doppler config | `dev` | `stg` | `prd` |

## development

- No Traefik: `frontend` is a `NodePort` on 30080; astrology / payment / booking
  APIs on 30301 / 30302 / 30303.
- One Deployment per service, no `variant` label.
- Permissive network policy: same-namespace pods and any source (`0.0.0.0/0`)
  on the four application ports, plus egress to the same namespace, CoreDNS and
  public 80/443. The point is to reach pods from the LAN.
- HPA scales on CPU plus a **frontend memory** metric. There is no
  prometheus-adapter on the development cluster (ArgoCD only), so no request-rate
  metric is configured; otherwise the HPA would report a permanently missing
  custom metric.
- Used for iteration; not a capacity model.

## staging

- Blue and green, one replica each, blue pinned to worker-01 and green to
  worker-02.
- Traefik on plain HTTP, single host, `/api/*` prefixes stripped before the
  pods. Dashboard route on HTTP without authentication — staging is a rehearsal
  environment, not a trust boundary.
- Strict network policy: ingress only from the same namespace, from
  `kube-system` (Traefik) and from `monitoring` (Prometheus); egress only to the
  same namespace, CoreDNS and public HTTP(S).
- HPAs scale on CPU and on `api_requests_per_minute` /
  `frontend_requests_per_minute` (target 20/min per pod). The frontend counter
  includes kubelet probes, roughly 6/min as a floor.
- Where the blue-green procedure is rehearsed; see [Blue-Green](Blue-Green).

## production

- Same shape as staging plus: 3 replicas per Deployment, HTTPS only
  (`websecure`), `letsencrypt` resolver on both the app host and the dashboard
  host, `basicAuth` on the dashboard via the imperative `traefik-dashboard-auth`
  Secret.
- HTTP is not served: the production `IngressRoute` declares only the
  `websecure` entry point. The `to-https` middleware exists as a mirror of the
  Compose `:80` router but is attached to no production router.
- Live Revolut Pay keys come from the `prd` Doppler config. Verify a synced key
  starts with `sk_live_` — deploying `stg` values into production is the classic
  blue-green footgun the runbook calls out explicitly.
- No human RBAC objects. See [RBAC-and-Access](RBAC-and-Access).

## Boot order (empty cluster)

Identical in all three environments; only the names change.

1. **Prerequisites**: Doppler operator installed, Traefik CRDs present,
   `K8S_CP_CONN` exported, Doppler config populated. Production additionally
   needs the Let's Encrypt resolver registered in the RKE2 Traefik
   `HelmChartConfig` and the dashboard Secret created **before** the first
   apply.
2. `kubectl apply -k <env>` — creates namespace, Deployments, Services,
   `DopplerSecret` objects. No `ghcr-secret`, no `env-*` Secrets yet.
3. Expected transient states: `ImagePullBackOff` until the pull secret exists;
   `CreateContainerConfigError` / `Pending` until Doppler syncs. Both are
   normal; kubelet retries on its own.
4. Create `ghcr-secret` from Doppler (`GITHUB_USER`, `GITHUB_TOKEN`,
   `GITHUB_EMAIL`).
5. Create the Doppler token Secret (`doppler-token-dev|stg|prd`) in
   `doppler-operator-system`.
6. Verify the sync (`kubectl get dopplersecrets`, `describe`, decode one key's
   first 8 characters — never paste decoded values anywhere).
7. Re-apply: this is a no-op on secrets. Doppler keeps owning the values, so
   ArgoCD can sync freely.

## Image tags

Tags are pinned **in git**, per Deployment (development) or per color
(staging/production). Doppler no longer carries any `*_DOCKER_IMAGE_TAG` key.

- Development: the tag is edited in place in `development/*-deployment.yaml`.
- Staging/production: the idle color's Deployment gets the new tag **and** the
  live selector is flipped in the same commit.
- `.github/workflows/deploy.yml` automates exactly that and opens a PR; a human
  merges it, then ArgoCD syncs or the operator applies the tree.

## Operational notes

- `kubectl get pods` without `-n` only shows `default`. Always pass the
  namespace.
- HPA metrics show `<unknown>` until metrics-server (and, for the request-rate
  metric, prometheus-adapter) is installed. This is expected on a fresh RKE2
  cluster.
- `traefik` reaches the pods from `kube-system`; the `Klipper` ServiceLB gives
  it a node IP, which is why `/etc/hosts` on the workstation maps the hostnames
  to a worker IP.
- Let's Encrypt `httpChallenge` needs public DNS. Without it, TLS stays on the
  self-signed default and the browser warning is expected, not a bug.
