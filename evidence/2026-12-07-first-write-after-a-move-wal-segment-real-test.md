# Evidence: the first write after a move, with 16 MB and 1 MB WAL segments (decision 0101, work item 1)

Date: 2026-12-07. Sites: the BR1 test VM and the BR2 test VM, nested
Proxmox VE. The time zone is UTC. For decision 0101, work item 1. No
package went to an APT suite.

No secret is in this file. The passwords of the test cluster are not
shown. The addresses of the test VMs and of the test containers are not
shown. The `fd71:8::/64` addresses are the private addresses of the test
WireGuard network, which no longer exists.

## Question

In the real test of 0101 (evidence of 2026-12-06), the first write after
a move came 49 s to 213 s after the failure. The time to a new primary
was 22 s to 30 s. The cause in that evidence: a replica that follows the
new primary asks for the stream from the start of its current WAL
segment, and a commit waits for that replica.

1. Does the time grow with the position in the 16 MB segment?
2. With `initdb --wal-segsize=1` (1 MB segments), is the first write
   after a move close to the time to a new primary?

## Result

| Run | WAL segment | Position in the segment at the kill | New primary | New primary to first write | First write (from T0) | Acknowledged writes lost |
| --- | --- | --- | --- | --- | --- | --- |
| base16-r1 | 16 MB | 15.27 MB (91 %) | 30.0 s | 388.8 s | **418.8 s** | 0 of 111 |
| base16m-r1 | 16 MB | 8.52 MB (51 %) | 24.6 s | 225.6 s | **250.2 s** | 0 |
| seg1-r1 | 1 MB | 0.96 MB (96 %) | 24.9 s | 13.3 s | **38.2 s** | 0 of 106 |
| seg1c-r1 | 1 MB | 0.84 MB (84 %) | 23.0 s | 20.6 s | **43.6 s** | 0 |
| seg1c-r2 | 1 MB | 0.77 MB (77 %) | 24.3 s | 10.3 s | **34.6 s** | 0 |
| seg1b-r1 | 1 MB | 0.09 MB (9 %) | 22.8 s | 9.4 s | **32.2 s** | 0 of 76 |
| seg1b-r2 | 1 MB | 0.03 MB (3 %) | 21.4 s | 4.8 s | **26.2 s** | 0 |

T0 is the kill of the CT of the primary (`lxc-stop -k`). "New primary" is
the line "promoted self to leader" of Patroni. "First write" is the first
write that the writer saw acknowledged by the new primary.

### What the results say

- **With 16 MB segments the time grows with the position in the
  segment.** At 91 % of the segment the first write came after 418.8 s,
  at 51 % after 250.2 s. The time from the new primary to the first
  write is about the time to copy the start of the segment twice over the
  link (see "Why twice").
- **With 1 MB segments the first write came 26.2 s to 43.6 s after the
  kill**, at positions from 3 % to 96 % of the segment. The time from the
  new primary to the first write was 4.8 s to 20.6 s. The target of
  0101, "a time close to the time to a new primary", is met: the move
  itself (21.4 s to 24.9 s) is now the larger part.
- **No acknowledged write was lost in any run.** Every acknowledged
  value was on both copies that stayed up.
- **The 60 s limit of the test rule of work item 4 is met** in every run
  with 1 MB segments, with a margin of 16 s at the worst position.

### Why twice

The old primary is gone. The copy that stays a replica (`b1`) was on the
old timeline. It asks the new primary for the timeline history, then for
the stream of the old timeline from the start of its segment, up to the
switch point. Then it asks again for the new timeline, from the start
of the same segment. PostgreSQL always starts a stream at a segment
boundary. So the replica copies up to 2 segments again before its
position reaches the first new commit. A commit of the new primary
waits for that replica, because the copy in the other centre must have
each write (0101, point 3). With 1 MB segments the copy is at most
2 MB, and with 16 MB segments at most 32 MB.

The link carried about 60 kB/s to 80 kB/s at the netem profile (250 ms,
1 % loss each way, jitter 12 ms). This agrees with the throughput of TCP
at that loss and round trip. A real path with less loss and no
reordering carries more, but the profile of the test is the design case.

## Set-up

