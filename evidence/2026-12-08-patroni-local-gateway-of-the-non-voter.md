# Evidence: the local etcd gateway of the Patroni copy that is no voter (keel issue 410)

Date: 2026-12-08 17:00 to 17:50. Sites: the BR1 test VM and the BR2 test
VM, nested Proxmox VE. The time zone is UTC. For decision 0101, section
3, and keel issue 410. No package went to an APT suite.

No secret is in this file. The passwords and the keys of the test are
not shown. The addresses of the test VMs and of the test containers are
not shown. The `fd89:dff1:a51d::/64` addresses are the private addresses
of the test mesh.

## Question

In the 2-centre layout, `a1` is a data copy and no etcd voter, so it has
no etcd gateway of its own. Patroni 4.0.7 reads etcd's version from its
first host only when it starts, and exits when that host does not
answer. After a failure it stays on the host it moved to, also in the
other centre (keel issue 410).

1. Does a local TCP proxy on `a1`, written as Patroni's only etcd host,
   stop the restart loop when `a2` (the voter of centre A) is down?
2. Does it move Patroni's streams back to `a2` when `a2` returns?
3. When `a1` leads and the gateway it uses fails, does `a1` keep the
   leader key? Two failures: `a2` stopped, and etcd on `a2` frozen
   (`kill -STOP`), which accepts connections and does not answer.
4. Does keel, from its .deb, make the proxy and change Patroni's hosts
   on a copy that runs?

## The layout

- `a1` (container 9481, BR1): data copy, no voter. `a2` (9482, BR1):
  data copy and etcd voter. `b1` (9491, BR2): data copy and etcd voter.
  `c` (9483): the tie-breaker voter, no data copy, no gateway listener.
- Patroni 4.0.7, etcd 3.5.16, haproxy 3.0.11-1+deb13u5 (Debian trixie).
- The members' certificates carry the IP SAN `::1`, so the TLS stream
  that the proxy sends on unchanged is verified by Patroni.

## The baseline

With Patroni's hosts as keel 0.23.159 writes them (`a2`, `b1`, `c`) and
`a2` down, Patroni on `a1` restarted 8 times in 90 s.

## Steps 1 to 3: a proxy made by hand

A haproxy on `a1`, `[::1]:23780`, `a2` first, `b1` a backup; Patroni's
hosts by hand: `[::1]:23780` only.

