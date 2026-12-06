# Evidence: three PostgreSQL copies with a quorum commit, form A and form B (decision 0101)

Date: 2026-12-06. Sites: the BR1 test VM and the BR2 test VM, nested
Proxmox VE. The time zone is UTC. For decision 0101 (proposed). No keel
code changed, and no package went to an APT suite.

No secret is in this file. The passwords of the test clusters are not
shown. The addresses of the test VMs and of the test containers are not
shown. The `fd71:7::/64` addresses below are the private addresses of the
test WireGuard network, which no longer exists.

## Question

A `cloud_advanced` pair holds 2 data copies. With 2 copies there is always
a case where the pair must choose between a loss of acknowledged writes and
no move (keel issues 366 and 368, the amendment of 0054 of 2026-12-06,
0045 section 11). The maintainer asked for a third copy that decides by
quorum. The questions:

1. With 3 copies, one per site, and `synchronous_standby_names = 'ANY 1
   (the other two)'`, what is the commit latency at about 250 ms between
   sites?
2. Do writes continue when 1 copy is down? Do they stop, with no commit
   alone, when 2 copies are down?
3. When the site of the primary is lost or cut off, does the pair move by
   itself, how fast, and is an acknowledged write lost?
4. Is the answer the same for form A (an election on etcd in the way of
   keel) and for form B (Patroni from Debian)?

## Result

| Case | Form A (keel-like election, a prototype) | Form B (Patroni 4.0.7) |
| --- | --- | --- |
| Commit latency, 3 copies up, primary on BR1, 400 commits | p50 263 ms, p90 282 ms, p99 518 ms | p50 261 ms, p90 274 ms, p99 466 ms |
| Commit with `synchronous_commit = local`, same node | p50 1.4 ms | p50 1.4 ms |
| Commit latency, one copy at 135 ms, the other at 255 ms | not run | p50 147 ms, p90 238 ms, p99 301 ms |
| 1 replica down: writes | **continue**: 261 acknowledged, 0 errors, longest gap 1.6 s; p50 292 ms, p99 1114 ms | **continue**: 267 acknowledged, 0 errors, longest gap 1.8 s; p50 298 ms, p99 1025 ms |
| 2 replicas down: writes | **stop**: 0 acknowledged while they were down (63 s), no commit alone; first write 15 s after the copies returned (no netem on the restarted copies) | **stop**: 0 acknowledged while they were down (68 s), no commit alone; first write 13 s after the copies returned (no netem on the restarted copies) |
| Site loss, primary on BR1 | claim 26.6 s, first write 49.5 s, **0 lost** of 2486 | see the note under the table |
| Site loss, primary on BR2 | see the note under the table | promotion 21.7 s, first write 178.1 s, **0 lost** of 1807 |
| Site loss, primary on BR1, second run | not run | does not count for the times: `qa` still had the `pg_hba` defect (see below); promotion 24.3 s, first write 178.7 s, **0 lost** of 1268 |
| Partition of the primary (cut from both other sites) | old primary stopped at 8.6 s; claim 27.6 s; first write 64.4 s; **0 acknowledged by the old primary after the cut; 0 lost** | old primary demoted itself at 9.0 s (done at 15.7 s); promotion 23.4 s; first write 202.1 s; **0 acknowledged by the old primary after the cut; 0 lost** of 2454 |
| The agent of the primary frozen (SIGSTOP), PostgreSQL up | old primary acknowledged 53 writes for 21.4 s, then none; claim 28.4 s; the client stayed on the old primary until the agent continued at 79.5 s; **0 lost** of 3583 | old primary acknowledged 56 writes for 22.3 s, then none; promotion 29.8 s; the client stayed on the old primary until the agent continued at 79.3 s; first write on the new primary 171.9 s; **0 lost** of 2933 |
| A lagging copy, then site loss of the primary | the copy that was not behind claimed at 21.9 s; first write 64.5 s; **0 lost** of 4069 | the copy that was not behind was promoted at 24.3 s; first write 213.4 s; **0 lost** |
| Final check, every acknowledged write on every copy | done at each case on the copies that were up | 4008 acknowledged, 0 missing on each of the 3 copies |

Times are from T0, the moment of the kill, the cut or the SIGSTOP. "Claim"
and "promotion" are the moment when a new primary takes the leader key.
"First write" is the first write that the writer saw acknowledged by the
new primary.

