# Evidence: real tests of the keel-opencloud image 19.0-4

Date: 2026-12-10, 05:45 to 05:58. Site: the BR1 test VM (nested Proxmox
VE). The time zone is UTC. The image is built and not signed or
published.

No secret is in this file. The passwords, the app tokens, the link
password and the upload URLs are not shown. The addresses are not shown.

## Verdict

**PASS** for each test: the first boot, the logon to the identity
provider, the Monit checks, a 2.7 GiB file by TUS with a break and a
resume, the same file by one WebDAV `PUT`, a public link with a
password, a reboot, and a Proxmox backup and restore.

## Image

`debian-13-keel-opencloud_19.0-4_amd64.tar.zst`, sha256
`cdb85c0c0e98eb19f1f62613a6a4cdd4b436e31737c0255db4ff658fbb14956c`.
keel-opencloud at 3e1248b, the testing track (decision 0061, item 1). In
the template: keel 0.23.165, keel-web 0.4.5, inithooks 2.3.6+keel43,
`opencloud` 9.1.2+ds-0+keel1, `opencloud-web` 8.2.4-0+keel1.

## Machine

CT 9605: 2 cores, 4 GiB, 16 GiB disk, unprivileged. An instance
description with `appliance.name: opencloud`,
`app.options.base_url: https://cloud.example.org` and the root and app
secrets as files, put in before the first start. The test script is
`opencloud-lab/bin/image-test.sh` (phases `first` and `check`); it adds
`127.0.0.1 cloud.example.org` to `/etc/hosts` of the container, so the
clients reach Nginx on 443 by the name of the run.

## Results

| Test | Result |
|------|--------|
| First boot | `RUN_FIRSTBOOT=false`, `[45opencloud] successfully completed`, no `fatal` in `/var/log/inithooks.log`, `keel diff` exit 0 |
| Monit | `keel-manifest.conf` has `keel-unit-opencloud` and `keel-check-opencloud-status` (keel-opencloud pull request 5) |
| Services | `opencloud`, `nginx`, `opencloud-binary.path` active, 0 failed units, `/status.php` 200 |
| Logon | the app secret 200, a wrong password 204 |
| TUS | 2 831 155 200 bytes; the client stopped at 1 500 000 000, `HEAD` gave that offset, the rest followed; 70 s; `GET` sha256 the same |
| WebDAV `PUT` | the same file, `201` in 65 s; `GET` sha256 the same |
| Link | no password `400` (upstream default); with a password: `/dav/public-files/TOKEN/` no credential `401`, wrong `401`, good `207` with the content; the link page `200` |
| Reboot | `pct reboot`: `/status.php` after about 10 s; the checks, the app token (`PROPFIND` `207`) and the two large files (sha256) the same |
| Backup and restore | `vzdump --mode snapshot --compress zstd`: 6.0 GB in 128 s. Then a new file `after-backup.txt` and `kept.txt` deleted. `pct restore 9605 --force` in 60 s: `kept.txt` back, `after-backup.txt` `404`, the two large files and the app token the same |

The Proxmox backup keeps the `user.*` extended attributes of the storage
of OpenCloud (see `2026-12-10-opencloud-reboot-and-backup-restore.md`).

CT 9605 was destroyed after the tests, and the dump was removed.
