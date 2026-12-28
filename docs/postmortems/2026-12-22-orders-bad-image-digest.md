# Post-mortem: orders release with a non-existent image digest

| | |
|---|---|
| Date | 2026-12-22 (game-day drill 1, failure injected on purpose) |
| Service | `orders` in `team-shop` |
| Severity | SEV-3: failed release, no customer impact |
| Duration | 18 min 25 s with a broken release live (13:41:28 → 13:59:53 UTC) |
| Customer impact | None. Orders kept returning `201` the whole time (client loop, one request every 2 s) |
| Status | Resolved by rollback (`git revert`). Action items 1, 2, 3, 6 done; 4, 5, 7 open |

## Summary
A release PR changed the `orders` image to a digest that doesn't exist in GHCR (one character wrong: `db79ce06…` instead of `db79cd06…`).
Argo CD applied it. Kubernetes started one new pod, which could never pull its image (`ImagePullBackOff`).
Because the new pod never became **Ready**, the rolling update never removed the two old pods, so customers kept being served by the previous version.
The release was rolled back with a revert PR 18 minutes later.

## Timeline (UTC)
| Time | Event | Source |
|---|---|---|
| 13:39:34 | PR #12 "Release orders" opened with the wrong digest | GitHub |
| 13:40:08 | PR #12 merged (34 s after opening; no review and no automated check of the image) | GitHub |
| 13:41:28 | Argo CD synced `fe65278` (80 s after merge: polling interval) | Argo CD history |
| 13:41:28 | Deployment created ReplicaSet `orders-658bc447bd`, scaled 0 → 1 | Event `ScalingReplicaSet` |
| 13:41:29 | First pull failure: `rpc error: code = NotFound … failed to resolve reference` → `ErrImagePull` | Event `Failed` |
| 13:41–13:56 | kubelet retried 64 times with growing back-off (`ImagePullBackOff`). The 2 old pods stayed `Running`; orders answered `201` throughout | Events, client loop |
| ~13:51:28 | Rollout passes `progressDeadlineSeconds` (600 s); Deployment condition becomes `ProgressDeadlineExceeded` and Argo CD reports the app **Degraded** (expected from config; not captured on screen) | Deployment spec |
| 13:5x | On-call (me) noticed by looking at pods/Argo CD manually: **no alert fired** | Notes |
| 13:58:32 | Revert PR #13 opened (`git revert -m 1` of the merge commit) | GitHub |
| 13:58:36 | PR #13 merged | GitHub |
| 13:59:53 | Argo CD synced `7aeaa9e`; bad ReplicaSet scaled 1 → 0; app Synced/Healthy | Event, Argo CD history |

## Impact
- Customers: none. 0 failed orders observed.
- Team: the release was blocked for 18 minutes; a real fix would have been delayed by the same amount.
- Hidden risk: see "Where we got lucky".

## Detection
Manual: nobody was alerted. The only signals were `kubectl get pods`, Events, and Argo CD's app status.
Time to detect is unknown and depended on someone looking. **This is the biggest gap.**

## Root cause
1. **Why did the new pod fail?** The image digest didn't exist in the registry (`NotFound`).
2. **Why was a wrong digest deployed?** It was edited by hand in the release PR.
3. **Why wasn't it caught before merge?** `paved-roads` has no required CI check that the image exists or is signed; pre-commit (kubeconform) only checks that the YAML is valid, and a digest with one wrong character is still valid YAML.
4. **Why could it merge in 34 s?** Branch protection requires a PR but 0 approvals and no status checks on this repo.
5. **Why was there no alert?** There is no monitoring or alerting yet (Phase 7).

## Why customers were not affected
- The Deployment uses a **RollingUpdate**: Kubernetes adds new pods first and removes old ones only after the new ones pass their **readiness probe**.
- With `replicas: 2`, `maxSurge: 25%` rounds **up** to 1 extra pod and `maxUnavailable: 25%` rounds **down** to 0, so no old pod could be removed until a new one was Ready.
  The new pod was never Ready, so the rollout simply stalled with the old version serving.
- Having 2 replicas alone would not have saved us: with `strategy: Recreate`, both old pods would have been deleted first, causing a full outage.

## Where we got lucky
`maxUnavailable` was 0 **only because of rounding**. With 4 replicas, 25% = 1, so Kubernetes would have removed one old pod at once and we would have lost 25% of capacity during a failed release.
The protection should be explicit, not an accident of the replica count.

## Evidence (screenshots from the drill)
All captured live on the kind cluster during and right after the drill.

**1. The new pod can't start; the old ones keep serving.** One pod from the new ReplicaSet `orders-658bc447bd` is `0/1 ImagePullBackOff`; the two `7cb65d6f9c` pods are still `1/1 Running`. `describe` shows the wrong digest (`db79ce06…`) and `Reason: ImagePullBackOff`.

![kubectl get pods and describe: one pod in ImagePullBackOff, two old pods Running](../images/drill1-imagepullbackoff.png)

**2. The exact error and the stuck rollout.** The new ReplicaSet wants 1 pod and has 0 ready. Events show `NotFound … failed to resolve reference … not found`, then `ErrImagePull` → `BackOff` → `ImagePullBackOff`. `rollout status` stays at "1 out of 2 new replicas have been updated" and times out: the rolling update is stalled, not finished.

