# 0101: Three data copies and a quorum commit for a database in cloud advanced mode

Date: 2026-12-06
Status: **proposed.** Waiting for the decision of the maintainer. The
real test is in
`evidence/2026-12-06-three-copies-quorum-commit-real-test.md`.

## What was asked

The maintainer, 2026-12-06: "precisamos de um terceiro que vai resolver
por quorum e fica top" (we need a third member that decides by quorum).

A `cloud_advanced` pair today has 2 data copies: the primary on BR1 and a
replica on BR2. PostgreSQL streaming replication copies the data. An etcd
witness runs on a third site (0057). The commit is synchronous, with a
fallback to "commits alone" (0054, amendments of 2026-11-06 and
2026-12-06). The rule of the maintainer (0045, section 11): in
`cloud_advanced` the pair moves by itself every time, and no
acknowledged write is lost.

With 2 copies, these two parts of the rule conflict in one case. When
the replica is away, the primary must either commit alone or stop. If it
commits alone and then is lost, a move loses writes. The amendment of
2026-12-06 chose no loss: the pair then does not move by itself (keel
issues 366 and 368). The target of the maintainer: 3 data copies, one per
site, and writes acknowledged by a quorum. Then a whole site can fail
with no loss and no person.

The question for this note: how keel gets there. Form A extends keel's
own election on etcd. Form B uses Patroni, with keel as the declarer
and configurer.

## Why (brief section 10)

1. **Why the current approach is not enough.** With 2 copies, a
   synchronous commit needs both copies. When one is away, the pair
   chooses between availability and the acknowledged writes. Each
   amendment of 0054 moved the choice, and none removed it. Limits 2 and 3
   of 0045 section 11 and the statement of 2026-12-06 come from it.
2. **Whether it can be made to work.** PostgreSQL has a quorum commit:
   `synchronous_standby_names = 'ANY 1 (b, c)'`. A commit waits for 1 of
   the 2 other copies. If the primary is lost, the 2 other copies together
   hold every acknowledged write, and the newest of them holds all of
   them. The real test ran this in both forms at about 250 ms between
   sites. No acknowledged write was lost in any case. No copy ever
   committed alone.
3. **Why this is better.** A single failure never forces the choice again.
   One copy down: the 2 others still make a quorum, and writes continue.
   The site of the primary lost: the 2 others hold every write, and one of
   them takes over by itself. The fallback to asynchronous commits and the
   statement of 2026-12-06 are not needed. A commit waits for the nearest
   other copy, not for the slowest.

## The rule that makes 3 copies safe

Both forms follow this rule: the prototype by its code, and Patroni by
its code (`patroni/ha.py`, the quorum vote). keel must follow it too:

1. Each copy has the line `ANY 1 (the other two)`. No copy ever empties
   it. With 2 copies down, the primary does not commit.
2. When the lease of the primary ends, each replica first stops
   receiving from the old primary. Then it publishes its position.
3. A replica takes the primary role only when it knows the position of
   every copy except the old primary, and its position is the highest.
   If the position of such a copy is not known, no copy moves. That copy
   can hold the only copy of some acknowledged writes. This refusal was
   not tested.
4. The claim is one etcd transaction, as in keel today.
5. The old primary stops (form A) or turns into a replica (form B). It
   does so when the majority confirmed no renewal of its lease for 6 s to
   9 s.

Point 2 makes a frozen agent safe. When the agent of the primary stops
but its PostgreSQL runs on, the old primary gets no more acknowledgements
once both replicas stopped receiving. The test froze the agent in both
forms. The old primary acknowledged writes for 21 s to 22 s, until its
lease ended, then none. No write was lost.

## Measured (both forms, about 250 ms between sites)

| | Form A (a keel-like prototype) | Form B (Patroni 4.0.7) |
| --- | --- | --- |
| Commit latency, 3 copies up | p50 263 ms, p99 518 ms | p50 261 ms, p99 466 ms |
| Commit latency, 1 copy at 135 ms | not run | p50 147 ms, p99 301 ms |
| 1 replica down | writes continue, p50 292 ms, p99 1114 ms | writes continue, p50 298 ms, p99 1025 ms |
| 2 replicas down | writes stop, no commit alone | writes stop, no commit alone |
| Site loss of the primary: new primary | 22 s to 27 s | 22 s to 24 s |
| First write after a move | 49 s to 213 s, see below | 49 s to 213 s, see below |
| Partition of the primary: writes it acknowledged after the cut | 0 | 0 |
| Acknowledged writes lost, all cases | 0 | 0 |

