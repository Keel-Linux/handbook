# Evidence: 0101 work item 4 again, with keel installed from the .deb and the amended commit rule

Date: 2026-12-07 21:57 to 2026-12-08 00:30. Sites: the BR1 test VM and
the BR2 test VM, nested Proxmox VE. The time zone is UTC. For decision
0101, work item 4, its amendment of 2026-12-07, and keel issue 391. No
package went to an APT suite.

No secret is in this file. The passwords and the keys of the test are
not shown. The addresses of the test VMs and of the test containers are
not shown. The `fdd9:a677:9b81::/64` addresses are the private addresses
of the test mesh, which no longer exists.

This run follows `evidence/2026-12-07-patroni-two-centres-real-test.md`.
That run used keel's Python source, made etcd's parts by hand, and used
`synchronous_mode_strict`. This run uses only what keel makes.

## Question

1. Does keel, installed from its .deb, make the whole 2-centre Patroni
   layout of 0101 from the spec: the mesh, one etcd voter per centre,
   etcd's auth, Patroni's etcd user and client certificate, Patroni's
   file, its firewall and the allowlist of its REST API?
2. With the amended rule (`synchronous_mode: true`, no strict mode, the
   survivor commits alone with an alert), do the cases of work item 4
   pass: 0 acknowledged writes lost, the move by itself, and the first
   write within 60 s?
3. The case that was not run before: `b1` out, then the primary centre
   lost, then `b1` back alone. Does `b1` refuse the role?

## The keel that ran

- The .deb `keel_0.23.150_all.deb`, sha256
  `953472cee1e282c06aa160aaae1498022ef0c3aa30d93c0faa5ef7f166d3e837`,
  built from a local merge of keel main `ee71b8c` (0.23.148, keel pull
  request 376 merged) and keel pull request 404 (keel issue 391) with
  its last fix (the etcd hosts order, below). Pull request 404 is not
  merged at the time of this file. The version number of the merged
  package will be different.
- Debian 13 packages: `postgresql-17 17.12-0+deb13u1`,
  `patroni 4.0.7-3~deb13u1`, `etcd-server 3.5.16-4`.

## How the layout was made

`deploy.sh` of the test made the layout from new CTs, with keel commands
only, except where this list says "by hand":

1. 5 CTs from the Keel images (`postgresql` for the 3 copies, `core` for
   the tie-breaker and the writer), and the .deb installed on each.