![kubectl get rs, events with NotFound, and rollout status timing out](../images/drill1-events-notfound.png)

**3. Argo CD's view.** The `orders` Deployment is at `rev:2`. Its new ReplicaSet has one pod with a red heart (`imagepullbackoff`, `0/1`), while both `rev:1` pods and the `payments` pods are healthy. The health filter counts **Degraded 1** and **Progressing 1**.

![Argo CD application tree for shop with one degraded orders pod](../images/drill1-argocd-degraded.png)

**4. Rollback, the GitOps way.** `git log` shows the bad merge `fe65278` (PR #12). It was undone with `git revert --no-edit -m 1 HEAD` on a new branch. `-m 1` is needed because it is a merge commit: it means "keep the main-branch side". A push typo (`evert-bad-release`) was caught and fixed on the next line.

![git log, git revert -m 1 of the merge commit, push of the revert branch](../images/drill1-rollback.png)

**5. Revert PR merged; Argo CD takes over.** PR #13 was created and merged, and `main` fast-forwarded `fe65278..7aeaa9e` (one line changed in `apps/shop/orders.yaml`). For about a minute after the merge (`13:58:48`), the bad pod is still there, 17 min old. Argo CD hadn't synced yet: it polls Git, so this delay is action item 7.

![revert PR #13 merged, main fast-forwarded, bad pod still present before sync](../images/drill1-revert-merged.png)

**6. Recovered.** Only the two original `orders` pods and the two `payments` pods remain, all `Running`. The bad ReplicaSet was scaled to 0 and the Deployment moved to revision 3, which uses the original template.

![kubectl get pods after recovery: four pods Running](../images/drill1-recovered.png)

**7. The customer's view.** A client loop sent one order every ~2 s to `https://shop.localhost/orders` and printed the time and HTTP status. Every response was `201 Created`. This capture is the tail of the loop (14:08–14:09); no non-`201` was seen at any point in the run, including the 18 broken minutes.

![client loop printing 201 for every order](../images/drill1-customer-loop.png)

**8. After the fix: the same mistake can no longer merge (2026-12-27).** A test PR (#26) repeated the drill's one-character digest typo. The required `verify-images` check looked the image up and verified its signature, failed after 13 s ("does not exist or is not signed by our CI"), and GitHub blocked the merge. The PR was closed without merging.

![PR #26: required verify-images check failed, merge blocked](../images/drill1-proof-verify-images-blocked.png)

**9. After the fix: digests are no longer typed by hand (2026-12-28).** On every push to `main`, CI in `paved-roads-services` now opens the release PR itself, as the GitHub App `paved-roads-release-bot` (Contents + Pull requests, installed on this repo only, 1-hour tokens). It writes the exact digest it just pushed and signed. The first runs opened #28 (orders) and #29 (payments). Both passed the required `verify-images` check and were merged, and Argo CD rolled out exactly those digests (Git = cluster, 2/2 pods each). Merging the bot's PR is the release approval.

## What went well
- The rolling update and readiness probe contained the failure (zero customer impact).
- GitOps made the cause obvious (`git log`) and the rollback a normal reviewed change (`git revert`), applied by Argo CD in about 80 s.
- Events gave a precise error (`NotFound … failed to resolve reference`).

## What went badly
- No automated check stopped a non-existent image at PR time.
- No alert: detection relied on a human looking.
- Argo CD only polls every ~3 min, adding delay to both the bad release and the rollback.

## Action items
| # | Action | Type | When |
|---|---|---|---|
| 1 | Make the rollout safety explicit: `strategy.rollingUpdate: {maxSurge: 1, maxUnavailable: 0}` + a PodDisruptionBudget for orders and payments | Prevent impact | ✅ Done 2026-12-22 (PR #14) |
| 2 | Stop hand-typing digests: CI in `paved-roads-services` opens the release PR with the digest it just pushed and signed | Prevent | ✅ Done 2026-12-28 (paved-roads-services PR #5; first bot releases: PRs #28, #29, see evidence 9) |
| 3 | Required PR check in `paved-roads`: every `image:` must exist in the registry and pass `cosign verify` for our workflow | Prevent | ✅ Done 2026-12-27 (PR #25, required check; proven by PR #26, see evidence 8) |
| 4 | Admission policy: Kyverno `verifyImages` rejects pods whose image isn't signed by our CI | Prevent | Phase 6 |
| 5 | Alerts that page: pods waiting in `ErrImagePull`/`ImagePullBackOff` > 5 min; Deployment `Progressing=False` (`ProgressDeadlineExceeded`); Argo CD Notifications when an app turns **Degraded** | Detect | Phase 7 |
| 6 | Lower `progressDeadlineSeconds` to 180 s so a stuck rollout is flagged in 3 min instead of 10 | Detect | ✅ Done 2026-12-27 (PR #25, live on orders + payments) |
| 7 | GitHub → Argo CD webhook so syncs (and rollbacks) start in seconds instead of up to 3 min | Recover faster | Phase 7/EKS |

Implementation order: **1 → 3 → 2**. Item 1 is the cheapest. Item 3 is a safety net that also checks the PRs item 2 will open. Item 2 needs a new identity.
