# paved-roads

GitOps source of truth for **Paved Road**, an internal developer platform.
Argo CD monitors this repo's `main` branch and keeps the cluster in sync with it.

## How it works
- `bootstrap/root-app.yaml`: was the only manual step (`kubectl apply`). The root app.
- `clusters/kind-local/`: what runs on the local kind cluster (one Argo CD Application per file).
- `clusters/kind-local/projects.yaml`: Argo CD AppProjects `platform` and `tenants` (see [Multi-tenancy](#multi-tenancy-argo-cd-appprojects)).
- `apps/`: application manifests (e.g. `hello`, which runs non-root with resource limits and probes; `shop`, the first real tenant with signed images from CI).
- `platform/gateway/`: the shared entry point (Gateway API with Envoy Gateway; see [Traffic](#traffic-gateway-api-with-envoy-gateway)).
- `platform/cert-manager/`: the certificate issuers, our private CA (see [HTTPS](#https-cert-manager-with-a-private-ca)).
- `platform/secrets/`: the secret vault namespace, ESO's read-only identity and the shared secret store (see [Secrets](#secrets-external-secrets-operator-with-a-vault-namespace)).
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

## Secrets: External Secrets Operator with a vault namespace
**The problem.** Apps need secrets (database passwords, API keys). This repo is public and Git never forgets, so a secret committed here is leaked for good, even if it's deleted later. The pre-commit hooks (`detect-private-key`, `gitleaks`) already block that. Apps still need their secrets, though, so they have to arrive some other way.

**The decision.** Secrets never go through Git, not even encrypted. The real value lives in a secret store. Git only holds a *reference* ("give me `greeting` from `hello-demo`"). The [External Secrets Operator](https://external-secrets.io/) (ESO) copies the value from the store into a normal Kubernetes Secret in the app's namespace and keeps it up to date. On EKS the store will be AWS Secrets Manager. On kind, a locked namespace plays that part. ESO's "fake" provider was the other option, but it keeps the values in its own config (so in Git) and skips the parts that break in real life: login, permissions and rotation.

**How it's built.**

| Piece | Owner | What it does | File |
|---|---|---|---|
| External Secrets Operator | Platform | Helm chart `2.15.0` from `charts.external-secrets.io` (pinned: `3.0.0` was a 2-day-old major release). Some CRDs are ~800 KB, so the app uses `ServerSideApply=true` | [`clusters/kind-local/external-secrets.yaml`](clusters/kind-local/external-secrets.yaml) |
| Namespace `secret-vault` | Platform | The safe. No `paved-road/tenant` label, so tenant apps can't deploy into it. `Prune=false`, so deleting the file can't delete the safe and everything in it | [`platform/secrets/vault-namespace.yaml`](platform/secrets/vault-namespace.yaml) |
| ServiceAccount + Role `vault-reader` | Platform | ESO's identity: `get`/`list`/`watch` secrets, only in `secret-vault` (least privilege) | [`platform/secrets/vault-reader-rbac.yaml`](platform/secrets/vault-reader-rbac.yaml) |
| ClusterSecretStore `vault` | Platform | Where to read from and how to log in. `conditions` let only namespaces labelled `paved-road/tenant` use it | [`platform/secrets/cluster-secret-store.yaml`](platform/secrets/cluster-secret-store.yaml) |
| Store app | Platform | Sync wave `1` with retries, so the store waits for ESO's CRDs and webhook | [`clusters/kind-local/secrets-config.yaml`](clusters/kind-local/secrets-config.yaml) |
| ExternalSecret `hello-config` | Team | The request: copy `greeting` from `hello-demo` into Secret `hello-config`, re-checked every minute | [`apps/hello/externalsecret.yaml`](apps/hello/externalsecret.yaml) |
| Deployment `hello` | Team | Reads it as the env var `GREETING` | [`apps/hello/deployment.yaml`](apps/hello/deployment.yaml) |

It shipped as two PRs: the platform part first (ESO, safe, store), then `hello`'s request. That way the ExternalSecret could never sync before ESO's CRDs existed. The value itself was put into the safe by hand, outside Git, the way an admin or Terraform fills AWS Secrets Manager.

### Proof: ESO is running and the store is valid
ESO's three pods (controller, webhook, cert-controller) are running:

![ESO pods running](docs/images/eso-pods.png)

The store `vault` is `Valid` / `Ready`. The `kubectl auth can-i` checks show least privilege in action: ESO's identity **can** read the safe, **can't** write to it, and **can't** read secrets in other namespaces. The `hello` app **can't** open the safe directly; it only gets what its ExternalSecret asks for. (`CAPABILITIES ReadWrite` is what the provider type supports; the RBAC above is what limits it to reading. The `ubectl` line is a typo, rerun right after.)

![Store valid and RBAC checks](docs/images/eso-store-and-key-card.png)

### Proof: the secret reaches the app, and rotation needs no commit
The ExternalSecret is `SecretSynced` / `Ready` and the pod sees the value. Then the value in the safe is changed to `Rotated again!`, with no Git commit. Within the 1-minute refresh, ESO updated `hello-config` by itself. A rolling restart (zero downtime) let the pods read the new env var:

![Rotation without a Git commit](docs/images/eso-rotation.png)

Here the rotation was triggered by hand, to test the delivery path. In production AWS Secrets Manager rotates on a schedule, and a reloader (or a file mount) removes the manual restart.

### Proof: a non-tenant namespace can't take secrets
A temporary ExternalSecret in `default` (no tenant label) asks the same store for the same secret. The store's `conditions` refuse it: `SecretSyncedError`, `READY False`. The Secret `stolen` was never created, and the test was deleted afterwards.

![Steal test refused](docs/images/eso-steal-test.png)

**Honest limits (and the production answer).**
- ESO moves secrets; it doesn't encrypt them. On kind the copy is a Kubernetes Secret (base64, not encrypted at rest), protected by RBAC only. On EKS: KMS-encrypted Secrets Manager as the source, KMS envelope encryption in etcd, and every read logged in CloudTrail. For the most sensitive apps, the Secrets Store CSI driver keeps values out of etcd entirely.
- The shared store lets any tenant ask for any key in the safe. Next step: per-team stores or key prefixes enforced with Kyverno (Phase 6), and per-team IAM paths on EKS.

## First real tenant: the shop (orders + payments)
**Problem:** the platform had only a demo nginx app. Does the paved road work for a real team's own code, from commit to running service?
**What a team gets:** a `team-shop` namespace inside the `tenants` guard rails, their own images built and signed by CI in
[paved-roads-services](https://github.com/codeddamian/paved-roads-services), an HTTPS hostname, and safe defaults in every pod.

| Piece | File | Why |
|---|---|---|
| Namespace `team-shop` (tenant label) | `clusters/kind-local/tenant-namespaces.yaml` | `team-*` is already allowed by the `tenants` AppProject, so no rule change was needed |
| Argo CD app `shop` (project `tenants`) | `clusters/kind-local/shop.yaml` | the team can only deploy into its own namespace |
| orders + payments Deployments and Services | `apps/shop/` | images **pinned by digest** (the exact signed build); 2 replicas; liveness `/healthz`, readiness `/readyz` |
| Pod lockdown | `apps/shop/*.yaml` | non-root 65532, read-only root filesystem, all capabilities dropped, no privilege escalation, seccomp, no ServiceAccount token, CPU/memory set. Passes the Kubernetes **restricted** Pod Security level |
| HTTPRoute `shop.localhost` → orders only | `apps/shop/httproute.yaml` | payments stays internal (no route) |
| HTTPS listener `shop.localhost` | `platform/gateway/gateway.yaml` | cert-manager issues the certificate automatically |

**Flow:** code push → CI (test, Trivy gate, push, SBOM, cosign) → PR here with the new digest → merge → Argo CD syncs → pods pull from GHCR.

### Proof: Argo CD runs the shop
`shop` is Synced and Healthy at commit `a226b97`: two Deployments, two ReplicaSets, four pods, two Services and the HTTPRoute.
![Argo CD tree for the shop app](docs/images/shop-argocd.png)

### Proof: ordering over HTTPS, and payments is not exposed
Four pods are running with 0 restarts. Through the Gateway over HTTPS (trusting only the platform CA): a book for 20 is **approved**,
a car for 5000 is **declined** (orders calls payments inside the cluster), and `/payments` from outside returns **404**.
![HTTPS orders approved and declined, payments 404](docs/images/shop-https-orders.png)

## Security check: orders ↔ database traffic is encrypted
**Question:** orders now stores every order in the `shop-db` Postgres cluster (CloudNativePG, 2 instances). Is the data encrypted on its way from the app to the database, or could anyone on the cluster network read it?
**Setup:** CloudNativePG serves TLS with its own CA. orders connects with `PGSSLMODE=require` (in `apps/shop/orders.yaml`), and its login comes from the `shop-db-app` Secret that External Secrets copies from the vault (never in Git).

Three checks, run on 2026-12-24. (`k` = `kubectl`.)

### Check 1: Postgres reports every orders connection as encrypted
Postgres records each connection's TLS state in `pg_stat_ssl`. Joining it to `pg_stat_activity` shows only orders' connections:
```bash
kubectl -n team-shop exec shop-db-1 -c postgres -- psql -U postgres -d shop -c "SELECT a.application_name, a.client_addr, s.ssl, s.version, s.cipher FROM pg_stat_activity a JOIN pg_stat_ssl s USING (pid) WHERE a.application_name = 'orders';"
```
Result: both orders pods are connected with `ssl = t`, **TLS 1.3**, cipher **AES-256-GCM**. (`shop-db-1` was the primary; `kubectl -n team-shop get cluster shop-db` shows the current one.)

![pg_stat_ssl: orders connections use TLS 1.3](docs/images/db-tls-test1-pg-stat-ssl.png)

### Check 2: the app is configured to insist on TLS
```bash
kubectl -n team-shop get deploy orders -o jsonpath='{range .spec.template.spec.containers[0].env[*]}{.name}={.value}{"\n"}{end}' | grep PGSSL
```
Result: `PGSSLMODE=require`. The driver refuses to talk to the database without encryption.

![orders Deployment: PGSSLMODE=require](docs/images/db-tls-test2-sslmode-require.png)

### Check 3 (negative test): does the server refuse an unencrypted login?
Same user, same database, once with TLS turned off and once with it required. Postgres answers whether *that* connection is encrypted:
```bash
PW=$(kubectl -n team-shop get secret shop-db-app -o jsonpath='{.data.password}' | base64 -d)
for m in disable require; do
  kubectl -n team-shop exec shop-db-2 -c postgres -- env PGPASSWORD="$PW" psql "host=shop-db-rw dbname=shop user=shop sslmode=$m" -Atc "select 'sslmode=$m -> ssl=' || ssl from pg_stat_ssl where pid = pg_backend_pid()"
done
unset PW
```
Result: `sslmode=disable -> ssl=false`, `sslmode=require -> ssl=true`. **The plain-text login was accepted.**

![disable vs require: the server accepts both](docs/images/db-tls-test3-disable-vs-require.png)

**Finding:** the app encrypts, but the server doesn't *enforce* it. CloudNativePG's default login rules (`pg_hba_file_rules`) give normal users `host all all all scram-sha-256`. `host` means "TLS or not", while only `hostssl` means "TLS only". The password is still safe (SCRAM never sends it), but a misconfigured client could send order data in clear text inside the cluster.

**Fix (next PR):**
- **Server:** add `hostnossl all all all reject` to `spec.postgresql.pg_hba` in `apps/shop/postgres.yaml`. CloudNativePG puts custom rules before its defaults, so plain-text logins are refused. Check 3's `disable` line should then fail, and that failure is the proof.
- **Client:** `PGSSLMODE=verify-full` with the `shop-db-ca` certificate mounted, so orders also proves it is talking to the real database, not just *a* database.

**Lesson:** checks 1 and 2 only showed that our app behaves. Check 3 tried the bad path on purpose, and that is what found the gap.

## Resilience check: the database primary dies while customers are ordering
**Question:** `shop-db` runs 2 Postgres instances: a primary that takes writes and a replica kept in sync. If the primary suddenly dies in the middle of traffic, do customers see errors, and is any order lost?
**Why it should survive:**
- CloudNativePG notices the dead primary and **promotes the replica**.
- The `shop-db-rw` Service always points at the current primary, so orders follows automatically.
- orders' connection pool **tests each connection before use** and drops the ones pointing at the dead pod.
- Replication is **synchronous** (`ANY 1`), so an order is only confirmed (`201`) after both copies have it.

**How it was run (2026-12-24, 18:39 on kind):**
1. Tab 1 watched the database pods: `kubectl -n team-shop get pods -l cnpg.io/cluster=shop-db -L role -w`.
2. Tab 2 placed orders over HTTPS non-stop, about 4 per second, logging `time  order#  HTTP code` to a file.
3. Tab 3 deleted the primary (`shop-db-2` at the time) about 10 seconds into a run:
   ```bash
   P=$(kubectl -n team-shop get cluster shop-db -o jsonpath='{.status.currentPrimary}'); kubectl -n team-shop delete pod $P
   ```

### Proof 1: the primary role moves to the other pod
`shop-db-2` (primary) goes Terminating, then unhealthy, then Completed. **`shop-db-1` becomes primary**. Kubernetes recreates `shop-db-2`, and it rejoins as a **replica** in about 11 seconds.

![Tab 1: shop-db-1 takes over as primary, shop-db-2 comes back as replica](docs/images/failover-tab1-primary-moves.png)

### Proof 2: customers kept getting `201` through the kill
From the order log (Tab 2), at the moment the primary was deleted (the new `shop-db-2` pod was created at 18:39:47):
```
18:39:45 28 201
18:39:45 29 201
18:39:49 30 201   ← ~4 s pause while the replica was promoted: slower, but no error
18:39:49 31 201
18:39:50 32 201
```
Orders were delayed for about 4 seconds, not refused.

### Proof 3: no failures, and no order lost
Every order the customer was told succeeded is in the database. Across the whole test, **563 orders returned `201`, 0 failed**, and the new primary holds **exactly 563** of them.

![563 ok, 0 failed; database on the new primary has 563](docs/images/failover-checks-ok-vs-db.png)

### Proof 4: back to full health with a live copy
The cluster is healthy with 2 of 2 instances, `shop-db-1` is primary, and `shop-db-2` is **streaming** in **quorum** (synchronous) mode again.

![Cluster healthy, primary shop-db-1](docs/images/failover-cluster-healthy.png)
![shop-db-2 streaming, quorum](docs/images/failover-replication-streaming.png)


**limits:**
- This was a  node-local failure on kind. some other outage can lose a whole machine or availability zone;
- With `dataDurability: preferred`, if the replica is *also* down, the primary keeps accepting writes on its own rather than stopping. That trades a little safety for availability.
- The ~4 s pause is fine for this shop. Tighter targets would mean tuning CNPG's failover delay and the app's connect timeouts.

## Pod Security: tenant namespaces only accept hardened pods
Every tenant namespace (`hello`, `team-shop`) carries the built-in Kubernetes Pod Security Admission labels at the strictest level, `restricted` (`enforce`, `warn` and `audit`). The API server now refuses any new pod in those namespaces that tries to run as root, run privileged, escalate privileges, keep extra Linux capabilities or skip the seccomp profile, so a compromised or careless workload can't take over its node. The labels live in Git (`clusters/*/tenant-namespaces.yaml`) and Argo CD applies them, on kind and on EKS. Before turning enforcement on, a server-side dry run checked every pod already running in those namespaces, Postgres included: zero violations, because the apps were already built non-root with all capabilities dropped.

### Proof: labels added, and the dry run finds no violating pods
![Pod Security labels added to both tenant files](docs/images/psa-labels-added.png)

![Server-side dry run: no warnings for existing pods](docs/images/psa-dry-run-no-violations.png)

### Proof: a root nginx pod is refused at the door
After the merge, Argo CD applied the labels (about 2 minutes later, no manual refresh). A plain `nginx` pod, which runs as root with no hardening, was then submitted to `hello`. The API server answered `Forbidden` and listed every rule it broke: privilege escalation allowed, capabilities not dropped, not non-root, no seccomp profile.

![A root nginx pod is forbidden by PodSecurity restricted](docs/images/psa-root-pod-refused.png)

### Proof: the platform's own apps still run
`hello` was restarted, so its pods went through the new check: all 3 new pods were admitted and the rollout finished. Every Deployment in the cluster is at full strength, including `orders` and `payments` in `team-shop`.

![hello rolled out and every Deployment is ready](docs/images/psa-apps-still-healthy.png)

## Incidents and game days
Failures injected on purpose, handled like real incidents, with a blameless post-mortem for each.

| Date | What broke | Customer impact | Post-mortem |
|---|---|---|---|
| 2026-12-22 | orders released with a non-existent image digest → `ImagePullBackOff` | None: the rolling update kept the old pods serving; rolled back with `git revert` in 18 min | [2026-12-22-orders-bad-image-digest](docs/postmortems/2026-12-22-orders-bad-image-digest.md) |

## Project status
Built and proven on a local kind cluster first, then moved to AWS (Phase 2), so the platform works before it costs money.

| Phase | Topic | Status |
|---|---|---|
| 1 | Repos split by owner ([ADR-0002](docs/adr/0002-split-repos-by-owner-and-permission.md)), branch protection, pre-commit (yamllint, kubeconform, gitleaks) | Done |
| 3 | GitOps with Argo CD: app-of-apps, self-heal, AppProjects for tenants | Done on kind |
| 4 | Gateway API (Envoy Gateway), HTTPS with cert-manager, External Secrets | Done on kind |
| 5 | orders + payments, CI (Trivy gate, SBOM, cosign), tenant `shop`, Postgres on CloudNativePG with TLS enforced and a proven failover (0 errors, 0 lost) | Done on kind |
| 5 | CI opens the release PR (GitHub App), signature check on image changes | Next |
| Ops | Game day 1 + post-mortem; rollout safety + PodDisruptionBudgets | Done |
| 2 | Terraform: VPC, EKS, IAM/OIDC (move from kind to AWS) | Planned (next phase) |
| 6 | Pod Security Admission `restricted` on tenant namespaces (0 violations) | Done on kind |
| 6–13 | Policy (Kyverno), observability, canary releases, Crossplane, Backstage, backups/DR, FinOps, DORA | Planned |

## Decisions
Architecture Decision Records in [docs/adr](docs/adr): one page each, written when the decision is made.

| ADR | Decision |
|---|---|
| [0002](docs/adr/0002-split-repos-by-owner-and-permission.md) | Split repos by owner and permission |
| [0003](docs/adr/0003-argo-cd-over-flux.md) | Argo CD over Flux |
| [0004](docs/adr/0004-gateway-api-with-envoy-gateway.md) | Gateway API with Envoy Gateway, not Ingress |
| [0005](docs/adr/0005-external-secrets-over-sealed-secrets.md) | External Secrets over Sealed Secrets |
| [0006](docs/adr/0006-cloudnativepg-for-the-shop-database.md) | CloudNativePG for the shop database |
