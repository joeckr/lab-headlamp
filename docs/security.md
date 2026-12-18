# Security & Hardened Architecture

This chart is hardened to run out of the box in namespaces enforcing the Kubernetes **Pod Security Admission (PSA)** `restricted` profile, with least-privilege RBAC and zero secrets committed to Git.

---

## Hardened Container Standards (Kubernetes PSS `restricted`)

| Security Dimension | Restricted PSS Requirement | Implementation in This Chart |
|---|---|---|
| **Non-Root Execution** | `runAsNonRoot: true`, UID > 0 | `runAsNonRoot: true`, `runAsUser: 100`, `runAsGroup: 101`, `fsGroup: 101`, `fsGroupChangePolicy: OnRootMismatch` |
| **Capabilities** | Must drop `ALL` capabilities | `capabilities.drop: ["ALL"]` |
| **Privilege Escalation** | `allowPrivilegeEscalation: false` | Enforced on the Headlamp container |
| **Read-Only Root FS** | Immutable container filesystem | `readOnlyRootFilesystem: true` with `emptyDir` mounts at `/tmp` and `/home/headlamp/.config` |
| **Seccomp Profile** | `RuntimeDefault` or `Localhost` | `seccompProfile: { type: RuntimeDefault }` |
| **Unprivileged Port** | Container port > 1024 | Listens on TCP port `4466` |
| **Least-Privilege RBAC** | No default cluster-admin on pod SA | `rbac.serviceAccountBinding.create: false` by default; API calls use the logged-in user's OIDC token |
| **Secret Hygiene** | No secrets in Git | OIDC credentials injected from Kubernetes `Secret` via env vars (`HEADLAMP_CONFIG_OIDC_CLIENT_ID`, `HEADLAMP_CONFIG_OIDC_CLIENT_SECRET`) |
| **IaC Misconfig Scanning** | Static policy checks in CI & hooks | `trivy config --severity CRITICAL,HIGH --exit-code 1 deploy` |

> [!NOTE]
> `serviceAccount.automountServiceAccountToken` is `true` because Headlamp's `-in-cluster` mode reads the cluster CA certificate and API server endpoint from `/var/run/secrets/kubernetes.io/serviceaccount`. Because no `ClusterRoleBinding` is attached to the ServiceAccount by default, the pod itself has no cluster privileges — Kubernetes API authorization is evaluated per-user via Zitadel OIDC tokens.

---

## Local Environment & Podman Setup

The local [`compose.yml`](../compose.yml) mirrors the Kubernetes hardening profile (`read_only: true`, `no-new-privileges:true`, `cap_drop: [ALL]`, `tmpfs` for `/tmp` and `/home/headlamp/.config`).

To ensure containerized applications and Helm charts tested locally run cleanly when deployed to hardened Kubernetes environments, this repository is designed to be used alongside the Podman configuration in [joeckr/dotfiles](https://github.com/joeckr/dotfiles) (`~/.config/containers/containers.conf`):

| Security Rule | Podman Configuration | Description |
|---|---|---|
| **Random UID (`MustRunAsRange`)** | `userns = "auto"` | Allocates dynamic subordinate UID/GID ranges from `/etc/subuid` and `/etc/subgid`. Containers run unprivileged without mapping host root. |
| **Drop Capabilities** | `default_capabilities = ["NET_BIND_SERVICE"]` | Drops standard root capabilities and permits only `NET_BIND_SERVICE`. |
| **Disallow Privileged** | `privileged = false` | Disallows privileged container execution by default. |
| **Seccomp Profile** | `seccomp_profile = "/usr/share/containers/seccomp.json"` | Enforces the runtime default seccomp profile (`RuntimeDefault`). |
| **Namespace Isolation** | `cgroupns`, `ipcns`, `pidns`, `utsns = "private"` | Enforces private container namespaces. |
