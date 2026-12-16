# Evidence: WordPress core updates from wp-admin by a root executor (decision 0107)

Date: 2026-12-16, 14:30 to 16:20. Sites: the BR1 test VM and the BR2
test VM, nested Proxmox VE. The time zone is UTC.

No secret is in this file. The passwords of the test are not shown. The
addresses of the test VMs and of the test containers are not shown.

## Verdict

**PASS.** The Update button of wp-admin updates the WordPress core
through the root executor, the ownership boundary stays, a failure puts
the saved copy back, bad requests are refused, and a pair updates the
primary while the replica follows.

## Method

- Image: the published stable image `keel-wordpress` 19.0-26 (template
  SHA-256 `5213b211...`), WordPress 7.1.4, wp-cli 2.12.0.
- The nodes are "existing nodes": the files of the branch were copied
  onto them and `keel-wordpress-update --setup` was run, as the README
  tells an operator of a node older than 19.0-28.
- The panel steps go through HTTP with a real login (nonce and cookie),
  as a browser does.
- Containers: 9700 (BR1, cloud_simple, Coraza and Anubis on), a pair made
  by `keel-commission` (cloud_simple): 9702 on BR1 (primary) and 9703 on
  BR2 (replica). The commission of the pair passed before the test
  (`keel-commission: PASS`, all cross-site cases).
- Several code states of `keel-wordpress` were tested; each table row
  names its state when it matters. The node 9700 had `f7f788b` plus
  `bd00c3d`, and later rows the fixes of the security review before
  `c5496dd`. The pair had `5e3d638` (hardened units, web user in its own
  session) for the setup, the update of the primary and the follow of
  the replica, and `d50c76e` (the merged state of PR 58: download first,
  dump in maintenance, state `stopped`) for the injected failure. The
  node 9704 had the merged master `080dcd8` and then the branch of PR 61.

## Node 9700, existing node, single

| Test | Result |
| --- | --- |
| `--setup` on an existing node | rc 0. Request directory 0730 root:www-data, work 0700. `AUTOMATIC_UPDATER_DISABLED` removed from `wp-config.php`, `WP_AUTO_UPDATE_CORE` false. Path unit active, 2 timers set |
| Notice on the Updates page and the Dashboard | shown, to an administrator |
| Checksum failure injected (verify-checksums of the live tree fails), panel request 7.1.4 to 7.2 | state `restored`. Version 7.1.4, `db_version` 61833 to 64486 and back to 61833, checksums pass, no `.maintenance` left, the notice shows the failure and the log |
| Forged panel POST of 7.0.9 | refused: not the latest release |
| Panel POST of `7.2;id` | HTTP 400 from the must-use plugin, no request file |
| Request with 5 fields, written by www-data | refused: "four fields" |
| Request as a link to `/etc/shadow`, by www-data | refused: "not a regular file". Nothing of the file in the status |
| Request as a directory with a subdirectory, by www-data (fixes of the review, before `c5496dd`) | refused and removed. The path unit stays active, no loop |
| www-data access | cannot list the requests, cannot write the status, cannot read `work` |
| Minor release by the unit of the daily timer (`systemctl start keel-wordpress-update-minor.service`) | 7.1.4 to 7.1.5. Checksums pass, `keel_core_version` 7.1.5, syslog entry and a mail to root, owners correct, front page 200 |
| Plugins from wp-admin (WordPress keeps these updates) | install of hello-dolly: success. Update of classic-editor 1.6.3 to 1.7.0: success. Auto-update toggle on duplicate-post 4.4, then the system cron of the web user applied 4.7. pt_BR core language installed |
| Major release from the panel, 7.1.5 to 7.2 | state `done`, `db_version` 61833 to 64486, pt_BR translation updated, checksums pass, owners correct, front page 200. Notice: "Keel updated WordPress from 7.1.5 to 7.2" |
| Reinstall of 7.2 with links to `/etc/shadow` put by www-data in `plugins` and `uploads` | `done`. `/etc/shadow` stays root:shadow 0640 |
| SSH: `keel-wordpress-update` | "WordPress 7.2 is the latest release", rc 0 |
| SSH: `keel-wordpress-update 7.0.9` | refused, rc 1 |
| SSH as www-data | "must run as root" |

## Pair 9702 (primary, BR1) and 9703 (replica, BR2), final code

| Test | Result |
| --- | --- |
| `--setup` on both | rc 0. 9702 has `read_only` 0, 9703 has `read_only` 1 and `role=replica` |
| A request on the replica (written by www-data) | refused: "This node is the replica of a cloud pair. Update WordPress on the primary node; the replica takes the same version by itself." No file changed |
| The panel of the replica | the login page says "This node is the replica of a cloud pair. Its database is read only, so a login cannot be recorded here. Log in on the primary node." So no plugin install or update can start on the replica |
| Update from the panel of the primary, 7.1.4 to 7.2 (`5e3d638`) | state `done`, `db_version` 61833 to 64486, `keel_core_version` 7.2, checksums pass. Run under the hardened unit (`NoNewPrivileges`, `SystemCallFilter=@system-service`, `ProtectProc=invisible`), no EPERM in the journal |
| The replica follows (its timer, 10 minutes; `5e3d638`) | at 16:01 the follow unit read `keel_core_version` 7.2 from the replicated database and installed 7.2. Checksums pass, core owned by root, front page 200, status `done` (source `follow`) |
| Reinstall request of 7.2 from the panel of the primary, with the checksum failure injected (`d50c76e`) | state `restored`: "WordPress 7.2 runs again". Checksums pass, `db_version` 64486, no `.maintenance`, front page 200. The replica: IO and SQL threads run, `db_version` 64486, no SQL error. The service ends `failed` (exit 1), the path unit stays active |

