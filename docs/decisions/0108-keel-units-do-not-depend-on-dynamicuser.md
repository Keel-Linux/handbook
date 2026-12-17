# 0108: Keel runs on Incus as on Proxmox, and no Keel unit depends on DynamicUser

Date: 2026-12-16
Status: **accepted, 2026-12-16, by delegated authority.** The maintainer
asked on 2026-12-16 that Keel works whatever the container configuration
of the host is. The coordinator decided the static user. The evidence is
`evidence/2026-12-16-anubis-static-user-incus.md`.

## What was asked

On 2026-12-16 the maintainer enabled the Anubis overlay on a real Keel
WordPress node (simple mode, keel 0.23.173). The node is an unprivileged
Incus container, not a Proxmox container. `anubis@keel.service` did not
start, and systemd tried it again every 5 s:

```
anubis@keel.service: Failed to update dynamic user credentials: Permission denied
anubis@keel.service: Failed at step USER spawning /bin/sh: Permission denied
anubis@keel.service: Control process exited, code=exited, status=217/USER
```

The same image works on Proxmox. The maintainer said that Keel must work
on any host configuration, not only on the configuration that Keel tests.

## Cause

The host of the maintainer is Debian 12 with kernel 6.1 and Incus 7.7.
Its kernel log has this line for each try:

```
apparmor="DENIED" operation="file_lock" profile="incus-<name>_</var/lib/incus>"
comm="(sh)" family="unix" sock_type="dgram" requested_mask="send"
```

systemd keeps the UIDs of `DynamicUser=yes` units in a pair of unix
datagram sockets, and it locks them with `lockf()`. On kernel 6.1,
AppArmor checks a lock on a unix socket as `file_lock`. The AppArmor
profile that Incus writes for a container does not allow it, so
systemd cannot give the unit a user, and the unit fails with 217/USER.

The test of 2026-12-16 (evidence) shows:

| Host | Kernel | Incus | `DynamicUser=yes` |
| --- | --- | --- | --- |
| Debian 12 | 6.1.0-58 | 7.7 | fails, 217/USER, 2 AppArmor denials for each try |
| Debian 13 | 6.12 | 6.0.4 | works |
| Proxmox VE 9.2 (LXC) | 7.0.14-pve | not applicable | works |

The same denial affects 2 other systemd settings on that host, with no
failure: `PrivateNetwork=yes` and `PrivateIPC=yes` start the unit but
give it no new namespace. `NetworkNamespacePath=` fails. No unit that
Keel writes uses these 3 settings. The `syncthing` and `pdns` packages
that Keel builds keep the `PrivateIPC=` line of their upstream unit;
there it is an extra protection, and the unit starts without it.

## Decision

1. **Keel runs on Incus as on Proxmox.** An Incus container on a
   Debian 12 host (kernel 6.1) or a Debian 13 host is a supported place
   for a Keel image, as a Proxmox container is.
2. **No Keel unit depends on `DynamicUser=`.** A unit that Keel ships or
   writes runs as a static system user. The package makes the user in
   its `postinst` with `adduser --system --group --no-create-home
   --home /nonexistent`. The name starts with `_`, as Debian names a
   system user now. All other protection lines of the unit stay.
   `RemoveIPC=yes` replaces what `DynamicUser=yes` did for System V IPC.
3. **A unit does not rely on a namespace for its protection when
   the host can refuse it without an error.** This applies to
   `PrivateNetwork=` and `PrivateIPC=`.
4. **The upgrade keeps the data of a node.** systemd moves the
   `StateDirectory=` and `CacheDirectory=` of a unit back from
   `/var/lib/private` and gives them to the new user when
   `DynamicUser=` goes off. The package does not make these directories
   itself. Secrets in `/etc` do not change.
5. **The commissioning test has an Incus pass.** The harness of 0075
   (Keel-Linux/.github pull requests 80, 81 and 83) imports the image
   into Incus and runs a preseeded first boot in a container with the
   defaults of Incus.

## Units changed

| Package | Unit | Before | After |
| --- | --- | --- | --- |
| `anubis` 1.27.0-0+keel5 and later | `anubis@.service` | `DynamicUser=yes` | `User=_anubis`, `RemoveIPC=yes`, state and cache directories 0700 |
| `keel` 0.23.177 (keel pull request 457) | the relay of `network.access` (`keel-access-relay-<port>.service`, written by `keel spec apply`) | `DynamicUser=yes` | `User=_keel-relay` |
| `keel` 0.23.177 (keel pull request 457) | the transient units that `systemd-run` starts: `keel-mesh-listen@`, `keel-access-listen@`, `keel-mesh-members-listen`, `keel-vip-control` | `DynamicUser=yes` | `User=_keel-invite`, `_keel-members`, `_keel-vip`; the process sets `no_new_privs` and is not dumpable |
| `inithooks` 2.3.6+keel44 | `inithooks.service` | `TTYPath=/dev/tty1` only | on `/dev/console` in a container that has no `/dev/tty1` (inithooks issue 77) |

The users of keel are named in keel's `debian/postinst`. A relay unit
that an older keel wrote changes at the next `keel spec apply --system`.
A listener gets the new user at its next start.

`inithooks` is in this table because an Incus container with the
defaults of Incus has no `/dev/tty1`, so the first boot did not start
(Keel-Linux/tracker#62). It is the second condition for decision 1.

## Images

A first boot runs before any upgrade. An Incus container made from an
image of release 2026-12-08 or older stops at the first boot when it has
no `/dev/tty1`. Give it `raw.lxc: lxc.tty.max = 2`, or use an image that
has `inithooks` 2.3.6+keel44 or later. On a running node, `apt upgrade`
from `trixie` brings `anubis` 1.27.0-0+keel5 or later and keel
0.23.177 or later (in `trixie` since 2026-12-17).

## Not changed

- `capsule@.service` of Debian's systemd has `DynamicUser=yes`. No Keel
  image enables it.
- `systemd-hostnamed`, `systemd-localed` and `fstrim` of Debian have
  `PrivateNetwork=yes`. They start on demand only, and they work without
  the namespace.

## Open

- Keel-Linux/keel issue 460: the processes of one function share a
  user; a new listener can be read through `/proc/PID/mem` before it
  makes itself not dumpable. A fix with `PrivatePIDs=` must first be
  tested on a Debian 12 Incus host (decision 3).
- The published images have `inithooks` keel43 and `anubis` keel4
  until the next image round.
- `firstboot.no-fatal` of the harness passes when the log is not there
  (Keel-Linux/.github issue 84).
- On a Debian 12 host, `PrivateNetwork=` and `PrivateIPC=` give no
  namespace and no error. Keel cannot see this from inside the
  container.
