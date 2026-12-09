# 0101: Three data copies and a quorum commit for a database in cloud advanced mode

Date: 2026-12-06
Status: **accepted, 2026-12-07.** The maintainer delegated the decisions
of this note on 2026-12-07. They are in "Decision" below, with their
reasons. The real test is in
`evidence/2026-12-06-three-copies-quorum-commit-real-test.md` (handbook
pull request 235). The sections from "The rule that makes 3 copies safe"
to "What the third place needs" are the study that led to the decision.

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
- **Decided (point 6 below):** semi-synchronous replication with the
  2-centre rule, after PostgreSQL. Galera is not chosen.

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

## Decision (accepted 2026-12-07)

### 1. Two data centres now, three later

Production has two data centres today, BR1 and BR2. A third data centre
is in construction. keel designs for 2 data centres now and for 3 data
centres when the third exists. The real test of this note used 3 sites;
the 2-centre layout below is not tested yet.

### 2. PostgreSQL: Patroni, with keel as the declarer

Patroni (form B) does the election and the quorum commit of PostgreSQL.
keel writes the configuration of Patroni from the spec, installs
`patroni` and `python3-etcd`, and holds the VIP through the
`on_role_change` callback.

Reasons:

- The real test measured the same safety for both forms: 0
  acknowledged writes lost in every case, and no commit alone. The
  latency and the time to a new primary were the same too.
- Form B needs far less election code in keel. The prototype of form A
  needed 6 fixes in one evening, with 2 moves that nobody asked for and
  1 run with no move. Patroni needed 2 configuration fixes.

The present keel pair code stays in production until the Patroni path
passes the same real tests as the evidence of this note. The move of the
current pairs to Patroni is a work item.

### 3. The layout with 2 data centres

3 data copies alone are not enough with 2 data centres. If the primary
centre holds 2 copies and 2 etcd voters, the loss of that centre leaves
no majority, and no copy can move.

**A tie-breaker is required.** It is a small machine outside BR1 and
BR2, with a different provider and different power. A rented VPS is
enough: 2 vCPU, 2 GB RAM, an SSD, IPv4 and IPv6. It holds:

- one etcd voter;
- the outside observer of 0045 section 11;
- one DNS server of 0045.

It holds no data copy. The etcd voters are: one in BR1, one in BR2, and
the tie-breaker. The loss of any one of the three leaves a majority.

**The data copies:** 2 in the primary centre (`a1`, the primary, and
`a2`) and 1 in the other centre (`b1`).

**The commit rule in 2-centre mode:**

- A write is acknowledged only when the copy in the other centre has it.
  Then the loss of either whole centre loses no acknowledged write.
- When the other centre is down, the commit falls back to the second
  copy in the same centre. No copy commits alone, so a single failure
  still loses no acknowledged write.
- The loss of the other centre and then of the primary centre is a
  double failure. It is a named limit: writes acknowledged during the
  fallback are only in the primary centre. keel sends an alert when the
  fallback starts and while it lasts.

**The settings of Patroni 4.0.7 for this rule:**

| Setting | Value | State |
| --- | --- | --- |
| `synchronous_mode` | `quorum` | verified: exists, used in the real test |
| `synchronous_node_count` | `2` | verified 2026-12-07 (evidence of work item 1): with 2 standbys Patroni writes `ANY 2 (a2,b1)`, so each commit waits for `b1` while `b1` is up |
| `synchronous_mode_strict` | `true` | verified in the real test: with no standby, writes stop |
| tag `failover_priority` | `a2`: 2, `b1`: 1 | verified 2026-12-07: when `a1` was lost, Patroni promoted `a2` over `b1` at the same position in 7 runs of 7 |
| tag `nosync` | not set | verified in the code: a `nosync` copy never acknowledges; it is not used here |

Patroni 4.0.7 has no tag that prefers a synchronous standby by site. Read
in its code: it sorts the candidates by synchronous state and position.
So the rule "the other centre must have each write" comes from waiting
for both standbys, not from a preference. The commit latency is then the
round trip to the other centre, which the rule requires anyway.

To verify by a real test, with 2 centres and the tie-breaker:

1. When `b1` is down, Patroni lowers the line to `ANY 1 (a2)`, writes
   continue, and keel sends the alert.
