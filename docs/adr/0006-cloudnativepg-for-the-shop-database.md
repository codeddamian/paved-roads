# ADR-0006: Run the shop's database on CloudNativePG, with synchronous replication and save-before-charge
Status: Accepted   Date: 2026-12-24

## Context
orders kept orders in a Python dict, so every restart or rollout wiped them. The shop needs a real database that:
survives a pod or node failure without losing confirmed orders; keeps its password out of Git (ADR-0005); is
encrypted between app and database; is declared in Git and run by Argo CD like everything else; and works on kind
now and on EKS later. orders also charged the customer *before* saving the order, so a crash in between left money
taken for an order nobody remembered.

## Decision
**Database: the CloudNativePG operator** (Helm chart 0.30.0 = operator 1.31.0, Argo CD `platform` project) and one
`Cluster` resource, `shop-db`, in `team-shop` (`apps/shop/postgres.yaml`):
- `instances: 2`: a primary and a streaming replica on different nodes. The operator fails over automatically
  (default `failoverDelay: 0`) and moves the `cnpg.io/instanceRole: primary` label, so the `shop-db-rw` Service always
  points at the current primary.
- PostgreSQL **18.4 pinned by digest** (the chart's default is 19.0, a brand-new major).
- **Synchronous replication** `method: any, number: 1`. Postgres runs with `synchronous_standby_names = ANY 1`, so a
  commit returns only when the replica also has it. `dataDurability: preferred`: if the replica is down, the primary
  keeps accepting writes on its own.
- Database `shop` owned by `shop`, created by `initdb` from the `shop-db-app` Secret that ESO copies from the vault.
  The password never touches Git.
- TLS from CloudNativePG's own CA. The client uses `PGSSLMODE=require`, and the server refuses plain-text logins with
  `pg_hba: hostnossl all all all reject` (added after the security check found the server accepted them).

**App (paved-roads-services, orders):**
- Driver `psycopg[binary]` 3.3.11 + `psycopg-pool` 3.3.4. Connection details come only from libpq's `PG*` environment
  variables (`PGHOST=shop-db-rw`, user and password from `secretKeyRef`), so no connection string with a password
  is built or logged.
- The pool **tests each connection before use** (`check=ConnectionPool.check_connection`), with 3–5 s timeouts. After
  a failover, dead connections to the old primary are dropped instead of failing requests.
- **Save before charge:** the order is written as `pending`, then payments is called, then the status is updated
  to `approved`/`declined`/`failed`.
- **Readiness checks the database, liveness doesn't:** `/readyz` runs `SELECT 1` (probe timeout 3 s), so a pod
  without a database stops getting traffic. `/healthz` never touches the database, so a failover can't cause a restart storm.
- Schema: `CREATE TABLE IF NOT EXISTS orders` at start-up; `amount numeric(12,2) CHECK (amount > 0)`.
- CI runs the same tests against memory **and** a throwaway Postgres 18.4 service container (pinned by digest);
  `pytest -rs` shows any skipped test.

## Alternatives considered
- **Managed database (Amazon RDS / Aurora):** the right default on AWS (backups, patching and Multi-AZ handled for
  us), but not available on kind and it costs money from day one. Still the likely choice for production on EKS;
  the app only needs `PG*` variables, so switching later is a config change.
- **Plain StatefulSet or a generic Helm chart:** runs Postgres, but failover, promotion, replica rebuild, TLS and
  backups would all be ours to script. An operator encodes that operational knowledge.
- **Other operators (Zalando postgres-operator, Crunchy PGO):** mature too. CloudNativePG was chosen because it is a
  CNCF project, needs no Patroni or etcd (it uses the Kubernetes API for leader election), and is declarative
  enough to fit GitOps cleanly.
- **Asynchronous replication (the default):** faster writes, but a failover can lose the last few confirmed orders.
  Rejected: a `201` must mean the order is safe.
- **`dataDurability: required`:** never accept a write unless the replica has it, so orders stop entirely while the
  replica is down. Rejected for now: one replica is a single point of failure for writes. Revisit with 3 instances.
- **An ORM (SQLAlchemy) and Alembic migrations:** standard for bigger services. Too much for one table today;
  Alembic is the next step when the schema first changes.
- **Charge first, save after (the old code):** simpler, but it can lose a paid order. Rejected.

## Consequences
- **Good, proven on kind:**
  - Two kill-the-primary tests under continuous HTTPS orders: **823 orders, 0 errors, 0 lost** (every `201` found in
    the database), a new primary in about 3 s, the longest customer pause about 4 s, and the replica rebuilt in
    about 11 s (README "Resilience check").
  - Orders survive app restarts.
  - Traffic is encrypted with TLS 1.3 / AES-256-GCM (README "Security check").
  - Everything, the database included, is declared in Git and reviewed by PR.
- **Bad / not done yet:**
  - **No backups yet.** Replication protects against a dead pod, not against `DROP TABLE` or a lost cluster.
    Next: CloudNativePG backups (Barman to S3 or a volume-snapshot plugin) with a restore drill (Phase 11).
  - Storage is kind's `local-path` (bound to one node); on EKS it becomes EBS gp3 with instances spread across availability zones.
  - `preferred` durability means a window where only one copy exists while the replica is down.
  - The client uses `require`, not `verify-full`: it encrypts but doesn't check it is talking to the real server.
    Next: mount the `shop-db-ca` certificate.
  - A synchronous commit is slower than an asynchronous one (an extra network round trip per write). Fine at this scale.
  - No database metrics or alerts yet (CloudNativePG `PodMonitor` in Phase 7).
  - The table is created by the app at start-up; there are no versioned migrations yet.
  - One more operator to upgrade: the chart and image are pinned, and the CRDs need Server-Side Apply.
