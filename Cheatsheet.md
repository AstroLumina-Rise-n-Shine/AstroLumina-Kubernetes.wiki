# Cheatsheet

Day-2 commands for this stack. Two-machine model: `doppler` runs on the
workstation, `kubectl` runs on the control plane (`K8S_CP_CONN`), and the
repository is mounted at `/mnt/k8s` on that control plane.

```bash
export K8S_CP_CONN=$(doppler secrets get K8S_CP_CONN --plain --project astrolumina --config stg)
NS=astrolumina-staging
```

> Applying or syncing **production** requires explicit approval. Everything below
> is read-only unless marked otherwise.

## Inspect

```bash
ssh "$K8S_CP_CONN" -- "kubectl get nodes -o wide"
ssh "$K8S_CP_CONN" -- "kubectl get pods -n $NS -o wide"
ssh "$K8S_CP_CONN" -- "kubectl get pods -n $NS -l variant=green"
ssh "$K8S_CP_CONN" -- "kubectl get deploy,svc,hpa -n $NS"
ssh "$K8S_CP_CONN" -- "kubectl get events -n $NS --sort-by=.lastTimestamp"
ssh "$K8S_CP_CONN" -- "kubectl describe deploy/frontend-blue -n $NS"
ssh "$K8S_CP_CONN" -- "kubectl describe pod -n $NS -l app.kubernetes.io/name=astrology-api"
ssh "$K8S_CP_CONN" -- "kubectl get endpoints -n $NS frontend-live"
ssh "$K8S_CP_CONN" -- "kubectl top pods -n $NS --containers --sort-cpu"
ssh "$K8S_CP_CONN" -- "kubectl get hpa -n $NS"
```

## Logs

`kubectl logs` accepts one resource or selector per invocation; a label selector
is the idiomatic way to tail all services together. Every Deployment carries the
`app.kubernetes.io/part-of=astrolumina` label, with `variant=blue|green` in
staging/production. `--prefix` prepends each line with its pod name.
`--max-log-requests` must cover the pod count (24+ pods when both colors run).

```bash
# everything in the namespace
ssh "$K8S_CP_CONN" -- "kubectl logs -l app.kubernetes.io/part-of=astrolumina -n $NS --prefix --tail=50 --max-log-requests=30"

# one color
ssh "$K8S_CP_CONN" -- "kubectl logs -l app.kubernetes.io/part-of=astrolumina,variant=blue -n $NS --prefix --tail=50 --max-log-requests=30"

# one deployment, follow
ssh "$K8S_CP_CONN" -- "kubectl logs -n $NS deploy/frontend-blue --tail=100 -f"

# previous container (after a restart)
ssh "$K8S_CP_CONN" -- "kubectl logs -n $NS deploy/astrology-api-blue --previous --tail=100"
```

## Exec and port-forward

```bash
# per deployment: runs in the first pod
ssh "$K8S_CP_CONN" -- "kubectl exec -n astrolumina-development deploy/frontend -- cat /usr/share/nginx/html/env.js"
ssh "$K8S_CP_CONN" -- "kubectl exec -n $NS deploy/frontend-blue -- env | sort"

# interactive shell (nginx images usually ship sh, not bash; needs a real TTY)
ssh -t "$K8S_CP_CONN" -- "kubectl exec -n $NS deploy/frontend-blue -it -- sh"

# port-forward bound on the workstation, remote bind on localhost of the CP
ssh -L 8080:localhost:8080 "$K8S_CP_CONN" -- kubectl port-forward -n $NS deploy/frontend-green 8080:8080
```

## Render and diff (no cluster change)

```bash
ssh "$K8S_CP_CONN" -- "kubectl kustomize /mnt/k8s/staging | head -40"
ssh "$K8S_CP_CONN" -- "kubectl diff -k /mnt/k8s/staging"
```

```bash
# locally, with kustomize installed
kustomize build staging/blue | grep -E "^kind:|^  name:"
kustomize build development | kubeconform -summary -skip DopplerSecret,IngressRoute,Middleware -
```

