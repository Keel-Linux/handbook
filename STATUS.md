# Keel: M0 status

Updated 2026-09-24. Project and organization name: KeelLinux (decided, see docs/decisions/0001). Brief: BRIEF.md. Prior research on the upstream code, the
measurements and the bug fixes live in ../TKL (same machine), and are cited
where they apply.

## Forks with full history

Created under the maintainer's personal account (github.com/marcos-mendez) so
M0 can start; they can be transferred into the organization once it exists,
which preserves history, issues and redirects. GitHub has no API to create an
organization, so that one step has to be done in the browser.

| Repository | Upstream | Fork |
| --- | --- | --- |
| fab | turnkeylinux/fab | created 2026-09-24 |
| buildtasks | turnkeylinux/buildtasks | created 2026-09-24 |
| tklbam | turnkeylinux/tklbam | created 2026-09-24 |
| tklbam-python-boto | turnkeylinux/tklbam-python-boto | created 2026-09-24 |
| turnkey-pylib | turnkeylinux/turnkey-pylib | created 2026-09-24 |
| lapp | turnkeylinux-apps/lapp | created 2026-09-24 |
| nginx-php-fastcgi | turnkeylinux-apps/nginx-php-fastcgi | created 2026-09-24 |
| wordpress | turnkeylinux-apps/wordpress | created 2026-09-24 |
| redis | turnkeylinux-apps/redis | created 2026-09-24 |
| ejabberd | turnkeylinux-apps/ejabberd | created 2026-09-24 |
| tkldev | turnkeylinux-apps/tkldev | pre-existing |
| webmin | turnkeylinux/webmin | created 2026-09-24 |
| cdroots | turnkeylinux/cdroots | created 2026-09-24 |
| common | turnkeylinux/common | pre-existing |
| confconsole | turnkeylinux/confconsole | pre-existing |
| inithooks | turnkeylinux/inithooks | pre-existing |
| turnkey-chroot | turnkeylinux/turnkey-chroot | pre-existing |
| tklbam-profiles | turnkeylinux/tklbam-profiles | pre-existing |
| moodle | turnkeylinux-apps/moodle | pre-existing |
| lamp | turnkeylinux-apps/lamp | pre-existing |

Two cases that need the organization, because GitHub allows only one fork of a
given upstream per account:

- `turnkeylinux-apps/core`: the account already holds a fork of it, renamed
  `mastodon` (that is how the Mastodon appliance was built). Fork core into the
  organization instead.
- `turnkeylinux-apps/odoo`: the name `odoo` in the account is a fork of
  `odoo/odoo` (upstream Odoo). Fork the appliance into the organization.

Tier-1 entries with no upstream repository to fork, so they start as new
repositories holding the maintainer's existing work: OJS (the account's `ojs` is
a fork of `pkp/ojs`, the application, not an appliance), pdns-recursor, CoTURN,
NAT64. Mastodon exists as the renamed core fork above and should be moved or
re-created with a clear name.

## Blocked on the maintainer

1. Create the GitHub organization (browser only). Then the agent forks core and
   odoo into it, transfers the repositories above, and adds the upstream remote
   to each.
2. Name decision, with the keel.sh collision on the table: see
   docs/decisions/0001-name-and-hosting-options.md.

## Already done that M0 depends on, from ../TKL

- A TKLDev 19.0 build host exists (KVM VM) and builds core cleanly. The trixie
  bootstrap is missing from the upstream mirror and has to be built locally;
  a fix for that is in `fix/build-missing-bootstrap` on the tkldev fork.
- The 19.0 ISO of core is already bit-for-bit reproducible from the same
  root.patched with `SOURCE_DATE_EPOCH` set, measured twice, with three guarded
  lines in fab (`feat/source-date-epoch`, local branch, see ../TKL/plan/06).
  This is the M0 "reproduces upstream artifacts" requirement, partly met: what
  is not yet reproducible is root.patched itself, which needs the package freeze.
- Seven upstream bugs found and fixed on branches, six of them pushed; they are
  the "fix in place, keep history" part of M0 and are also worth upstreaming.
- A declarative instance reader already exists on the inithooks fork
  (`feat/declarative-instance`): it translates a YAML file into the variables
  the existing hooks read, with 31 tests. That is the seed of `keel apply`,
  written to stay compatible with TurnKey rather than replace it.

## Next steps the agent can take without a decision

1. DONE 2026-09-24: docs/hub-inventory.md. Inventory of every call to `hub.turnkeylinux.org` across tklbam, confconsole,
   inithooks and tklbam-python-boto (brief 5.6), as a document, no code change.
2. DONE 2026-09-24: docs/python313-survey.md. Python 3.13 compatibility survey across fab, common, tklbam, turnkey-pylib:
   what breaks today, per repository, with the failing output.
3. Build unmodified 19.0 core on the build host from the forks rather than from
   upstream, and compare the artifact hashes, which is the M0 gate.

## Development standard: test coverage (2026-09-24)

Minimum 90 percent for anything that runs in an organization repository, 95
percent for project-authored code, measured and enforced as in
docs/decisions/0003-test-coverage-standard.md. keel measured 83 percent at
decision time and reached 100 percent (lines and branches, 146 tests) the same
day, with fail_under = 95 committed in pyproject.toml.

## Priorities set by the maintainer (2026-09-24)

Order of work: **Core, TKLDev, Webmin, then the appliances people actually
use**. Accessories (tklbam, HubDNS, security alerts, initfence beacon) come
after; see docs/decisions/0002-tklbam-last.md. HubDNS note: the client is open
(github.com/turnkeylinux/hubdns, one API URL), so a fork pointed at a Keel DNS
service is cheap when its turn comes; the cost is the DNS service itself.

Webmin status in 19.0, verified on the build host and in the code: still part
of core through `common/plans/turnkey/base` (webmin, webmin-authentic-theme,
webmin-software), listening on 12321 in appliances; only the TKLDev appliance
dropped it. Webmin is therefore in scope from the start, and its packaging
repository has to be in the fork set.

## bt-layer: first layer tooling, done 2026-09-24

Branch `feat/bt-layer` on the buildtasks fork (4 commits, pushed): `bt-layer`
builds one layer (core as a full rootfs, then stack and app layers on top of
their parent through fab's altstrap hook) and exports a deterministic tar.zst
with sha256 and a plain-text manifest (layer, parent and its sha256, product
and common commits, fab version, SOURCE_DATE_EPOCH, overlays and conf applied,
tarball sha256 and size). Logic lives in `bin/layer-lib` (19 functions), the
script is a thin caller, `tests/layer` exercises 40 of 40 code paths against
scratch directories, and kcov on the build host reports layer-lib 183/183
lines, bt-layer 99/100. First component built to the coverage standard.

Measured on the build host with SOURCE_DATE_EPOCH=1700000000:

| Layer | root.patched | pack | tar.zst | sha256 (12) |
| --- | --- | --- | --- | --- |
| core (full rootfs) | 309 s | 95 s | 326.4 MB | e08e8224aeea |
| lamp (delta on core) | 119 s | 30 s | 79.8 MB | 237188ea3339 |

The lamp export repeated three times from the same root.patched gave the
same hash every time. Two upstream facts found on the way and handled in the
script: fab-chroot needs TERM set (a detached run without it dies), and a
dangling altstrap symlink slips past `set -e` unless tested with -L.

## Coverage debt of the first fixes paid (2026-09-25)

Every touched file in the forks now has automated tests above 95 percent,
following decisions 0003 and 0004; per-branch numbers in
docs/coverage-baseline.md ("Update 2026-09-25"). All branches pushed to the
forks. Next structural step in progress: `keel verify` consuming the layer
manifests that bt-layer produces.

## keel verify: layers, done 2026-09-25

`keel verify --layers-dir DIR` reads the manifests bt-layer writes, checks
tarball sha256 and size, resolves the parent chain and compares each
parent_sha256, and reads the `.hash` file: it reports a signature as present
but never as verified while no project key exists (exit 8). Packages are still
not checked (exit 9 after the layers pass). Exit codes 6, 7, 8 added. 206
tests, 100 percent lines and branches. Run on the build host against the real
core and lamp layers (406 MB): 2 s, both reported, unsigned; a copy with one
byte removed from lamp.tar.zst is reported as a mismatch with the expected and
actual size and hash. Pushed (19 commits on main).

## Organization created, everything transferred (2026-09-26)

The organization exists as `keel-linux` (display name "Keel Linux", login
`Keel-Linux`, so URLs read github.com/keel-linux/<repo>; the spelling
`KeelLinux` from 0001 was not what GitHub kept). `tools-setup-org.sh` ran with
`ORG=keel-linux`: 20 forks transferred from the personal account, `core` and
`odoo` forked directly into the organization, the private `keel` library
repository transferred as well: 23 repositories. Local clones repointed at the
organization. Signing key procedure and hosting options: 0005.

## Organization guidelines applied (2026-09-26)

Decision 0006 and docs/org-plan.md. Done through the API: nine appliance
repositories renamed with the `keel-` prefix (GitHub redirects the old names),
issues enabled on all 24 repositories, org description, website and location
set. Blocked on token scopes: pushing workflow files (`workflow`) and
organization rulesets and runner registration (`admin:org`). Site being built
by an agent, guidelines page included.

## keel public and protected (2026-09-26)

The maintainer decided the library repository is public like the rest of the
organization. Branch protection on main now matches the other repositories
(check `tests / coverage`, one approval, linear history, admins included).
Open: the repository has no LICENSE file at its root; debian/copyright says
GPL, which was written as a placeholder and is a maintainer decision (brief
section 10: licensing of new components). To be settled before anyone is
invited to contribute.

## keel pull and keel assemble, done 2026-09-26

Pull request #1 on keel-linux/keel (branch feat/pull-assemble, merged with
the CI commit on main). `keel pull` fetches only missing layers from a
directory or an http(s) source, verifies sha256 and size, caches under
/var/cache/keel/layers; `keel assemble` extracts the chain applying overlay
whiteouts and opaque directories and packs a deterministic Proxmox template
with sha512. 270 tests, 100 percent. On the build host against the real
layers: 406 MB pulled in 2.4 s, second pull 0 bytes; 1.4 GB rootfs assembled
in 24 s; template 366 MB, identical sha512 on a second run. Exit codes 10,
11, 12. The distribution loop (bt-layer, verify, pull, assemble) is closed.

Domain: keellinux.org delegated to ns1.pop.uy and ns2.pop.uy on 2026-09-26.
A VM for releases.keellinux.org was requested from the cluster's agent
session (rudder), with the DNS records for apt and www to GitHub Pages.

## Merge policy settled (2026-09-26)

Decision 0007: GPL-3.0-or-later for new code (LICENSE in keel, PR #2);
zero required approvals while there is one maintainer; merge commits only,
squash and rebase merges disabled on all 25 repositories, linear history not
required, because the brief forbids rewriting history. keel PR #1 (pull and
assemble) merged with a merge commit.

## Fix branches merged into the forks (2026-09-26)

Twenty pull requests merged with merge commits across turnkey-chroot,
inithooks, tkldev, common, fab, tklbam-profiles and buildtasks, each through
the `tests / coverage` gate. Thresholds now committed on the default branches:
turnkey-chroot 95 (master at 100), inithooks shell 98 and python 95 (two
required checks), tkldev 99, common 100, fab 100, tklbam-profiles 100,
buildtasks 99, keel 95 (main at 100). tkldev-setup now maps an appliance to
`keel-<app>` when the remote is the organization (66 bats tests). One pipeline
fix on the way: Ubuntu 24.04 runners have no kcov package, so the shell
workflow builds kcov 43 from the pinned release. Details in
docs/merge-log-2026-09-26.md. Remaining for the guidelines: confconsole and
webmin baselines, the appliances (need the self-hosted runner), the tklbam
family (deferred by 0002).

## M0 gate run (2026-09-26): equivalence PASS, packing PASS for squashfs

Unmodified 19.0 core built from the organization (keel-core, common,
buildtasks, cdroots, tklbam-profiles cloned by our tkldev-setup from
github.com/keel-linux) against a reference build from upstream, same day,
same SOURCE_DATE_EPOCH: 412 packages identical; 33,684 files each side, 49
differ, all install-time state (ssh host keys, logs, apt cache, initrd,
webmin generated configs and ids, postfix pid), none traceable to a commit.
Gate 1 passes. Gate 2 passes for the squashfs; the ISO still differs by 178
bytes (random isohybrid id and ISO9660 timestamps) because the build host
runs upstream fab 1.1.1 from apt, and the fix lives on our fab fork: next
step is building and installing the project's fab package on the build host.
Report: docs/m0-gate-run-2026-09-26.md; allow-list frozen in m0-gate.md.
Found missing from the fork set and forked: turnkeylinux/bootstrap.

## Correction and gate 2 passed with the project's fab (2026-09-26)

The build host now runs fab 1.1.1+keel1, built from keel-linux/fab and
pinned. Gate 2 passes for squashfs and ISO on a real tree: two packings of
core give squashfs 47ed341d... (385,662,976 bytes) and ISO ab615ac6...
(442,499,072 bytes). Correction to the record: the squashfs hash 8c339c02
reported on 2026-09-22 as reproducible was an empty squashfs (the deck was
unmounted); the conclusion held, the evidence did not. Recorded in
../TKL/plan/06 and in docs/m0-gate-run-2026-09-26.md.

## keel inspect merged (2026-09-26, PR #3)

Writes a spec from a running machine or from a mounted rootfs (`--root`),
one probe per section, every field reported with its source or "not
inferred" with the reason; secrets are never read, only placeholders written.
Exit 13 when required fields are missing, spec still written. Spec gained
`users` and `locale` (accepted, validated, not applied yet, apply warns).
354 tests, 100 percent. Tried on the agent host (no interfaces file: network
not inferred, exit 13, partial spec written) and on the build host and on the
core root.patched offline. This is the core of keel-transition (brief 7).

## confconsole: static IPv6 writer merged (2026-09-26, PR #3)

First 19.1 change of the sovereign appliance work (../TKL/plan/04): ifutil
gained set_static6 and set_dhcp6 (inet6 stanza written or restored, inet
stanza untouched, IPv4 refused in IPv6 fields with a clear message, IPv4
nameservers filtered out, header rule kept), the networking menu gained a
Static IPv6 form, IPv6-only interfaces are no longer shown as "not
configured". 175 tests, ifutil.py at 100 percent, threshold raised to 100.
Checked by hand against a scratch interfaces file and with ifquery on the
build host. Left for a follow-up: IPv6 in services.txt and the usage block.

## keel diff merged (2026-09-26, PR #4), with one defect found in review

`keel diff` compares the declared spec with the observed machine through the
same probes as inspect, text or JSON, exit 14 on drift, 13 when only unknown
fields remain, no writes. 389 tests, 100 percent. Defect found while trying
the inspect to diff round trip here: diff refused the spec inspect had just
written, because secret placeholders point at files that do not exist yet and
validation checks them, although diff never compares secrets. Fix in
progress on branch fix/diff-secret-files (validate gains
check_secret_files; diff uses it; spec validate gains --no-secret-files).

## confconsole: IPv6 first on the usage screen (2026-09-26, PR #4)

`$ipaddr6` placeholder, brackets in URLs, IPv6 block before the IPv4 block in
conf/services.txt, adapter list shows IPv6 then IPv4. Rendered on the build
host: Web, web shell, Webmin and SSH lines all on the global IPv6 address.
212 tests, ifutil at 100. Appliance repositories keep their own services.txt
and adopt the placeholder as they are onboarded.

Day summary, 2026-09-26: organization complete (26 repositories), 10 of 11
infrastructure repositories gated and protected, M0 gates passed, keel at
404 tests with spec, verify, pull, assemble, inspect and diff, confconsole
with static IPv6 and IPv6-first display, site published, key generated
(subkey rotation pending), VM for releases requested.

## inithooks: IP6_* preseed keys merged (2026-09-26, PR #6)

IP6_CONFIG (dhcp default, static, manual), IP6_ADDRESS with prefix, IP6_GW,
IP6_DNS1, IP6_DNS2, validated in bash in lib/ipconfig.sh (IPv4 refused in
IPv6 fields). A preseed with only IP_* keys produces byte-identical output
to before, checked by hand and by a regression test. 105 bats tests, lib at
72/72 lines under kcov. Next: keel's spec render must emit these keys from
the network section so the spec drives static IPv6 end to end.

## Static IPv6 end to end (2026-09-26, keel PR #6)

`keel spec render` emits IP6_CONFIG, IP6_ADDRESS, IP6_GW, IP6_DNS1/2 from
the network section (IPv4 nameservers never reach IP6_*); the inithooks hook
writes the inet6 static stanza; inspect reads it back; diff reports no drift.
413 tests, 100 percent. The 19.1 minimum of ../TKL/plan/04 is implemented in
the three repositories. Critical path now: the project APT repository, so
appliance builds pull the project's inithooks and confconsole packages; it
needs the rotated signing subkey and the releases host. Tooling being
prepared in advance, unsigned and unpublished.

## APT repository tooling ready, unpublished (2026-09-26)

Local repository repos/apt (12 commits, not pushed): reprepro configuration
for `trixie` (signed with the project key) and `trixie-staging` (unsigned,
documented as never for appliances), build-package (builds on the build
host, refuses packages without a `+keel1` changelog entry), publish (refuses
without the signing subkey), verify-repo (IPv6, signature, sha256), pin-file
(`release o=Keel Linux`, priority 1001), 57 bats tests at 100 percent under
kcov, CNAME apt.keellinux.org for Pages. fab_1.1.1+keel1_all.deb built into
/srv/keel-apt/incoming on the build host; inithooks (2.3.6) and confconsole
(2.2.3) stopped for lack of a +keel1 changelog, being added by pull request.
The repository holds the public key, so it is pushed together with the
public key after the subkey rotation (decision 0005 note).

## Packaging: inithooks and confconsole versioned (2026-09-26)

inithooks PR #7 (2.3.6+keel1) and confconsole PR #5 (2.2.3+keel1) merged;
upstream generates its changelog at build time with verseek from git tags,
the fork now commits it. Built on the build host into /srv/keel-apt/incoming:
fab_1.1.1+keel1_all.deb, inithooks_2.3.6+keel1_all.deb (47 KB, with lib/,
00declarative and bin/declarative.py), confconsole_2.2.3+keel1_all.deb
(277 KB, with set_static6). keel is a native package (0.1.0) and the build
script's +keelN rule is being taught to tell native from rebuilt packages.

## Four project packages built (2026-09-26)

build-package now tells native packages (Source keel*, no upstream remote,
no debian/watch) from rebuilt ones (+keelN required); 67 bats tests, 100
percent. /srv/keel-apt/incoming on the build host: fab 1.1.1+keel1,
inithooks 2.3.6+keel1, confconsole 2.2.3+keel1, keel 0.1.0. Publication
waits for the rotated signing subkey; the tooling repository is pushed with
the public key at that moment.

## confconsole: Instance menu merged (2026-09-26, PR #6)

Four entries (View spec, Apply spec, Show drift, Export spec), 79 lines of
dialog code in total, all logic in keelcli.py (argv lists, exit code
messages, diff table renderer), measured at 100 percent with ifutil; 279
tests. Without the keel package installed every entry shows one clear
message. debian/control now Suggests keel. On the build host the drift path
rendered the table and the hostname change produced the drift line.

## Temporary IPv6 mirror on the build host (2026-09-26)

Layers, staging APT and the future pve index served from the build host on
port 8080 over IPv6, marked as unsigned internal staging, so keel pull over
HTTP and the forum evaluation do not wait for the releases VM. Documented in
docs/build-host.md with the reason it is temporary.

## keel pull over IPv6 HTTP, and a defect (2026-09-26)

From the agent host: `keel pull lamp` from the build host mirror fetched core
and lamp (406 MB) in 4.3 s into a content-addressed cache. `keel verify` on
that cache reported every layer invalid: pull names files `<layer>-<sha>`,
verify required `<layer>`; each command had been tested only against its own
output. Fix in progress on branch fix/verify-cache-names (one naming rule
shared by verify, pull and assemble; pull then verify becomes a test).

## bt-aplinfo and keel-core onboarding (2026-09-26)

buildtasks PR #3: `bt-aplinfo` writes the Proxmox appliance index from
assembled templates (records in the exact TurnKey field order, gzip -n,
optional detached signature with a clear warning when unsigned); 18 test
sections, kcov 100 on the new files; verified in pve-storage that Proxmox
accepts .tar.zst templates (VZTMPL_EXT_RE_1), so no .tar.gz switch.
keel-core PR #1 merged: LICENSE, README lineage, COVERAGE.md, appliance
workflow (skips until KEEL_LXC_RUNNER is true), boot-test skeleton with 26
bats tests at 100 percent, services.txt IPv6 first; recipe untouched;
master protected with the coverage check. One incident: two agents shared
the buildtasks checkout and one's commits landed on the other's branch;
sorted out by resetting the unpushed branch to its own commit and merging
the rebuilt PR; future agents work in worktrees only.

## Public services VM and names (2026-09-26)

VM provisioned by the cluster: 2804:710:d0:5::13, Debian 13, 6 vCPU, 7 GB,
99 GB, user popsolutions with sudo. Names follow the TurnKey pattern
(archive, mirror, releases, apex for the forum, www for the site), decision
0005 addendum; releases.keellinux.org created but not yet resolving from
here. Provisioning in progress: nginx per name, ACME over IPv6, layers
synced to mirror, site checkout on www, placeholder at the apex, GitHub
Actions runner with label keel-lxc. apt tooling renamed to archive.

## keel apply --system merged (2026-09-26, PR #8)

`spec apply --system` converges users (create, shell, groups,
authorized_keys 0600), timezone and locale, idempotently, with `--dry-run`
and `--root`; exit 15 needs root, 16 failed; passwords untouched by design.
Round trip inspect, apply, diff as a test. 490 tests, 100 percent. Dry run
on a scratch root here: 6 changes planned, nothing written. On the build
host the real run created the user and keys, set timezone and locale, and a
second run changed nothing.

Naming, final (2026-09-26): keellinux.org and www.keellinux.org serve the
institutional site; forum.keellinux.org (created in the zone) is the forum;
archive, mirror, releases as in the TurnKey pattern.

## Public services VM provisioned (2026-09-26)

keellinux.org (2804:710:d0:5::13): nginx per name, one Let's Encrypt
certificate for the six names (HTTP-01 over IPv6, valid to 2026-12-25,
daily renewal timer), nftables 22/80/443, unattended upgrades. apex and www
serve the site checkout (15 minute pull timer); forum serves a placeholder
with the reverse-proxy block ready; archive and releases hold only a README
until the key rotation; mirror serves core, lamp and nodejs-nginx layers
(530 MB, sha256 verified) with the staging header. Runner keel-lxc-1 online
with label keel-lxc, KEEL_LXC_RUNNER=true; it has no fab, so the appliance
workflow must fetch layers from mirror instead of building. Everything is
written by /usr/local/sbin/keel-provision on the VM. Found: the two public
IPv4 addresses do not forward 80/443 to the VM, so service is IPv6-only
until the cluster forwards them. Docs: docs/releases-host.md.

## The forum is up (2026-09-26): https://forum.keellinux.org

First real Keel appliance: NodeBB 4.10.3 on the nodejs-nginx stack on core,
three layers built by bt-layer (326 + 149 + 165 MB), assembled with keel
assemble, booted in LXC on the build host with a global IPv6 address, first
boot from an instance spec through keel spec apply and the inithooks runner,
reverse-proxied by the public VM with TLS. Findings recorded in
docs/forum-build-2026-09-26.md: the core layer still carries upstream
inithooks and confconsole (rebuild in progress), and keel diff exposed four
spec vocabulary issues to fix.

## The layer builder no longer publishes a broken build (2026-09-26)

