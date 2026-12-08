# Evidence: the check address under load, the status and the role of an observer, the invite listener (keel#378, keel#379, keel 0.23.133, 0.23.144 to 0.23.146)

Date: 2026-12-07. Sites: the BR1 test VM (`keel-pve-br1`) and the BR2 test
VM (`keel-pve-br2`), nested Proxmox VE. The time zone is UTC. For decision
0045, section 10 A and section 11, point 2, and decision 0101, point 3.
Follow-up of `evidence/2026-12-07-keel-0.23.128-observers-real-test.md`
(handbook pull request 240). The packages are in no APT suite.

No secret is in this file. The token of the pair is shown as `<token>`.
The invites are not shown. Output is trimmed.

## Questions

1. keel#378: under load, the writable primary's check address
   (`/.well-known/keel/primary`, `keel vip serve-check`) answered 503 for
   1 s to 4 s every 5 s to 15 s, with nothing done to the node. What is
   the cause, and does the fix keep a loaded healthy primary at 200 while
   a real failure still gives 503 within the bound of section 10 A?
2. keel#379: `keel mesh status` on an observer that is no etcd member
   said `etcd: not formed`. Does it now say the right state?
3. Can the spec declare the witness and the observer
   (`installation.role`), so that `keel spec apply` makes the node
   observe, and the role, not the order of the join, makes the node a
   voter or a client?
4. The invite listener closed about 1 s after its start on the first
   observer join of run 2 of pull request 240. Can it be reproduced, and
   what is the cause?

## Result

| Item | Result | Key facts |
| --- | --- | --- |
| 1. keel#378, cause | **found** | a new `psql` for each round took a median of 0.96 s to 1.2 s under load, past the step limit of 1 s; each pass of the limit was a refusal. nginx is not the cause: the socket and nginx gave the same answers |
| 1. keel#378, fix (keel pull request 390) | **PASS** | under the same stress: 0.23.128 gave 310 answers of 503 of 799 (longest run 18.9 s); the fix gave 0 of 745 in 240 s and 0 of 1888 in 600 s |
| 1. Real failures with the fix | **PASS** | first 503 after: PostgreSQL stopped 0.8 s, postmaster under SIGSTOP 2.3 s, VIP dropped 0.12 s, doubt marked 0.1 s |
| 1. Two planned promotes, both nodes polled | **PASS** | no overlap of 200; gaps of 19.0 s and 14.6 s |
| 2. keel#379 (keel pull request 388) | **PASS** | `etcd: this node is an observer, no etcd member: it reads and writes etcd as a client of 3 voter(s)`, each voter `healthy`; `--json`: `client 3 3`, `ready` true |
| 3. `installation.role` (keel pull request 392) | **PASS** | witness: `role: witness`, apply marked it and started `keel-observer.service`, it stayed one of 3 healthy voters; observer: `role: observer`, apply marked it before the join, the join sent no etcd request, it writes its results |
| 4. The invite listener | **reproduced, fixed** (keel pull request 393) | a listener of an earlier invite outlived its invite in 1 stop of 9 and held the port; the next listener died with `EADDRINUSE`; the fix: 12 stops of 12 clean |

## Topology and netem

Three simulated zones (decision 0101, point 7), one cloud advanced pair of
`keel-lnpp` 19.0-12 made by `keel-commission` (PASS) and one observer:

| CT | Site | Zone | Role |
| --- | --- | --- | --- |
| 9400 (A) | BR1 test VM | 1 | primary of the pair (PostgreSQL 17), keel-web 0.4.5 |
| 9401 (B) | BR2 test VM | 3 | replica of the pair |
| 9402 (W) | BR1 test VM | 2 | Keel Core 19.0-16, the etcd witness |
| 9403 (O) | BR1 test VM | 2 | Keel Core 19.0-16, the observer that is no etcd member |

netem on the host side of each veth, one direction per pair of zones
(`lab/netem.sh`: a `prio` qdisc with a `u32` filter per source address):

| Between | Profile | Measured RTT (avg) |
| --- | --- | --- |
| zone 1 and zone 3 (BR1, BR2) | 250 ms ± 25 ms, 1 % loss | 272 ms |
| zone 2 and zone 1 | 180 ms ± 30 ms, 1 % loss | 183 ms (W), 198 ms (O) |
| zone 2 and zone 3 | 120 ms ± 20 ms, 0.5 % loss | 124 ms (W), 121 ms (O) |

## Tested packages