## Apply (staging/dev)

```bash
ssh "$K8S_CP_CONN" -- "kubectl apply -k /mnt/k8s/development"
ssh "$K8S_CP_CONN" -- "kubectl apply -k /mnt/k8s/staging"
ssh "$K8S_CP_CONN" -- "kubectl rollout status deploy/frontend-blue -n $NS --timeout=180s"
```

## Secrets (read key names, not values)

```bash
# key names only — safe to paste
ssh "$K8S_CP_CONN" -- "kubectl get secret env-frontend-secrets -n $NS -o json | python3 -c 'import json,sys; print(sorted(json.load(sys.stdin)[\"data\"]))'"

# one value, first 8 chars — verification only
ssh "$K8S_CP_CONN" -- "kubectl get secret env-payment-api-secrets -n $NS -o jsonpath='{.data.REVOLUT_PAY_SECRET_KEY}' | base64 -d | cut -c1-8"

# Doppler sync status
ssh "$K8S_CP_CONN" -- "kubectl get dopplersecrets -n doppler-operator-system"
ssh "$K8S_CP_CONN" -- "kubectl describe dopplersecret astrolumina-staging-payment-api -n doppler-operator-system"
```

Never paste a decoded secret into a ticket, chat or commit.

When you need to inspect one value for a local check, decode it on the
control plane and do not copy the output elsewhere:

```bash
ssh "$K8S_CP_CONN" -- "kubectl get secret env-frontend-secrets -n astrolumina-development -o jsonpath='{.data.REVOLUT_PAY_PUBLIC_KEY}' | base64 -d; echo"
```

The trailing `; echo` adds the newline omitted by `base64 -d`. Treat the
decoded value as sensitive: read it, use it, and forget it.

## Blue-green

```bash
# live color as committed (one line per service)
grep -n "variant:" staging/53-live-services.yaml

# idle color health
ssh "$K8S_CP_CONN" -- "kubectl get pods -n $NS -l variant=green"
ssh "$K8S_CP_CONN" -- "kubectl rollout status deploy/frontend-green -n $NS"

# after editing the selectors
ssh "$K8S_CP_CONN" -- "kubectl apply -k /mnt/k8s/staging"
ssh "$K8S_CP_CONN" -- "kubectl get endpoints -n $NS frontend-live -o wide"
```

## Access checks

```bash
kubectl auth can-i --list -n astrolumina-development \
  --as=dev@example.com --as-group=astrolumina:developers

kubectl auth can-i get secrets -n astrolumina-development \
  --as=dev@example.com --as-group=astrolumina:developers    # must be "no"
```

## ArgoCD (manual sync)

```bash
# read-only comparison first
argocd app list
argocd app diff astrolumina-kubernetes-staging
argocd app get astrolumina-kubernetes-staging

# sync only after approval — production never without an explicit go-ahead
argocd app sync astrolumina-kubernetes-staging
```

## Failure triage, one line each

| Symptom | First command |
|---|---|
| `ImagePullBackOff` | `kubectl describe pod` → image + `ghcr-secret` |
| `CreateContainerConfigError` | `kubectl describe pod` → missing Secret key; check Doppler sync |
| `CrashLoopBackOff` | `kubectl logs --previous`; missing env → zod `exit 1` |
| `OOMKilled` / exit 137 | [OOMKill](OOMKill) |
| Slow, timeouts, low CPU usage | [CPU-Throttling](CPU-Throttling) |
| `READY 0/1` | [Probes](Probes) and `kubectl describe pod` |
| 404 on `/api/*` | `kubectl get ingressroute -n $NS`; ingress class annotation; `/etc/hosts` |
| TLS warning | `certResolver` in the Traefik `HelmChartConfig`; public DNS for `httpChallenge` |
| HPA `<unknown>` | metrics-server (and prometheus-adapter for request-rate) |
