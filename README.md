# paved-roads

GitOps source of truth for **Paved Road**, an internal developer platform.
Argo CD monitors this repo's `main` branch and keeps the cluster in sync with it.

## How it works
- `bootstrap/root-app.yaml`: was the only manual step (`kubectl apply`). The root app.
- `clusters/kind-local/`: what runs on the local kind cluster (one Argo CD Application per file).
- `clusters/kind-local/projects.yaml`: Argo CD AppProjects `platform` and `tenants` (see [Multi-tenancy](#multi-tenancy-argo-cd-appprojects)).
- `apps/`: application manifests (e.g. `hello`, which runs non-root with resource limits and probes).
- `main` is protected: every change goes through a pull request; no force-push or deletion.

## Proof: drift is repaired automatically
Scaling `hello` to 0 by the admin  hand, Argo CD's self-heal restores the 3 replicas defined in git within secs:

![Drift test](docs/images/drift-test.png)

## Multi-tenancy: Argo CD AppProjects
The cluster is designed to be shared by several teams, so each team's apps must be fenced in. Argo CD's built-in `default` project allows any repo, any destination and any kind of resource, so workloads now run in one of two projects ([`clusters/kind-local/projects.yaml`](clusters/kind-local/projects.yaml)). Only the bootstrap app `root` stays in `default`: it creates these projects, so it can't depend on them.

| Project | Who | May deploy to | May create |
|---|---|---|---|
| `platform` | Platform components | Any namespace | Anything, including cluster-wide resources |
| `tenants` | Application teams (e.g. `hello`) | Only `hello` and `team-*` namespaces | Namespaced resources only. No ClusterRoles, Namespaces or CRDs, and no editing of their own ResourceQuota, LimitRange or NetworkPolicy |

- Tenant namespaces are created by the platform ([`clusters/kind-local/tenant-namespaces.yaml`](clusters/kind-local/tenant-namespaces.yaml)) with `Prune=false`, so a namespace and everything in it can never be deleted by accident. Apps no longer use `CreateNamespace=true`.
- Both projects use sync wave `-1`, so they exist before any app that uses them.

### Proof: a tenant app can't escape its namespace
Negative test: a temporary Application in project `tenants` aimed at `kube-system`. Argo CD rejects it **before anything is deployed** (`InvalidSpecError`, "do not match any of the allowed destinations in project 'tenants'"):

![Escape test: kubectl output](docs/images/appprojects-escape-test-terminal.png)

In the Argo CD UI, `escape-test` stays `Unknown` while `hello` (also in `tenants`, in its own namespace) is `Healthy` / `Synced`:

![Escape test: Argo CD application list](docs/images/appprojects-escape-test-app-list.png)

The app shows the error and has no resources. Nothing reached `kube-system`:

![Escape test: Argo CD error detail](docs/images/appprojects-escape-test-error.png)

Next layers (Phase 6): RBAC, ResourceQuota/LimitRange, NetworkPolicy and Kyverno admission policies.

## Project status
| Phase | Topic | Status |
|---|---|---|
| 3 | GitOps bootstrap with Argo CD (app-of-apps, self-heal, AppProjects) | Done on kind |
| 4 | Core platform add-ons (Gateway API, cert-manager, External Secrets) | Next |
| 5+ | Sample services + CI, policy, observability, progressive delivery, Backstage | Planned |

## Decisions
See [docs/adr](docs/adr).
