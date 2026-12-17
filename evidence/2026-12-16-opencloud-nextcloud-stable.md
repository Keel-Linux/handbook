# Evidence: Keel OpenCloud and Keel Nextcloud for the stable channel (2026-12-16)

Date: 2026-12-16, 12:52 to 19:30. Sites: the BR1 test VM and the BR2
test VM, nested Proxmox VE, and the build host. The time zone is UTC.

No secret is in this file. The passwords and the keys of the tests are
not shown. The addresses of the test VMs and of the test containers are
not shown.

The task: make Keel OpenCloud and Keel Nextcloud ready for the stable
channel, and stop before the signature and the publication of the images.
The images in this file are not signed and are not published.

## Verdict

**Update of 2026-12-17:** OpenCloud 19.0-8 is superseded. The release round
builds all the images again (see "Addendum of 2026-12-17").

**OpenCloud 19.0-8 is ready for the signature.** **Nextcloud is not
ready: it has no image yet.** The image build accepts only a keel from the
Keel archive (`trixie`), and the keel with the fix of keel issue 452 is
not in an APT suite yet. It goes there after the integrated gate of keel
main (see "What Nextcloud waits for").

| Part | Result |
| --- | --- |
| keel main CI | **Green**: the push runs of main `71be06d` (tests 1556, security 1555), 16 of 16 checks |
| OpenCloud, decision 0090 (published testing 19.0-7 to keel 0.23.173) | **PASS** |
| OpenCloud packages `opencloud` and `opencloud-web` | **Promoted** from `trixie-testing` to `trixie` (apt pull request 160). The signatures are good |
| OpenCloud 19.0-8, commissioning (decision 0075) | **PASS**, 6 of 6 passes: LXC interactive, LXC preseed and VM from the ISO, on BR1 and on BR2 |
| Nextcloud, decision 0090 (published testing 19.0-6 to keel 0.23.173, and to keel 0.23.174) | **PASS** |
| Nextcloud, keel-nextcloud issue 7 (the cron when the database stops) | **PASS** |
| Nextcloud, the seed of `cloud_simple` | keel 0.23.173: about 935 s (the dump), the pass failed. keel 0.23.174 (keel issue 452): about 61 s (the physical copy), the pass passed on a laboratory image |
| Nextcloud, image, commissioning and failure campaign | **Not done**: no image (above) |
| Coverage (the 90 % rule) | keel-nextcloud 99.4 % of the lines, keel-opencloud 99.0 % |

## The bytes

The images are on the build host. They are not signed.

| Image | SHA-256 |
| --- | --- |
| `debian-13-keel-opencloud_19.0-8_amd64.tar.zst` (`/srv/keel-release/2026-12-16/images/`) | `1f03c0c027308a8188a48f34913fca5ceef3ede5e392674244656cbcdeda43ea` |
| `debian-13-keel-opencloud_19.0-8_amd64.iso` (same directory) | `6fbd76c685ebc5dbaafcb151cfed4f0f2dba82b3d226ff9da16d2f9b868b7dfb` |
| `debian-13-keel-core_19.0-18_amd64.tar.zst` (same directory, the core layer of OpenCloud 19.0-8) | `d50b539c20bb455abac07a9da4568be377a38091385afe237485cefffc6272cb` |

OpenCloud 19.0-8 and core 19.0-18 hold keel 0.23.173 (in `trixie` since
2026-12-16, apt pull request 159), keel-web 0.4.5 and inithooks
2.3.6+keel43. Their pool is `stable-11`: the pool of the image round of
2026-12-08 (`stable-10`) with keel 0.23.173 and `mariadb-backup` 11.8.9.
The layers of the round of 2026-12-08, the pool `stable-10` and all the
published image directories did not change (the build compared them
before and after).

## keel main CI

Forgejo 14 has no API to run a workflow again, and `tests.yml` of keel had
no `workflow_dispatch`. keel pull request 449 (keel issue 352) adds
`workflow_dispatch` to `tests.yml`. Its merge `71be06d` started the push
runs of main: tests run 1556 and security run 1555, 16 of 16 checks
green. The pull request itself had one red run (1552): the job `mariadb`
failed in the alert test of keel issue 271, the flake that keel issue 352
records (3 times now). The same tree was green in run 1548 and in the
next run of the pull request. No check was skipped and no failure was
masked.

