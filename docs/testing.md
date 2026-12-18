# Testing & Validation Process

This repository defines a 3-tier testing process for Headlamp across local containers, rendered Kubernetes manifests, and live cluster deployment, alongside static checks (`hk` and `trivy config`).

```text
┌─────────────────────────┐     ┌─────────────────────────┐     ┌─────────────────────────┐
│ Tier 1: Local Container │ ──> │ Tier 2: Podman Play     │ ──> │ Tier 3: K8s Cluster     │
│ Fast local prototyping  │     │ Validate K8s manifests  │     │ Live Helm verification  │
│ (compose.yml :4466)     │     │ (podman play kube)      │     │ (helm upgrade/install)  │
└─────────────────────────┘     └─────────────────────────┘     └─────────────────────────┘
```

---

## Static Checks (`hk` & Trivy)

Run all linters, secret scans, Helm lint, and Trivy IaC misconfiguration checks locally:

```sh
mise run hk
mise run trivy-config
```

---

## Tier 1: Local Container (`compose.yml`)

```sh
mise run compose
mise run logs
curl -I http://localhost:4466/
mise run down
```

---

## Tier 2: Local Kubernetes Manifests (`mise run play`)

```sh
mise run helm-l
mise run play
# Verify locally, then tear down:
mise run play-d
```

`mise run play` renders [`deploy/helm/`](../deploy/helm/) into `rendered.yaml` via `helm template lab-headlamp deploy/helm/ > rendered.yaml` and runs `podman play kube rendered.yaml --publish-all`.

---

## Tier 3: Cluster Verification

After installing Headlamp into the `headlamp` namespace (see [Deployment Methods](deployment.md)), verify Pod Security Admission, PVC binding, and Gateway API routing:

```sh
# Check pod health, PVC, and HTTPRoute
kubectl -n headlamp get pods,pvc,httproute
kubectl -n headlamp describe pod -l app.kubernetes.io/name=headlamp
kubectl -n headlamp logs -l app.kubernetes.io/name=headlamp -f

# Verify Gateway attachment
kubectl -n headlamp describe httproute headlamp
```

When finished testing, uninstall with:

```sh
mise run helm-u
```
