# ADR-0005: Use External Secrets Operator (not Sealed Secrets) for application secrets
Status: Accepted   Date: 2026-12-21

## Context
Apps need secrets (database passwords, API keys). This GitOps repo is public, and Git keeps history forever,
so a secret committed here is leaked for good. pre-commit already blocks secrets (`detect-private-key`, `gitleaks`).
Secrets must still reach the pods, rotate without a code change, and only reach the teams that should have them.
The same design has to work on the local kind cluster now and on EKS later.

## Decision
Use the External Secrets Operator (Helm chart 2.15.0, installed by Argo CD in the `platform` project).
The value lives in a secret store; Git only holds an ExternalSecret that references it. The platform owns one
ClusterSecretStore `vault` whose `conditions` allow only namespaces labelled `paved-road/tenant`. ESO reads the store
with a read-only ServiceAccount (`get/list/watch` secrets in one namespace). On kind the store is a locked
`secret-vault` namespace (chosen over ESO's fake provider, which keeps values in its own config). On EKS it becomes
AWS Secrets Manager through IRSA / Pod Identity; teams' ExternalSecrets don't change.

## Alternatives considered
- **Sealed Secrets**: encrypted secrets committed to Git, decrypted by an in-cluster controller. Simple and Git-native,
  but the ciphertext stays in Git forever, every rotation is a new commit, the sealing key is tied to one cluster
  (backup and restore of that key become critical), and there is no audit of who read a secret.
- **SOPS (+ KMS)**: encrypted files in Git, decrypted at deploy time. Same "lives in Git" trade-off, and Argo CD needs a
  decryption plugin.
- **HashiCorp Vault (+ CSI driver or agent)**: strongest feature set, but running Vault (HA, unsealing, backups) is a
  platform of its own; too much for this stage. ESO can use Vault as a store later if needed.
- **Plain Kubernetes Secrets in Git**: base64 is encoding, not encryption. Rejected.

## Consequences
- Good: no secret values in Git, not even encrypted; rotation needs no commit (proven: a changed value reached the app's
  Secret within the 1-minute refresh); least-privilege access, verified with `kubectl auth can-i`; a non-tenant namespace
  is refused by the store (steal test: `SecretSyncedError`, nothing created); one tool for AWS, GCP, Azure and Vault.
- Bad: ESO still creates Kubernetes Secrets, so on kind they are only base64 in etcd and protected by RBAC alone
  (EKS: KMS envelope encryption, CloudTrail audit; Secrets Store CSI driver for the most sensitive apps);
  env vars need a pod restart to pick up a new value (Reloader or a file mount fixes it);
  the shared store lets any tenant request any key (per-team stores or Kyverno policy in Phase 6, IAM paths on EKS);
  ESO is one more component to upgrade (chart pinned, CRDs need Server-Side Apply).
