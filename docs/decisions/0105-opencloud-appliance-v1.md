# 0105: OpenCloud appliance v1, one node in the simple mode

Date: 2026-12-10
Status: **accepted, 2026-12-10, by delegated authority.** The maintainer
asked for OpenCloud first on 2026-12-10 and delegated the technical
decisions of the program on 2026-12-07 (0102). The decisions of the
appliance are ADRs in its repository; this note gives the scope and
points to them. Nothing in this note is released.

## What was asked

An OpenCloud image (LXC and ISO), tested in its production form, as one
of the base applications of 0102. OpenCloud is a Go file storage and
sharing server. Upstream ships it for containers only, and Keel uses no
containers.

## Decision

1. **Scope of v1: one node, the simple mode only** (`modes: [simple]`).
   The built-in identity provider and directory of OpenCloud. Files,
   metadata and the directory on the local disk, under
   `/var/lib/opencloud`. Nginx of Keel Web in front.
2. **Packages from source in the Keel archive.** `opencloud`
   9.1.2+ds-0+keel1 (the Production line, with the fix of the critical
   advisory GHSA-wj8x-m9gv-8fw9) and `opencloud-web` 8.2.4-0+keel1, built
   by Forgejo CI from the forks `Keel-Linux/opencloud` and
   `Keel-Linux/opencloud-web` (branch `keel/trixie`, DEP-14). The npm
   packages of the web interface and of the login pages are a component
   tarball, pinned by sha256; the Go modules are the vendored ones of
   upstream. Publication goes to `trixie-testing` first (0055).
3. **The appliance** `Keel-Linux/keel-opencloud` (ADR 0007 there):
   - The unit `opencloud.service` is in the layer, with a hardening
     baseline. A path unit restarts the server after an apt upgrade.
   - The server sees the public name on the loopback through its own
     hosts file (`BindReadOnlyPaths`). So its connections to its own
     address stay on the machine.
   - Port 80 sends a 301 to HTTPS (as keel-ntfy, an exception to 0079).
   - No body limit and no buffering in Nginx, for large uploads, TUS and
     WebDAV.
   - Coraza and Anubis are off, because the simple mode of keel-web
     disables them.
   - The first boot hook writes the address, makes the secrets with
     `opencloud init`, and sets the password of the account `admin`.
   - Backup and restore are a runbook in the README of the repository.
4. **Tests.** Unit tests at 94 percent or more (0003), a boot test, the
   commissioning contract (0075) and the file of upgrade checks (0090
   item 2) are in the repository. The real tests on BR1 and BR2 and the
   commissioning give evidence files in this handbook.

## Not in v1

- A tenant of 10,000 users, quotas and paid plans.
- Zitadel as the identity provider. Zitadel's roles claim is an object,
  and OpenCloud reads a string or a list, so a Zitadel Action must add a
  flat claim (ADR 0005 of keel-opencloud).
- Garage (0038) or CephFS for the files.
- The cloud modes: they need shared storage and a shared event bus.
- Collabora and other office applications.
- An upload to Debian main. The ITP bugs exist: #1155430 (`opencloud`)
  and #1155438 (`opencloud-web`). The salsa repositories stay private
  until the maintainer decides; they are behind the Keel forks.

## References

- `Keel-Linux/keel-opencloud`: `docs/adr/0001` to `0007`,
  `docs/open-questions.md`, `README.rst`.
- 0034 (the appliance manifest), 0059 and 0079 (Nginx), 0075
  (commissioning), 0090 (upgrade test), 0102 (the base applications).