| CT | Site | Zone | Use |
| --- | --- | --- | --- |
| 9481 | BR1 test VM | A | copy `a1`, the primary at T0 |
| 9482 | BR1 test VM | A | copy `a2`, etcd member |
| 9491 | BR2 test VM | B | copy `b1`, etcd member |
| 9483 | BR1 test VM | C (the simulated third zone) | etcd member only, the tie-breaker |
| 9489 | BR1 test VM | none | the writer |

- Debian 13 containers (`debian-13-standard_13.6-1`), unprivileged, 2
  cores, 2 GB RAM, 8 GB disk. Packages from Debian 13:
  `postgresql-17 17.12-0+deb13u1`, `patroni 4.0.7-3~deb13u1`,
  `python3-etcd 0.4.5-6`, `etcd-server 3.5.16-4`.
- The 2-centre layout of 0101, point 3: 2 copies in zone A, 1 in zone
  B, one etcd voter per zone (`a2`, `b1`, the tie-breaker in zone C).
- Patroni: `synchronous_mode: quorum`, `synchronous_mode_strict: true`,
  `synchronous_node_count: 2`, TTL 20 s, `loop_wait` 2 s,
  `retry_timeout` 9 s, `use_pg_rewind`, `use_slots`,
  `wal_receiver_timeout` and `wal_sender_timeout` 15 s, `wal_keep_size`
  1 GB. The 1 MB runs add `initdb: wal-segsize: '1'`.
- A WireGuard network between the CTs (MTU 1380). netem per destination
  on the host side of each veth (0101, point 7: a `prio` qdisc and `u32`
  filters on the outer source address), one-way values: zone A to zone
  B 125 ms ±12 ms 1 % loss; zone C to zone A 90 ms ±15 ms 1 %; zone C to
  zone B 60 ms ±10 ms 0.5 %. The writer had no netem. Before each run
  the script checked the number of netem classes on each veth, and
  measured the round trip `a2` to `b1` (254 ms to 322 ms, mean of 10 to
  20 pings).

## How each run was measured

1. A new cluster (`initdb` with the segment size of the run), netem off
   while the copies seed.
2. On the primary: `pg_switch_wal()`, then rows into a table until the
   position is at the chosen part of the segment; both standbys replay
   up to it. netem on.
3. The writer on CT 9489 inserts one row each 0.2 s through libpq with
   the 3 copies and `target_session_attrs=read-write`. It writes `ok`
   only after a commit that returned with no warning. A commit that
   takes more than 5 s is cancelled by the client and not counted.
4. 15 s to 20 s of writes, the position at the kill read from the
   primary, then `lxc-stop -k` of the primary.
5. After the first write on the new primary, 20 s more of writes. Each
   acknowledged value was looked for on `a2` and `b1`.

In every run (7 of 7) Patroni promoted `a2`, the copy with `failover_priority`
2, over `b1` with the same position.

The position at the kill is where the writes of step 4 left it. In two
of the 1 MB runs, the writes crossed into the next segment before the
kill, so those runs are early in the segment. The runs cover early and
late positions.

## Other findings

- **Patroni refuses `wal-segsize: 1` in `bootstrap.initdb`.** Its
  message: "only one key-value is allowed and value should be a
  string". The value must be the string `'1'`. keel writes it so
  (keel.system.patroniconf).
- **The first writer of this test did not give up a commit after 5 s.**
  In run base16-r1 it sent one commit at about T0 + 32 s, and the commit
  returned at T0 + 418.8 s. `statement_timeout` did not end the wait.
  The writer of the later runs cancels a commit from the client after
  5 s (`conn.cancel()`). The number of base16-r1 is still the time of
  the first acknowledged write.
- **The time to a new primary was 21.4 s to 30.0 s.** It comes from the
  TTL of 20 s. In run base16-r1 the first claim of `a2` failed on a read
  timeout to the etcd member of zone B, and the claim came at the next
  loop. A shorter TTL is not part of this work item.

## The decision

keel's Patroni path makes each new cluster with `initdb
--wal-segsize=1` (keel pull request 376). A cluster that exists already
keeps its segment size, and a base backup copies it. To change it,
`pg_resetwal --wal-segsize=1` runs on the stopped primary, and each
replica then needs a new base backup. The move of the current pairs to
Patroni (work item 5) must include this step. It is not tested here.

## Clean-up

The CTs of this test (9481 to 9483, 9489, 9491) are used again for work
item 4 and destroyed at its end.
