# Evidence: Keel on Incus, the cause of the Anubis failure, and the units without DynamicUser

Date: 2026-12-16, from 14:46. The time zone is UTC. Decision:
[0108](../docs/decisions/0108-keel-units-do-not-depend-on-dynamicuser.md).

No secret is in this file. The addresses of the test machines are not
shown.

## Verdict

**PASS.** The cause is found and reproduced: on a Debian 12 Incus host
(kernel 6.1), AppArmor refuses the lock that systemd takes for a
dynamic user, and every `DynamicUser=yes` unit fails with 217/USER.
`anubis` 1.27.0-0+keel5 runs as the static user `_anubis` and starts
there; the upgrade keeps the state and the key on Incus and on Proxmox.
keel 0.23.177 removes `DynamicUser=` from the units keel writes (keel
pull request 457): its invite listener starts on that host, and
`keel diff` reports the failed overlay and its missing hook record
(keel issue 456).

## The defect

The maintainer's real node: Keel WordPress, simple mode, keel 0.23.173,
keel-web 0.4.5, an unprivileged Incus container (`security.nesting`
true, `security.idmap.isolated` true, `raw.lxc` `lxc.tty.max = 2`, a
btrfs pool). The host is Debian 12 with kernel 6.1.0-58 and Incus 7.7.
After the Anubis overlay was enabled, `anubis@keel.service` failed
again and again with 217/USER ("Failed to update dynamic user
credentials: Permission denied"). The kernel log of the host has 332
AppArmor lines `operation="file_lock" family="unix" sock_type="dgram"
requested_mask="send"`. `keel spec apply --system` stopped with exit
16 and the line "start anubis@keel.service: failed". `keel diff` said
"no drift", while the front of Keel Web was not in place and the
requests went past Anubis.

## The test machines

| Name | What | Kernel | Incus | Storage |
| --- | --- | --- | --- | --- |
| H1 | a KVM VM in the BR1 test VM, Debian 13 cloud image | 6.12.121 cloud | 6.0.4 (Debian) | dir and btrfs |
| H2 | a KVM VM in the BR1 test VM, Debian 12 generic image | 6.1.0-58 | 7.7 (Zabbly) | btrfs |
| P1 | the BR1 test VM, Proxmox VE 9.2 | 7.0.14-pve | not applicable | dir |
| P2 | the BR2 test VM, Proxmox VE 9.2 | 7.0.14-pve | not applicable | dir |

The image of every container is the published stable
`debian-13-keel-wordpress_19.0-26_amd64.tar.zst` (sha256
`5213b211e938d6bb1c56fbe5d3133db4336ee667094758df2cd64704e1b174b5`),
imported into Incus as a split image (a `metadata.yaml` and the same
rootfs tarball). Each container gets a preseeded
`/etc/keel/instance.yaml` (simple mode, no appliance block, as the
maintainer's node) before its first start. Then keel 0.23.173 from
`trixie`, `appliance.name: wordpress`, every overlay written out, Anubis
enabled, and `keel spec apply --system`.

## The cause

| Container | Host | Options | `anubis@keel` | AppArmor denials |
| --- | --- | --- | --- | --- |
| u-wp-dir | H1 | nesting, idmap of the host (0 1000000 1000000000) | active | 0 |
| u-wp-iso | H1 | nesting, idmap isolated (0 1065536 65536), btrfs | active | 0 |
| u-wp-bw | H2 | nesting, idmap isolated (0 1065536 65536), `lxc.tty.max = 2`, btrfs | **failed, 217/USER**, as on the maintainer's node | 2 for each try, the same lines as on the maintainer's host |
| P1 9682, P2 9683 | Proxmox | unprivileged, nesting | active | not applicable |

On H2, a drop-in with `DynamicUser=no`, `User=_anubis`,
`Group=_anubis` (and the user made with `adduser --system`) started
Anubis at once. A full reboot of u-wp-bw with that drop-in gave 0
denials, `systemctl is-system-running` "running", and 0 failed units.
So all 332 lines on the maintainer's host come from the restart loop of
Anubis (2 lines for each try every 5 s).

systemd keeps the UIDs of dynamic users in a pair of unix datagram
sockets and locks them with `lockf()`. On kernel 6.1, AppArmor checks
that lock as `file_lock` on a unix socket, and the profile that Incus
writes does not allow it. On kernel 6.12 the same profile does not
refuse it.

Each systemd setting alone, with `systemd-run --wait -p X /bin/true` in
u-wp-bw (H2) and u-wp-iso (H1):

| Setting | H2 (kernel 6.1) | H1 (kernel 6.12) |
| --- | --- | --- |
| `DynamicUser=yes` | **fails, 217/USER**, 2 denials | works |
| `PrivateNetwork=yes` | starts, 2 denials, **no new network namespace** (the same as PID 1) | works |
| `PrivateIPC=yes` | starts, 2 denials, **no new IPC namespace** | works |
| `NetworkNamespacePath=/proc/1/ns/net` | **fails, 225/NETWORK**, 2 denials | works |
| `PrivateUsers=yes`, `LoadCredential=`, `PrivateTmp=yes`, `ProtectHostname=yes`, `ProcSubset=pid`, `ProtectProc=invisible`, `PrivateDevices=yes`, `RestrictNamespaces=yes`, `PrivateMounts=yes`, `BindReadOnlyPaths=`, `User=nobody`, `RemoveIPC=yes` | works, 0 denials | works |

## The units of the Keel images

The systemd units of the 11 published images (stable and testing,
latest revisions), read from the tarballs:

- `DynamicUser=yes`: `anubis@.service` (Keel) and `capsule@.service`
  (Debian's systemd). No image enables `capsule@.service`.
- `PrivateNetwork=yes`: `systemd-localed`, `systemd-hostnamed` and
  `fstrim` of Debian. They start on demand and work without the
  namespace.
- keel writes more units with `DynamicUser=yes` at run time: the
  relay of `network.access` and the listeners that `systemd-run`
  starts (keel issue 455).

## The first boot on Incus with its defaults

An Incus container with no `raw.lxc` has no `/dev/tty1`.
`inithooks.service` failed at once (208/STDIN) and the first boot did
not run (u-wp-dir, H1). This is also Keel-Linux/tracker#62. inithooks
2.3.6+keel44 (inithooks issue 77, pull request 78) runs the first boot
on `/dev/console` when there is no `/dev/tty1`. Test on H1, container
u-wp-tty, Incus defaults: keel43 failed as before; after `dpkg -i` of
keel44 and a restart, the preseeded first boot completed
(`RUN_FIRSTBOOT=false`, "Inithooks run completed"),
`systemctl is-system-running` "running", 0 failed units, and
confconsole showed on `incus console`.

## The apply and the diff (keel issue 456)

On u-wp-bw (H2), before the fix of Anubis:

1. `keel spec apply --system` with Anubis enabled: exit 16, "start
   anubis@keel.service: failed", the state hook and its record skipped.
   This is correct.
2. `keel diff`: "overlays.anubis: same (enabled)", "no drift". This is
   the defect: the unit was "activating" (the restart loop) and the
   record `/var/lib/keel/overlays/anubis` was not there.
3. After the static-user drop-in, the next `keel spec apply --system`
   ran the hook of Keel Web and wrote the record (2 changes, 0 failed):
   `default-anubis` in place. So the next apply tries the hook again.

## The fixed packages

| Package | Version | From | sha256 of the published file | Suite |
| --- | --- | --- | --- | --- |
| `anubis` | 1.27.0-0+keel5 | Keel-Linux/anubis PR 10, merge `28b619cb` | `1ec9d1f05e5ca0bb7b8facedce48b7206c1a1d701ad77af1960bf6cd8166dae0` | `trixie-testing` (apt PR 165) |
| `inithooks` | 2.3.6+keel44 | Keel-Linux/inithooks PR 78, merge `76459bf` | `2e6234b6ff2f07ba0571c563d721064fef39e1ff7fd61d06554bb4a67b6a4edc` | `trixie-testing` (apt PR 161) |
| `keel` | 0.23.177 | Keel-Linux/keel PR 457, merge `ffa5e74` | `e9c49d8252e1ecc4022b1548e8521a81cbe874c09be2e30523389df19677cd23` | `trixie-testing` (apt PR 166) |

All 3, with `confconsole` 2.2.3+keel33, go to `trixie` in apt PR 167.

The build host built both with `bin/build-package`. `gpgv` on
`dists/trixie-testing/InRelease`: a good signature from the archive key
and from the testing key. `bin/keel-publish-mirror --archive-only`:
`verify-repo` exit 0. The file on `archive.keellinux.org` has the same
sha256.

## The real tests of the fixed packages

Each node took `anubis` from `trixie-testing` with `apt-get install -t
trixie-testing`, and then `trixie-testing` was turned off again. The
check after the upgrade: the unit, the user of the process, the state
and cache directories, a marker file in the state directory, the sha256
of `/etc/anubis/keel.key`, `keel spec apply --system`, `keel diff`, the
site of nginx, a browser user agent (gets the challenge), `GPTBot`
(denied), and the new WARN text.

| Node | Before | Result |
| --- | --- | --- |
| u-wp-dir, H1 | keel4, `DynamicUser`, active | PASS. systemd moved `/var/lib/private/anubis/keel` back to `/var/lib/anubis/keel`, owner `_anubis`, mode 0700. Marker and key not changed. Apply 0 changes, diff no drift. With inithooks keel44 and a restart: "running", 0 failed units, 0 denials |
| u-wp-bw, H2 | the maintainer's state: keel4 and a drop-in by hand with `User=_anubis` | PASS. Then the drop-in was removed: the unit stays active as `_anubis` (`DynamicUser=no` from the package). After a restart: "running", diff no drift, 0 denials in 60 s |
| u-wp-bw2, H2 | the loop: keel4, "activating", apply exit 16, no front | PASS with the build of PR 10 before the merge (the same tree, not the published file). The next apply: 2 changes, 0 failed, the hook ran, the record written, `default-anubis` in place, diff no drift. u-wp-bw4 below repeats this with the published file |
| u-wp-bw3, H2 | a new node, with the options of the maintainer's node | PASS. keel5 before the overlay. Apply 13 changes, 0 failed, front in place, diff no drift, "running", 0 denials |
| u-wp-tty, H1 | Anubis overlay disabled | PASS. keel5 installed; the unit stays disabled and inactive, no process, `keel-default` site, diff no drift |
| CT 9682, P1 | keel4, `DynamicUser`, active | PASS, as u-wp-dir. inithooks keel44 installed |
| CT 9683, P2 | keel4, `DynamicUser`, active | PASS, as u-wp-dir. `keel diff` exit 14 comes from the preseed of this CT (IPv6 by DHCP against SLAAC); it was the same before the upgrade |

### keel 0.23.177 on the Debian 12 Incus host

The file of the gate (built on the build host from `ffa5e74`, sha256
`e9c49d8252e1ecc4022b1548e8521a81cbe874c09be2e30523389df19677cd23`),
installed with `dpkg -i`, in a new container u-wp-bw4 with the options
of the maintainer's node:

1. keel 0.23.173 and anubis keel4, Anubis enabled: apply exit 16,
   217/USER, the unit "activating". `keel diff`: "no drift" (the
   defect of keel issue 456).
2. `dpkg -i` keel 0.23.177: the 4 users are made. `keel diff` exit 14:
   `overlays.anubis: drift (declared enabled, observed ... enabled and
   activating)` and `overlays.anubis.hooks: drift (... no record ...:
   the hooks never passed; keel spec apply --system runs the hooks)`.
   Apply exit 16 again; the hook is skipped and not recorded.
3. anubis keel5 from `trixie-testing`: the unit is active as
   `_anubis`. Apply: 2 changes, 0 failed (the hook ran, the record
   written). `keel diff`: `overlays.anubis.hooks: same`, no drift.
   `default-anubis` in place, "running", GPTBot denied.

keel issue 455, `keel access invite` (it starts the listener
`keel-access-listen@<id>`):

| Node | keel | Listener |
| --- | --- | --- |
| u-wp-bw3 | 0.23.173 | fails, 217/USER, "Failed at step USER" |
| u-wp-bw4 | 0.23.177 | active, `User=_keel-invite`, process user `_keel-invite`, `NoNewPrivs: 1`, 0 new AppArmor denials |

The invites were cancelled after the test.

The integrated gate of keel 0.23.177 (23 of 23 cases) and the upgrade
test of decision 0090 on the published images, with the Anubis overlay
on and off, passed with these 4 packages:
`evidence/2026-12-16-keel-0.23.177-integrated-gate-and-0090-upgrade-test.md`.
With the overlay on, `anubis@keel` runs as `_anubis` after the
upgrade; with it off, it stays inactive.

## Open items

- Keel-Linux/keel issue 460: the processes of one function share a
  user, and a new invite listener can be read through `/proc/PID/mem`
  before it makes itself not dumpable (MEDIUM, found by the security
  review of keel PR 457). The fix must be tested on a Debian 12 Incus
  host first.
- Keel-Linux/common issue 93: `anubis` 1.29.0 logs 3 WARN lines at
  each start (a deprecated flag, and geoip checks with no database).
- Keel-Linux/keel-opencloud issue 12 and Keel-Linux/keel-ntfy issue
  17: the images do not work as they should with the Anubis overlay on
  (found by the upgrade test; not from these packages).

## anubis 1.29.0

`anubis` 1.29.0-0+keel1 (upstream 1.29.0, with the fix of
GHSA-5gwm-367w-7fgj) comes after keel5 with the same unit and user.
Real test on H2 (u-wp-bw3 with keel 0.23.173, u-wp-bw4 with keel
0.23.177), keel5 to 1.29.0 with `dpkg -i` of the file of the build host
(sha256 `ff04164a8d62d2d9316f30db199a2f369b7a545b16b31a92a02c220f8729f264`):
active as `_anubis`, marker and key not changed, apply 0 changes, diff
no drift, browser challenged, GPTBot denied, 0 AppArmor denials in 30 s.
The upgrade test of decision 0090: 11 of 11 runs PASS,
`evidence/2026-12-17-anubis-1.29.0-upgrade-test.md`. It goes to
`trixie` in apt PR 169.
- The published images still have `inithooks` keel43 and `anubis`
  keel4. An image round brings the fixed packages into the images.
- Keel-Linux/.github issue 84: `firstboot.no-fatal` passes when the log
  is not there.
- Keel-Linux/inithooks issue 79: the mesh invite shows in the console
  log of Incus.
- On a Debian 12 Incus host, `PrivateNetwork=` and `PrivateIPC=` give no
  namespace and no error (see the table above).