## OpenCloud

### Decision 0090: the published image to keel 0.23.173

CT 9620 on BR1, from the published testing image
`debian-13-keel-opencloud_19.0-7_amd64.tar.zst` (the SHA-256 matched the
mirror), 13:01 to 13:10. The harness is the 0090 harness of the gate of
keel 0.23.173. Stage T is `apt-get upgrade` with the sources as the image
ships them (`trixie` and `trixie-testing` on).

| Stage | Contract checks | Upgrade checks | Failed units | `keel diff` |
| --- | --- | --- | --- | --- |
| A (as made) | 24 of 24 | 2 of 2 | 0 | 0 |
| T (`apt-get upgrade`) | 24 of 24 | 2 of 2 | 0 | 0 |
| E (an attended `keel spec apply`) | 24 of 24 | 2 of 2 | 0 | 0 |
| F (after a reboot) | 24 of 24 | 2 of 2 | 0 | 0 |

Stage T changed keel 0.23.165 to 0.23.173 and `login.defs` and `passwd`
to 1:4.17.5 (a Debian security update), in 20 s. `dpkg --audit` was
empty.

### The packages to `trixie`

`opencloud` 9.1.2+ds-0+keel1 and `opencloud-web` 8.2.4-0+keel1 were in
`trixie-testing` since 2026-12-10, 03:42 (6 days). No issue was open on
the two packages, and upstream had no release after 9.1.2. The security
advisories of 2026-12-08 are fixed in 9.1.2.

- `bin/promote --yes` changed 2 stanzas only (`trixie`: 55 to 57
  packages). apt pull request 160, CI green, merge `a389c48`.
- `keel-publish-mirror --archive-only`: exit 0.
- `verify-repo` from outside, on the mirror: good signatures on `trixie`
  and `trixie-testing`; `trixie` holds `opencloud` (SHA-256 `b40bfebf...`)
  and `opencloud-web` (`7630dfb3...`).

### Image 19.0-8 for the stable channel

The layer of OpenCloud 19.0-7 wrote a `keel.sources` with
`trixie-testing` on. A stable image must follow the track of its core.
keel-opencloud pull request 10 (merge `276d4d8`, image 19.0-8) removes
the file from the layer, so the image takes the `keel.sources` of the
core: `trixie` on, `trixie-testing` off. The build confirmed this for the
template and for the ISO. keel-common issue 91 (the general rule) stays
open; it does not block this image. apt issue 157 does not block.

### Decision 0075: commissioning of 19.0-8

The runner is `keel-commission` of `.github` (`765526f` for the LXC
passes, `b46de76` for the VM passes that passed). The contract is
`tests/commission.yaml` of keel-opencloud `276d4d8`. The manifest
declares the simple mode only, so the contract has no cloud section.

| Pass | BR1 | BR2 |
| --- | --- | --- |
| LXC interactive | **PASS**, 37 checks, 15:43 | **PASS**, 37 checks, 16:57 |
| LXC preseed | **PASS**, 33 checks, 15:14 | **PASS**, 33 checks, 16:40 |
| VM from the ISO | **PASS**, 41 checks, 17:58 (second run) | **PASS**, 41 checks, 18:04 |

The first VM pass on BR1 failed (16:57, `KC_STUCK firstboot`). The
security updates of the first boot installed a new Debian kernel, and
inithooks `99reboot` asked "Reboot now?" in a dialog with the title
"Reboot after kernel update". `keel-commission` gave Enter only to a
screen with the title "First boot configuration", so it waited until the
phase timeout. This is a defect of the runner, not of the image: the
dialog is correct, and an operator answers it. `.github` pull request 85
(merge `b46de76`) gives Enter (the default, Reboot) to that dialog too;
its bats test shows the dialog and does not end without the fix. The
second passes ran on `b46de76`: the dialog came (BR1 screen 26, BR2
screen 31), got Enter, the VM rebooted, and the first boot ended. The
first BR2 VM pass was stopped at its start (the old runner) and its VM
was destroyed. The records of the failed run and of the stopped run are
kept beside the passes.

