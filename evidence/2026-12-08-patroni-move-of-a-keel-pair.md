# Evidence: the move of a keel PostgreSQL pair to Patroni, by hand (decision 0101, work item 5)

Date: 2026-12-08, 04:50 to 06:45. Sites: the BR1 test VM and the BR2 test
VM, nested Proxmox VE. The time zone is UTC. For decision 0101, work item
5. No package went to an APT suite.

No secret is in this file. The passwords and the keys of the test are
not shown. The addresses of the test VMs and of the test containers are
not shown. The `fd43:98cb:7304::/64` and `fd38:4196:c397::/64` addresses
are the private addresses of the test meshes, which no longer exist.

This is a rehearsal by hand. keel has no command for the move yet. The
evidence gives the steps that worked, the write stop they need, and the
defects that a keel command must handle.

## Question

1. Can a `cloud_advanced` keel pair of PostgreSQL (2 copies and the etcd
   witness of 0057) move to the Patroni layout of 0101 (3 copies, one
   etcd voter per centre, the tie-breaker) with keel's spec and keel
   commands, and with 0 acknowledged writes lost?
2. How long do writes stop?
3. Must the clients change their address?

## The keel that ran

- The pair: the `keel-lnpp` image 19.0-12 (keel 0.23.118), made in
  `cloud_advanced` mode by the commissioning runner: node A (BR1, zone A,
  the primary), node B (BR2, zone B), and the witness (`keel-core`
  19.0-16, BR1, the simulated third zone). The runner passed (98 checks).
- keel was then upgraded on the 3 nodes to a build of keel main
  `05eeb3e` (0.23.155) with keel pull request 404 (keel issue 391),
  versioned 0.23.157 for the test. `keel diff` gave 0 drift on the 3
  nodes after the upgrade. This build is not the merged package.
- The new copy `a2`: the `keel-postgresql` image 19.0-12 on BR1, zone A,
  with the same keel build.
- Debian 13: `postgresql-17 17.12-0+deb13u1`, `patroni 4.0.7-3~deb13u1`.
- The netem profile of 0101 point 7 (A to B 250 ms round trip with 1 %
  loss; the tie-breaker 180 ms and 120 ms) from the preparation to the
  end.

## The layout after the move

| Node | Before | After |
| --- | --- | --- |
| A | the pair's primary, etcd voter | Patroni copy `a1`, centre a, etcd voter of centre a, the leader |
| B | the pair's replica, etcd voter | Patroni copy `b1`, centre b, etcd voter of centre b |
| witness | etcd voter | etcd voter only, the tie-breaker (no change) |
| `a2` | (new) | Patroni copy `a2`, centre a, etcd client only |

The etcd voters do not change: A, B and the witness are already one voter
in each centre and the tie-breaker. The pair's VIP becomes Patroni's VIP
(`patroni.vip`), so a client that uses the VIP keeps its address.

## The steps

Before the write stop (the service runs on):

1. Install the new keel on the 3 nodes of the pair, and
   `keel spec apply --system-only`.
2. Install `patroni` and `python3-etcd` on A, B and `a2`, and put the
   two Patroni secrets (`patroni.secret`, `patroni.etcd.secret`) on the
   3 copies.
3. Make `a2`, declare its spec with the Patroni section (and
   `overlays.etcd: disabled`), and join it to the pair's mesh with
   `keel mesh invite` on A and `keel mesh join` on `a2`. keel said: "this
   copy of a Patroni database is no etcd voter, by the rule of one voter
   per centre; it joins etcd as a client". The join does not start
   Patroni.
4. Turn off Debian's cluster `17/main` on `a2` by hand (keel issue 406:
   the image's database `root` blocks keel's stop).
5. Turn on etcd's auth: `keel mesh etcd reissue` on A. The pair's etcd
   (made by keel 0.23.118) had auth off. Run 1 found this: keel refused
   to sign Patroni's certificate with "etcd's auth is off, so Patroni
   cannot log in", as keel pull request 404 says it must.

The write stop:

