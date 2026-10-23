# RBAC and Access

Human access is **namespaced, group-based and read-mostly**. There is no
ServiceAccount for humans, no static token, and no binding in production.

## Model

| Piece | Where | Notes |
|---|---|---|
| `Role` / `RoleBinding` `astrolumina-developer` | `development/80-rbac.yaml`, `staging/80-rbac.yaml` | Namespaced only |
| `Role` / `RoleBinding` `astrolumina-tester` | same files | Read-only in both environments |
| Production | **no file under `production/`** | Intentionally absent; do not add one |
| Identity | cluster OIDC provider | No User/Group object is created here |

Both files are listed in the corresponding `kustomization.yaml`, so a normal
`kubectl apply -k <env>` (or ArgoCD sync) creates them. The Helm chart ships the
same roles behind `rbac.enabled`; see the Helm wiki page `RBAC`.

The bindings map **OIDC group claims**, not users:

```yaml
subjects:
  - apiGroup: rbac.authorization.k8s.io
    kind: Group
    name: astrolumina:developers
```

Without an IdP that emits exactly that group name, the binding grants nothing —
it fails closed, which is the intended failure mode.

## Permission matrix

`R` = `get`, `list`, `watch` · `W` = `create`, `update`, `patch`, `delete` ·
`PF` = `create` on `pods/portforward` · `—` = no access.

| Resource (API group) | dev developer | dev tester | stg developer | stg tester | production |
|---|---|---|---|---|---|
| `pods`, `services`, `endpoints`, `events` (core) | R | R | R | R | — |
| `configmaps` (core) | R + W | — | — | — | — |
| `pods/log` (core) | R | R | R | R | — |
| `pods/portforward` (core) | PF | PF | PF | PF | — |
| `deployments`, `replicasets` (apps) | R + W | R | R | R | — |
| `horizontalpodautoscalers` (autoscaling) | R + W | R | R | R | — |
| `networkpolicies` (networking.k8s.io) | R + W | R | R | R | — |
| `secrets` (core) | — | — | — | — | — |
| `pods/exec` (core) | — | — | — | — | — |
| Cluster-scoped objects | — | — | — | — | — |

Notes:

- **Development is the only writable environment.** Developers can redeploy,
  scale, restart via a rollout, and adjust network policy. Testers never write.
- **Staging is read-only for both groups**, including developers: validating
  must not change the object being validated. Deployments to staging stay with
  the release pipeline.
- **`pods/portforward` is an explicit `create`.** `kubectl port-forward` issues
  a POST against the subresource; `get/list/watch` alone does not authorise it.
  It opens a kubelet stream and cannot modify objects or read Secrets.
- **Pods cannot be deleted** and `exec` is not granted. A deleted pod cannot be
  recovered by its owner, and a shell is a privilege escalation surface.
- **ConfigMaps are not granted in staging** and not granted to testers at all;
  the stack has no ConfigMaps in the runtime path anyway (100% Doppler).
- **`DopplerSecret` CRs and other CRDs are not granted.** Secret plumbing is
  platform territory.

## What production access looks like

Production has **no human RoleBinding**. The people who can change production
are:

1. **DevOps/platform engineers holding cluster-admin** through the cluster's
   own administrative credential (break-glass, not modelled in this repo).
2. **The GitOps controller**, which holds a cluster-admin binding of its own in
   the ArgoCD repository. That is an automation identity, not a human one.

Developers and testers requesting production access is an escalation, not a
configuration change: it needs a separate decision and a separate role, and it
must not be solved by copying `staging/80-rbac.yaml` into `production/`.

## Credential flow (OIDC)

No long-lived Kubernetes credentials are issued. The `kubectl` client obtains a
short-lived OIDC ID token, and the API server derives username and groups from
that token on every request.

```mermaid
sequenceDiagram
    autonumber
    participant U as User on kubectl
    participant P as kubectl oidc-login
    participant IdP as OIDC provider
    participant API as kube-apiserver
    participant RB as RBAC authorizer

    U->>P: kubectl get pods -n astrolumina-development
    P->>P: valid ID token cached?
    alt no or expired
        P->>IdP: authorization code / refresh token
        IdP-->>P: ID token with claims (email, groups)
    end
    P->>API: HTTPS request + Authorization: Bearer token
    API->>IdP: verify issuer, signature (discovery + JWKS)
    API->>API: username = username claim<br/>groups = groups claim
    API->>RB: can group astrolumina:developers get pods in this namespace?
    RB-->>API: allowed via RoleBinding to Role
    API-->>U: 200 OK + pod list
```

### Identity provider side

| Requirement | Detail |
|---|---|
| Groups | `astrolumina:developers`, `astrolumina:testers` |
| Group claim | a `groups` claim (array) in the ID token |
| Client | a public or confidential client registered for `kubectl` |
| Users | added to the group by the IdP admin, not by Kubernetes |

