# Evidence: move of a TurnKey Nextcloud to Keel Nextcloud (tracker 64)

Date: 2026-12-06. Site: the BR1 test VM (`keel-pve-br1`), nested Proxmox
VE. The time zone is UTC. For tracker issue 64: a migration path from
TurnKey Nextcloud to Keel Nextcloud. Keel Nextcloud goes to the stable
channel only after the tested path passes.

The guide is `docs/migrate-from-turnkey.md` of keel-nextcloud (pull
request 13). This test ran the steps of the guide as scripts.

No secret, no customer data and no production address is in this file.
All data is test data. Output is trimmed.

## Result

The path passes. 17 of 17 checks pass on the Keel node after the move, and
again after 2 reboots. `keel spec apply --system` reports 0 changes and
`keel diff` exits 0. The cron of Nextcloud runs. One reboot without a DNS
domain on the container gave `keel diff` exit 13 (keel issue 362); with
the DNS domain, exit 0.

| Check | Source, 29.0.4 | Source, after each hop to 34.0.6 | Keel node, after the move | Keel node, after reboot |
| --- | --- | --- | --- | --- |
| password login, alice and bob (OCS) | PASS | PASS | PASS | PASS |
| wrong password refused (401) | PASS | PASS | PASS | PASS |
| app password of the source over WebDAV (needs the same `secret`) | PASS | PASS | PASS | PASS |
| 139 user files, SHA-256 the same as the manifest of the source | PASS | PASS | PASS | PASS |
| user share: bob sees, reads and writes into the folder of alice | PASS | PASS | PASS | PASS |
| public link, SHA-256 of the file | PASS | PASS | PASS | PASS |
| calendar event (CalDAV) | PASS | PASS | PASS | PASS |
| contact (CardDAV) | PASS | PASS | PASS | PASS |
| custom avatar (`X-NC-IsCustomAvatar: 1`) | PASS | PASS | PASS | PASS |
| theming logo, SHA-256 of the file | PASS | PASS | PASS | PASS |
| preview of an image | PASS | PASS | PASS | PASS |
| Deck board (app from the app store) | PASS | PASS | PASS | PASS |
| note (Notes, app from the app store) | PASS | PASS | PASS | PASS |

| Check on the Keel node | Result |
| --- | --- |
| `occ status` | 35.0.2, `maintenance: false`, `needsDbUpgrade: false` |
| `occ integrity:check-core` | no error, exit 0 |
| `occ app:list --shipped=false` | calendar 6.7.1, contacts 8.10.0, deck 1.19.3, notes 6.1.1, all enabled, none disabled |
| cron | `lastcron` went from 1796556137 to 1796556322 (5 min, the timer); `keel-nextcloud-cron.service` inactive, not failed |
| the gate | open after the start. The import wrote `keel-pair.config.php` with the secret and the salt of the source; the 2 rows of `keel_settings` hold the same values (SHA-256 compared, not printed). The gate found nothing to change: it logged only `the node takes writes: Redis emptied, the site is open` |
| `oc_storages` | one root storage, `local::/var/lib/nextcloud/data/` |
| old `appdata_<id>` rows in `oc_filecache` | 0 |
| `keel spec apply --system`, 2 runs after the move | `0 change(s), 0 failed`, 2 times |
| `keel diff` after the move | exit 0, `20 same, 0 drift` |
| `pct reboot`, no DNS domain on the container | `keel diff` exit 13: `instance.fqdn: unknown` (keel issue 362); 17 checks PASS |
| `pct set --searchdomain`, `pct reboot` | `keel diff` exit 0; 17 checks PASS; 2 applies, 0 changes |
| `systemctl is-system-running` | `running`, no failed unit |

## Versions

| Item | Source | Target |
| --- | --- | --- |
| Template | `debian-12-turnkey-nextcloud_18.1-1_amd64.tar.gz`, sha256 `ba85242226b89fd49a511d6823e8089dade2a08dcaefe2d3809a5626806dbfa8`, good signature of the TurnKey Bookworm images key (`2614 7592 087C 0EDE 4214 3B63 7761 DEBA BBCF BA7C`) | `debian-13-keel-nextcloud_19.0-6_amd64.tar.zst` (testing release 2026-12-04 rev 1), sha256 `f467d1dcbe5e19ebe9018b6e51551c173b3e58891d014ebf6c3571fe83fe2a4b`, sha512 the same as the mirror, good signature of the Keel images key |
| Debian, PHP | 12, PHP 8.2.20 | 13, PHP 8.4.26 |
| Database | MariaDB 10.11.6 | MariaDB 11.8.6 |
| Nextcloud | 29.0.4 | 35.0.2 |
| keel | none | 0.23.118, keel-core 0.1.5 |

The PHP limits of each major, from `lib/versioncheck.php` of the signed
tarballs (good signature of Nextcloud Security,
`28806A878AE423A28372792ED75899B9A724937A`):

| Release | PHP accepted | Upgrades from |
| --- | --- | --- |
| 30.0.17 | 8.1 to 8.3 | 29.0, 30.0 |
| 31.0.14 | 8.1 to 8.4 | 30.0, 31.0 |
| 32.0.15 | 8.1 to 8.4 | 31.0, 32.0 |
| 33.0.11 | 8.2 to 8.5 | 32.0, 33.0 |
| 34.0.6 | 8.2 to 8.5 | 33.0, 34.0 |
| 35.0.2 | 8.3 to 8.5 | 34.0, 35.0 |

Thus Nextcloud 35 cannot run on TurnKey 18 (PHP 8.2), and Nextcloud 29 and
30 cannot run on Keel (PHP 8.4). The path: the source goes up on its own PHP
to 34, and the code of the Keel image upgrades the database from 34 to 35.

