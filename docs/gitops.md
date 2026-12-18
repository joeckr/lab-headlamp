# GitOps with Flux CD & External Secrets

This repository publishes its Headlamp Helm chart ([`deploy/helm/`](../deploy/helm/)) to GitHub Container Registry (GHCR) as an OCI artifact so **Flux CD** can reconcile Headlamp declaratively without committing OIDC credentials to Git.

```text
Git Repo (main) — deploy/helm/
  └── release.yml ──> GHCR OCI Chart ──> Flux HelmRelease ──> Headlamp Pod (headlamp namespace)
                                                                 ▲
External Secret Store ──> ESO ──> Secret (headlamp-oidc) ────────┘ (via oidc.existingSecret)
```

---

## 1. Syncing OIDC Credentials with External Secrets Operator (ESO)

Create an `ExternalSecret` in the `headlamp` namespace to materialize the `headlamp-oidc` Kubernetes `Secret` expected by `oidc.existingSecret`:

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: headlamp-oidc
  namespace: headlamp
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: cluster-secret-store
    kind: ClusterSecretStore
  target:
    name: headlamp-oidc
  data:
    - secretKey: clientID
      remoteRef:
        key: headlamp/oidc
        property: client_id
    - secretKey: clientSecret
      remoteRef:
        key: headlamp/oidc
        property: client_secret
```

*(Omit `clientSecret` if using a PKCE public client in Zitadel.)*

---

## 2. Reconciling Headlamp via Flux `HelmRelease`

Point a Flux `OCIRepository` and `HelmRelease` at the published OCI chart from GHCR and reference the ESO-managed `Secret`:

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: OCIRepository
metadata:
  name: lab-headlamp
  namespace: flux-system
spec:
  interval: 15m
  url: oci://ghcr.io/joeckr/charts/lab-headlamp
  ref:
    semver: ">=0.3.0"
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: lab-headlamp
  namespace: headlamp
spec:
  interval: 15m
  chartRef:
    kind: OCIRepository
    name: lab-headlamp
    namespace: flux-system
  values:
    oidc:
      enabled: true
      issuerURL: "https://auth.joeckr.dev"
      secretCreate: false
      existingSecret: "headlamp-oidc"
    rbac:
      oidcBindings:
        - name: headlamp-oidc-admins
          clusterRoleName: cluster-admin
          subjects:
            - kind: Group
              name: "oidc:k8s-admins"
```
