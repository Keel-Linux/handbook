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
- Two code states were tested. The node 9700 had the first state (commit
  `f7f788b` and `bd00c3d`). The pair had the final state, after the
  security review (unit hardening, download first, dump in maintenance,
  web user in its own session).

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
| Request as a directory with a subdirectory, by www-data | refused and removed. The path unit stays active, no loop |
| www-data access | cannot list the requests, cannot write the status, cannot read `work` |
| Minor release by the unit of the daily timer (`systemctl start keel-wordpress-update-minor.service`) | 7.1.4 to 7.1.5. Checksums pass, `keel_core_version` 7.1.5, syslog entry and a mail to root, owners correct, front page 200 |
| Plugins from wp-admin (WordPress keeps these updates) | install of hello-dolly: success. Update of classic-editor 1.6.3 to 1.7.0: success. Auto-update toggle on duplicate-post 4.4, then the system cron of the web user applied 4.7. pt_BR core language installed |
| Major release from the panel, 7.1.5 to 7.2 | state `done`, `db_version` 61833 to 64486, pt_BR translation updated, checksums pass, owners correct, front page 200. Notice: "Keel updated WordPress from 7.1.5 to 7.2" |
| Reinstall of 7.2 with links to `/etc/shadow` put by www-data in `plugins` and `uploads` | `done`. `/etc/shadow` stays root:shadow 0640 |
| SSH: `keel-wordpress-update` | "WordPress 7.2 is the latest release", rc 0 |
| SSH: `keel-wordpress-update 7.0.9` | refused, rc 1 |
| SSH as www-data | "must run as root" |
| A `timeout` of 3 s on a www-data process from a unit with the final capability set | the process is killed (rc 124), nothing stays |

## Pair 9702 (primary, BR1) and 9703 (replica, BR2), final code

| Test | Result |
| --- | --- |
| `--setup` on both | rc 0. 9702 has `read_only` 0, 9703 has `read_only` 1 and `role=replica` |
| A request on the replica (written by www-data) | refused: "This node is the replica of a cloud pair. Update WordPress on the primary node; the replica takes the same version by itself." No file changed |
| The panel of the replica | the login page says "This node is the replica of a cloud pair. Its database is read only, so a login cannot be recorded here. Log in on the primary node." So no plugin install or update can start on the replica |
| Update from the panel of the primary, 7.1.4 to 7.2 | state `done`, `db_version` 61833 to 64486, `keel_core_version` 7.2, checksums pass. Run under the hardened unit (`NoNewPrivileges`, `SystemCallFilter=@system-service`, `ProtectProc=invisible`), no EPERM in the journal |
| The replica follows (its timer, 10 minutes) | at 16:01 the follow unit read `keel_core_version` 7.2 from the replicated database and installed 7.2. Checksums pass, core owned by root, front page 200, status `done` (source `follow`) |
| Reinstall request of 7.2 from the panel of the primary, with the checksum failure injected | state `restored`: "WordPress 7.2 runs again". Checksums pass, `db_version` 64486, no `.maintenance`, front page 200. The replica: IO and SQL threads run, `db_version` 64486, no SQL error. The service ends `failed` (exit 1), the path unit stays active |

## Limits of this test

- The daily timer was not waited for: its service was started by hand.
  The follow timer of the replica ran by itself.
- No image was built with the change. The nodes got the files by hand,
  as an existing node does.
- ntfy notice (0085) is not built. The executor uses syslog and a mail
  to root.
