# Evidence: keel-wordpress revisions 31 and 32, the BR1 real check and the operator journey

Date: 2026-12-17, 04:00 to 04:57. Sites: the BR1 test VM and the BR2
test VM, nested Proxmox VE. The time zone is UTC.

No secret is in this file. The passwords of the test are not shown. The
addresses of the test VMs are not shown.

## Verdict

**PASS** for keel-wordpress revision 31 (keel-wordpress PR 66, merge
`8e7c0dc`) and revision 32 (PR 67). The core update from wp-admin (minor
and major), the plugin install, update and auto-update, the restore path,
the held path (with a real signal) and the operator journey pass on BR1
with the packages of trixie.

**Regression of revision 31, fixed in revision 32:** revision 31 opened
a copy of the standard output of root (fd 7) in every mode, and wp-cli
as the web user got it. Over SSH, plugin code could write to the
terminal of root. A unit test found it after the merge (red on
`8e7c0dc`). Revision 32 opens fd 7 only in `--held-restore` and
`--held-keep`, and the real leg below shows that the web user's wp-cli
has only fds 0, 1 and 2.

**Not tested on real nodes:** a signal during `--follow` of a replica,
and its failure path, which now uses `put_back_files`. The bats tests
cover them; no pair was built for this check.

**New defect, keel#463 (HIGH):** with a mail relay and `send_as`,
Postfix loops when the relay refuses a recipient. Found in this check.

**keel-wordpress#63 closed:** a defect of the 0090 harness, not of the
application.

## Method

- Image: the published stable image `keel-wordpress` 19.0-26 (template
  SHA-256 `5213b211...`), WordPress 7.1.4.
- Packages: keel 0.23.177, confconsole 2.2.3+keel33, inithooks
  2.3.6+keel44 and anubis 1.27.0-0+keel5, from the trixie suite of the
  Keel archive. The SHA-256 of each `.deb` matched its `Packages` entry,
  and the `Packages` file matched `Release`.
- Application files: the overlay of keel-wordpress `e35880b` (the head
  of PR 66; the last commit `d203a1d` changes only `COVERAGE.md`). The
  files went onto the node as on an existing node, then
  `keel-wordpress-update --setup` ran. Bundle SHA-256 `bbc6bc92...`.
- Operator journey: `keel-commission --pass lxc-preseed --journey
  --upgrade --relay` of Keel-Linux/.github (`5662a76`, decision 0109),
  CT 9703 on BR1. The journey is `tests/journey.yaml` of
  keel-wordpress with one more check first (the files and `--setup`).
  The core check ran by hand after the journey (the limit of one panel
  request in 10 minutes).
- Test relay: CT 9701 on BR1, made by `keel-commission-relay`. Postfix
  with Dovecot SASL accepts only the login `sender`, the sender
  `sender@relay.test` and recipients of `journey.test`. Self test 14 of
  14 pass on port 587 and on port 465. No mail left the test network.
- Web path: the panel steps log in over HTTPS with a real nonce and
  cookie. They connect to the global IPv6 address of the node on port
  443. The nginx configuration sends port 443 to Anubis (`proxy_pass
  http://[::1]:8923`), and Coraza is on. Thus the panel steps go through
  Anubis. The client is not a browser, so this check shows no challenge
  page of Anubis.

## Operator journey (CT 9703)

Record: 83 pass, 1 fail.