Load: the BR1 test VM (8 CPUs) had a load average of 0.7 to 76 in this
time, from the CTs and VMs of other sessions; BR2 (4 CPUs) 0.6 to 27.

## Nextcloud

### Why Nextcloud was out of the round of 2026-12-08

The `cloud_simple` pass of the round of 2026-12-08 seeded the replica by
the client dump, and the seed took more than 1000 s over 250 ms.
Decision 0104 (keel 0.23.171 and later) seeds a replica of a MariaDB pair
by a physical copy that the holder makes with `mariadb-backup`. Two
changes were necessary before an image could use it:

- No image had `mariadb-backup`. Without it keel takes the dump again.
  keel-common pull request 92 (merge `47fceb1`) adds `mariadb-backup` to
  `plans/turnkey/mysql`. keel-nextcloud pull request 30 (merge
  `495b174`, image 19.0-14) makes the image check fail when
  `mariadb-backup` is not installed, or is not of the version of
  `mariadb-server`. keel issue 450 (keel recommends `mariadb-backup`, as
  0104 says) is open.
- keel lives in the core layer, and a layer keeps the versions of its
  parent. So the chain core, web, lnmp and nextcloud was built again on
  its own pool, as for Nextcloud 19.0-4.

### Decision 0090: the published image to keel 0.23.173 and 0.23.174

The published testing image `debian-13-keel-nextcloud_19.0-6_amd64.tar.zst`
(SHA-512 `60d94338...`, the same as the mirror; keel 0.23.118, MariaDB
11.8.6), the contract of tag 19.0-6, and the upgrade checks of
keel-nextcloud `495b174`.

| Run | CT | Stages | Contract checks | Upgrade checks | Failed units | `keel diff` |
| --- | --- | --- | --- | --- | --- | --- |
| 1, to 0.23.173 (preseed as the image ships it) | 9650 | A, T, E, F | 21 of 21 | 0 of 1 (see below) | 0 | 14 |
| 2, to 0.23.173 | 9651 | A, T, E, F | 21 of 21 | 1 of 1 (9 parts) | 0 | 0 |
| 3, to 0.23.174 | 9654 | A, B, C, E, F | 21 of 21 (A: 20, see below) | 1 of 1 | 0 | 0 (F: see below) |

- Run 1 used the example preseed of 19.0-6: Coraza off and the IPv6
  method `auto`. The upgrade check `coraza-probe` got 200 (it wants 403)
  and `keel diff` found the IPv6 method (declared `auto`, observed
  `dhcp`). Both come from the preseed, not from the upgrade. Run 2 has
  Coraza on and IPv6 `dhcp`.
- Run 2, stage T (`apt-get upgrade` as shipped, 97 s): keel 0.23.118 to
  0.23.173, keel-web 0.4.4 to 0.4.5, inithooks keel42 to keel43, MariaDB
  11.8.6 to 11.8.9. `dpkg --audit` was empty.
- Run 3, stage B: `apt-get upgrade` from `trixie` with `trixie-testing`
  off (keel 0.23.173). Stage C installs the build of keel main `42f6ae9`
  (0.23.174, below): keel only, 115 s.
- Run 3, stage A: `https://127.0.0.1/login` answered 000 (the client
  timeout of the check) while the BR1 test VM had a load average of
  about 35. `http://127.0.0.1/login` answered 200 at the same time, and
  the check passed at all later stages.
- Run 3, stage F: `keel diff` exit 14, the host name. The CT was made with
  the host name `ut-nextcloud`, and the preseed declares `ut-nextcloud2`;
  Proxmox VE writes its own name at each start. This was an error of the
  test. After `pct set --hostname ut-nextcloud2` and a reboot: 21 of 21,
  `keel diff` 0, 0 failed units.