No group object is created in the cluster. Removing a user from the IdP group
removes their access at the next token issuance — membership is not retroactively
re-evaluated for a token that is already signed.

### API server side (cluster-admin prerequisite)

These flags are **not** in this repository; they belong to the cluster install.
On RKE2 they live in the control-plane config and require a restart of the API
server:

```yaml
# /etc/rancher/rke2/config.yaml  (example values, cluster-admin owned)
kube-apiserver-arg:
  - "oidc-issuer-url=https://idp.example.com/realms/astrolumina"
  - "oidc-client-id=kubernetes"
  - "oidc-username-claim=email"
  - "oidc-username-prefix=oidc:"
  - "oidc-groups-claim=groups"
  - "oidc-groups-prefix="
  - "oidc-ca-file=/var/lib/rancher/rke2/server/tls/oidc-ca.pem"
```

| Flag | Why |
|---|---|
| `--oidc-issuer-url` | Must match the `iss` claim exactly; HTTPS |
| `--oidc-client-id` | Audience the token must be issued for |
| `--oidc-username-claim` | Usually `email` or `preferred_username` |
| `--oidc-username-prefix` | Prevents collisions with built-in users; `oidc:` is the usual choice |
| `--oidc-groups-claim` | The claim the RoleBindings depend on |
| `--oidc-groups-prefix` | Empty keeps group names exactly as the IdP emits them — required for `astrolumina:developers` to match |
| `--oidc-ca-file` | Only for a private CA |

A wrong `--oidc-groups-prefix` is the most common silent failure: authentication
succeeds, authorisation denies everything, and the token looks valid.

### Client side

```bash
# one-time plugin install (krew or the release binary from int128/kubelogin)
kubectl oidc-login setup \
  --oidc-issuer-url=https://idp.example.com/realms/astrolumina \
  --oidc-client-id=kubernetes
```

Resulting kubeconfig user (client secret is supplied by the IdP or your secret
store — never commit it):

```yaml
users:
  - name: astrolumina-oidc
    user:
      exec:
        apiVersion: client.authentication.k8s.io/v1beta1
        command: kubectl
        args:
          - oidc-login
          - get-token
          - --oidc-issuer-url=https://idp.example.com/realms/astrolumina
          - --oidc-client-id=kubernetes
        interactiveMode: IfAvailable
```

Then a context that uses that user and the `astrolumina-development` namespace.
The cluster CA data comes from the normal kubeconfig; the OIDC token is the only
credential that expires.

### Token lifetime

- The ID token is short-lived and its lifetime is set by the IdP (commonly
  minutes, not days). `kubectl oidc-login` refreshes it transparently using the
  refresh token, so the user experience is "log in once per session".
- Group changes take effect when a new ID token is issued. There is no
  server-side session to revoke; to remove access immediately, disable the user
  at the IdP and rotate/revoke refresh tokens.
- **Static, long-lived credentials are not used**: no `ServiceAccount` token
  Secrets for humans, no `~/.kube/config` client certificates handed out, no
  shared admin kubeconfig.

## Verification

```bash
NS=astrolumina-development

# What a developer group can do (server-side evaluation, no login needed)
kubectl auth can-i --list -n $NS --as=dev@example.com --as-group=astrolumina:developers

# Spot checks that must be denied
kubectl auth can-i get secrets       -n $NS --as=dev@example.com --as-group=astrolumina:developers   # no
kubectl auth can-i create pods/exec  -n $NS --as=dev@example.com --as-group=astrolumina:developers   # no
kubectl auth can-i delete pods       -n $NS --as=dev@example.com --as-group=astrolumina:developers   # no
kubectl auth can-i get pods          -n astrolumina-production \
  --as=dev@example.com --as-group=astrolumina:developers                                             # no

# Render check before applying
kubectl kustomize staging | grep -A3 'kind: RoleBinding'
```

## Who approves what

| Change | Requires |
|---|---|
| Add/remove a user in an IdP group | IdP admin |
| Change the group claim or client registration | IdP admin |
| Add/modify OIDC flags on the API server, restart it | **cluster-admin** |
| Install a private CA bundle for the issuer | **cluster-admin** |
| Apply the dev/staging RBAC manifests | platform/DevOps via the normal ArgoCD sync |
| Any access to `astrolumina-production` for a human | **cluster-admin**, explicit approval, break-glass only |
| Grant a new verb to a role | code review + platform approval; production stays untouched |

## Anti-patterns

- Copying `staging/80-rbac.yaml` into `production/` "for parity".
- Binding `system:authenticated` or a broad corporate group to make a demo work.
- Adding `secrets` read so a developer can "just check one value" — the
  supported path is the Doppler CLI, not `kubectl`.
- Granting `pods/exec` to avoid building a debug image.
- Editing bindings live with `kubectl edit`: the next sync reverts them and the
  cluster silently drifts back.
