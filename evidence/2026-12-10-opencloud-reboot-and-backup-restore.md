# Evidence: OpenCloud 9.1.2, a reboot, and three backup and restore paths

Date: 2026-12-10. Site: the BR1 test VM. The time zone is UTC. No
package went to an APT suite for this test.

No secret is in this file. The addresses are not shown.

## Verdict

- Reboot: **PASS.**
- Backup and restore with `tar` and no `--xattrs`: **FAIL**, found by
  this test. The runbook is changed (keel-opencloud pull request 2).
- Backup and restore with `tar --xattrs --xattrs-include='*' --acls`:
  **PASS.**
- Proxmox backup (`vzdump`) and `pct restore` to a new container:
  **PASS.**

## Machine

CT 9600, as in `2026-12-10-opencloud-large-file-tus-webdav.md`. The
checks are the upgrade checks of keel-opencloud
(`tests/upgrade-checks.d/opencloud_check.sh`): a logon of admin, an app
token, a WebDAV write and read, `401` with no credential, a delete.

## Reboot

`pct reboot 9600`: `opencloud.service` and `nginx.service` active,
`/status.php` `200`, the checks 6 of 6, the files and an app token of
before the reboot still good, no failed unit.

## Backup and restore

The method of each run: write a file, stop the server, copy
`/etc/opencloud` and `/var/lib/opencloud`, start the server, add a file
and delete the first one, stop the server, delete the two directories,
restore, start the server. After the restore the first file must be
back and the second one must be gone.

1. `tar -cpzf` with no extended attributes (5.3 GiB, 266 s; restore
   74 s): the server starts and admin logs on, but WebDAV answers `404`
   for the space, and a file reads as empty. The journal says
   `node.Xattr .../users/ID user.oc.name: no data available`. The
   storage of OpenCloud (decomposedfs) keeps the metadata of each file
   and space in `user.oc.*` extended attributes. The data of CT 9600 was
   lost; the first boot hook made a new server (its first run path,
   exit 0, checks 6 of 6).
2. `tar --xattrs --xattrs-include='*' --acls`: a file of 300 MB and a
   small file. After the restore: the small file is back, the file made
   after the backup is `404`, the 300 MB file has the same sha256
   (`388fe3a6...`), the checks 6 of 6.
3. `vzdump 9600 --mode snapshot --compress zstd` (706 MB), then
   `pct restore 9601 --unique 1` and a start: `opencloud.service`
   active, the checks 6 of 6, the 300 MB file has the same sha256, the
   small file is back. Proxmox keeps `user.*` extended attributes
   (`COMMON_TAR_FLAGS`, pve-manager 9.2.31). CT 9601 was destroyed.

## What follows

- keel-opencloud: the README runbook and ADR 0007 name `--xattrs`
  (pull request 2, merged).
- keel issue 438: Keel has no backup of appliance data today. A later
  Keel backup that copies files must keep `user.*` extended attributes.
- Syncthing sends no extended attributes unless a folder turns it on, so
  file replication (0050) cannot carry the storage of OpenCloud. The
  cloud modes of OpenCloud go the object store way (ADR 0007).