buildtasks PR #4. The forum appliance exposed it: its layer was published
from a build that had failed, so the container came out with confconsole
unpacked but unconfigured, which is why the Instance menu was missing from
the image although it is on confconsole master. Two holes: `make ... | tee
|| true` discarded the status under pipefail, and the only remaining guard
was the stamp, which says nothing about the state of the packages inside.
Now the status is fatal and `layer_audit_packages` reads the rootfs's own
dpkg status and refuses any package that is not installed. Proved against
the real layers: the nodebb rootfs is refused naming confconsole, core is
clean. The coverage gate caught my first version at 97.96 against the 99
threshold, which is the gate doing its job; the audit paths are covered now.

Correction to the record: the Instance menu was written and merged
(confconsole PR #6, plugins.d/Instance and keelcli.py on master); the
appliance image predates that merge. A rebuilt nodebb layer will carry it.

## The migration path exists and is proved (2026-09-26)

New repository keel-linux/keel-transition, public, gated (`tests / coverage`
required, 98 bats tests, kcov 100 percent of 332 lines). Two packages:
`keel-archive-keyring` 0.1.0, which ships the project public key and whose
build fails if the fingerprint is not AD0964BE..., and `keel-transition`
0.1.0, which surveys, applies and rolls back, and never touches packages.

Proved on `tkl-core-bench`, a container built from the stock TurnKey Core
19.0 ISO (hash and signature verified), now stopped on the build host:

1. Survey wrote the instance spec and a report, 14 fields inferred, 5 not,
   `/etc/apt` unchanged.
2. `--apply` refused because archive.keellinux.org has no signed Release
   today, exit 4, nothing changed. With `--force-unsigned` against the
   staging tree, apt showed the project packages at priority 1001 over
   TurnKey's 999.
3. `--rollback` restored `/etc/apt` byte for byte, and is idempotent.

Finding that changes the design: a stock 19.0 has no `turnkey.list`. Its
TurnKey entries sit in deb822 files shared with Debian, so disabling them by
renaming would disable Debian too. The tool names those files in its report
and relies on the pin instead, and still renames a `turnkey.list` where one
exists.

## The first boot reads the description again (2026-09-26)

inithooks PR #8. The forum build left a defect that made every declarative
promise unreliable: the description is written to `/etc/keel/instance.yaml`,
which the tooling writes and the operator edits, and `00declarative` read
`/etc/inithooks.yaml` and nothing else. The hook found no file, exited 0 as
designed, and the instance came up from an empty conf. Hostname, network and
secrets were ignored on a boot that reported success.

Both paths carry the same document and the same schema version, so the fix
is a search, not a rename: `INITHOOKS_DECL` names a file outright when set,
otherwise the first of `/etc/keel/instance.yaml` and `/etc/inithooks.yaml`
that exists is read, and when both exist the first wins and the other is
named in a warning. `declarative.py --which` prints the path that would be
read, which is how the hook asks, so the order lives in one place and is
tested there. `default/inithooks` no longer sets `INITHOOKS_DECL`, which
would have won over the search on every machine. A reader that cannot run
leaves the boot alone with a warning instead of aborting it.

`DECL_PATHS` is built from `DECL_DEFAULT`, so the upstream form of the patch
keeps the second path alone and everything else applies unmodified.

Measured: 169 tests, declarative library 100 percent, CLI 99, total 99 with
branches against a gate of 95. Packaged as 2.3.6+keel2. Still to prove on a
machine: a rebuilt core layer with +keel2 and an appliance whose description
sits at the instance path, with `keel diff` reporting the declared values.

## The handbook is in git (2026-09-26)

This tree was the largest single point of failure in the project: the brief,
the status log, the decisions and the whole operational record existed in one
directory on one workstation, with no history and no copy. It is now
`Keel-Linux/handbook`, private, because it records host addresses, the sudo
policy of the CI runner and the recovery procedures. README.md says which
documents are promoted to the public site.

## The spec vocabulary says what it means (2026-09-26)

The first real appliance boot left four drift findings (5 same, 4 drift, 1
unknown, 6 not declared, 3 not compared, exit 14 on `forum2`). All four were
right about the file and wrong about the machine: the appliance was doing
what the description asked and the vocabulary could not say so. A drift
report that cries wolf teaches the operator to ignore it, so they are
defects in the contract, not cosmetics. Fixed in keel PRs 13, 14, 15 and 16,
with the three part justification for each in docs/decisions/0009.

What the vocabulary now says:

- **`network.interfaces.<name>.ipv6.method`** keeps both `auto` and `dhcp`,
  and they mean different things: an address formed from a router
  advertisement, an address from a DHCPv6 lease. ifupdown writes `inet6
  dhcp` for both, so the file settles nothing and inspect asks the machine: a
  lease file under `/var/lib/dhcpcd` or `/var/lib/dhcp` means `dhcp`, a
  global address marked `mngtmpaddr` means `auto`, neither is reported as not
  inferred with everything that was checked. `ip -6 addr show` runs on the
  live root only; lease files are read under `--root` too.
- **`tls.acme`** may declare `challenge` and `domains` while `enabled` is
  false, and diff does not compare them: it compares the switch and nothing
  else it governs. That is what lets an operator prepare a certificate
  configuration and turn it on later as a one word change. The switch itself
  is still compared, so ACME running behind the spec's back is drift.
  `enabled` is now validated as a boolean, because `"false"` as a string is
  truthy. The rule is a table, not a special case.
- **`security.updates` is now `security.updates_at_first_boot`**, values
  unchanged. It controls whether `95secupdates` installs the pending security
  updates during the first boot, and nothing else; the appliance keeps its
  updates current through cron-apt whichever value was set. diff does not
  compare it, for the same reason `app` and `preseed` are not compared: the
  machine keeps no record of the value. inspect still writes one, from the
  conf while it is there and otherwise from the appliance's update posture,
  saying which. The old name still loads with a warning naming the new one,
  so specs already on disk keep working (`keel.spec.compat`, one table).
- **`instance.fqdn`** is written, not only read: `keel spec apply --system`
  puts the entry in `/etc/hosts` that no upstream hook writes, at the
  declared static IPv6 address when there is one and `127.0.1.1` otherwise,
  replacing the `127.0.1.1 <short name>` line 09hostname leaves rather than
  appending after it. Whether there is anything to write is decided by the
  same reader inspect uses, so what apply writes is what diff calls same.
  Without `--system`, apply warns that the entry was not written.

Proved on `forum2`, the container that produced the findings, with the
library of the four pull requests installed: 6 same, 0 drift, 1 unknown, 5
not declared, 6 not compared, exit 13 straight after the install, then 7
same, 0 drift, 0 unknown, exit 0 after `keel spec apply --system` wrote
`/etc/hosts` and `hostname -f` answered `forum2.keellinux.org`. The second
apply changed nothing. `eth1`, which has no address and no lease, is now
reported as not inferred instead of as `dhcp`, which is the "no evidence"
case working as designed. Coverage 100 percent of lines and branches against
the committed gate of 95.

Two hand-offs, both in the inithooks repository and both in decision 0009:
the first boot chain still does not call `keel spec apply --system`, so the
`/etc/hosts` entry is not written at first boot yet, and the hook that calls
it must run after `09hostname`; and `libinithooks/declarative.py` is a second
implementation of this vocabulary that knows none of these four changes.

## Two more holes in the first boot, closed (2026-09-26)

inithooks PR #9 and PR #10, both found by pulling on the thread the forum
build left.

**The runner never gave the hooks the path of the conf file.** `run` exported
`INITHOOKS_CONF` inside the test that sources it, so the variable reached a
hook only when the file already existed. `29preseed`, the hook whose whole
job is to create that file on a headless machine, ran `cat>$INITHOOKS_CONF`
with an empty target, died with an ambiguous redirect and was logged as
failed on every headless first boot. That is the `29preseed` exit 1 the forum
log showed, and it is an upstream defect, recorded as issue H in the TurnKey
plan with a fix branch. `tests/test-run.bats` reproduces it with the real
overlay hook: three of its seven tests fail without the one line.

**The two readers of the instance description disagreed about the
vocabulary.** The tooling renamed `security.updates` to
`security.updates_at_first_boot` today; the hook library rejects an unknown
key under `security`, so a description written for the current vocabulary
would have been valid to the half that writes it and invalid to the half that
boots from it, leaving the instance with nothing declared. The rename is now
in both, the old name still loads with one warning naming its replacement,
and `tests/test_vocabulary.py` freezes the vocabulary and, with `KEEL_SRC`
pointing at the tooling, runs both readers over one document and compares
their rename tables. The duplication stays on purpose, since inithooks must
carry no dependency on us; the test is what keeps the copies honest.

Packaged as 2.3.6+keel3 and +keel4. Coverage: shell 112 bats, lowest file
98.44, total 99.55 against a gate of 98; Python 185 tests plus 3 skipped,
library 100, CLI 99, total 99 against a gate of 95.

## The TurnKey notes are in git too (2026-09-26)

`marcos-mendez/tkl-notes`, private: the brief, the roadmap, the eight plan
files, the defect reports with their fix branches and the draft issues. Same
reason as the handbook. Each defect in plan/02 was reproduced on a real 19.0,
which is work that no amount of reading the code gives back. Working clones
and build output stay untracked, and two headings in the brief were reworded
to name the work rather than the tool that read it.

## Every active repository now has a gate (2026-09-26)

An audit of the organization found twenty-six repositories, thirteen gated and
thirteen not. Eleven of the thirteen are deferred by decision: the eight
appliance forks wait for their layers, and the tklbam family is last by
decision 0002. The other two were the ones that mattered.

**The site had no check at all**, and nothing builds it: what is in the
repository is what the browser gets, so a link that resolved to nothing or an
asset that had been removed went straight to the public page. It is the most
visible repository we have. `tools/sitecheck.py` now does what a build step
would have done: internal links resolve, fragments name ids that exist
including on another page, referenced assets exist and every asset is
referenced (counting the social card of the og:image and twitter:image tags),
external links are https, and each page has a language, a title and one h1.
Two real findings came out of the first run: the dark and one colour marks
were served and referenced by nothing, so the guidelines page now has a
section for the mark offering all four variants with the rules for using them.
37 tests, 99 percent of the checker, `python / coverage` required on main.

**The workflow repository had no check and no protection**, while holding the
four reusable workflows every other repository calls at `@main`: a mistake
there breaks every gate at once and no caller can catch it. actionlint now
runs on it, pinned by version and sha256 the way test-shell pins kcov, with
shellcheck over every run block and no tolerance for informational findings.
Four real findings, fixed in the same change, one of them in the linting
workflow itself, which is the gate catching the commit that introduced it.
`actionlint` required on main.

The last two repositories have no coverage number, and the honest equivalent
of the coverage gate is a check of what they actually are. The guideline is
that every repository has a required check, not that every repository reports
a percentage.

## Today's fixes are packaged, and the archive is in git (2026-09-26)

The staging archive carried `+keel1` of inithooks and confconsole, so nothing
merged today could reach a machine. Built on the build host and published to
`trixie-staging`, which is unsigned and which no appliance may use until the
key rotation:

| Package | Version | What it carries |
| --- | --- | --- |
| inithooks | 2.3.6+keel4 | the instance description path, the conf path export, the vocabulary parity |
| confconsole | 2.2.3+keel2 | the Instance menu, the mark above the usage screen |
| keel-transition | 0.1.0 | the migration path, built earlier and waiting in incoming |
| keel-archive-keyring | 0.1.0 | the project public key |

confconsole needed a package entry of its own: the Instance menu and the mark
were merged with no changelog bump, so the newest installable confconsole was
`+keel1` and neither reached the forum image. That is the whole reason the menu
looked unwritten. `keel` moves from Suggests to Recommends there, since the
menu reports its absence rather than failing.

**The publication failed on its last step and taught us something.** reprepro
included the packages, exported the indices, and then the commit in the
published tree failed: root on the build host has no git identity. The archive
was correct and the record of it was not, which is the worst place to stop.
Fixed in the archive repository: the publication now passes its own name and
address, overridable through the environment, with two tests, one of which
points git at an empty global and system config. The harness had always
configured an identity, the way a workstation has one, which is why no test
caught it.

**The archive repository had no remote at all.** It holds the reprepro
configuration, the publication, release, mirror and self check tooling, and it
doubles as the Pages checkout for archive.keellinux.org, so the state of what
the archive served lives in it. It is now `Keel-Linux/apt`, private, with the
build host's published state and the workstation's tooling merged into one
history, and gated at 99. It becomes public with the key rotation, as decision
0005 says.

## The gate that measures whether a change can be installed (2026-09-26)

The confconsole lesson of today deserved a check, not just a fix. The Instance
menu and the console mark were merged, the coverage gate was green, and the
newest installable confconsole stayed at the previous version, so neither
change reached an appliance and the image was read as evidence that the menu
had never been written. A coverage gate measures the code. Nothing measured
whether the code could be installed.

`require-changelog.yml` in the organization's workflow repository refuses a
pull request that changes a file the package ships without a changelog entry
whose version is greater. Tests, documentation and CI ship nothing and are
exempt. The rule is `bin/require-changelog`, a script with thirteen bats cases
at 100 percent of its lines, rather than shell inside a workflow: the entry
rewritten at the same version, the version that goes backwards, the changelog
the pull request itself adds, a caller with its own path and exempt
expression, a repository with no changelog, and the three ways the arguments
can be wrong.

It is required as `package / changelog` on the four repositories that produce
packages: confconsole, inithooks, keel and keel-transition. The workflow
repository gained a `tests / coverage` gate of its own for the tools it lends
the others, beside `actionlint`.

Where protection is not possible: a private repository cannot require a check
on this plan, so `apt` and `handbook` run their gates on every pull request
without being able to enforce them. `apt` becomes public with the key
rotation.

## The first boot writes the name it declares (2026-09-26)

`keel spec apply --system` converged `instance.fqdn`, `users` and `locale`,
and no boot ever called it, so a booted appliance still drifted from its own
description on the fully qualified name. That was the open hand-off of
decision 0009. It is closed: keel PRs 17, 18, 19, 20, 22 and 23, keel 0.2.1.

**The shape: a flag, `keel spec apply --system-only`.** The two phases run at
two moments of a boot, the conf before every hook and the system phase after
`09hostname`, so each needs its own way to be asked for. `--system-only`
runs the second and nothing else: the conf is neither read nor written and no
secret is resolved. That last part is the point of the flag, not a side
effect. Phase 1 resolves `secrets`, and a `generate: true` secret gets a
fresh value each time it is resolved, so a boot that ran phase 1 at hook 00
and again at hook 10 would hand the appliance a root password generated after
`30rootpass` had already set and shown the first one, and nobody would know
it. A flag rather than a subcommand because it selects which phases one run
of `apply` carries out, with the same spec, `--root` and `--dry-run`: a
subcommand would give one code path two names and confconsole two call sites
for one converge. It is mutually exclusive with `--system`, so asking for
both is a usage error and not a precedence rule to remember. On a machine
whose conf phase never ran it converges the same fields and exits the same
way, because its inputs are the spec and the machine, and it says on its
first line that the conf was not read or written: the run cannot tell a conf
that was never written from one `98finalize` blanked after a good boot, so it
claims neither.

**The hook: `firstboot.d/10keel-system`, shipped by the keel package.** The
package that owns the `keel` command owns the hook that runs it, so inithooks
keeps no dependency on keel and an image without keel has no hook there
(`debian/keel.install`). Position 10 is the only one that works: earlier and
the `sed` in `09hostname` edits or loses the entry, later and the certificate
at 15 and the fence at 29 and 30 are made on a name the appliance does not
carry. It is a no-op with exit 0 under `_TURNKEY_INIT`, with no description
(`INITHOOKS_DECL`, then `/etc/keel/instance.yaml`, then
`/etc/inithooks.yaml`, the order `00declarative` searches), and when the
description declares nothing the phase converges. It logs every line through
the inithooks log as the other hooks do, and exits 0 whatever `keel`
returned, with the failure and its code in the log: an appliance that cannot
converge one field must still finish booting, and the drift is then visible
in `keel diff`.

**What `keel diff` reports for a converged field: the ordinary verdicts.**
`instance.fqdn` stays compared and is never added to the not compared table.
Exit 0 after a boot is earned by writing the field, not by excusing it from
the comparison, and the comparison is the only signal that the converge
happened: `not compared` would read the same on an appliance that applied its
description, on an image too old to carry the hook, and on a machine somebody
edited afterwards. Where there is no trace the field is `unknown` and the
reason now names the command that writes it.

**Two defects found while proving it, both about `/etc/hosts`.** They are the
decision 0009 class again, a report saying all is well while the machine says
otherwise.

1. With a static IPv6 address declared, the phase wrote the entry at that
   address and left the `127.0.1.1 <short name>` line. A resolver answers
   from the first line that carries the name, so `hostname -f` answered the
   short name. A line that names the host and nothing else, without a fully
   qualified name, is now replaced wherever it stands. Debian's convention
   agrees: `127.0.1.1` is for a machine whose address is not permanent.
2. The reader walked past that short line and reported the name from a later
   line, so `inspect` reported a name the machine did not answer, `diff`
   called it `same`, and `apply` called the file settled and converged
   nothing. `fqdn_in_hosts` now stops at the first line that names the host,
   the way a resolver does, and the settled test asks whether the file the
   write would produce is the file that is there, because an entry can be
   present and shadowed.

A line that names the host beside another name (`127.0.0.1 localhost blog`)
is still kept, since rewriting a line that belongs to another name is not
this phase's business, and the plan now says on every run that such a line
answers first and has to be edited by hand.

**Measured:** 549 tests, 100 percent of lines and branches against the
committed gate of 95, plus 14 bats tests for the hook. The hook is shell, so
`tests/hook.bats` replaces `keel` with a script on `PATH` that records its
arguments; `tests/test_hook_bats.py` runs that suite from pytest so the
repository keeps one required check and a broken hook fails the same gate as
a broken module (`bats` and `shellcheck` are installed by the workflow, and
the test fails rather than skips in CI).

**Proved on `hooktest`**, a container built for this and destroyed
afterwards, from the published `core` layer
(`https://mirror.keellinux.org/layers`, 326,418,793 bytes, `keel pull` plus
`keel assemble`, 18 s), adapted the way `forum2` was, with
`inithooks 2.3.6+keel4` and `keel 0.2.0` built from the merged master of each
repository and installed as packages. The description declared
`hooktest.keellinux.org` with `managed_by: host` and `ipv6.method: auto`.
Nothing was applied by hand: `lxc-start`, then `/usr/lib/inithooks/run`.

| | before the boot | after |
| --- | --- | --- |
| `/etc/hostname` | `core` | `hooktest` |
| `/etc/hosts` | `127.0.1.1 core` | `127.0.1.1 hooktest.keellinux.org hooktest` |
| `hostname -f` | fails | `hooktest.keellinux.org` |
| `keel diff` | 5 same, 1 drift, 1 unknown, exit 14 | 7 same, 0 drift, 0 unknown, 5 not declared, 3 not compared, exit 0 |

The hook's own lines, from `/var/log/inithooks.log`:

```
INFO: [00declarative] /etc/keel/instance.yaml applied to /etc/inithooks.conf
INFO: [10keel-system] apply --system-only: /etc/inithooks.conf not read or written
INFO: [10keel-system] instance.fqdn: write /etc/hosts with '127.0.1.1 hooktest.keellinux.org hooktest' (mode 0644): done
INFO: [10keel-system] apply --system-only: 1 change(s), 0 failed
```

The runner ran the chain twice on this container, which proved idempotence on
a real machine for free: the second pass reported `unchanged (/etc/hosts maps
hooktest to hooktest.keellinux.org)` and `0 change(s), 0 failed`, after
`98finalize` had blanked the conf, which is the case the `--system-only`
notice is worded for.

Both defects were proved on the same container. With the shadowed file in
place `hostname -f` answered `hooktest`, `keel diff` reported the field
`unknown` and named the remedy, and one `apply --system-only` turned the file
into `127.0.0.1 localhost` plus `2001:db8:1::10 hooktest.keellinux.org
hooktest`, after which `hostname -f` answered the fully qualified name and a
second run changed nothing.

**Notes for the next container build:** `rm -rf` of a rootfs that has booted
fails on `/var/spool/postfix/dev/{random,urandom}`, which postfix's chroot
makes immutable; `chattr -i` first. `fab-chroot` needs `TERM` in the
environment and dies with a `KeyError` without it, which matters over `ssh`
without a tty. A conffile the container patch edited (`/etc/default/inithooks`,
`REDIRECT_OUTPUT=true`) makes `dpkg -i` of the inithooks package stop at the
prompt; `--force-confold` keeps the container's version, which is the right
one, and the new search order needs no `INITHOOKS_DECL` line.

**Left open:** the appliance layers still carry keel 0.1.0 and upstream
inithooks, so the chain reaches an appliance only when `core` is rebuilt with
`keel 0.2.1` and `inithooks 2.3.6+keel4`; and
`inithooks/libinithooks/declarative.py` is still a second implementation of
the spec vocabulary (decision 0009).

## A recipe that existed only on the build host (2026-09-26)

Rebuilding the forum chain with tonight's packages failed on its second layer:

    ERROR [layer-lib]: SOURCE_DATE_EPOCH not set and no git history in
    /turnkey/fab-keel/products/nodejs-nginx
    FATAL [bt-layer]: no usable SOURCE_DATE_EPOCH

`core` rebuilt because its recipe is a checkout of keel-core. The stack layer
between core and the forum was a plain directory on the build host: three
files, no history, no copy anywhere, and therefore no deterministic date to
build with. The reproducible build work assumes the recipe's own history
supplies that date, so a recipe that is not a repository cannot be built
reproducibly and cannot be rebuilt by anyone else.

It is now `Keel-Linux/keel-nodejs-nginx`, public, with its appliance gate
wired from the start, and the build host's directory is a checkout of it.

The nodebb recipe on the host was worse than missing: it was stale. It
predated the conffile fix that PR 1 of keel-nodebb merged, which is the fix
for the failed build that produced the broken layer in the first place. The
host now tracks the repository, and both directories are checkouts rather than
copies.

Mistake worth recording: to let git read a directory owned by another user I
ran `chown -R` on it, and that walked into the mounted deck of a previous
build before I stopped it. The published layer was not touched, because an
overlay sends writes to its upper directory and never to the lower one, and
the deck itself is discarded by the next build. The right remedy was
`git config --global --add safe.directory`, which touches no file, and that is
what is in place.

## The build host was running yesterday's build tooling (2026-09-26)

`/turnkey/buildtasks-keel`, the checkout `keel-release` calls, sits two merges
behind: it has neither the make status capture nor `layer_audit_packages` of
buildtasks PR 4, nor the signing identity fix of PR 5. So the rebuild running
tonight is driven by exactly the bt-layer that published a broken layer this
afternoon, and it carries one local commit that the fork already has under
another hash.

It is being left alone while a build is in progress, because a running bash
script is read as it executes. Two consequences, both handled:

- Nothing from this rebuild is published until the layers are audited by hand
  against what `layer_audit_packages` would have refused: a dpkg status with a
  package that is not installed, and the build time `systemctl` and `service`
  shims that a finished layer must not carry. The script is `/root/audit-
  layers.sh` on the host.
- The checkout is reset to `origin/19.x` as soon as the build ends, so the
  next release runs the audited builder. The local commit is a duplicate of
  b3d6232 on the branch, so nothing is lost.

The lesson is the same one as the recipes: what runs on the build host has to
be a checkout that someone keeps current, or it quietly becomes a fork of its
own.

## A build that installs yesterday's packages now fails (2026-09-27)

The forum chain rebuilt late on the 26th carried inithooks 2.3.6+keel1,
confconsole 2.2.3+keel1 and keel 0.1.0, hours after 2.3.6+keel4, 2.2.3+keel2
and 0.2.1 had been published to the staging archive. Every step of that build
succeeded, which is the part worth fixing.

**Why it passed.** `bt-layer` runs `make clean` and ignores its status. That
clean failed:

    deck -D build/root.patched
    rmdir: failed to remove '.../build/root.patched': Device or resource busy
    make: *** [product.mk:270: clean] Error 1

`root.patched` was mounted twice, so the `rmdir` inside `deck -D` failed and
make stopped before `rm -rf $(STAMPS_DIR)`. The stamps of `bootstrap`,
`root.spec` and `root.build` survived from 16:57, only `root.patched` was
rebuilt, and the archive the chroot read was the copy `bootstrap/post` had
made that morning. The recipe's own guard was `grep -c '+keel1$'`, a literal
that the stale packages satisfied exactly. Two independent defects that happen
to cancel out into a green build.

**What the recipe asserts now** (keel-nodebb pull request 7, merge ffb23e2):

- `bin/keel-archive-check` compares the package index copied into a build tree
  with the index of the live archive and stops the build when they differ. The
  Makefile calls it in `bootstrap/post`, where the copy is made, and again in
  `root.patched/pre`, which runs on every build and therefore catches a
  bootstrap that this build did not make. A stamped bootstrap can no longer
  smuggle an old archive into a rebuild; it fails loudly instead.
- `conf.d/zz-project-packages`, the new last conf script, replaces the
  literal. For each of inithooks, confconsole and keel it checks that the
  archive offers exactly one version, that apt's candidate is that version,
  that the version is served by `file:/srv/keel-apt/repo` rather than an
  upstream source, and that the installed package is that candidate with dpkg
  status `install ok installed`. It then removes the build time package
  source, which `conf.d/main` used to do. No version is written down anywhere,
  so a rebuild made after a publication either carries the new versions or
  fails.

Both scripts run for real in the tests against scratch trees, with `dpkg`,
`dpkg-query` and `apt-cache` as PATH stubs reading fixtures: 21 new tests,
both files at 100 percent under kcov, and both added to the measured set.
`tests / coverage` green at threshold 95.

keel-core was checked for the same pattern and does not have it: its plan
lists no project package, its `conf.d/main` is the upstream no-op and nothing
in it copies an archive. Its layer carries the upstream inithooks 2.3.6 and
confconsole 2.2.3, and the forum layer upgrades them. So there was nothing to
change there and no second pull request.

**The build host.** `/turnkey/buildtasks-keel` is reset to `origin/19.x`, so
`layer_audit_packages` and the make status capture of PR 4 and the signing
identity fix of PR 5 are now what builds run. The one local commit it carried
was **not** a duplicate of anything on the branch, and discarding it cost a
rebuild; that is the next section. The three product directories are checkouts
and were updated before the rebuild: `core` to
keel-core master 53d9fb5 (it had been sitting on the upstream 24c82ee, so the
core layer gained the keel banner overlay), `nodejs-nginx` to 648d6b6 and
`nodebb` to ffb23e2. `build/` stays out of git through `.git/info/exclude`,
and `.gitignore` in core.

The three stale build directories were removed before rebuilding, which is
the state `make clean` could not reach: every mount under
`/turnkey/fab-keel/products/*/build` was unmounted lazily first, then the
trees deleted. No `chown -R` anywhere near them.

**The rebuild**, `bin/keel-release --force --rebuild nodebb`, 00:34 to 00:59
UTC. The two checks fired and passed in the nodebb build log, and so did the
new conf script:

    [archive-check bootstrap] .../build/bootstrap/srv/keel-apt/repo/... is the archive at /srv/keel-apt/repo/...
    [archive-check root.patched] .../build/root.patched/srv/keel-apt/repo/... is the archive at /srv/keel-apt/repo/...
    inithooks 2.3.6+keel4, the candidate of the project archive
    confconsole 2.2.3+keel2, the candidate of the project archive
    keel 0.2.1, the candidate of the project archive

`/root/audit-layers.sh /mnt/builds/layers core nodejs-nginx nodebb` exits 0:
every package installed in all three, no `/usr/local/bin/systemctl` or
`service` shim left behind, and the nodebb rootfs carries inithooks
2.3.6+keel4, confconsole 2.2.3+keel2 and keel 0.2.1. core and nodejs-nginx
carry the upstream inithooks 2.3.6 and confconsole 2.2.3 and no keel, as their
recipes intend.

| Layer | sha256 | Bytes |
| --- | --- | --- |
| core | `b457aaac8b8be6f1d7c9584a27d60d211c60dc5c78c101b384f43c3e3778f025` | 326,426,823 |
| nodejs-nginx | `f588cb159c9732ffd0b50568ca0beccd9ae1f23dfe6fb805b343fa90fdf47785` | 148,868,412 |
| nodebb | `310147d9e32d0f446fc913433b36402f301988fc3a29809d53dbd6792aa9fd6d` | 166,185,619 |

**Published** with `bin/keel-publish-mirror --unsigned-staging 2026-09-27`
from a workstation, both tunnels open, exit 0. The release staged under the
27th because the build crossed midnight UTC. `keel verify` over the public
names reports 3 layers checked, 3 ok (exit 9, packages not implemented); the
archive still has no `InRelease`, which is what an unsigned archive returns.
`https://archive.keellinux.org/staging-unsigned` now offers inithooks
2.3.6+keel4, confconsole 2.2.3+keel2 and keel 0.2.1, where it had been serving
the `+keel1` set. `keel pull nodebb --source https://mirror.keellinux.org/layers`
follows the chain and fetches all three layers, 641,480,854 bytes.

One practical note for the next publication: the ControlMaster socket
`keel-publish-mirror` opens lives under `$TMPDIR`, and a long `TMPDIR` fails
with `unix_listener: path ... too long for Unix domain socket` before any
transfer starts. `TMPDIR=/run/user/$(id -u)` is short enough.

**Still open.** `make clean` failing silently is the defect that let this
happen at all, and it is in buildtasks, not in the recipe: `bt-layer` should
treat a failed clean as fatal, or remove the build directory itself, rather
than building on top of whatever the failure left. The recipe now refuses the
result, which is the safety net, not the fix.

## The commit that was only on the build host (2026-09-27)

`/turnkey/buildtasks-keel` carried one commit that was not on `origin/19.x`:
`bt-layer: run zz-ssl-ciphers when a child overlay carries the mark`. It looked
like a duplicate of `b3d6232`, and it was: of a **local branch**
`fix/layer-ssl-ciphers-overlay` in the workstation fork that had never been
pushed and had no pull request. `git branch -r --contains` would have said so
in one line. Resetting the build host threw the only running copy away.

What it fixes: `layer_child_conf` added `turnkey.d/zz-ssl-ciphers` to a child
layer only when one of the conf scripts the child runs mentioned
`ZZ_SSL_CIPHERS`, which is how the apache conf reads it. nginx keeps the mark
in an overlay, `overlays/nginx/etc/nginx/snippets/ssl.conf`, and the nodebb
layer adds no conf script over its parent, so the rebuilt layer shipped

    ssl_ciphers 'ZZ_SSL_CIPHERS';

and the first boot died where it runs `nginx -t`:

    [emerg] SSL_CTX_set_cipher_list("ZZ_SSL_CIPHERS") failed
    (SSL: error:0A0000B9:SSL routines::no cipher match)

The running `forum` container, assembled from the layer built while the local
commit was in place, has the real cipher list. That is the comparison that
proved the regression rather than a new defect.

It is now buildtasks pull request 7, merged as 1dfc12d: the scan moves into
`layer_needs_ssl_ciphers`, which checks the child's conf scripts as before and
then the overlays it applies, with two cases in `tests/layer` and the gate
green at 99 (bin/layer-lib 207 of 208, bt-layer 101 of 102). The build host
runs that merge now.

The lesson is narrow and worth keeping: a commit that exists only on a machine
is not a duplicate of a commit that exists only on a laptop. Before resetting
a checkout, ask git which *remote* refs contain the commit, not which local
ones.

## What the appliance gate found once the layer booted (2026-09-27)

With the republished chain the gate got much further than it ever had: it
pulls, verifies, assembles, boots, and the first boot runs to completion
(`98finalize`, `Inithooks run completed`). The build shims are gone, so the
`10regen-sshkeys` hang of the afternoon is fixed. It still fails, on two
defects that the hang had been hiding, both reproduced by hand on the build
host against `/mnt/builds/layers`:

1. `redis-server.service` will not start in the test container:
   `status=226/NAMESPACE`. The unit's namespace hardening needs an apparmor
   profile the boot test's LXC config does not ask for. The running `forum`
   container has `lxc.apparmor.profile = generated` and
   `lxc.apparmor.allow_nesting = 1`; the config `bt_lxc_config` writes has
   neither. Adding both to the container made redis come up. So this is the
   test harness in `tests/lib/boot-test-lib.sh`, not the layer.
2. The cipher list above, which is fixed in buildtasks now.

`15regen-sslcert` and `95secupdates` also report a non-zero exit in the
container and are not yet explained; neither stops the first boot from
finishing.

The verdict after the fix and the republication is in the release log of the
run that follows this note.

## The archive signing subkey is live (2026-09-27)

The maintainer rotated the signing subkey while this work was in flight:
`694DE5E8` is revoked with the offline primary and the signing subkey is now
`03041024F4B2C0C2F42DDDEA04906EAB77513310`, Ed25519, expiring 2028-09-26.
`AD0964BE3F09DED469A3B6B2148E951314703180` is unchanged and its secret stays
offline (`sec#`). `/srv/keel-apt/apt` on the build host carries the rotated
`keys/keel-archive-keyring.asc`, and `dists/trixie` is published and signed.

Three consequences for a release from now on:

- `keel-release` signs, so `release_sign ... || die 9` is a real failure mode.
  The subkey is passphrase protected and the agent caches the passphrase for
  ten minutes, so a release whose signing step lands more than ten minutes
  after the maintainer typed it dies at exit 9 with `Inappropriate ioctl for
  device`. That is the cache, not the key. The recovery is cheap: the layers
  are already built and match their manifests, so `bin/keel-release --force
  nodebb` without `--rebuild` reuses them and reaches the signing step in a
  few minutes. Nothing about this may be worked around, and no passphrase goes
  on a command line.
- `keel verify` stops exiting 9 for a missing signature once layers carry
  `.hash`; `release_keel_verify` already accepts 8 and 9, so the release path
  needs no change.
- With the release signed and `dists/trixie` signed, `keel-publish-mirror`
  takes the signed path and installs the APT tree at the root of
  `/srv/archive` instead of `/srv/archive/staging-unsigned`. That is what the
  tooling documents for the day a key exists, and `--unsigned-staging` becomes
  a no-op rather than a downgrade.

## The first two database layers, and the password that reached nothing (2026-09-27)

`Keel-Linux/keel-mariadb` and `Keel-Linux/keel-postgresql`, both public,
both a small recipe built as a layer on `core` (decision 0006: the
repository carries the `keel-` prefix, the layer name does not, so the
layers are `mariadb` and `postgresql`). They are the database and nothing
else. LAMP and LAPP are built on them next.

**What they leave out, and why it is written down.** Upstream's `mysql`
appliance bundles Adminer, lighttpd and php-fpm; upstream's `postgresql`
appliance adds postgis and, in its `conf.d/main`, `listen_addresses = '*'`
with `host all all 0.0.0.0/0 md5`. None of that is here. Adminer needs a
web server and which web server differs by context, lighttpd upstream and
Apache in LAMP and LAPP, so putting it in the database layer forces a
choice the layers above would undo and make again; it arrives with the web
stack, which is where upstream puts it for those products. Remote access
is the change of behaviour worth naming: on an IPv6 first, publicly
routable appliance (brief section 5.3) a database that accepts password
authentication from anywhere is not a default to inherit quietly, so both
layers listen on the loopback of both families and the PostgreSQL recipe
asserts at build time that neither of upstream's two changes is present.
An appliance with real remote clients opens the port, says who may connect
and terminates TLS. If the maintainer later wants literal parity with the
upstream `mysql` appliance, that is a different artefact built on this
layer, not this layer.

Batteries included stays: Webmin comes from `core` and answers on 12321,
and each layer adds the module for its database, `webmin-mysql` and
`webmin-postgresql`, both `2.660.turnkey0` in the TurnKey trixie archive
that `core` reads. The boot tests check the module and the panel, not only
the database.

### The defect these two exposed

`secrets.db_password` of an instance description renders to `DB_PASS` and
to nothing else. Measured on a rendered description with the current
library:

```
export HOSTNAME=mariadb
export FQDN=mariadb.example.org
export ROOT_PASS=[masked]
export DB_PASS=[masked]
export APP_DB_USER=admin
```

`MYSQL_PASS` and `PGSQL_PASS`, which `mk/turnkey/mysql.mk` and
`mk/turnkey/pgsql.mk` add to `CONF_VARS`, never appear there: they are
build time variables fab passes to the conf scripts inside the chroot,
which is where `conf/pgsql` reads `PGSQL_PASS`. So the two halves of the
defect are not the same defect.

**MariaDB: nothing read `DB_PASS`.** The only hook that calls
`bin/mysqlconf.py` is `firstboot.d/35adminer-mysqlpass`, which ships in the
**Adminer** overlay of `common` together with the account it configures,
and these layers leave Adminer out. A declared password reached nothing on
an appliance whose whole purpose is the database, and `keel diff` would
have said nothing, because the `secrets` section is never compared on
either side.

**PostgreSQL: the vocabulary was right and the layer shipped a password.**
`overlays/pgsql` `firstboot.d/35pgsqlpass` already reads `DB_PASS`. But
`conf/pgsql` opens with `set ${PGSQL_PASS:=postgres}`, so a build that
names no `PGSQL_PASS` gives the superuser of the database the password
`postgres`. For an appliance that is a bad default; for a published layer
it is worse, because a layer is fetched by name and reused, so every
appliance built on it would carry the same known superuser password and
one whose first boot hook failed would keep it. And nothing said whether
the declared password had arrived: `35pgsqlpass` reports on setting it,
not on whether the database will accept it.

### Where it is closed, and why there

In the appliance layers, on the `DB_PASS` side. Not in the renderer, and
the three parts brief section 10 asks for:

1. *Why the renderer does not work.* `MYSQL_PASS` and `PGSQL_PASS` are
   build time `CONF_VARS`. Emitting them from the renderer would write two
   more copies of a secret into a root readable file that nothing consumes.
2. *Whether it could be made to work.* Mechanically yes, but the renderer
   would have to know which database the image carries in order to choose
   between the two names. The description does not declare that and
   `inspect` only guesses it from `/etc/mysql` or `/etc/postgresql`
   (`DATABASE_DIRS`). One secret, two possible variables, decided by the
   image: appliance knowledge in the one component that has to stay
   appliance agnostic, landing on every appliance including those with no
   database.
3. *Why the layer is better.* The vocabulary is already right; both first
   boot hooks `common` ships read `DB_PASS`. What was missing is a hook on
   the MariaDB side, and only because the one that exists ships with
   Adminer. The repair is one hook in the layer that has none, the shared
   vocabulary is untouched, and an appliance with no database is unchanged:
   it ships no such hook and `DB_PASS` stays out of its conf unless the
   description declares it.

What landed: `keel-mariadb` `firstboot.d/35mysqlpass`, at the position
upstream uses, reads `DB_PASS`, hands it to the shared `bin/mysqlconf.py`
once per host of the administrative account (`localhost`, `::1`,
`127.0.0.1`, because MariaDB matches a socket connection against
`localhost` and a TCP connection against the literal address), then
connects as a client and runs a query. The account is `admin`, created by
`conf.d/main` with a hash no input produces. `keel-postgresql`
`conf.d/main` removes the build time password (`ALTER ROLE postgres
PASSWORD NULL`, then a check that `rolpassword` is null in `pg_authid`)
and `firstboot.d/36pgsqlverify` runs after `common`'s `35pgsqlpass` and
proves the password over TCP on `[::1]`. Neither layer chooses a build
time password and neither generates one: a value chosen at build time
would be identical on every appliance built from the layer, and a random
one would make the layer irreproducible (brief section 5.4).

### Measured

| Repository | Tests | Coverage | Gate |
| --- | --- | --- | --- |
| keel-mariadb | 61 bats | 99.51 (204/205): `lib/mariadb.sh` 100 (43/43), `35mysqlpass` 95.45 (21/22), `boot-test-lib.sh` 100 (140/140) | 95 |
| keel-postgresql | 58 bats | 100 (197/197): `lib/postgresql.sh` 100 (41/41), `36pgsqlverify` 100 (15/15), `boot-test-lib.sh` 100 (141/141) | 100 |
| apt | 124 bats, 27 in release.bats | 99.71 of executed lines | 99 |

The one uncovered line in `35mysqlpass` is the process substitution that
feeds the dialog loop, which kcov attributes to no line; the loop itself is
covered. It is the same line `keel-nodebb` records for `40nodebb`.

### The boot tests

Each repository has `tests/boot-test.sh` in the shape of `keel-nodebb`'s,
and each proves the declarative path rather than a listening port. A
database appliance is not proved by a port: the database listens whatever
password it ended up with, and `keel diff` never compares secrets. So the
verdict is a client connection. A random password is written to
`etc/keel/secrets/db_password` (0600); `tests/instance.yaml`, which
declares `secrets.db_password` from that file, is installed at both paths
the first boot reads; `keel spec apply` renders it; the container boots and
the first boot runs through the inithooks runner alone; then
`mysql --user=admin --host=::1 --protocol=TCP --execute='SELECT 1'` with
`MYSQL_PWD`, or `psql --username=postgres --host=::1 --no-password
--command='SELECT 1'` with `PGPASSWORD` (`--no-password` so a password that
did not arrive is an error and not a hung test), inside the container. Then
the Webmin module and Webmin over IPv6 on 12321, then `keel diff`.

### State, and what is waiting

| Repository | Pull request | Checks |
| --- | --- | --- |
| keel-mariadb | #1 the layer and the password fix | three green |
| keel-mariadb | #2 the boot test and the coverage gate, stacked on #1 | three green |
| keel-postgresql | #1 the layer, the password it shipped and the one nobody checked | three green |
| keel-postgresql | #2 the boot test and the coverage gate, stacked on #1 | three green |
| apt | #4 `mariadb core` and `postgresql core` in conf/appliances | running |

`main` of both new repositories is protected, requiring `tests / coverage`
and `package / changelog`, with merge commits only and squash and rebase
turned off. `appliance / build-and-boot` is in place and skips with a
notice while the layer is not on the mirror; it becomes required the day
the first layer reaches it. Each repository was bootstrapped with the gate
and nothing else, at threshold 0, which is `test-shell.yml`'s bootstrap
case, so protection was on before the first line of recipe.

**Nothing was built.** The build host was running the other agent's
`keel-release --force --rebuild nodebb` (`bt-layer --parent core
nodejs-nginx` at 01:47 UTC), and two builds must never run at once, so it
was left alone. When it is free, and after the pull requests above are
merged and `/srv/keel-apt/apt` and the two product checkouts on the host
are current:

    cd /srv/keel-apt/apt && bin/keel-release --force --rebuild mariadb
    cd /srv/keel-apt/apt && bin/keel-release --force --rebuild postgresql
    /root/audit-layers.sh

A layer is published only once the audit passes and its project packages
are the current ones, which each recipe's `conf.d/main` already enforces as
a floor at build time: inithooks 2.3.6+keel4, confconsole 2.2.3+keel2,
keel 0.2.1. The `conf.d` pattern that installs them is keel-nodebb's, not a
second version of it; the archive freshness check itself stays in
keel-nodebb's `conf.d/zz-project-packages`, and these two carry the minimum
that publishing them requires.

## Where this stops, and the one step that needs the maintainer (2026-09-27)

The chain is rebuilt with the cipher fix and audited, and it is staged on the
build host, but it is **not published**, because the release cannot sign:

    INFO [bt-aplinfo]: signing /srv/keel-release/2026-09-27/pve/aplinfo.dat
      with 03041024F4B2C0C2F42DDDEA04906EAB77513310
    gpg: signing failed: Inappropriate ioctl for device
    FATAL [bt-aplinfo]: cannot sign .../pve/aplinfo.dat
    keel-release: bt-aplinfo failed

That is the ten minute passphrase cache, not the key. The build takes about
twenty five minutes and the signing step is the last thing it does, so a run
started right after the passphrase is typed will always arrive too late. It
was not worked around, and no passphrase went near a command line.

What is on the build host right now:

| | |
| --- | --- |
| `/mnt/builds/layers` | core `7acf2c53`, nodejs-nginx `f57917cb`, nodebb `6d2d622f`, each with its manifest and sha256 |
| audit | `/root/audit-layers.sh` exits 0; nodebb carries inithooks 2.3.6+keel4, confconsole 2.2.3+keel2, keel 0.2.1 |
| cipher list | real, no `ZZ_SSL_CIPHERS` left in `etc/nginx/snippets/ssl.conf` |
| `/srv/keel-release/2026-09-27` | layers, the Proxmox template and an unsigned `aplinfo.dat`; **no MANIFEST**, so `keel-publish-mirror` refuses with exit 3 |
| the mirror | still the first rebuild of tonight: right package versions, broken cipher list |

To finish, with the passphrase typed immediately before:

    cd /srv/keel-apt/apt && bin/keel-release --force nodebb

without `--rebuild`. The three layers match their manifests, so
`release_layer_current` skips every build and the run reaches the signing step
in a few minutes rather than twenty five. Then, from a workstation:

    cd repos/apt && TMPDIR=/run/user/$(id -u) bin/keel-publish-mirror 2026-09-27

`--unsigned-staging` is no longer needed and would be a no-op: with the
release signed and `dists/trixie` signed, the APT tree goes to the root of
`/srv/archive`. `TMPDIR` matters: the ControlMaster socket path has to be
short or ssh fails before any transfer with `unix_listener: path ... too long
for Unix domain socket`.

After that, re-run `appliance / build-and-boot` on keel-nodebb `main`. Both
defects it found are fixed: the cipher list in buildtasks 1dfc12d, and the
container apparmor profile in keel-nodebb pull request 8 (merge 6693fbd),
which gives the boot test container `lxc.apparmor.profile = generated` and
`lxc.apparmor.allow_nesting = 1` so `redis-server.service` can start.

## The first boot hook that never returned (2026-09-27)

With the signed republication in place the gate pulls, verifies, assembles
and boots, and then stops: `[40nodebb] running` is the last line of the
container's inithooks log. Reproduced on the build host against the published
chain, the node process running `./nodebb setup` is asleep in a write to the
terminal:

    [<0>] wait_woken+0x52/0x60
    [<0>] n_tty_write+0x406/0x500
    [<0>] file_tty_write.isra.0+0x175/0x2c0

with `/proc/<pid>/fd/1 -> /dev/lxc/tty1`.

The layer ships the plain appliance `inithooks.service`, which runs the hooks
with `StandardOutput=tty` on `/dev/tty1`. A container image does not run that
unit: buildtasks' headless patch carries
`ConditionPathExists=!/var/lib/turnkey-info/inithooks.service/lxc` and
`patches/container/conf` sets `REDIRECT_OUTPUT=true`. Nothing reads tty1 in a
container nobody has attached to, so the terminal buffer fills and the write
blocks forever. `./nodebb setup` prints well past that buffer.

The boot test wrote only the marker file, so its container was a container to
`keel inspect` and an appliance on a console to systemd. `bt_mark_container`
now does all three things a container build does: the marker,
`REDIRECT_OUTPUT=true`, and a drop-in giving the unit `StandardOutput=journal`
(keel-nodebb pull request 9). Six tests; `boot-test-lib.sh` stays at 100
percent, 137 of 137.

Measured with it in place, on the chain the mirror serves: the first boot runs
to `98finalize`, `[40nodebb] successfully completed`, port 80 answers 307 to
https and port 443 answers 200 with `<title>Home | NodeBB</title>` over IPv6.
`15regen-sslcert` and `95secupdates`, which had also reported failures while
the console was blocked, complete as well. Nothing in the layer changes, so no
rebuild and no new release were needed for this.

The order the three defects came in is the point worth keeping: the build
shims hid the cipher list, the cipher list hid the apparmor profile, and the
apparmor profile hid the console. Each fix bought exactly one more step, and
none of them was visible until the one before it was gone.

## A defect the container journal exposed: 00declarative dies (2026-09-27)

Every boot of the test container logs this before the hooks get going:

    File "/usr/lib/inithooks/bin/declarative.py", line 121, in main
        log(f"reading {path}, ignoring {other}", "warning")
    libinithooks.inithooks_log.InitLogError: invalid log level 'warning'
    warning: declarative.py --which failed, no description read

`InitLog.write` accepts `err|warn|info|debug`; line 121 passes `warning`. The
`log()` helper catches `OSError` only, so `InitLogError` propagates and kills
the script. It fires exactly when `resolve_path()` has something to ignore,
which is when both `/etc/keel/instance.yaml` and `/etc/inithooks.yaml` exist.
The boot test installs the spec at both paths, so the gate triggers it on
every run.

It does not stop the boot test, because the test renders `/etc/inithooks.conf`
with `keel spec apply` before booting, so nothing depends on `00declarative`
having read anything. On a machine that ships both files and expects the hook
to render the conf, the render silently does not happen.

The fix is one word in `bin/declarative.py`, and `log()` should catch
`InitLogError` as well so a bad level degrades to stderr instead of killing
the hook. It is not fixed here: it lives in the inithooks fork and shipping it
means a new package, an archive publication and a signed release, which needs
the passphrase arranged. Worth doing in the same pass as the next inithooks
change.

## The appliance gate is green (2026-09-27)

Run 36290439227 on keel-nodebb `main`, against the chain published that
morning:

    keel verify exited 9: every layer matches
    boot-test: assembling nodebb from https://mirror.keellinux.org/layers
    boot-test: container address fc42:5009:ba4b:5ab0:351f:6b8e:bd1c:9e24
    boot-test: first boot finished
    boot-test: http://[fc42:...:9e24]/ answered 307 https://[fc42:...:9e24]/
    boot-test: the forum answered 200, title 'Home | NodeBB'
    keel diff: no drift
    boot-test: nodebb boot test passed

Measured on the runner: assemble 33 s, a global IPv6 address 5 s after the
start, first boot finished 50 s later, the whole job under two minutes once
the layers were pulled. `tests / coverage` green in the same run. The chain on
the mirror is core `7acf2c53`, nodejs-nginx `f57917cb`, nodebb `6d2d622f`, and
`archive.keellinux.org/dists/trixie/InRelease` answers 200 with the rotated
key, listing inithooks 2.3.6+keel4, confconsole 2.2.3+keel2 and keel 0.2.1.

So an appliance now travels the whole chain for the first time: packages
published to a signed archive, a layer built from a recipe that refuses stale
packages, published to the mirror with a signed manifest, pulled, verified,
assembled, booted, set up headless from an instance description, serving over
IPv6, and matching the description afterwards. That is the M0 loop closed end
to end.

Four defects had to be cleared, and the order is the lesson, because each one
hid the next:

| Defect | What it broke | Fixed by |
| --- | --- | --- |
| build time `systemctl` and `service` wrappers left in the layer | first boot stopped at `10regen-sshkeys` | keel-nodebb 1, and the rebuild |
| no apparmor profile on the test container | `redis-server.service` exit `226/NAMESPACE` | keel-nodebb 8 |
| `ssl_ciphers 'ZZ_SSL_CIPHERS'` unsubstituted | nginx refused to start | buildtasks 7, and the rebuild |
| first boot writing to a `/dev/tty1` nobody reads | `./nodebb setup` blocked in `n_tty_write` | keel-nodebb 9 |

`appliance / build-and-boot` is a candidate for the protection rule of `main`
now that it passes; that is a maintainer decision and has not been made here.

## The layer builder knows what a unit is (2026-09-27)

Decision 0010 was accepted with a prerequisite: nothing moves out of the
shared tree until `bt-layer` records units in the layer manifest. The
prerequisite holds. Three pull requests, all merged with their gates green:

| | | |
| --- | --- | --- |
| keel-linux/fab 4 | merge `2fc6120` | the units move to their place in the order, and a build can select which of them to apply |
| keel-linux/fab 5 | merge `16730a5` | a unit may carry a removelist and name the variables its conf script reads |
| keel-linux/buildtasks 8 | merge `dd0dcb5` | the two manifest fields and the subtraction |
| keel-linux/keel 24 | merge `4579aba` | the fields documented, and the rule for any other, held by tests |

### The field, and the rule

Two fields, next to the two pairs that were already there:

    units         mariadb@1.0.0
    build_units   none

`units` is every component the finished layer carries as a fab unit, as
`name@version` sorted by name, or `none`. `build_units` is what this build
applied: `default` without a parent, else the difference, or `none`.

`units` is cumulative, the parent's record merged with this build's own. The
`common_*` fields are cumulative too, but only by accident, because a child
recipe includes its parent's makefile fragments. Here `bt-layer` keeps it so
on purpose, and it is the part of the design that took the longest to settle:
a child that carries no database content of its own still sits on the
database, and its own child has to be able to subtract it. A record that only
listed what this recipe declares would lose the component one layer down,
which is the same bug one level deeper.

A version comes from the first of three sources that answers: the unit's
`version` file, the pin an assembly step writes; the unit's own git HEAD, but
only when the directory is the top of that work tree, so the commit of an
enclosing product repository is never passed off as the component's;
otherwise `sha256-` and the first 16 digits of a digest of the directory
content, so a scratch or assembled unit still has an identity.

The subtraction is by name. Same name and same version means the parent
applied it, so it is skipped. Same name at a different version **fails the
build**: a conf script runs once, there is no way to move a component from
one version to another inside a child layer, and the parent is the thing to
rebuild. `bt-layer` also refuses a unit directory that carries none of
`plan`, `overlay/`, `conf`, `removelist`, and one whose `conf` is not
executable, which `fab` skips without a word.

A parent manifest written before these fields existed reads as `none`, so
every layer already on the host stays usable as a parent. `keel` needed no
change: it validates by its required keys and writes back what it read, which
is now a documented property with tests behind it rather than an accident.

### The other two findings, and the order

A unit may now carry a `removelist`, and a `conf-vars` file naming the
build-time variables its conf script reads, which is the unit form of
`CONF_VARS += MYSQL_PASS` in `mk/turnkey/mysql.mk`. Both slots are used by
the mariadb unit built below.

The position is fixed and stated. In `root.patched`:

    common overlays, common conf, common patches,
    unit overlays, unit conf scripts, unit removelists,
    common removelists,
    product overlay, conf.d, product patches, product removelist

The units move from last to here, which fixes both inversions the experiment
found: a common removelist can now remove a file a unit brought in, and a
unit's conf script runs before the common removelists. Every unit overlay is
applied before any unit conf script, the two phases the common inputs go
through, so a recipe composing several units does not depend on which one
`fab` reaches first. Each command in the three loops gained `|| exit`: a
phase is one shell line, so a unit failing in the middle of it was swallowed
and the image shipped half applied.

One caveat stands. A recipe whose own overlay must win over a unit's relies
on `ROOT_OVERLAY`, which is applied after the units; `COMMON_OVERLAYS +=
$(CURDIR)/overlay` alone is now applied before them. For mariadb the two
overlays share no path, five files against six, so it does not bite, but it
is a per-component check and not a guarantee.

### The measurement

Five builds on the build host, all at `SOURCE_DATE_EPOCH=1700000000`, against
`common` f3de96a, product `ac3c3cd`, parent layer `core` `7acf2c53`, with the
merged `share/product.mk` supplied through `FAB_SHARE_PATH`. Two recipes: the
`mariadb` layer, and `dbapp`, a child that carries no database content of its
own beyond one file of its own overlay. The two versions of each recipe
differ only in the two lines that pull the component from the shared tree.

| Pair | Packages | Symlinks | Directories | Regular files differing |
| --- | --- | --- | --- | --- |
| parent, two control builds | 438 identical | 3,380 identical | 5,291 identical | 173 of 35,315 |
| parent, control against unit | 438 identical | 3,380 identical | 5,291 identical | 173 of 35,315 |
| child, two control builds | 438 identical | 3,380 identical | 5,313 identical | **0** of 35,338 |
| child, control against unit | 438 identical | 3,380 identical | 5,313 identical | 173 of 35,338 |

No path exists on one side and not the other, in any pair.

Attributable to the unit form, in the parent: **zero**. The 173 paths of the
control against the unit are the same 173 paths by which the control differs
from itself.

Attributable to the unit form, in the child: **zero**, and this one is
sharper. Two builds of the monolithic child differ in no file at all, so the
child layer has no noise of its own to hide behind. Its 173 differing files
are exactly the parent's 173, path for path: the child inherits the install
time state of the database from whichever parent it was built on, and adds
nothing. The 173 are the ones decision 0010 named and explained, 167 of them
under `/var/lib/mysql/**`, the rest `/etc/webmin/mysql/config`,
`/var/webmin/module.infos.cache`, `/var/log/alternatives.log`,
`/var/log/webmin/webmin.log`, `/var/cache/ldconfig/aux-cache` and
`/root/.wget-hsts`.

### The thing that used to break

The unit child did not re-run the component's conf script, and its rootfs has
the database:

| | |
| --- | --- |
| its manifest | `units mariadb@1.0.0`, `build_units none` |
| its build log | the only mention of `unit.d` is the plan resolution; no overlay, no conf, no removelist |
| `mysqltuner` downloaded | 0 times, against 6 in the parent build that ran the script |
| `mariadb-server` | 1:11.8.6-0+deb13u1, installed |
| `/var/lib/mysql` | 205 files, 143M, 31 system tables |
| `/etc/init.d/mysql` | the symlink to `/etc/init.d/mariadb` that a second `ln -s` under `bash -e` would have failed on |
| the component's overlay and the recipe's | both present, byte identical to the monolithic child |

The monolithic child subtracts `mysql` from `common_conf` and
`common_overlays`; the unit child subtracts `mariadb@1.0.0` from `units`.
Both end at `build_conf turnkey.d/hostname`. The two mechanisms agree.

### Where this leaves the host

`/mnt/builds/layers` holds core `7acf2c53`, nodejs-nginx, nodebb and mariadb
`63680d3b`, the last rebuilt from the git product with the installed fab once
the measurement was done, so no layer there came from a scratch tree. The
audit passes on all four. The test recipes stay in `/turnkey/unit-test` and
`/turnkey/mono-test` with their decks released, and the measurements in
`/turnkey/unit-test/m` for anyone who wants to repeat the arithmetic.

### What is still missing before a component moves

The gate is open, not walked through. Still to come: the assembly and pinning
step that materialises `unit.d/` from a recipe's declared components, the
first component repository, and the package pinning of decision 0012, which
is what would take the parent's 173 file noise down and make the parent
comparison as sharp as the child's already is.

## The two database layers are built and audited (2026-09-27)

`keel-mariadb` and `keel-postgresql` were merged tonight and nothing had been
built from either. Both layers exist now, both pass the audit, and neither is
published: publication signs, and the signing subkey's passphrase cache had
expired by the time the layers were ready.

### The product directories

`bt-layer` reads the product's git HEAD twice: for `product_commit`, and
through `layer_epoch` for the `SOURCE_DATE_EPOCH` that stamps every tarball
entry. A recipe without git history is refused outright, which is the lesson
that cost a release earlier tonight. So both products are checkouts, the way
`nodebb` and `nodejs-nginx` are:

| Directory | At | Epoch |
| --- | --- | --- |
| `/turnkey/fab-keel/products/mariadb` | `f8eebf6`, merge of pull request 3 | 1790476250 |
| `/turnkey/fab-keel/products/postgresql` | `af5ea60`, merge of pull request 2 | 1790474064 |

`mariadb` was already there at `ac3c3cd`, left by the unit experiment, and was
fast forwarded; nothing local had to be discarded, the tree was clean and the
only untracked path was `build/`. `postgresql` was cloned. `build/` is in
`.git/info/exclude` in both, so the deck a build leaves behind is not an
untracked file the next reader has to weigh.

### Why core was not rebuilt

`keel-release --rebuild` rebuilds every layer of the chain, and the chain of
each of these recipes is `core` and then the layer. Rebuilding core was not
wanted, for three reasons. The stale `mariadb` tarball was invalidated instead
(its manifest moved to `/root/stale-mariadb-ac3c3cd.manifest`, which is what
`release_layer_current` reads), and both builds ran as `bin/keel-release
--force <layer>`, each reporting `core: tarball matches its manifest, not
rebuilt`.

- Nothing yet shows that core rebuilds to the same digest. `SOURCE_DATE_EPOCH`
  is the product's commit date and core's has not moved, but the
  reproducibility check only seeded its first reference this morning, and at a
  different epoch. A core with a new digest orphans the published
  `nodejs-nginx` and `nodebb`, whose manifests name the old one as parent.
- `core.rootfs` is the lower directory of the mounted decks of
  `nodejs-nginx`, `nodebb` and `mariadb`. `bt-layer` rewrites it with
  `rsync --delete`, and changing the lower layer of a mounted overlay is
  undefined.
- These two layers have to sit on the core the mirror serves, `7acf2c53`, and
  both manifests record exactly that as `parent_sha256`.

Both builds used `FAB_PATH=/turnkey/fab`, which is what the host's environment
exports and therefore what `keel-release` resolved, so `common_commit` is
`b60dd23`, the same common every published layer was built against.
`/turnkey/fab-keel/common` is a different tree and was being committed to
while these builds ran, so it would have been the wrong choice twice over.
docs/build-host.md line 29 still tells a reader to export
`FAB_PATH=/turnkey/fab-keel`, which no layer on the mirror was built with;
that line and the host disagree and one of them should move.

### The two layers

| | mariadb | postgresql |
| --- | --- | --- |
| size | 65,443,671 | 104,170,947 |
| sha256 | `0adca4341e2f9cef784ed8060f6ef243af6984fb37ef7b29f33838e463e89b0a` | `e67f883bc80f4ac4d007f98580dee1e5dd15976efae92a8da73f37dc62745735` |
| parent | core `7acf2c53` | core `7acf2c53` |
| product commit | `f8eebf6` | `af5ea60` |
| root.patched | 62 s | 76 s |
| packed | 22 s | 31 s |
| database | mariadb-server 1:11.8.6-0+deb13u1 | postgresql-17 17.11-0+deb13u1 |
| webmin module | webmin-mysql 2.660.turnkey0 | webmin-postgresql 2.660.turnkey0 |

`keel verify` read each staged chain and answered `2 checked, 2 ok, 0
unverified, 0 mismatch, 0 invalid`.

### The audit

`/root/audit-layers.sh /mnt/builds/layers mariadb postgresql` exits 0. Every
package in each rootfs is `install ok installed`, neither carries a build time
`systemctl` or `service` shim under `/usr/local/bin`, and both carry
inithooks 2.3.6+keel4, confconsole 2.2.3+keel2 and keel 0.2.1, the floors
`conf.d/main` asserts at build time. Nothing was refused, so nothing had to be
explained away.

Checked beside the audit, because these are the two properties the recipes
exist for: `mariadb` ships `firstboot.d/35mysqlpass` and the bind file that
holds the server to `::1` and `127.0.0.1`; `postgresql` ships
`firstboot.d/36pgsqlverify` next to common's `35pgsqlpass` and keeps Debian's
commented `listen_addresses = 'localhost'`, so neither of upstream's two
remote access changes is present. In both rootfs trees the build time package
source is gone: no `/srv/keel-apt`, no `keel-staging.list`, and
`keel.sources` disabled.

### What is left, and what the maintainer walks into

Both runs ended at the same line, which is the step that needs a person:

    gpg: signing failed: Inappropriate ioctl for device
    FATAL [bt-aplinfo]: cannot sign .../pve/aplinfo.dat

That is the expired passphrase cache and not a broken key, so no workaround
was attempted and `keel-release` exited 8 without writing a MANIFEST. Two
consequences for whoever runs the publication:

- `--force` wipes the dated staging directory, so the signed metadata of this
  morning's nodebb release was copied first to
  `/srv/keel-release/archive/2026-09-27-nodebb/`: `MANIFEST`, `MANIFEST.asc`,
  the template's `.sha512` and `.asc`, and `pve/`. Those signatures cannot be
  remade without the passphrase. `/srv/keel-release/2026-09-27/` now holds
  only the postgresql chain and no MANIFEST.
- `core.manifest` in `/mnt/builds/layers` gained `packages`,
  `packages_sha256` and `pool` at 04:58, and a `core.packages` file is staged
  beside it. That is the pinning work in flight, not these builds, but it
  means the core manifest on the host no longer matches the one the mirror
  serves, and the publication has to decide which it publishes.

The layers themselves are ready: `<name>.manifest`, `<name>.tar.zst` and
`<name>.tar.zst.sha256` are in `/mnt/builds/layers` for both, on the core the
mirror already serves. Publishing them turns `appliance / build-and-boot` in
each repository from a skip into a real run, which is the first time either
boot test proves a declared `secrets.db_password` reaching a database.

## A release can be finished in seconds instead of staged again (2026-09-27)

The signing subkey is passphrase protected and the gpg agent holds the
passphrase for ten minutes. A release of five appliances takes longer than
that, so `keel-release --force all` reached its first signature after the
passphrase had gone and died there, at `bt-aplinfo`, with `gpg: signing
failed: Inappropriate ioctl for device`. `--force` empties the dated
directory before it starts, so five staged templates, their `.sha512`
signatures and the signed `MANIFEST` went down with it. Three attended
moments had been spent that way.

Merged as [apt#6](https://github.com/Keel-Linux/apt/pull/6).

### What a rerun is now allowed to skip

Each step asks the artifact on disk whether it has anything left to do,
never a stamp saying the step ran:

| step | redone only when |
| --- | --- |
| build a layer | the tarball does not match its manifest (as before) |
| stage a layer | the staged copy is not that same layer: manifest, tarball digest, published `.sha256`, package list |
| capture packages | the manifest does not already record this pool and the list beside it |
| assemble a template | it is missing, or its `.sha512` is not its digest |
| write the index | it is not the index of exactly these templates at this URL |
| sign | what is there does not verify |

`--resume` works in a dated directory that already exists and never empties
it. `--force` is kept as the old name and now means the same thing, so the
runbooks need no change and nothing wipes a directory holding signatures
again. Copying a previous release aside to `/srv/keel-release/archive/` by
hand, as was needed this morning, is no longer needed.

### Signing is the last phase, and only the last phase

`bt-aplinfo` is no longer given `BT_GPGKEY`. The index is signed by the same
phase that signs the template digests and `MANIFEST`, so no step before the
signing can fail for want of a passphrase, which is precisely what happened.
`--sign-only DATE` runs that phase alone over what is staged and takes no
build lock: it builds nothing, and waiting behind a build would spend the
moment it exists to use. Run twice it signs nothing a second time, and
`MANIFEST` is rewritten only when it would say something else, so the
signature keeps standing over the bytes it was made on.

Two ways a signature could be lost are closed. `release_sign` writes
`<file>.asc.new` and moves it into place only after gpg succeeds, because
gpg empties its `--output` before it asks the agent for the passphrase: a
failed signing used to truncate a good signature. And a run with no key in
the keyring now leaves an earlier run's signatures where they are, and says
so, instead of replacing them with an `UNSIGNED` note it cannot undo.

### The wait for the build lock

`keel-release` used to exit 4 the moment the build lock was held, and the
daily self check held it for eight minutes right after the maintainer had
typed the passphrase. It now waits `KEEL_BUILD_WAIT` seconds, 600 by
default, and says on the first look what it is waiting for and for how long.
600 is the life of the passphrase in the agent: a release is attended, so
waiting a few minutes for a build that is going spends that moment better
than refusing at once, and waiting longer than the passphrase lives would
gain nothing. `--wait SECONDS` sets another ceiling and `--no-wait` refuses
immediately. The daily self check still skips rather than waits: nobody is
waiting for it, it runs again tomorrow, and a check queued behind a release
would hold the lock the release wants next.

### The gate

`tests/coverage.sh` at threshold 99: **99.55 percent** over `bin/` and
`lib/`, `lib/release.sh` 99.10, every measured file at or above 99. 54 cases
in `tests/release.bats`. Two `layout.bats` cases failed in CI on teardown
rather than on an assertion (`rm: cannot remove '.../pages/.git': Directory
not empty`, a git housekeeping run outliving the test); the scratch checkout
now turns off `gc.auto` and `maintenance.auto`, and teardown no longer fails
a test that passed.

### The staged release 2026-09-27 needs no passphrase moment

While this was being written, a `keel-release --force all` started on the
build host at 06:06, wiped the staged tree and rebuilt all five templates
from the layers. That run completed at 06:17 and signed everything, so
`/srv/keel-release/2026-09-27/` now holds five templates, five signed
`.sha512`, a signed `pve/aplinfo.dat` and a signed `MANIFEST`, all verifying
against subkey `03041024F4B2C0C2F42DDDEA04906EAB77513310`. It was the last
release that had to be staged twice.

The new tooling was carried to `/srv/keel-apt/apt` by git bundle and merged
there (the checkout also carries the publishing commits, so it is merged and
never reset), then run against that release as the proof:

    bin/keel-release --date 2026-09-27 --sign-only all

Exit 0 in 35 seconds over 3.2 GB. It read every digest and verified every
signature, wrote nothing, asked for no passphrase, and reported each
artifact as already signed and `MANIFEST: unchanged`. `MANIFEST`,
`MANIFEST.asc` and all six other signatures are byte for byte what they
were, and no `.asc.new` or `.UNSIGNED` was left behind.

What is left is the publication: `bin/keel-publish-mirror 2026-09-27` moves
the release to the public services VM. Nothing about it needs the signing
subkey any more.

## The packages an image is built from are pinned (2026-09-27)

Decision 0012, implemented and deployed. `repos/apt` commits `ad1e0ad`,
`e3c50e8` and `ba6fa47`, all on `main` with the gate green (`tests /
coverage`, 99.55 percent measured over 183 tests on `main` after the
resumable release work merged on top, every file at or above 99), plus one
line group in `keel-linux/common` `removelists-final/turnkey` (commit
`897ad4c`, carried to the build host by bundle and **not yet pushed to
`19.x`**, see the last paragraph).

### The measurement came first, and it chose the shape

Asked of the archives, not guessed: `core` 411 of its 412 packages for
268.2 MiB, `nodejs-nginx` 824 of 826 for 369.3 MiB, `nodebb` 824 of 830,
`mariadb` 433 of 438, and the union of all four 847 files and 388.9 MiB.
The layers overlap almost completely, so a whole release is 389 MiB and not
five times 300.

Hence **one pool per release over one shared file store**: a `.deb` is
named by what it holds, so two releases that install the same version share
one copy and each release has its own index naming its subset. The first
release pays 389 MiB, a later one pays its delta plus an index of a few
hundred kilobytes. Per milestone was the open alternative and is not
needed.

### What runs on the build host

`/srv/keel-pool`, 411 members, 272 MiB, captured in 80 seconds, `keel-pool
verify` clean. Each file was checked twice before being stored, against the
sha256 the archive states and against its own control fields, and the
digest is kept in `dists/<id>/files` and in the `Packages` index, so apt
checks it again on every use. One gap, recorded rather than fatal:
`turnkey-core-19.0`, which fab builds inside the chroot.

A build is pointed at the pool by hard linking it into the tree the build
starts from, with a `file:` apt source and a pin at 1001; no server, no
network, and `common/removelists-final/turnkey` takes it out of the image.
`keel-release` captures after every build and records `packages`,
`packages_sha256` and `pool` in the layer manifest.

### The rebuild, and what it proved

`keel-selfcheck --reseed`, 05:10 to 05:17 UTC, 404 seconds: 302 packages
fetched from `file:/keel-pool` and none over http, tarball
`ad7c07b7...` (326,435,084 bytes) against the `71ea76df...` recorded
before it, and a package list of 412 whose digest `4918887d...` is
character for character the one read from the build the pool was captured
from. The versions are held; the tarball difference is not packages.

The self check now measures both dimensions and needs both green for a
`match`. Nothing was relaxed: either drift is still drift and still exits
1.

**The two-morning proof is pending and first confirmable on 2026-09-29**,
the timer running at 03:40 UTC on 2026-09-28 and 2026-09-29. The tarball
dimension cannot go green from pinning alone, and 0012 now carries the
evidence and the amendment that follows from it: two builds 90 minutes
apart installed the identical 412 packages and still packed different
tarballs.

### Two things found on the way, both worth more than they cost

`keel-release` run over ssh built against the **upstream** `common` and
bootstrap, because an ssh session on the build host carries
`FAB_PATH=/turnkey/fab` and the tooling fell back to it. The daily timer,
started by systemd with a clean environment, built against
`/turnkey/fab-keel`. Two builds of the same layer differed for a reason
nothing recorded, which is exactly what the self check exists to catch and
could not: `/mnt/builds/layers/core.manifest` records `common_commit
b60dd230`, which is not the project common. Fixed in `ba6fa47`; anything
built over ssh before 2026-09-27 05:10 UTC was built against the upstream
tree.

And a release that lost the race for the build lock exited immediately,
which wastes a signing passphrase the maintainer had just typed, since the
gpg agent forgets it ten minutes later. A bounded wait now stands there
(`KEEL_BUILD_WAIT`, 600 seconds); the daily check still skips instead of
waiting, because nobody is waiting for it.

### What is deliberately not done

`/srv/keel-pool/current` is **not** set. The check is pinned by a systemd
drop-in instead, so the attended, passphrase-gated release path is
unchanged until the maintainer points it at the pool himself with
`keel-pool current 2026-09-27`.

The `common` commit is pushed as the branch `feat/pool-removelist`
(`897ad4c`) and merged into the build host's own `19.x` checkout, so the
build path on this host is right, but it is **not on `keel-linux/common`
`19.x`** yet. Opening the pull request needs the maintainer's notice
first, per the standing rule. Until it is merged, a build on another
machine would pack the pool into its image, which the 606 MB tarball of
the first attempt tonight measures exactly, and layer manifests built here
record `common_commit 897ad4c`, which is a commit `19.x` does not carry.

## What the database gates found once the layers were published (2026-09-27)

Both layers were published and both appliance gates failed. Three defects,
two of them mine and one shared with every repository that calls
`require-changelog`.

### `package / changelog` failed on every push to main

Including the commit that created each repository, which had nothing to
check. `require-changelog` takes the two commits of the pull request and
the workflow reads them from `github.event.pull_request.base.sha`; on a
push that context is empty, the script is handed one argument where it
expects two and exits 3 on its own usage. The check was reporting a defect
in the workflow that called it, on every merge, beside the two checks that
were telling the truth.

`if: github.event_name == 'pull_request'`, which the `keel` repository
already had. A job whose condition is false is reported as skipped, and the
run on main is now green with `package` skipped, so requiring
`package / changelog` on main keeps working: protection is evaluated on the
head of a pull request, where the job runs for real. Both merges since went
through the rule unchanged. keel-mariadb PR 4, keel-postgresql PR 3.

### The boot test built a container systemd could not work in

keel-mariadb's gate said the database refused the declared password. It was
not refusing anything. Reproduced on the build host from the published
chain, in a container booted exactly as the test boots it:

    # systemctl show mariadb.service -p ExecStartPre
    ExecStartPre={ path=/bin/sh ; code=exited ; status=226 }

226 is NAMESPACE. Under the stock LXC container apparmor profile systemd
cannot give a unit a mount namespace, and Debian's `mariadb.service` has
`ProtectSystem=full` and `ProtectHome=true`, so it failed before its own
first line ran. Run by hand in the same container the server starts, reads
the overlay's `bind-address` and reports `Server socket created on IP:
'::1', port: '3306'`. `systemd-journald`, `systemd-logind`,
`systemd-sysusers`, `systemd-sysctl` and `tmp.mount` had failed the same
way, which is why `15regen-sslcert` and `95secupdates` failed beside the
database and why there was no journal to read when the container was asked
why.

So `firstboot.d/35mysqlpass` was right to exit 1: it could not start the
service, so it did not pretend to have set a password. The defect was in
the container the test builds, and it is the pair of defects keel-nodebb
had already met, so both fixes were ported from its main rather than
written a third time: `lxc.apparmor.profile = generated` with
`lxc.apparmor.allow_nesting = 1` in `bt_lxc_config` (its PR 8), and
`bt_mark_container` doing all three things a container build does, the
marker, `REDIRECT_OUTPUT=true` and a drop-in putting `inithooks.service`
on the journal (its PR 9). No hook in either database layer prints past the
terminal buffer today, which is exactly why the second one should not be
left for the next one to find.

keel-mariadb PR 5, keel-postgresql PR 5. Seven tests each.

### The PostgreSQL layer listened on one address family

The hook was right here too, and this one ships. `36pgsqlverify` failed with
`Connection refused` on `[::1]:5432`, and the cluster was online:

    # ss -lntH 'sport = :5432'
    LISTEN 0  200  127.0.0.1:5432  0.0.0.0:*

`conf.d/main` asserted Debian's default, `listen_addresses = 'localhost'`,
on the grounds that it is the loopback of both families. It is not.
Debian's `/etc/hosts` maps `::1` to `ip6-localhost` and `ip6-loopback` and
never to `localhost`, so `getent ahosts localhost` answers `127.0.0.1`
alone and the cluster binds the IPv4 loopback only, with `::1` up on `lo`
and `pg_hba.conf` already carrying its `scram-sha-256` line for `::1/128`,
ready for a connection that could never arrive. An appliance built on this
layer and reaching its database over IPv6, which is the default this
project builds for, found nothing listening.

Fixed by naming both addresses, `listen_addresses = '::1,127.0.0.1'`, the
same pair the MariaDB layer writes into its `bind-address`. A literal
address cannot resolve into something else, which is the point: the
previous line was not wrong about what it wanted, it was wrong about what
a name meant on this machine. The lesson is the one worth keeping:
asserting the configuration is not asserting the behaviour, so what it
binds is now proved on the booted machine by the boot test instead of by a
grep of the setting at build time. keel-postgresql PR 4, changelog
version 2.

### Measured

| | |
| --- | --- |
| keel-mariadb | 68 bats, 99.54 (217/218), gate 95; `boot-test-lib.sh` 100 (153/153) |
| keel-postgresql | 65 bats, 100 (210/210), gate 100; `boot-test-lib.sh` 100 (154/154) |

keel-mariadb's appliance gate, on the runner, against the published layer:

```
boot-test: first boot finished
INFO: [35mysqlpass] running
INFO: [35mysqlpass] successfully completed
boot-test: connecting as admin on [::1]:3306 with the declared password
boot-test: admin authenticated on [::1]:3306 with the declared password
boot-test: webmin-mysql is installed
boot-test: webmin answered 200 on port 12321
diff: 6 same, 0 drift, 1 unknown, 5 not declared, 4 not compared
boot-test: mariadb boot test passed
```

The one unknown is `network.interfaces.eth0.ipv6.method`, declared `auto`:
`inet6 dhcp` is written for `auto` and for `dhcp` alike and there is no
lease to read offline, which is the documented limitation keel-nodebb
records too. Exit 13, which the shared verdict reads as no drift. Every
other declared field is `same` and there is no drift.

`appliance / build-and-boot` is now a **required status on keel-mariadb's
main**, which is what the plan in its COVERAGE.md said would happen the day
it went green.

On the build host, on a container booted from the published chain with both
test fixes and the layer fix in place, the same proof for PostgreSQL:

```
# ss -lntH 'sport = :5432'
LISTEN 0  200  127.0.0.1:5432  0.0.0.0:*
LISTEN 0  200      [::1]:5432     [::]:*

$ psql --username=postgres --host=::1 --no-password \
    --command='SELECT 1, current_user, inet_server_addr()'
1|postgres|::1
```

and with the wrong password, `FATAL:  password authentication failed for
user "postgres"`. Both layers refuse a wrong password: MariaDB answers
`ERROR 1045 (28000) ... (using password: YES)`.

### The postgresql layer is rebuilt and waiting to be published

`bin/keel-release --resume postgresql` on the build host, with the old
layer files moved aside so `release_layer_current` would rebuild that layer
and only that layer. **`--rebuild` was deliberately not used**: it forces
every layer of the chain, which would have rebuilt `core` and changed the
digest that `mariadb` and `nodebb` are children of. `core` is untouched at
`7acf2c53`.

| | |
| --- | --- |
| postgresql | 104,145,081 bytes, sha256 `d5220c56`, parent `core` `7acf2c53`, product_commit `0f0d205` |
| signed | staging subkey `03041024F4B2C0C2F42DDDEA04906EAB77513310` |
| audited | `/root/audit-layers.sh`: every package installed, inithooks 2.3.6+keel4, confconsole 2.2.3+keel2, keel 0.2.1 |
| `units` | `none`, recorded by bt-layer as of tonight (decision 0010's prerequisite) |

Staged in `/srv/keel-release/2026-09-27`. The publication step,
`bin/keel-publish-mirror 2026-09-27` from a workstation holding both SSH
keys, has not been run, so the mirror still serves the superseded layer
(`e67f883b`) and keel-postgresql's gate stays red on exactly the defect the
rebuild fixes. The superseded files are kept in `/root/pg-rebuild-backup`
until it is published. The mariadb layer needs no rebuild: everything
merged into that repository since its layer was built is tests and CI,
which ship nothing, which is what the exempt list of `require-changelog`
encodes.

### Should the boot test library become a component?

It now exists in keel-core, keel-nodebb, keel-mariadb and keel-postgresql
with the same job, and today it cost two hand ports into two repositories.
About 130 of its 155 lines are identical everywhere; what differs is the
appliance's own verdicts and constants.

**Not as a fab unit under decision 0010.** A unit is `plan`, `overlay/` and
`conf`: build time content that ends up inside a layer. `bt-layer` now
records `units` in the manifest, which is 0010's prerequisite, and both
database layers record `units none`. The boot test library is none of
those things. It runs on the CI runner, it never enters an image, and
nothing about it is reproducible-build state.

**Yes as CI tooling, in `keel-linux/.github`**, which already holds the
reusable workflows and `bin/require-changelog` with its own coverage gate,
and which `test-appliance.yml` already checks out on the runner. The shared
half moves there and each appliance keeps a small file with its own
verdicts, which is decision 0004's split applied across repositories
instead of within one. The cost is real and should be stated: it puts test
logic behind the same `@main` reference as the workflows, in the repository
the 2026-09-26 audit called the highest blast radius, so it needs its own
gate on that file, which that repository has.

**When:** at the fourth caller that needs it, which is LAMP or LAPP,
following 0010's own rule that components move one at a time as we touch
them and never as a migration. Doing it now would mean touching four
repositories to change nothing observable.

## The gate boots two nodes, and replication is proved in it (2026-09-27)

Tracker issue 4, which decision 0013 made the permission slip for everything
in phase 3: if replication cannot be tested in the gate then the replication
work should not be built, because an untested replication feature in an
appliance people trust with data is worse than no feature. It can be tested
now.

`Keel-Linux/.github` pull request 9 and keel-mariadb pull request 7. The gate
run is 36313809854 of keel-mariadb: **1m17s for the job**, two containers from
the published `mariadb` layer, and the row written on one read back from the
other.

### The interface, and why it is that one

One input on `test-appliance.yml`, `roles`, a space separated list of role
names, one per node. The node count is the number of names, so `galera galera
galera` is three when phase 4 comes and nothing in the workflow, the library
or the boot test assumes two; repeats are allowed because Galera nodes share a
role, and five is the ceiling, since the runner is shared and a longer list is
a typo rather than a topology. Empty, the default, is one container: every new
step is conditional on the input, so keel-core, keel-nodebb and
keel-postgresql are called with the arguments they were called with before.

Three things had to be decided and all three keep the shape a single node boot
test already had.

- **How a repository declares it.** In the caller's own short workflow, beside
  `appliance` and `parent`. The same kind of line an appliance author already
  writes there. The alternative, asking the boot test at run time, was
  rejected: the count is wanted before anything is assembled, for the job
  summary and for the name the teardown reports.
- **How a node learns which one it is.** `/etc/keel/node.env` in its own
  rootfs, with `KEEL_NODE_NAME`, `KEEL_NODE_ROLE`, `KEEL_NODE_INDEX` and
  `KEEL_NODE_COUNT`, and `/etc/keel/peers.env` once every node has an address,
  with `KEEL_NODE_<i>_ADDR` for all of them and `KEEL_PEER_<ROLE>` only for a
  role exactly one node holds, because three Galera nodes share a role and one
  variable could not name them. A file in its own filesystem, which is how
  every other appliance setting arrives, rather than a hostname, an address or
  the order the containers were started in. This is the seam: when the
  instance description carries the role, these two files stop being written by
  hand and the appliance reads its own spec instead.
- **How the test addresses another node.** By literal IPv6 address, never by a
  name, for the reason docs/traps.md already records: on Debian `localhost`
  resolves to 127.0.0.1 alone. `btn_role_node` names the container holding a
  role and refuses when two do, `btn_tcp_probe_argv` builds the bash
  `/dev/tcp` connect one container runs against another, and the appliance's
  own `bt_wait_for` turns it into a wait with a deadline.

### Where the shared logic went, which the handbook had already decided

`lib/boot-test-nodes.sh` of `keel-linux/.github`, with `tests/coverage.sh`
there now measuring `lib/` beside `bin/`: **164 of 164 lines, 100 percent**,
39 new bats tests. That is the answer this file wrote down earlier under
"Should the boot test library become a component?", applied to new code rather
than as a migration: nothing was moved out of the four appliance repositories,
so no repository was touched to change nothing observable, and the new logic
did not become a fifth copy. keel-mariadb's own library stays at **248 of 248
lines, 100 percent**, with 24 new tests.

### What the run did

| | |
| --- | --- |
| declared | `roles: primary replica`, containers `...-1` and `...-2` |
| layer | `mariadb` sha256 `0adca434` on `core` `7acf2c53`, `keel verify` exit 9 |
| assemble | 16s and 14s, one rootfs per node, one layer cache for the run |
| addresses | both from `lxcbr0` 6s after start |
| first boot | finished on both 16s after start |
| per node | declared password authenticated on `[::1]:3306`, `webmin-mysql` installed, Webmin 200, `keel diff` 6 same 0 drift |
| reachability | each node's 3306 answered from the other over IPv6, 4s after the restarts |
| replication | `'repl'@'fc42:5009:ba4b:5ab0:%'`, `Slave_running ON` |
| the proof | a value generated for the run, written on the primary, read from the replica by `admin` from the primary container: the same value |
| teardown | both containers and the scratch tree gone, 0 container monitors left |

The gate now boots two real appliances rather than one: every check the single
node test made runs on each node.

### What is hand configuration, and what it is not

The phase is deliberately hand configuration. It is the gate showing that a
replication feature can be seen here, not the feature. The table in
keel-mariadb's `tests/README.md` puts each piece next to the console screen of
0013 that will own it: the role file against the instance description of phase
2; the MariaDB drop-in, `server_id`, the bind address gaining this node's own
literal global address and `log_bin` on the primary alone, against the Primary
and Replica screens; the replication account against the Primary screen; and
`CHANGE MASTER TO ... MASTER_USE_GTID=slave_pos` against the Replica screen.
Two details are worth keeping:

- Accounts are authorised for the peer's **/64**, not its single address,
  which is what 0013 already recorded about credentials between nodes: with
  IPv6 and no NAT a prefix is stable while a list of addresses goes stale on
  every rebuild.
- `skip_name_resolve` is on, so the server matches an account against the
  address the client came from rather than whatever reverse DNS returns, which
  on a bridge with no PTR records fails quietly and differently per node.

One piece is not on the table because nobody will own it: the host row for the
administrative account on the replica exists only so the proof can be read
from the other machine by a declared account.

`keel diff` runs before the phase, because the drop-in is drift the
description says nothing about. That is the class of problem 0013 lists under
promotion creating drift, met for the first time in a test.

### Teardown, including a cancelled run, measured

Two layers, because one container left behind is somebody else's debugging
session and two are worse. The boot test stops every node before it removes
any tree, and its traps cover `INT` and `TERM` as well as `EXIT`. The
workflow's own step then runs with `if: always()`, which covers cancellation,
and enumerates the containers from LXC rather than recomputing them from the
role list, so a node the test renamed or started just before failing goes too.
It stops all of them first and removes the tree last, and it reports how many
container monitors of the run are still alive, which is the thing a later run
would trip on.

**Cancellation was tested rather than assumed**, on a throwaway branch, and it
corrected what was first written here. Run 36315031422 was cancelled at
11:14:07 with both containers up and the boot test in the middle of checking
the first node. The `always()` step stopped and destroyed
`...-36315031422-1-1` at 11:14:21 and `...-1-2` at 11:14:23, `keel-ci-cleanup`
removed the tree at 11:14:25, and the step reported 0 monitors left. Watched
from outside at the same time: 2 monitors and 1 tree at 11:14:09, 0 monitors
at 11:14:25, 0 trees at 11:14:30.

What that run showed, and the reason both layers are needed: **the boot test's
own traps did not fire.** It runs as root through `sudo keel-ci-boot-test`, and
the unprivileged `runner` user the job's step runs as cannot signal a root
child, so on a cancelled job the traps inside the test are unreachable and the
workflow step is what does the work. The traps still earn their place for a
run started by hand on the build host, where the signal does reach the process.
A first, coarser attempt cancelled four seconds too late, after the test had
already finished and cleaned up by itself, which is why the check was repeated
with a two second poll.

**The sudo policy needed no widening.** `keel-ci-cleanup` takes one container
name and one tree and does both in a single call, so calling it per node would
delete the configuration of the nodes not stopped yet and leave their init
processes on a rootfs that no longer exists. `lxc-stop`, `lxc-destroy` and
`lxc-ls` are already in `/etc/sudoers.d/runner` on the public services VM, so
the stop loop uses those and the one `keel-ci-cleanup` call at the end removes
the tree. Nothing on that VM was changed, and nothing was worked around.

### Two things to know

- The node library is cloned at `main` rather than at the commit the reusable
  workflow is running from. It should be `github.job_workflow_sha`, and
  actionlint 1.7.7 does not know that property while this organization's lint
  gate fails on any finding, informational ones included. Every caller uses
  `@main`, so today they agree; a caller pinned to a tag would not. Worth
  revisiting when actionlint learns the property.
- The issue named the layer digest `d5220c56`, which is the **postgresql**
  layer. The published `mariadb` layer is `0adca434` on the same parent `core`
  `7acf2c53`, and that is what was used. keel-postgresql's own two node phase
  is the obvious next step and is still waiting on its rebuilt layer being
  published.

## 2026-09-27 (later): the database sections of the instance description

Issue 25 is closed, by keel PRs [#26](https://github.com/Keel-Linux/keel/pull/26),
[#27](https://github.com/Keel-Linux/keel/pull/27) and
[#28](https://github.com/Keel-Linux/keel/pull/28), on `main` at `fb47953`, as
keel 0.3.0, 0.3.1 and 0.3.2. Coverage **100 percent** over 726 tests against a
committed threshold of 95. This is phase 2 of decision 0013, the dependency
that blocked cloud mode on all three database appliances: vocabulary, reading,
comparison, and no database configuration changed by anything.

### Two subjects, because one field cannot serve both

`database.server` is what a machine that **runs** a server is: `engine`, `role`
of `standalone`, `primary` or `replica`, `listen`, and a `replication` mapping
holding the endpoint a replica replicates from, the origins a primary
authorizes, and a credential by reference. `database.client` is where a machine
that **uses** a database reaches it: `engine`, a `primary` endpoint for writes,
optional `replicas` for reads. Separate mappings, neither implying the other, a
machine may declare both, either or neither, and `inspect` reports each on its
own.

Three roles and no more. A Galera node or a Redis Cluster node is reported as a
role that could not be inferred, naming the mode, which is how 0013 adds
multi-primary and the shard roles later without renaming anything that exists.

`allowed_from` is the maintainer's "several replicas", implemented as the
authorizations the machine holds and not as a list of who is replicating,
exactly as 0013's own note settled it. A prefix is preferred, a MariaDB host
pattern is accepted because it is that engine's only IPv6 spelling, and a name
is accepted and documented as fragile.

### The reading is asked of the server, never read from a file

Redis set the standard and the SQL engines were held to it: `INFO replication`
and `INFO cluster` are two lines with nothing to parse, and MariaDB's
`SHOW REPLICA STATUS` with `SHOW REPLICA HOSTS` and its replication grants, and
PostgreSQL's `pg_is_in_recovery()` with `pg_stat_replication`,
`pg_stat_wal_receiver` and `pg_hba_file_rules`, are the same questions in their
own words. `pg_hba_file_rules` is used deliberately: it is the server's own
parse of the file rather than the file.

`listen` comes from `ss -lntH` on the port the server itself reported. That is
the trap of the night before turned into a reading: the PostgreSQL appliance
shipped listening on IPv4 only with a `listen_addresses` that read correctly, so
a `listen` field taken from configuration would have agreed with the defect.

A server that is installed and cannot be asked reports the **whole** section as
not inferred, the way an unreadable interfaces file reports
`network.interfaces`, so an offline root, a stopped service and a Redis with
`requirepass` set are `unknown` to diff and never drift.

### What the bench found that the fixtures could not

Both defects below passed every fixture, because the fixtures were written from
the same assumptions as the code. This is the argument for the rule that an
issue like this does not close on fixtures.

- **`--skip-column-names` strips what `\G` needs.** `SHOW REPLICA STATUS\G`
  prints one `Name: value` per line and that flag removes the names. The
  primary's address arrived as a bare line, the reading found no primary on a
  machine that was plainly replicating, and the role was right only because an
  IPv6 value happens to contain colons.
- **MariaDB spells an IPv6 prefix as a host pattern.** It takes an address and a
  netmask in a grant for IPv4 only, so authorizing a `/64` can only be written
  `2804:710:d0:5:%`. `inspect` read that back off a real primary and the schema
  refused it, so the description `inspect` wrote did not validate. A test now
  asserts the property directly: every origin the reading can produce is one the
  schema accepts.

### The rule that had to be written down, not only coded

A declared replica against an observed primary is drift that **must never be
corrected automatically**, because demoting a primary destroys everything
written to it since the replica last agreed. The line carries the warning, its
mirror image carries its own, the `note` travels in the JSON so confconsole
shows it without reproducing it, and `docs/diff.md` states it as a rule of the
project. `keel diff` writes nothing anywhere, which is what makes saying so
cheap today; it is written down for the phase that will configure replication.

A field the declared role has no use for is `not compared`: a standalone may
carry the authorizations it will need as a primary, which is decision 0009's
rule for the settings of a feature that is off. Where the declared and observed
roles disagree, the role line carries the drift and the field it governs is
`unknown`, so one fact produces one line.

### Proved on machines

Two containers from the published `mariadb` layer and one from the published
`postgresql` layer, on `mirror.keellinux.org`, with keel 0.3.2 built from the
branch installed in each, and replication set up by hand with no help from keel:
`MASTER_USE_GTID=slave_pos` on the MariaDB pair, `replicaof` on a Redis pair, a
row written on the primary read back on the replica, and `master_link_status:up`.

| Machine | `inspect` | `diff` |
| --- | --- | --- |
| mariadb appliance as it boots | `standalone`, `listen` `127.0.0.1, ::1` | 10 same, 0 drift, exit 0 |
| the same machine, replication by hand | `replica`, primary `2804:710:d0:5:bc:24ff:fe25:b2` port 3306 | 1 drift, exit 14 |
| the other node | `primary`, `allowed_from` `2804:710:d0:5:%` | the never-corrected warning on a description saying `replica` |
| postgresql appliance | `standalone`, `listen` `127.0.0.1, ::1` | |
| redis, `replicaof` by hand | `replica`, primary `...fe25:b2` port 6379 | |
| the same container while it also had PostgreSQL | not inferred: two servers, the description holds one | |

Full output is on [issue 25](https://github.com/Keel-Linux/keel/issues/25).
The three containers were removed afterwards.

### What this leaves

- Phase 3 of 0013, primary and replica configured for real, now has its
  vocabulary and its reading. The two node gate that landed today
  (`73290a8` above) is the other half of what it needs.
- A machine running two database servers, which keel-nodebb will be once it
  carries Redis and a SQL engine, is not describable: the description holds one
  `database.server`. `inspect` says so instead of picking one. Deciding whether
  that becomes a mapping keyed by engine is a maintainer decision and belongs in
  0013 before phase 3 touches it.
- `secrets.db_password` is still triggered by `/etc/mysql` or `/etc/postgresql`
  existing, while the database probe uses the server binary, which is the
  sharper test. Worth reconciling, and deliberately not done inside this issue.

## A WordPress appliance that installs itself, published (2026-09-27)

`wordpress` is on the mirror, on the `mariadb` layer, and a container booted
from it is serving. Issue [keel-wordpress#1][wpi1], pull requests
[keel-wordpress#2][wppr] and [apt#10][aptpr].

[wpi1]: https://github.com/Keel-Linux/keel-wordpress/issues/1
[wppr]: https://github.com/Keel-Linux/keel-wordpress/pull/2
[aptpr]: https://github.com/Keel-Linux/apt/pull/10

### The layer

| | |
| --- | --- |
| size | 101,184,601 bytes |
| sha256 | `c9e33fa1ee5216e96b5c789aeaf9162812300ddb633493bf4b8e95fdc78bd7a0` |
| parent | `mariadb` `0adca434`, itself on `core` `7acf2c53` |
| product commit | `b4e0a0c` |
| common commit | `897ad4c` |
| `units` | `none` |
| audited | `/root/audit-layers.sh`: every package installed, no build time `systemctl` or `service` shim, inithooks 2.3.6+keel4, confconsole 2.2.3+keel2, keel 0.2.1 |

Published with `bin/keel-publish-mirror 2026-09-27`; `keel verify` reports
`6 checked, 6 ok`. Verified from a workstation over IPv6: the manifest, the
`.sha256` and a `content-length` of 101,184,601 on
`https://mirror.keellinux.org/layers/wordpress.tar.zst`.

**The parent is `mariadb` on purpose and it will move.** `apache-php` is being
extracted by other work; when it lands this appliance is rebuilt on it, which
is a new digest and nothing else, because layers are content addressed. The
README says so and so does `.github/workflows/tests.yml`, which are the two
places that name the parent.

### What the recipe changed

The repository was the untouched upstream fork. Its `conf.d/main` installs
WordPress while the image is being built, with `DB_PASS=turnkey` and
`ADMIN_PASS=turnkey` written into the recipe, so every machine built on the
layer has those two passwords in a file anyone can read. The layer now carries
no credential at all: no `wp-config.php`, and a database account created with
a hash no input produces, which is how the parent layer publishes its own
administrative account.

`firstboot.d/40wordpress` completes the installation from
`/etc/keel/instance.yaml`: the site title from `app.options.site_title`, the
administrator from `app.options.admin_user` and `secrets.app_password`, and
the database password from `secrets.db_password`, which the parent layer's
`35mysqlpass` has already given to the `wordpress` account named in
`app.options.db_user`. One declaration serves both layers, which is what that
field was put there for.

Neither password is ever an argument of another process: `wp-config.php` is
written by a shell function and the administrator's password is set through
the environment of a `wp eval-file`. The hook then asks the site to
authenticate that account, and to refuse a wrong password, before it lets
Apache serve anything.

`wp-config.php` derives `WP_HOME` and `WP_SITEURL` from the `Host` header of
each request instead of reading them from the database. An appliance does not
know its address when its layer is built, and a WordPress whose recorded site
URL is not the one it is reached by answers a permanent redirect to the
recorded one: a machine reached by its IPv6 literal would send the visitor to a
name that does not resolve. The salts are generated on the machine, because a
first boot must not need the internet.

`turnkey/lamp` is not included. It brings Adminer, and Adminer brings a second
first boot hook at 35 reading the same `DB_PASS` for an account this appliance
does not use; the database is administered through `webmin-mysql` in the panel
Core already carries.

### What the boot test proves

Against the published chain, on the build host and on the CI runner, every
first boot hook from `01ipconfig` to `98finalize` completes:

```
boot-test: port 443 answered 200, title 'Keel WordPress boot test'
boot-test: port 80 answered 200, title 'Keel WordPress boot test'
boot-test: the installer is not offered and the page is a WordPress site
boot-test: wp-config.php names 'wordpress' as 'wordpress' on the local database
boot-test: wp-config.php carries the declared secrets.db_password
boot-test: the database answered: wordpress@localhost	1	1
boot-test: the wordpress database, the wp_users table and the wordpress account all exist
boot-test: the login was accepted and set a wordpress_logged_in_ cookie
boot-test: /wp-admin/ answered 200 with the dashboard for the logged in admin
boot-test: a wrong password was refused
boot-test: https://archive.keellinux.org trixie is enabled and verified with /usr/share/keyrings/keel-archive-keyring.gpg
boot-test: apt-get update read https://archive.keellinux.org trixie and verified its signature
boot-test: apt takes inithooks from https://archive.keellinux.org at priority 1001, candidate 2.3.6+keel5
boot-test: keel-transition is not in the image, which is what makes the next step a proof
boot-test: the keel-transition archive is 13836 bytes
boot-test: apt fetched keel-transition from https://archive.keellinux.org, against the digest of the signed index
boot-test: apt fetched and reinstalled keel-archive-keyring 0.1.1 from https://archive.keellinux.org, dpkg configured
diff: 6 same, 0 drift, 1 unknown, 5 not declared, 4 not compared
boot-test: wordpress boot test passed
```

The login is a POST with a cookie jar and the verdict is the
`wordpress_logged_in_` cookie, then `/wp-admin/` with that cookie, then the
same POST with a wrong password required to be refused. Fetching the login page
proves nothing, and a check that only ever tries the right password cannot tell
a working login from a site that lets anybody in.

The one `unknown` is `network.interfaces.eth0.ipv6.method`, the documented
offline limitation the other appliances record; exit 13, no drift.

### The update half, the defect it found, and what the test asks now

`apt-get update` against our signed archive works with signature verification,
and that is proved on the booted machine. Getting there turned up a real
defect and one badly posed test.

`keel-archive-keyring 0.1.0`, which the archive offered and every published
layer carried until tonight, ships **only the revoked signing subkey**
`694DE5E8`. Against the live archive:

```
# gpgv --keyring .../keel-archive-keyring.gpg InRelease
gpgv: using EDDSA key 03041024F4B2C0C2F42DDDEA04906EAB77513310
gpgv: Can't check signature: No public key
```

The package whose whole job is to let a machine verify the archive could not.
`keel-transition 0.1.1` fixes it and had been merged on `main` since 01:39 and
never built. It was built and published, and the layer rebuilt on it.

`inithooks 2.3.6+keel5` was in the same state: merged at 03:23 this morning,
the fix for "a log line must never be able to kill the job", never built. Both
are now in the signed `trixie`, which also carries `keel-transition 0.1.1`.

The badly posed test was mine. The first version required the archive to offer
a version **newer** than the image. That is not a property of the appliance,
it is a property of what the archive holds on the day the test runs, and the
only two ways to keep it true are to invent a release or to ship the image
deliberately stale. Both are lies told to make a test pass, and measurement
showed the second is also dangerous: `/etc/apt/preferences.d/keel` pins our
origin at 1001, the priority that downgrades, so an image ahead of the archive
had

```
Installed: 0.1.1
Candidate: 0.1.0
The following packages will be DOWNGRADED:
  keel-archive-keyring
```

which would have put the revoked keyring back. The rule worth keeping is the
one that follows: **an image must not carry a project package the signed
archive has not got**, and the policy check is where that now shows up.

So the test proves the path, in four steps that are all true today: the
signature check on `apt-get update`; `apt-cache policy` showing a project
package the image carries with our archive as the source of its candidate at
the appliance's own pin priority; `apt-get download keel-transition`, which
the image has not got, coming down against the digest of the signed index; and
`apt-get install --reinstall` of a project package the image has, downloaded
again and put through dpkg.

All four stay inside our archive, and the reason is worth writing down because
it cost a red gate to find. The CI runner has no IPv4 route out, so a container
there reaches our archive, which is IPv6, and nothing of Debian's:

```
W: Failed to fetch http://deb.debian.org/debian/dists/trixie/InRelease
   Unable to connect to deb.debian.org:http:
keel-transition : Depends: gpgv but it is not installable
```

`gpgv` is not in the image because Debian 13's apt verifies with `sqv`. So
installing `keel-transition` outright, which is what an operator does and what
worked on the build host, wants one package from Debian, and a test step that
needs it measures the runner's network instead of the appliance.

### The container left running

`wordpress-demo` on the build host, macvlan on `eth0`, address
`2804:710:d0:5:3a19:a54a:de1a:7507`, autostart on. Booted from the published
layer, first boot complete, no failed hook. `http://[addr]/` and
`https://[addr]/` both answer 200 with the title `Keel Linux WordPress`, the
installer is not offered, and a real login from inside the container gets a
session cookie and a 200 dashboard. The three secrets are
`/etc/keel/secrets/{root,db,app}_password` inside it, mode 0600.

`keel diff --spec /etc/keel/instance.yaml` on the machine is its own view of
itself.

### Notes for whoever picks this up

- The `keel` layer cache keeps every version it has seen and `keel assemble`
  refuses when two match a name (`several versions in cache, pass --sha256`).
  Rebuilding the same layer twice in a night hits it; the superseded copies
  are in `/root/wp-cache-superseded` on the build host.
- The build ran with `FAB_PATH=/turnkey/fab-keel`, which `keel-release` now
  pins, so this layer records `common_commit 897ad4c` while `core` and
  `mariadb` record `b60dd230`. That is the state STATUS already describes and
  not something this work changed.
- `/root/wp-rebuild-backup` and `/root/wp-rebuild-backup2` hold the two
  superseded layer builds of tonight and can go once the published one has
  been exercised.

## 2026-09-27 (later still): cloud mode for MariaDB, the acting half

Issue [keel-mariadb#9](https://github.com/Keel-Linux/keel-mariadb/issues/9) is
the acting half of decision 0013 phase 3, on top of the vocabulary and the
reading that landed earlier today. Five pull requests, all open and green:

| Repository | PR | What it is |
| --- | --- | --- |
| keel | [#29](https://github.com/Keel-Linux/keel/pull/29) | A prefix and the host pattern MariaDB holds are one origin |
| keel | [#30](https://github.com/Keel-Linux/keel/pull/30) | `apply` configures a MariaDB node in the role it declares |
| keel | [#31](https://github.com/Keel-Linux/keel/pull/31) | `keel database promote` |
| confconsole | [#10](https://github.com/Keel-Linux/confconsole/pull/10) | The Instance menu offers a database mode |
| keel-mariadb | [#10](https://github.com/Keel-Linux/keel-mariadb/pull/10) | The gate configures both nodes from their descriptions |

Stacked in that order, because #30 needs #29's origin translation and #31 needs
#30's refusal. Coverage: keel **100 percent over 849 tests** (threshold 95),
confconsole **100 percent over 379 tests** (threshold 100), keel-mariadb
`boot-test-lib.sh` **100 percent (285/285)** under kcov over 75 bats tests,
99.71 percent (349/350) over the three measured shell files.

### What apply does, per role

One drop-in, `/etc/mysql/mariadb.conf.d/99-keel-database.cnf`, carries
`server_id`, `bind-address` from `listen` and `skip_name_resolve`, and the
server is restarted **only when that file changed**, because none of the three
is settable while it runs. A primary adds `log_bin` and `binlog_format`, and a
grant of `REPLICATION SLAVE` to `repl` per entry of `allowed_from`; an origin
the description no longer names has its account dropped, because `inspect`
reads the authorizations off the server and one left behind drifts for ever. A
replica gets `CHANGE MASTER TO ... MASTER_USE_GTID=slave_pos`, behind the
refusal below, and is left alone when it already replicates from the declared
endpoint, which matters because apply runs at every boot.

The replication account name is a constant and not a field. Both ends must
name the same account, and a field each operator sets on their own machine is
a way to end up with two machines that cannot talk.

### The four properties, as branches and not as prose

1. **Becoming a replica destroys the local database.** The refusal is the
   default: apply refuses unless the server holds no database but its own,
   refuses when it cannot be asked what it holds (not knowing is not
   permission), and refuses to point a replica at a different primary. The
   override is `--destroy-local-database` in that invocation; nothing else in
   keel passes it and the first boot hook does not, so the worst a first boot
   can do is build a replica out of a database that holds nothing.
2. **A primary holds authorizations, not replicas.** A prefix that stops
   inside a group, a `/56`, is refused rather than widened or narrowed.
3. **Promotion is a separate act**, `keel database promote`, and apply refuses
   both directions that would need one.
4. **No automatic failover.** Nothing in the phase looks at another machine,
   and every cloud screen in the console says so in a line the operator cannot
   miss.

### The console

Instance gains Database mode: Standalone, or Cloud splitting into Primary and
Replica, with Promote this replica as a fourth entry under Cloud. The screens
hold no decision: `dbscreen` collects the fields, writes them into the
description and hands it to keel, and the refusal an operator confirms is
keel's own words. What the operator typed is staged beside the description and
given to `keel spec validate` before it replaces it, so a value that would not
load cannot replace one that does.

### Proved on machines, and what that found

Two containers from the published `mariadb` layer on the build host, keel 0.3.5
built from the branch installed in each, both configured from their own
descriptions with nothing done by hand: **61 seconds end to end**. The refusal
first, on a real server, then the primary, then the replica, then `keel diff`
clean on both, then a row written on one read from the other over IPv6.

Four defects the bench found that no fixture could:

- **Every appliance built from `core` has the same machine-id.** Both nodes,
  and both live appliances on the host, read
  `f0e97605ab594989b4d78f4a126b5b37`, so both nodes took the same `server_id`,
  which is the one thing that stops replication outright. The derivation now
  mixes in the addresses the server answers on; the layer shipping a
  machine-id is a defect of its own and is now in `docs/traps.md`, for
  `buildtasks`' container patch to fix.
- **`GRANT ALL PRIVILEGES` is an authorization to replicate.** ALL carries
  `Repl_slave_priv`, so the test's administrative host row made the replica
  read as a primary, and apply refused to demote it. The refusal was right and
  the grant was wrong: `SELECT` on the one database is what the proof needs.
- **A prefix cannot go in a grant.** The description carries
  `2804:710:d0:5::/64` and the account has to be `'repl'@'2804:710:d0:5:%'`;
  the test's own account helper needed the second form and was handed the
  first.
- **The confirmed line said nothing was changed.** With
  `--destroy-local-database` the plan repeated the whole refusal, remedy
  included, after dropping two databases. The reason and the remedy are two
  strings now.

### What this leaves

- The `appliance / build-and-boot` gate needs a published `mariadb` layer
  carrying keel >= 0.3.5, so it goes green once the three keel pull requests
  merge and a release is staged. Nothing was published today: the proof used
  `--keel-deb`, a new boot test option for exactly this order of work.
- PostgreSQL and Redis follow the same shape in their own repositories, and
  `keel.system.dbmariadb` is the one table they each add a sibling to.
- Seeding a replica from a backup of a primary that already held data is still
  the operator's step. `gtid_slave_pos` empty means from the start of the
  primary's binary log, which is honest only because of the refusal.

## 2026-09-27 (later still): the first components leave the shared tree, and the layer LAMP and LAPP will share

Decision 0010's prerequisite landed earlier today (`bt-layer` records `units` in
the layer manifest and subtracts the parent's), and 0013's catalog section says
what to do with it: a database is a component, not a parent layer, so LAMP and
LAPP can be children of one `apache-php`. Three repositories were created for
that, and six pull requests are open and green.

| Repository | PR | What it is |
| --- | --- | --- |
| fab | [#6](https://github.com/Keel-Linux/fab/pull/6) | Package as 1.1.1+keel2, so the build host gets the unit slots |
| unit-mariadb | [#1](https://github.com/Keel-Linux/unit-mariadb/pull/1) | The MariaDB component, out of the shared tree |
| unit-postgresql | [#1](https://github.com/Keel-Linux/unit-postgresql/pull/1) | The PostgreSQL component, out of the shared tree |
| keel-mariadb | [#11](https://github.com/Keel-Linux/keel-mariadb/pull/11) | Compose the component instead of including `common` |
| keel-postgresql | [#7](https://github.com/Keel-Linux/keel-postgresql/pull/7) | The same, and the bind addresses move with the server |
| keel-apache-php | [#1](https://github.com/Keel-Linux/keel-apache-php/pull/1) | The shared web layer, with its boot test |

Nothing is merged: merging needed a permission this session did not have, so
the six are waiting. Coverage: unit-mariadb **100 percent (17/17)** over 20
bats tests, unit-postgresql **100 percent (17/17)** over 23, keel-apache-php
**100 percent (177/177)** over 45. Each has `main` protected on
`tests / coverage` and `package / changelog`, both required, merge commits only,
squash and rebase off.

### The name, and why it is not keel-

`unit-mariadb` and `unit-postgresql`. Decision 0006 gives appliances the
`keel-` prefix and leaves infrastructure unprefixed, and a component is
neither: not an appliance, and not a fork of an upstream repository. `unit-`
names the artefact in the vocabulary of the build system that consumes it, and
the name after the dash is the directory under `unit.d`, which is the name the
manifest carries:

    keel-linux/unit-mariadb  ->  unit.d/mariadb  ->  units mariadb@1.0.0

The components are `mariadb` and `postgresql`, not `mysql` and `pgsql`, because
that is what the server, the layer and the appliance are called.

### The equivalence measurement, and the fourth build that was needed

Four builds per component, not three. The three of the 0010 experiment
(control, unit, control again for the noise floor) plus one more: the recipe's
changelog entry, which `require-changelog` insists on, is turned by fab into
the release package `turnkey-<layer>-19.0`, so it changes the package list and
three files by itself. The fourth build is the shared tree plus that entry
alone, which measures the difference instead of arguing it.

| | packages | files | symlinks | noise floor | outside it |
| --- | --- | --- | --- | --- | --- |
| mariadb | 438, identical | 35,315 | 3,380, identical | 179 | **0** |
| postgresql | 430, identical | 37,439 | 3,802, identical | 13 | **1** |

All at `SOURCE_DATE_EPOCH=1700000000`, fab 1.1.1+keel2, common 897ad4c, parent
`core` `7acf2c53`, 102 to 126 seconds a build. No path exists on one side and
not the other in any pair.

The mariadb noise floor is 173 files under `/var/lib/mysql/**` plus six already
known: `/etc/webmin/mysql/config`, `/var/webmin/module.infos.cache`,
`/var/log/alternatives.log`, `/var/log/webmin/webmin.log`,
`/var/cache/ldconfig/aux-cache`, `/root/.wget-hsts`. The postgresql one is 6
files under `/var/lib/postgresql/**` plus the same shape, including the
snakeoil key and certificate. The unit build differs from the control by
exactly the files by which the control differs from itself.

The one path outside the noise floor, in postgresql, is
`/etc/postgresql/17/main/postgresql.conf`, and it is one line:

    - listen_addresses = '::1,127.0.0.1'	# set by conf.d/main of keel-postgresql
    + listen_addresses = '::1,127.0.0.1'	# set by the postgresql component

The value is byte identical and `pg_hba.conf` is identical. Last night's fix
moved into the component on purpose: binding is decided by whoever installs the
server, and LAPP will carry the component without carrying that recipe, so a
fix living in the recipe would have to be copied. `conf.d/main` keeps the check
that the built image has the line, so the component is verified by the recipe
rather than trusted by it.

### What the slots were for, in practice

- **`conf-vars` is used, once.** `PGSQL_PASS` is read by the PostgreSQL conf
  script, and `_CONF_VARS` is settled before any unit is looked at, so without
  the slot the variable would be dropped. `make debug` on the unit build:
  `UNIT_CONF_VARS = PGSQL_PASS`.
- **`MYSQL_PASS` was not carried.** It was written in one line of
  `mk/turnkey/mysql.mk` and read nowhere, here or in the recipe. A dead
  interface is not extracted.
- **No removelist was needed.** `removelists/mysql` is 0 bytes and there is no
  `removelists/pgsql`. The slot exists; neither component uses it.
- **The order inversion of the 0010 experiment is still harmless**, and now for
  a stated reason rather than by luck: the recipe's overlay reaches the tree
  twice, through `COMMON_OVERLAYS` and again as `ROOT_OVERLAY` after the units,
  and no path of either component's overlay is a path of its recipe's.

### apache-php, and what its boot test proves

`bt-layer apache-php --parent core`: 129 seconds, 492 packages, 37,362 files,
3,540 symlinks, 56,133,883 bytes, sha256 `b9dd64db`. `bt-layer` put
`turnkey.d/zz-ssl-ciphers` into the child conf list by itself, because
`conf/apache-ssl` carries the mark, which is this morning's buildtasks fix
doing its job unprompted.

What is in it is the intersection of the two upstream stacks: Apache with
mod_php, php-cli, mod_security2, mod_evasive, mod_perl2, the Webmin modules for
Apache and php.ini, Adminer with libjs-jush, Composer, the web control panel
assets, the shared conf scripts, and the default site serving `/var/www` on 80
and 443. What is not: the database unit, the Adminer configuration that names a
database, the landing page, the confconsole overlay per stack, each stack's
extra drivers, and LAMP's Upgrade header.

The boot test, on a container assembled from `core` plus the layer, every
request to the container's global IPv6 address, 25 seconds from boot to
verdict:

```
boot-test: apache answered 200 on port 80 over IPv6
boot-test: apache over TLS answered 200 on port 443 over IPv6
boot-test: PHP executed ('PHP Version' in the body of /phpinfo.php)   [80 and 443]
boot-test: the CGI handler ran /cgi-bin/test.cgi
boot-test: adminer answered with its own page on port 12322
boot-test: webmin-apache is installed
boot-test: webmin answered 200 on port 12321
keel diff: no drift, but a declared field could not be observed offline
boot-test: apache-php boot test passed
```

Serving PHP as source has a verdict of its own, because a web stack that
publishes what its pages contain is a worse failure than one that does not
answer. The first run of the test failed and the failure was the test's:
Adminer's vhost opens with `SSLEngine on`, so 12322 is TLS only and plain HTTP
there is answered 400 by Apache, not by Adminer.

### What this leaves, and two things to know about the build host

- **The six pull requests need merging**, then `keel-release` for the three
  layers and the maintainer's signature. Nothing was published: the staged
  `postgresql` layer was restored to the published `d5220c56` after the
  measurement, and `apache-php` is staged in `/mnt/builds/layers` unsigned.
- **fab on the build host is 1.1.1+keel2 now**, installed from the branch of
  pull request 6 because the unit slots live in `share/product.mk`, which a
  build reads from the installed package. Every layer built on that host from
  now on records `fab_version 1.1.1+keel2`.
- **A `keel-release mariadb` run at 17:54, not this work's, rebuilt that layer
  in the staging directory** (sha256 `974fa6bb`) and its `keel verify` refused
  the chain, because `wordpress.manifest` still names `0adca434` as its parent.
  The published files are kept in `/root/mariadb-prerebuild-backup` and in
  `mariadb.manifest.prev`. Whoever owns that release should decide whether to
  publish the rebuild and rebuild `wordpress` on it, or restore the published
  layer.
- **The assembly step is still a clone.** Materialising `unit.d` from the pins
  a recipe declares is the piece 0010 names as work of the project; today
  `README.rst` documents the clone, `unit.d/` is in `.gitignore`, and the layer
  manifest is the record of what a build applied.
- **The boot test library now has five copies.** This is the fourth caller the
  STATUS entry of this morning named, so moving its shared half into
  `keel-linux/.github` is due before LAMP and LAPP add a sixth and a seventh.

## The build verifies the staging archive, and the chain was rebuilt on it (2026-09-27, evening)

Tracker#7 closed. The staging distribution was signed on 2026-09-27 and
verification never landed, so a layer build printed

    W: OpenPGP signature verification failed: file:/srv/keel-apt/repo
       trixie-staging InRelease: Missing key
       8CFD1A4841448B2227341CEB202CACBD0E97090A

and installed inithooks, confconsole and keel unverified, because the source
entry said `[trusted=yes]`, which switches verification off and turns every
failure into a warning.

### How the build verifies now, and how it fails

Four things, in all four recipes that copy the archive into their bootstrap
(keel-nodebb, keel-mariadb, keel-postgresql, keel-wordpress):

1. the public half of the staging key is installed into the build tree as
   `/etc/apt/keyrings/keel-staging-keyring.asc`, from
   `/srv/keel-apt/keys/keel-staging-keyring.asc`, which `bin/publish` of
   `keel-linux/apt` now writes on every signed publication, from the same file
   whose contents it already checks `SignWith` against;
2. the source entry names it through `signed-by` and nothing anywhere says
   `trusted=yes`;
3. `apt-get update` runs with `--error-on=any`, so a warning is an error;
4. `bin/keel-archive-check` makes the same checks itself with `gpgv`, at the
   bootstrap and again on the tree that is about to be configured, which is a
   step where no `apt-get update` runs at all.

Measured against the real archive in a scratch apt root before writing any of
it, which is how the table below is evidence rather than expectation:

| tree | apt |
| --- | --- |
| `[trusted=yes]`, no keyring | `W: ... Missing key`, exit 0, packages installed |
| `signed-by`, no keyring | `E: The repository ... is not signed`, exit 100 |
| `signed-by`, the wrong key | `E: The repository ... is not signed`, exit 100 |
| `signed-by`, the staging key | `Get:1 ... InRelease`, exit 0 |

So the answer to "how does it fail" is: apt exits 100 the moment `signed-by`
names a keyring it cannot verify with, and `bin/keel-archive-check` exits 1
with a `FATAL [archive-check <step>]` line before that, naming which of the
five conditions failed. Both builds tonight printed, twice each:

    [archive-check bootstrap] .../InRelease verifies against
    8CFD1A4841448B2227341CEB202CACBD0E97090A, nothing is trusted unverified

The keyring does not reach the image. The conf script removes it with the
source entry and the copy of the archive; `common/removelists-final/turnkey`
removes all three whatever a recipe does; `conf.d/zzz-keel-archive` of the
wordpress recipe refuses to enable the appliance's own source while either is
still there; and the wordpress boot test now reads the assembled rootfs and
fails if any of the three is present. Proved on the two layers published
tonight: absent from both rootfs trees, and both delta tarballs carry the three
paths as whiteout entries, which is the delta format saying "removed".

### One thing the strict version would have broken

The first version refused a `trusted=yes` on any apt source in the build tree.
The captured pool of decision 0012 sets `Trusted: yes` on purpose, for a
`file:` index generated on the build host whose digests `keel-pool verify`
checks against the same values apt does, so that rule would have failed every
pinned build. `/srv/keel-pool/current` does not exist at the moment, which is
the only reason tonight's rebuild did not hit it. What is refused now is a
source that names the project archive and switches verification off
(`KEEL_ARCHIVE_PATH`, overridable). Four more pull requests, all green.

### The rebuild the issue was blocking

`keel` 0.3.5 carries the database vocabulary, the role configuration and
promotion; the published `mariadb` layer carried keel 0.2.1, so the two node
replication gate on keel-mariadb#10 failed with `database: unknown top level
key` (keel exits 3 at validation where the gate wants the refusal, 16).

Both layers were rebuilt and published together, in order, from their default
branches with the verification in place:

| layer | published before | now | template |
| --- | --- | --- | --- |
| `mariadb` | `0adca434` | **`c1d6fe68`** | `debian-13-keel-mariadb_19.0-3_amd64` |
| `wordpress` | `c9e33fa1` | **`c09dc984`** | `debian-13-keel-wordpress_19.0-3_amd64` |

`wordpress.manifest` names `parent_sha256 c1d6fe68...`, so the chain is whole.
`keel verify` reported `6 checked, 6 ok, 0 unverified, 0 mismatch, 0 invalid`
against the staged tree before publication and again against
`https://mirror.keellinux.org` afterwards. The new `mariadb` layer carries
`keel 0.3.5`, and `conf.d/main` raises the floor for it from 0.2.1 to 0.3.5,
so a build whose archive is stale fails instead of shipping a layer whose whole
point does not work.

`bin/keel-release --resume --date 2026-09-27 all` was the command, not
`--rebuild`, which rebuilds every layer of the chain including `core` and would
have orphaned everything else. A single layer is forced by making it not
current, which is what moving its manifest aside does. The run refused twice
before it worked, both times correctly: first because the staged tree still
held the orphaned `wordpress` layer (`keel verify` exit 6 at the first
appliance, before any build), and the parked copies then turned up in the
signed `MANIFEST` because they were parked inside the release directory. They
now live in `/root/wordpress-prerebuild-backup`, beside the existing
`/root/mariadb-prerebuild-backup`, and `MANIFEST` was re-signed clean with
`--sign-only`.

### The gate, and the merges

`appliance / build-and-boot` on keel-mariadb#10 is green against the rebuilt
layer: both nodes booted, the refusal happened on the replica that held
`operatordata` with nothing changed, the primary was configured, the replica
reported `Slave_running ON`, the primary confirmed `'repl' is granted from
fc42:...:%`, and `keel diff` read the whole `database.server` section as
`same`. That is cloud mode proved on a running pair rather than merged code.
Pull request 10 is merged. `appliance / build-and-boot` was already a required
status on `main` there, with `strict` and `enforce_admins`, so nothing had to
be changed; it is recorded here because it was asked for.

Merged tonight, all with merge commits and green gates:

| repository | pull requests | coverage after |
| --- | --- | --- |
| `common` | #4 | 100 percent, unchanged |
| `apt` | #11 | 99.55 percent total, `lib/publish.sh` 100 (79/79) |
| `keel-mariadb` | #12, #13, and #10 | 99.75 percent (403/404), 127 bats tests |
| `keel-postgresql` | #8, #9 | 100 percent (264/264), 92 bats tests |
| `keel-nodebb` | #11, #12 | 99.66 percent (297/298), 134 bats tests |
| `keel-wordpress` | #4 | 99.07 percent (535/540), 196 bats tests |

`bin/keel-archive-check` is 100 percent (54/54) over 27 bats tests in all four
recipes, and every threshold is the one already committed: 95, 100, 95 and 97.

### Four things found on the way, three of them now issues

- **The same block is in four recipes**, and tracker#7 was the second defect
  that had to be fixed four times. It belongs in `keel-linux/common`, as
  `mk/keel/staging-archive.mk` plus `bin/keel-archive-check` and its bats file,
  next to the removelist that already undoes it for every recipe at once. The
  staging key's fingerprint is currently written down in four Makefiles, so a
  key rotation is a four repository change. Filed as **tracker#8**, with why it
  was not done tonight: a five repository refactoring in front of a rebuild
  that was blocking a merge.
- **keel-nodebb required a check no job produced.** `package / changelog` was
  in its branch protection and its workflow had no `package` job, so every pull
  request there was blocked for good. Added in keel-nodebb#11.
- **keel-wordpress never tests its default branch.** It has no `main`; its
  default is `master`, and its workflow says `push: branches: [main]`. Pull
  requests are gated, the branch is not. Filed as **tracker#9**.
- **`publish_commit` never committed the staging keyring.** A staging
  publication copied `keel-staging-keyring.asc` into the Pages checkout and
  left it untracked, so the key that clients of the staging distribution need
  was never committed. Fixed in apt#11; it is still untracked on the build host
  and the next `bin/publish --staging` will add it.

The demonstration was not disturbed: `wordpress-demo`, `forum` and `forum2` are
running, and the demo answers 200 on port 80 and on port 443 over IPv6 after
the publication, which it would whatever the mirror held, because it runs from
an assembled rootfs.

## 2026-09-27 (later still): LAMP and LAPP as children of apache-php, and what the measurement said

The payoff of the composition work, and its test. Decision 0013's layer model
is now built: `apache-php` is the shared web layer, the database is a fab unit,
and each stack is a child of the web layer carrying its own database
component. Two artefacts per stack, split by content and never by topology.

| Layer | Parent | Units | Packages |
| --- | --- | --- | --- |
| lamp | apache-php | mariadb@1.0.0 | 520 |
| lamp-client | apache-php | none | 507 |
| lapp | apache-php | postgresql@1.0.0 | 515 |
| lapp-client | apache-php | none | 505 |

Both artefacts of a stack are built from one commit of one repository, in two
product directories, and the only difference between those directories is
whether `unit.d/<engine>` was cloned into it. Nothing in either recipe asks
which artefact is being built by name: `conf.d/main` reads what dpkg says the
image contains, because a makefile variable says what was asked for and dpkg
says what happened.

`lamp-client` and `lapp-client` are strict subsets of their server siblings:
13 and 10 packages fewer, every one of them the server closure, and none of
their own.

### The equivalence measurement, and why the third build is the point

Against a monolithic build of the same stack on `core`, measured on the
assembled root rather than the delta, with the control built twice so the
comparison has a noise floor. All builds at `SOURCE_DATE_EPOCH=1700000000`,
`common` 6803422, fab 1.1.1+keel2, `core` 7acf2c53, `apache-php` b9dd64db.

| | control, run A | control, run B | composed |
| --- | --- | --- | --- |
| LAMP packages | 517 | 519 | 520 |
| LAMP files | 38,989 | 39,031 | 39,034 |
| LAMP symlinks | 3,565 | 3,594 | 3,594 |
| LAPP packages | 510 | 510 | 515 |
| LAPP files | 41,219 | 41,219 | 41,301 |
| LAPP symlinks | 3,985 | 3,985 | 4,023 |

**The LAMP control is not deterministic.** Two runs of the identical recipe
differ by two packages, `php-json` and `php8.4-phpdbg`, 198 files, 42 paths and
29 symlinks. Both packages arrive through composer's dependency closure and
apt does not resolve it the same way twice. The LAPP control happened to be
stable across its two runs (16 files differ, no path and no symlink), which is
luck rather than a property: the same alternative resolution is involved.

That is the instrument decision 0012 exists to sharpen, and it is the whole
reason a control is built twice. Without run B, the composed LAMP's two extra
PHP packages would have looked like a finding.

**Read against control run B:**

| pair | packages | files differing | paths on one side | symlinks |
| --- | --- | --- | --- | --- |
| LAMP control vs control | 2 | 198 | 42 | 29 |
| LAMP control B vs composed | 1 | 182 | 3 | 0 |
| LAPP control vs control | 0 | 16 | 0 | 0 |
| LAPP control B vs composed | 5 | 36 | 82 | 38 |

Every version of every shared package is identical in both stacks.

**Differences attributable to the unit form**, the control-vs-composed set
minus the control-vs-control set: LAMP **2 paths**, LAPP **20 paths**. Named:

- LAMP: `/etc/hostname` and `/etc/hosts`, which carry the product's own name,
  and the control has to be a differently named product to exist beside the
  real one (`lamp-mono` against `lamp`, read out of both trees).
- LAPP: the same two, plus 18 registries, caches and logs that record the
  package set or the order it was installed in: `/var/lib/dpkg/status` and
  `status-old` (five extra stanzas and nothing else), `triggers/File`,
  `/var/lib/apt/extended_states`, twelve `/var/lib/ucf/{registry,hashfile}*`
  (the `php8.4-mysql` and `php8.4-phpdbg` lines and nothing else),
  `/var/cache/man/index.db` (same size, a cache) and `/etc/webmin/webmin.acl`,
  which differs only in the order of the module list.

So: **zero attributable to the unit form in either stack**, once the control's
own name and the parent's package closure are accounted for.

### What the composed builds do carry that a monolith cannot

Not noise, and worth stating plainly, because it is a property of layering
rather than a defect:

- `turnkey-apache-php-19.0`, the parent layer's own release record. A chain
  records every layer it is made of and a monolith records one.
- The parent's dependency closure. `apache-php` resolved its plan before the
  stacks' packages existed, so it carries `php-json` and `php8.4-phpdbg`,
  which a monolith resolving once does not.
- And the one that is a real finding: **`apache-php` carries `php-mysql` and
  `php8.4-mysql`, so LAPP inherits a MariaDB driver.** `adminer` depends on
  `php-mysql | php-mysqli | php-pdo-mysql | php-sqlite3 | php-pgsql` and apt
  takes the first alternative. In the monolithic LAPP, `php-pgsql` was already
  in the plan and satisfied it, so no MySQL driver was installed. Putting
  Adminer in the shared layer therefore forces a database driver into the
  shared layer, and apt chooses MySQL's. `apache-php` should name the driver
  it wants explicitly instead of letting the alternative decide.

### The boot tests, which prove the stack rather than the ports

All four artefacts, on the build host, over each container's global IPv6
address, on `lxcbr0`. Of all four: Apache 200 on 80 and on 443, PHP executing
on both ports rather than served as source, the appliance's own page carrying
the mark and the mark served, the CGI handler running, Adminer answering with
its own page on 12322, the Webmin module the artefact is held to, Webmin on
12321, and `keel diff` clean.

Then the question that differs. `lamp` and `lapp` are asked whether the
database answers on `::1` and on `127.0.0.1` as the declared account with the
declared secret, which proves description, secret file, `DB_PASS`, hook,
account and server in one query. `lamp-client` and `lapp-client` are asked to
prove they have no database server: no package, no data directory, nothing
listening on the port, no process. Four ways, because each can be true while
the others are false, and an idle server in those artefacts would be the
cheapest failure to ship and the most expensive to find.

### A bug the boot test found that 100 percent coverage did not

The first `lamp-client` run exited after the PHP verdict with no message at
all. `bt_has_local_database` returns 1 for the artefact with no server, which
is an answer and not an error, and `bt_has_local_database "$x"; rc=$?` is not
exempt from errexit, so the verdict died at that line before it could print.
All 66 tests passed on that library, because `bats run` turns errexit off.

The idiom is `|| rc=$?` now, in both repositories, and the 67th test runs the
helpers in a script with `set -euo pipefail`. Worth adding to traps.md: a bats
suite cannot see a library that kills its caller, so a library used under
`set -e` needs one test that runs it under `set -e`.

Also corrected, because it changed the numbers: the first comparison read
`sha256sum` output with `join` on whitespace, and the one path in the tree
whose name contains a space, `setuptools/_vendor/jaraco/text/Lorem ipsum.txt`,
was split and counted as a difference in every pair. It is byte identical
everywhere. The LAMP figures are 198 and 182, not 199 and 183.

### Where the two recipes differ, which is the argument for the composition

The `Makefile` and `plan/main` of `keel-lapp` are `keel-lamp`'s files with the
database named differently: the same includes in the same order, the same
conditional on the unit, the same ports, and four packages filling the same
four roles (client, PHP driver, Perl DBI driver, Python driver). Diffed after
renaming, the substantive lines are identical and only comments differ.

`conf.d/main` is the same script with the same skeleton and exactly two blocks
that are not the same. Both are asymmetries between the two components, not
between the two stacks:

1. **The listen addresses.** `unit-postgresql` writes them inside its own conf
   script. `unit-mariadb` does not, so `keel-lamp` writes
   `99-keel-bind.cnf` itself and `keel-mariadb` carries the same file in its
   overlay: the setting exists twice on the MariaDB side and zero times on the
   PostgreSQL side, because there the component does it.
2. **The build time credential.** `unit-postgresql`'s conf script gives the
   superuser the password `postgres` when the build names no `PGSQL_PASS`, so
   every consumer has to undo it, as `keel-postgresql` and `keel-lapp` both
   do. The shared tree's `conf/adminer-mysql` uses a value from `mcookie` that
   nobody records, so `keel-lamp` has nothing to undo.

One further difference belongs to the shared tree: `conf/adminer-mysql` starts
the database to create an account, so it can only run in the artefact that has
a server, while `conf/adminer-pgsql` is two `sed` lines and runs anywhere.
Splitting it into a driver half and an account half would remove the last
structural difference between the two recipes.

None of the three argues against the composition. All three say the same
thing: the two components were extracted to different depths, and the recipes
are carrying the difference.

### What is proposed elsewhere and was not done here

- `unit-mariadb` should set its own bind addresses, as `unit-postgresql` does.
  One commit in the component, two deletions in its consumers. Left alone
  because `keel-mariadb` has the unit change in flight: its PR #11 is still
  open and the published `mariadb` layer still records `units none`, so LAMP
  and LAPP are the first layers in the project actually built with a unit.
- `common/conf/adminer-mysql` should be split into a driver half and an
  account half. `common` is shared and another change landed there tonight, so
  this is proposed and not made.
- `require-changelog` compares only the Debian revision in the parentheses, so
  a fork's first entry under a new upstream version cannot pass: master's top
  entry is `turnkey-lamp-18.1 (1)` and the new one is `turnkey-lamp-19.0 (1)`,
  and the check reports "1 is not greater than 1". The version did increase.
  Fixing it is a change to `keel-linux/.github`, which the audit of 2026-09-26
  called the highest blast radius in the organization, so it is reported and
  not made. It is the only red check on either pull request that is not
  waiting on publication.
- `keel-apache-php`'s workflow passes `roles: primary replica` to
  `test-appliance.yml`, booting two containers for a web layer with no
  replication, and its `tests/coverage.sh` still carries the PostgreSQL
  include pattern. Both look like copies from the database appliance.
- Neither unit has a `v1.0.0` tag, though four recipes now document
  `git clone --branch v1.0.0`. The pin resolves through the `version` file so
  the manifests are right, but the documented command does not work.

### The mirror currently serves a LAMP nobody can use

`https://mirror.keellinux.org/layers/lamp.manifest` is the monolithic layer of
2026-09-24: `parent core`, `parent_sha256 e08e8224`. The mirror's `core` is
`7acf2c53`, so that parent no longer exists there and `keel pull lamp` cannot
resolve. The appliance check caught it from the other side, refusing the job
because "the published lamp layer was built on 'core', the caller declares
'apache-php'". Publishing the new chain replaces it.

### Not published

The four layers are built, measured and boot tested on the build host and
none of them has been signed or pushed to the mirror. What publication would
put there is stated in the pull requests and in the report, for the
maintainer to approve first.


## Redis, the third engine, as a component and a standalone appliance (2026-09-28)

`keel-redis` was an untouched fork of the upstream recipe: Redis plus Redis
Commander on nginx, a Node.js runtime, pm2 and a landing page. It is now what
the catalog shape of decision 0013 asks for, the database layer, built on
`core` and carrying the server as the `unit.d/redis` component. Standalone
only: the cloud modes come next and in their own issue, and what this layer
adds for them is the reading they are built on.

| Repository | What landed | Pull requests |
| --- | --- | --- |
| `keel-linux/unit-redis` | new: the component, `plan`, `overlay/`, `conf`, `version`, tags v1.0.0, v1.0.1 and v1.0.2 | 1, 2, 3 |
| `keel-linux/keel-redis` | the recipe, rebuilt as a layer on `core`, against issue 1 | 2, 3, 4, 5 |
| `keel-linux/apt` | `redis core` in `conf/appliances`, and a test harness that reads that file | 12 |
| `keel-linux/tracker` | the Proxmox index is replaced by the last release published | issue 11 |

Coverage: `unit-redis` 100 percent on all three measured files, 129 lines,
70 bats tests. `keel-redis` 100 percent on all three it writes, 270 lines,
92 bats tests. Both thresholds are the measured numbers, committed.

### What the declared secret means on Redis, and why it is not requirepass

`secrets.db_password` renders to `DB_PASS`, the variable the MariaDB and
PostgreSQL hooks already read. On those engines it is a database account's
password. **Redis has no database account.** Its secret is one of two things,
and the vocabulary of 0013 leaves both open: `requirepass`, which is the
password of the built in `default` user, or an ACL user with a password of
its own. This component chose the ACL user, for two reasons that are
checkable properties rather than preferences.

**`requirepass` would also lock `INFO`.** `keel inspect` reads
`database.server.role` from `INFO replication` and `INFO cluster`, it never
reads a secret to get past a refusal, and docs/inspect.md already says a
Redis with `requirepass` set is reported as a role it could not infer. An
appliance that cannot say it is `standalone` cannot later say it is a
`primary` or a `replica`, which is exactly the seam the next issue builds on.
So the `default` account is left able to run one command, `INFO`, with no key
and no channel: inspect's three questions are answered without a secret, and
`GET` on any key is refused with `NOPERM`.

**`requirepass` lives in a world readable file.** The package ships
`/etc/redis/redis.conf` as `root:root 0644`, so the upstream appliance wrote
the Redis password where every local account could read it and shipped
`turnkey-redis-pw get` and a confconsole plugin to copy it into
`/root/redis_password.txt`. An ACL rule takes the **SHA-256** of a password,
so `/etc/redis/redis.conf.d/50-keel-secret.conf` holds a digest, `root:redis
0640`, and nothing on the machine can print the secret back. Both tools are
gone, with the hook that generated the password and the two that asked at the
console for the bind address and protected mode.

Before the first boot the account is published `off`, which authenticates
nothing whatever is sent: the same reasoning as the invalid password hash
`keel-mariadb` publishes its account with.

Configuration is added as fragments under `/etc/redis/redis.conf.d`, with one
appended line in the packaged conffile including them at the end of the file,
where Redis's own manual says an include belongs when it is meant to
override. The 110 kB conffile keeps every other default and every comment,
and a package upgrade has one line to ask about.

### The addresses

`bind ::1 127.0.0.1`, two literal addresses. Debian ships
`bind 127.0.0.1 -::1`, where the dash marks the address as optional: a server
that cannot bind `::1` starts anyway and answers one family. No name is used
anywhere, which is the trap this project has already paid for once.

### The layer, and what it is built from

Built on the build host from the recipe's own checkout, with the component
cloned at its tag under `unit.d/redis`, and `bt-layer` recorded the pin:

| | |
| --- | --- |
| layer | `redis`, delta on `core`, parent `7acf2c53` |
| first build | sha256 `14b11627`, 46,950,426 bytes, `units redis@1.0.1` |
| product commit | `31e8da2`, `fab 1.1.1+keel2`, `common 68034225` |
| staged | `/srv/keel-release/2026-09-28`, signed with subkey `03041024F4B2C0C2F42DDDEA04906EAB77513310` |
| template | `debian-13-keel-redis_19.0-3_amd64.tar.zst`, 328,892,031 bytes |

Both build time checks passed on the first build that got through: the
staging archive verified with gpgv against the staging key rather than
trusted, the project packages checked against what that archive offers
rather than against a literal version, `inithooks 2.3.6+keel5`,
`confconsole 2.2.3+keel2`, `keel 0.3.5`, each the candidate of the project
archive.

### What the boot test proves, and what it found

Every check below was run on the booted container, on `lxcbr0`, and every
one of them passed on the corrected configuration:

| Step | Result |
| --- | --- |
| `redis-server.service` | active |
| the declared secret, over IPv6 | `admin` on `[::1]:6379` answered `PONG` |
| the account can work | a value written and read back under a key |
| a wrong secret | `AUTH failed: WRONGPASS ...`, and exit 0, which is why every verdict reads the answer |
| no secret at all | `GET` refused with `NOPERM` |
| `keel inspect` | `database.server`: `engine: redis`, **`role: standalone`**, `listen: 127.0.0.1, ::1` |
| `keel diff`, offline root | exit 13: no drift, the database section unknown because an offline root cannot ask a server |

`keel inspect` reporting `standalone` is the line that matters for the next
issue. It works because the default account may run `INFO` and nothing
else, which is the whole reason the declared secret is an ACL user.

The gate ran the test twice before it read like that, and both failures
were real defects in this work, not in the appliance:

#### What the builds found

The first build died in the component's own check:

    FATAL [unit-redis conf]: no Redis answered INFO on [::1]:6379 after 30 tries

The server was up, listening on both loopback families and answering.
**Redis speaks CRLF**: every line of an `INFO` reply ends `\r\n`, `redis-cli`
prints the reply as it came, and the check was anchored with a dollar.
Measured in the chroot the failed build left behind:

    redis-cli INFO server | grep tcp_port | od -c
    t c p _ p o r t : 6 3 7 9 \r \n

    grep -q "^tcp_port:6379$"                 no match
    tr -d '\r' | grep -qx "tcp_port:6379"     match

Three things came out of one failure, and all three are in docs/traps.md
now. The CRLF itself, with the `od -c` that settles it in one line. The
second Redis trap beside it, which was found while writing the component
rather than by being hit: **redis-cli exits 0 when the server answers with
an error**, so a wrong password prints `WRONGPASS` and exits 0, and every
verdict in this work reads the answer and never the exit code. And a trap
about the check rather than about Redis: **the log that explained the
failure had been deleted by the check itself**, which runs the server in a
scratch directory and removes it on the way out, so the failure had to be
reproduced by hand in the tree fab left behind. The fatal path prints the
server's last twenty lines first now.

The test stub was the reason the suite was green against a server that does
not exist: it printed `\n` where Redis prints `\r\n`. Every `INFO` stub in
`tests/conf.bats` answers in CRLF now, so the whole file covers it, and one
test says so by name and asserts both halves.

One more weak check was found by reading rather than by failing, in this
repository's own boot test: it asked `apt-cache` on the booted machine
whether a Webmin module for Redis exists. That check could not fail. The
image carries no package lists at all, because
`conf.d/zz-project-packages` removes them with the build time archive, so
the search answers nothing whatever the archive holds. It asks dpkg what is
installed now, and whether the archive offers one is asked at build time,
where there is an archive to ask.


### An incident on the build host, and what it needs

Rebuilding the layer at the corrected pin was started as
`keel-release --resume --rebuild redis`. `--rebuild` applies to the whole
chain, so it started rebuilding **`core`**, which was not wanted and which
no appliance needed. It was stopped, and stopping it mid export left
`/mnt/builds/layers` inconsistent:

| | |
| --- | --- |
| `core.manifest` | unchanged, requires sha256 `7acf2c53`, 326,426,536 bytes |
| `core.tar.zst` | now sha256 `1a4df079`, 326,426,466 bytes, from the interrupted rebuild |
| `core.rootfs` | overwritten by the same rebuild, 02:34 |
| the mirror | still serves the right one: 326,426,536 bytes, manifest sha256 `7acf2c53` |

Nothing published is affected: `https://mirror.keellinux.org/layers` serves
the original, and every published child layer records `parent_sha256
7acf2c53`, which is what the CI runner pulls. What is wrong is the build
host's own copy, and `keel verify --layers-dir /mnt/builds/layers` will say
so about `core`.

The repair is two writes into that directory and no build:

    curl -6 -o /mnt/builds/layers/core.tar.zst \
        https://mirror.keellinux.org/layers/core.tar.zst
    sha256sum /mnt/builds/layers/core.tar.zst   # 7acf2c53...
    # then re-extract core.rootfs from it, the way bt-layer exports it

The accidental build should be parked rather than deleted, beside
`/root/mariadb-prerebuild-backup` and `/root/wordpress-prerebuild-backup`,
because it is a complete `core` and the only measurement we have of how far
`core` drifts from itself in a day.

Two lessons, and the second is the one to keep. `--rebuild` is not scoped to
the appliance named on the command line, and the documentation does not say
so; that is worth a line in docs/build-host.md or a flag that means this
layer only. And a build that is stopped mid export leaves a tarball that its
manifest disowns, which no check runs by itself: the daily self check would
have found it in the morning.

### Valkey: one unit could serve both, but not as one file

Debian 13 ships `valkey-server 8.1.1+dfsg1-3+deb13u2` beside
`redis-server 5:8.0.2-3+deb13u2`, and decision 0013 records it as the ready
escape if Redis tightens its licence further. Both packages were unpacked
and compared today.

Everything this component decides is the same on both. Valkey's
`valkey.conf` is the same 120 kB file with the same three commented
`include` examples, the same `bind 127.0.0.1 -::1` default, the same
`protected-mode yes`, the same ACL vocabulary and the same note that
`requirepass` and `aclfile` do not mix. `INFO` answers the same sections,
so `keel inspect` would read a role off it unchanged.

What differs is names: `/etc/valkey/valkey.conf`, `valkey-cli`,
`valkey-server`, `valkey-server.service`, `User=valkey`. The scripts already
read every one of those from their environment, because they were written
to be measurable: `REDIS_CONF`, `REDIS_CONF_D`, `REDIS_SERVICE`,
`REDIS_SECRET_OWNER`, `REDIS_PORT`. So the logic is already flavour neutral
and only two static things are not: the `plan`, which names a package, and
the overlay, whose paths are directory names. fab has no way for a unit to
pick either by a build variable.

So the honest answer to "could the same unit serve both": the conf script,
the first boot hook and the library, yes, unchanged, today. The plan and the
overlay, no, not without either a second plan and overlay selected by a
variable fab does not have, or a sibling `unit-valkey` that carries the same
scripts. And `keel` would need one entry beside `redis` in the engine table
of `keel/inspect/dbengines.py`, or `keel inspect` reports nothing at all for
a Valkey machine. That is a change with its own issue, and the two commands
the scripts name are the whole of it.

### Also done on the way: main of `apt` was red and is not now

`conf/appliances` is the only change the release path needs to know a new
appliance, so `redis core` went in. Four tests of `tests/release.bats` were
already failing on `main` before that, since 23:37 the night before, when the
web layer and the two stacks were added to the same file and nothing else was
touched. None of the four was about those appliances.

A list written twice. `release_scratch_setup` created a product directory for
six appliances by name, and the tests that run `keel-release all` build every
appliance the real `conf/appliances` names, so an appliance with no product
directory failed the release and took three unrelated tests with it; a fourth
counted the templates as the literal 6. The harness reads the file now, and
the counting test derives its count from the same place while still naming
the seven appliances it has always named, so a conf that lost a line still
fails rather than quietly releasing less. Adding an appliance is a one line
change again.

## The queue emptied, and the keys every image shared (2026-09-29)

The maintainer authorised merging on 2026-09-29, after 41 pull requests had
piled up waiting for it. Branch protection never required a review, only
checks, so the queue had been waiting on authorisation, not on GitHub. Before
merging, every pull request was brought to a verdict: nine carried CRITICAL
or HIGH findings with no commit after the review, and nineteen had never been
reviewed. Seven agents, one per cluster, reviewed what had not been, fixed
what had been found, with new commits only, and waited for CI; merges and
protection changes stayed with one coordinator, in dependency order, each at
the head that was reviewed (`--match-head-commit`), always as merge commits.

| Cluster | Merged |
| --- | --- |
| appliance gate named for what it proves | .github#12 and nine callers; protection renamed in eight repositories in the same sitting |
| negations that assert | nine PRs, keel-wordpress#12, then the gate .github#14 |
| content addressed layers and channels | keel#34, apt#14, handbook#10 |
| the 0010 measurement | buildtasks#11, handbook#8 |
| identity and naming | common#8, keel-wordpress#6, handbook#3 |
| first boot | common#12, inithooks#18, inithooks#14 |
| handbook | #13 |
| keel-core#8 | inithooks#19, common#14, buildtasks#14 |

Held, each for a stated reason: keel-nodejs-nginx#2 (red since 2026-09-26,
no boot test, keel-nodejs-nginx#3); keel-mariadb#11 and keel-postgresql#7
(phase 4); handbook#6, common#5 and keel-core#9 (decision 0014); fab#9 and
handbook#18 (the name and version of keel-fab); handbook#11 (decision 0011,
key custody); handbook#4 (a rule added to the brief).

### The pinning proof held (apt#9, closed)

The daily self check reported `packages=match` on 2026-09-28 and 2026-09-29
against the reference seeded on 2026-09-27: package list sha256
`4918887d...` all three times, tarballs different every time, which is the
install-time state decision 0012 separates from versions.

### Every image shipped the same private keys (keel-core#8)

The issue named one key. Measured on all twelve layer trees and on every
layer and template on mirror.keellinux.org, there were four kinds, identical
in every image built from core:

| Key | Came from |
| --- | --- |
| SSH host keys, `SHA256:co8r09Mo...` (ed25519) and two more | openssh-server at build time |
| `/etc/ssl/private/cert.key`, `cert.pem` | turnkey-ssl's postinst copies the key it ships |
| `/etc/webmin/miniserv.pem` | webmin at build time; unused |
| snakeoil, one per lapp and postgresql build | ssl-cert |

A machine only got its own from `10regen-sshkeys` and `15regen-sslcert`; one
where they did not run served a key anyone can download, and nothing said
so. The one public appliance, `forum`, serves its own keys.

The fix is in three places so that none of them depends on another being
remembered: the build removes the keys (`common/removelists-final`); the
layer export refuses a tree that still has one (`layer_audit_keys` in
`buildtasks`, a PEM header on its own line, text files only, four inert
package examples allowed at their path and digest); and every boot
generates what is missing and replaces any key on the list of published
ones (`keel-host-keys.service` in inithooks, before sshd, Webmin, the web
servers, PostgreSQL and the init fence). Run against the keys extracted
from the published core layer, it replaced all four.

The independent security review found one CRITICAL in the fix itself: a
dpkg `path-exclude` for turnkey-ssl's key would have failed that package's
postinst under `sh -e` whenever `/etc/ssl/private` was empty, which is now
always the case in a layer. It was dropped; the key in `/usr/share` is
public in the package anyway, and what matters is that nothing reads it.
Also fixed from the review: a unit `Condition` that would have skipped
silently on a read-only `/etc`, `umask 077`, and armoured OpenPGP secret
keys in the detector.

Not done, and attended: publish `inithooks 2.3.6+keel8` (it carries keel6,
the host keys, with #18 and #14); update common and
buildtasks on the build host together (the audit without the removals
refuses every layer); rebuild the chain and publish. Until then the images
on the mirror still carry the keys, and `keel-host-keys` is what protects a
machine made from one.

### Also

- tracker#20: the TurnKey 19.0 catalog ranked for porting. TurnKey
  publishes no download counts anywhere now; the ranking combines the
  site's own popularity order, tracker issues since 2022 and stars, with
  the raw columns kept.
- The site took a Plausible snippet (keel-linux.github.io 9549961a); the
  VM served it at 03:52:56 UTC, fifteen minutes after the push, as
  designed. `analytics.pop.coop` has no AAAA record; IPv6-only visitors
  reach it through NAT64.

### An exception to "never rewrite history", made by the maintainer

The maintainer's rule is that commits carry no attribution to the tooling
that wrote them; the handbook's commit-msg hook enforces it, but the scratch
clones the day's work was done in did not have it, and 46 commits in six
repositories went out with two trailer lines each. At the maintainer's
explicit request on 2026-09-29, and against BRIEF section 10 for this one
case, the default branches of handbook, inithooks, common, buildtasks, apt
and keel were rewritten:

- only commits committed on 2026-09-29 were touched; their parents from
  before that day were fixed as the boundary, so no older SHA changed;
- the only change is the two trailer lines, plus the author of five commits
  that had been made as the local user `navigator` instead of the
  maintainer;
- on every branch the final tree is identical to the one before, byte for
  byte, with the same number of commits and the same first-parent chain;
- protection was opened only for the push, with a lease on the old tip, and
  restored to the saved configuration, checked field by field;
- the merged feature branches that still held the old commits were deleted,
  and the two open pull request branches that held one (handbook#11,
  keel-nodejs-nginx#2) were rewritten the same way.

Not rewritten: common 11cde83 (2026-07-31), a TurnKey upstream commit by
another author that carries such a trailer; it is shared history with
upstream. What cannot be rewritten from here: GitHub keeps the original
commits of every merged pull request under refs/pull/N/head, visible in its
Commits tab; only GitHub support can remove those. No build host checkout
and no published layer referred to any rewritten commit.

## Day two in apply, and turnkeylinux/tracker#2140 fixed in Keel (2026-09-29, afternoon)

### Day two: apply converges on a running machine (keel#35)

`keel diff` compares eight sections and `apply --system` converged four.
Four of the five missing fields are done, each with an independent
review before merge, and each review found something real that a suite at
100 percent branch coverage had not:

| Field | Pull requests | What the review caught |
| --- | --- | --- |
| `security.alerts` | keel#36 | inspect read a stale `SEC_ALERTS` before the machine's alias, holding the field in drift apply could not fix |
| `instance.hostname` | keel#37 | a host named `mail`, `smtp` or `relay` rewrote postfix parameter names, `smtpd_relay_restrictions` included; a failed `hostnamectl` never retried |
| `tls.acme` | keel#38, keel#39 | inspect called ACME enabled from the domains file, never the certificate; the first boot would spend Let's Encrypt's failed validation limit; an account of another CA skipped the consent |
| `hub` | keel#40 | the Hub marker was read into memory to learn only that it existed |

`hub` is a measurement and not a converge: converging it would register
the machine with hub.turnkeylinux.org on day two, against brief 5.6.
`tls.acme` requests through confconsole's dehydrated-wrapper only when the
certificate in use does not carry the domains, needs `tls.acme.agree_tos:
true` to register an account, refuses `dns-01`, and the first boot defers
the request (`--defer-certificate`). keel is at 0.8.1. keel#9 to #12 were
already fixed and were closed.

`network` is the fifth, designed in handbook decision 0018 (handbook#19,
proposed): a container's network belongs to the host and is not converged
from inside; a file managed one is applied behind a revert that only a
confirmation over the new configuration cancels. It waits on the
maintainer's answers.

### turnkeylinux/tracker#2140, both parts

- **DNS on a static address** (common#15, fixed by common#16): ifupdown-ng
  never sets `ADDRFAM`, and resolvconf's `000resolvconf` exits without it,
  so a static stanza's `dns-nameservers` never reached `/etc/resolv.conf`.
  Measuring found a second loss: with an `inet` and an `inet6` stanza,
  ifupdown-ng exports only the last list. An if-up.d/if-down.d pair
  registers the servers per family, asking `ifquery -l -p`, the
  environment when ifquery fails. Proved against the real ifupdown-ng and
  resolvconf of the core layer, in an overlay in private namespaces.
- **Webmin's network module** (common#17): TurnKey had dropped it
  (turnkeylinux/tracker#2118). Measured: an unchanged save of eth0 drops
  the `inet6 dhcp` stanza, so dhcpcd turns IPv6 off; Apply calls
  `/etc/init.d/networking`, which ifupdown-ng lacks. It is back read-only,
  through its `defaultacl`, for root and every later user, with Module
  Config closed: the review found that page could point the hosts editor
  at any root-writable file. The maintainer made read-only the policy
  (handbook decision 0019): the network is changed in confconsole or at
  the command line, to keep root actions off an internet-facing panel.

### Found on the build host

- `common` had a commit that existed only there, `897ad4c`, the lines
  that take the package pool out of every image (load bearing, decision
  0012). A pull would have dropped it; it is on GitHub now (common#18),
  and no build host checkout holds an unpushed commit of code.
- The APT archive's `publish` commits (six, 2026-09-26 to 09-27) exist
  only in `/srv/keel-apt/apt`: the host has no GitHub credentials, and its
  `origin` is a stale bundle.
- `gpg-agent` caches the signing passphrase for ten days
  (`default-cache-ttl 864000`), not the ten minutes the docs say.

Both are on tracker#1's maintainer list, which now holds everything
waiting on the maintainer.

## 2026-11-10: release 2026-11-10 of the stable channel

Release 2026-11-10 is signed and published. It holds 8 applications, each
as a container template and as an ISO image: Core 19.0-13, Web 19.0-13,
LNMP 19.0-6, LNPP 19.0-9, PostgreSQL 19.0-9, Laravel 19.0-7, WordPress
19.0-21 and Odoo 19.0-18, with keel 0.23.96.

- Each image passed the commissioning test of decision 0075 on BR1 and on
  BR2: 64 runs, 64 PASS.
- The channel `stable` is at `release 2026-11-10 rev 1`.
- Each repository has a release with the template, the ISO and their
  signed checksum files.
- Each application has a page at `https://keellinux.org/apps/NAME/`
  (decision 0077).

One finding is open. The release is not cumulative: the layers ntfy,
mariadb and redis cannot be pulled from the mirror until the next release
holds them.

The evidence is `evidence/2026-11-10-release-2026-11-10.md`.

## 2026-11-10: release 2026-11-11 of the stable channel

Release 2026-11-11 revision 1 is signed and published. The name 2026-11-11
is the identifier of the release directory. The publication was on
2026-11-10 UTC. The release adds 3 applications, each as a container
template and as an ISO image: MariaDB 19.0-12, Redis 19.0-13 and ntfy
19.0-6, with keel 0.23.96.

- Each image passed the commissioning test of decision 0075 on BR1 and on
  BR2: 20 runs, 20 PASS.
- The channel `stable` is at `release 2026-11-11/1`. It names 11 layers,
  so `keel pull` of ntfy, mariadb and redis works again.
- Each of the 3 repositories has a release with the template, the ISO and
  their signed checksum files.
- Each new application has a page at `https://keellinux.org/apps/NAME/`
  (decision 0077).

The release tool is still not cumulative. The 6 layer sets of release
2026-11-10 that this release does not build were copied by hand into the
release directory. The first signed Proxmox index had a wrong `Infopage`
and was never published.

The evidence is `evidence/2026-11-10-release-2026-11-11.md`.

## 2026-11-13: release 2026-11-12 of the stable channel, and NodeBB in testing

Release 2026-11-12 revision 1 is signed and published. It gives a new
revision to the 7 images that hold keel-overlay-coraza. Each new revision
holds keel-overlay-coraza 0.1.5 and keel-web 0.4.4. Version 0.1.5 corrects
the defect with a request body that has no Content-Type. The new
revisions are Web 19.0-14, LNMP 19.0-7, LNPP 19.0-10, Laravel 19.0-8,
WordPress 19.0-22, Odoo 19.0-19 and ntfy 19.0-7. They hold keel 0.23.96
and come from the pool `stable-5`.

- Each new image passed the commissioning test of decision 0075 on BR1 and
  on BR2: 54 runs, 54 PASS. 5 runs passed only on a second run with the
  same image, and their cause is not known.
- The channel `stable` is at `2026-11-12/1`. It names 11 layers. Core
  19.0-13, MariaDB 19.0-12, Redis 19.0-13 and PostgreSQL 19.0-9 did not
  change.
- The Proxmox index has 11 records. Each of the 7 repositories has a
  release with the template, the ISO and their signed checksum files.
- The application pages at `https://keellinux.org/apps/NAME/` show the
  new revisions (made again on 2026-11-13).

Release 2026-11-13 revision 1 puts NodeBB 19.0-9 in the channel `testing`
(decision 0072, no Proxmox index). The channel `testing` is at
`2026-11-13/1` and names 12 layers. NodeBB is not in the channel `stable`
and not in the Proxmox index. The same publication put keel 0.23.97 and
confconsole 2.2.3+keel25 in `trixie-testing` (apt#122). The upgrade test
of decision 0090 passed on one node of each published application, and
the two packages are in `trixie` since 2026-11-13 (apt#123). The evidence
is `evidence/2026-11-13-upgrade-test-keel-0.23.97-confconsole-keel25.md`.

The release tool is still not cumulative (apt#112). The layer sets of
mariadb, redis and postgresql were copied by hand into the release
directory.

The evidence is `evidence/2026-11-13-release-2026-11-12.md`.

## 2026-11-24: release 2026-11-19, Nextcloud 19.0-4 at the testing level

Release 2026-11-19 revision 1 is signed and published. It holds Keel
Nextcloud 19.0-4 (keel 0.23.97, pool `stable-6`). It is a pre-release at
the testing level (decision 0072): no channel pointer names it, it is not
in the Proxmox index, and it has no application page. Image 19.0-3 is
superseded and is not signed.

- The 8 commissioning passes of 2026-11-19 passed on BR1 and BR2. The gate
  passed for the template and the ISO at the signature.
- The publication used apt#124 (the layer half of apt#112): core, web and
  lnmp of this release are published under their sha256 names, and the
  plain names stay on the layers the other applications use. Only additions
  were made on the mirror. The published release directories, the channels
  and the Proxmox index did not change.
- keel-nextcloud has a boot test of the published layer now
  (keel-nextcloud#6), a tag `19.0-4` and a Forgejo pre-release with 6
  assets.

Limit: the template and the ISO install normally. `keel pull nextcloud`
needs keel 0.23.98 or later, which is not in an APT suite yet. A node with
keel 0.23.97 cannot pull this release: `--release 2026-11-19 --rev 1`
needs a signed `revision` file that the mirror writes only for a release
that a channel names, and the flat layout does not find the lnmp parent
by its sha256 name. The command list expected the `--release` pull to
work; it did not, and the check stopped the procedure until the
maintainer accepted the flat pull with keel 0.23.98 as the check.

Follow-ups: keel 0.23.98 to `trixie-testing`, then to `trixie` after the
upgrade test of decision 0090; the channel half of apt#112; a signed
`revision` file for a release with no channel (needs the maintainer's
word); M1 and M2 of the apt#124 review.

The evidence is `evidence/2026-11-24-release-2026-11-19.md`.

## 2026-12-04: release 2026-12-03 (stable) and release 2026-12-04 (testing)

Release 2026-12-03 revision 1 is in the channel `stable`: Core 19.0-16,
Web 19.0-16, LNMP 19.0-9, LNPP 19.0-12, PostgreSQL 19.0-12, MariaDB
19.0-14, Redis 19.0-15, Laravel 19.0-10, WordPress 19.0-24, Odoo 19.0-21
and ntfy 19.0-9, with an index of 11 records. Release 2026-12-04 revision
1 is in the channel `testing`: Nextcloud 19.0-6 and NodeBB 19.0-11. The
images have the usage screen of decision 0098 (keel 0.23.118, pool
`stable-7`).

- 98 commissioning passes on BR1 and BR2. The backend proof is the check
  on the machine (`https://127.0.0.1:12321/` answers 200), not a
  screenshot.
- The 26 images, signatures, channels and index were checked from outside.
- Forgejo releases 1106 to 1116, and pre-releases 1117 and 1143. The image
  assets of earlier Forgejo releases were deleted (disk full); the mirror
  is the download source.
- The 11 application pages show the new revisions.
- Open: the NodeBB vm-iso reboot stop seen once (tkl-installer#8,
  .github#71); the real run of the mirror prune waits for the maintainer.
- Round 2026-11-27 is superseded. Its stopped publication left additions
  on the mirror; Core 19.0-16 uses the same bytes.

The evidence is `evidence/2026-12-04-release-2026-12-03.md`.
