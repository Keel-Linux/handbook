# Evidence: the Patroni path of keel in the 2-centre layout, real test (decision 0101, work items 3 and 4)

Date: 2026-12-07. Sites: the BR1 test VM and the BR2 test VM, nested
Proxmox VE. The time zone is UTC. For decision 0101, work items 3 and 4,
and keel pull request 376 (keel 0.23.129). No package went to an APT
suite.

No secret is in this file. The passwords and the keys of the test are
not shown. The addresses of the test VMs and of the test containers are
not shown. The `fd71:8::/64` addresses are the private addresses of the
test WireGuard network, which no longer exists.

## Question

0101, point 3: 3 data copies, 2 in the primary centre (`a1`, `a2`) and 1
in the other centre (`b1`); one etcd voter per centre and one on a
tie-breaker. The test rule of point 7: 3 simulated zones, 2 on the BR1
test VM and 1 on the BR2 test VM.

1. Does the configuration that keel writes from the spec work with
   keel's model of etcd (TLS 1.3, a client certificate required, auth
   on, the JSON gateway on a listener of its own)?
2. The cases of work item 4: the loss of each zone, a cut of each zone,
   a frozen agent, one and two copies down, the rejoin. For each: are
   acknowledged writes lost, does the pair move by itself, and when is
   the first write after the failure?
3. The points of 0101 that were "to verify".

The pass rule of the task: 0 acknowledged writes lost, the move by
itself, and the first write after a move within 60 s. Each criterion is
reported apart.

## Result

| Case | Acknowledged writes lost | Moves by itself | First write after the failure (from T0) | Within 60 s |
| --- | --- | --- | --- | --- |
| Primary node `a1` lost, run 1 | 0 of 399 | yes, `a2` at 22.3 s | 39.0 s | yes |
| Primary node `a1` lost, run 2 | 0 of 633 | yes, `a2` at 24.4 s | 33.0 s (also through the VIP: 33.4 s) | yes |
| Zone B lost (`b1`), 2 runs | 0 of 911, 0 of 960 | no move needed | writes went on: longest gap 2.6 s | yes |
| Zone C lost (the tie-breaker) | 0 of 1010 | no move needed | writes went on: longest gap 2.0 s | yes |
| 1 copy down (`a2` stopped) | 0 of 256 | no move needed | writes went on: longest gap 1.6 s | yes |
| 2 copies down (`a2`, `b1` stopped) | 0 of 193 | no move: no copy commits alone | writes stopped until the copies returned | no, by the rule of 0101 |
| Zone B cut off | 0 of 781 | no move needed | writes went on after a gap of 16.7 s | yes |
| Zone C cut off | 0 of 226 | no move needed | writes went on: longest gap 2.1 s | yes |
| Agent of `a1` frozen, run 1 (no VIP writer) | 0 of 577 | yes, `a2` at 25.0 s | 120.2 s: the client stayed on `a1` | no |
| Agent of `a1` frozen, run 2 (keel 0.23.129) | 0 of 521 | yes, `a2` at 29.8 s | 37.9 s through the VIP, with keel's role loop every 5 s (see below) | yes in the test; not shown for the shipped units |
| Zone A cut off | 0 of 296 | yes, `b1` at 28.1 s | 518.2 s: after the heal and a `pg_rewind` | no |
| Zone A lost (`a1` and `a2`), run 1 | 0 of 1344 | yes, `b1` at 23.6 s | 244.4 s: after a copy of zone A came back | no |
| Zone A lost, run 2 | 0 of 1040 | yes, `b1` at 36.9 s | 233.3 s: 85 s after zone A was powered on | no |

T0 is the moment of the kill, the cut, the stop or the SIGSTOP. "Moves"
is the line "promoted self to leader" of Patroni. "First write" is the
first write that a writer saw acknowledged after T0 by the copy that
then held the primary role, or, where no move was needed, the longest
gap between two acknowledged writes while the failure lasted.

### What the results say

- **No acknowledged write was lost in any case.** Every acknowledged
  value was on all 3 copies at the end of each case.
- **The pair moved by itself each time the primary was lost, cut off or
  frozen.** `a2` took the role when `a1` alone failed (`failover_priority`
  2), and `b1` took it when zone A was lost or cut off. 14 runs, 0 lost. `b1` had every
  acknowledged write, because each commit waited for it (`ANY 2
  (a2,b1)`).
- **A single failure outside the primary centre does not stop writes.**
  With `b1` out or cut off, Patroni lowered the line to `ANY 1 (a2)`, and
  writes went on (0101, point 3, the fallback). With `a2` out the line
  was `ANY 1 (b1)`. With the tie-breaker out nothing changed.
- **The first write after the loss of the primary node came at 33.0 s
  and 39.0 s**, with 1 MB WAL segments (work item 1).
