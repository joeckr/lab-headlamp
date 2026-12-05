# Documentation

Detailed documentation for `lab-headlamp` lives in this directory, keeping the root [`README.md`](../README.md) focused on a high-level overview and quick start.

## Contents

- [Deployment Methods](deployment.md) — Prerequisites (restricted namespace, Zitadel OIDC + `groupsClaim` action, Talos `KubeAuthenticationConfig`, Traefik Gateway & Cloudflare Tunnel, Longhorn PVC), Helm install options (without committing secrets), and Local Compose.
- [GitOps (Flux CD & External Secrets)](gitops.md) — Reconciling the published GHCR OCI Helm chart via Flux `HelmRelease` with External Secrets Operator (`oidc.existingSecret`).
- [Security & Hardened Architecture](security.md) — Kubernetes Pod Security Standards (`restricted`) compliance matrix, least-privilege RBAC & OIDC token flow, secret hygiene, and hardened local Podman setup.
- [Testing & Validation](testing.md) — 3-tier validation workflow across Compose (`:4466`), Podman Play Kube, and live Kubernetes clusters (`HTTPRoute`, PVC, PSS verification).