| Check | Result |
| --- | --- |
| `upgrade.install` | pass: the four packages above |
| `diff.firstboot` | pass: no drift |
| `spec.complete` | **fail, expected**: the installer of 19.0-26 wrote no `appliance` and no `overlays` (decision 0106 came after this image) |
| `spec.completed` | pass: `keel spec complete` wrote the missing sections |
| coraza, crowdsec, anubis off and on | pass: each `keel spec apply --system` exit 0, `keel diff` no drift, probe as expected (WAF 204 then 403, units inactive then active) |
| `mail.587.*`, `mail.465.*` | pass: the WordPress password reset was delivered, the `To:` header is the address WordPress used, the envelope sender is `sender@relay.test` |
| files and `--setup` | pass |
| `editor.*` | pass: WAF probe 403, create, save, delete behind Coraza |
| `plugins.*` | pass: install (201), update 1.6.3 to 1.7.0, auto-update switch saved and on |
| `cli.no-arguments` | pass: `keel-wp` with no arguments exits 0 |
| `diff.final` | pass: no drift |
| `system.running` | pass: no failed unit |

## Manual legs on CT 9703

| Leg | Result |
| --- | --- |
| M1 minor update from wp-admin | PASS: request 7.1.5 (302 `keel-update=queued`), status `done 7.1.4 -> 7.1.5`, unit `Result=success`, checksums verify, core files `root:root`, `wp-content/upgrade` and `plugins` `www-data` |
| M2 plugins | PASS: update of duplicate-post 4.4 to 4.7 from wp-admin. Then 4.4 again, and auto-update switched on in wp-admin. The cron event `wp_version_check` of WordPress, started by hand as the web user (`wp cron event run`), updated it to 4.7 |
| M3 restore path | PASS: a checksum failure was injected after the upgrade of the database, with no other write. Status `restored`, WordPress 7.1.5 again, no maintenance file, no cron hold, front 200, checksums verify |
| M4 held path | PASS: a write and a checksum failure after the upgrade of the database. Status `held`, front 503, cron job held, the minor timer does nothing |
| M4 signal | PASS: TERM to the process group during `--held-restore` (a slow load of the saved database). Status `held` again with "run --held-restore again", the marker is there, the log has its line once, and the operator sees the hold. `--held-keep` is then refused. A second `--held-restore`: status `restored`, WordPress 7.1.5, `db_version` 61833, front 200 |
| M5 major update from wp-admin | PASS: the button form of wp-admin, status `done 7.1.5 -> 7.2`, `db_version` 64486, checksums verify, no maintenance file, front 200 |
| M6 mail relay by confconsole | PASS: the Mail Relay screen (the real code of confconsole keel33, with scripted answers), first "Direct" (no relay, password file removed), then "Relay": port 465, login `sender`, Send as `sender@relay.test`. The screen found that the relay refuses `wordpress@wp-journey.example.org` and wrote `send_as`. Test message delivered. A WordPress password reset to `w2-reset-1797483076@journey.test`: `Return-Path: <sender@relay.test>`, `From: "WordPress (wordpress@wp-journey.example.org)" <sender@relay.test>`, `To:` and `X-Original-To:` the address WordPress used (not rewritten). `smtp_generic_maps` is empty |
| Final | PASS: `keel-wp` exit 0, the spec has `appliance`, `overlays` and `mail`, `keel spec apply --system` 0 changes, `keel diff` no drift, anubis, crowdsec, nginx, PHP-FPM, MariaDB and Postfix active, no failed unit, queue empty |

## keel#463: mail loop

Before M6, root mail (the notice of the core update) went to
`security.alerts`, then `admin@example.org`. The relay refused that
recipient (`554 5.7.1 Relay access denied`). The postmaster notice of
the bounce left with the sender `sender@relay.test`, not
`double-bounce@`: the catch-all sender rewrite of keel took it. Thus
Postfix did not stop the loop, and `notify_classes = bounce` doubled it.
The queue grew to 34217 messages in about 8 minutes, and the load of the
BR1 test VM went to 27.9 (about 04:42 to 04:51). The loop needs a relay
that refuses at RCPT time both the alerts address and the `send_as`
address as a recipient. The test relay does this. A real relay that does
the same was not tested. Postfix was stopped and the queue was
deleted. The M6 leg ran after this, with `security.alerts` set to an
address that the relay accepts. Details and a fix proposal are in
keel#463.