Two runs show no move, and they do not count as results. Each was a
defect of this test set-up, not of the design, and each is fixed:

- Form A, site loss of BR2 (21:32): the prototype detached each replica
  again and again and never compared the positions. After the fix of the
  prototype the pair moved. No write was lost (488 acknowledged).
- Form B, site loss of BR1 (22:14): the `pg_hba` of the test set-up had no
  line for a replication connection from `::1`. Patroni could not read the
  timeline of a replica and did not elect. After the fix the pair moved.
  No write was lost (713 acknowledged). The fix did not reach `qa`, which
  was down at that time, so `qa` still had the defect in the next run
  (22:20). That run counts for the loss, not for the times.

### What the results say

- **No acknowledged write was lost in any case, in either form.** With a
  quorum commit, a commit waits for 1 of the 2 other copies. When the
  primary is lost, the 2 other copies together hold every acknowledged
  write. In the lagging case, both forms elected the copy with the newest
  position. Both forms also have a rule to refuse a move while the
  position of such a copy is not known (the prototype's rule, Patroni's
  quorum vote). That refusal was not tested.
- **No copy committed alone.** The synchronous line never became empty.
  With 2 copies down, writes stopped, and the primary stopped (form A) or
  demoted itself (form B). The fallback of 2026-11-06 and the statement of
  2026-12-06 are not used.
- **The commit latency is the round trip to the nearest other copy.** At
  250 ms to both other copies, p50 is 261 ms to 263 ms. With one copy at
  135 ms, p50 is 147 ms. A slow or lossy path shows in p99: 466 ms to
  518 ms with both copies up, about 1.1 s with only 1 other copy up.
- **The election takes 22 s to 30 s in both forms.** The lease TTL of
  20 s sets it. Both forms used the same TTL.
- **The time from the promotion to the first write was long, in both
  forms.** See "The first write after a promotion".

## Machines

| CT | Site | Use |
| --- | --- | --- |
| 9471 | BR1 test VM | copy `qa`, etcd member |
| 9472 | BR2 test VM | copy `qb`, etcd member |
| 9473 | BR1 test VM | copy `qc`, etcd member, in place of a third site |
| 9474 | BR1 test VM | the writer, outside the 3 sites |

- Debian 13 containers (`debian-13-standard_13.6-1`), unprivileged, 2
  cores, 2 GB RAM, 8 GB disk each.
- **BR3-THIN did not answer** (ssh and ping timed out at 20:2x, 21:1x and
  22:0x). The third copy `qc` ran on the BR1 test VM, with the same netem
  delay as a real third site. A whole-site loss of BR1 therefore stopped
  only the CT of the primary, not `qc`. The third site is simulated. The test with the primary on BR2
  stopped a CT on a different physical machine.
- Packages from Debian 13: `postgresql-17 17.12-0+deb13u1`, `etcd-server
  3.5.16-4`, `patroni 4.0.7-3~deb13u1`, `python3-etcd 0.4.5-6`.
- A WireGuard network between the 4 CTs, because one of the test VMs takes
  no inbound TCP connection. The MTU of the tunnel is 1380. etcd and
  PostgreSQL listen only on the tunnel, and an nftables table drops their
  ports from other interfaces.
- netem on the host side of the veth of each copy: `delay 125ms 12ms loss
  1%`. The round trip between 2 copies was 248 ms to 275 ms, mean about
  255 ms, measured with ping before each case. The writer CT had no netem.
- etcd: 3 members, one in each copy, heartbeat 300 ms and election
  timeout 5000 ms (the values of keel `etcdconf.py`).
- On each copy: `net.ipv4.tcp_retries2 = 5` (the value of keel),
  `wal_receiver_timeout = 15s`, `wal_sender_timeout = 15s`,
  `wal_log_hints = on`, `wal_keep_size = 1GB`, no replication slots.
- Clocks: the CTs use the clock of their VM. Both VMs keep their clocks
  with chrony.

### Form A: a prototype in the way of keel

keel cannot run 3 data copies today. Its pair code has one standby name
(`FIRST 1 (keel)`), one replication slot `keel`, and a VIP controller for
2 members. So form A is plain PostgreSQL with a test agent of about 300
lines in Python, `qctl.py`, one on each copy. It is not keel code. It
copies keel's values and keel's claim, and it adds what keel lacks for 3
copies:

- the lease of the agent has a TTL of 20 s and a renewal every 1 s to
  2 s; a renewal counts only when a put through raft returns;
