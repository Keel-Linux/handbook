# Evidence: Nextcloud on a Garage object store across 3 zones, real test

Date: 2026-12-07. Sites: the BR1 test VM (`keel-pve-br1`) and the BR2 test
VM (`keel-pve-br2`), nested Proxmox VE. The time zone is UTC. For decision
0103. No package was published, no image was built.

No secret is in this file. Output is trimmed. The test data is random.

## Result

**Pass. No acknowledged file was lost in any case.** An acknowledged
file is a `201` or `204` of a WebDAV PUT. After each case, each
acknowledged file had its row in `oc_filecache` and its object
`urn:oid:FILEID` in the bucket, with the same SHA-256. In the loss cases
the check ran while the lost zone was still down, so the 2 other zones
alone served every object.

| Case | What was done | What the user saw | Acknowledged, checked | Lost |
| --- | --- | --- | --- | --- |
| S1 | Garage of zone `br2` stopped, 3 min | writes went on; PUT p50 7.9 s, p99 11.1 s | | 0 |
| S2 | Garage of zone `z3` stopped, 3 min: the quorum is `br1` and `br2`, at 250 ms | writes went on; PUT p50 10.2 s, p99 17.9 s | | 0 |
| S3 | Garage of the zone of the primary stopped, 2 min 30 s | writes went on through the local endpoint to the other zones; 3 PUTs timed out at the client at 11:14:4x, not acknowledged | | 0 |
| S4 | Garage of `br2` and of `z3` stopped (2 of 3 zones), 3 min | no write acknowledged from the stop of the second zone (11:17:10) to the start (11:20:04); writes went on after the start | 487 (S1 to S4) | 0 |
| P | partition of the zone of the primary (`br1`) from `br2` and `z3`, 4 min | the primary acknowledged nothing that it received after the cut; B opened in 40 s | 863 | 0 |
| R | `pct reboot` of the primary B | A opened in 34 s | | 0 |
| PO | power-off of the zone of the primary (`pct stop` of A) | B did not take the VIP by itself (fenced since R); a person ran `keel vip promote --old-primary-gone`; B opened at +3 min 17 s | 1327, checked while `br1` was down | 0 |
| D | disk failure of the primary B (`EXT4_IOC_SHUTDOWN`, the log flushed, the method of C7) | A opened by itself in 26 s; B answered 500 (keel-nextcloud#19) | 1741, checked while the disk of B was dead | 0 |
| End | the 3 zones up | | 2417 (all) | 0 |

The database part is not the subject of this test. It behaved as in the
campaign of 2026-12-07: after P, A held 1 transaction that it committed
alone after the cut, and a person reseeded it. After D, the rejoin of B
stopped on a duplicate key in `oc_filecache` (keel#387), and the reseed
did not help, as in C7. No acknowledged row was missing in any check.

## Latency

All values are from the WebDAV writers (PUT of 4 KiB, `curl`
`time_total`) and readers (GET of a random acknowledged file), on the
open node. "Direct S3" is 4 KiB objects straight to the local endpoint
of the node, with no Nextcloud and no database.

| State | PUT p50 | PUT p99 | GET p50 | GET p99 |
| --- | --- | --- | --- | --- |
| Nextcloud on A (br1), 3 zones up, the database pair up | 7.9 s | 9.7 s | 1.74 s | 3.01 s |
| Nextcloud on B (br2), 3 zones up, the database pair up | 6.1 s | 11.6 s | 1.80 s | 3.46 s |
| Nextcloud on A, zone `z3` down (S2) | 10.2 s | 17.9 s | 2.14 s | 7.28 s |
| Nextcloud on A, B dead (D): the database commits alone | 2.6 s | 9.7 s | 2.26 s | 7.78 s |
| Direct S3 on A, 3 zones up (nearest other zone `z3`, 180 ms) | 1.87 s | 2.43 s | 0.46 s | 0.92 s |
| Direct S3 on B, 3 zones up (nearest other zone `z3`, 120 ms) | 1.48 s | 4.28 s | 0.34 s | 2.21 s |
| Direct S3 on A, zone `z3` down (quorum at 250 ms) | 4.05 s | 6.54 s | 0.76 s | 0.99 s |
| Direct S3 on A, its own Garage down (S3) | 2.62 s | 3.96 s | 0.69 s | 0.96 s |

- The store costs about 1.5 s to 2 s for each small PUT at these
  distances: Garage makes several quorum writes in sequence (the
  version, the block, the references, the complete object), and each
  waits for the nearest other zone.
- Most of the time of a Nextcloud PUT is the database pair at 250 ms:
  with B dead, the same PUT took 2.6 s instead of 7.9 s. The campaign
  with Syncthing measured "about 6 s" for one PUT.
- With no netem, before the profiles were set, one Nextcloud PUT took
  1.0 s to 1.6 s.
- A small GET costs one quorum read of the metadata: 0.34 s to 0.76 s
  direct, about 1.8 s through Nextcloud.

## Findings

1. **The store holds the rule of the maintainer.** No acknowledged
   object was missing after a stop of 1 zone, of 2 zones, a partition,
   a reboot, a power-off and a disk failure. With 2 zones down, Garage
   refused every write, and Nextcloud answered an error (HTTP 400 after
   its S3 timeout of 15 s, or no answer in the 30 s of the client).
2. **The local endpoint keeps the site up when the local Garage is
   down** (S3). Nginx sent the requests to the other zones. 3 PUTs timed
   out at the client 80 s after the stop, at the same second. They were
   not acknowledged. The cause was not found.
3. **An interrupted upload leaves a block reference with no block.** At
   the end, Garage on A and on B logged a resync error for one block of
   `urn:oid:636` ("no node returned a valid block"). The object answers
   404 and file 636 has no row, so it is an upload that was never
   acknowledged. Garage retries it. It is not a loss. It is a
   cleanup item for the overlay (`garage repair`).
4. **A node that lost the VIP while it was away stays fenced.** After R,
   B was the replica with "fenced: this node lost it while cut off or
   away, and takes it again only by keel vip promote here". At the
   later power-off of A, the pair did not move by itself, and a person
   had to promote B. In D, A (which came back after PO) took the VIP by
   itself. keel issue 399.
5. **The firewall of keel takes ports only from the manifests and
   `firewall.allow`.** A rule added by hand with `nft` was gone after
   the next apply. The test declared 3900 and 3901 in `firewall.allow`,
   from the mesh prefix only. The overlay manifest must declare them
   with `expose: mesh`.
6. **Coraza is on for the whole `http` block.** The local endpoint on
   `127.0.0.1:3909` needs `coraza off;`, else the WAF refuses the S3
   PUTs with 403. The overlay file must say it.
7. **`curl --aws-sigv4` signs `urn:oid:N` wrongly.** With the colons in
   the URL, Garage answered "Invalid signature". The test scripts send
   `urn%3Aoid%3AN`. Nextcloud (the AWS SDK) is not affected.
8. **The address of the mesh.** On the holder, `wg0` also carries the
   VIP. The configuration of Garage must take the address of the node,
   not the VIP: the first try took the VIP, and Garage announced it.
9. **The migration from the data directory worked.** 72 files of the
   commissioned instance (the files of `admin` and both
   `appdata_INSTANCEID` folders) went into the bucket, the storages were
   renamed, and each object was equal to its file. `occ files:get` read
   `Readme.md` from the store after the local copy was moved away.
10. **A first boot that did not end leaves the fence of inithooks on.**
    On B the dialog of keel-init stopped at "System Notifications" (as
    in the campaign), and `turnkey-init-fence` still sent ports 80 and
    443 to its own server, which answered 501 to a PUT. It was stopped
    by hand.

## Setup

| Zone | Site | CT | Image | Role |
| --- | --- | --- | --- | --- |
| `br1` | BR1 test VM | 9530 (A) | nextcloud 19.0-6 | first primary, Garage node |
| `br2` | BR2 test VM | 9531 (B) | nextcloud 19.0-6 | first replica, Garage node |
| `z3` | BR1 test VM | 9532 (W) | core 19.0-16 | the etcd witness, Garage node |

- The trio was made by `keel-commission --pass cloud_advanced` (the
  runner of 2026-12-04, the contract of keel-nextcloud at `fd487ee`),
  3 GB of memory per CT. The run ended with 3 failed checks of 123:
  `proof.app.command` on the primary, and the dialog of keel-init on the
  replica (finding 10). The checks of the pair itself passed.
- keel 0.23.128 (the build of keel PR 373, sha256 `83876325...b03`) on
  the 3 nodes, and the files of keel-nextcloud `ee4438f` (gate, hook,
  library) on A and B, as in the campaign.
- Garage v2.6.0, the static binary of
  `https://garagehq.deuxfleurs.fr/_releases/v2.6.0/x86_64-unknown-linux-musl/garage`,
  sha256 `c270bd65431ca32f0b0d5df23bab71e3b64a08517fdf9037968f146ed17c51c7`.
  Upstream publishes no checksum.
- `/etc/garage.toml` on each node: `replication_factor = 3`,
  `consistency_mode = "consistent"`, `db_engine = "sqlite"`,
  `metadata_fsync = true`, `data_fsync = true`, RPC and S3 bound to the
  mesh address of the node, admin on `[::1]:3903`. Layout: 1 node per
  zone, 5 GB each; "Partitions are replicated 3 times on at least 3
  distinct zones". One bucket `nextcloud`, one key with read, write and
  owner on it.
- The local endpoint on A and B: Nginx on `127.0.0.1:3909`, `coraza
  off`, upstream the local Garage, then the 2 others as `backup`,
  `proxy_next_upstream error timeout http_502 http_503 http_504`, the
  `Host` header passed unchanged.
- Nextcloud: `config/keel-objectstore.config.php` on A and B with
  `\OC\Files\ObjectStore\S3`, bucket `nextcloud`, `127.0.0.1:3909`,
  `use_path_style`, region `garage`, `autocreate` false.
- The migration (finding 9), in maintenance mode: each file of
  `oc_filecache` PUT as `urn:oid:FILEID`; `home::admin` renamed
  `object::user:admin`, `local::/var/lib/nextcloud/data/` renamed
  `object::store:amazon::nextcloud`; the mount provider of the home
  mount set to `OC\Files\Mount\ObjectHomeMountProvider`; the
  configuration written; each object compared with its file (72 of 72
  equal).
- The writers used a new user `w1`, made after the migration.
- netem on the host side of the veths, by the source address of the
  peer, one direction for each pair of zones, as in the campaign:

  | Pair | netem | Measured RTT on the mesh (20 pings) |
  | --- | --- | --- |
  | `br1` to `br2` (A to B) | `delay 250ms 25ms loss 1.5%` | 231 to 277 ms, mean 252 ms, 5 % loss |
  | `br1` to `z3` (A to W) | `delay 180ms 30ms loss 1%` | 151 to 210 ms, mean 177 ms |
  | `z3` to `br2` (W to B) | `delay 120ms 20ms loss 0.5%` | 106 to 143 ms, mean 127 ms |

- **Load.** The load average of the BR1 test VM was 4.5 to 11 in every
  case (8 CPUs), and that of the BR2 test VM 6 to 22 (4 CPUs). It rose
  to 24 on BR1 only after case D had started, during the checks. No case
  was repeated for the load.

## Method

- Writers: 3 on the BR1 test VM to the public address of A, 3 on the BR2
  test VM to the public address of B, each a PUT of a new file of 4 KiB
  of random data each 0.5 s, `curl -m 30`. A line `ok TIME NAME SHA256
  SECONDS` is written only for a 201 or 204. One reader on each VM reads
  a random acknowledged file each 1 s and compares its SHA-256. The
  load ran from 10:53:40 to 12:28:06 with no pause.
- After each group of cases, `verify.sh` on the open node: for each
  acknowledged file, its row in `oc_filecache` (storage
  `object::user:w1`), then a GET of `urn:oid:FILEID` through the local
  endpoint of that node, and its SHA-256. A 404 counts as a lost
  object. The script was proved first on one object: PUT, GET, DELETE,
  then GET 404.
- The time and the load average of both VMs are in the log of the cases
  at each step.

## Standalone: keel-nextcloud issues 17 and 19

The same day, on a standalone Keel Nextcloud (CT 9540, image 19.0-6,
`keel-commission --pass lxc-preseed`: PASS), BR1 test VM, no netem.
Standalone keeps the data directory (0103 section 4). 3 WebDAV writers
for 90 s; at +30 s the root file system was shut down with
`EXT4_IOC_SHUTDOWN` (the log flushed); at +100 s `pct stop` and `pct
start`; then each acknowledged file was read in the data directory.

| Run | Files of the layer | Acknowledged | Empty after the restart | Missing | PUT p50 |
| --- | --- | --- | --- | --- | --- |
| SA1 | keel-nextcloud PR 21 (`d4f122b`), no `keel_durable` | 69 | 69 | 0 | 0.76 s |
| SA2 | PR 21 and the app `keel_durable` of PR 22 (`4c1e856`), enabled | 69 | 0 | 0 | 0.73 s |

- Issue 17: without the app every upload of the last 30 s was empty
  after the restart. With the app (an `fsync()` of the file and its
  directory before the answer) none was, at no measured cost.
- Issue 19: after the shutdown the node answered 500 for about 30 s,
  then 503 until it stopped (the lease of the gate ran out), in both
  runs. Before the fix it answered 500 until it stopped (C7 of the
  campaign).
- CT 9540 was destroyed at the end.

## Not tested here

- Large files (multipart uploads), a real desktop or mobile client, a
  data set of 10 GB.
- A real third site. The third zone was a CT on the BR1 test VM with
  netem.
- The power-off of 2 zones at the same moment (a double failure).
- The image with the overlay. Garage and its configuration were put on
  the commissioned nodes by hand.

## Cleanup

CTs 9530 and 9532 on the BR1 test VM and CT 9531 on the BR2 test VM were
destroyed at the end, with the netem rules of their veths and the test
files under `/root/nc9530` of each VM.