All built on the workstation with `dpkg-buildpackage -us -uc -b`. The
version numbers of the test builds are not those of the merged packages:
the other open pull requests took the numbers in between. The merged
versions: pull request 388 is 0.23.133, 390 is 0.23.144, 392 is 0.23.145
and 393 is 0.23.146, with the same code as the test builds.

| Package | Source | sha256 |
| --- | --- | --- |
| `keel_0.23.128_all.deb` | keel `main` at `00e5696` (the baseline) | `96786434756e27e20508d03863befb03a2891c38a538cac35b5edbe0aa2c681a` |
| `keel_0.23.133_all.deb` | the tree of keel pull request 390 at `299eea6`, with the version 0.23.133 in place of 0.23.134 | `0a6bbd05aef4c3831d8926aaea7f202421801a3b70ff01b826e2d78360fad2a8` |
| `keel_0.23.134_all.deb` | keel pull request 390 at `f893634` (the SSLRequest goes to the socket the server names) | `5664d9aebc965a785afba6ce3ea3c9c32e0b5f001b735b30c4de662a698cbf21` |
| `keel_0.23.135_all.deb` | pull requests 388, 390 and 392 merged in a test branch | `258bf9780e03b7a1f697f4b512241a099f409568d57b8d6599caf7f497cb3d42` |
| `keel_0.23.136_all.deb` | the same and pull request 393 | `2cfd99fa137273cc32eca11bc4fe5daf07ce638c201b438928cae3fb4582e41b` |

The 600 s run used an earlier build of pull request 390 without the
SSLRequest of the PostgreSQL socket (below); the 240 s run and the
failure cases used the build above.

## 1. keel#378: the check address under load

### Method

On A, `lab/chk.py` asked the check address 4 times a second, on the
responder's socket (`/run/keel/primary-check.sock`) and through nginx on
443, and counted each answer and the longest run of answers that were not
200. `lab/load-run.sh` ran it while `stress-ng --cpu 8 --fork 2 --io 1`
loaded the CT (2 vCPUs). The load average of the CT was 20 to 30 during
each stressed run. The host load average was about 40 during the first
runs (other test CTs), then about 11.

### The cause

`lab/steps.py` timed each step of one examination, once a second, under
the same stress, on 0.23.128 (77 rounds):

| Step | Median | 90th percentile | Maximum |
| --- | --- | --- | --- |
| the database (`psql -c 'SELECT pg_is_in_recovery()'`) | 0.96 s | 1.13 s | 1.23 s (cut by the limit) |
| the whole examination | 1.12 s | 1.49 s | 1.80 s |

30 of 77 rounds failed with `the database did not answer: Command '['psql',
...]' timed out after 1 seconds`. The spec, the pair and `ip` took 0.005 s
to 0.33 s. Each such round was a refusal at once, and the next pass came
only after the next round. On the earlier build with the step limit at
2.5 s (not kept), `psql` took a median of 1.23 s and passed 2.5 s in 13 of
57 rounds: starting a client process each second cannot work on a loaded
host, whatever the limit.

### The fix (keel pull request 390)

- One database client stays open for the life of the responder
  (`keel.system.dbsession`). Each round sends the query and a marker of
  the round, and reads the answer before that marker. No marker within
  0.8 s: the client is killed and the round is unknown, not a refusal.
- An unknown round keeps the last pass with its own time: it still ends
  at 3 s (FRESH, unchanged).
- PostgreSQL: each passing round also sends an SSLRequest to the server
  socket. With the open client alone, SIGSTOP of the postmaster gave no
  503 in 30 s (first build of the fix): the open backend answered while no
  new connection could be made.
- The role file, the VIP on `wg0` and the doubt mark are read again at
  each request, with no process.
- A round starts no process: the spec and the own key are read again only
  when their file changed, and the VIP comes from `/proc/net/if_inet6`.

### Under load

| keel | Duration | 200 | 503 | Runs of 503 | Longest run |
| --- | --- | --- | --- | --- | --- |
| 0.23.128 (with `steps.py` also running) | 240 s | 444 | 340 | 18 | 27.5 s |
| 0.23.128 | 240 s | 489 | 310 | 18 | 18.9 s |
| first build, step limit 2.5 s (not kept) | 240 s | 519 | 108 | 19 | 5.4 s |
| fix, open client | 240 s | 822 | 0 | 0 | 0 |
| fix, open client | 600 s | 1888 | 0 | 0 | 0 |
| fix, open client and SSLRequest | 240 s | 745 | 0 | 0 | 0 |
| fix, host load only, no stress-ng | 240 s | 958 | 0 | 0 | 0 |

The figures are those of the socket; nginx gave the same within one
answer in each run. In the runs with 0 answers of 503, the responder wrote
no journal line: its verdict did not change.

