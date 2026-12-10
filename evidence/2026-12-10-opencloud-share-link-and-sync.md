# Evidence: OpenCloud 9.1.2, a public link with a password, and a two-way sync client

Date: 2026-12-10. Site: the BR1 test VM. The time zone is UTC. No
package went to an APT suite for this test.

No secret is in this file. The addresses are not shown.

## Verdict

**PASS** for the link and for the two-way sync.

## Machine

CT 9600, as in `2026-12-10-opencloud-large-file-tus-webdav.md`.

## Public link

- Graph `createLink`, type `view`, with no password: `400`, "password
  protection is enforced". This is the default of upstream. Keel keeps
  it.
- With a password: the link `https://cloud.example.org/s/TOKEN`.
- `/dav/public-files/TOKEN/`: no credential `401`; the password `207`
  and the content of the file is correct; a wrong password `401`. The
  page of the link answers `200`.

## Two-way sync (desktop style)

rclone 1.60.1 of Debian, `bisync`, WebDAV (vendor `owncloud`), an app
token, from a workstation over IPv6 to the address of the container.

1. `--resync` of three files of 200 kB and `sub/note.txt`: exit 0.
2. Local: `f1.bin` changed, `f2.bin` deleted. Server: `server-new.txt`
   added (`PUT` `201`), `sub/note.txt` changed (`PUT` `204`).
3. `bisync`: exit 0. The two sides hold `f1.bin`, `f3.bin`,
   `server-new.txt`, `sub/note.txt`, with the same sha1 on each side.
   `f2.bin` is gone on the two sides. `sub/note.txt` holds the text of
   the server.