### keel-nextcloud issue 7: the cron when the database stops

On CT 9651 after run 2: MariaDB reinstalled, then stopped for 20 s, while
the cron service started each 1 s (90 starts). The cron logged
"cron.php does not start: the database does not answer" and ended with
exit 0. Then `ConditionPathExists=/run/keel-nextcloud/open` skipped the
unit. The unit ended inactive, and no unit failed. The 16 samples of
`start-limit-hit` came from the test loop (more than 5 starts in 10 s,
the default of systemd), not from the timer.

The test again with the stop of the database during a run, on CT 9655
(BR1, from image 19.0-14, the image of this work with keel 0.23.173; the
files of the cron are the same in 19.0-15), 18:53 to 18:56. 12 rounds:
start the cron service, stop MariaDB while `cron.php` runs, wait for the
unit to end, start MariaDB, wait 5 s.

- In 10 of 12 rounds `cron.php` ran when MariaDB stopped.
- In all 12 rounds the unit ended `inactive` with the result `success`.
  No unit failed, and the system stayed `running`.
- The journal: 7 times "cron.php exited 1: an outage cut the run (the
  database does not answer)", 3 times "cron.php exited 1: the loss of
  the write role cut the run (the site is closed)".

### keel issue 452: the first seed of a new pair took the dump

The first `cloud_simple` pass on image 19.0-14 (keel 0.23.173) failed:
93 checks passed, 2 failed (`keel-init.asked.alert_email` and
`keel-init.finished` on the replica: `KC_STUCK`, keel-init waited for the
seed).

- The holder of a new pair starts a new binary log (15:02:25) whose GTID
  list is empty. The holder made the physical copy at 15:03:04, before
  its first GTID (15:03:25). So `mariadb_backup_binlog_info` of the copy
  had 2 fields (file and offset) and no GTID position.
- keel 0.23.173 read this as "the copy names no GTID position" and took
  the client dump (15:03:21). The dump took 496 s and the load 346 s.
  The seed ended at about 15:18:40: **about 935 s**. The physical part
  had taken 17 s.
- So the physical seed of decision 0104 never applied to the first seed
  of a new pair.

The fix is keel pull request 453 (merge `42f6ae9`, keel 0.23.174):

- `dbcopyseed.position_of` takes an empty GTID position when the copy
  names a file and an offset. A copy with fewer fields still falls back.
- `dbgtid.carried` keeps only the domains that the position names. With
  an empty position it carried the GTIDs that the holder logged after
  the copy (a latent defect of the dump path).
- New tests (the empty position, a copy with no position, a domain that
  the position does not name, and a flow test of a holder that logged
  nothing) failed on the old code and pass on the new code. CI 16 of 16.

Real test on a new pair (the image 19.0-14 with the build of the pull
request), CT 9623 on BR1 and CT 9624 on BR2, netem verified:

| Step | Time |
| --- | --- |
| New binary log of the holder (GTID list empty) | 16:08:06 |
| First pairing | 16:08:30 |
| Physical copy made, before the first GTID (16:09:07) | 16:08:38 (1044146 bytes) |
| Copy 8 s, pull 7 s, prepare 5 s, swap 4 s | |
| Replication free | 16:09:31 |

**About 61 s from the first pairing**, against about 935 s with keel
0.23.173. The replica replicates (SQL thread Yes, `read_only` 1). The
`cloud_simple` pass on that pair passed: 95 checks, 0 failed.

keel issue 458 (low): the holder gives a ready copy again for up to 1 h
(seen at 15:38: the copy of 15:03 was used again).

### Coverage

`tests/coverage.sh` of each repository (bats under kcov, the script that
CI runs), on the workstation:

| Repository | Lines | Lowest file |
| --- | --- | --- |
| keel-nextcloud `495b174` | 720 of 724, 99.4 % | `keel-nextcloud-gate` 97.9 % |
| keel-opencloud `276d4d8` | 311 of 314, 99.0 % | `opencloud.sh` 94.8 % (the CI threshold is 94) |

### What Nextcloud waits for

