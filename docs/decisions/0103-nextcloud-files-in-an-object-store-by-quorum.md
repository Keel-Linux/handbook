# 0103: Nextcloud files in an object store that commits by quorum, on Garage

Date: 2026-12-07
Status: **accepted, 2026-12-07, by delegated authority.** The maintainer
gave the target and delegated the choice of the store on 2026-12-07. The
real test is in
`evidence/2026-12-07-nextcloud-object-store-quorum-real-test.md`.
Nothing in this note is released.

## What was asked

The failure campaign of 2026-12-07 (handbook pull request 243, keel
issue 383) lost acknowledged files at a failover. The database of a
Nextcloud pair commits on two nodes before it answers. The files go by
Syncthing, which is asynchronous. A failover can make a replica the
primary while it lacks files whose rows it has.

The target of the maintainer for Nextcloud: an enterprise product, with
no loss of an acknowledged write. Decision 0101 sets three data copies
and a commit by quorum, two data centres now and a third zone later. For
the files, this note puts Nextcloud on a replicated object store that
writes by quorum. A `201` or `204` of Nextcloud then means that the
object is on 2 of 3 zones.

The question for this note: which object store, how Nextcloud uses it,
how a current instance moves to it, and how keel declares it.

## Why (brief section 10)

1. **Why the current approach is not enough.** A file of Nextcloud goes
   to the data directory of the primary, and Syncthing copies it later.
   The answer to the client comes before the copy. A failover in that
   time loses acknowledged files: 111 at a reboot of the primary and 32
   at a disk failure in the campaign. Nextcloud also answers before the
   file is on the disk, so 15 acknowledged files were empty after a crash
   (keel-nextcloud issue 17). Each fix in Syncthing makes the window
   smaller. No fix closes it, because the copy stays asynchronous.
2. **Whether it can be made to work.** Nextcloud can keep all its files
   in an S3 store (primary object storage). Garage writes each object to
   the 3 zones and answers when 2 of them confirm. The real test of this
   note ran Nextcloud on Garage across 3 zones at 120 ms to 250 ms
   between them, with 6 WebDAV writers. No acknowledged file was lost in
   any case. See "Measured".
3. **Why this is better.** The object is on 2 of 3 zones before the
   client gets the answer, and the row is on the database pair. A
   failover of the database needs no file copy, because every node reads
   the same store. A zone loss costs no file. A partitioned zone cannot
   write, so it cannot diverge. Syncthing keeps no Nextcloud data, so
   keel issue 383 does not apply to Nextcloud.

## The candidates

Read on 2026-12-07 in the upstream documentation, the source and the
Debian archive.

| Subject | Garage | MinIO | Ceph RGW | SeaweedFS |
| --- | --- | --- | --- | --- |
| Licence | AGPL-3.0 | AGPL-3.0 | LGPL-2.1 and others | Apache-2.0 |
| In Debian 13 | no: RFP #1118368, work in the Debian Rust team, about 20 crates missing on 2026-09-02 | no | yes, 18.2.7 | no |
| State upstream | active: v2.6.0 on 2026-11-24 | repository archived; "no longer maintained" since 2026-02-12; no binaries since 2025-10-15 | active | active: 4.56 on 2026-11-30 |
| Write rule across 3 zones | answers when 2 of 3 zones have the blocks and the metadata | not studied further | in one cluster only; RGW multisite between clusters is asynchronous | waits for all replicas; with a replica down, the volume turns read only |
| Across sites | one copy per zone; documented limit "200 ms or less" | not studied further | stretch mode in 18.2: data on exactly 2 sites, 4 replicas, 5 monitors with a tie-breaker | `defaultReplication=200`, 1 copy per data centre |
| Daemons for 3 zones | 1 per zone | not studied further | monitors, managers, OSDs and RGW | master, volume and filer, and a metadata store |

Sources: the source of Garage v2.6.0 (`src/api/s3/put.rs`,
`src/block/manager.rs`, `src/rpc/replication_mode.rs`), its
configuration reference and home page; the README history of MinIO on
GitHub; the replication page of the SeaweedFS wiki; the Ceph Reef
documentation of stretch mode and of RGW multisite.

**What a `200` of Garage means.** Read in `save_stream` of
`src/api/s3/put.rs`. Garage writes the version of the object, then each
block with its references, then the complete object. Each step waits for
the write quorum (`try_write_many_sets` with `write_quorum`). With
`replication_factor = 3` and `consistency_mode = "consistent"`, the
write quorum is 2 and the read quorum is 2. Thus the blocks and the
metadata are on 2 of the 3 zones before the answer. The third copy
follows in the background. A write that cannot reach a quorum ends with
HTTP 503.