- a leader with no renewal that the majority confirmed for 6 s stops
  PostgreSQL at once (`pg_ctlcluster ... stop -m immediate`);
- each copy has a fixed line `synchronous_standby_names = 'ANY 1 (the
  other two)'`, which no agent changes;
- when the leader key is gone, each replica first stops its walreceiver
  (`primary_conninfo = ''`), then writes its position to etcd;
- a replica claims only when it sees the position of each copy except the
  old leader, every one of them detached, and its own position is the
  highest; the claim is an etcd transaction on an absent key with an
  epoch counter, as keel does;
- an old leader that comes back while no other copy claimed claims again
  (the rule of keel issue 360);
- an old leader that comes back after another claim rejoins with
  `pg_rewind`, or with `pg_basebackup` if the rewind fails 3 times.

The prototype needed 6 fixes during the test. Each is a thing that keel
must do right for 3 copies:

1. Keep the lease of the agent across a restart. Without it, a restart of
   the agent on the leader moved the pair (20:52 and 20:53). No write was
   lost.
2. Count a renewal only when a write through raft returns. A keepalive
   that a member answers alone is not a confirmation. Before the fix the
   leader stopped 13.8 s after the cut, not 7 s.
3. Detach each replica before the positions are compared. This is the
   rule that makes the frozen agent safe.
4. Do not detach again after a detach (the defect of 21:32).
5. Give `pg_rewind` a connection timeout of 20 s at 250 ms. With 5 s it
   failed, and the copy took a full reseed.
6. Give a standby that is not consistent yet its `primary_conninfo` in
   the file, not by SQL. Before the fix the agent restarted it in a loop.

### Form B: Patroni

`/etc/patroni/kq.yml` on each copy, `patroni@kq.service` from the Debian
package:

```
etcd3: hosts on the 3 copies (the tunnel addresses)
bootstrap.dcs:
  ttl: 20
  loop_wait: 2
  retry_timeout: 9
  synchronous_mode: quorum
  synchronous_mode_strict: true
  synchronous_node_count: 1
  check_timeline: true
  postgresql.use_pg_rewind: true
postgresql.use_unix_socket: true
callbacks: on_start, on_stop, on_role_change (a script that writes a line)
watchdog.mode: off
```

Patroni wrote `synchronous_standby_names = 'ANY 1 (qb,qc)'` with 3 copies,
`'ANY 1 (qb)'` with 1 replica down, and `'ANY 1 (*)'` just after a
promotion, until the quorum state was written again.

What the Debian package needs:

- `apt-get install patroni` did not install `python3-etcd`. The
  dependency is an alternative, and apt took another one. Without
  `python3-etcd`, Patroni says "Can not find suitable configuration of
  distributed configuration store". Install `python3-etcd` explicitly.
- `vip-manager` in Debian 13 is version `1.0.2-9+b9`. Its binary has the
  etcd v2 client and no v3 client. Patroni with `etcd3` writes v3 keys, so
  this `vip-manager` cannot follow it. A VIP for form B comes from the
  `on_role_change` callback, which keel can implement.
- The watchdog was off. A CT has no `/dev/watchdog` of its own: the
  kernel is the host's. See "Not tested".

## How the cases were measured

- The writer on CT 9474 inserts one row each 0.2 s into `app.t`, through
  libpq with `host=` the 3 copies and `target_session_attrs=read-write`.
  An `ok` line is written only after the commit returned with no warning.
  A commit that takes more than 5 s is given up and is not counted.
- At the end of each case, each value of each `ok` line was looked for on
  each copy that was up (`check.py`). "missing" is an acknowledged write
  that a copy does not have.
- Commit latency: `lat.py` on the primary through the local socket, one
  insert per commit, in a loop.
- Site loss: `lxc-stop -k` of the CT of the primary, on its VM. Before
  each site loss the etcd leader was moved to a copy that stays up
  (`etcdctl move-leader`), so the election of the database does not wait
  for an etcd election.
- Partition: an nftables table in the primary that drops all traffic on
  the tunnel to and from the 2 other copies. The writer still reached the
  primary.
- Frozen agent: `pkill -STOP` of the agent (`qctl.py`, then `patroni`) on
  the primary, `pkill -CONT` after about 80 s.
- Lagging copy: an nftables table in one replica that drops the
  replication stream from the primary (etcd stays up), 45 s of writes, then
  `lxc-stop -k` of the primary.