| Step | Start (s after T0) | Time |
| --- | --- | --- |
| T0: the application's writes stop | 0 | |
| `pg_dumpall --clean --if-exists` on A | 2.5 | 2.8 s |
| The spec of A and B to the Patroni section; `appliance.vip` goes (the spec refuses both) | 5.3 | 4.6 s |
| Debian's `17/main` off on A and B, by hand (keel issue 406) | 9.9 | 5.0 s |
| `keel spec apply --system-only` on A: Patroni's certificate, its file, the start; Patroni makes a new cluster with 1 MB WAL segments | 14.9 | 34.2 s to the leader `a1` |
| The dump into the new cluster (`psql`, 4 expected errors on `postgres` and the current user) | 49.1 | 7.6 s |
| The application writes again (first acknowledged write) | 58.6 | |
| `keel spec apply --system-only` on B and `a2`; they copy the data from `a1` | 58.8 | |
| `a2` streams | 4 min 48 s after the apply | |
| `b1` streams; `synchronous_standby_names` is `2 (a2,b1)` | 16 min 9 s after the apply | |

## Result

- **Writes stopped for 56.8 s**, from the last acknowledged write (1.8 s
  after T0, while the writer stopped) to the first one after the move
  (58.6 s after T0). The run with the faults of the test (run 1,
  below) stopped writes for 467.6 s.
- **0 acknowledged writes lost.** The writer made 5476 acknowledged
  writes before, during and after the move. All 5476 are on `a1`, `a2`
  and `b1` at the end. Run 1: 0 of 242 lost.
- **The clients keep the VIP.** After the move the VIP is on `a1`, and
  keel's old VIP service (`keel-vip.service`) is stopped and disabled by
  the apply.
- **The new cluster has 1 MB WAL segments**, as work item 1 requires.
  The move makes a new cluster and loads the dump, so no
  `pg_resetwal --wal-segsize` is needed.
- **For about 5 min after the move, the leader commits with no other
  copy** (non-strict synchronous mode, as amended). The copies first wait
  for a spread checkpoint of the leader: `checkpoint_timeout` 5 min times
  0.9. Then `b1` copies 50 MB over the link of 250 ms with 1 % loss. keel
  issue 412 proposes `checkpoint: fast` for Patroni's copy.

### What a keel command for the move must handle

1. **etcd's auth may be off** on a pair that an older keel made. The
   move must run `keel mesh etcd reissue` first.
2. **Debian's `17/main` holds databases** (the image's `root`, and the
   pair's data). keel refuses to stop it, by design. The move must take
   the dump first, and then turn `17/main` off (keel issue 406).
3. **Local clients.** A keel pair serves the application on the same
   node (`keel-pg_hba.conf` allows `127.0.0.1` and `::1` only). Patroni's
   `pg_hba` allows only `patroni.clients`, and a copy that is not the
   leader is read only. The test put `::1` and the VIP in
   `patroni.clients`, and the writer used `::1` first and the VIP second.
   An application on a node that is not the leader must use the VIP.
   The move must change the application's database host to the VIP, or
   keel must declare it.
4. **The witness renders no etcd gateway** (keel issue 405), but
   Patroni's hosts name it. Patroni uses the gateways of A and B.
5. **`keel diff` reports drift on every Patroni copy** (keel issue 411):
   it has no observer for the Patroni path. A moved node fails the
   commissioning check of `keel diff` until this is fixed.
6. The upgrade output on the pair said "an old primary rejoined by GTID"
   for a PostgreSQL pair. The word GTID is MariaDB's. Low.

## Run 1 (the faults of the test)

Run 1 (05:38 to 05:51) used the same steps, on another pair, but
without steps 4 and 5 before the stop:

- The apply on A refused Patroni's certificate (etcd's auth off). The
  script waited 3 minutes for a leader before it stopped;
  `keel mesh etcd reissue` and a second apply followed.
- The first restore failed: the script gave `psql` a file in `/root`,
  which the user `postgres` cannot read. The second restore used the
  standard input.
- The apply on `a2` refused to stop its `17/main` (keel issue 406).

0 of 242 acknowledged writes were lost. These faults are why the
preparation steps 4 and 5 exist.

## Set-up

| CT | Site | Zone | Use |
| --- | --- | --- | --- |
| 9493 | BR1 test VM | A | the pair's node A, then `a1`; the writer |
| 9494 | BR2 test VM | B | the pair's node B, then `b1` |
| 9495 | BR1 test VM | C (the simulated third zone) | the pair's witness, then the tie-breaker |
| 9496 | BR1 test VM | A | the new copy `a2` |

- The writer: one insert each 0.2 s into a table of the database `app`,
  `ok` only for a commit that returned with no error, hosts `::1` and
  then the VIP, `target_session_attrs=read-write`. It stood for the
  application of the node.
- The CTs of run 1 had the same IDs; they were destroyed before run 2.

## Clean-up

The CTs 9493 to 9496 are destroyed. `pct list` on both test VMs shows
no CT in 9480 to 9499.