2. When `b1` returns, Patroni adds it to the line only after it caught
   up.
3. When the whole primary centre is lost, `b1` and the tie-breaker make
   the etcd majority. `b1` takes the primary role by itself, with every
   acknowledged write.
4. When the primary node alone is lost, `a2` or `b1` takes the role, and
   no acknowledged write is lost.
5. A partition of each centre, and the loss of the tie-breaker.

**Result, 2026-12-07** (evidence
`evidence/2026-12-07-patroni-two-centres-real-test.md`, with the
tie-breaker in the simulated third zone): points 1 to 5 are verified,
and no acknowledged write was lost in any case. One consequence is now
measured: after the loss or the cut of the whole primary centre, `b1`
takes the role with every acknowledged write, but it is the only copy
left. With `synchronous_mode_strict` it does not commit alone, so writes
wait until a copy of the primary centre follows it again: 85 s after the
power came back in one run, and 340 s after a cut healed in another,
because the copy needed `pg_rewind` over the slow link. keel keeps the
strict mode: no copy commits alone. The third data centre (point 4)
removes this wait. Until then it is a named limit of the 2-centre
layout, beside the double failure above.

**Amendment 2026-12-07 (decided by the orchestrator, delegated by the
maintainer): a whole-centre loss moves with no wait.** The wait above is
not accepted. In 2-centre mode keel writes `synchronous_mode: true`,
`synchronous_node_count: 2`, and no `synchronous_mode_strict`:

- while both other copies are up, each commit waits for both, so every
  acknowledged write is on all 3 copies;
- when copies are out, the leader waits for the copies that are left.
  When none is left, it commits alone, and keel sends the alert
  "commits in one centre only" when this starts, each hour while it
  lasts, and when it ends;
- after the loss of the primary centre, `b1` takes the leader key with
  the etcd majority (its own voter and the tie-breaker) and commits
  with no other copy. An old primary that does not hold the leader key
  demotes itself, so two primaries cannot acknowledge writes.

Named limits of this amendment, in 2-centre mode:

1. A copy that commits alone holds the only copy of those writes. A
   second failure of that copy before another copy returns loses them.
   This is the case after a whole-centre loss (the survivor), and also
   when both standbys are down at once (the primary commits alone).
