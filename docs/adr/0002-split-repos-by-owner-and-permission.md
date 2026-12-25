# ADR-0002: Split the platform into repos by owner and permission (GitOps config, service code, infrastructure)
Status: Accepted   Date: 2026-12-24 (records decisions made 2026-12-13 and 2026-12-21)

## Context
The platform has three kinds of change, and they differ in who makes them, how often, and what they can break:
- **Cluster config** (platform add-ons, tenants, which image each service runs). Reviewed by the platform team.
  Argo CD applies it to the cluster, so a bad change here can affect every team.
- **Service code** (orders, payments: Python, Dockerfiles, tests, CI). Changed many times a day by app teams.
  It should produce signed images, not touch the cluster.
- **Cloud infrastructure** (VPC, EKS, IAM, state bucket, from Phase 2). Changed rarely, and it has the biggest
  blast radius: a mistake can take down the network or open IAM.

Putting all of it in one repo means every CI job and every contributor gets the same reach. The question is where to
draw the lines so that each automation has only the access it needs.

## Decision
One repo per owner and permission boundary:

| Repo | Holds | Who changes it | What automation can do |
|---|---|---|---|
| `paved-roads` (GitOps, local folder `paved-road-gitops`) | `bootstrap/` root app, `clusters/kind-local/` Applications and AppProjects, `platform/` add-on config, `apps/<team>/` manifests, ADRs, post-mortems | platform team; app teams by PR into their own `apps/` folder | **Argo CD only reads it** (pull). No CI has cluster credentials. |
| `paved-roads-services` | service code, golden-path Dockerfiles, tests, the CI workflow | app teams | CI builds, scans (Trivy gate), writes an SBOM, signs (cosign keyless) and pushes to GHCR. Its `GITHUB_TOKEN` can't write to `paved-roads`. |
| `paved-road-infra` (Phase 2, not created yet) | Terraform for VPC, EKS, IAM/OIDC, remote state | platform team | `terraform plan` on PRs, `apply` only from `main` with a short-lived AWS role (OIDC), never from the GitOps or services CI |

Rules that make the split real:
- **Images cross the boundary only by digest, through a PR.** A release is a reviewed commit in `paved-roads` that
  pins `image@sha256:…`, the exact build CI signed. Today the digest is copied by hand; next, CI opens that PR with a
  narrowly scoped GitHub App (drill 1, action item 2).
- **Argo CD trusts an allowlist of sources** (`sourceRepos` in each AppProject). The `tenants` project can only deploy
  from `paved-roads` into tenant namespaces (`hello`, `team-*`).
- **Every repo is PR-only:** `main` is protected and force-pushes are blocked. `paved-roads-services` requires its
  4 CI checks; `paved-roads` runs pre-commit (yamllint, kubeconform, gitleaks).
- A fourth repo for self-service templates (Backstage, Phase 10) will be added when that phase starts, not before.

## Alternatives considered
- **Monorepo (everything in one repo):** atomic changes across code and config, one place to search, simpler to
  start. Rejected: the CI that builds images would sit next to cluster config and, later, Terraform. Path filters and
  CODEOWNERS reduce the risk but don't give hard permission walls, and every pipeline triggers on every change.
  guard rails.
- **One repo per service (`svc-orders`, `svc-payments`):** the long-term shape once Backstage creates services. Not
  yet: two tiny services in one repo keep CI and reviews simple. Split them when a second team owns one of them.
## Consequences
- **Good:**
  - Least privilege by design: the services CI can publish images but can't deploy them. Argo CD can deploy but holds no
    write access to Git. Terraform credentials will live only in the infra pipeline.
  - Deployments leave an audit trail: every release is a reviewed PR with the signed digest. Rollback is a `git revert`
    (proven in drill 1: recovered in 18 min with no customer impact).
  - Each repo's CI runs only on its own changes.
- **Bad:**
  - A release is two steps in two repos (merge the code, then a digest PR). Hand-copying the digest is error-prone,
    which drill 1 simulated. Automating that PR (GitHub App) is the fix.
  - Cross-repo changes aren't atomic: a new env var needs a code PR, then a config PR, in that order.
  - More repos to protect, pin and keep consistent (branch protection, pre-commit, Renovate later).
