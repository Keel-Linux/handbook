# Evidence: failure campaign of Keel Nextcloud in cloud advanced

Date: 2026-12-07. Sites: the BR1 test VM (`keel-pve-br1`) and the BR2 test
VM (`keel-pve-br2`), nested Proxmox VE. The time zone is UTC. For decision
0087 (proposed) and the stable channel of Keel Nextcloud (tracker issue
64). No package was published, no image was built.

No secret is in this file. Output is trimmed. The test data is random.

## Result

**Not ready for the stable channel. 0087 stays proposed.**

The database part holds: no acknowledged row was lost in any case, and at
the end all 139 tables of the `nextcloud` schema had the same `CHECKSUM
TABLE` on both nodes. In the failovers that the watchers saw (FLAP, C5)
the VIP was never on two nodes, and the open marks never on two nodes
that could take writes. In C7 both marks were on from 07:29:36 to
07:32:27, but the old primary had a dead disk and answered 500. The file part does not hold: the files of the data directory
go by Syncthing, which is asynchronous, so a failover can make a replica
the primary while it lacks files whose rows it has. In case C2, 111
acknowledged uploads had their row and no file on the new primary. In
case C7 (a disk failure of the primary), 32 acknowledged uploads were
missing on the new primary, and 15 of them were empty (0 bytes) on the
old primary after its restart. A person must copy files to close such a
gap (keel issue 383).

Three defects of keel-nextcloud were found, fixed test first and merged
(keel-nextcloud pull request 14, merge `ee4438f`). Two defects of keel
were filed (keel issues 383 and 387), one more was added to keel issue
386, and the other findings were filed (keel-nextcloud 17, 18, 19, keel
389, common 88). Keel issue 362 is fixed (keel pull request 373).