- **The loss or the cut of the primary centre stops writes.** `b1` takes
  the role with every acknowledged write, but it is then the only copy.
  With `synchronous_mode_strict` it does not commit alone, so writes come
  back when a copy of zone A follows `b1`. This is the rule of 0101 ("no
  copy commits alone"), not a fault. It fails the 60 s rule of the task
  in these cases. See "The decision".
- **After a cut of zone A, the rejoin needs a rewind.** `a2` had received
  WAL from `a1` that `b1` did not have, so Patroni ran `pg_rewind` of
  `a2` from `b1`. The rewind took 5 min 21 s over the link of 250 ms, and
  writes came back only after it: 340 s after the heal. After the loss of
  zone A (power off), `a2` followed `b1` with no rewind, 85 s after the
  power came back.
- **Two copies down: writes stop, and no copy commits alone.** The 18
  commits that waited more than 5 s were cancelled by the client and not
  counted.

### The frozen agent and the VIP

Run 1: Patroni of `a1` stopped (SIGSTOP), its PostgreSQL ran on. `a2`
took the role at 25.0 s. The writer with the 3 addresses stayed connected
to `a1`, whose commits waited, until the agent continued. keel's role
loop on `a1` got no answer from its Patroni and changed nothing, so `a1`
kept the VIP: at 90 s both `a1` and `a2` carried it.

keel 0.23.129 (pull request 376) fixes this: when this copy's Patroni
does not answer and another copy names a different leader, the VIP
leaves this node. Run 2, with a second writer that uses only the VIP:
the VIP was on `a2` alone at 90 s, and the VIP writer's first write on
`a2` came at 37.9 s.

These VIP times come from keel's role loop run every 5 s on each copy.
keel ships it differently: `keel-patroni-role.path` runs it at once,
but only on the copy whose role changed, and keel-database-watch.timer
runs it every 30 s. So the route of the VIP on the other copies and the
release on a frozen copy can come up to about 30 s later than in this
test. "Within 60 s through the VIP" is not shown for the shipped units.
Only the copies route the VIP: a node that is not a copy cannot use it
(keel issue 391). The writer with the 3 addresses again stayed on
`a1` (119.4 s): a client that does not use the VIP is not protected.

### The points of 0101 that were "to verify"

1. **`b1` down: the line goes to `ANY 1 (a2)`, writes go on, keel
   alerts.** Verified. Zone B lost, run 2: the line changed at T0 + 2.5 s.
   keel's watch sent "commits wait for one centre only" once, and
   "commits wait for the other centre again" once after the return. The
   alert went to a file through a stand-in of keel's alert function, not
   through `keel.monitor.alerting` and ntfy.
2. **`b1` back: Patroni adds it only after it caught up.** Verified. `b1`
   started to stream at T0 + 150.3 s, and Patroni wrote `ANY 2 (a2,b1)`
   at T0 + 154.3 s.
3. **The whole primary centre lost: `b1` and the tie-breaker make the
   etcd majority, and `b1` takes the role with every acknowledged
   write.** Verified, 2 runs, 0 lost. Writes then wait for a copy of zone
   A (above).
4. **The primary node alone lost: `a2` or `b1` takes the role, 0 lost.**
   Verified, `a2` both times, with `b1` at the same position.
5. **A cut of each centre, and the loss of the tie-breaker.** Verified:
   zone A cut (move to `b1`, 0 lost), zone B cut (fallback, 0 lost), zone
   C cut and lost (no change).

Tested later: the case below ran on 2026-12-08, and `b1` refused the
role (`evidence/2026-12-08-patroni-two-centres-keel-deb-real-test.md`).

Not tested: `b1` down (fallback to `ANY 1 (a2)`), then zone A lost, then
`b1` back alone. `b1` must then refuse the role, because it can lack the
writes of the fallback. Patroni's quorum state says so in its code; the
case was not run.

## What of keel ran

- **Ran:** the file `/etc/patroni/main.yml` that keel's
  `keel.system.patroniconf.render` wrote from a spec mapping that keel's
  validation accepted (with `use_proxies`, the VIP in the listen
  addresses, `initdb --wal-segsize=1`, `synchronous_node_count: 2`,
  `failover_priority`); keel's `keel.system.patronirole.watch` (the role
  file, the VIP on wg0, the routes of the VIP on the other copies, the
  commit alert) in a loop of 5 s on each copy, from the source of the
  pull request; keel's callback `/usr/lib/keel/patroni-callback`, which
  Patroni ran at a switchover with the arguments in the expected order
  (`main.role` held `primary` on the new leader); keel's drop-in of
  `patroni@.service`.
- **Made by hand, as keel's design says:** etcd with TLS 1.3, a client
  certificate required, auth on, users by the certificate's CN over
  gRPC, and the JSON gateway on its own listener (port 2378); the etcd
  user `keel-patroni-main` with a role on `/keel-patroni/main/` only;
  Patroni's client certificate with no CN. keel does not make these yet.
- **Not run:** `keel apply` from a .deb, the path unit
  `keel-patroni-role.path`, keel's rendering of etcd's file, the alert
  through `keel.monitor.alerting`, keel's firewall (0097: ports 8008,
  5432 and 2378 between the copies; a blocked 8008 stops the election
  with no alert), and the watchdog (the copies were CTs, where keel
  writes `watchdog.mode: off`). `database.server.dump` is refused by the
  validation without `appliance.vip`, so a Patroni database has no
  dump on the standby yet.