2. The rule "no copy commits alone" (above, and point 2 of "The rule
   that makes 3 copies safe") holds in 3-centre mode only. With 3
   centres a centre loss leaves 2 copies, and keel keeps the strict
   quorum `ANY 1 (the other two)`.

The real test of this amendment (centre loss and centre cut, 0
acknowledged writes lost and the first write within 60 s) is to do.

**Result of the amendment, 2026-12-08** (evidence
`evidence/2026-12-08-patroni-two-centres-keel-deb-real-test.md`, keel
installed from its .deb): the loss of the primary centre moved to `b1`
at 23.2 s with the first write at 32.4 s, and its cut at 38.0 s with the
first write at 39.7 s. 0 acknowledged writes were lost in 11 cases. With
`b1` out and then the primary centre lost, `b1` started alone and
refused the role, as point 3 requires.

**Amendment 2026-12-08 (keel issue 410): the copy that is no etcd voter
has a local gateway.** `a1` is a data copy and no voter, so it has no
etcd gateway of its own. Patroni 4.0.7 reads etcd's version from its
first host only when it starts, and exits when that host does not
answer; after a failure it stays on the host it moved to, also in the
other centre. With `a2` down, Patroni on `a1` restarted 8 times in 90 s.

On such a copy, when haproxy is installed, keel starts
`keel-patroni-gateway.service`: a TCP proxy on `[::1]:23780`, which is
Patroni's only etcd host. It sends the TLS stream unchanged to the
gateway of the voter of its centre, and to the other gateways as
backups, one at a time. It checks each gateway's `/health` with
Patroni's client certificate each second, and moves the open streams
back when the voter of its centre is healthy again. keel restarts a
replica's Patroni once when its etcd hosts change, as a reload does not
apply them. A leader's Patroni is reloaded, and keel restarts it at the
first apply that finds it a replica.

haproxy comes with the Patroni path only (decided 2026-12-09). Patroni
is opt-in (`replication.manager: patroni`), so a plain PostgreSQL node
does not carry haproxy, and the layer `keel-postgresql` does not depend
on it. keel only suggests it, and keel never runs apt. A separate
package `keel-patroni` that depends on `patroni`, `python3-etcd` and
`haproxy` is the way to install them together; it is not made yet. On a
copy that is no voter and has no haproxy, keel keeps the old hosts, and
`keel spec apply` and `keel diff` end with a refusal that names the
package. A voter needs no haproxy.

Result (evidence
`evidence/2026-12-08-patroni-local-gateway-of-the-non-voter.md`, keel
0.23.164 from its .deb): with `a2` down, 0 restarts; when `a1` leads and
etcd on `a2` is frozen, `a1` keeps the leader key with a loop gap of
6 s. Round 2 (head `b0a4c8c`): loop gaps of 3.99 s to 4.91 s with the
proxy against 2.48 s to 4.92 s with the direct hosts; the restart of a
leader's Patroni waits until it is a replica; at a cold start with `a2`
down, Patroni exits once. Named limit: a proxy that does not run takes etcd from Patroni on
that copy, as a stopped gateway does on a voter.

### 4. When the third data centre exists

One data copy goes to the third centre, and the etcd voter of the
tie-breaker moves there or stays as a fourth site. The commit line is
`ANY 1 (the other two)`, as measured in the evidence of this note.

### 5. The first write after a move: fix before production

The first write after a move came 49 s to 213 s after the failure, in
both forms. A replica that follows the new primary reads the current WAL
segment again over the slow link. This is the first work item. Test
smaller WAL segments (`initdb --wal-segsize=1`) and the settings that
change the restart point of the stream, then measure again.

**Result, 2026-12-07** (evidence
`evidence/2026-12-07-first-write-after-a-move-wal-segment-real-test.md`):
the replica copies up to 2 segments again, once per timeline. With
16 MB segments the first write came 250.2 s and 418.8 s after the loss
of the primary node (at 51 % and 91 % of the segment). With 1 MB
segments it came 26.2 s to 43.6 s after it, at positions from 3 % to
96 % of the segment; the time to a new primary was 21.4 s to 24.9 s of
that. No acknowledged write was lost. keel's Patroni path makes each
new cluster with `initdb --wal-segsize=1`.

### 6. MariaDB

MariaDB uses semi-synchronous replication with the same 2-centre rule,
after PostgreSQL. Galera is not chosen: each commit waits for the whole group. A rejoin
after a cut can be a full copy over the slow link.

A MariaDB primary waits for any one semi-synchronous replica, and it has
no setting to name which one. So the rule needs keel: `a2` has
`rpl_semi_sync_slave_enabled = OFF` while `b1` is up, and keel turns it
on when `b1` is down, with the alert. This is to verify by a real test,
with the other settings in "The answer for MariaDB".

### 7. Real tests until the third data centre exists

Until a third data centre exists, each real test simulates 3 zones:

- 2 zones on BR1 and 1 zone on BR2. One of the 2 BR1 zones is the
  simulated third zone;
- each pair of zones has its own netem profile, as between 3 regions:

| Between | Delay | Loss |
| --- | --- | --- |
| BR1 zone and BR2 zone | 250 ms | as in the evidence of this note |
| simulated third zone and BR1 zone | 180 ms ± 30 ms | 1 % |
| simulated third zone and BR2 zone | 120 ms ± 20 ms | 0.5 % |

- a profile that differs per destination needs a netem class per
  destination address on the host side of each veth (a `prio` qdisc with
  `u32` filters), not one netem qdisc for the whole veth;
- the loss of a zone is a power-off of all CTs of that zone at the same
  time.

The Patroni path (point 2), the 2-centre layout (point 3) and the fix of
the first write (point 5) are tested in this way. The simulated zones do
not replace the tie-breaker in production: production still needs the
independent tie-breaker of point 3, outside BR1 and BR2.

### Work list, in order

1. The first write after a move: test smaller WAL segments and the
   stream settings at the netem profile of the evidence. The target is a
   time close to the time to a new primary.
2. The tie-breaker: rent the VPS, put the etcd voter, the observer and
   the DNS server on it, and test the loss of each site.
3. The Patroni path in keel: the declared configuration, the packages,
   the VIP callback and the alert of the fallback. The service checks of
   0045 section 11 use the API of Patroni.
   **State, 2026-12-07:** keel pull request 376 (keel 0.23.129): the
   spec key `database.server.replication.manager: patroni`, Patroni's
   file from the spec, the VIP through the callback and keel's role
   loop, the fallback alert, etcd's gateway on its own listener. Still
   by hand: the etcd user and role of Patroni, its client certificate
   without a CN, and the voter set (one voter per centre). Open: an
   allowlist for Patroni's REST API, keel's firewall for its ports, and
   the service checks of 0045 section 11 through Patroni's API (keel
   issue 391).
   **State, 2026-12-08:** keel pull request 404 (keel issue 391, not
   merged) makes the etcd user and role, the client certificate, the
   voter set, the allowlist and the firewall; the evidence of
   2026-12-08 ran with it. Open: keel issues 405 to 408 and 410, and the
   service checks through Patroni's API.