The build of Nextcloud 19.0-15 and core 19.0-19 on keel 0.23.174 started
at 18:20 on its own pool (`stable-11` with the build of keel `42f6ae9`).
It stopped at the lnmp layer: `keel-project-packages` found "keel
0.23.174 is not from https://archive.keellinux.org trixie". This check is
correct: an image holds only bytes that the Keel archive publishes. The
partial output (`/srv/keel-release/2026-12-17`), the pool and the copy of
the package were removed. After the stop, the layers of the round of
2026-12-08, the pools `stable-10` and `stable-11` and the published image
directories were the same as before. The OpenCloud images and their own
copies of the layers in `/srv/keel-release/2026-12-16/` did not change.

The rule of 2026-12-09 says that keel 0.23.166 and later goes to an APT
suite only after the integrated gate and the 0090 test on that build. One
gate runs for all the keel changes of main (agent U, 2026-12-16), and
`42f6ae9` is in it. The 0090 test of the 12 stable images on
0.23.174 alone was stopped after 9 images (all PASS: core, web, lnmp,
lnpp, laravel, ntfy, mariadb, postgresql, redis), because the gate repeats
it on its own build.

The coordinator then stopped real tests on the BR1 test VM for the
window of the gate. All the CTs and VMs of this work were already
destroyed or were destroyed then.

The steps after the gated keel is in `trixie`:

1. A pool from the archive (`pool_capture`), with that keel.
2. keel-core pull request 56 and keel-nextcloud pull request 32 (the
   changelogs of core 19.0-19 and Nextcloud 19.0-15) name that keel and
   that pool, and merge on green CI.
3. The build, then `cloud_simple` (the seed time), `cloud_advanced`, the
   failure campaign of 2026-12-07 again, the LXC and VM passes on BR1
   and BR2, 0090 and the cron of issue 7 on that image.

## Pull requests and issues

| Item | State |
| --- | --- |
| keel 449 (`workflow_dispatch` for the tests) | merged `71be06d` |
| keel 453 (keel issue 452, 0.23.174) | merged `42f6ae9`; in the integrated gate |
| keel-common 92 (`mariadb-backup` in the MySQL plan) | merged `47fceb1` |
| keel-nextcloud 30 (image check for `mariadb-backup`, 19.0-14) | merged `495b174` |
| keel-opencloud 10 (the image follows the track of its core, 19.0-8) | merged `276d4d8` |
| keel-core 54 (core 19.0-18) | merged `da02f7b` |
| apt 160 (`opencloud`, `opencloud-web` to `trixie`) | merged `a389c48` |
| `.github` 85 (the runner answers the kernel reboot dialog) | merged `b46de76` |
| keel-core 56, keel-nextcloud 32 | merged 2026-12-17 (addendum) |
| keel issue 450 (keel recommends `mariadb-backup`) | open |
| keel issue 458 (a ready copy is given again for up to 1 h) | open, low |
| keel issue 352 (the flake of the alert test) | open |
| keel-common issue 91, apt issue 157 | open, do not block OpenCloud |

keel pull request 451 (another session) also names the version 0.23.174.
A comment on it asks for the next free number.

## Clean-up

All the CTs and VMs of this work (9620 to 9659) on both test VMs were
destroyed. The laboratory template is removed from both test VMs.

## Logs

On the workstation, under `repos/agentN/`: `oc0090/` (0090 of OpenCloud
and of Nextcloud to 0.23.173), `k0090/` (0090 to 0.23.174), `nc-round/`
(the commissioning harness, `load.log`, `netem-watch.log`), `build/` (the
build and pool scripts), and `repos/program-stable-all/state-N.md`. The
records of the passes are under `evidence/commission-opencloud-2026-12-16/`
and `evidence/commission-nextcloud-2026-12-16/` of the workstation.

## Addendum of 2026-12-17 (agent N2)

Date: 2026-12-17, 03:45 to 05:00. keel 0.23.177, confconsole
2.2.3+keel33, inithooks 2.3.6+keel44 and anubis 1.27.0-0+keel5 are in
`trixie` (apt pull request 167). The release round builds all the images
again, so this work makes no image.