- Before each case: 3 etcd members healthy, netem on the 3 veths, the 3
  round trips about 250 ms, 2 standbys streaming. After a case that
  restarted a CT, netem was put back, because `pct start` makes a new
  veth. The copy that rejoined copied its data with netem off, to save
  time. Each case started with netem on all 3 copies. The recovery after
  2 copies returned had no netem on the 2 restarted copies.
- Number of runs: one run for each case and form, and a second run of the
  site loss in form B.

## The first write after a promotion

In every move, the first write came 20 s to 190 s after the promotion. A
commit needs 1 replica. The replica that follows the new primary restarts
its stream at the start of the current 16 MB WAL segment, on the old
timeline, then again on the new one. PostgreSQL requests a stream from a
segment boundary. In form A, `qc` read 0.65 MB to 1.33 MB again in 9 s to
17 s, twice. In form B, a replica had 3.8 MB to read at the promotion, at
about 25 kB/s.

The throughput between 2 copies with this netem profile was 25 kB/s to
80 kB/s (`ss -ti`: `cwnd` 10 to 16, `reord_seen` above 1000). The jitter of
netem reorders packets, and TCP takes the reordering as loss. Earlier keel
evidence measured 110 kB/s at the same profile. A real path with less
reordering moves more, but the time still depends on where the position
is in the segment.

The cause of the larger re-read in form B was not proven. Both forms use
the same PostgreSQL behaviour. To test next:

- `initdb --wal-segsize=1`, so that a re-read is at most 1 MB;
- the real third site, to measure the real throughput.

## Other findings

- **The MTU of the tunnel.** With the default WireGuard MTU of 1420, a
  full-size packet did not cross the path between the test VMs. A bulk
  copy in one direction nearly stopped (3 MB in 5 minutes). With MTU 1380
  it worked. keel already has `keel
  network mtu`; a test network without it shows this fault.
- **A stall of 68.7 s with 1 replica down (20:55, before the MTU fix and
  before `tcp_retries2 = 5`).** The stream to the only replica stopped
  until `wal_receiver_timeout` (60 s then) ended it. A rerun after both
  changes showed no stall: the longest gap was 1.6 s. The cause is not
  proven. Every later `terminating walreceiver due to timeout` line came
  from a cut that the test made on purpose.
- **A reseed over the netem link is slow.** The reseed of a 31 MB database
  took about 7 minutes. Without netem, `pg_rewind` took about 4 s. Under
  netem, one rewind had not finished after 4 minutes; the test then
  removed netem for each rejoin.
- **A client that stays on the old primary.** When the agent of the
  primary is frozen, PostgreSQL still answers "read-write". Its commits
  wait, because both replicas detached, and the client does not leave it.
  The client reached the new primary only after the agent continued and
  stopped the old primary. In keel the VIP controller is the agent, so the
  VIP would stay on the old node in the same way.
- **Resources of a copy at the load of this test**: etcd 74 MB to 84 MB
  RSS, PostgreSQL 57 MB to 81 MB, Patroni 39 MB to 41 MB, the agent of form
  A about 24 MB. The etcd data was 125 MB, the PostgreSQL data 208 MB
  (with `wal_keep_size`).

## Not tested

- A real third site: BR3-THIN was off line.
- The refusal: the newest copy with PostgreSQL down and etcd up when the
  primary is lost. Both forms must then wait.
- A site loss that takes the etcd leader with it. Before each site loss
  the etcd leader was moved away.
- How Patroni stops the acknowledgements of a frozen primary. In the one
  run, the acknowledgements stopped when the lease ended; the mechanism
  in Patroni was not observed.
- More than one run per case, except the site loss in form B.
- The kernel watchdog (softdog). A CT cannot have its own: a softdog in a
  CT resets the whole VM. A watchdog needs a copy in a VM.
- A clock jump. The leases of etcd count on the etcd leader's monotonic
  clock, in both forms.
- etcd with TLS and authentication, and keel's mesh.
- The move of an existing keel pair to 3 copies.
- MariaDB.
- A VIP. The writer used the multi-host connection of libpq.

## Clean-up

The CTs 9471 to 9474 are destroyed. The proxy entries of the 3 BR1
addresses are removed. No netem of this test remains. `pct list` after
the clean-up shows no CT in 9470 to 9499 on either VM, only the CTs of
other work. The template `debian-13-standard_13.6-1_amd64.tar.zst` stays
in the template store of the BR2 test VM.
