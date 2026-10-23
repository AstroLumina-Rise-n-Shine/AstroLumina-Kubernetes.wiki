# Helm vs Kustomize

The platform ships twice: plain Kustomize manifests in `AstroLumina-Kubernetes`
and a chart in `AstroLumina-Helm`. Both render the same object graph for the same
three environments. That is a deliberate, maintained duplication — and it is also
the largest source of drift risk in the project.

## Render flow

```mermaid
flowchart TD
    subgraph K["AstroLumina-Kubernetes"]
        K1["development/ staging/ production/<br/>+ blue/ green/ sub-kustomizations"]
        K2["kustomize build"]
        K3["plain YAML"]
        K1 --> K2 --> K3
    end

    subgraph H["AstroLumina-Helm"]
        H1["charts/astrolumina/values.yaml<br/>(service catalog, resources, env wiring)"]
        H2["values-development.yaml<br/>values-staging.yaml<br/>values-production.yaml"]
        H3["helm template / helm install"]
        H4["rendered YAML"]
        H1 --> H3
        H2 --> H3
        H3 --> H4
        H4 --> H5["helm package -> OCI<br/>ghcr.io/.../charts/astrolumina"]
    end

    K3 --> C["kubeconform + kube-linter<br/>+ trivy config"]
    H4 --> C
    C --> G["git commit -> PR -> human merge"]
    G --> A["ArgoCD ApplicationSet<br/>manual SYNC"]
    A --> CL[("cluster")]

    style K fill:#eff6ff
    style H fill:#f0fdf4
```

Kustomize has no server state: `kustomize build` is a pure function of the
directory. Helm adds releases, revisions and rollback, and can publish the chart
as an OCI artifact. Both end up as YAML applied by the same ArgoCD instance.

## When each is used

| Situation | Use |
|---|---|
| Day-1 platform bootstrap, reviewable diffs per environment | Kustomize |
| Canonical reference for "what the platform is" | Kustomize |
| Packaging for another cluster, `helm pull`, a versioned artifact | Helm (OCI release) |
| Per-release rollback (`helm rollback`) when Helm manages the release directly | Helm |
| ArgoCD sync | Either — **one per environment**, never both |
| Third-party software (Prometheus, Traefik, ArgoCD itself) | Helm, as upstream charts |

Both repositories carry a working ArgoCD `ApplicationSet` covering the same three
namespaces. Running both against one cluster means two controllers continuously
reverting each other's objects (labels, replicas, Service selectors). Pick one
source of truth per environment and leave the other ApplicationSet out of the
cluster.

Rule of thumb from the repository notes: *Helm for what you install, Kustomize
for what you own.* Here the team owns both, so the rule becomes: **one owner per
namespace.**

## Parity discipline

The chart's `values.yaml` holds the shared service catalog — images, ports,
resource budgets, probe paths and the complete `secretKeyRef` wiring — so a
resource change is a one-line edit there, while the same change touches up to
eight files in Kustomize (four services × two colors in staging and production).

Rules that keep the two honest:

1. **Change both in the same review window.** A probe, resource or env-wiring
   change that lands in one repository only is drift, even if CI is green.
2. **Compare rendered output, not source.** `kubectl kustomize <env>` against
   `helm template <release> charts/astrolumina -f values-<env>.yaml`, field by
   field: object inventory, replicas, images, env `secretKeyRef` names and keys,
   probes, resources, affinity, selectors, Service ports, HPA bounds and metrics,
   Doppler sync key lists, NetworkPolicy peers, middlewares and routes.
3. **Keep the tag pins aligned.** Kustomize pins tags in the Deployment
   manifests; Helm pins them in `imageTags.<color>.<service>` (or `devTags` on
   development). They mirror the Compose `versions.env` files.
4. **Never add a feature to one side only.** RBAC, for example, exists as plain
   manifests in Kustomize and as an opt-in template (`rbac.enabled`) in Helm;
   both must express the same verbs.
5. **Treat the manifests as truth when documents disagree.** The repository
   READMEs contain aggregated numbers that have drifted (see pitfalls).

## Pitfalls

| Pitfall | Why it bites | Guard |
|---|---|---|
| Two ApplicationSets, same namespaces | ArgoCD apps fight; objects flap between renderings | Enable one per environment |
| `variant` dropped from the pod template | Deployment selector and live Service no longer agree; endpoints empty | Keep it in `matchLabels` **and** `template.metadata.labels`; the Helm helper does this |
| Adding a service to the Helm catalog | Render fails: `blueGreen.liveColors` has no entry (`required`) | Add the live color and both `imageTags` entries in the same change |
| Frontend runtime model differs | Kustomize runs an `init-frontend-html` init container and a read-only rootfs; the chart has no init container and a writable frontend rootfs | Same visible behaviour, different container list and security posture — reconcile before claiming byte parity |
| Replica count defined in different places | Helm: one `replicas:` per release. Kustomize: per Deployment, four files per color | Change all files, or the colors run different capacities |
| Stale comments | Kustomize staging files say "3 replicas" above `replicas: 1` | Trust the field, fix the comment; the chart already dropped the stale note |
| Tag promotion split across workflows | Two manual deploy workflows, two PRs per promotion | Promote one source of truth, or run both and accept double review |
| Probe `periodSeconds`/`timeoutSeconds` | Hard-coded in the Helm template, plain fields in Kustomize | A timing change in Helm needs a template edit, not only values |
| Aggregated numbers in READMEs | e.g. production "HPA min 3 / max 9" while each color is 3 → 5 | Read the manifests/values, not the summary table |
| OCI version immutability | Re-pushing an existing chart version fails | Bump `version:` in `Chart.yaml`; never retry a publish unchanged |
| `--set` used for a lasting change | The cluster drifts from git and the next sync reverts it | Commit the values change; `--set` is for one-off inspection |

## What "parity" does not mean

- It does **not** mean identical YAML text. Object ordering, comments and some
  label placement differ.
- It does **not** mean both are deployed. It means either one can reconstruct the
  platform.
- It does **not** cover cluster prerequisites (Doppler operator, Traefik CRDs,
  pull secret, OIDC flags). Those are imperative in both worlds.

## Parity checklist for any change

- [ ] Same resource requests/limits in both.
- [ ] Same probe paths and timings in both (or an explicit, documented exception).
- [ ] Same env `secretKeyRef` names and keys in both.
- [ ] Same `variant`/selector structure in both.
- [ ] Same live-color semantics (`53-live-services.yaml` vs `blueGreen.liveColors`).
- [ ] Both render clean: `kustomize build` / `helm template` + `helm lint`.
- [ ] No new object in one rendering only, unless the difference is recorded in
      both READMEs.