### Results

| Part | Result |
| --- | --- |
| keel-core 56 (core 19.0-19) and keel-nextcloud 32 (Nextcloud 19.0-15) | Changelogs changed to keel 0.23.177 of `trixie` and the pool of the round (the pool stable-12 was never in an archive). CI green. **Merged**: keel-core `9592c3e`, keel-nextcloud `d24a740`. The tree of each merge is the tree of the pull request head. The heads that the 2026-12-16 builds used differ only in the changelog text |
| Nextcloud `cloud_simple` on keel 0.23.177 | **PASS**, 95 checks, 0 failed (laboratory template, below). The replica took the physical copy: copy 7 s, pull of 1040748 bytes 7 s, prepare 22 s, swap 9 s, about 48 s in all (0.23.173: about 935 s) |
| keel-nextcloud issue 7 on keel 0.23.177 | **PASS**: 12 rounds on the primary of that pair, MariaDB stopped 15 s each time, `cron.php` ran at the stop in 3 rounds; the unit ended inactive and successful 12 of 12 times, 0 failed units on the two nodes, the replica replicates after the rounds |
| keel-ntfy issue 17 | **Fixed**, keel-ntfy 18 merged `39635b7` (image 19.0-11). Real test below |
| keel-opencloud issue 12 | Fix written and tested, **not merged**: it needs a keel change (keel 462, confconsole 54, keel-opencloud 13, all on hold for the integrated gate). Real test below |
| Incus check of OpenCloud | **Not done**: the Incus VM 9681 was destroyed at 03:44 (agent U clean-up) |

The laboratory template: `debian-13-keel-nextcloud_19.0-14_amd64.tar.zst`
(SHA-256 `2445fd7d...`) with `apt-get upgrade` from `trixie` in a
chroot: keel 0.23.173 to 0.23.177, confconsole keel29 to keel33,
inithooks keel43 to keel44, anubis to keel5 (12 packages, `dpkg --audit`
clean). SHA-256 `757791ab39d85fd65a2e63588d18e39a90e25836fbe78aa93b2f0ed014a9dd14`.
It is not a release image. The pair was CT 9623 (BR1) and CT 9624 (BR2),
with netem 250 ms between the sites. The record is
`evidence/commission-nextcloud-2026-12-16/lab-177-cs/` of the workstation.

### keel-ntfy issue 17 (Anubis on, port 80)

CT 9625 (BR1), ntfy 19.0-10 of stable 2026-12-08, preseed with
`anubis: enabled`, then `apt-get upgrade` from `trixie`.

| Request | 19.0-10 file | File of pull request 18 |
| --- | --- | --- |
| `http://127.0.0.1/v1/health`, the IPv4 address, the IPv6 address | 200 (ntfy in plain HTTP) | 301 to the same URL on HTTPS |
| A publish with the token on port 80 | 200 (published in plain HTTP) | 301, not published |
| Health and publish on 443 | 200 | 200 |
| `/keel-health` on 443 and on the loopback port 80 | 204 | 204 |
| A Firefox user agent on 443 (ntfy passes Anubis, decision 0063) | 200, no challenge | 200, no challenge |
| The ACME challenge on port 80 | served, 200 | served, 200 |

`nginx -t` passed, 0 failed units. The preseed pass of the commissioning
contract of keel-ntfy now has Anubis on. A running node gets the fix only
from a new image: the file is in the image, not in a package.

### keel-opencloud issue 12 (the overlays that the installer offers)

The installer of decision 0106 offers CrowdSec, Coraza and Anubis in the
simple mode, Yes first, and turns them on when nobody can answer. No key
of an appliance manifest can stop this in keel 0.23.177: the list of the
offered overlays is in confconsole, and keel refuses an unknown manifest
key. The fix adds the key `refuses:` (keel 0.23.178, pull request 462):
a refused overlay is disabled in every mode, the facts name it, `keel spec
validate` and `apply` refuse a spec that turns it on, and confconsole
(keel34, pull request 54) does not ask about it.