### Real failures (fix, `lab/faults.sh` on A)

| Act | First 503 after the act | Back to 200 | Journal line of the responder |
| --- | --- | --- | --- |
| `systemctl stop postgresql` | 0.8 s | 3.0 s later: keel database watch started the cluster again | `refuses: the database did not answer (round 0.17 s)` |
| SIGSTOP of the postmaster, 15 s | 2.3 s | 0.3 s after SIGCONT | `unknown: the database took no new connection within 0.8 s (round 0.83 s)` |
| `ip -6 addr del <VIP>/128 dev wg0` | 0.12 s | 0.25 s later: keel-vip put the VIP back | none: the request-time check refused |
| the doubt mark `/var/lib/keel/vip/<vip>.unconfirmed`, 10 s | 0.1 s | 0.8 s after its removal | `refuses: the holder's doubt is marked (round 0.00 s)` |

On 0.23.134 (`f893634`), which takes the server's port and socket
directory from the open client's answer instead of the fixed 5432: 80
answers of 80 were 200 on the loaded primary in 20 s, and SIGSTOP of the
postmaster gave the first 503 2.75 s after the act.

**The server log.** In the 45 minutes in which A was the primary and was
asked once a second (one SSLRequest each), the PostgreSQL log has no line
from the check. The only lines of the kind are 15 lines `failed to send
SSL negotiation response: Broken pipe` at the second of SIGCONT after the
SIGSTOP case: the backends of the requests that had waited during the
stop answered clients that had gone.

### MariaDB: the open client on a real server

The pair of this test is PostgreSQL. On O (Keel Core, keel 0.23.136),
`mariadb-server` 11.8.9 from trixie was installed, and
`lab/mariadb-session.py` asked `keel.system.dbsession.Session("mariadb")`
once a second for 150 s, one session for the whole run
(`lab/mariadb-cases.sh`):

| Time | Act | Answer of the round |
| --- | --- | --- |
| 10:10:29 | none | `''` (writable), 0.050 s for the first round, with the start of the client |
| 10:10:38 to 10:11:38 | `stress-ng --cpu 8 --fork 2 --io 1`, 60 s | `''` in each round |
| 10:11:39 | `SET GLOBAL read_only=1` | `the database is read only` |
| 10:11:47 | `SET GLOBAL read_only=0` | `''` |
| 10:11:57 | SIGSTOP of `mariadbd` at 10:11:55 | `slow: the database client gave no answer within 0.8 s`, then within 2.5 s (a new client) |
| 10:12:03 | SIGCONT | `''` (1.07 s) |
| 10:12:11 | `systemctl stop mariadb` | `the database did not answer` |
| 10:12:20 | `systemctl start mariadb` at 10:12:19 | `''` |

127 rounds writable, 8 read only, 3 unknown, 9 refused: each round gave
the answer of its case. MariaDB has no SSLRequest probe: it is one
process, and a hung server hangs the open client too (the SIGSTOP case).

### Two planned promotes, both nodes polled

`lab/chk.py` ran on A and on B at the same time; `keel database promote`
on the node to become the primary. Both CT clocks are synchronized.

| Promote | Last 200 of the old primary | First 200 of the new primary | Gap |
| --- | --- | --- | --- |
| to B (BR2) | A, before 09:22:25.35 | B, 09:22:44.35 | 19.0 s |
| back to A (BR1) | B, before 09:25:14.73 | A, 09:25:29.37 | 14.6 s |

No moment had two nodes that answered 200. On A, the responder's journal
gave the order of the release: `the database did not answer`, `the
database is read only`, `the VIP is not on wg0`, then `the role file does
not say primary for the VIP`.

## 2. keel#379: `keel mesh status` on the observer (keel pull request 388)

On O after its join, keel 0.23.135:

```
etcd: this node is an observer, no etcd member: it reads and writes etcd as a client of 3 voter(s)
  fdec:cd3f:5f1e::8acf: healthy
  fdec:cd3f:5f1e::1: healthy
  fdec:cd3f:5f1e::24af: healthy
```

`keel mesh status --json`: `etcd.state` `client`, `voters` 3,
`healthy_voters` 3, `ready` true. On the witness W, the status still
gives the 3 voters and the leader.

## 3. The role in the spec (keel pull request 392)

**The witness.** W, a voter since the commissioning, got
`installation.role: witness` in `/etc/keel/instance.yaml`:

```
installation.role.observer: drift (declared observes, observed does not observe; the mark missing: keel spec apply --system writes the mark and enables the unit)
installation.role: mark this node an observer (witness) (mode 0600): done
installation.role: enable and start keel-observer.service (systemctl enable --now keel-observer.service): done
apply --system: 2 change(s), 0 failed
installation.role.observer: same (observes)
etcd: 3 voter(s), 0 learner(s)
```

