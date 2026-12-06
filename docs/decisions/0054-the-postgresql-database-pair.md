# 0054: The PostgreSQL database pair

Date: 2026-10-13
Status: **decided 2026-10-13** under the maintainer's standing delegation
of design calls. It is the design note for the second converge engine,
after MariaDB (0.23.x, Keel-Linux/keel#93, `docs/replication.md` in the
keel repository). It implements the PostgreSQL column of 0013's mode
table and answers the open implementation tasks of 0031 for this engine.
Found and asked for by the 2026-10-13 BR1+BR2 pair test
(`evidence/2026-10-13-step12-pair-br1-br2.md`): the cloud functions
worked on a pristine PostgreSQL pair, and `database.server` converge
answered "MariaDB is the first" (0013).

## Decision

- **The layout is a twin, not a framework.** `dbpostgres.py` is written
  as the pure twin of `dbmariadb.py`: one module of engine constants and
  pure functions per engine, side by side, as `inspect/dbengines.py`
  already holds `read_mariadb` and `read_postgresql`. The engine
  dispatch enters at the same gates MariaDB uses (`plan_database`,
  `observe_database`). `dbpair.py`, `dbsecret.py`, `dbready.py`,
  `actions.py` and `effects.py` stay untouched: they are already
  engine neutral. `dbtls.py` is parameterized (group, directory,
  certificate subject, client options) instead of forked; its PKI flow
  is the same for both engines.
- **Seeding is `pg_basebackup`.** 0013 already names it. The base
  backup copies the whole cluster, so there is no dump position to
  parse and no accounts alignment step: roles are cluster global and
  arrive with the copy. There is no `dbaccounts.py` twin in this
  version. The refuse-unless-empty-or-confirmed gate of 0013 stays.