Measured on OpenCloud 19.0-8 with `apt-get upgrade` from `trixie`, and a
headless preseed that declares the mode but no overlay:

- **Before the fix (CT 9621, BR1)**: the first boot wrote CrowdSec,
  Coraza and Anubis enabled. `status.php` answered 301 to itself (5
  redirects), the logon answered 301. Coraza answered 403 to every
  WebDAV method but GET (rule 911100: PUT, PROPFIND, MKCOL, MOVE, COPY,
  DELETE). So Coraza also breaks OpenCloud, and keel-opencloud 13
  refuses both: `refuses: [anubis, coraza]`.
- **After the fix, headless (CT 9622, BR1; keel 0.23.178 deb SHA-256
  `6649ed21...`, confconsole keel34 `9aae6068...`, manifest of
  keel-opencloud 13)**: CrowdSec enabled, Coraza and Anubis disabled. The
  checks of the upgrade test 6 of 6, a PUT and GET of 50 MiB (same
  SHA-256), MKCOL 201, MOVE 201, COPY 201, PROPFIND 207, DELETE 204, 0
  failed units, `keel diff` 0.
- **After the fix, on a terminal (CT 9631, BR2)**: the mode step asked
  "Turn on CrowdSec?" only. The spec has Coraza and Anubis disabled.
- **Refusal**: with `anubis: enabled` (and then with `coraza: enabled`)
  `keel spec apply --system` exits 3 with `overlays.anubis: enabled, but
  opencloud refuses anubis (its manifest, refuses:): write disabled`, and
  changes nothing.

keel-web issue 46 (the Anubis front passes each `.js` file with no
challenge) does not apply to OpenCloud, which refuses Anubis.

### Later tests of 2026-12-17 (05:00 to 05:15)

- **OpenCloud, a preseed that declares `anubis: enabled`** (CT 9622
  again, BR1, the same debs as above): the first boot refused the spec
  (`[10keel-system] Error: ... overlays.anubis: enabled, but opencloud
  refuses anubis`), keel-notify sent a critical alert ("first boot
  refused its spec"), and the boot carried on. Nothing of the spec was
  converged: CrowdSec inactive, the firewall not enforced, Anubis off
  (`keel-default`). OpenCloud answered `status.php` 200. This is the
  path of every refused spec. keel 462 now says `Breaks: confconsole (<<
  2.2.3+keel34~)`, because confconsole keel33 with keel 0.23.178 would
  turn a refused overlay on with nobody to ask and so make this path.
- **ntfy, headless 0106 install** (CT 9632, BR2, ntfy 19.0-10 with
  `trixie`): CrowdSec, Coraza and Anubis were enabled. With Coraza on, a
  PUT publish and a PUT of an attachment answered 403 (rule 911100), and
  a POST whose text has `<script>` answered 403. A POST of plain text or
  of JSON answered 200. With Coraza off: PUT 200. keel-ntfy issue 19.
  The file of keel-ntfy 18 gave the 301 on port 80 with the three
  overlays on.
- The appliance job of keel-opencloud 13 passed: it boots the published
  layer, not the manifest of the pull request. The check of the manifest
  is `keel manifest validate opencloud` in `conf.d/main` at build time.

### What the round builds

- keel-core `9592c3e` (19.0-19), keel-nextcloud `d24a740` (19.0-15),
  keel-ntfy `39635b7` (19.0-11).
- keel-opencloud: the master `276d4d8` with no change would loop when
  Anubis is on and give 403 to WebDAV when Coraza is on, and the
  installer turns both on. keel-opencloud 13 (19.0-9) needs keel 0.23.178
  in `trixie` (its build validates the manifest with the image keel).
- The pool must hold `mariadb-backup` of the version of `mariadb-server`,
  or the image check of Nextcloud stops the build.

### Clean-up of 2026-12-17

CTs 9621, 9622, 9623, 9625 (BR1) and 9624, 9630, 9631 (BR2) were
destroyed. The laboratory template stays on both test VMs until the round
ends. Logs: `repos/agentN/n2/logs/` of the workstation.