Its observer certificate came (`keel-observer-fdec-cd3f-5f1e--24af`), and
its results reached etcd: `fdec:cd3f:5f1e::1 ... primary (ok), 71 in a
row`.

**The observer.** O, a new Keel Core CT, got the spec
`lab/observer-instance.yaml` (`mode: cloud_advanced`, `role: observer`,
`etcd: disabled`). `keel spec apply --system` before the join:

```
installation.role: mark this node an observer (observer) (mode 0600): done
installation.role: enable and start keel-observer.service (systemctl enable --now keel-observer.service): done
apply --system: 15 change(s), 0 failed
```

Then `keel mesh invite` on A and `keel mesh join -` on O, rc 0:

```
etcd: this node is an observer; it joins etcd as a client, never as a member
joined the mesh: this node is fdec:cd3f:5f1e::d168/64 on wg0
```

etcd kept 3 voters. `keel mesh observer status` on O: `observer: enabled,
no etcd member`, certificate `keel-observer-fdec-cd3f-5f1e--d168`, and
its results: A `primary (ok)`, B `unreached (timed out)`.

Not proven on real nodes: "a witness declared and applied before its
join, then joined as a voter". W had joined at the commissioning. Unit
tests prove it (`tests/test_mesh_observer.py`, `TestTheRoleInTheSpec` and
`TestTheStatusOfADeclaredWitness`).

As in pull request 240, B's check address was not reachable from outside
BR2 in this test, so no observer reached B. That is a limit of the test
network, not of the observers.

## 4. The invite listener (keel pull request 393)

### Reproduced

On A (keel 0.23.135) under `stress-ng`, `lab/invite-loop.sh` made an
invite, waited, read the state of `keel-mesh-invite@<id>` and
`keel-mesh-listen@<id>`, stopped the invite with `systemctl stop
keel-mesh-invite@<id>`, and kept both journals, 15 times on one port:

- Rounds 2 to 9: both units active. After the stop of round 9, the
  journal has `Stopped keel-mesh-invite@7739378f527c9d09` but no stop of
  `keel-mesh-listen@7739378f527c9d09`, and `ss -ltnp` showed its process
  still on the port. In round 8, the listener stopped with its invite.
- Rounds 10 to 15: each new listener ended at once:

```
invite ffc9944088d83c48: the listener (pid 515917, uid 62869) serves TCP port 51840
invite ffc9944088d83c48: listening on TCP port 51840, without capabilities
  File "/usr/lib/python3/dist-packages/keel/mesh/listener.py", line 310, in bound
    server.bind((host, port))
OSError: [Errno 98] Address already in use
invite ffc9944088d83c48: expired unused
```

Round 1 is not counted: under this load the invite's process took 12 s to
start, after the wait of the loop.

### The cause

The root helper stops the listener in its cleanup with `systemctl stop
keel-mesh-listen@<id>`. That command runs in the control group of
`keel-mesh-invite@<id>`, which systemd is stopping, so it can be killed
first. The listener then lives until its own `RuntimeMaxSec`, the expiry
of its invite, and holds the port. The root side reads any end of the
listener as the end of the invite, so it logged `expired unused`. Pull
request 240's run 2 matches: the listener of the invite before it on
port 51820 is the likely holder; its journal was not kept then.

### The fix

The listener's unit is bound to the service that starts it (`BindsTo=`
and `After=`): systemd stops it with its invite. A listener that ends
before its invite is used or expired is logged as such.

With 0.23.136, the same loop with a port per round and a wait for each
listener: 12 invites of 12 served, and each listener was inactive 2 s
after the stop of its invite. No port of the loop stayed held. With a
port held by another process:

```
invite 8386943c531d4758: the listener ended before the invite was used or expired; journalctl -u keel-mesh-listen@8386943c531d4758 says why
invite 8386943c531d4758: ended unused before its expiry: its listener did not serve; make a new invite
```

Not changed: under this load, an invite stopped before its process
installed its SIGTERM handler (more than 15 s after its start) kept its
invite file until its expiry, and the next invite on that port was
refused with `invite ... is pending on TCP port 51840 ...: give this one
another with --port, or wait`. Filed as keel issue 395.

## Clean up

CTs 9400, 9402 and 9403 on the BR1 test VM and 9401 on the BR2 test VM
were destroyed at the end; the netem qdiscs went with their veths, and
`/root/netem-378.sh` was removed from both VM hosts.