The time to a new primary comes from the lease TTL of 20 s, in both forms.
The time from the new primary to the first write was 21 s to 190 s. A
replica that follows the new primary reads the current 16 MB WAL segment
again from its start, and a commit waits for that replica. The time grows
with the position inside the segment. In form A the re-read was 0.65 MB
and 1.33 MB, twice each. In form B it was 3.8 MB. With the netem profile
of the test, the link carried 25 kB/s to 80 kB/s. This is a behaviour of
PostgreSQL, not a difference between the forms. Smaller WAL segments
(`initdb --wal-segsize=1`) and the real third site come before a decision
on switch time.

Each case ran once (the site loss of form B twice). The third site was
simulated on the BR1 test VM, because BR3-THIN was off line.

## The two forms

### Form A: keel's own election, extended to 3 copies

keel keeps its etcd lease, its claim transaction, its epoch counter and
its VIP controller. keel cannot run 3 copies today: its pair code has
one standby name (`FIRST 1 (keel)`), one replication slot, and a VIP
controller for 2 members. The test used a prototype agent of about 300
lines, not keel code. It reached 0 loss in every case after 6 fixes
(evidence, "Form A"). Each fix is a rule that keel must follow.

What changes in keel:

- `dbpostgres`: an `application_name` per copy, the line `ANY 1 (the
  other two)`, a slot per standby or `wal_keep_size`.
- The VIP controller: an election among N members, with positions in
  etcd, the detach before the compare, and the highest position first.
- `keel database watch`: no fallback and no statement in 3-copy mode.
- `keel database follow`: rejoin to any new primary. The choice of
  `pg_rewind` or a reseed exists already.
- The spec and the mesh: a third data node joins (0048). It takes the
  place of the witness in etcd.
- The service checks of 0045 section 11 stay in keel. Nothing changes in
  their trigger.

A kernel watchdog (softdog) cannot run in a container. The kernel is the
host's, and a softdog in a CT resets the whole host. On a VM node keel
can arm one. In a CT, the detach rule protects the data, but the VIP
stays on a node whose agent is frozen. A systemd watchdog on the agent
unit is a possible answer in a CT. It is not tested.

### Form B: Patroni, with keel as the declarer

Debian 13 has `patroni 4.0.7-3~deb13u1`. It has the `etcd3` store and
the quorum mode (`synchronous_mode: quorum`, `synchronous_node_count:
1`, `synchronous_mode_strict: true`), `pg_rewind`, callbacks
(`on_role_change`), and a watchdog option. keel writes `patroni.yml`
from the spec and leaves the role of PostgreSQL to Patroni.

What changes in keel:

- The postgresql layer installs `patroni` and `python3-etcd`. apt does
  not install `python3-etcd` by itself, and without it Patroni has no
  etcd store.
- In `cloud_advanced`, keel stops its own converge of the role, its
  watch, its follow and its claim for PostgreSQL. Patroni does them.
- The VIP comes from the `on_role_change` callback, which calls keel's
  VIP code. `vip-manager` in Debian 13 (`1.0.2`) has only the etcd v2
  client, so it cannot follow Patroni on `etcd3`.
- The service checks of 0045 section 11 call Patroni's REST API for a
  switchover.
- MariaDB stays on keel's own pair. keel then runs two models of
  election.

In the one run with a frozen agent, the acknowledgements of the old
primary stopped when its lease ended, as point 2 requires. The mechanism
in Patroni was not observed. Its quorum vote does point 3 (read in its
code). A wrong `pg_hba` line in the test stopped its election with no
alert: keel must generate and test the configuration.

## Comparison