2. `keel mesh create` on `a2` (the holder of the mesh's root), then
   `keel mesh invite` and `keel mesh join` for `b1`, `c` and `w` (`w` in
   `cloud_simple` mode). The Patroni section of `a1` was declared before
   its join. keel said: "etcd: this copy of a Patroni database is no
   etcd voter, by the rule of one voter per centre; it joins etcd as a
   client". The etcd voters were `a2`, `b1` and `c`.
3. The Patroni section on `a2` and `b1` (scope `main`). The first apply
   refused to stop Debian's cluster 17/main: "Debian's cluster 17/main
   holds databases: keel does not stop it for Patroni. Move its data
   first (decision 0101, work item 5), or set its start.conf to disabled
   and stop pg_receivewal@17-main yourself". The image's database `root`
   is the cause (keel issue 406). By hand: 17/main set to `disabled` and
   stopped.
4. The next apply on `a2`, with etcd's auth still off, made the etcd
   user `keel-patroni-main` and its role on `/keel-patroni/main/` only,
   and then stopped at the Patroni step. `keel mesh etcd reissue` turned
   auth on and reported: "apply exited 16; the failed step is not
   etcd's: database.server.replication.patroni". The refusal text
   itself was cut by the log filter of the script. The unit test
   `test_with_etcds_auth_off_the_holder_signs_nothing_and_says_why`
   covers its text.
5. `keel spec apply` on `a2`, `b1` and `a1`: Patroni's client
   certificate (signed by the mesh's root, no common name), the file
   `/etc/patroni/main.yml`, the VIP sysctl, the drop-in of
   `patroni@.service`, and the start. 0 failed steps. Patroni's data
   directory is `/var/lib/postgresql/17/patroni-main`, beside Debian's
   `17/main`. The scope `main` did not collide with Debian's cluster.
6. The VIP: the first spec of the test named an address outside the
   test mesh (a fault of the test). It was corrected on the 3 copies,
   and keel rewrote Patroni's file, but it did not reload Patroni and
   did not remove the old VIP (keel issue 408). By hand: the old VIP
   removed, `systemctl reload patroni@main` and `patronictl restart
   main --force`. The cases below ran after this.

## Result

The pass rule: 0 acknowledged writes lost, the move by itself, and the
first write after a move within 60 s. The writer `w` uses the 3 copy
addresses. The VIP writer runs on `b1` and uses only the VIP. Each case
ran once with this build; the same cases ran before on a build without
the etcd hosts fix (the "rehearsal", below), with the same results.

| Case | Acknowledged writes lost | Moves by itself | First write after T0 | Within 60 s |
| --- | --- | --- | --- | --- |
| Primary node `a1` lost | 0 of 648 | yes, `a2` at 23.6 s | 24.7 s (3 addresses); 43.1 s through the VIP | yes |
| Zone A lost (`a1` and `a2`) | 0 of 2476 | yes, `b1` at 23.2 s | 32.4 s (3 addresses); VIP writer on `b1`: longest gap 33.6 s | yes |
| Zone A cut off | 0 of 3516 | yes, `b1` at 38.0 s | 39.7 s (3 addresses); VIP writer: longest gap 48.5 s | yes |
| Zone B lost (`b1`) | 0 of 927 | no move needed | longest gap 2.6 s | yes |
| Zone B cut off (the VIP too) | 0 of 999 | no move needed | longest gap 17.8 s | yes |
| Zone C lost (the tie-breaker) | 0 of 707 | no move needed | longest gap 1.7 s | yes |
| Zone C cut off | 0 of 683 | no move needed | longest gap 1.5 s | yes |
| 1 copy down (`a2` stopped) | 0 of 724 | no move needed | longest gap 1.4 s | yes |
| 2 copies down (`a2`, `b1` stopped) | 0 of 1413 | no move needed: `a1` commits alone | longest gap 1.5 s | yes |
| Agent of `a1` frozen (SIGSTOP) | 0 of 477 | yes, `a2` at 28.8 s | VIP writer: longest gap 40.8 s; 3-address writer: 118.7 s | through the VIP only |
| `b1` out, then zone A lost, then `b1` back alone | 0 of 479 | `b1` refused, as it must | writes stopped until zone A came back | no, by the design |

T0 is the moment of the kill, the cut, the stop or the SIGSTOP. "Moves"
is the line "promoted self to leader" of Patroni. Every acknowledged
value was on the 3 copies at the end of each case. The load average of
both test VMs stayed below 4.

### What the results say

- **No acknowledged write was lost in any case** (11 cases, 13 049
  acknowledged writes).
- **The loss and the cut of the primary centre now move with no wait.**
  `b1` took the role with the etcd majority of its voter and the
  tie-breaker, and committed alone. The first write came at 32.4 s and
  39.7 s. keel's watch on `b1` said "commits in one centre only, on one
  copy" (the alert of the amendment). This passes the rule that the run
  of 2026-12-07 failed.
- **2 copies down: `a1` commits alone** with the same alert, as the
  amendment says. Writes did not stop.
- **The fallback case is now tested.** `b1` was stopped and the line
  fell to `a2` only. Then zone A was stopped and `b1` was started alone.
  Patroni on `b1` reached etcd (its own gateway, with the tie-breaker
  as the majority) and logged 45 times "following a different leader
  because i am not the healthiest node" and 11 times "Lock owner: a1; I
  am b1". It did not promote. This is correct: `b1` lacked the writes
  that `a1` acknowledged with `a2` alone. After zone A came back, `a2`
  took the role, and both copies streamed again 46.8 s later.
- **The allowlist of Patroni's REST API works** (rehearsal lab, same
  code): from `w`, a mesh peer that is not a copy, port 8008 is closed
  by keel's firewall. With 8008 opened by hand for `w` only, `GET
  /patroni` gave 200, `PATCH /config` (`synchronous_mode: false`) gave
  403 "Access is denied", and `POST /switchover` gave 403.
- **`keel database promote` moves the role through Patroni** (rehearsal
  lab): on `a1`, with `b1` the leader, it reported "Patroni moved the
  leader to a1; keel moves the VIP after it" in 11.0 s. 132 writes
  during the move, 0 lost, the longest gap 4.8 s.

### Named limits seen in this run

1. **A client that does not use the VIP stays on a frozen primary.**
   The 3-address writer stayed on `a1` for 118.7 s. The VIP left `a1`.
2. **Only the copies can use the VIP.** From `w` the VIP gives "No
   route to host" (keel issue 391, item 7, open).
3. **The rejoin after a centre loss or cut is slow:** 294 s and 362 s.
   Patroni runs `pg_rewind` of the old primary from `b1` over the link
   of 250 ms. Writes go on during the rejoin.
4. **A Patroni that uses a gateway in the other centre loses some
   seconds when that centre stops** (keel issue 410). At T0 of the
   fallback case, `a1` used `b1`'s gateway: it moved there in an earlier
   case and did not go back. When `b1` stopped, `a1`'s requests failed,
   the requests to `a2`'s gateway then timed out for some seconds, and
   Patroni on `a1` wrote "promoted self to leader because I had the
   session lock" at 20.4 s. Only 41 writes were acknowledged in the
   first 30 s (about 150 are expected). In the zone B loss case (the
   same stop of `b1`), `a1` used `a2`'s gateway and the longest gap was
   2.6 s. The etcd leader at T0 was not recorded, so this run does not
   show whether keel issue 407 (the loss of the etcd leader's zone) also
   had a part.
5. **The watch's state name is not correct when a copy commits alone.**
   `keel database watch` says "commits stopped" while the leader
   commits alone; the alert text "commits in one centre only, on one
   copy" is correct. Low; to fix with keel issue 407.
6. **The hosts order helps the voters only** (keel issue 410). `a1` is
   no voter and has no gateway of its own, so its first host is `a2`'s
   gateway. When `a2`'s node is down, a restart of Patroni on `a1` gives
   the same exit loop as defect 1 below. Not tested: the case "1 copy
   down" stopped only Patroni on `a2`, not its etcd.
7. Not tested: the alert delivery through ntfy (the test has no
   `/etc/keel/monitor.json`; keel logged "no alert sent"), and the
   watchdog (CTs, where keel writes `watchdog.mode: off`).

## Defects found and fixed in keel pull request 404 during the test

1. **A copy could not start Patroni while the first etcd host of its
   file was down.** Patroni 4.0.7 reads etcd's version from the first
   host only when it starts, and exits when that host does not answer.
   Rehearsal: with zone A stopped and `b1` the leader, `systemctl
   restart patroni@main` on `b1` gave 7 restarts in 75 s, with
   `MaxRetryError` on `a2`'s gateway each time. The database of centre B
   stayed down until zone A came back, although `b1` and `c` held the
   etcd majority. Fix: keel writes the copy's own gateway first, then
   the gateways of its centre. In this run `b1`'s file starts with its
   own gateway, and the fallback case shows Patroni on `b1` running
   alone.
2. **Scope `main` used Debian's directory `/var/lib/postgresql/17/main`.**
   Patroni wrote its files into Debian's cluster and failed to start it.
   Fix: Patroni's data directory is `patroni-<scope>`.
3. **With etcd's auth off, the holder signed Patroni's certificate and
   Patroni then waited on etcd with no message.** Fix: the holder
   refuses and says that `keel mesh etcd reissue` turns auth on.
4. **Debian's `pg_receivewal@17-main` streamed from Patroni's server**
   on the same port. Fix: keel stops it with 17/main.

Open, found in this test: keel issues 405 (the tie-breaker renders no
etcd gateway), 406 (the image's database `root` blocks the stop of
17/main), 407 (the loss of the etcd leader's zone demotes the Patroni
leader), 408 (a change of `patroni.vip` does not reach the running
server) and 410 (a copy that is no etcd voter has no gateway of its
own).

## The rehearsal

Before this run, the same cases ran on a lab made with a build without
the etcd hosts fix (keel commit `6e168eb` of pull request 404), scope
`pg`. 0 acknowledged writes were lost in 13 runs: the primary node lost
(2 runs, first write 26.2 s and 22.7 s), zone A lost (2 runs, 30.8 s and
26.4 s), zone A cut (44.2 s), zone B lost, zone B cut, zone C lost, zone
C cut, 1 and 2 copies down, the frozen agent, and the fallback case. In
that fallback case Patroni on `b1` did not run at all (defect 1 above),
so the case did not test the refusal. Zone C lost, there: `a1` was
demoted for about 20 s, because `c` was the etcd leader and its election
took 10.5 s, longer than Patroni's `retry_timeout` of 9 s (keel issue
407).

## Faults of the test set-up

- The first zone B cut of this lab (2026-12-07 23:21) is not in the
  table. The test had made no application role (the script passed the
  password to `psql -c`, which does not replace variables), and the spec
  of the test named a VIP outside the test mesh. Both were corrected
  (see "How the layout was made", step 6), and the case ran again first
  in the series.
- The script of the deploy waited 10 minutes for each CT, because a
  `grep -q` in a pipeline with `pipefail` returned a failure. This
  changed only the time of the deploy.

## Set-up

| CT | Site | Zone | Use |
| --- | --- | --- | --- |
| 9481 | BR1 test VM | A | copy `a1`, the primary at the start of each case; etcd client only |
| 9482 | BR1 test VM | A | copy `a2`, etcd voter of zone A, the holder of the mesh's root |
| 9491 | BR2 test VM | B | copy `b1`, etcd voter of zone B; the VIP writer |
| 9483 | BR1 test VM | C (the simulated third zone) | etcd voter only, the tie-breaker |
| 9489 | BR1 test VM | none | the writer with the 3 addresses (`cloud_simple`) |

- The netem profile of 0101 point 7, per destination, on the host side
  of each veth: A to B 125 ms ±12 ms and 1 % loss one way, C to A 90 ms,
  C to B 60 ms. Measured round trip `a2` to `b1`: 250 ms to 259 ms in
  each case. The rejoins ran with netem on.
- Writers: one insert each 0.2 s; `ok` only for a commit that returned
  with no error; a commit that waits more than 5 s is cancelled by the
  client and not counted.
- Zone loss: `lxc-stop -k` of all CTs of the zone. Cut: an nftables
  table in each CT of the zone that drops the mesh traffic to and from
  the other zones (in the zone B cut, also to the VIP). Frozen agent:
  SIGSTOP of Patroni. Copies down: `systemctl stop patroni@main`.
- Before each case the test moved the role back to `a1` with
  `patronictl switchover` if needed.

## Clean-up

The CTs 9481 to 9483, 9489 and 9491 are destroyed (2026-12-08). `pct
list` on both test VMs shows no CT in 9480 to 9499. The netem of this
test went with the veths of the CTs.