4. The real test of the 2-centre layout (the 5 cases of point 3), and the
   same cases as the evidence of this note.
   **State, 2026-12-08:** done again with keel from its .deb and the
   amended rule (evidence
   `evidence/2026-12-08-patroni-two-centres-keel-deb-real-test.md`):
   each case of a single failure passes the 60 s rule, the centre loss
   and cut included, with 0 acknowledged writes lost. In the fallback
   case (`b1` out, then the primary centre lost) writes wait for the
   primary centre, by the design. A client that does not use the VIP
   stays on a frozen primary (a named limit).
   **State, 2026-12-07:** done in the simulated zones (evidence
   `evidence/2026-12-07-patroni-two-centres-real-test.md`): 0
   acknowledged writes lost in 14 runs, a move by itself in each case
   that needs one, and the first write within 60 s except after the loss
   or the cut of the primary centre (point 3, "Result").
5. The move of a current keel pair to Patroni, with its own real test.
   Until then the present pair code stays in production.
   **State, 2026-12-08 (later):** rehearsed by hand (evidence
   `evidence/2026-12-08-patroni-move-of-a-keel-pair.md`): a keel pair
   moved with a dump into a new Patroni cluster (1 MB WAL segments),
   the old etcd voters kept, and the pair's VIP as Patroni's VIP. Writes
   stopped for 56.8 s, and 0 acknowledged writes were lost. Still to
   do: a keel command for the move, the change of local clients to the
   VIP, and keel issues 405, 406, 411 and 412.
   **State, 2026-12-08:** not started. Item 4 now passes; the move is
   the next work, after keel pull request 404 is merged.
   **State, 2026-12-07:** not started. Item 4 does not meet the 60 s
   rule for the loss of the primary centre, and the etcd parts of item 3
   are still by hand. The move must also make each cluster again with
   1 MB WAL segments (`pg_resetwal --wal-segsize=1` and new base backups).
6. The third data centre: one copy, `ANY 1 (the other two)`, and its
   real test.
7. MariaDB: semi-synchronous replication with the 2-centre rule, and its
   real test.

## What this amends

- **0054**: with Patroni, the commit line comes from Patroni. In
  2-centre mode it waits for the copy in the other centre (point 3). In
  3-centre mode it is `ANY 1 (the other two)`. The fallback of 2026-11-06
  and the statement of 2026-12-06 stay only for the present keel pair
  code, until the move of point 2.
- **0057**: in 2-centre mode the etcd witness becomes the tie-breaker of
  point 3, outside BR1 and BR2, with the observer and one DNS server. In
  3-centre mode a data copy in the third centre holds the third etcd
  voter.
- **0045, section 11**: limit 2 applies only to a double failure. The
  service checks call the API of Patroni for a move of PostgreSQL.
- **0031**: the synchronous commit of a PostgreSQL pair becomes the
  commit rule of point 3, then a quorum commit in 3-centre mode.

## The questions of the proposal, answered

The proposal of 2026-12-06 asked 4 questions. The answers of 2026-12-07:

- Question 1: form B, Patroni.
- Questions 2 and 3: a 2-centre layout now, with a tie-breaker. A data
  copy in the third centre later.
- Question 4: MariaDB with semi-synchronous replication after
  PostgreSQL, not Galera.
