# 0109: The operator journey is a commissioning stage, and the files of an application come in a package `keel-<app>`

Date: 2026-12-16
Status: **accepted by the coordinator, 2026-12-16.** The maintainer
asked for the result: collect each defect and change the process, so
that the experience of an operator is smooth. The coordinator gave the
two directions below and delegated the design to agent P. The defects
and their owners are in Keel-Linux/tracker#71.

## What was asked

On 2026-12-16 the maintainer used a real Keel WordPress node as an
ordinary operator. The node came from image `wordpress` 19.0-22 in the
simple mode. It ran on an Incus host: Debian 12, kernel 6.1, Incus 7.7,
AppArmor, btrfs, `security.idmap.isolated`. He found 10 defects in one
afternoon (tracker#71, lines 1 to 10). Among them:

- The spec of the installer had no `appliance` and no `overlays`, so the
  first boot converged no firewall and no Monit file (decision 0106).
- `keel spec apply` refused the spec, because it named secret files that
  the first boot had removed.
- `anubis@keel` did not start on the Incus host (DynamicUser and
  AppArmor), and `keel diff` said "no drift" with Anubis not in the path.
- The Update button of wp-admin always failed (decision 0107).
- The mail relay screen made a relay that the real relay refused.
- The block editor got 403 for a delete, because the node did not have
  Coraza rule 10105.

Commissioning (0075) passed for each of these images. The coordinator
gave two directions:

1. The operator journey becomes a commissioning stage for each
   application.
2. Decide how the files of an application get to a running node. Today
   a fix of these files gets only to a node from a new image.

## What is true today

Read in the repositories on 2026-12-16.

- `keel-commission` (Keel-Linux/.github, 0075) makes the machine, does
  the first boot and proves each secret by a login. Then it checks the
  services, the URLs, the hygiene and, on Incus, `systemctl
  is-system-running` (.github#80). It stops there. It never edits the
  spec, never runs `keel spec apply` or `keel diff`, never sends a mail
  through a relay, and never uses the administration pages of the
  application.
- The upgrade test of 0090 does the checks of the application (site,
  login, write, upload) before and after an upgrade by apt. Its file is
  `tests/upgrade-checks.yaml` of each application. It runs by hand on
  Proxmox only.
- Core and Web are Debian packages: `keel-core` and `keel-web` hold the
  manifest and the files of their layer (0041 steps 4 and 7). The
  layer of an application is not a package. The image build copies
  `overlay/` of the application repository into the image. No package
  owns these files.
- So `apt upgrade` does not change them. Rule 10105 (keel-wordpress#55)
  and the fix of `keel-wp` (keel-wordpress#57) got to no node that
  existed. The maintainer's 19.0-22 nodes do not have them.
- The files of WordPress that no package owns: `keel-wp`,
  `keel-wordpress-update` and their `turnkey-` names in `/usr/local`,
  3 nginx files in `/etc/nginx/keel-*.d/`,
  `/etc/coreruleset/plugins/keel-wordpress-before.conf`, the must-use
  plugins, the cron file and the manifest
  `/usr/share/keel/appliances/wordpress.yaml`. Decision 0107 adds 6
  systemd units, a helper and one more must-use plugin.
- A node on the stable track reads Keel `trixie` and Keel
  `trixie-security`. cron-apt installs from Keel `trixie-security` with
  no person (0073 item 5), and `keel-debian-updates` adds Debian's point
  releases (keel-keys 0.3.1). A Keel package gets to a node with no
  person only through `trixie-security`.
- `keel-debian-updates` got to the nodes that existed because
  `keel-archive-keyring`, which each node has, depends on it.
- A lay operator has no SSH (the reason for 0107). He does not run
  `apt upgrade`.

## Decision

### 1. The operator journey is a commissioning stage (amends 0075)

Each application gets a stage `operator journey` in `keel-commission`.
It runs after the first boot and the checks of 0075 item 3, on the same
machine. It is a script. No person does a step by hand.

**Where it runs.** For each image of a release:

| Host | Modes | How the node is made |
| --- | --- | --- |
| Proxmox LXC on BR1 and on BR2 | simple, cloud_simple, cloud_advanced | installer screens (lxc-interactive) and headless (lxc-preseed) |
| Incus, Debian 12 with kernel 6.1 | simple | headless (incus-preseed) |
| Incus, Debian 13 | simple | headless (incus-preseed) |

The Incus hosts are unprivileged containers with nesting on, btrfs and
`security.idmap.isolated`, as the maintainer's host.

**What it does.** Each step writes one line or more to the record of
the pass:

1. `keel diff` after the first boot: exit 0 and no drift. The spec
   names `appliance.name` and every overlay of the chain (0106).
2. For each overlay of the chain that the operator can turn on or off
   (today Coraza, CrowdSec and Anubis): change one word of
   `/etc/keel/instance.yaml` from `enabled` to `disabled`, run `keel
   spec apply --system`, and check that the overlay is off. Then change
   it back, apply, and check that it works: Coraza refuses the probe
   with 403, a new visitor gets the Anubis challenge, the CrowdSec
   units are active. After each apply, the exit code is 0 and `keel
   diff` is clean. The rest of the file stays as it was.
3. The mail relay. A test SMTP server needs authentication and TLS, and
   it refuses a sender that is not the sender of its user. The journey
   sets the relay in the `mail` section of the spec (0092 amendment),
   once on port 587 (STARTTLS) and once on port 465 (TLS from the
   start), and applies. Then the application sends its own password
   reset mail, from its public page and through the web front. The test
   server must deliver it, and its `RCPT TO` must be the address that
   the application used, with no change.
4. The administration flows of the application, from the file
   `tests/journey.yaml` of its repository (item 4 below). The format of
   a check is the format of `tests/upgrade-checks.yaml` (0090). The
   checks go through the web front (Nginx, Coraza, Anubis), as a
   browser does.
5. The operator commands of the application with no argument and with
   `--help` (for example `keel-wp`): exit 0 and a help text.
6. At the end: `keel diff` is clean, and systemd says `running` with no
   failed unit.

**An old node.** The stage also runs on a node from the oldest
published image that a release still supports. The node is upgraded by
apt to the candidate packages, as in 0090, and then the stage runs.
Today, for WordPress, that image is 19.0-22.

**A fail stops the release.** A failed step is a failed check of the
pass. keel-release publishes no template and no ISO without a passing
record (0075 item 4). This applies to the stage too.

**The test SMTP server** is a container that `keel-commission` makes
from a script: Postfix, Dovecot for the authentication only, a
self-signed certificate, the ports 587 and 465, a sender restriction
(`smtpd_sender_login_maps` and `reject_sender_login_mismatch`), and a
local mailbox for the test domain, so that the journey can read the
`RCPT TO` back. It uses no container runtime. Its password goes in a
file of mode 0600 and in no log.

### 2. The flows of each application

The file `tests/journey.yaml` of each application names its flows. The
CI of the application refuses a file that is not valid, as it does for
`tests/commission.yaml`. The flows of the applications of the stable
and testing channels:

| Application | Flows of the journey |
| --- | --- |
| WordPress | password reset mail; core update from the Updates page (0107); a plugin installed from the panel, updated from the panel, its auto-update turned on; the block editor saves and deletes a post and a media file behind Coraza; a media upload served with the same bytes |
| Nextcloud | password reset mail; an app installed and updated from the app store page; a file upload and download over WebDAV and in the browser; a share link; `occ` with no argument |
| OpenCloud | password reset or invite mail (as the built-in identity provider offers); an upload and download in the browser and over WebDAV; a share link |
| Odoo | password reset mail; a module installed and upgraded from the Apps page; a record made, saved and deleted; a PDF report (wkhtmltopdf) |
| NodeBB | password reset mail; a plugin installed and turned on from the admin panel; a topic and a reply with an upload |
| Laravel | the example application answers; `php artisan` with no argument; a queue job and a scheduled task run |
| ntfy | a publish and a read with the token of an account; a mail notification through the relay |
| MariaDB, PostgreSQL, Redis | a login from an allowed client address; a write and a read; the backup command and a restore of its file |
| Core, Web, LNMP, LNPP | the overlay steps and the mail relay of item 1; the check page of the stack where it exists |

A new application adds its row and its file before its first release.
One issue in each application repository holds its list until its file
exists.

### 3. The files of an application come in a package `keel-<app>`

Each application repository builds one Debian native package with the
name `keel-<app>`, as Core and Web do (`keel-core`, `keel-web`). The
name follows the rule of 2026-11-16: a package that Keel makes is
`keel-NAME`. Its source is `packages/keel-<app>/debian` in the
application repository, as for `keel-web`, and
`bin/build-package --subdir` of Keel-Linux/apt builds it.

**What goes in the package.** Each file that the application needs
while it runs:

- the commands (`keel-wp`, `keel-wordpress-update`), in `/usr/bin` and
  `/usr/sbin`;
- the files that Nginx, Coraza and cron read: routes, rules, the cron
  file;
- the must-use plugins and other code that the application loads;
- the systemd units, in `/usr/lib/systemd/system`;
- the manifest of the appliance, `/usr/share/keel/appliances/<app>.yaml`.

**What stays in the image.** The files of the first boot only
(`/usr/lib/inithooks/`), a file that another package owns as a
conffile (for example `/etc/confconsole/services.txt`), the upstream
application (for example the WordPress core, which decision 0107 updates)
and its upstream tools (wp-cli).

**No conffile for a file that Keel owns.** A conffile that a person
changed is kept at an upgrade, and dpkg asks a question. A first install
over a file that the image put there does the same. With
`--force-confold`, dpkg keeps the old file, and the fix does not arrive.
So the content goes in `/usr/share/keel-<app>/`, and the package puts a
symbolic link at the path in `/etc` that Nginx or Coraza reads. A link
is not a conffile: dpkg replaces it at each upgrade. A person who wants
a local change adds a file of his own beside it, with a name that the
package does not use.
A file that a program does not read through a link stays a conffile,
and its package says why.

**The maintainer scripts.** The `postinst`:

1. moves an old copy of the image out of the way when the copy would
   hide the packaged file. Example: `/usr/local/bin/keel-wp` comes
   before `/usr/bin/keel-wp` in the `PATH`. It moves only a file that
   no package owns, to `/var/backups/keel-<app>/`, and logs one line.
2. puts the links of the must-use plugins (or the equivalent) in the
   tree of the application, when the tree exists.
3. on a node after its first boot, does the one-time changes that a fix
   needs (for example the `wp-config.php` change of 0107, by
   `keel-wordpress-update --setup`).
4. checks `nginx -t` and reloads Nginx if it runs. In the image build
   it starts and reloads nothing.

The scripts restart no service of a pair (no database server, no
etcd). So 0073 item 5 lets the package go to Keel `trixie-security`.

### 4. How a fix gets to a running node

1. **The channel.** A version of `keel-<app>` goes to `trixie-testing`,
   then passes the upgrade test of 0090 and the operator journey of
   item 1 on the published images of its application. Then it goes to
   `trixie`.
2. **With no person (amends 0073 item 5).** Each version of `keel-<app>`
   that goes to `trixie` also goes to Keel `trixie-security`. The daily
   cron-apt run then installs it. 0073 item 5 allows only a security or
   data integrity fix there. A package of an application is the
   exception: a lay operator has no SSH, so without this path, no fix of
   the application gets to his node. The package test proves that the
   scripts restart no service of a pair.
3. **The first install on a node that exists.** cron-apt upgrades the
   packages that are installed. It does not install a new package, and
   no package on the node depends on `keel-<app>`. 0089 forbids that a
   core package names an application. So `keel-keys` gets a new binary
   package, `keel-appliance-packages`, and `keel-archive-keyring`
   depends on it, as it depends on `keel-debian-updates`. It holds a
   daily timer. For each manifest `/usr/share/keel/appliances/NAME.yaml`
   on the node, the timer installs `keel-NAME` when that package is not
   installed and Keel `trixie-security` offers it. It reads only
   `security.sources`. It names no application: it uses the naming
   rule. A person can do the same step at once with `apt install
   keel-<app>`.
4. **What the first install does on an old node.** It replaces the
   files that the image put there, by the item 3 scripts. For
   WordPress, a 19.0-22 node then has rule 10105, the fixed `keel-wp`
   and the files of 0107. The proof is in "What makes it accepted".

The image build installs `keel-<app>` from the Keel archive. Then the
`overlay/` of the application keeps only the files of "What stays in
the image".

## Not chosen

- **A new image for each fix, and a move of the node to it.** An
  operator cannot move a node with its data to a new image with no
  work. The maintainer's nodes would keep the defects.
- **`keel apply` copies the files of the application.** keel would need
  the files of each application, and 0089 forbids that.
- **Conffiles in `/etc` with a check of the old digest in `preinst`.**
  It is more code for the same result, and a list of digests of each
  published image to keep for ever.
- **`keel-core` or `keel` depends on each `keel-<app>`.** 0089 forbids
  it, and each node would install each application.
- **Only `apt install keel-<app>` in the release notes.** A lay operator
  has no SSH, and the fix would not arrive.
- **The journey by hand before a release.** The defects of 2026-12-16
  show that a step that a person must remember is not done.

## What this amends

- **0075**: item 3 gets the stage `operator journey` (item 1) as a fifth
  pass. Item 4 applies to it. The contract of an application gets a
  second file, `tests/journey.yaml`.
- **0073 item 5**: a package `keel-<app>` also goes to Keel
  `trixie-security` (item 4.2).
- **0089**: no change. The package of an application is the layer of
  that application. `keel-appliance-packages` names no application.
- **0090**: no change. The operator journey of item 1 is a second gate
  for a package `keel-<app>`, beside the upgrade test.

## What makes it accepted

1. The stage, on the published WordPress 19.0-26 and 19.0-22 images,
   with no package of the fixes of 2026-12-16, fails, with one named
   failed check for each defect of tracker#71 that the image still
   has. This proves that the stage sees the defects. A check is never
   made softer to get a pass.
2. The stage runs on Proxmox BR1, Proxmox BR2 and the Incus host Debian
   12 kernel 6.1. The test SMTP server works on ports 587 and 465.
3. `keel-wordpress` 0.1.0 is built and tested in its CI: lintian, the
   maintainer scripts under bats with 90 % coverage or more.
4. On a node from 19.0-22 and one from 19.0-26, `apt install
   keel-wordpress` gives: `which keel-wp` is `/usr/bin/keel-wp`, and
   `keel-wp` with no argument prints the help. Through the web front,
   the block editor deletes a post with
   `X-HTTP-Method-Override: DELETE` (200, rule 10105). `nginx -t`
   passes, `keel diff` is clean, and no unit failed.
5. A second version of the package changes a rule file on the node of
   test 4 by `apt upgrade` alone.
6. `keel-wordpress` goes to `trixie-testing`. The upgrade test of 0090
   and the operator journey pass on it before it goes to `trixie`.

The results go in
`evidence/2026-12-16-decision-0109-operator-journey.md`.

## Consequences

- Each application repository gets a package, a file
  `tests/journey.yaml` and a row in item 2. The work is the same for
  each, and WordPress is the pilot.
- A release takes longer: the stage runs on 3 hosts more for each
  image.
- A fix of an application file gets to each node of the stable track
  within one day after it goes to `trixie`, with no person.
- An upgrade of `keel-<app>` with no person can break an application.
  The two gates of item 4.1 stop that before `trixie`.
