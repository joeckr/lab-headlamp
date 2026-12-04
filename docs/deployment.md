# Deployment Methods

This repository keeps [`deploy/helm/`](../deploy/helm/) as the **single source of truth** for the Headlamp Kubernetes deployment, alongside a root [`compose.yml`](../compose.yml) for fast local iteration.

## Overview

| Method | Path | Target Environment |
|---|---|---|
| **Podman / Docker Compose** | [`compose.yml`](../compose.yml) | Local workstation / container runtime (`http://localhost:4466`) |
| **Helm Chart** | [`deploy/helm/`](../deploy/helm/) | Kubernetes clusters (PSS `restricted`, Traefik Gateway API, Longhorn PVC, Zitadel OIDC) |

---

## 1. Local Container (`compose.yml`)

Use [`compose.yml`](../compose.yml) for rapid local prototyping without a cluster:

```sh
# Start Headlamp in detached mode
mise run compose

# Follow logs
mise run logs

# Verify HTTP response
curl -I http://localhost:4466/

# Stop and remove container
mise run down
```

---

## 2. Kubernetes Prerequisites

### Restricted Namespace

Ensure the target namespace enforces the `restricted` Pod Security Standard:

```sh
kubectl create namespace headlamp
kubectl label namespace headlamp \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=latest
```

### Zitadel OIDC Application & Action

In your **Zitadel Console** (`https://zitadel.joeckr.dev`), inside your main Organization:

1. **Create a Project** (e.g., `Kubernetes` / `Infrastructure`):
   - Under **General** (project settings), enable **Assert Roles on Authentication** (required so Zitadel loads project grants during login).
   - Under **Roles**, define your Kubernetes RBAC roles (e.g., `headlamp-view`, `headlamp-edit`, `headlamp-admin`).
   - Under **Role Assignments**, assign the appropriate role(s) to your user(s).
