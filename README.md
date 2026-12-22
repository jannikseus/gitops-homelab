# gitops-homelab

GitOps repository for my homelab Kubernetes cluster.

This repo is the source of truth for:
- Argo CD control-plane objects
- platform infrastructure running in the cluster
- application workloads

Argo CD continuously reconciles the cluster to the state defined here.

---

## Repository layout

```text
apps/
  <env>/
    <app>/
      ...

argocd/
  argocd.yaml
  projects/
    platform-project.yaml
  apps.yaml
  cert-manager.yaml
  cert-manager-config.yaml
  argo-rollouts.yaml
  namespaces.yaml

bootstrap/
  root-application.yaml

infra/
  <env>/
    argocd/
      values.yaml
    argo-rollouts/
      ...
    cert-manager/
      ...
    cert-manager-config/
      ...
    namespaces/
      ...
```

## Structure and responsibilities

### `bootstrap/`
Contains the initial manual bootstrap manifest.

- `root-application.yaml` is the only manifest applied manually with `kubectl`
- after that, Argo CD manages the rest

### `argocd/`
Contains Argo CD control-plane resources.

This includes:
- `AppProject`
- `ApplicationSet`
- standalone `Application` resources for infra components

`root` points to this directory.

### `apps/`
Contains workload applications.

Convention:

apps/<environment>/<application>

Examples:
- apps/prod/whoami
- apps/dev/whoami

These are generated into Argo CD `Application`s by the `ApplicationSet` in `argocd/apps.yaml`.

### `infra/`
Contains platform and cluster-level components.

Convention:

infra/<environment>/<component>

Examples:
- infra/prod/cert-manager
- infra/prod/argo-rollouts
- infra/prod/namespaces

Infra components are managed as explicit Argo CD `Application`s, not through the `apps` `ApplicationSet`.

---

## GitOps model

The reconciliation flow is:

Git → Argo CD root app → Argo CD Applications / ApplicationSets #→ cluster

### Control plane
Managed in `argocd/`:
- projects
- appsets
- infra app definitions

### Workloads
Managed in `apps/`

### Infrastructure
Managed in `infra/`

---

## Naming conventions

### Application folders
apps/<env>/<app>

### Infrastructure folders
infra/<env>/<component>

### Generated Argo CD application names

The `apps` `ApplicationSet` generates application names using:

<app>-<env>

Examples:
- whoami-prod
- whoami-dev

---

## Namespace strategy

Namespaces are managed centrally under:

infra/<env>/namespaces

Applications should not normally create or own their own namespaces.

This keeps namespace ownership explicit and avoids conflicts between apps.

---

## Environment model

The repository is structured to support multiple environments.

Current convention:

- prod
- dev (future)

Example:

apps/prod/whoami
apps/dev/whoami

---

## Argo CD design decisions

### Root app

`bootstrap/root-application.yaml` creates the `root` Argo CD application.

`root` points to:

argocd/

This ensures Argo CD manages its own configuration declaratively.

### AppProject

`argocd/projects/platform-project.yaml` defines:
- allowed repositories
- allowed destinations
- resource permissions

### ApplicationSet

`argocd/apps.yaml` generates applications from the `apps/` structure.

### Standalone infra apps

Infrastructure like cert-manager and Argo Rollouts are managed as separate Argo CD `Application`s.

This avoids ownership conflicts and keeps infra separate from workloads.

### Argo CD

Argo CD is installed and managed through the self-managed `argocd` Helm `Application`:

- `argocd/argocd.yaml`
- `infra/prod/argocd/values.yaml`
- chart: `argo-cd`
- chart version: `9.4.0`
- Argo CD image: `v3.6.4`

The initial Argo CD installation may require one manual bootstrap. After the `root`
application is installed, subsequent Argo CD upgrades are reconciled declaratively.

The Redis and repository-server workloads use explicit replica counts and
service accounts. Chart-wide `additionalLabels` and component `podLabels` must
not be used: they can add immutable labels to Deployment and StatefulSet
selectors during upgrades.

```yaml
repoServer:
  replicas: 1
  serviceAccount:
    create: true
    name: argocd-repo-server

redis:
  enabled: true
  replicas: 1
  serviceAccount:
    create: true
    name: argocd-redis

redisSecretInit:
  enabled: true
  serviceAccount:
    create: true
    name: argocd-redis
```

The `argocd` Application uses `ServerSideApply=true`. This avoids oversized
client-side patch annotations on Argo CD CRDs and is the preferred sync mode
for a self-managed control plane.

#### Repo-server troubleshooting

```bash
kubectl get pods -n argocd -l app.kubernetes.io/name=argocd-repo-server
kubectl get endpoints argocd-repo-server -n argocd
kubectl get endpointslices -n argocd -l kubernetes.io/service-name=argocd-repo-server
kubectl logs -n argocd deployment/argocd-repo-server --tail=100
```

A ready repo-server pod must be selected by `argocd-repo-server` and produce an
EndpointSlice containing port `8081`. The deprecated `kubectl get endpoints`
output is only a compatibility view; use EndpointSlice for diagnostics.

#### Redis troubleshooting