**What a `201` of Nextcloud means.** Read in `ObjectStoreStorage` of
Nextcloud 35. Nextcloud writes the row of the file first, as a `.part`
entry. Then it writes the object, checks that the object exists
(`validateWrites`), and moves the row to its name. If the object write
fails, Nextcloud removes the row. Thus a `201` comes after two facts:
the object is on 2 of 3 zones, and the row is committed by the database
pair. The two guarantees are different. The object has the quorum of
the store. The row has the guarantee of the database pair (0054, 0101),
not the quorum of the store.

## Decision (accepted 2026-12-07)

### 1. The store: Garage

Garage is the object store of Keel. 0038 chose it on 2026-09-30, and
this note confirms it with a measurement at the design case of 0050.

Reasons:

- **Correctness.** Garage refuses a write that cannot reach 2 zones. It
  does not acknowledge a write on the minority side of a partition. In
  the bench of 0050 it was the only candidate that refused a minority
  write. The real test of this note found the same.
- **Least power.** One binary and one daemon per zone, with no separate
  metadata server, monitor or manager. The zones of Garage map to the
  sites of the mesh.
- **Packaging.** No candidate with a quorum across zones is in Debian 13
  in a usable form. Ceph is in Debian, but RGW multisite is asynchronous,
  and a stretched cluster needs many daemons and a special mode for 2
  sites. MinIO and SeaweedFS are not in Debian either. Garage has active
  Debian work. Keel builds it until Debian ships it (section 6).

Rejected:

- **MinIO.** The community edition is archived and is "no longer
  maintained". It has had no binary release since 2025-10-15. The
  maintained product is proprietary.
- **Ceph RGW.** RGW multisite copies between clusters asynchronously, so
  it has the same window as Syncthing. One Ceph cluster across sites
  needs stretch mode, which in Ceph 18.2 keeps data on exactly 2 sites
  with 4 replicas and 5 monitors. That is monitors, managers, OSDs and
  RGW for a store that Garage makes with one daemon per zone.
- **SeaweedFS.** A write waits for all the replicas, not for a quorum.
  With one replica down, the volume turns read only, and a person
  repairs the replication with `weed shell`. It needs a master, volume
  servers, a filer and a metadata store.
- **Syncthing with a hold at failover** (keel issue 383, directions 1
  and 2). It makes the window smaller, but an unplanned loss of the
  primary still loses the last files. The other agent of 2026-12-07
  makes Syncthing safer for the applications that stay on it.

### 2. The settings of Garage

| Setting | Value | Why |
| --- | --- | --- |
| `replication_factor` | `3` | one copy in each zone |
| `consistency_mode` | `consistent` | read quorum 2 and write quorum 2: a read sees every acknowledged write |
| `data_fsync` | `true` | Garage syncs each block and its directory before it counts the write |
| `metadata_fsync` | `true` | with SQLite this is `synchronous = NORMAL` in WAL mode: no corruption at a power loss, but the last commits of that node can be lost |
| `db_engine` | `sqlite` | the documentation of Garage says that LMDB "is prone to database corruption after an unclean shutdown"; SQLite does not have that limit and runs in WAL mode |
| `rpc_public_addr` | the mesh address of the node, port 3901 | the traffic of Garage goes inside WireGuard (0024) |
| `[s3_api] api_bind_addr` | port 3900 | the firewall of keel opens it on `wg0` only (0097) |
| `[admin] api_bind_addr` | `[::1]:3903` | the health check reads it on the node only |

The safety of an acknowledged object comes from the 2 zones, not from
the disk of one node. A power loss of one zone can lose the last writes
of that zone only. The other zone of the quorum has them. The real test
proves this with a disk failure of the primary (keel-nextcloud issue 17,
case D of the evidence).

The RPC secret, the admin token and the S3 keys are secrets of keel.
They are never in the evidence and never in `/etc/.git` (common
issue 49).

### 3. The zones

Each zone holds one Garage node, and Garage puts one copy of each
object in each zone. A write is acknowledged when 2 zones have it.

| Zone | Where | Today |
| --- | --- | --- |
| `br1` | data centre BR1 | the node of the pair in BR1 |
| `br2` | data centre BR2 | the node of the pair in BR2 |
| third zone | outside BR1 and BR2 | the tie-breaker of 0101 section 3, with a disk for one copy of the objects |

**Two zones in one data centre are refused.** Garage takes the first 2
answers. With 2 zones in BR1, the 2 nearest copies are both in BR1, and
the loss of BR1 loses acknowledged objects. `keel spec apply` refuses a
layout with 2 zones on one `site`.

