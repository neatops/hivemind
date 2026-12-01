# Standby and failover across sites (proposal)

This document is a proposal from an operator. **Nothing in it is delivered in
1.7.0.** It records what binds a 1.7.0 deployment to one host, what a second
site would need, and two tiers of change that would let an operator survive
the loss of that host: a cold standby anchored on the bucket, then an
active/passive pair over a shared PostgreSQL authority. It asks questions
where only the maintainers can answer.

Statements about 1.7.0 are of two kinds, and each is marked. **Run** means the
behaviour was reproduced on the 1.7.0 image (see [Evidence](#evidence)).
**Read** means it was read in the 1.7.0 source and not executed. Durations are
observations on one small deployment, not a service level.

The deployment considered throughout uses `STORAGE_BACKEND=s3` on a provider
that applies `If-Match` and `If-None-Match` on PUT and DELETE, the SQLite
authority store, authentication on and Project Mesh off.

## What this does not claim

- No multi-writer operation. Both tiers keep exactly one serving Core and one
  worker per deployment.
- No change to the rule that the bucket is dedicated to one installation.
- No availability for LONG memory beyond what it has today: Graph Memory,
  Neo4j and Qdrant hold derived state that the second site rebuilds by
  re-ingestion.
- No replacement for the complete recovery point of
  [Back up and restore](product/operate/backup-restore.md), nor for the
  coherent capture the [roadmap](product/releases/index.md) plans for 1.8.0.

## What binds a deployment to one host today

| What | Where it lives | Why a second host cannot share or copy it |
| --- | --- | --- |
| Core serving lease | One row of the authority store (`hivemind_authority/core_lease.py`, `live_mem/core/core_lease_runtime.py`) | Read: it arbitrates between processes that open the same store. A copy of the store carries its own row. |
| Worker lease | One row of the authority store (`hivemind_authority/jobs.py`, `acquire_worker`) | Read: same scope; it lasts 60 seconds and is not released on a clean stop. |
| Authority store | `authority.sqlite` on the Core volume (WAL, `flock`) | Read: a local file; the PostgreSQL backend exists, its install, import and recovery commands do not. |
| Private sign-in stores and their keys | `local/` and `oidc/` on the Core volume, each under an exclusive `owner.lock` (`live_mem/core/auth_private_stores.py`, `auth_oidc_secrets.py`) | Read: authority rows reference frames sealed with a key that exists only there. |
| Embedded Graph credential | `secrets/long_embedded_token` on the Core volume, or `LONG_EMBEDDED_TOKEN` | Read: the store keeps only its digest; `core-volume adopt` admits that one credential and none is ever issued for an existing store. |
| Graph binding | `graph/graph.env` on the Core volume | Read: derived from the credential; written by the installer, the importer and `core-volume adopt`. |
| Operational store | A second SQLite database, bound to `_system/operational/instance.json` in the bucket (`live_mem/core/operational_backup.py`, `verify_binding`) | Run: a Core on another operational volume refuses to start with `operational_instance_mismatch`. |
| Graph Memory | Process-local gates and an in-memory ingest queue | Read: [one active runtime](DEPLOYMENT.md#bounded-embedding-reindex) by design. |

The leases protect a store against two processes. They do not protect a
bucket against two stores. **Run:** two Cores, each on its own copy of the same
Core volume, served the same bucket at the same time and both accepted SHORT
writes. Neither refused anything. The only trace was a `StoreError` at the
clean shutdown of the second one, whose final audit export met the first
one's batch claim.

## What a second site needs, and where it is

| State | Reaches the bucket by itself | Cadence | If the Core volume is lost |
| --- | --- | --- | --- |
| Memory objects | Yes | Each write | Nothing is lost. |
| Authority store | Snapshot under `_system/authority/snapshots/` | At Core start, then 24 hours after each snapshot that succeeded; a failed one is retried every minute | Every identity, credential and grant change since the last snapshot that verifies, which is older than a day when publications have been failing. A credential revoked since is valid again. |
| Audit rows | Export under `_system/audit/` | Every hour counted from Core's start, not from the clock; each export leaves the current hour's rows for the next; a clean stop exports everything | Every row later than the last snapshot that verifies and absent from the exports that verify: up to two hours of rows after a crash, more when exports have been failing. The exported rows carry digests of the changed rows, not their content: they show what was lost, they cannot replay it. |
| Private stores and keys | No | None | Every local sign-in factor and every sealed OIDC secret (`private-stores reinit`). |
| Embedded Graph credential | No | None | Unless it is also held in `LONG_EMBEDDED_TOKEN`, Core cannot start again on that store: nothing issues another one. |
| Operational store | Snapshot under `_system/operational/snapshots/` | At Core start, then every 24 hours | Analytics events accepted since the last snapshot. |

The two intervals are constructor defaults of
`hivemind_authority.housekeeping.Housekeeping` that
`live_mem.core.auth_runtime.make_authority_context` never overrides (read):
no setting reaches them. `maintenance_cli snapshot` takes one more by hand,
into a local directory, not into the bucket.

## Tier 1: a cold standby anchored on the bucket

One Core serves. The second site holds no running Hivemind process, only what
lets one start: the images, the configuration, an empty Core volume and the
secrets. The bucket is the only medium the two sites share. Promotion is an
operator's decision.

### What 1.7.0 already allows

**Run**, with existing commands only, on an empty volume and with no copy of
the lost Core volume:

1. The newest authority snapshot that verifies is downloaded from the bucket
   and restored with `maintenance_cli restore --snapshot ... --audit-namespace
   ... --settings-output ...`; Core then runs with the `AUTHORITY_AUDIT_PREFIX`
   that the command wrote.
2. `auth_install_cli private-stores reinit --acknowledge-loss` creates empty
   private stores.
3. With `LONG_EMBEDDED_TOKEN` in the environment, `auth_install_cli
   core-volume adopt` admits the credential against the restored store and
   writes `graph/graph.env`.
4. `core.operational --initialize`, then `operational_backup rebind
   --confirm-core-stopped --acknowledge instance-loss`, binds a new operational
   store.
5. Core starts, answers `/health` as healthy and serves an agent credential
   issued before the loss.

The five commands took under a minute and Core was healthy eleven seconds
after its start. This holds only because the deployment had kept the embedded
credential in its secret manager as well as on the volume. That is a
configuration choice available today, and the document's first request is to
say so in the installation guides: an operator who leaves the credential on
the volume alone learns at the worst moment that it has no replacement.

### What 1.7.0 does not allow

- **A snapshot in the bucket younger than a day, without an operator.** The
  nominal interval of the automatic publication is fixed, and the loss is
  counted from the last snapshot that verifies, not from the clock.
  `maintenance_cli snapshot` gives a younger one on demand, on the volume: it
  helps only when something carries it elsewhere. Between two snapshots, the
  restore undoes revocations as well as grants.
- **A restore of the newest snapshot after a clean stop, once anything was
  audited since.** Run: a clean stop exports every audit row but takes no
  snapshot. With one SHORT write since the last snapshot, the exported tip is
  ahead of it and the ordinary restore refuses with `audit_tip_ahead
  export_seq=7 snapshot_seq=5`. Only a deployment that audited nothing since
  its last snapshot keeps the two tips equal. A planned move to another host
  therefore cannot count on the bucket's own snapshot: it takes a manual one
  in the stopped window, or a new audit namespace.
- **A restore straight from the bucket.** Read: `maintenance_cli restore`
  takes a local file. `hivemind_authority.snapshot_remote.restore` reads a
  manifest key, verifies and adopts, and has no caller. The operational store
  already restores by `--manifest-key`.
- **A way to tell which snapshot to restore.** Run: after two stores had
  written to one bucket, the restore of the newest snapshot was refused
  (`maintenance_refused`) while the one before it restored. We read this as
  the newest one coming from the store whose audit rows were not the exported
  ones; the command does not say. The operator has to try snapshots from the
  newest back.
- **Any fence in the bucket.** Read: `_system/operational/instance.json` is
  compared at startup only, and no object carries a generation that a running
  Core rereads. An operator can still fence at the provider: one access key
  per site, the old site's key revoked before the promotion. That holds on
  every provider, including those that ignore write conditions.

### Proposed changes, smallest first

| Change | Where | Notes |
| --- | --- | --- |
| A setting for the authority snapshot interval | `live_mem/config.py`, `make_authority_context`, `Housekeeping` | The operational capture needs an interval of its own: today it inherits the authority one. The audit export interval can stay: it only ever exports completed hours. |
| An optional authority snapshot at a clean stop, after the final export | `AuthorityJobs.close` | Makes the newest bucket snapshot restorable by the ordinary path after a planned stop. |
| `maintenance_cli restore --manifest-key` | `maintenance_cli.py`, `snapshot_remote.restore` | The function exists. With a read-only access key a standby can then check that the newest snapshot restores by the ordinary path, which only reads. That is a check of the snapshot, not the recovery drill: the drill stays the one of [Back up and restore](product/operate/backup-restore.md), on another host with its own copy of the bucket, all the more since a restore into a new audit namespace writes to the bucket. |
| A read-only listing of the snapshot sets that verify, newest first | `maintenance_cli.py`, `snapshot_remote.py` | Removes the trial and error above. |
| A command that issues a new embedded credential for an existing store, offline and audited | `auth_install_cli.py` | Today its loss is final. |
| A generation object in the bucket that a promotion replaces with `If-Match`, read at startup and on a period by the serving Core and the worker | `core_lease_runtime.py`, `worker.py`, the conditional writes `operational_backup.rebind` already uses | A periodic read detects another generation; alone it excludes nothing: the former Core can read just before the replace and write just after. Exclusion needs the shape of the existing lease: the serving Core takes effects only until a deadline fixed on its monotonic clock when the read was sent, a late answer never extends it (as `CoreLeaseSupervisor._renew` bounds a late renewal), the worker checks the same deadline before each physical effect (its own lease, in its own site's store, stays valid after the replace), and a promotion waits that bound plus the longer of the Core's and the worker's effect deadlines after its replace before taking any. Until such a wait exists, the operator's fence stays a step of every promotion. The serving Core should stop taking effects when it has had no answer for the bound, and exit only on evidence of another generation: an S3 outage must not become a restart loop. On a provider that ignores write conditions the replace is not exclusive: no exclusion can be claimed there. |

None of these adds a secret to the bucket. Publishing the private stores
there, sealed, is deliberately absent: it belongs to the coherent capture
planned for 1.8.0, and the embedded credential is excluded from shared backups
by the comment on `long_embedded_token` in `live_mem/config.py`.

### Invariants

- **One writer.** At most one Core and one worker serve a bucket. Until a
  bucket-side generation exists, the operator's fence is the guarantee, and the
  standby runs no Hivemind process.
- **Audit continuity.** A restore either verifies against the exported audit
  or binds the store to a new namespace seeded from it, with its
  `authority.restore` row. The former namespace is never modified.
- **No secret in clear in the bucket.**
- **Refusal by default.** A refusal of validation (a foreign snapshot, a
  populated target, an audit tip ahead) leaves the target store and the
  bucket as they were. A restore into a new audit namespace is not one step:
  it seeds the namespace object by object, adopts the store, then writes the
  settings file (read: `seed_audit_namespace`, `store_maintenance`). A failure
  while seeding leaves a partly written prefix and a target still empty; a
  failure after the adoption leaves a target bound to the new prefix without
  its settings file (the `settings-fails` case of
  `test_maintenance_seeded_restore_publishes_bound_settings`). A rerun starts
  by telling which of the two it meets.

### Recovery objectives

| | 1.7.0 | With the changes above |
| --- | --- | --- |
| Identity and grant changes lost | Since the last snapshot that verifies: nominally up to 24 hours | Nominally up to the configured interval; none for a planned move |
| Local sign-in factors, sealed OIDC secrets | Lost without a copy of the Core volume | Unchanged: the operator's backup, or the 1.8.0 capture |
| Embedded Graph credential | Lost without a copy, unless kept in the environment | Can be issued again |
| Time to serve again | The commands above, plus the operator's own steps to find the snapshot and move traffic | One restore command, no download |
| Two stores on one bucket | Not detected | Refused at startup and detected within the read period; excluded only with the bounded wait described above, or by the operator's fence |

## Tier 2: active/passive over a shared PostgreSQL authority

Two sites each run a Core and a worker against one PostgreSQL authority. The
lease decides which Core serves; the other waits. This is the only tier that
loses no authority state and needs no operator. It does not carry the
operational store: Analytics events accepted on the lost site and not yet
exported stay in its local spool, whatever the replication of the authority.

### What already holds

Read: the PostgreSQL backend carries the same `core_lease` and `worker_lease`
rows, writes are serialised on the deployment row, and the lease logic uses
no SQLite locking. Two Cores on one PostgreSQL never both serve: the second
gets `core_already_active`. [The worker contract](DURABLE_WORKER.md) already
states the clock-skew assumption for "a shared PostgreSQL authority".

### What stands between that and a working pair

In the order an operator meets them (all read, none run: there is no
supported way to put a 1.7.0 authority in PostgreSQL to try it):

| Blocker | What happens | Smallest change |
| --- | --- | --- |
| No install, import or migration to PostgreSQL | `auth_install_cli` and `upgrade_cli` open SQLite only | A PostgreSQL path for install, and a `migrate-backend` that projects the rows of a stopped SQLite store into an empty PostgreSQL schema and verifies the audit chain, as the PostgreSQL restore already does |
| The operational store belongs to one volume | The standby takes the lease, then fails `verify_binding` and exits | An opt-in takeover: under the held Core lease, replace the binding with `If-Match`, as `rebind` does |
| The private stores belong to one volume | With an empty directory the standby refuses to start; with stores of its own, TOTP and sealed OIDC secrets fail | An explicit directory setting, and an export and import of the durable material (the two keys, the two manifests, the sealed secrets). A single export is not enough: a secret sealed or rotated afterwards is referenced by the shared authority and present on one site only. Either the export is repeated after each such change, or the sealed versions the authority references move where both sites read them; until then an automatic takeover can be promised only for what does not depend on them (agent credentials, OIDC secrets given as `env:` references). |
| No standby mode | `core_already_active` ends the process; a supervisor restarts it with a growing delay, and each try verifies the whole audit chain | Poll the lease read-only and acquire once it has expired, for Core and for the worker; nothing listens meanwhile, so readiness stays false |
| The worker lease is never released | Every worker restart, a clean one included, stalls jobs for 60 seconds plus the quarantine | Release after a complete drain |
| The Core lease and the worker lease are two independent rows | Started together, one site can hold the Core lease and the other the worker lease; a standby loop on each keeps that possible | Either state that the split is supported (the worker then reaches the Graph Memory of its own site), or tie the worker's right to run to the site whose Core holds the lease |
| `core-lease break` is SQLite only | No way to skip the wait on PostgreSQL | The existing `--postgres-dsn-file` options |
| The embedded credential must be the same on both sites | The second Core refuses a different one | Configuration only: `LONG_EMBEDDED_TOKEN` on both |

### Expected behaviour

Read, not run: after a clean stop the standby may acquire at its next poll;
after a crash the quarantine lifts 50 to 55 seconds later (the 15-second
lease, then 40 seconds), and the standby serves only after that and after
the rest of its startup, the operational binding included; a poll that
misses the expiry adds its period. A Core cut off from PostgreSQL exits
within 15 seconds, before the standby may acquire. New SHORT and MID writes stop at the cut, since each
needs an `attempted` row checked against the lease in its transaction. Graph
Memory on the former site has no such fence.

The pair needs synchronous replication: an asynchronous failover could lose
acknowledged `attempted` rows while the bucket already holds their effects
and their audit export.

## How the tiers fit together, and the 1.8.0 roadmap

The [roadmap](product/releases/index.md) plans "external Plakar backup
integration with Hivemind-owned coherent capture and guarded restore" for
1.8.0, and the README lists "several Core replicas". Tier 1 is the small
complement of the first: it shortens the recovery point and removes the
manual steps of a restore, and leaves the capture of the private stores to
that work. Tier 2 is a step toward the second, if the single lease survives
it. Tier 1 stays useful under tier 2: replication copies a logical mistake,
a snapshot does not.

## Evidence

Reproduced on the 1.7.0 image, as uid 10001 with a read-only root filesystem,
against a scratch copy of a production bucket (four spaces, ten agent
credentials imported from 1.6) at OVHcloud Object Storage:

| Observation | How |
| --- | --- |
| `audit_tip_ahead export_seq=7 snapshot_seq=5` | Start Core on a restored volume, write one SHORT note, stop it cleanly, download the only snapshot, `maintenance_cli restore --snapshot` into an empty store |
| `operational_instance_mismatch` | Start Core on a copy of the authority volume with a newly initialised operational directory |
| Two Cores serving one bucket | Copy a stopped Core volume, start both copies on two ports, write a SHORT note through each: both answer `created`, both notes are in the bucket |
| `maintenance_refused` on the newest snapshot | After the previous step, restore the newest snapshot, then the one before it: the first is refused, the second restores |
| Recovery without the Core volume | The five commands of [What 1.7.0 already allows](#what-170-already-allows) |
| Recovery with an older copy of the Core volume | The private stores, the credential and the binding from the copy; the authority store from the bucket's snapshot in a new audit namespace; the operational store by `operational_backup restore --manifest-key`; Core healthy four seconds after its start |

Not run: anything on PostgreSQL, Graph Memory after a promotion, and the
timings of tier 2.

## Questions for the maintainers

1. Does the single Core lease survive "several Core replicas", or does that
   work replace it? A standby loop is only worth proposing in the first case.
2. Will the coherent capture of 1.8.0 include the private stores, and may any
   part of it live in the bucket?
3. Is a configurable snapshot interval acceptable while Core never deletes a
   snapshot? Would an offline command that prunes whole sets be?
4. May a restore assume that the exported audit never runs ahead of the newest
   snapshot (a snapshot at each clean stop), or must a move always fork the
   audit namespace?
5. Is the full-history audit verification at each restore and each start
   intended to stay linear in the deployment's age? The `_anchors/` objects
   suggest a bounded form.
6. Where would a store's generation live for a bucket-side fence: a
   `deployment` column, the audit binding, or the volume?
7. Would a command that issues the embedded credential again be accepted?
8. For tier 2: is a PostgreSQL install and a migration from SQLite already
   written, is synchronous replication a stated requirement, where will the
   private-store keys live, and may the Core and the worker of one deployment
   run on two sites?