## Method

Two unprivileged containers on the test bridge of the BR1 test VM, 2
cores, 3 GiB, 16 GiB disk:

- CT 9420, from the TurnKey template. First boot with a preseed
  (`/etc/inithooks.conf`): root, database and administrator passwords,
  `APP_DOMAIN=cloud.example.org`. The hook `85secalerts` asked for an
  address at the console with the preseed variables; the test stopped
  that prompt and the run ended. `fail2ban.service` and
  `networking.service` are failed on this template; that is TurnKey's
  and not part of the move.
- CT 9421, from the Keel template. The instance description:
  `installation.mode: simple`, `app.domain: cloud.example.org`,
  `instance.fqdn: keel-nextcloud.example.org`, `tls.acme.enabled: false`
  (no certificate authority; the self-signed certificate of the first
  boot). Baseline before the move: first apply 6 changes (firewall
  enforce), second apply 0 changes, `keel diff` exit 0.

Test data on the source at 29.0.4: the apps calendar, contacts, deck and
notes from the app store; users alice and bob in group staff; files of 1
MiB, 20 MiB, a text file with non-ASCII characters and a PNG image;
a share of a folder from alice to bob (bob writes into it) and a public
link; a calendar event; a contact; a custom avatar; a theming logo and
name; a preview; a Deck board; a note; an app password of alice. The
manifest is the SHA-256 of each file under `<user>/files` of the data
directory (139 files with the skeleton files).

The source configuration: `instanceid` of 13 characters with no `oc`,
Redis for the local cache and the locks, the log in the data directory,
background jobs in AJAX mode, and `/etc/cron.d/nextcloud`.

Steps:

1. Hops on the source, from the signed tarballs: 29.0.4 to 29.0.16,
   30.0.17, 31.0.14, 32.0.15, 33.0.11, 34.0.6. Each hop: maintenance mode
   on, Apache stopped, new tree, `config/*.php` and the store apps copied
   from `apps/`, `occ upgrade`, `occ app:update --all`, the store apps
   enabled again, the `db:add-missing-*` commands,
   `maintenance:repair --include-expensive`. The 17 checks after each
   hop: PASS. The `Disabled:` list of `occ app:list --shipped=false` was empty at the end of each hop.
2. Export at 34.0.6: maintenance mode on, Apache stopped, the cron file
   moved away. `mysqldump --single-transaction` (513 KB, 155 tables), the
   data directory (154 MB) without the log, the store apps (calendar,
   contacts, deck, notes), and `instanceid`, `secret`, `passwordsalt`,
   `version`, `datadirectory` in a file of mode 0600.
3. Import on the Keel node, as part 4 of the guide: gate, gate watcher and
   cron timer stopped, the open mark removed, maintenance mode on; the
   database replaced and `www-data` granted; the 2 rows of `keel_settings`
   with the secret and the salt of the source; the root storage id moved
   to `/var/lib/nextcloud/data/`; the data directory replaced;
   `appdata_<source id>` renamed to `appdata_oc8123254a40` (the id that
   Keel makes from the secret); the store apps into `custom_apps`;
   `version` set to 34.0.6.2; `keel-pair.config.php` written with the
   secret and the salt of the source; `occ upgrade` 34.0.6 to 35.0.2; the
   apps updated and enabled; the repairs; `files:scan-app-data`;
   `background:cron`; `maintenance:data-fingerprint`; the timers started.
   The gate opened.

## Findings

- keel-nextcloud issue 12: Keel makes the `instanceid` from the secret,
  and `keel-pair.config.php` wins over `config.php`, so a moved site
  cannot keep its `instanceid`. The rename of `appdata_<id>` and
  `files:scan-app-data` are enough: the avatar, the logo and the preview
  work, and no old row stays. The guide has the step. Not a blocker.
- keel issue 362: Proxmox writes `/etc/hosts` at each start of a
  container. With no DNS domain on the container, `keel diff` says
  `instance.fqdn: unknown` and exits 13 after a reboot. With
  `pct set --searchdomain`, exit 0. The guide has the workaround. The
  0090 test of keel 0.23.98 saw the same drift.
- `occ upgrade` to 35 and `occ db:schema:check -v` after the repairs say:
  `oc_text_documents: unexpected column 'last_attachment_cleanup'` (a
  column of an older release of the shipped Text app), and the tables
  `oc_ex_*` of an old AppAPI with no app. Upstream leftovers of the hops;
  no effect on the checks. Not removed in this test.
- The administrator password of the site is now the one of the source.
  The file of `secrets.app_password` is not used after the first boot. The
  guide says to change the file or remove the reference.

## Not tested

- Server-side encryption. The guide says that the secret must move, and
  that the move must be tested on a copy first.
- A cloud pair as the target. The first target is one standalone node
  (maintainer, 2026-11-25). A pair needs a second test.
- Real certificates. The test used the self-signed certificate; `tls.acme`
  stays false until the name points to the node.
- The real source server. This test used the public TurnKey 18.1
  template with test data. The facts of the real source (Nextcloud
  version, apps, data size) are not known yet.
- BR2. The path has one node, so one site is enough.
- TurnKey Nextcloud 19.1.1 (Debian 13) as the source. Its template has
  Nextcloud 34.0.5 and PHP 8.4, so parts 2 to 5 of the guide apply with no
  hop (or one hop to the newest 34.0). Not run.

## Clean-up

CT 9420 and CT 9421 were destroyed at the end of the test, with the test
files and test passwords on the VM and the 2 TurnKey templates. The 3
other containers on the VM are not of this test.