| Subject | Form A | Form B |
| --- | --- | --- |
| Write latency | the nearest other copy (measured the same) | the same |
| 1 copy down | writes continue | writes continue |
| 2 copies down | writes stop; the primary stops | writes stop; the primary turns read only |
| Site loss | moves by itself, 0 lost | moves by itself, 0 lost |
| Partition | the cut primary acknowledges nothing, stops at 8.6 s | the same, demotes at 9.0 s |
| Frozen agent | 0 lost; clients stay on the old node | 0 lost; clients stay on the old node |
| Clock | etcd leases count on the etcd leader's monotonic clock; keel must count its doubt on a monotonic clock | the same; not tested with a clock jump |
| VIP | keel's VIP controller, as today | a callback to keel's VIP code |
| MariaDB | the same model can serve MariaDB | Patroni is PostgreSQL only |
| Code that keel owns | more: the election for N members | less for PostgreSQL, plus the integration |
| Upgrade of a current pair | see "The move of a current pair" | see "The move of a current pair" |
| Effort | large: several keel pull requests, each with a real test; the prototype needed 6 fixes in one evening, with 2 moves that nobody asked for and 1 run with no move | large too: the integration, the move of the role out of keel, the callbacks; Patroni needed 2 fixes of its configuration (`python3-etcd`, a `pg_hba` line), and the second one stopped its election with no alert |

## The move of a current pair (not tested)

Both forms start from a `cloud_advanced` pair: 2 data copies and the etcd
witness of 0057.

Form A:

1. Install the keel version that knows 3 copies on the witness and on
   both copies of the pair.
2. Make the third data node. It joins the mesh (0048), and joins etcd as
   a fourth member.
3. Remove the witness from etcd. etcd has 3 voters again, one on each
   data copy. If the witness host is the third place, it becomes the data
   node itself: then it changes role, and no member is added.
4. Seed the third copy with `pg_basebackup` from the primary, over the
   link to the third place.
5. keel writes `ANY 1 (the other two)` on each copy and reloads the
   server. No restart.

Form B:

1. Install `patroni` and `python3-etcd`. keel writes `patroni.yml`.
2. Stop keel's role management for PostgreSQL on both copies.
3. Start Patroni on the primary, on its data directory. With no cluster
   in etcd and a running primary, Patroni takes it as the leader.
4. Start Patroni on the replica. It follows, or rewinds first.
5. Make and seed the third copy with Patroni (`pg_basebackup`).
6. The etcd change from the witness to the data copy is the same as in
   form A.

In both forms, each step needs a real test before an existing pair moves.

## The third copy that serves no application

If the third place holds only a data copy, one case needs a rule. The
primary site is lost, and the copy that holds the newest writes is the
third copy. The copy at the other site is behind. There are two answers:

- the third copy takes the primary role for a short time. The
  application at the other site then reaches its database across the
  link, and each query waits one round trip. When the other copy has
  caught up, a planned switchover gives the role back;
- the copy at the other site first copies the missing WAL from the third
  copy, then takes the primary role.

Patroni gives the first answer with its `failover_priority` tag. Its
`nofailover` tag blocks the move in this case: a copy that cannot lead is
still ahead, and the other copy refuses. This is read in the code of
Patroni 4.0.7, not tested. Form A can do either. Question 2 asks the
maintainer to choose.

## What happens to the five limits of 0045 section 11

1. **Both sites fail the check.** It stays, as "all copies fail the
   check". A move needs only one healthy copy.
2. **The replica is behind.** It goes away for any single failure. The
   newest of the 2 other copies holds every acknowledged write. It stays
   only when 2 copies are out at once.
3. **No etcd majority.** It stays. With etcd on the 3 data copies, it
   means 2 sites are out, and then writes stop anyway.
4. **A second failure less than 10 minutes after a move.** It stays. It is
   a rule against flapping.
5. **A failure that no check sees.** It stays.

The statement of 2026-12-06 and keel issue 368 do not apply in 3-copy
mode, because no copy commits alone. The new cost: when 2 of the 3
copies are out, writes stop until one returns.

## The answer for MariaDB (study only, not tested)

- **Galera** (`galera-4` in Debian) has its own quorum (the primary
  component) and refuses writes on a cut node. A commit waits until the
  group of all members puts the write set in its total order. At 250 ms,
  each commit then waits at least one round trip, and flow control slows
  the whole cluster when one member is slow. A rejoin after a long cut can
  be a full copy (SST) over the slow link. This is from the design of
  Galera, not measured.
