# lab-headlamp

Helm chart and local lab environment for deploying [Headlamp](https://headlamp.dev/) (Kubernetes Web UI) into a homelab Kubernetes cluster with:

- **Restricted Pod Security Standards (PSS)** compliance (`runAsNonRoot`, `readOnlyRootFilesystem`, `RuntimeDefault` seccomp, `ALL` capabilities dropped)
- **Traefik Kubernetes Gateway API** (`HTTPRoute`) fronted by a **Cloudflare Tunnel** at `https://headlamp.joeckr.dev`
- **Longhorn** persistent storage (`PersistentVolumeClaim`) for Headlamp plugins (with automatic `Recreate` deployment strategy)
- **Zitadel OIDC** authentication with zero secrets committed to git (supplied at `helm install` time or via an existing Kubernetes `Secret`)

---

## Architecture

```text
Browser (https://headlamp.joeckr.dev)
  │
  ▼
Cloudflare Edge / Cloudflare Tunnel (cloudflared)
  │
  ▼
Traefik Kubernetes Gateway (gateway/traefik-gateway)
  │  HTTPRoute (gateway.networking.k8s.io/v1)
  ▼
Headlamp Service (ClusterIP :80 -> :4466)
  │
  ├──▶ Zitadel OIDC (https://<your-zitadel>/oidc-callback auth flow)
  ├──▶ Kubernetes API Server (in-cluster, user OIDC Bearer token)
  └──▶ Longhorn PVC (/headlamp/plugins)
```

---

## Documentation

Extended guides live under [`docs/`](docs/README.md):

- [Deployment Methods](docs/deployment.md) — Prerequisites (restricted namespace, Zitadel OIDC + `groupsClaim` action, Talos `KubeAuthenticationConfig`, Traefik Gateway & Cloudflare Tunnel/WAF rules, Longhorn PVC), Helm install options (without committing secrets), and Local Compose.
- [GitOps (Flux CD & External Secrets)](docs/gitops.md) — Reconciling the published GHCR OCI chart with Flux `HelmRelease` and ESO `oidc.existingSecret`.
- [Security & Hardened Architecture](docs/security.md) — Kubernetes PSS `restricted` compliance matrix, least-privilege RBAC & OIDC token flow, and hardened Podman setup.
- [Testing & Validation](docs/testing.md) — 3-tier validation workflow across Compose, Podman Play Kube, and live Kubernetes clusters.

---

## Directory Structure

```text
.
├── .github/
│   ├── dependabot.yml
│   └── workflows/
│       ├── dependabot-auto-merge.yml
│       ├── lint.yml                 # Lints workflows, commits, and shell scripts
│       ├── security.yml             # Secret scanning, Trivy config scan, and workflow audits
│       ├── release.yml              # Semantic release and OCI Helm chart publishing to GHCR
│       └── test_release.yml         # PR dry-run test for releases and chart packaging
├── deploy/
│   └── helm/
│       ├── Chart.yaml               # Helm chart metadata
│       ├── values.yaml              # Default configuration values (secret-free)
│       ├── .helmignore              # Ignore rules for chart packaging
│       └── templates/
│           ├── _helpers.tpl         # Shared template helpers
│           ├── deployment.yaml      # Hardened Headlamp Deployment
│           ├── httproute.yaml       # Gateway API HTTPRoute for Traefik
│           ├── pvc.yaml             # Longhorn PersistentVolumeClaim for plugins
│           ├── rbac.yaml            # Optional ClusterRoleBindings for SA / OIDC subjects
│           ├── secret.yaml          # OIDC credentials Secret (populated at install time)
│           ├── service.yaml         # ClusterIP Service (:80 -> :4466)
│           └── serviceaccount.yaml  # Dedicated ServiceAccount
├── docs/
│   ├── README.md                    # Documentation index
│   ├── deployment.md                # Prerequisites, Zitadel OIDC, Helm install, and Compose
│   ├── gitops.md                    # Flux CD and External Secrets Operator guide
│   ├── security.md                  # Restricted PSS compliance, RBAC, and Podman hardening
│   └── testing.md                   # Validation and testing tiers
├── scripts/
│   └── template.sh                  # Helper script placeholder
├── compose.yml                      # Local container testing via Podman Compose
├── hk.pkl                           # Git hooks and linting checks
├── mise.toml                        # Tool versions and task runner
└── README.md
```

---

## Quick Start & Tasks

### Setup

```sh
# Install tools and git hooks
mise run install

# Run all linters and hook checks
mise run hk
```

### Available Tasks

Run tasks with `mise run <task>`:

| Task | Description | Command |
|---|---|---|
| `install` | Install tools, set up git hooks, and apply GitHub repo settings | `hk install --mise` (depends on `repo-settings`) |
| `repo-settings` | Enable delete-branch-on-merge, security alerts, and branch ruleset via `gh` | `gh repo edit ...` |
| `hk` (or `check`) | Run all linters, secret scans, Helm lint, and Trivy config scan | `hk check --all` |
| `compose` | Start Headlamp locally via Podman Compose | `podman compose up -d` |
| `down` | Stop local Podman Compose stack | `podman compose down` |
| `logs` | Tail Podman Compose logs | `podman compose logs -f` |
| `play` | Test rendered manifests locally with Podman Play Kube | `podman play kube rendered.yaml --publish-all` |
| `play-d` | Stop and remove Podman Play Kube pods | `podman play kube rendered.yaml --down` |
| `helm-d` | Build Helm chart dependencies | `helm dependency build deploy/helm/` |
| `helm-l` | Lint the Helm chart | `helm lint deploy/helm/` |
| `helm-t` | Render templates to `rendered.yaml` | `helm template lab-headlamp deploy/helm/ > rendered.yaml` |
| `helm-i` | Install/upgrade the chart into the `headlamp` namespace | `helm upgrade --install lab-headlamp deploy/helm/ --namespace headlamp --create-namespace` |
| `helm-u` | Uninstall the chart from the `headlamp` namespace | `helm uninstall lab-headlamp --namespace headlamp` |
| `trivy-config` | Scan `deploy/` for IaC misconfigurations | `trivy config --severity CRITICAL,HIGH --exit-code 1 deploy` |
| `trivy-fs` | Scan the repository filesystem with Trivy | `trivy fs .` |

---

## Conventional Commits & Releases

Commits follow [Conventional Commits](https://www.conventionalcommits.org/):
- `feat:` -> minor release
- `fix:` -> patch release
- `feat!:` -> major release
- `chore:`, `docs:`, `ci:`, `refactor:` -> no release bump

Merging to `main` triggers `release.yml`, which bumps `deploy/helm/Chart.yaml`, tags the release, and publishes the OCI Helm chart to GHCR.

## Support

If you find this project useful, consider supporting my work on [Ko-fi](https://ko-fi.com/joeckr):

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/joeckr)

## License

See [LICENSE](LICENSE) for details.