| Case | Result |
| --- | --- |
| `a2` stopped, Patroni on `a1` restarted | 0 restarts in 90 s; `a1` follows `b1` |
| `a2` back | the proxy marks `a2` up, and the streams move back to `a2` |
| `a1` leads, `a2` stopped (check of the TCP port only) | `a2` out at +6 s; Patroni loop gap 11 s; `a1` keeps the leader key |
| `a1` leads, etcd on `a2` frozen (check of `/health` with Patroni's client certificate) | `a2` out at +6 s; loop gap 7 s; `a1` keeps the leader key |

Found on the way:

- With a 60 s idle time, Patroni's watch on `a1` broke every 1 to 2
  minutes in quiet periods ("watchprefix failed"), and 0 times on the
  voter `a2`. The idle time is now 1 h.
- A check that put all gateways out (a wrong match string) made `a1`,
  the leader, demote: the gateways were out at 17:15:06, and Patroni
  wrote "demoting self because DCS is not accessible" at 17:15:15, 9 s
  later (its retry time), and had demoted at 17:15:17. A proxy that
  does not run takes etcd from Patroni.
- After a move of the backend, Patroni logs "Invalid auth token" once
  and logs in again: etcd's auth tokens are of one member. So the proxy
  sends all streams to one gateway at a time.
- The 11 s gap of the port check came from the detection, not from etcd:
  there was no etcd election on `c`.
- A reload of Patroni does not apply new etcd hosts. Read in Patroni
  4.0.7 (`patroni/dcs/etcd.py`, `reload_config`): only the user and the
  password are reloaded. Seen: after a reload with the old hosts,
  Patroni stayed on `[::1]:23780`.
- haproxy 3.0 loads the client certificate and its separate key with a
  `crt-store` (`load crt main.crt key main.key`).

## Step 4: keel 0.23.164 from its .deb

keel PR 422, head `c8377f0`, built with `dpkg-buildpackage`;
`keel_0.23.164_all.deb` sha256
`4f923a1c953e6d5d8a7b594285a87780fd1be5ee78e23e380ffb34d439ae2ee4`.
Installed on `a1` only, from a clean node: keel 0.23.159, haproxy
purged, Patroni's file as keel wrote it.

1. `keel spec apply --system-only` without haproxy: the note "this copy
   is no etcd voter and haproxy is not installed ... (keel issue 410)",
   the new drop-in, and Patroni's hosts unchanged.
2. `apt-get install haproxy`, then the apply (`a1` a replica): it wrote
   `/etc/keel/patroni/gateway.cfg` and `keel-patroni-gateway.service`,
   started it, then wrote Patroni's file with `[::1]:23780` and
   restarted `patroni@main` ("its etcd hosts changed, which a reload
   does not apply"). 6 changes, 0 failed. Patroni's 2 connections go
   to the proxy, and the proxy's to `a2`.
3. Then:

| Case | Result |
| --- | --- |
| R1: `b1` leads, `a2` stopped, Patroni on `a1` restarted | `NRestarts=0` after 90 s; `a1` follows `b1` |
| R2: `a2` back | `a2` up within 30 s of `pct start`; both streams on `a2` |
| R3: `a1` leads, etcd on `a2` frozen for 70 s | `a2` out at +6 s; loop gap 6 s (17:42:35 to 17:42:41); `a1` keeps the leader key |
| R4: 5 quiet minutes | 0 watch breaks |
| R5: a second apply | "unchanged" |

The journals of the 4 containers and the files that keel wrote are kept
with the test material of the agent.

## Step 5: round 2, the head b0a4c8c

keel PR 422, head `b0a4c8c` (the leader path: a restart waits in
`/var/lib/keel/database/patroni-restart`), built with
`dpkg-buildpackage`; `keel_0.23.164_all.deb` sha256
`fb866d1c325a5d374adbe7abe5b252358e8657039d37723877601552891a36f9`.
Date: 2026-12-09, 00:57 to 01:12 UTC.

| Case | Result |
| --- | --- |
| Baseline, Patroni with the direct hosts, `a1` leads, etcd on `a2` frozen, 2 times | loop gaps 4.92 s and 2.48 s |
| L1: the apply that brings the proxy while `a1` leads | Patroni reloaded, the file `patroni-restart` written, "its new etcd hosts apply when it restarts"; a second apply: "still leads", 0 changes |
| L2: `a1` a replica again (switchover to `a2`), then the apply | "restart patroni@main.service: its etcd hosts changed", the file removed, 2 changes, 0 failed |
| R3 with the proxy, 3 times | loop gaps 4.90 s, 3.99 s and 4.91 s; `a1` keeps the leader key |
| Cold start: `a2` down, `a1` rebooted | `NRestarts=1`, then stable (baseline: 8 in 90 s) |

The gaps with the proxy are of the same size as the gaps with the
direct hosts, and below the retry time of 9 s. At the cold start,
haproxy sends the first request to `a2` before its checks mark it
down; Patroni exits once and is restarted after 5 s. The lab containers
were destroyed after this round. Their journals are kept with the test
material of the agent.

## Answer

1. Yes. 0 restarts against 8.
2. Yes.
3. Yes, in both cases, with a gap of 6 to 7 s against a TTL of 20 s.
4. Yes. A replica's Patroni is restarted once, when its hosts change.
   A leader's Patroni is reloaded, and keel restarts it at the first
   apply that finds it a replica. Round 2 ran this path (step 5).

## Limits

- A proxy that does not run takes etcd from Patroni on that copy. The
  unit restarts after 2 s. This is the same risk as before for a voter
  whose own gateway stops.
- haproxy must be installed. By the decision of 2026-12-09 (0101
  amendment), the layer `keel-postgresql` does not install it: it comes
  with the Patroni path only. Without it, keel keeps the old hosts, and
  apply and `keel diff` end with a refusal that names the package
  (keel PR 422, 0.23.166).
- At a cold start with the voter of its centre down, Patroni exits once
  before the proxy marks that gateway down.
- The check of a gateway in the other centre takes up to 1 s on the
  250 ms link (its TLS handshake), with a 2 s timeout.