- **Semi-synchronous replication with 3 copies.** A MariaDB primary waits
  for one replica, any one, to acknowledge each commit (MariaDB
  documentation, "Semisynchronous Replication"). With 2 replicas, this is
  the same quorum as `ANY 1`. Two settings need care.
  `rpl_semi_sync_master_wait_point` must be `AFTER_SYNC`: the default is
  `AFTER_COMMIT`, which shows a commit to other sessions before a replica
  has it. When `rpl_semi_sync_master_timeout` ends, the primary turns to
  asynchronous replication. The documentation names no setting that stops
  this fallback. keel must set a very long timeout, and a real test must
  show that the primary never commits alone. The election is the rule
  above, with the GTID position in place of the LSN. The detach is a stop
  of the I/O thread of the replica.
- **Proposed:** semi-synchronous replication with keel's election, with
  its own real test. It keeps one model, and the latency of the nearest
  copy. Galera only if several writers are needed.

## What the third place needs

The third place holds a full copy of each database of the pairs that use
it, and an etcd member.

- **Network:** IPv6, the Keel WireGuard network to BR1 and BR2, and low
  loss. The round trip to the nearest other copy is the commit latency of
  the primary. A third place near BR1 makes the commits of a BR1 primary
  fast (measured: p50 147 ms at 135 ms). The throughput must carry the
  peak WAL rate of the applications. It must also carry a reseed of the
  largest database in an acceptable time: 31 MB took about 7 minutes at
  the netem profile of the test.
- **Disk:** the size of the databases and the kept WAL (`wal_keep_size`, 1
  GB in the test). Add 1 GB to 2 GB for etcd, and 30 % more. An SSD,
  because etcd and each commit need a fast `fsync`.
- **CPU and RAM**, for a data copy that serves no application: 2 vCPU and
  2 GB to 4 GB of RAM. The test measured about 250 MB for etcd, PostgreSQL
  and the agent at its load. Real databases need more `shared_buffers`.
- **CPU and RAM**, for a full node: the same as a node on BR1 or BR2. This
  is needed if the third place can serve the application.
- **Independence:** power, uplink and provider different from BR1 and BR2.
- **A VM, not a CT**, if keel arms a kernel watchdog there.

## Proposed decision

1. **3 data copies with `ANY 1` are the target for `cloud_advanced`
   databases.** No copy ever commits alone in this mode.
2. **Form A for PostgreSQL**, with the rule of this note. The safety, the
   latency and the time to a new primary measured the same as form B. keel
   keeps one model for PostgreSQL and MariaDB, and its VIP and service
   checks stay as they are. Much of the complexity of keel's pair code
   exists only because of 2 copies. It goes away with 3: no fallback, no
   statement, no take-back. The cost: keel must write and test the
   election for N members. The prototype shows that this work finds
   defects, 6 in one evening. Patroni has this part already. Form B stays
   the fallback if the keel work takes too long.
3. **Before the keel work:** a test with 1 MB WAL segments and a test on
   the real third site.
4. **MariaDB:** semi-synchronous replication with 3 copies and keel's
   election, after PostgreSQL, with its own real test.

## What this amends

- **0054**: in 3-copy mode, the line is `ANY 1 (the other two)`. The
  fallback of 2026-11-06 and the statement of 2026-12-06 apply only to a
  pair of 2 copies.
- **0057**: the witness becomes a data copy, or a data copy takes its
  place in etcd.
- **0045, section 11**: limit 2 applies only to a double failure.
- **0031**: the synchronous commit of the pair becomes a quorum commit in
  3-copy mode.

## Questions for the maintainer

1. Which form? (a) Form A, keel's own election for 3 copies. (b) Form
   B, Patroni for PostgreSQL. (c) Test more first: 1 MB segments and the
   real third site.
2. What does the third place hold? (a) A data copy that takes the
   primary role only when it alone holds the newest writes, then hands
   the role back. (b) A full node that can serve the application.
3. Where is the third place? (a) Near BR1. (b) Near BR2. (c) At the same
   distance from both.
4. MariaDB? (a) Semi-synchronous replication with 3 copies and keel's
   election, after PostgreSQL. (b) Galera. (c) Later.