**This amends 0101 section 3.** The tie-breaker holds no database copy,
but it holds the third copy of the objects. It needs a disk the size of
the objects of all applications on the store. A rented VPS with enough
disk is enough. Until the tie-breaker exists, the real tests use a
simulated third zone on the BR1 test VM, with the netem profiles of the
campaign.

The write latency is the round trip to the nearest other zone. For a
node in BR1 that is the third zone, not BR2.

### 4. Nextcloud on the store

- **Cloud modes** (`cloud_simple` and `cloud_advanced`): Nextcloud keeps
  all its files in the store, as primary object storage
  (`objectstore` with `\OC\Files\ObjectStore\S3` in `config.php`). Each
  file is the object `urn:oid:FILEID` in the bucket `nextcloud`. The
  `appdata_INSTANCEID` folder (previews, avatars, theming) is in the
  store too, because it is a part of the root storage.
- **Standalone** keeps the local data directory. Nothing changes there.
- **The endpoint** of Nextcloud is local: an Nginx server on
  `127.0.0.1:3909` sends to the Garage of the node first, and to the
  Garage of the other zones if the local one does not answer. Thus the
  loss of the local Garage alone does not stop the site. Nginx passes
  the `Host` header unchanged, so the signature of the request stays
  valid.
- **The data directory** keeps only `.ocdata` and the files that
  Nextcloud writes there outside the store. The log is already outside
  it (0087 section 8).
- **What stays on Syncthing:** no Nextcloud data. The path
  `/var/lib/nextcloud/data` leaves `state.replicate` in the cloud modes.
  `custom_apps` holds code from the app store, not user data, and stays
  on Syncthing (0087 section 8).
- **The file locks** stay in Redis (0087). The store does not lock.

### 5. A current instance moves to the store

Nextcloud has no supported command that moves a data directory into
primary object storage. Its administration manual says only that a
primary object store on an existing instance "will make all existing
files on the instance inaccessible". The `occ files:object` commands
(`get`, `put`, `info`, `list`, `delete`, `orphans`) move single objects.
The method that keel follows is the method of the community scripts:

1. Put the site in maintenance mode. Take a backup (section 8).
2. For each row of `oc_filecache` that is a file, write the file of the
   data directory to the object `urn:oid:FILEID`.
3. Rename the storages: `home::UID` to `object::user:UID`, and
   `local::DATADIR/` to `object::store:amazon::BUCKET`.
4. Write `objectstore` into the configuration.
5. Compare each object with its file by size and SHA-256. Leave
   maintenance mode only if all are equal.

`keel spec apply` never changes the storage of a node with data by
itself. A change of `objectstore` on a node with data makes every file
disappear from Nextcloud. keel refuses it and names the move command.
The real test moved the files of a commissioned instance this way (see
the evidence).

### 6. Packaging

- **Garage is a Keel package for now.** Keel builds `garage` from the
  upstream release tag, with its crates vendored, through the pipeline
  of 0096 (a repository `Keel-Linux/garage`, CI, `lintian`,
  `autopkgtest`). When Debian ships Garage, Keel uses the Debian
  package.
- **The overlay** is `keel-overlay-garage` in `common`, in
  `packages/garage/`, as for Syncthing. It depends on `garage` and
  `keel-overlay-wireguard`. It owns `garage.service`, the Nginx file of
  the local endpoint, and a drop-in that restarts Garage on failure.
  The real test gives four rules for it: the manifest declares ports
  3900 and 3901 with `expose: mesh`; the Nginx file of the local
  endpoint says `coraza off`; Garage binds to the address of the node
  on `wg0`, never to the VIP that the holder also carries there; and a
  timer runs `garage repair` for the block references that an
  interrupted upload leaves.
- **No published checksum.** Garage publishes static binaries with no
  checksum and no signature. Keel builds from the release tag of the source and
  does not use the binaries in a product. The real test used the binary
  of v2.6.0, with its SHA-256 in the evidence.
- **Upstream contributions.** The CONTRIBUTING file of Garage v2.6.0
  still refuses contributions made with AI agents (0050 section 5).
  Keel reports defects to Garage as issues, written by a person, and
  carries no patch.

### 7. The spec

keel has no zone key, no secret store in etcd, and the secret channel of
a pair does not reach a third node. Thus the spec declares the values
that all nodes of the store must share, as files, the same way on each
node:

```yaml
overlays:
  garage: enabled
object_store:
  zone: br1                                   # required, one zone per site
  capacity: 200G                              # the space that this node gives
  rpc_secret: file:/etc/keel/secrets/garage-rpc
  peers: [fd1e:f93c:cc96::2, fd1e:f93c:cc96::3]   # mesh addresses of the other store nodes
```

- `zone` is the first zone key of keel. `keel spec validate` refuses a
  store with fewer than 3 zones in the cloud modes. It cannot see the
  zones of the peers, so the commissioning checks that each zone is in
  a different site.