2. **Create a `groupsClaim` Action** (flattens Zitadel's nested `urn:zitadel:iam:org:project:roles` map into a standard `groups` array for `kube-apiserver`):
   - Go to **Actions** → **Scripts** → **+ New**, name it `groupsClaim`:
     ```javascript
     function groupsClaim(ctx, api) {
       if (ctx.v1.user.grants === undefined || ctx.v1.user.grants.count == 0) {
         return;
       }
       let grants = [];
       ctx.v1.user.grants.grants.forEach(claim => {
         claim.roles.forEach(role => {
           grants.push(role);
         });
       });
       api.v1.claims.setClaim('groups', grants);
     }
     ```
   - Switch **Flow Type** to **Complement Token**, and attach `groupsClaim` to **Pre Userinfo creation** and **Pre access token creation**.
3. **Create the Headlamp Application** inside that Project:
   - **Application Type**: `Web`
   - **Authentication Method**: `PKCE` (no client secret needed; matches `oidc.usePKCE: true`), or `Basic`/`POST` if you prefer a client secret.
   - **Redirect URI**: `https://headlamp.joeckr.dev/oidc-callback`
   - **Post Logout Redirect URI**: `https://headlamp.joeckr.dev`
   - **Token Settings**: enable **User Info inside ID Token** and **User roles inside ID Token**.
4. **Kubernetes API Server Structured Authentication (`KubeAuthenticationConfig`)**:
   - Configure your Talos control plane (`KubeAuthenticationConfig`) to trust your Zitadel issuer and map `sub` + `groups` with the `oidc:` prefix (preserving anonymous health probes):
     ```yaml
     apiVersion: v1alpha1
     kind: KubeAuthenticationConfig
     configuration:
       anonymous:
         enabled: true
         conditions:
           - path: /livez
           - path: /readyz
           - path: /healthz
       jwt:
         - issuer:
             url: https://<your-zitadel-domain>
             audiences:
               - "<ZITADEL_CLIENT_ID>"
           claimMappings:
             username:
               claim: sub
               prefix: "oidc:"
             groups:
               claim: groups
               prefix: "oidc:"
     ```

### Traefik Gateway & Cloudflare Tunnel

1. **Traefik Gateway**: Confirm your Traefik `Gateway` resource exists (default: `traefik-gateway` in namespace `gateway`, listener `web`) and its listener `allowedRoutes.namespaces.from` permits routes from the `headlamp` namespace (`All` or matching `Selector`).
2. **Cloudflare Tunnel**: Add a public hostname route in your Cloudflare Tunnel pointing `headlamp.joeckr.dev` to your Traefik Gateway service.
3. **Cloudflare WAF / Bot Protection**: Headlamp and `kube-apiserver` make server-to-server HTTPS calls to Zitadel (`/oauth/v2/token`, `/oauth/v2/keys`, `/.well-known/openid-configuration`). In Cloudflare for your Zitadel hostname, add a **Custom Skip Rule** for `starts_with(http.request.uri.path, "/oauth/v2/") or starts_with(http.request.uri.path, "/.well-known/")` (and disable free-tier **Bot Fight Mode** under **Security → Settings** if it challenges backend requests).
4. Because `oidc.callbackURL` is explicitly set to `https://headlamp.joeckr.dev/oidc-callback`, Headlamp will always send the HTTPS callback URI to Zitadel even when TLS is terminated at Cloudflare/Traefik.

### Longhorn StorageClass

Ensure the `longhorn` `StorageClass` is installed (or override `persistence.storageClassName`). Because Longhorn `ReadWriteOnce` volumes cannot attach to two pods simultaneously, the `Deployment` automatically uses `strategy.type: Recreate` when `persistence.enabled: true`.

---

## 3. Installing with Helm (`deploy/helm/`, Without Committing Secrets)

Never commit Zitadel OIDC credentials to this repository. Choose one of the three patterns below at install time:

### Option A: Pass Secrets via `--set` Flags

```sh
helm upgrade --install lab-headlamp deploy/helm/ \
  --namespace headlamp \
  --create-namespace \
  --set oidc.issuerURL="https://auth.joeckr.dev" \
  --set oidc.clientID="<ZITADEL_CLIENT_ID>" \
  --set oidc.clientSecret="<ZITADEL_CLIENT_SECRET>"
```

*(Omit `--set oidc.clientSecret=...` if using a PKCE public client in Zitadel.)*

### Option B: Use an Untracked `values.local.yaml`

`values.local.yaml` is listed in `.gitignore`. Create it locally:

```yaml
oidc:
  issuerURL: "https://auth.joeckr.dev"
  clientID: "<ZITADEL_CLIENT_ID>"
  clientSecret: "<ZITADEL_CLIENT_SECRET>"

# Optional: grant a Zitadel OIDC group cluster-admin access
rbac:
  oidcBindings:
    - name: headlamp-oidc-admins
      clusterRoleName: cluster-admin
      subjects:
        - kind: Group
          name: "oidc:k8s-admins"
```

Then install:

```sh
helm upgrade --install lab-headlamp deploy/helm/ \
  --namespace headlamp \
  --create-namespace \
  -f values.local.yaml
```

### Option C: Use a Pre-Existing Kubernetes Secret

Create the secret out-of-band (or via External Secrets Operator / SOPS):

```sh
kubectl -n headlamp create secret generic headlamp-oidc \
  --from-literal=clientID="<ZITADEL_CLIENT_ID>" \
  --from-literal=clientSecret="<ZITADEL_CLIENT_SECRET>"
```

Then install referencing it:

```sh
helm upgrade --install lab-headlamp deploy/helm/ \
  --namespace headlamp \
  --create-namespace \
  --set oidc.issuerURL="https://auth.joeckr.dev" \
  --set oidc.existingSecret="headlamp-oidc"
```

See [`docs/gitops.md`](gitops.md) for reconciling Headlamp via Flux CD with External Secrets Operator.