- **Open:** Patroni's REST API has no allowlist and no authentication,
  so a mesh peer can change its configuration. keel issue 391 lists
  this and the other open parts.

## Defects found and fixed in pull request 376 during the test

1. Patroni read etcd's member list and then asked the members' client
   URLs, which speak gRPC only (`BadStatusLine`). Fix: `use_proxies`.
2. The commit alert fired for the few seconds after a move in which the
   new leader has no synchronous standby. Fix: a state counts when two
   runs in a row see it. In run 2 of the primary loss no alert came.
3. A copy that booted before its tunnel was up stayed down: Debian's
   `patroni@.service` has `Restart=no`, and Patroni exits when no etcd
   member answers at its start. Fix: keel's drop-in, `Restart=always`.
4. The leader refused every connection to the VIP: the server listened
   on the copy's own address and `::1` only. Fix: the VIP in the listen
   addresses, with `net.ipv6.ip_nonlocal_bind`, as on a keel pair.
5. A frozen Patroni kept the VIP on the old primary. Fix: above.

One more check, on etcd 3.5.16: a request to the gateway with a client
certificate that has a CN is refused ("CommonName of client sending a
request against gateway will be ignored and not used as expected"); a
request with no client certificate is refused at TLS; a password user
with a prefix role writes in its prefix and gets "permission denied"
outside it; the gRPC listener does not answer `/v3/` over HTTP.

## Set-up

| CT | Site | Zone | Use |
| --- | --- | --- | --- |
| 9481 | BR1 test VM | A | copy `a1`, the primary at the start of each case |
| 9482 | BR1 test VM | A | copy `a2`, etcd voter of zone A |
| 9491 | BR2 test VM | B | copy `b1`, etcd voter of zone B; the VIP writer |
| 9483 | BR1 test VM | C (the simulated third zone) | etcd voter only, the tie-breaker |
| 9489 | BR1 test VM | none | the writer with the 3 addresses |

- Debian 13 containers, unprivileged, 2 cores, 2 GB RAM. Packages from
  Debian 13: `postgresql-17 17.12-0+deb13u1`, `patroni 4.0.7-3~deb13u1`,
  `python3-etcd 0.4.5-6`, `etcd-server 3.5.16-4`.
- The netem profile of 0101 point 7, per destination, on the host side
  of each veth, as in the evidence of work item 1. The script checked
  the netem classes before each case. The rejoins ran with netem on.
- Writers: one insert each 0.2 s; `ok` only for a commit that returned
  with no warning; a commit that waits more than 5 s is cancelled by the
  client and not counted. Each acknowledged value was looked for on the
  3 copies at the end of each case.
- Zone loss: `lxc-stop -k` of all CTs of the zone at the same time.
  Cut: an nftables table in each CT of the zone that drops the tunnel
  traffic to and from the other zones. Frozen agent: SIGSTOP of Patroni.
  Copies down: `systemctl stop patroni@main`.

## Faults of the test set-up

- After a power-on, a CT sometimes got no DHCPv6 address, so its tunnel
  and its etcd did not come up. The first run of the zone A loss ended
  on the timeout of the script for this reason; its numbers are not in
  the table. Run 1 in the table came after a manual start of etcd on
  `a2` (the lab's etcd had no restart; keel's etcd drop-in has one).
- In run 1 of the zone A cut (not in the table), the script asked
  `patronictl` on `a2`, which was in the minority, and it waited about
  12 minutes. The cut then lasted about 15 minutes. The run in the table
  asks `b1` first, with a timeout of 15 s.
- The sysctl `net.ipv6.ip_nonlocal_bind` was set by hand and did not
  survive the power-off of `b1`, so the VIP writer on `b1` got no answer
  in run 2 of the zone A loss. keel writes it to
  `/etc/sysctl.d/90-keel-database.conf`.
- In run 2 of the frozen agent, the case started while `b1` was still
  catching up (`ANY 1 (a2)` at T0).

## The decision

**Superseded the same day** (0101, point 3, "Amendment 2026-12-07"): a
whole-centre loss must move with no wait. keel pull request 376 now
writes `synchronous_mode: true` with no strict mode in 2-centre mode, and
the survivor commits with what is left, with an alert. The runs above
used the strict mode. The cases of the centre loss and the centre cut
must run again with the new setting. The text below is the decision as
it was before the amendment.

- keel keeps `synchronous_mode_strict` in the 2-centre layout. After the
  loss of the primary centre, `b1` takes the role with every
  acknowledged write, and writes wait until a copy of the primary centre
  follows it. To let `b1` commit alone would bring back the choice
  between availability and the acknowledged writes, which 0101 exists to
  remove. A third data centre (0101, point 4) removes this wait: a
  centre loss then leaves 2 copies.
- Work item 5 (the move of the current pairs to Patroni) does not start:
  work item 4 does not pass the 60 s rule for the loss of the primary
  centre, and keel does not yet make the etcd user, the client
  certificate and the voter set of Patroni.

## Clean-up

The CTs 9481 to 9483, 9489 and 9491 are destroyed. `pct list` on both
test VMs shows no CT in 9480 to 9499. The netem of this test went with
the veths of the CTs.