- keel renders `/etc/garage.toml` from the section and the settings of
  section 2, and starts `garage.service`.
- keel asks each peer for its Garage node id over the members' channel
  of the mesh (port 51821, as for the Syncthing device id), and connects
  the nodes. The node with the lowest mesh address applies the layout
  when all peers answer. No other node changes the layout.
- **The keys of an application are declared secrets.** The manifest of
  the application names its bucket. The S3 key id and secret are
  secrets of the spec, `shared: true` (0041), the same on each node.
  Each node imports them (`garage key import`) and makes the bucket and
  its grant. Both steps can run again with no change. No key goes over
  the network from keel.
- The firewall: the overlay manifest declares port 3900 and port 3901
  with `expose: mesh`, so keel opens them on `wg0` only (0097).
- The health of the store is the admin endpoint `/health` of the local
  Garage. The gate of keel-nextcloud closes the site when the store has
  no quorum.

### 8. Backup

The three copies protect against the loss of a zone. They do not
protect against a deletion by a user or by a defect, because a deletion
goes to all copies. The backup set of Keel Nextcloud in the cloud modes
is:

1. a dump of the database (`keel database dump`);
2. then a copy of the bucket with `rclone` (Debian 13), from the store to
   the backup target.

An object that is newer than the dump has no row in the dump, and the
restore leaves it as an orphan. A restore loads the dump and copies the
bucket back. In standalone, the backup set is the dump and the data
directory (keel-nextcloud issue 18).

## Measured

The real test of 2026-12-07
(`evidence/2026-12-07-nextcloud-object-store-quorum-real-test.md`): a
`cloud_advanced` pair of Keel Nextcloud with a Garage node in each of 3
zones, `br1` and `z3` on the BR1 test VM, `br2` on the BR2 test VM.
netem: 250 ms between `br1` and `br2`, 180 ms between `br1` and `z3`,
120 ms between `z3` and `br2`. 6 WebDAV writers for 1 h 35 min.

| Case | Result | Acknowledged files lost |
| --- | --- | --- |
| 1 store node down (each zone in turn) | writes go on | 0 |
| 2 store nodes down | no write acknowledged; writes go on after the start | 0 |
| Partition of the zone of the primary | the cut primary acknowledged nothing; the other node opened in 40 s | 0 |
| Reboot of the primary | the other node opened in 34 s | 0 |
| Power-off of the zone of the primary | all objects read from the 2 other zones; a person promoted the other node (keel fence) | 0 |
| Disk failure of the primary | the other node opened in 26 s | 0 |
| End, 2417 acknowledged files | each with its row and its object, the same SHA-256 | 0 |

Latency of a WebDAV PUT of 4 KiB on the primary in `br1`, 3 zones up:
p50 7.9 s, p99 9.7 s. A GET: p50 1.7 s, p99 3.0 s. Most of the PUT is
the database pair at 250 ms: when the database committed alone, the
same PUT took 2.6 s. A PUT straight to the store took p50 1.9 s and
p99 2.4 s; with the third zone down (a quorum across 250 ms) p50 4.1 s.
The campaign with Syncthing measured about 6 s for one PUT.

## What this amends

- **0050 section 5:** Garage is now used across the 250 ms links, for
  the files of Nextcloud in the cloud modes, with the cost measured
  here. The other applications keep Syncthing.
- **0050 section 8:** for Nextcloud, the store is the place of the
  files, not an exit plan.
- **0087 section 8:** the data directory leaves `state.replicate` in
  the cloud modes.
- **0101 section 3:** the tie-breaker holds the third copy of the
  objects.

## Limits

- **Latency.** Each small PUT costs about 1.5 s to 2 s more than on a
  local disk at these distances, and each small GET one quorum read
  (0.3 s to 0.8 s). The quorum is above the documented limit of Garage
  (200 ms) when the third zone is down. It works, slower.
- **The third zone must be a third place.** The real test simulated
  it. Production has no third zone today (section 3).
- **The database pair keeps its own limits.** The row of a file has the
  guarantee of the database pair, not of the store. The test saw again
  keel issue 387 and a node that stays fenced after it was away. They
  are database work items (0101), not limits of the store.
- **Large files** (multipart uploads) were not tested.

## Work items

1. The package `garage` through the pipeline of 0096.
2. `keel-overlay-garage` in `common`.
3. The spec section `object_store` and its apply in keel.
4. keel-nextcloud: the store in the cloud modes, the move command, the
   backup set.
5. The tie-breaker with a disk, then the same real test with 3 real
   sites.
6. The publication of the package and of an image (the maintainer's
   act).
