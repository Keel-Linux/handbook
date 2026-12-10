# Evidence: OpenCloud 9.1.2, a file larger than 2 GiB by TUS with a resume, and by WebDAV

Date: 2026-12-10. Site: the BR1 test VM (nested Proxmox VE). The time
zone is UTC. No package went to an APT suite for this test.

No secret is in this file. The passwords and the app tokens are not
shown. The addresses of the test VM and of the container are not shown.

## Verdict

**PASS.** A 2.7 GiB file goes up by TUS with a break and a resume, and by
one WebDAV PUT, through Nginx of Keel Web. The files that come back have
the same sha256.

## Machine

- CT 9600: the published keel-web image 19.0-16, then `opencloud`
  9.1.1+ds-1 and `opencloud-web` 8.2.3-1, then the 9.1.2+ds-0+keel1 and
  8.2.4-0+keel1 packages built on the build host from the same sources
  as the CI build (prototype build, not for the archive), and the
  overlay of keel-opencloud (decision 0105, ADR 0007 of keel-opencloud).
- Public name `cloud.example.org`, the self-signed certificate of the
  first boot. The test reaches Nginx on 443 by that name.

## Method and results

1. A file of 2831155200 bytes (2.7 GiB) of random data.
2. TUS (`opencloud-lab/bin/tus-upload.py`): `POST` creates the upload,
   `PATCH` sends the data. The client stops at 1.5e9 bytes, then asks
   the offset with `HEAD` and goes on from it. The server gave the
   correct offset. The upload ended in 75 s.
3. `GET` of the file: sha256 `48deee2081656fd0...`, the same as the
   source.
4. WebDAV `PUT` of the same file with an app token
   (`opencloud auth-app create`): `201` in 70 s. `GET`: the same sha256.

The Nginx route has `client_max_body_size 0`, no request or response
buffering and one hour timeouts (ADR 0007, item 5). Coraza and Anubis
are off in the simple mode, so they are not on this path.