| Case | What was done | What the user saw | Recovery with no person | Acknowledged loss |
| --- | --- | --- | --- | --- |
| U1 | upgrade of the published image 19.0-6: keel 0.23.118 to the fix of keel#362, and the files of keel-nextcloud PR 14, on the witness, then B, then A | no change at B (the holder); A answered 503 (replica) | yes | 0 of 129 |
| C1 | `pct reboot` of the replica A | no effect on writes; longest gap 13.1 s (one PUT takes about 6 s) | yes, replicating again at +3 min | 0 |
| C2 | `pct reboot` of the primary B, 64 s after A came back from C1 | no acknowledged write from 06:46:19 (before the reboot, while A caught up) to 06:50:21, then A served | yes for the database | **111 acknowledged files missing on A while A served** (keel#383) |
| FLAP | unplanned: A lost its lease under the CPU load at 06:51:51, B took the VIP back | longest gap 63.5 s | **no**: A held 1 unacknowledged transaction (06:52:48) and stayed read only; a person reseeded it | 0 (all 229 files on B) |
| C3 | `systemctl stop mariadb` on the primary B | closed 07:07:03, open 07:07:18 (15 s) | yes, keel started MariaDB again | 0 |
| C4 | `systemctl stop redis-server` on the primary B | login 500, PROPFIND 503, for 3 min 46 s | **no** (fixed: keel-nextcloud#16) | 0 |
| C4b | `systemctl kill -s KILL redis-server` | Redis back in 1.2 s | yes (systemd) | 0 |
| C4c | C4 again with the fix | Redis back in 1.3 s, started by the gate | yes | 0 |
| C5 | planned `keel database promote` on A | no acknowledged write for 52.6 s | yes | 0 |
| C6 | full disk on the primary A (`fallocate`), 3 min | PUT timed out at the client (30 s); no failover | after a person freed the space, writes again 80 s later | 0 |
| C7 | disk failure of the primary A (`EXT4_IOC_SHUTDOWN`, log flushed) | A answered 500; B open at +109 s | **no**: after the restart A stopped on a duplicate key (keel#387); a person skipped 45 events | **32 acknowledged files missing on B; 15 of them 0 bytes on A** |
| C8 | site loss of the witness zone (`pct stop`), 3 min | no effect; longest gap 15.9 s | yes | 0 |
| C9 | site loss of the replica zone A, 2 min 45 s | no effect; longest gap 10.6 s | yes, A rejoined by itself | 0 |
| C10 | `pct reboot` of the witness | no effect; longest gap 12.0 s | yes | 0 |
| C11 | site loss of the primary zone B | A open at +55 s; longest gap 69.2 s | yes for the database | 0 files missing; the 15 empty files of C7 are now on both nodes |
| C12 | the instanceid row of keel-nextcloud#12 on the live pair | PROPFIND 207, avatar 200 | the replica's pair file followed | 0 |
| C13 | backup and restore: `keel database dump` on the replica, a tar of its data directory, both loaded into a new standalone node by part 4 of the move guide | site open, `needsDbUpgrade: false`, login, avatar | yes | 0 missing of 2155; the 15 empty files of C7 |

End state of the accounting (6 WebDAV writers, an acknowledged write is a
201 or 204):

```
acknowledged 2155 (06:42:22 to 08:05:49), plus 129 in U1
kc9420 (A, primary): files 2326, rows 2323, no-file 0, other-content 15, no-row 0
kc9421 (B, replica): files 2326, rows 2323, no-file 0, other-content 15, no-row 0
kc9423 (restored):   files 2326, rows 2320, no-file 0, other-content 15, no-row 0
```

The "other-content 15" are the files of C7 that are empty. The 0 missing
files at the end are a matter of order: in C11 the old primary of C7 (A)
became the primary again and sent its files. Had B stayed the primary,
all 32 files would be missing on it: 17 could be copied by hand from A,
and 15 are lost (empty on A).

## Defects

| Defect | Where | Status |
| --- | --- | --- |
| A moved site cannot keep its instanceid | keel-nextcloud#12 | Fixed: the optional row `nextcloud_instanceid` of `keel_settings`; tested in C12 and C13. PR 14, merge `ee4438f` |
| The gate can open the site after the VIP left: the passes of the timer and of `--watch` are not serialized. Seen at 06:17:18 to 06:17:22: both gates open for 1 to 4 s, at an unplanned failover before the campaign started | keel-nextcloud#15 | Fixed: one pass at a time (flock), and a second look after the flush of Redis. PR 14 |
| A stopped Redis on the primary stays stopped | keel-nextcloud#16 | Fixed: the gate of the writer starts it again; C4c. PR 14 |
| `instance.fqdn` is lost at each start of a Proxmox container with no DNS domain | keel#362 | Fixed: the entry goes before the Proxmox block. Witness: 3 reboots, `hostname -f` the fqdn and `keel diff` exit 0 each time. keel PR 373, 0.23.132 |
| A failover can make a replica the primary while it lacks acknowledged files | keel#383 | Open: design question for 0050 and 0087 |
| A MariaDB primary that crashes loses the tail of its binary log (`sync_binlog = 0`): its rejoin stops on a duplicate key, and an unacknowledged tail can diverge silently | keel#387 | Open |
| An old holder kept `read_only = 0` for 2 min 23 s after it lost the VIP (06:52:00 to 06:54:23) and committed a transaction at 06:52:48 | keel#386 (comment), the family of keel#377 and #384 | Open; keel PR 380 (another session) works on it |
| An upload acknowledged in the last seconds before a crash is empty after the restart | keel-nextcloud#17 | Open: to decide |
| No backup of the data directory | keel-nextcloud#18 | Open: to decide |
| A node with a dead disk keeps its open mark and answers 500 | keel-nextcloud#19 | Open, low |
| A node made by keel-init in a cloud mode has no monitor | keel#389 | Open: to decide |
| `crowdsec.service` stays failed after a start timeout | common#88 | Open |

Other findings:

- The commissioned nodes have no `monitor` section, so the monit file of
  keel is written but not included (`derived.monit: ... not included`):
  no monit check runs on them, nothing restarts a stopped service (C4),
  and no alert is sent ("no alert sent (/etc/keel/monitor.json: secret
  file not found)" for the semi-synchronous fallback, the file
  replication and the divergence). keel#389.
- A full disk does not move the VIP (C6), as for the MariaDB pair of
  2026-11-01 (finding 6 there).
- The gate opened at 07:07:18 while keel set `read_only` OFF only at
  07:07:24 (C3). In those 6 s a write fails; it is not acknowledged.

## Setup

| Zone | Site | CT | Image | Role |
| --- | --- | --- | --- | --- |
| 1 | BR1 test VM | 9420 (A) | nextcloud 19.0-6 | first primary |
| 2 | BR2 test VM | 9421 (B) | nextcloud 19.0-6 | first replica |
| 3 | BR1 test VM | 9422 (W) | core 19.0-16 | the etcd witness |
| - | BR1 test VM | 9423 | nextcloud 19.0-6 | the restore target, standalone, simple mode |

- The trio was made by `keel-commission --pass cloud_advanced` (the
  runner of `.github` of 2026-12-04, the contract of keel-nextcloud at
  `fd487ee`), B on the BR2 test VM, 3 GB of memory per CT. The run ended
  with 4 failed checks of 120: the replica's keel-init did not come back
  to the shell (its role step took 12 min; the dialog was finished by
  hand), `proof.app.command` on the replica, and `probe-dropped` on the
  primary. The checks of the pair itself (seeded, gate of each node,
  promote, return, no failed unit) passed.
- Images: the published `debian-13-keel-nextcloud_19.0-6_amd64.tar.zst`
  (testing release 2026-12-04 rev 1, sha256 `f467d1dc...2a4b`) and core
  19.0-16. Image 19.0-4, the earlier published one, is no longer on the
  mirror and was not used.
- Three zones, the rule of the maintainer for all tests until a third
  site exists: two zones on BR1 and one on BR2. netem on the host side of
  the veths, by the source address of the peer, one direction for each
  pair of zones:

  | Pair | netem | Measured RTT on the mesh (40 pings) |
  | --- | --- | --- |
  | zone 1 to zone 2 (A to B) | `delay 250ms 25ms loss 1.5%` | 231 to 276 ms, mean 254 ms, 5 % loss |
  | zone 1 to zone 3 (A to W) | `delay 180ms 30ms loss 1%` | 153 to 213 ms, mean 190 ms |
  | zone 3 to zone 2 (W to B) | `delay 120ms 20ms loss 0.5%` | 105 to 145 ms, mean 126 ms |

  With no netem the RTT was 5 ms between BR1 and BR2.
- "Site loss" is `pct stop` of every CT of one zone (one CT per zone).
  The host keeps its page cache, so a `pct stop` loses no data that was
  written but not yet on the disk. Only C7 tested that.
- **Load.** Other sessions used the same VMs. The BR1 test VM had a load
  average of 40 to 74 on 8 CPUs for all of the campaign (other trios, two
  VMs, compiles); BR2 13 to 26 on 4 CPUs. etcd logged "apply request took
  too long" every few seconds. Every time in this file is an upper
  bound. The flap (FLAP) and the failover before the campaign (06:17)
  came from this load, not from a case.
- keel: the package built from keel PR 373 (`2c295a0`, then 0.23.128,
  sha256 `83876325...b03`), installed with `apt-get install ./...deb`.
  The fix was renumbered 0.23.132 later with no change of code.
- keel-nextcloud: the files of PR 14 (`nextcloud.sh`, `40nextcloud`,
  `keel-nextcloud-gate`) copied over those of the image, because the
  files of the layer reach a node only through a new image. The gate of
  the head `37c5470` ran from C4c on.

## Method

- Writers: 3 on the BR1 test VM to the public address of A, 3 on the BR2
  test VM to the public address of B, each a PUT of a new file of 4 KiB of
  random data each 0.5 s, `curl -m 30`. A line `ok TIME NAME SHA256` is
  written only for a 201 or 204. A user is near A or near B; the open node
  is the one that answers. The BR2 network does not let a client outside
  BR2 reach B on port 443.
- After each case and at the end, `verify.sh` on a node: each
  acknowledged file must be in the data directory with the same SHA-256
  and have a row in `oc_filecache`.
- The open mark of each node (`/run/keel-nextcloud/open`) each 50 ms,
  and `ip -ts monitor address dev wg0` for the VIP, in each node; merged
  by time. Both test VMs are synchronized by chrony (offsets of 25 us
  and 23 us).
- What a user saw is from the writers and from the journal of the gate.

## Notes on the cases

**U1, upgrade.** The order was witness (06:18:11 to 06:19:11), B, then
A. The failover of 06:17 had made B the holder before U1 started, so the
order was witness, holder, replica. B kept the site open for all of U1;
129 PUTs were acknowledged and all 129 were on both nodes. No `occ
upgrade` ran: 19.0-6 and the files of PR 14 hold the same Nextcloud
35.0.2.

**C2.** A came back from C1 at 06:46:07 and its Syncthing had not caught
up when B rebooted at 06:47:10. A promoted at 06:50:16 and opened at
06:50:21. On A, 128 acknowledged files were checked: 111 had their row
and no file. On B all were there.

**FLAP.** At 06:51:51 A had no renewal confirmed by the majority for 6 s
(the load), B claimed at 06:52:02, A deleted the VIP at 06:52:00.94 and B
added it at 06:52:02.86: no overlap. A committed an `UPDATE` of
`oc_files_versions` at 06:52:48, 48 s after it lost the VIP, with
`read_only` still 0 (set ON at 06:54:23). The row it touched (version 410
of file 447) has, on B, the id of `r-b1-496.bin`, which B acknowledged at
06:52:32. keel found the errant GTID and kept A read only. `keel spec
apply --system-only --destroy-local-database` reseeded A from B, so the
row of A was discarded; `r-b1-496.bin` is whole on all nodes at the end.

**C4.** No Redis password was found in `nextcloud.log`, in the journal or
in the nginx logs during the outage (the password of the session user
searched as a fixed string).

**C7.** The shutdown was at 07:27:47. The last acknowledged PUT on A was
at 07:27:45.79. B promoted at 07:29:40. Until A was stopped (07:32:27),
A answered 500: its mark stayed in `/run`, and the gate could not run on
the dead file system. A could not commit (its disk was dead). After the
start at 07:32:46, A held the 32 files that B lacked, as local changes of
its receive-only folder (`receiveOnlyChangedFiles` 40), which Syncthing
never sends. The rejoin by GTID stopped at once: `Duplicate entry '1270'
for key PRIMARY` on `oc_filecache`; `sync_binlog` is 0 on both nodes.
`--destroy-local-database` did not help (no errant GTID is recorded for
this state); the duplicate events were skipped by hand (45 events,
`sql_slave_skip_counter`). There is no documented way for this state.

**C12.** On the primary, by the steps of the guide: gate stopped, the row
`nextcloud_instanceid` set to `5f3a9c0e1b2d4` (13 hexadecimal digits, as
an old server makes), `appdata_<old id>` renamed, gate started. The gate
wrote the pair file at 08:03:29 and opened at 08:03:30. The replica held
the new instanceid when its database had the row (by 08:13).

**C13.** The dump of keel (`/var/backups/keel/mariadb/dump-<time>.sql.zst`,
all databases) and a tar of the data directory, taken on the replica B at
08:13:32 and 08:13:54, copied to CT 9423 (SHA-256 compared), loaded with
`zstd -dc | mariadb` and `tar -x`. The rows of `keel_settings` came with
the dump, so the gate wrote the secret, the salt and the instanceid of the
pair, and the site opened. The image of 9423 is 19.0-6, whose gate does
not read the instanceid row; with it the pair file had the instanceid of
the secret and the appdata directory did not match, so the files of PR 14
were copied in, as on the pair. The data directory has no backup of
its own in Keel: the dump covers the database only, and the restore needs
a copy of the files taken at the same time.

## Not tested here

- A real desktop or mobile client; a data directory of 10 GB; uploads of
  1 GB with the memory of the nginx workers logged (0087, tests 4 to 6).
- A cut of the link between the zones (only power losses and reboots).
- `occ upgrade` from one major to the next on the pair.
- A quiet host: all timings come from a host at a load of 40 to 74.

## Cleanup

CTs 9420, 9421, 9422 and 9423 were destroyed at the end on both test VMs,
with the netem rules of their veths and the test files under
`/root/nc9420` of each VM.
