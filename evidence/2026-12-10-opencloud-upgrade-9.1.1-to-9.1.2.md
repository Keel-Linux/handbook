# Evidence: the upgrade of OpenCloud 9.1.1 to 9.1.2 from trixie-testing

Date: 2026-12-10, 03:44 to 03:46. Site: the BR1 test VM (nested Proxmox
VE). The time zone is UTC.

No secret is in this file. The passwords and the app tokens are not
shown. The addresses of the test VM and of the container are not shown.

## Verdict

**PASS.** apt upgrades `opencloud` and `opencloud-web` from
`trixie-testing`. `opencloud-binary.path` restarts the server on the new
binary. The data, the users and the app tokens of before the upgrade stay
good.

## Machine

- CT 9602: the published keel-web image 19.0-16.
- The previous package build: `opencloud` 9.1.1+ds-1 and `opencloud-web`
  8.2.3-1 (the first Keel build, not in a suite), installed with apt.
- The overlay of keel-opencloud at 62a5306 and its first boot hook
  (`45opencloud`): administrator `admin`, `https://cloud.example.org`.
- Before the upgrade: a WebDAV file of 100 000 000 bytes of random data
  (`pre-upgrade.bin`) and an app token. The upgrade checks of
  keel-opencloud (`tests/upgrade-checks.d/opencloud_check.sh`) 6 of 6.

## Packages

From `https://archive.keellinux.org` `trixie-testing` (apt pull request
154), built by Forgejo CI (opencloud pull request 1, opencloud-web pull
request 1):

| File | sha256 |
|------|--------|
| `opencloud_9.1.2+ds-0+keel1_amd64.deb` | `b40bfebfd80256d46c75adaa72b830b02ade6926b21d6cd7fbcb99601e21c76b` |
| `opencloud-web_8.2.4-0+keel1_all.deb` | `7630dfb39c6b4d60f30765cf6012adef99857d8396b6add492cbbc272f808ebe` |

The files on the archive have the same sha256 as the CI artifacts.

## Method and results

1. `trixie-testing` is `Enabled: no` in `keel.sources` of the image (the
   stable track). The test turned it on, as an operator of the testing
   track does.
2. `apt-get install --only-upgrade opencloud opencloud-web`: exit 0, no
   warning.
3. `opencloud-binary.path` saw the new binary and
   `opencloud-binary.service` restarted `opencloud.service` (a new PID).
   `/status.php` gave `9.1.2+0cb3d0a` 10 s after the start of apt.
4. `opencloud`, `nginx` and `opencloud-binary.path` active, no failed
   unit.
5. The upgrade checks: 6 of 6 (logon of admin, a new app token, a write,
   a read, `401` with no credential, a delete).
6. `pre-upgrade.bin`: the same sha256 as before the upgrade.
7. The app token of before the upgrade: `PROPFIND` `207`.
8. The web interface: `200`.

CT 9602 was destroyed after the test.