```bash
kubectl get pods -n argocd -l app.kubernetes.io/name=argocd-redis
kubectl logs -n argocd deployment/argocd-redis -c secret-init --tail=100
```

The Redis init container must run as `argocd-redis`, not `default`. After a chart
upgrade, refresh the `argocd` Application instead of manually scaling old
ReplicaSets:

```bash
kubectl annotate application argocd -n argocd argocd.argoproj.io/refresh=hard --overwrite
kubectl rollout status statefulset/argocd-application-controller -n argocd --timeout=5m
kubectl rollout status deployment/argocd-repo-server -n argocd --timeout=5m
kubectl rollout status deployment/argocd-redis -n argocd --timeout=5m
```


---

## Certificates and TLS

cert-manager is split into:

### Controller
argocd/cert-manager.yaml
infra/<env>/cert-manager/

### Configuration
argocd/cert-manager-config.yaml
infra/<env>/cert-manager-config/

This separates lifecycle from configuration.

---

## Vendored upstream manifests

Some components vendor upstream manifests (e.g. Argo Rollouts).

Guidelines:
- pin versions
- document upgrades
- avoid using `latest`

---

## Operational rules

- Make changes in Git first
- Avoid manual cluster edits unless necessary
- Ensure each resource has a single owner
- Use `prune: false` when adopting existing resources

---

## Workflow

1. Change manifests
2. Commit and push
3. Argo CD syncs automatically
4. Verify via UI or `kubectl`

### LOTTErie

LOTTErie is deployed by the root-managed Application in `argocd/lotterie.yaml`; its Image Updater watches the `latest` image tag and writes each new digest to `apps/prod/lotterie/kustomization.yaml`. The `apps` ApplicationSet's broad directory exclusion is intentional and is not needed for this app.

Publish a new `vX.Y.Z` Git tag in the Lotterie repository to run its release workflow. The workflow pushes both that version tag and `latest`; make the GHCR package public, or configure an image pull secret. The Image Updater then writes the resolved immutable digest back to Git and Argo CD rolls out that image.

Ensure `lotterie.jannikseus.tech` resolves to the cluster and the default StorageClass can provision a persistent volume.

LOTTErie uses one replica and the `Recreate` strategy to avoid concurrent SQLite writers. Its PVC has Argo CD prune and deletion protection; take regular SQLite-consistent backups separately and verify restores. A known game ID grants read and write access to that game.

---

## Useful commands

### Dashboards via a local Kubernetes tunnel

#### Argo CD

Forward the Argo CD API server from the cluster to your local machine:

```bash
kubectl port-forward -n argocd service/argocd-server 8080:443
```

Open `https://localhost:8080`. The browser will show a certificate warning when the
self-signed or cluster-managed certificate is not trusted locally.

The initial admin password can be read with:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 --decode && echo
```

If the forward runs on a remote host or k3s host, create an SSH tunnel before
opening the URL:

```bash
ssh -L 8080:localhost:8080 <user>@<k3s-host>
```

Keep the `kubectl port-forward` command running on the remote host or in an
SSH session on that host.

#### Argo Rollouts

Install the Argo Rollouts `kubectl` plugin once, then start the dashboard from
the local machine or a host with access to the cluster:

```bash
kubectl argo rollouts dashboard
```

Open `http://localhost:3100/rollouts`. This dashboard is provided by the
`kubectl argo rollouts` plugin; it is not exposed by the controller installation
in this repository.

### Applications
```bash
kubectl get applications -n argocd
kubectl get applicationsets -n argocd
```

### Inspect
`kubectl describe application <name> -n argocd`

### Refresh
`kubectl annotate application <name> -n argocd argocd.argoproj.io/refresh=hard --overwrite`

---

## Bootstrap

 `kubectl apply -f bootstrap/root-application.yaml`

---

## Goals

- fully GitOps-managed cluster
- clean separation of apps and infra
- reproducible state
- scalable multi-environment structure

---

## Future improvements

- monitoring/logging stack
- secret management
- backup strategy
- multi-environment setup
- advanced rollout strategies

#### Argo CD rollout validation

After changing the Argo CD chart or values, validate locally before refreshing the cluster:

```bash
helm template argocd argo/argo-cd --version 9.4.0 \
  --namespace argocd \
  --values infra/prod/argocd/values.yaml > /tmp/argocd-rendered.yaml
```

Check the rendered repo-server and Redis workloads for the expected replicas and service accounts:

```bash
kubectl get deployment argocd-repo-server argocd-redis -n argocd
kubectl get pods -n argocd -l app.kubernetes.io/name=argocd-repo-server
kubectl get pods -n argocd -l app.kubernetes.io/name=argocd-redis
kubectl get endpointslice -n argocd -l kubernetes.io/service-name=argocd-repo-server
```

Do not patch or scale these resources for a routine rollout. Patches are reset by Helm
and by Argo CD self-healing. A Redis pod must use `argocd-redis`, and the repo-server
pod must produce an EndpointSlice for `8081`.

If a chart upgrade creates stale ReplicaSets, refresh the `argocd` Application and
confirm that only the Helm-rendered ReplicaSet generation remains desired. Manually
editing the cluster should only be used to restore a broken control plane, followed
by the GitOps values correction immediately afterward.