## Node 9704, existing node where the old command ran

A new container from the published 19.0-26 image, on BR1.

| Test | Result |
| --- | --- |
| Plugin update from wp-admin (classic-editor 1.6.3 to 1.7.0), then the old command over SSH (`keel-wordpress-update` of 19.0-26) | the old command updated the core to 7.2 and gave `wp-content/upgrade-temp-backup` and `upgrade-temp-backup/plugins` to root |
| Plugin update from wp-admin after that (duplicate-post 4.4) | **fails**: `fs_temp_backup_move`, "Could not move the old version to the upgrade-temp-backup directory". This is a defect of the old command on existing nodes |
| Files of merged master `080dcd8`, `--setup` | the two directories stay root's; the plugin update still fails. `--setup` of PR 58 does not repair this |
| Files of PR 61, `--setup` | the root entries are removed, the directory is the web user's. The plugin update from wp-admin works: duplicate-post 4.4 to 4.7 |
| Request from the panel with `api.wordpress.org` blocked (PR 61) | state `stopped`: "cannot read the releases of WordPress ... Nothing was changed." The notice of wp-admin shows it. The path unit stays active |
| Reinstall request of 7.2 from the panel (PR 61) | state `done`, checksums pass |
| Core put back to 7.1.5, then `keel-wordpress-update` over SSH (PR 61) | 7.1.5 to 7.2, state `done`, checksums pass, core all root, front page 200; a plugin install from wp-admin works after it |
| Time limit of the web user's wp-cli: a transient unit with the properties of the units runs `timeout -k 3 3 runuser -u www-data -- env -i ... setsid -w sleep 40`; the process is looked for from outside the unit | with `CAP_KILL` in the bounding set (as the units have): killed. Without `CAP_KILL`: the www-data process stays. So the units need `CAP_KILL`, and they have it |

A test on 9700 (a check from inside a unit with `ProtectProc=invisible`)
gave "killed" in both cases. It could not see the processes of the web
user, so it proved nothing. The row above replaces it.

During the test on 9704, CrowdSec banned the address of the container
itself after the HTTP 403 answers of the test client. The ban was
removed by hand. This is a property of the test client, which connects
to the site name.

## Limits of this test

- The daily timer was not waited for: its service was started by hand.
  The follow timer of the replica ran by itself.
- No image was built with the change. The nodes got the files by hand,
  as an existing node does.
- ntfy notice (0085) is not built. The executor uses syslog and a mail
  to root.

## Node 9705 (BR2), no lost writes (keel-wordpress PR 65)

A new container from the published 19.0-26 image on BR2 (BR1 was frozen
for the integrated gate of keel), with the files of PR 65 and `--setup`.

| Test | Result |
| --- | --- |
| `--setup` | the lock `/var/lib/keel-wordpress/cron.lock` (0644 root) is made. `php -l` of the must-use plugin passes |
| `wp cron event run --due-now` as www-data with the hold in place | refused: "Keel updates the WordPress core now; the scheduled tasks wait." (rc 1). The due event stays and runs after the hold ends |
| The line of `/etc/cron.d/wordpress-cron` with the hold in place | does not run (rc 1, no output, so no mail) |
| Panel request 7.1.4 to 7.1.5 under the real unit, with a wp-cli process of www-data busy for about 25 s | the download ran while the site was up (19:39:34). The copy of the database waited until the busy process ended (19:39:49). State `done` |
| SSH update 7.1.5 to 7.2 with a write to the database injected after `update-db` (the verification fails) | state `held`. Front page and wp-admin 503, the cron hold and the held mark stay, the write is kept. `--minor` does nothing (rc 0). SSH is told to run `--held-restore` or `--held-keep` |
| `--held-keep` | state `kept`, front page 200, no hold, the write is still there |
| A second held update, then `--held-restore` | state `restored`, WordPress 7.1.5, the injected write is gone (as the message says), checksums pass, no `.maintenance`, no hold, core all root |
| Panel request with the verification failing and no other write | state `restored`. The unit: `Result=success`, exit 0, not failed. No failed unit, no EPERM |
| SSH update 7.1.5 to 7.2, `update-db` made slow, the executor sent TERM while `update-db` runs (as the time limit of the unit does) | state `held`: "The update was stopped (a time limit or a signal) after the copy of the database". Front page 503, cron hold and held mark in place |
| `--held-restore` after that | state `restored` 7.1.5 to 7.2, "WordPress 7.1.5 runs again", checksums pass, front page 200, no hold, no `.maintenance` |

During this test my test script replaced `/usr/local/bin/wp` of the
container by a wrapper that called itself (a fault of the test, not of
the executor). The wp-cli of the image was put back from the published
template (same size, 7142777 bytes) before the TERM test.