- **Rejoin after a promotion is a reseed, never a rewind, in this
  version.** PostgreSQL has no GTID set. The divergence probe is the
  timeline: a promoted node is on a new timeline by definition, and a
  node whose timeline differs from the holder's has diverged.
  Timelines equal: resume streaming. Timelines differ: write the
  divergence record (same shape as MariaDB's, a dump is kept first)
  and reseed only through the confirmed-destroy gate.
- **Automatic failback is not implemented for PostgreSQL in this
  version.** 0031's hard condition is that the role returns only after
  the node fully caught up. After a timeline fork, "nothing to lose"
  cannot be proven without `pg_rewind` analysis, so the conservative
  answer to 0031 is: failback is a confirmed reseed. `pg_rewind`, with
  `wal_log_hints=on` in the pair drop-in, is the revisit path. The
  operator's 0020 choice and its manual default are unchanged.
- **Read-only enforcement is the standby itself.** A PostgreSQL
  standby refuses writes while it is in recovery, and 0031 already
  took the replica's reads away. There is no `READ_ONLY ADMIN` twin
  and no account revocation. Keel's own statements run as the
  `postgres` OS user through `runuser`; the appliance role is never
  made superuser.
- **Promotion drains, then promotes.** Drain is replay catch-up
  (`pg_last_wal_replay_lsn()` reaches `pg_last_wal_receive_lsn()`);
  promote is `SELECT pg_promote()`.
- **There is no `server_id`.** Identity for the pair is one replication
  slot named `keel` on the primary and a `repl` role with the
  `REPLICATION` attribute. `primary_conninfo` carries the pair secret
  and `application_name=keel`.
- **Synchronous commit follows 0031, with no timeout.** The pair
  drop-in sets `synchronous_standby_names='FIRST 1 (keel)'` and
  `synchronous_commit=on`: a commit is confirmed after the standby
  received and flushed it. While the replica is away the primary stops
  committing. There is no fallback to asynchronous, and the watch
  surfaces an alert. This answers the timeout policy item 0031 left
  open for PostgreSQL.
- **TLS is the mesh PKI, parameterized.** Same flow as MariaDB: leaf
  certificates from the mesh root over the members' channel, CRL
  renewal included. The directory, the file group `postgres`, the
  certificate subject `<member> postgresql` and the libpq option names
  differ; `pg_hba` `clientcert=verify-full` with
  `sslmode=verify-full` in `primary_conninfo` is the twin of MariaDB's
  `REQUIRE SUBJECT AND ISSUER`.
- **`pg_hba.conf` is the authorization surface.** A replication
  authorization is a line for the replication pseudo-database per
  origin of `replication.allowed_from`, as 0013's "Several replicas"
  has it. Names stay accepted and documented fragile (0013).
- **Testing mirrors the MariaDB build order.** Pure unit tests first,
  one concern at a time; the network-namespace pair harness
  (`tests/postgres_netns.py`, its own CI job) last, as the gate.
  0013's warning binds: if two containers cannot prove it in the
  gate, it does not ship.

## Why

The MariaDB pair works because every hard question has a small, checkable
answer: GTID proves divergence, `read_only` plus a privilege refusal
enforces the replica, semi-sync times out and reports. The twin is kept
honest the same way: the timeline answers divergence, the standby
mechanism answers enforcement, and the no-timeout answer removes a
silent downgrade. Where PostgreSQL has no cheap proof (failback without
rewind), the design says no instead of guessing.

## What this amends

- **0013**: the PostgreSQL column of the mode table (replication slot,
  replication role, `pg_hba` entry; `pg_basebackup` then
  `standby.signal` and `primary_conninfo`) is now the implementation
  contract.
- **0031**: the timeout policy item for PostgreSQL is resolved — no
  timeout, no fallback, the primary blocks and reports.
- **0049 (second and third rounds, failback)**: for PostgreSQL,
  failback in this version is a confirmed reseed only. Automatic
  failback waits on the `pg_rewind` revisit.

## When to revisit

- **`pg_rewind` failback**, with `wal_log_hints=on` in the pair
  drop-in, when reseeding a large cluster on every failback hurts.
- **Several replicas.** `FIRST 1 (keel)` names one standby. A larger
  set changes `synchronous_standby_names`, the slot story and the
  0031 commit contract.

## Amendment 2026-10-14: the new primary commits alone after `--old-primary-gone`

Decided by the coordinator under the maintainer's delegation. It follows
the maintainer's ceiling of 2026-10-14: after the VIP lands, writes must
resume within 5 s (Keel-Linux/keel#148).

Case (c) of the end to end test (Keel-Linux/keel#149) showed what the
no-timeout rule does after an unplanned failover. The new primary keeps
`FIRST 1 (keel)`. The old primary is gone, so every commit waits until the
operator confirms the reseed of the old primary. The first write came 202
to 216 s after the VIP landed.

The rule now has one exception. `keel database promote --old-primary-gone`
makes the new primary commit alone: it clears `synchronous_standby_names`
and reloads the server. The operator's flag is the human statement that
the old primary is gone, and this statement is what allows the change.
While the primary commits alone, the database watch alerts on each run.
When a standby streams again after the confirmed reseed, the converge
writes `FIRST 1 (keel)` back.

The cost, accepted: until the reseed, each commit is on one node only. A
loss of the new primary in that time loses those commits. A planned
promote and a replica cut (case (b)) do not change: commits still wait
for the standby, with no timeout.

## Amendment 2026-10-15: an expired lease counts as `--old-primary-gone`

Decided by the maintainer on 2026-10-15, in answer to the question of
Keel-Linux/keel#165. The maintainer's answer was: "sim".

With etcd, the other node of the pair claims the VIP only after the
lease of the old primary's claim expired (keel `docs/vip.md`). Case (c)
on real nodes showed that the VIP moved by itself, but the new primary
took no write until the operator ran `keel database promote
--old-primary-gone` (`docs/evidence/2026-10-15-br3-thin-etcd-witness.md`,
section 5).

The rule of the amendment of 2026-10-14 now has a second statement that
allows the exception:

- **The scope.** etcd is formed, and the VIP controller of the new
  primary claims because the lease of the newest claim expired. The
  controller saw that lease alive before, and the lease ended at its
  due time, not before it.
- **What keel does.** The controller records the statement before it
  records the claim. keel database follow then promotes the standby and
  empties `synchronous_standby_names`, the same as after `keel database
  promote --old-primary-gone`. The new primary commits alone.
- **What does not count.** A lease that ended before its due time was
  revoked, not expired. A lease that the controller never saw alive,
  for example after a restart of the controller, can be either. In
  these cases the new primary does not commit alone. Its commits wait
  for a standby or for the operator, as before.
- **The alert.** While the primary commits alone, the database watch
  alerts at each run. When a standby streams again after the confirmed
  reseed, keel writes `FIRST 1 (keel)` back.

The safety argument: a holder drops the VIP 10 s after its last renewal
that the majority confirmed, and etcd cannot expire the lease before
20 s after that renewal. Thus the old primary was cut off from the
majority, and it dropped the VIP before the new claim. Under
synchronous replication it cannot acknowledge a write without its
standby, and the standby is the new primary. The exception is a client
that sets `synchronous_commit` to `local` or `off` for its session
(Keel-Linux/keel#156): the old primary can acknowledge such a write in
the window before keel stops it.

The cost, accepted: until the reseed of the old primary, each commit is
on one node only. A loss of the new primary in that time loses those
commits.

## Amendment 2026-10-18: the old primary rejoins by `pg_rewind` when it can

Decided by the maintainer on 2026-10-18. The question came from the Odoo
release test (`evidence/2026-10-18-odoo-nginx-cross-site.md`, "A primary
that took no write"): should the PostgreSQL pair rejoin an old primary
without a full reseed, as the MariaDB pair does since keel 0.23.43
(Keel-Linux/keel#202)? The maintainer's answer was: "sim".

This amendment replaces two statements above: "Rejoin after a promotion
is a reseed, never a rewind" and "failback is a confirmed reseed". The
reseed stays, as the fallback.

The rule:

- **When.** An old primary returns, and keel fences it: a standby that
  follows nobody, with the VIP held by the other member. The holder
  answers over TLS.
- **What keel does.** keel keeps the dump of the old primary, as before.
  Then it stops the old primary cleanly and runs `pg_rewind` against the
  holder, the new primary. Then it writes the follow drop-in, starts the
  server as a standby, and the standby follows the new timeline through
  the pair's slot. No confirmation flag is needed: `pg_rewind` only
  discards on the old primary and never changes the holder.
- **What is lost, and what is not.** The rewind discards what the old
  primary wrote after the fence point, and this data never comes back.
  The rewind never changes the new primary, so every write that the new
  primary acknowledged stays. The dump that keel kept first holds what
  was discarded.
- **The checks before the copy.** Before it stops the server, keel reads
  the settings of the running server (`wal_log_hints` or data checksums,
  and `full_page_writes`) and asks the holder whether it is a primary.
  `pg_rewind` itself proves, before it copies, that both clusters have
  the same system identifier and that the old primary was shut down
  cleanly. keel runs `pg_rewind` once, with `--progress`, and does not
  run `--dry-run` first: a dry run reads as much from the holder as the
  run does, and on the design case's link (250 ms, 1.5 % loss) that read
  takes 20 minutes. The line `need to copy` of `--progress` marks the
  start of the copy.
- **The fallback.** If `pg_rewind` fails before it prints `need to copy`,
  it changed nothing. keel starts the server again as the fenced standby
  it was, and the existing path applies: the divergence record, and the
  reseed only with `--destroy-local-database`. keel asks again after 10
  minutes. If `pg_rewind` fails after it printed `need to copy`, the copy
  is unusable. keel records this, never runs `pg_rewind` on that copy
  again, and the reseed with `--destroy-local-database` is the only path.
- **`wal_log_hints`.** The pair drop-in has written `wal_log_hints = on`
  on both nodes since 0054, so a node that keel converged already has
  it. keel reads the setting of the running server before the rewind.
  keel does not restart a primary that serves clients to change it. A
  node where the setting is off is not rewound. It takes the fallback,
  and the next apply restarts it as the converge did before.
- **`wal_keep_size`.** `pg_rewind` reads the WAL of the old primary back
  to its last checkpoint before the fork, and the server recycles that
  WAL at its shutdown checkpoint. The pair drop-in now sets
  `wal_keep_size = 256MB`. The server takes this setting on a reload, so
  an apply of the older drop-in writes the new line and reloads. It
  never restarts a primary that serves clients for this change.
- **The source role.** `pg_rewind` reads files of the holder through
  SQL. The holder grants the replication role the four functions that
  the PostgreSQL manual names for this, in the `postgres` database
  only. The role has the right to copy the whole cluster already. The
  functions also read files that are outside of the data directory, and
  the cost is accepted for that reason. A dedicated role would add a
  second secret to the pair for no gain.

The cost, accepted: the rewind needs the WAL of the old primary since the
fork point, and the holder must have made a checkpoint after its
promotion. When one of these is missing, `pg_rewind` refuses and the
fallback applies. The pair keeps up to 256 MB more WAL on each node.

The measured times of the rewind and of the reseed are in
`evidence/2026-10-18-postgresql-pg-rewind.md`.

## Amendment 2026-10-18 (second): keel picks the cheaper rejoin, and keeps the old data

Decided by the maintainer on 2026-10-18. The question came from
`evidence/2026-10-18-postgresql-pg-rewind.md`: on a link of 250 ms and
1.5 % loss, `pg_rewind` of a small cluster took 21 minutes, and the reseed
2.4 minutes. The maintainer's answer was: "manda bala".

The rule:

- **The estimate.** Before the rejoin, keel estimates how much
  `pg_rewind` would copy: the WAL files of the holder from the segment of
  the fork on, plus the WAL that the old primary wrote after the fork as
  a measure of the changed files. It estimates what a base backup would
  copy: the size of the databases of the holder, compressed. It times a
  read of 256 KB of the holder's WAL, which gives the speed of the link.
- **The choice.** If the rewind is expected to take 120 s or less, keel
  rewinds: it keeps the data and the cost is small. Otherwise keel picks
  the smaller estimate. If keel cannot make the estimate, it rewinds, as
  before.
- **The automatic reseed.** The reseed that keel picks by this estimate
  needs no `--destroy-local-database`. The proof that allows it is the
  proof that allows the rewind: the old node is a fenced standby that
  follows nobody, and the holder answers over TLS as a primary that holds
  the newest claim of the VIP. Without this proof keel requires the flag,
  as before. The reseed that `pg_rewind` could not avoid, because it
  refused, still needs the flag.
- **The old data is kept.** keel does not delete the old data directory
  at a reseed. It renames the directory to `<datadir>.keel-kept-<UTC
  stamp>`, writes the path to the log, and sends an alert with the path.
  keel keeps at least the newest copy. It deletes the others when they
  are older than 7 days, or oldest first when the free space on the
  file system is below the larger of 1 GiB and 5 % of it. If there is not
  enough room to keep a copy, the automatic reseed does not run, and the
  flag is required. The reseed with the flag keeps a copy when there is
  room, and deletes the old data when there is not.
- **An alert for an unusable copy.** When `pg_rewind` fails after it
  began to copy, keel sends an alert once, with the command that replaces
  the copy (Keel-Linux/keel#214).

The cost, accepted: a kept copy uses disk space until it is pruned.

## Amendment 2026-11-06: the primary falls back to asynchronous commits after 30 s

Decided by the maintainer, 2026-11-06 (answer "b").

**What 0054 said before.** "Synchronous commit follows 0031, with no
timeout." While the standby was away, the primary stopped committing.
There was no fallback to asynchronous commits, and the watch sent an
alert. The amendments of 2026-10-14 and 2026-10-15 made one exception:
the new primary commits alone after `--old-primary-gone`, or after the
lease of the old primary expired.

**What was found.** On an Odoo pair in cloud simple mode (BR1 9360, BR2
9361, keel 0.23.84), the standby was never seeded. The primary kept
`synchronous_standby_names = 'FIRST 1 (keel)'`, and no standby streamed
from it. Every write waited without end. The HTTP workers of Odoo timed
out after 720 s, and a login waited for more than 30 minutes. The watch
ran every 30 s and changed nothing. keel 0.23.86 seeds such a standby,
but any absent standby still stopped every write.

**What changes.** A PostgreSQL primary whose synchronous standby is
absent falls back to asynchronous commits after a timeout, with an
alert, the same as a MariaDB primary (0031, and the decision of
2026-11-01 "fallback with alert"):

- **The timeout is 30 s.** This is the semi-synchronous timeout of the
  MariaDB pair (`rpl_semi_sync_master_timeout = 30000`). `keel database
  watch` starts to count when it sees that no standby streams from the
  primary, or that a commit waited more than 10 s for the standby. The
  watch runs every 30 s, so the fallback comes between 30 s and 60 s
  after the first sign. When the standby is cut off but not stopped,
  add the 10 s of the sign.
- **The fallback.** The watch empties `synchronous_standby_names` in the
  pair drop-in and reloads the server. It does not restart the server.
  The waiting commits finish, and the primary then commits without the
  standby.
- **The alert path.** The watch sends the alerts through keel's alerts
  (0040), the monitor's channels, with the check
  `database-sync-commit`. The watch sends one alert when the commits
  begin to wait, one when the primary falls back, and one when the
  standby acknowledges again. A fallback that lasts sends no more
  alerts.
- **The way back.** When a standby streams again, the watch (or
  `keel database follow`) writes `FIRST 1 (keel)` back and reloads the
  server, and each commit waits for the standby again.
- **Not drift.** `keel spec apply` and `keel diff` take the drop-in of
  the fallback as runtime state, the same as the drop-in of the primary
  that commits alone. They do not write the line back.
- **The exception stays.** After `--old-primary-gone`, or after the
  lease of the old primary expired, the new primary commits alone at
  once, without the 30 s wait. The watch sends that alert at each run,
  as before.

The cost, accepted: during a fallback, a commit is on the primary only.
If the primary is lost before the standby streams again, a failover
loses the commits that the standby did not receive. MariaDB has the same
cost (0031). The planned promote is not changed: it drains the standby
first.

This is implemented in keel 0.23.88 (Keel-Linux/keel#290).

## Amendment 2026-12-06: no move by itself while the primary commits alone

**Status: confirmed by the maintainer, 2026-12-06.** It is implemented
in keel 0.23.125 (keel pull request 367, merge `6de3886`). It changes the
cost that the amendment of 2026-11-06 accepted. The maintainer confirmed
the rule: while the primary commits alone, the other member does not
take the VIP by itself. No loss of an acknowledged write is more
important than the time without a writable server.

Found in the real test of keel issue 360 and filed as keel issue 366. The
approved rule that it follows (decision 0045, section 11, limit 2): "The
replica is behind. The move waits until it is caught up." The rule given
for this work: keel never acknowledges a write that a move it makes by
itself can discard. Evidence:
`evidence/2026-12-06-keel-0.23.125-holder-alone-real-test.md`.

**What was found.** A primary that committed alone was cut off from the
mesh. It dropped the VIP at its release time, but its PostgreSQL took local
writes for 57 s into the cut. No write was lost in that test, because the
other member had no copy and could not claim. In another order, the other
member streams and is not fenced while the primary commits alone (the
fallback of 2026-11-06, or the time between a take-back and the next watch
run). Then a cut of the primary lets the other member claim at the end of
the lease, and the old primary's rejoin discards what it acknowledged alone.

**The rule (keel 0.23.125):**

- Before the primary empties `synchronous_standby_names` (after
  `--old-primary-gone`, after an expired lease, after the take-back of keel
  issue 360, and at the fallback of the watch), it writes a statement to
  etcd that it commits alone. It writes it in one transaction on the
  counter's revision, with its own claim in the counter. A primary that is
  cut off from the majority cannot write it. It then does not commit alone,
  and the watch does not fall back: its commits wait.
- While the statement holds the counter's claim, the other member does not
  claim at the end of the lease. Its claim's transaction compares the
  statement's revision as it read it. The old primary takes the VIP back
  when it returns (keel issue 360). If it never returns, the operator runs
  `keel database promote --old-primary-gone` on the other member.
- The primary removes the statement once its synchronous line is back,
  the standby is synchronous, and the standby flushed the position of that
  moment, in the same run of the watch or the follow.
- A primary that commits alone and has had no renewal of its lease that
  the majority confirmed for 6 s is stopped, as the first step of `keel
  database follow`.

**What this replaces.** The amendment of 2026-11-06 said: "The cost,
accepted: during a fallback, a commit is on the primary only. If the
primary is lost before the standby streams again, a failover loses the
commits that the standby did not receive." This is no longer true for a
move that keel makes by itself. The cost now is availability: when a
primary that commits alone is lost, the pair has no writable server until
the primary returns or the operator runs `keel database promote
--old-primary-gone`. A planned `keel vip promote` is not changed.