## keel-wordpress#63: proof2.db.mysql of the 0090 harness

BR2, image 19.0-26:

- CT 9710, the 0090 preseed (`app.options.db_user: wordpress`): a TCP
  login with the db secret as `admin` on 127.0.0.1 and ::1 is refused.
  As `wordpress`, it works. The `admin` rows keep the hash of the build
  of keel-lnmp, which no password matches.
- CT 9711, the same preseed with `db_user: admin`, as in the contract:
  the stage A checks of the harness give 16 pass, `proof2.db.mysql`
  included.

The proof logs in as `admin`, and the hand-kept preseed named another
account. The next copy of the harness must use `db_user: admin`.

## Unit tests of revision 31

- `tests/core-update.bats`: 116 tests, all pass. The new tests were red
  on master (or on the first commit of the PR) before the change.
- kcov: `keel-wordpress-update` 98.10 percent (362 of 369 lines), each
  measured shell file of the repository at or above 97 percent, 484 bats
  tests.
- An independent review of the first commit found one HIGH (in the held
  modes, the trap printed the log into the log) and MEDIUM items. The
  second commit fixes all of them.

## Machines

CTs 9701, 9702, 9703 (BR1) and 9710, 9711 (BR2) are destroyed. CT 9702
held a first journey run that stopped because the test copy of the
journey lacked `tests/upgrade-checks.d`. That was a defect of the test
copy, not of the node.

## Revision 32 (CT 9704, BR1)

- Image 19.0-26, then `apt-get update` and `apt-get full-upgrade` from
  the node's own sources at 05:08. The Keel packages that came: keel
  0.23.177, confconsole 2.2.3+keel33, inithooks 2.3.6+keel44 and anubis
  1.29.0-0+keel1 (promoted to trixie after the download of 03:58 for
  CT 9703). The other upgrades were Debian security updates. No other
  Keel package was newer than in the image.
- Files: keel-wordpress `8b442a3` (PR 67), bundle SHA-256 `356da1a1...`,
  then `--setup`.
- An update over SSH with a recorder in place of wp-cli: each wp-cli of
  the web user had the descriptors 0, 1 and 2 only (and the one that
  `ls` opens). No fd 7, 8 or 9.
- Held path: a write and a checksum failure after the upgrade of the
  database: status `held`, front 503. TERM to the process group during
  `--held-restore`: held again, the marker is there, and the operator
  sees the hold. `--held-keep` is refused. `--held-restore` again:
  WordPress 7.1.4, front 200.
- A normal update over SSH, 7.1.4 to 7.2: status `done`, checksums
  verify, front 200, `systemctl is-system-running` says running.
- CT 9704 is destroyed.

## Revision 32, second state (CT 9705, BR1)

An independent review of revisions 31 and 32 found one HIGH item: a
signal while a failed update put its saved copy back gave a hold that
accepted `--held-keep` on a partly restored site. Commit `6b30717` of PR
67 writes the marker before each put back, makes the hold ignore
signals, and starts the wp-cli of the web user in a new session made as
root. The bats tests now send the signal to the process group, as
systemd does. A medium item that is older (a process of the web user can
keep the descriptor of the log) is keel-wordpress#68.

- Image 19.0-26, `apt-get full-upgrade` from trixie, files of `6b30717`
  (bundle SHA-256 `03156f8e...`), `--setup`.
- An update over SSH with a checksum failure and no other write, so the
  saved copy goes back. TERM to the process group while mysql loads the
  saved database: status `held`, the marker is there, front 503.
  `--held-keep` is refused. `--held-restore`: WordPress 7.1.4, marker
  removed, front 200.
- Each wp-cli of the web user: no terminal (`tty` is `?`) and the
  descriptors 0 to 3 only.
- A normal update over SSH, 7.1.4 to 7.2: status `done`, checksums
  verify, `systemctl is-system-running` says running.
- CT 9705 is destroyed.

