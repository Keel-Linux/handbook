# Evidence: the files of a failover, real test (keel#383, #387, #389)

Date: 2026-12-07. Sites: the BR1 test VM (`keel-pve-br1`) and the BR2 test
VM (`keel-pve-br2`), nested Proxmox VE. The time zone is UTC. For keel
issue 383 (keel pull request 398), with keel PR 394 (keel#387), PR 397
(keel#389), PR 380 (keel#377, #384, #386) and PR 396 (keel#386). No package
was published and no image was built.

No secret is in this file. The test data is random.

## Result

| Criterion | Result |
| --- | --- |
| Planned stops (reboot, `keel database promote`) lose 0 acknowledged files | **Pass**, 6 runs, 0 of 3094 lost |
| Unplanned failover: the gap closes with no person when the old node returns | **Pass for the files** (after the fixes of D4 and D9). The files that the old primary acknowledged in the last 2 s to 4 s before a disk failure are lost: they are empty on its disk (the named limit of 0050) |
| Database: 0 acknowledged rows lost | **Pass**: 0 in every case; `CHECKSUM TABLE` equal on both nodes at the end (WordPress 12 tables, Nextcloud 139 tables) |
| No person needed for the database | **Not met in one case** (D10): a power-off left an unacknowledged transaction in the old primary's binary log |

The test found 12 defects (D1 to D12). D1 to D6, D8 and D9 were fixed in
PR 398 during the test and checked again. D7 is now a named limit. D10 and
D11 are open. D12 came from the local merge of the lab build only.

## Setup

| Zone | Site | Nextcloud | WordPress | Role |
| --- | --- | --- | --- | --- |
| 1 | BR1 test VM | 9510 (A) | 9513 (A) | first primary |
| 2 | BR2 test VM | 9511 (B) | 9514 (B) | first replica |
| 3 | BR1 test VM | 9512 | 9515 | etcd witness (core 19.0-16) |

- Each trio was made by `keel-commission --pass cloud_advanced` (the runner
  of `.github` of 2026-12-04). Images: `keel-nextcloud` 19.0-6 (sha256
  `f467d1dc...2a4b`), `keel-wordpress` 19.0-24 (sha256 `b58ab2c5...8e64`).
  WordPress: 109 checks passed. Nextcloud: 119 passed and 1 failed
  (`proof.app.command`, as in the campaign of 2026-12-07). The first
  Nextcloud run stopped: the replica's keel-init was silent for more than 9
  minutes in `40nextcloud`, and the runner said `KC_STUCK`. The second run
  had `KC_CONSOLE_STEPS=400`.
- netem on the host side of the veths, by the source address of the peer:
  zone 1 to zone 2 `delay 250ms 25ms loss 1.5%` (measured 231 to 279 ms,
  mean 251 ms); zone 1 to zone 3 `delay 180ms 30ms loss 1%` (151 to 211 ms,
  mean 178 ms); zone 3 to zone 2 `delay 120ms 20ms loss 0.5%` (104 to 144
  ms, mean 124 ms).
- Load average of the BR1 test VM before each run: 2.1 to 6.5, except one
  pre-test (18.1); that run was not counted. The BR2 test VM had a load of
  8 to 9 on 4 CPUs and an IO pressure of about 45 % ("some", avg60).
- Writers: 3 on each test VM, each one write every 0.5 s. Nextcloud: a
  WebDAV PUT of 4 KiB, acknowledged = 201 or 204. WordPress: a media upload
  by the REST API (multipart, as a browser sends it), acknowledged = 201
  with the attachment id; a WordPress writer writes only while its node
  carries the VIP. After each case each acknowledged write is checked in
  both nodes: the file has the same SHA-256, and its row is there
  (`oc_filecache`, or the attachment's `_wp_attached_file`).
- Cases: reboot of the primary (`pct reboot`); power-off of the primary
  zone (`pct stop`, start after 3 min); disk failure of the primary
  (`EXT4_IOC_SHUTDOWN` with the log flushed, then stop and start); old
  primary with a file lag, then power-off (the primary's syncthing port
  blocked for 40 s); a planned `keel database promote`.

### keel builds

| Build | What | sha256 of the .deb |
| --- | --- | --- |
| pre | PR 398 at `bdba14b` (0.23.136) | `b4d6f62a...1bc4` |
| a6b6ddd | PR 398 at `a6b6ddd` | `3d4a7b0e...7d19f` |
| lab1 | main `4a8d0c8` + 398 `63a4c36` + 394 + 397 + 380 + 396 | `dc543cc0...3724` |
| lab2 | the same with 398 `fbf4bfa` | `9f7db23a...2d409` |
| lab3/lab4 | 398 `d41063c` (main `07cf3d6`, with 397) + 394 `89ec8a0` + 380 + 396; lab4 corrects the local merge (D12) | `e8dbe3ca...4d21` |

The builds are local (`dpkg-buildpackage -b`), installed with `apt-get
install ./keel.deb` on the witness, then the replica, then the primary.
After the upgrade, `keel spec apply --system` was run on each node of the
pairs: `sync_binlog` 1 is set only by an apply, not by the upgrade.

## Cases

Times are from the writers and the journals. "Gap" is the longest time
between two acknowledged writes. "Hold" is the time of `keel database
hold-files` at the stop of the primary.

| Case | Build | App | Acknowledged | Lost | Corrupted | Hold, send-back | Gap |
| --- | --- | --- | --- | --- | --- | --- | --- |
| reboot | pre | WP | 674 | 0 | 0 | hold 3.9 s | 34.0 s |
| power-off | pre | WP | 1279 | 0 | 0 | 0 files sent back | 34.1 s |
| disk failure | pre | WP | 1128 | 0 | **121** (D4) | the empty files replaced good copies | - |
| planned promote | pre | NC | 120 | 0 | 0 | holder drain 11.8 s | - |
| disk failure | a6b6ddd/lab1 | WP | 998 | 16 (last 4 s) | 0 | 97 held, 0 given back | - |
| reboot | lab1 | WP | 1248 | 0 | 0 | hold 3.6 s | 34 s |
| power-off | lab1 | WP | 580 | 3 not on the primary (D9) | 0 | "3 given back", not given | 116.2 s |
| reboot | lab1 | NC | 212 | 0 | 0 | hold 2.4 s | 50.6 s |
| power-off | lab2 | WP | 1194 | 0 | 0 | 3 given back (unacknowledged) | 30.8 s |
| file lag + power-off | lab2 | WP | 628 | 0 | 0 | 3 held, 3 given back, on the primary | 42.8 s |
| power-off | lab2 | NC | 665 | 0 | 0 | 3 held, 3 given back | 36.5 s |
| disk failure | lab2 | NC | 282 | 3 (last 2 s) | 0 | 50 held, 0 given back | 141.1 s |
| planned promote | lab4 | WP | 636 | 0 | 0 | caught_up 120 s limit, drain 8.9 s, 107 left, 0 to send back | outage 2 min 6 s |
| planned promote | lab4 | NC | 204 | 0 | 0 | holder drain 1.5 s | 15.6 s |

Notes:

- **Lost** files are acknowledged files that are not on the new primary at
  the end. In the two disk failures they are the uploads of the last 4 s
  (WordPress, 13:13:51 to 13:13:55) and 2 s (Nextcloud, 15:07:06) before
  the failure at 13:13:55 and 15:07:08. The old primary held them as empty
  files after its restart (its page cache was lost), so no node had their
  content. Their rows are on the new primary. This is the loss window of
  an unplanned failover that 0050 names, and keel-nextcloud issue 17.
- **Corrupted** (D4, build pre): after the disk failure, the empty files of
  the old primary were newer versions for syncthing, and the send-back
  replaced 121 good copies on the new primary with empty files. The good
  copies were only in the new primary's `.stversions`. From `a6b6ddd` on,
  the old primary keeps its local changes in
  `.stversions/keel-returned-<time>/`, gives back only what the primary
  has no entry of, and never an empty file: 0 corrupted since.
- The planned promote of WordPress waited 120 s for the replica's files
  (the BR2 replica did not keep up with 6 writers), then went on, and the
  new primary waited 2 min for its database to apply the relay log
  (sync_binlog 1 on a slow disk, see below). No acknowledged write was
  lost.
- One WordPress run at 15:21 (build lab3) is not in the table: the local
  merge of the lab build had lost a function (D12), and the promotion
  stopped with a `NameError` for 3 min. It lost no acknowledged write (175
  checked).

### The old primary's rejoin (no person)

| Case | Database | Files |
| --- | --- | --- |
| reboot (all) | rejoined, no errant GTID | 0 to 3 held, gap closed |
| power-off WP lab1, NC lab2 | rejoined, no errant GTID | gap closed (lab2) |
| power-off WP lab2 | **diverged**: 1 transaction the holder lacks (D10); a person ran `keel spec apply --system-only --destroy-local-database` | after the reseed: 3 held, 3 given back |
| disk failure WP (sync_binlog 0) | SQL thread stopped on 1062; **keel#387 (PR 394) reseeded it by itself** from the holder 10 min later, after the upgrade | 97 held, 0 given back |
| disk failure NC (sync_binlog 1) | rejoined, no errant GTID | 50 held, 0 given back |

## Defects

| Id | Where | What | Status |
| --- | --- | --- | --- |
| D1 | keel PR 398 | At a shutdown the transient `keel-vip-control` stopped first: the VIP dropped at 12:09:24, before the hold ended at 12:09:28. The lease lived to its TTL, so the replica claimed at 12:09:49 with every file | Fixed (`63a4c36`): the controller is `Before=keel-file-hold.service`; at 13:30:54 the hold ended, then the controller stopped |
| D2 | keel PR 398 | The send-back's `POST /rest/db/scan` waited while the folder pulled 841 files: 3 timeouts of 120 s, the follow exited 16 for 5.5 min | Fixed (`a6b6ddd`): no blocking scan |
| D3 | keel PR 398 | The count of files sent back added this node's own needFiles | Fixed: held / given back / conflict / not given back |
| D4 | keel PR 398 | After a disk failure the send-back replaced 121 good copies on the new primary with empty files | Fixed (`a6b6ddd`); checked in two disk failures, 0 corrupted |
| D5 | keel PR 398 | At boot, syncthing started from the last rendered file (primary, not paused) and sent before the follow paused it | Fixed (`a6b6ddd`): ExecStartPre pauses the folders while the role is not known |
| D6 | keel PR 398 `a6b6ddd` | `After=keel-vip-control.service` in `keel-file-hold.service` made systemd keep a unit object of that name: `systemd-run --unit=keel-vip-control` failed, and keel-vip restarted 9 to 47 times on all 6 nodes; no node carried the VIP, and the Nextcloud node A had `read_only` 0 with no VIP | Fixed (`63a4c36`). After the fix keel-vip had 0 restarts on all nodes, and A took the VIP itself (it held the newest claim): VIP on wg0, `read_only` 0, B replicating with lag 0 |
| D7 | keel PR 398 | After the disk failure the new primary waited the full 60 s of FILE_DEFER: the holder's syncthing stayed "connected" with a dead disk (claim at +81 s) | Named limit, not changed |
| D8 | keel PR 398 | Files that the dead primary had announced but whose data no node had kept the new primary at needFiles 8 for ever; the send-back waited for needFiles 0 and never ended, and the lag record stayed "behind" | Fixed (`fbf4bfa`): a step waits for the folder idle only |
| D9 | keel PR 398 | The send-back said "3 given back" and went to receive only; the 3 acknowledged files stayed local changes on the old primary | Fixed (`fbf4bfa`): the send ends when the primary has each file; checked: 3 acknowledged files given back and on the primary with the same SHA-256 |
| D10 | keel (rejoin) | A power-off of the WordPress primary at 14:08:06 left one transaction in its binary log (sync_binlog 1) that the replica never got: the `_wp_attached_file` row of an upload that the client never had acknowledged (HTTP 000). The rejoin refused it as errant, and a person had to reseed | Open: an unacknowledged tail after a crash still needs a person |
| D11 | keel#389 / keel-nextcloud | With the monitor now included, the probe `keel-check-redis` (`redis-cli -s /run/redis/redis-server.sock`) gets "Permission denied" under monit: monit restarted a healthy Redis on the Nextcloud primary at 14:03, 14:05 and 14:07, then unmonitored it. Monit was stopped on the two Nextcloud nodes for the rest of the test | Open |
| D12 | lab build only | The local merge of PR 394 with PR 380 and 396 lost the nested function `may_write` in `dbfollow._primary`: `NameError` at the promotion. The PRs alone hold it; whoever merges them second must keep it | Lab only; a note for the merge order |

Other findings:

- **keel#389 works for the units**: after `keel spec apply --system`,
  `/etc/monit/conf.d/keel-manifest.conf` is a link and `keel diff` says
  `derived.monit.included: same (true)`. On the WordPress replica, postfix
  stopped at 14:47:55 was started again at 14:50:59 (3 min 4 s), and
  nginx stopped at 14:52:49 at 14:55:04 (2 min 15 s): two cycles of 120 s.
  `monit summary` does not work (no `set httpd`). With no channel, each
  alert says "no alert sent (/etc/keel/monitor.json: secret file not
  found)".
- **The cost of sync_binlog 1** (keel#387). The replica on the BR2 test VM
  (IO pressure about 45 %) applied about 1.8 WordPress uploads per second
  and about 2 to 6 Nextcloud transactions per second, while 6 writers
  wrote about 3 uploads per second. Its database lag reached 401 s
  (WordPress) and 1252 s (Nextcloud); it caught up 8 min and 27 min after
  the writers stopped. A failover to it then waits for its relay log: the
  promotions after the power-off (lab1) and the disk failure (lab2) took 97
  s and 107 s after the claim. The primary's write rate did not drop
  visibly. Before PR 394, with sync_binlog 0, this replica kept up.
- **The file rate** over 250 ms with 1.5 % loss: the returning WordPress
  node pulled 841 small files in about 5.5 min (about 2.5 files per
  second). Under 6 writers the replica's file lag grew (needFiles 83, 105,
  132 in 2 min).
- **keel-wordpress issue 52** (found here, fixed in keel-wordpress PR 53):
  the replica wrote an upload into `wp-content/uploads` before its
  read-only database refused it (77 files). The test copied
  `keel-replica.php` of PR 53 into both WordPress nodes; WordPress writers
  also write only to the VIP holder.
- **WordPress acknowledges a partial upload at a disk failure**: one upload
  got 201 at the moment of the failure, and its post row was on both nodes,
  but its `_wp_attached_file` row was not on either (not a keel defect).

## Not tested here

- A failover under a load average over 16 on the BR1 test VM.
- The PostgreSQL pairs.
- The alert channels (no `monitor` section with a channel was declared).

## Cleanup

The CTs 9510 to 9515 are destroyed, and netem went with their veths. The
lab files on the two test VMs are removed.
