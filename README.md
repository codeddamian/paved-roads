# paved-roads

GitOps source of truth for **Paved Road**, an internal developer platform.
Argo CD monitors this repo's `main` branch and keeps the cluster in sync with it.

## How it works
- `bootstrap/root-app.yaml`: was the only manual step (`kubectl apply`). The root app.
- `clusters/kind-local/`: what runs on the local kind cluster (one Argo CD Application per file).
- `clusters/kind-local/projects.yaml`: Argo CD AppProjects `platform` and `tenants` (see [Multi-tenancy](#multi-tenancy-argo-cd-appprojects)).
- `apps/`: application manifests (e.g. `hello`, which runs non-root with resource limits and probes).
- `platform/gateway/`: the shared entry point (Gateway API with Envoy Gateway; see [Traffic](#traffic-gateway-api-with-envoy-gateway)).
- `platform/cert-manager/`: the certificate issuers, our private CA (see [HTTPS](#https-cert-manager-with-a-private-ca)).
- `main` is protected: every change goes through a pull request; no force-push or deletion.
- Every commit is checked locally first (see [Commit checks](#commit-checks-pre-commit)).

## Commit checks (pre-commit)
`main` is deployed automatically, so mistakes are cheapest to catch **before** they are committed. [pre-commit](https://pre-commit.com/) runs these checks on every `git commit` ([`.pre-commit-config.yaml`](.pre-commit-config.yaml)); if one fails, the commit is stopped.

| Check | Protects against | Example it stops |
|---|---|---|
| `gitleaks` | **Leaked secrets** (this repo is public) | an AWS access key or API token in a file |
| `detect-private-key` | **Leaked private keys** | an SSH or TLS private key |
| `kubeconform` | **Invalid Kubernetes objects**, validated against the official schemas plus CRD schemas (Gateway API, Argo CD, Envoy Gateway) | `contianers:` instead of `containers:` |
| `yamllint` ([rules](.yamllint.yaml)) | Badly formatted YAML, duplicate keys | the same key twice (YAML silently keeps the last one) |
| `check-yaml` | Files that aren't valid YAML | a tab or an unclosed quote |
| `check-merge-conflict` | Unresolved merge conflicts | leftover `<<<<<<<` markers |
| `check-added-large-files` | Files over 1 MB | an accidental video or archive |
| `trailing-whitespace`, `end-of-file-fixer` | Noisy diffs (these fix the file automatically) | spaces at line ends, missing final newline |

Tested: a deliberate `contianers` typo and a fake AWS key were both blocked. Set-up per clone: `pip3 install --user pre-commit`, then `pre-commit install`; run everything by hand with `pre-commit run --all-files`. Local hooks can be skipped with `--no-verify`, so the same checks will also run in CI as a required status check (Phase 5).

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

## Traffic: Gateway API with Envoy Gateway
Apps inside the cluster are reachable from outside through the [Gateway API](https://gateway-api.sigs.k8s.io/), the successor to Ingress (retired in 2026). [Envoy Gateway](https://gateway.envoyproxy.io/) implements it. The platform team owns the entry point; application teams only describe their own routes.

| Object | Owner | Purpose | File |
|---|---|---|---|
| `GatewayClass` `envoy` | Platform | Gateway class is run by Envoy Gateway | [`platform/gateway/gatewayclass.yaml`](platform/gateway/gatewayclass.yaml) |
| `Gateway` `shared` | Platform | Listens on port 80 (HTTP) and 443 (HTTPS, certificate from cert-manager); accepts routes only from namespaces labelled `paved-road/tenant` | [`platform/gateway/gateway.yaml`](platform/gateway/gateway.yaml) |
| `HTTPRoute` `hello` | Team | `hello.localhost` → Service `hello` | [`apps/hello/httproute.yaml`](apps/hello/httproute.yaml) |

- **Installed by Argo CD:** the Helm chart `gateway-helm` v1.10.1 (OCI, pinned) in project `platform` ([`clusters/kind-local/envoy-gateway.yaml`](clusters/kind-local/envoy-gateway.yaml)). Its CRDs are larger than the 256 KB client-side apply limit, so the app uses `ServerSideApply=true`.
- **Ordering:** the Gateway objects are a separate app in sync wave `1` with retries ([`clusters/kind-local/gateway-config.yaml`](clusters/kind-local/gateway-config.yaml)), because Argo CD doesn't wait for a child app's CRDs to exist before moving on.
- **On kind:** [`platform/gateway/envoyproxy.yaml`](platform/gateway/envoyproxy.yaml) pins the Envoy pod to the control-plane node and binds `hostPort` 80/443, which kind maps to the Mac's `localhost`. Request path: `browser → localhost:80 → kind node → Envoy → Service hello → pods`. On EKS the same Gateway and HTTPRoutes sit behind an AWS load balancer instead.

### Proof: `http://hello.localhost` works
```console
$ curl -s -o /dev/null -w "%{http_code}\n" http://hello.localhost/
200
$ curl -s -o /dev/null -w "%{http_code}\n" http://localhost/     # no route for this hostname
404
```

![hello.localhost in the browser](docs/images/gateway-hello-browser.png)

### Proof: a team can't create its own entry point
**Why this test exists.** The shared Gateway is the cluster's front door, and the platform team is responsible for it: which ports are open, which certificates are used, and who may attach routes. If any team could create its own `Gateway`, it could open a new way into the cluster that bypasses those rules. On AWS, each Gateway would also create another paid load balancer that nobody planned for. So the rule is: **teams write `HTTPRoute`s on the shared Gateway; only the platform creates Gateways.** It is enforced in the `tenants` AppProject, which blacklists the `Gateway` kind.

A rule in a config file only counts once it has been tested. So I played the part of a team that tries to get around it:

1. On a throwaway branch (never merged into `main`), I wrote a Gateway called `sneaky-door` for the team namespace `hello`.
2. I created a temporary Argo CD Application with the **same permissions as a real team** (project `tenants`) and pointed it at that branch.
3. Argo CD refused to deploy it. It retried several times and was refused every time, and no Gateway was created in the cluster.
4. I deleted the test Application and the branch afterwards, so nothing from the test is left behind.

The screenshots below are the evidence.

Argo CD's answer, *"resource gateway.networking.k8s.io:Gateway is not permitted in project tenants"*:

![Gateway escape test: kubectl output](docs/images/gateway-escape-test-terminal.png)

`gateway-escape-test` stays `Missing` / `OutOfSync` / `Sync failed`, while the platform apps that own the real Gateway are `Healthy` / `Synced`:

![Gateway escape test: Argo CD application list](docs/images/gateway-escape-test-app-list.png)

The Gateway was never created (`kubectl get gateway -n hello` → `No resources found`):

![Gateway escape test: Argo CD error detail](docs/images/gateway-escape-test-error.png)

## HTTPS: cert-manager with a private CA
**The problem.** After the Gateway, `hello.localhost` worked, but over plain HTTP: anything between the browser and the cluster could read or change the traffic. HTTPS needs certificates, and certificates expire. Issuing and renewing them by hand is how teams end up with a 2 a.m. outage ("the cert expired") or private keys passed around in chat and Git.

**The decision.** Make HTTPS a platform feature, not a team chore. [cert-manager](https://cert-manager.io/) issues, stores and renews every certificate automatically. The platform owns the issuers; teams never see a private key.

**How it's built.**

| Piece | What it does | File |
|---|---|---|
| cert-manager | Helm chart `v1.21.4` from `charts.jetstack.io` (pinned; the brand-new `v1.22.0` was 2 days old), project `platform`, Gateway API support on, CRDs installed by the chart and kept if the app is deleted | [`clusters/kind-local/cert-manager.yaml`](clusters/kind-local/cert-manager.yaml) |
| `selfsigned` ClusterIssuer | Used once, to create our own certificate authority | [`platform/cert-manager/selfsigned-issuer.yaml`](platform/cert-manager/selfsigned-issuer.yaml) |
| CA certificate "Paved Road Local CA" | Our private CA (1 year, renewed automatically) | [`platform/cert-manager/ca-certificate.yaml`](platform/cert-manager/ca-certificate.yaml) |
| `paved-road-ca` ClusterIssuer | The issuer every certificate comes from | [`platform/cert-manager/ca-issuer.yaml`](platform/cert-manager/ca-issuer.yaml) |
| Issuers app | Sync wave `1` with retries, so the issuers wait until cert-manager's webhook is ready | [`clusters/kind-local/cert-manager-config.yaml`](clusters/kind-local/cert-manager-config.yaml) |
| Gateway `shared` | New `https` listener on 443 for `hello.localhost` (TLS terminated at the Gateway, same tenants-only rule as port 80) + one annotation: `cert-manager.io/cluster-issuer: paved-road-ca` | [`platform/gateway/gateway.yaml`](platform/gateway/gateway.yaml) |

That one annotation is the self-service part: cert-manager reads the Gateway's HTTPS listeners and creates the certificate for each hostname by itself. The `hello` team changed one line (its route no longer pins itself to the HTTP listener, so it is served on both ports) and never touched a certificate.

**Security choices.**
- Private keys live only in Kubernetes Secrets created by cert-manager; nothing secret is in Git (pre-commit runs `detect-private-key` and `gitleaks` on every commit).
- The local CA is deliberately **not** added to the Mac's trust store: anyone with cluster access could otherwise mint certificates the Mac trusts. Tests pass the CA explicitly instead (`curl --cacert`).
- Same design on EKS: only the issuer changes, to Let's Encrypt with the DNS-01 challenge through Route 53.

### Proof: certificates issued and HTTPS verified
Both apps are installed by Argo CD in project `platform` and are `Healthy` / `Synced`:

![cert-manager apps in Argo CD](docs/images/cert-manager-argocd-apps.png)

Both issuers are ready, and cert-manager created both certificates (the CA and `hello-localhost-tls` for the Gateway) by itself:

![ClusterIssuers and Certificates READY True](docs/images/cert-manager-issuers-certificates.png)

The certificate the Gateway serves for `hello.localhost` is signed by "Paved Road Local CA" and valid for 90 days (20 Dec 2026 → 20 Mar 2027). cert-manager renews it about 30 days before it expires:

![Served certificate: issuer and validity](docs/images/cert-manager-served-certificate.png)

`curl` verifies the certificate against our CA (no `-k`) and gets `HTTPS 200`. Without the CA, curl refuses the connection, as it should for an unknown signer:

![curl over HTTPS returns 200](docs/images/cert-manager-https-curl.png)

## Project status
| Phase | Topic | Status |
|---|---|---|
| 3 | GitOps bootstrap with Argo CD (app-of-apps, self-heal, AppProjects) | Done on kind |
| 4 | Core platform add-ons: Gateway API (Envoy Gateway), cert-manager (HTTPS) | Done on kind |
| 4 | Core platform add-ons: External Secrets | Next |
| 5+ | Sample services + CI, policy, observability, progressive delivery, Backstage | Planned |

## Decisions
See [docs/adr](docs/adr).
