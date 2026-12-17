# Evidence: decision 0109, the operator journey and the package keel-wordpress

Date: 2026-12-16. Agent P (sub-agents P-H, P-K, P-A). Tracker:
Keel-Linux/tracker#71.

## State of the acceptance items of 0109

| Item | State |
| --- | --- |
| 1. The stage fails on 19.0-26 and 19.0-22, one named fail per open defect | done for items 1, 2, 5, 6, 8, 9, 10 of tracker#71; items 3 and 11 have no result yet (the 19.0-22 run that reaches the editor delete was stopped by the coordinator, BR1 load for the keel gate) |
| 2. BR1, BR2, Incus Debian 12 kernel 6.1; the SMTP test server on 587 and 465 | done (relay self test 14/14 on the 2 sites) |
| 3. keel-wordpress 0.1.0 built and tested in CI | lintian clean, bats 497 pass, coverage 97 % or more on each file; keel-wordpress#60 waits for 2 CI jobs (runner queue) |
| 4. apt install keel-wordpress on 19.0-22 and 19.0-26 | PASS (section "Package") |
| 5. A second version changes a rule file by apt alone | PASS |
| 6. trixie-testing, then 0090 and the journey before trixie | open: needs the merge of keel-wordpress#60, then the window after the keel gate |
| Item 4.3: keel-appliance-packages | keel-keys#11, real test PASS on CT 9745 (section "Adopter"); not published |

The code: Keel-Linux/.github#86 (merged 5662a76), Keel-Linux/keel-wordpress#62
(journey file), Keel-Linux/keel-wordpress#60 (package), Keel-Linux/keel-keys#11.

## Operator journey runs
### The runs

| Run | Host | Pass | Image | Options | Result |
|---|---|---|---|---|---|
| br1-26-preseed | BR1 test PVE, CT 9721 | lxc-preseed | 19.0-26 | none | FAIL, 17 (first harness version) |
| br1-26-preseed-upgrade | BR1, CT 9722 | lxc-preseed | 19.0-26 | `--upgrade` keel 0.23.176 + confconsole keel31 | stopped after the mail legs; 8 fails up to then |
| br2-26-preseed | BR2 test PVE, CT 9725 | lxc-preseed | 19.0-26 | none | FAIL, 14 |
| incus-bookworm-26 | Incus VM 9681 (Debian 12), kc9726 | incus-preseed | 19.0-26 | none | FAIL, 29 |
| br1-22-preseed | BR1, CT 9727 | lxc-preseed | 19.0-22 (`--template`, sha512 4fbd8cfb... checked) | none | FAIL, 14 |
| br1-26-validate | BR1, CT 9724 | lxc-preseed | 19.0-26 | validation journey + keel 0.23.176 | FAIL, 6 |
| incus-bookworm-26-validate | Incus VM 9681, kc9728 | incus-preseed | 19.0-26 | validation journey + keel 0.23.176 | FAIL, 33 |
| br1-22-validate | BR1, CT 9729 | lxc-preseed | 19.0-22 | validation journey + keel 0.23.176 | stopped by the coordinator (BR1 load) after the anubis on.apply leg; log run-stopped.log |

The "validation journey" (`journey-out/validate/tests/journey.yaml`) is a
copy of the WordPress journey whose instance declares `appliance` and
`overlays`, as keel 0.23.174 and confconsole#50 will write them. With it,
the legs that the incomplete spec stops (overlays, editor) run for real. It
validates the harness; it is not the operator journey.

Mail relay: `bin/keel-commission-relay` on CT 9720 (BR1) and CT 9723 (BR2):
Postfix + Dovecot SASL, 587 STARTTLS and 465 wrapper mode, the sender
restricted to its login, the null sender refused. Self test 14/14 PASS on
the two sites.

### What passes

On BR1 with the validation journey and keel 0.23.176 (br1-26-validate):

- `--upgrade`: keel 0.23.176 and confconsole keel31 installed from the
  local set, checked against SHA256SUMS.
- `keel diff` after the first boot, after each overlay change and at the
  end: no drift.
- coraza, crowdsec, anubis: off and on, each with `keel spec apply
  --system`, `keel diff` and a probe (the WAF probe 204 then 403, the units
  inactive then active). All pass.
- Mail on 587 and on 465 through the spec `mail:` section: the WordPress
  password reset is delivered by the relay, the `To:` header is the
  recipient that WordPress used, the envelope sender is the allowed sender.
- Editor behind Coraza: create, save (PUT override), delete (DELETE
  override). All pass on 19.0-26.
- Plugins: install from wp-admin, update of an older version.

### Fail-to-defect map (tracker#71)

| Check (`journey.*`) | Runs | tracker#71 item | Note |
|---|---|---|---|
| `spec.complete` | all runs with the operator journey | 2 | the installer wrote no `appliance` and no `overlays` (19.0-22 and 19.0-26) |
| `spec.completed` | same | 2 | keel 0.23.165 and 0.23.176 have no `keel spec complete` (keel#451, 0.23.174, is not in an archive with the mail section) |
| `overlay.coraza`, `overlay.crowdsec`, `overlay.anubis` "not tested" | same | 2, 4 | the overlays cannot change when the spec has no overlays section |
| `editor.waf` (200, wants 403) | lxc-preseed operator runs | 2, 4 | Coraza is not on in front of WordPress on a node with an incomplete spec |
| `mail.spec` | runs with no `--upgrade` | 10 | keel 0.23.165 has no mail section (keel#454 = 0.23.176) |
| `mail.587.reset.sent`, `mail.465.reset.sent`, `mail.587.delivered` | br1-26-preseed-upgrade | 10 (observation) | WordPress sends From `wordpress@localhost` when the node has no domain; PHPMailer refuses it. With `app.domain` in the instance, the mail is delivered (br1-26-validate) |
| `plugins.auto-update` | all lxc runs | 9 | the toggle is saved (in `auto_update_plugins`), but `AUTOMATIC_UPDATER_DISABLED` keeps auto-updates off |
| `cli.no-arguments` | all runs | 1 | `keel-wp` with no arguments: "Error: '' is not a registered wp command" (keel-wordpress#57 is not in an image) |
| `core.path` | all runs | 8 | no `keel-core-update.php` must-use plugin (keel-wordpress#58 is not in an image) |
| `overlay.anubis.on.apply`, `overlay.anubis.on.probe` | incus-bookworm-26-validate | 5 | `anubis@keel.service` does not start on Incus (Debian 12, kernel 6.1) |
| `overlay.coraza.off.apply` (exit 16) | incus-bookworm-26-validate | 5, 6 | the first apply after the change fails on the anubis unit; the detail line shows the last line of apply (see open items) |
| `diff.final` "no drift" with anubis down | incus-bookworm-26-validate | 6 | a pass that is wrong: `keel diff` says no drift while the anubis unit is inactive and nginx answers 502 |
| `mail.*.reset.form` 502, `editor.login` 502, `plugins.old-version` | incus-bookworm-26-validate | 5 | the front goes through anubis, which is down |
| `diff.firstboot` (drift security.alerts, overlays) | incus runs | 5 | the first boot on Incus does not end (`inithooks.service`, `inithooks-getty-tty1.service` failed, no `/dev/tty1`), so the spec is not converged |
| `cli.no-arguments` "wp-config.php not found", `plugins.old-version` | incus-bookworm-26 | 5 | the first boot did not install WordPress |
| `system.running` (degraded) | incus runs | 5 | inithooks#77/#79, tracker#62 |
| `diff.firstboot` (drift derived.firewall, derived.firewall.loaded) | br1-22-validate | 2 | on 19.0-22 the first boot did not converge the firewall |
| `editor.delete` with rule 10105 | not reached | 11 | R7 stopped before the editor leg (coordinator order, BR1 load); item 11 is not tested |

Item 3 (secret files that `apply` refuses) did not show: the harness names
it `journey.apply.secret-files` when `apply` says "secret file not found".
No run gave this line. Item 7 (anubis redirect domains, 1.28 fixes) is not
in the journey. Item 12 is this work.

### Harness defects found by the real runs, and fixed

- The probe keys `on`/`off` were YAML booleans: now `on_status`/`off_status`.
- The plugin install had no REST nonce: the nonce now comes from
  `post-new.php`.
- The `auto_update_plugins` option was compared as text; PHP writes `/` as
  `\/`. It is now read as JSON (keel-wordpress#62).
- A `.deb` whose name has a `+` did not match its SHA256SUMS line (the name
  was a regular expression): now an exact compare.
- The journey instance declared `network.interfaces`, which drifted (`auto`
  against `dhcp`) on a node with DHCP: removed.
- The relay sent the catch-all mail to a non-local `luser_relay`: now
  `journey@localhost`.
- An Incus container whose first boot does not end got no journey: the
  journey now runs whenever the common checks run.

### Open items

- Item 11 (block editor 403 on 19.0-22) has no result: R7 stopped before the editor leg. Run br1-22-validate again after the keel gate frees BR1.
- All CTs 9720-9734 and the relay CTs are destroyed. A new run needs `keel-commission-relay` again (a new password).

- keel-wordpress#62: CI tests, package and commission are green; the
  required check "tests / appliance" stays pending. Since 16:41Z no
  appliance task starts for any keel-wordpress pull request (#60, #61, #62).
  Not merged.
- The detail of a failed `apply` is its last line. When an overlay fails,
  the last line can be an unrelated "done". A better detail is the first
  line that says "failed".
- The journey of the other applications: the issues listed in item 12.
- A rerun after keel 0.23.174 and 0.23.176 are in one archive, with an image
  that has keel-wordpress#57 and #58, is the green journey of WordPress.

## Package

Handbook decision 0109, item "application files reach running nodes".
Keel-Linux/keel-wordpress#59, pull request keel-wordpress#60. Agent P-K.

### What was tested

- Package: `keel-wordpress_0.1.0_all.deb`, built from commit `17be9b0` of
  the branch `feat/keel-wordpress-package` with
  `SOURCE_DATE_EPOCH` of that commit and `dpkg-buildpackage -us -uc -b`
  (debhelper 13.24.2). lintian `--fail-on error,warning`: clean.
  - sha256 `53eac51c37253a04a452cd28c45ab72baff31515ee3bd29d76a28b37e0480bca`
  - Earlier builds of the same branch were tested first (sections 2 to 6).
    The final build was then installed on both nodes again (section 7).
    The differences between the builds are the findings of the security
    review (the first-install rules, the checks of the directories, the
    preinst) and that services are not stopped on an upgrade.
- Nodes, on the BR1 test PVE (`keel-pve-br1`), simple mode, preseeded:
  - CT 9735 from the published image 19.0-22 (the oldest published,
    sha512 of the mirror verified: `4fbd8cfb...dba09`), keel 0.23.96,
    keel-web 0.4.4, keel-overlay-coraza 0.1.5.
  - CT 9736 from the published image 19.0-26, keel 0.23.165, keel-web
    0.4.5.
- Install by apt: `apt-get install /root/keel-wordpress_0.1.0_all.deb`.
- The check of WordPress: `tests/upgrade-checks.d/wp_check.py` of the
  repository (login, post, update with `X-HTTP-Method-Override: PUT`,
  upload, delete with `X-HTTP-Method-Override: DELETE`, Coraza probe). The
  app password is read on the node and never printed.
- Coraza is off in simple mode. To prove that Coraza reads the rule
  through the link, Coraza was turned on with the hook that keel spec
  apply runs in the cloud modes: `/usr/lib/keel/overlays/coraza/state
  enabled` ("coraza: enabled: the probe got 403 and /keel-health 204").

### 1. Cron accepts a link in /etc/cron.d (CT 9735, cron 3.0pl1-197)

```
# ln -s /usr/share/ktest/c /etc/cron.d/ktest      (c: * * * * * root echo A >> /tmp/crontest)
CRON[4368]: (root) CMD (echo A >> /tmp/crontest)
# new target by rename, link replaced by rename (what dpkg does)
/tmp/crontest: A A A B B
```

Cron ran the job through the link and read the changed target within one
minute, with no restart. So `/etc/cron.d/wordpress-cron` is a link, not a
conffile. The test files were removed.

### 2. Before: the node of 19.0-22 (CT 9735)

```
which -a keel-wp keel-wordpress-update  -> /usr/local/bin/keel-wp /usr/local/sbin/keel-wordpress-update
/etc/nginx/keel-*.d/60-keel-wordpress.conf, /etc/coreruleset/plugins/keel-wordpress-before.conf,
/etc/cron.d/wordpress-cron: regular files of the image
grep -c 10105 /etc/coreruleset/plugins/keel-wordpress-before.conf -> 0      (no rule 10105)
keel-wp; echo $?  -> 1                                                       (no fix #57)
keel diff -> no drift
```

### 3. Install on 19.0-22 (CT 9735)

```
apt-get install -s ... -> Inst keel-wordpress (0.1.0 local-deb [all])   (nothing else; 0 upgraded)
Setting up keel-wordpress (0.1.0) ...
keel-wordpress: moved /usr/local/bin/keel-wp, a copy of an older image that no package owns, to /var/backups/keel-wordpress/usr/local/bin/keel-wp
keel-wordpress: moved /usr/local/bin/turnkey-wp, ...
keel-wordpress: moved /usr/local/sbin/keel-wordpress-update, ...
keel-wordpress: moved /usr/local/sbin/turnkey-wordpress-update, ...
keel-wordpress: /var/www/wordpress/wp-content/mu-plugins/keel-core-update.php is a link to /usr/share/keel-wordpress/mu-plugins/keel-core-update.php
keel-wordpress: /var/www/wordpress/wp-content/mu-plugins/keel-replica.php is a link to /usr/share/keel-wordpress/mu-plugins/keel-replica.php
Created symlink '/etc/systemd/system/paths.target.wants/keel-wordpress-update.path' -> '/usr/lib/systemd/system/keel-wordpress-update.path'.
Created symlink ... keel-wordpress-update-minor.timer, keel-wordpress-update-follow.timer
keel-wordpress-update: set up; the units are enabled: ...
coraza: nothing to recheck (disabled)
```

After:

```
which keel-wp keel-wordpress-update turnkey-wp -> /usr/bin/keel-wp /usr/sbin/keel-wordpress-update /usr/bin/turnkey-wp
keel-wp (no arguments) -> the help of wp-cli ("NAME  wp ..."), exit 0
keel-wp core version -> 7.1.4 ; turnkey-wp option get siteurl -> https://k-wp-9735.example.org
nginx -t -> syntax is ok, test is successful
nginx php8.4-fpm mariadb cron -> active (none restarted)
keel-wordpress-update.path, -minor.timer, -follow.timer -> enabled, active
systemctl --failed -> (none)
wp-config.php: AUTOMATIC_UPDATER_DISABLED -> 0 lines
/var/lib/keel-wordpress/requests -> drwx-wx--- root www-data
dpkg -S /etc/nginx/keel-default.d/60-keel-wordpress.conf -> keel-wordpress
conffiles of keel-wordpress -> 0
grep -n 10105 /etc/coreruleset/plugins/keel-wordpress-before.conf -> 108: "id:10105,..."
keel diff -> 9 same, 0 drift, 0 unknown, 10 not declared, 5 not compared; no drift
```

### 4. Coraza reads the rule through the link (CT 9735)

Coraza on (`state enabled`), then `python3 -I wp_check.py`:

```
pass login-page 200 | pass coraza-probe 403 | pass login 302 | pass post-create 201
pass post-read-back 200 | pass post-update 200 | pass media-upload 200 | pass media-served 200
pass posts-delete 200 | pass media-delete 200
```

Negative control: the link removed, nginx reloaded:

```
pass coraza-probe 403 | fail post-update 403 | fail posts-delete 403 | fail media-delete 403
```

`apt-get install --reinstall` puts the link back (dpkg), the postinst
reloads and rechecks Coraza ("coraza: rechecked: the probe got 403 and
/keel-health 204"):

```
pass coraza-probe 403 | pass post-update 200 | pass posts-delete 200 | pass media-delete 200
```

So nginx reads the routes through the links (the site answers, `nginx -t`
passes) and Coraza reads the plugin rules through the link of the Include
glob `/etc/coreruleset/plugins/*-before.conf`: rule 10105 is active only
when the link is there.

### 5. A fix arrives by apt upgrade (CTs 9735 and 9736)

Test version `0.1.1~pktest1` (never published): a marker line at the end
of the Coraza rules and in `keel-replica.php`.

```
Unpacking keel-wordpress (0.1.1~pktest1) over (0.1.0) ...
coraza: rechecked: the probe got 403 and /keel-health 204
tail -1 /etc/coreruleset/plugins/keel-wordpress-before.conf
  -> # keel-wordpress 0.1.1~pktest1: a marker line, the proof that a changed rule file reaches the node by apt
sed -n 2p /var/www/wordpress/wp-content/mu-plugins/keel-replica.php
  -> // keel-wordpress 0.1.1~pktest1 marker
wp_check.py -> 10 of 10 pass ; systemctl --failed -> (none)
```

No service of the core updates was stopped on the upgrade of the final
build (dh_installsystemd `--no-start --no-stop-on-upgrade` for the
services; only the path unit and the timers are restarted).

### 6. The node of 19.0-26 (CT 9736), units, plugins, remove

Install: the same lines as on 19.0-22. Then:

```
which -> /usr/bin/keel-wp /usr/sbin/keel-wordpress-update ; keel-wp (no arguments) -> exit 0
keel-wp eval ... -> replica-plugin-loaded, core-update-plugin-loaded
keel-wp plugin list --status=must-use -> keel-core-update must-use ; keel-replica must-use
wp_check.py with Coraza on -> 10 of 10 pass ; keel diff -> no drift ; failed units -> none
```

Unit copies of an image in /etc/systemd/system (simulated: no published
image has them; `ExecStart=/usr/local/sbin/...`, timer enabled through
the copy), then a first configure:

```
before: FragmentPath=/etc/systemd/system/keel-wordpress-update-minor.service (and .timer)
keel-wordpress: moved /etc/systemd/system/keel-wordpress-update-minor.service, a copy of an older image that no package owns, to /var/backups/keel-wordpress/etc/systemd/system/...
keel-wordpress: moved /etc/systemd/system/keel-wordpress-update-minor.timer, ...
after: FragmentPath=/usr/lib/systemd/system/keel-wordpress-update-minor.service (and .timer)
timers.target.wants link -> /usr/lib/systemd/system/keel-wordpress-update-minor.timer ; enabled ; active
```

`apt-get remove keel-wordpress`:

```
Removing keel-wordpress (0.1.1~pktest1) ...
keel-wordpress: removed the link /var/www/wordpress/wp-content/mu-plugins/keel-core-update.php
keel-wordpress: removed the link /var/www/wordpress/wp-content/mu-plugins/keel-replica.php
(nginx reloaded by the postrm after nginx -t)
/etc/nginx/keel-default.d/ -> empty ; /etc/coreruleset/plugins/ -> only the empty-*.conf of the rule set
/etc/cron.d/wordpress-cron -> gone ; which keel-wp -> nothing
nginx php8.4-fpm mariadb -> active ; keel-wordpress-update.path -> inactive ; failed units -> none
https://localhost/ -> 200 (the placeholder page of Keel Web) ; /wp-login.php -> 404 ; /wp-admin/ -> 404
/var/www/wordpress/wp-config.php -> kept ; /var/backups/keel-wordpress -> kept
```

Install again: the site comes back, `wp_check.py` 10 of 10 pass, no failed
unit. The image never removes the package.

### 7. The final build (sha256 53eac51c...) after the security review

CT 9735, an upgrade (configure with the old version): the operator
disabled the minor timer before.

```
systemctl disable --now keel-wordpress-update-minor.timer
apt-get install --reinstall ... -> no --setup run ;
  "keel-wordpress-update-minor.timer is a disabled or a static unit not running, not starting it."
systemctl is-enabled/is-active keel-wordpress-update-minor.timer -> disabled inactive   (the choice stays)
(enabled again afterwards) ; wp_check.py 10 of 10 pass ; nginx -t ok ; keel diff no drift
```

CT 9736 A: after a remove the package stays in the state `rc` (it has a
postrm), so the next install is not a first install. A copy of the image
in /usr/local is moved all the same:

```
keel-wordpress: moved /usr/local/bin/keel-wp, a copy of an older image that no package owns, to /var/backups/keel-wordpress/usr/local/bin/keel-wp
which keel-wp -> /usr/bin/keel-wp ; keel-wp (no arguments) -> exit 0
```

(The build before the fix left the copy in /usr/local there, and
`keel-wp` with no arguments failed. That is the reason for the change.)

CT 9736 B: purge, then the files of an image put back (a regular route
file with a local change, a copy of keel-wordpress-update in
/usr/local/sbin), then a first install:

```
keel-wordpress: copied /etc/nginx/keel-default.d/60-keel-wordpress.conf of the image to /var/backups/keel-wordpress/etc/nginx/keel-default.d/60-keel-wordpress.conf before it becomes a link
keel-wordpress: moved /usr/local/sbin/keel-wordpress-update, a copy of an older image that no package owns, to /var/backups/keel-wordpress/usr/local/sbin/keel-wordpress-update
keel-wordpress-update: set up; the units are enabled: ...
coraza: rechecked: the probe got 403 and /keel-health 204
/etc/nginx/keel-default.d/60-keel-wordpress.conf -> /usr/share/keel-wordpress/nginx/keel-default.conf
tail -1 of the backup -> # a local change of the operator
wp_check.py 10 of 10 pass ; keel diff no drift ; failed units none
which -> /usr/bin/keel-wp /usr/sbin/keel-wordpress-update ; keel-wp (no arguments) exit 0
units enabled enabled enabled
```

CT 9736 C: `apt-get remove`, then install again (the package was `rc`,
so the install is not a first install and `--setup` is not run):

```
Removing keel-wordpress (0.1.0) ...
keel-wordpress: removed the link .../mu-plugins/keel-core-update.php
keel-wordpress: removed the link .../mu-plugins/keel-replica.php
dpkg status -> rc ; failed units -> none
Setting up keel-wordpress (0.1.0) ...
keel-wordpress: .../mu-plugins/keel-core-update.php is a link to /usr/share/keel-wordpress/mu-plugins/keel-core-update.php
keel-wordpress: .../mu-plugins/keel-replica.php is a link to /usr/share/keel-wordpress/mu-plugins/keel-replica.php
coraza: rechecked: the probe got 403 and /keel-health 204
units -> enabled enabled enabled ; wp_check.py 10 of 10 pass ; keel diff no drift
```

### A defect found before the merge

The check of the directories (only root can write them) was then read
against its callers. The recipe `conf.d/main` made the links while the
tree was still the web user's (`chown -R www-data` before, `chown -R
root:root` after), so the helper would refuse the links and the readlink
check would stop the build of the layer. Commit `5ed8b4e` moves the links
after the ownership step, and a test of `tests/recipe.bats` keeps that
order. The final `.deb` is not changed by it (the recipe is not in the
package).

### Not tested here

- A cloud_simple pair (BR1 + BR2). Coraza through the link was proven on
  single nodes with Coraza on, through the hook of the overlay. The plugin
  links are local files, so the replication of `wp-content` (uploads,
  plugins, themes, languages) does not carry them. The replica notice
  plugin loads (section 6), but it was not seen on a real replica.
- The image build with the package (plan/main, conf.d/main
  `maintainer links`, image check): the next release round builds it.

## Adopter

Agent P-A, 2026-12-16. Pull request Keel-Linux/keel-keys#11 (head 9e423b0), keel-keys 0.3.2.
Refs Keel-Linux/tracker#71, Keel-Linux/keel-wordpress#59.

### Set-up

- Node: CT 9745 on the BR1 test VM (keel-pve-br1). It is made from
  `local:vztmpl/debian-13-keel-wordpress_19.0-26_amd64.tar.zst` with a preseed in simple mode. The secrets are new
  files in `/etc/keel/secrets`, and no secret is printed here.
- The packages: `dpkg-buildpackage -us -uc -b` of `git archive 9e423b0`, with SOURCE_DATE_EPOCH set to the commit time.
- The service is run with `systemctl start keel-appliance-packages.service`, so the unit and its hardening are used.
- The positive test (phase B) has a TEST-ONLY stanza in `security.sources`. It points to a local flat
  repository that holds keel-wordpress 0.1.0, the package that P-K built (keel-wordpress#60, sha256 53eac51c...).
  The stanza is removed at the end.

### Result

- Phase A, with no keel-wordpress in any archive:
  - The install of the 3 debs does not start the service: `ExecMainStartTimestamp` is empty and the journal is empty.
    The timer is enabled and active, and its next run is at 00:32 UTC.
  - The run gives `keel-core`/`keel-web: installed already` and `keel-lnmp`/`keel-wordpress: no candidate`, with
    Result=success and exit 0.
  - The dpkg state does not change: the diff is empty. The apt lists of the other sources stay (7 Packages files
    before and after).
  - Source restriction: keel-nodejs-24 is in Keel `trixie` (keel.sources) and has the candidate 24.22.3+keel1. With
    the security-only options it has no candidate.
- Phase B, with keel-wordpress 0.1.0 in the test stanza:
  - The run installs keel-wordpress 0.1.0 and nothing more: the dpkg diff has 1 added line, and no line goes.
    The exit is 0.
  - The second run says `keel-wordpress: installed already`.
  - keel-nodejs-24 still has no candidate.
  - After the stanza is removed: `cmp` of the file with its backup is clean, and there are 7 lists.
    `systemctl is-system-running` gives `running`, there is no failed unit, and the site gives HTTPS 200.

### Phase A: commands and output

```
== node
$ date -u +%FT%TZ
2026-12-16T17:47:39Z
[exit 0]
$ hostname
pa-wp-a
[exit 0]
$ cat /etc/turnkey_version
turnkey-wordpress-19.0-trixie-amd64
[exit 0]
$ ls /usr/share/keel/appliances
core.yaml
lnmp.yaml
web.yaml
wordpress.yaml
[exit 0]
$ dpkg-query -W -f ${Package} ${Version}\n keel-archive-keyring keel-core keel-web keel-wordpress keel-lnmp keel-nodejs-24
dpkg-query: no packages found matching keel-wordpress
dpkg-query: no packages found matching keel-lnmp
dpkg-query: no packages found matching keel-nodejs-24
keel-archive-keyring 0.3.1
keel-core 0.1.5
keel-web 0.4.5
[exit 1]
== source restriction probe (keel-nodejs-24 is in Keel trixie, keel.sources)
$ bash -c LC_ALL=C apt-cache policy keel-nodejs-24 | grep Candidate
  Candidate: 24.22.3+keel1
[exit 0]
$ bash -c LC_ALL=C apt-cache -o Dir::Etc::sourcelist=/etc/apt/sources.list.d/security.sources -o Dir::Etc::sourceparts=/dev/null policy keel-nodejs-24 | grep Candidate
[exit 1]
$ bash -c LC_ALL=C apt-cache -o Dir::Etc::sourcelist=/etc/apt/sources.list.d/security.sources -o Dir::Etc::sourceparts=/dev/null policy keel-wordpress keel-lnmp | grep -E '^keel|Candidate' || echo '(no entry: the package is in no security source)'
(no entry: the package is in no security source)
[exit 0]
== install the 3 debs of keel-keys 0.3.2
$ sha256sum /root/pa-debs/keel-appliance-packages_0.3.2_all.deb /root/pa-debs/keel-archive-keyring_0.3.2_all.deb /root/pa-debs/keel-debian-updates_0.3.2_all.deb
c251520103deb77fdea68a49f9bc56793ff43f7ca062644a1790e5d64a999f32  /root/pa-debs/keel-appliance-packages_0.3.2_all.deb
d7f4719bed3c9903f86919a7d52b22d4d070a9b60d3f3f4d8966168ff2545be5  /root/pa-debs/keel-archive-keyring_0.3.2_all.deb
2cd41ee75b8c1de23690cd90773b7fae3c8c55d028f9c07290be4b19f6550760  /root/pa-debs/keel-debian-updates_0.3.2_all.deb
[exit 0]
$ apt-get install -y -q /root/pa-debs/keel-archive-keyring_0.3.2_all.deb /root/pa-debs/keel-debian-updates_0.3.2_all.deb /root/pa-debs/keel-appliance-packages_0.3.2_all.deb
Reading package lists...
Building dependency tree...
Reading state information...
The following NEW packages will be installed:
  keel-appliance-packages
The following packages will be upgraded:
  keel-archive-keyring keel-debian-updates
2 upgraded, 1 newly installed, 0 to remove and 9 not upgraded.
Need to get 0 B/16.3 kB of archives.
After this operation, 26.6 kB of additional disk space will be used.
Get:1 /root/pa-debs/keel-appliance-packages_0.3.2_all.deb keel-appliance-packages all 0.3.2 [6312 B]
Get:2 /root/pa-debs/keel-archive-keyring_0.3.2_all.deb keel-archive-keyring all 0.3.2 [6564 B]
Get:3 /root/pa-debs/keel-debian-updates_0.3.2_all.deb keel-debian-updates all 0.3.2 [3384 B]
dpkg-preconfigure: unable to re-open stdin: No such file or directory
Selecting previously unselected package keel-appliance-packages.

Preparing to unpack .../keel-appliance-packages_0.3.2_all.deb ...
Unpacking keel-appliance-packages (0.3.2) ...
Preparing to unpack .../keel-archive-keyring_0.3.2_all.deb ...
Unpacking keel-archive-keyring (0.3.2) over (0.3.1) ...
Preparing to unpack .../keel-debian-updates_0.3.2_all.deb ...
Unpacking keel-debian-updates (0.3.2) over (0.3.1) ...
Setting up keel-appliance-packages (0.3.2) ...
Created symlink '/etc/systemd/system/timers.target.wants/keel-appliance-packages.timer' → '/usr/lib/systemd/system/keel-appliance-packages.timer'.
Setting up keel-debian-updates (0.3.2) ...
Setting up keel-archive-keyring (0.3.2) ...
[master fe03813] committing changes in /etc made by "apt-get install -y -q /root/pa-debs/keel-archive-keyring_0.3.2_all.deb /root/pa-debs/keel-debian-updates_0.3.2_all.deb /root/pa-debs/keel-appliance-packages_0.3.2_all.deb"
 1 file changed, 1 insertion(+)
 create mode 120000 systemd/system/timers.target.wants/keel-appliance-packages.timer
[exit 0]
== dpkg change by the install of the debs
$ diff /root/pa-0-before /root/pa-1-installed
76c76,77
< keel-archive-keyring 0.3.1 ii 
---
> keel-appliance-packages 0.3.2 ii 
> keel-archive-keyring 0.3.2 ii 
78c79
< keel-debian-updates 0.3.1 ii 
---
> keel-debian-updates 0.3.2 ii 
[exit 1]
== the service did not run at install time
$ systemctl show keel-appliance-packages.service -p ActiveState -p Result -p ExecMainStartTimestamp -p NRestarts
Result=success
NRestarts=0
ExecMainStartTimestamp=
ActiveState=inactive
[exit 0]
$ journalctl -u keel-appliance-packages.service --no-pager -o cat
[exit 0]
$ systemctl is-enabled keel-appliance-packages.timer
enabled
[exit 0]
$ systemctl is-active keel-appliance-packages.timer
active
[exit 0]
$ systemctl list-timers keel-appliance-packages.timer --no-pager
NEXT                        LEFT LAST PASSED UNIT                          ACTIVATES
Thu 2026-12-17 00:32:58 UTC   6h -         - keel-appliance-packages.timer keel-appliance-packages.service

1 timers listed.
Pass --all to see loaded but inactive timers, too.
[exit 0]
== run the service once
$ systemctl start keel-appliance-packages.service
[exit 0]
$ systemctl show keel-appliance-packages.service -p Result -p ExecMainStatus
Result=success
ExecMainStatus=0
[exit 0]
$ journalctl -u keel-appliance-packages.service --no-pager -o cat
Starting keel-appliance-packages.service - Install the package of each Keel appliance manifest...
keel-core: installed already
keel-web: installed already
Hit:1 http://security.debian.org/debian-security trixie-security InRelease
Hit:2 https://archive.keellinux.org trixie-security InRelease
Reading package lists...
keel-lnmp: no candidate
keel-wordpress: no candidate
keel-appliance-packages.service: Deactivated successfully.
Finished keel-appliance-packages.service - Install the package of each Keel appliance manifest.
[exit 0]
== dpkg change by the run (empty = nothing installed, nothing removed)
$ diff /root/pa-1-installed /root/pa-2-run
[exit 0]
== apt lists kept
$ diff /root/pa-lists-0 /root/pa-lists-2
[exit 0]
$ bash -c ls /var/lib/apt/lists | grep -c _Packages
7
[exit 0]
$ systemctl is-system-running
running
[exit 0]
```

### Phase B: commands and output (TEST-ONLY source)

```
$ date -u +%FT%TZ
2026-12-16T17:49:18Z
[exit 0]
$ sha256sum /srv/pa-repo/keel-wordpress_0.1.0_all.deb
53eac51c37253a04a452cd28c45ab72baff31515ee3bd29d76a28b37e0480bca  /srv/pa-repo/keel-wordpress_0.1.0_all.deb
[exit 0]
$ cp -p /etc/apt/sources.list.d/security.sources /root/pa-security.sources.orig
[exit 0]
== TEST-ONLY stanza appended to security.sources
$ tail -6 /etc/apt/sources.list.d/security.sources

# P-A TEST ONLY 2026-12-16, removed at the end
Types: deb
URIs: file:/srv/pa-repo
Suites: ./
Trusted: yes
[exit 0]
$ apt-get -q update -o Dir::Etc::sourcelist=/etc/apt/sources.list.d/security.sources -o Dir::Etc::sourceparts=/dev/null -o APT::Get::List-Cleanup=false
Ign:1 file:/srv/pa-repo ./ InRelease
Ign:2 file:/srv/pa-repo ./ Release
Get:3 file:/srv/pa-repo ./ Packages
Hit:4 http://security.debian.org/debian-security trixie-security InRelease
Err:5 file:/srv/pa-repo ./ Translation-en
  File not found - /srv/pa-repo/./en.xz (2: No such file or directory)
Err:5 file:/srv/pa-repo ./ Translation-en
  File not found - /srv/pa-repo/./en.bz2 (2: No such file or directory)
Err:5 file:/srv/pa-repo ./ Translation-en
  File not found - /srv/pa-repo/./en.lzma (2: No such file or directory)
Err:5 file:/srv/pa-repo ./ Translation-en
  File not found - /srv/pa-repo/./en.gz (2: No such file or directory)
Err:5 file:/srv/pa-repo ./ Translation-en
  File not found - /srv/pa-repo/./en.lz4 (2: No such file or directory)
Err:5 file:/srv/pa-repo ./ Translation-en
  File not found - /srv/pa-repo/./en.zst (2: No such file or directory)
Ign:5 file:/srv/pa-repo ./ Translation-en
Hit:6 https://archive.keellinux.org trixie-security InRelease
Reading package lists...
[exit 0]
$ bash -c LC_ALL=C apt-cache -o Dir::Etc::sourcelist=/etc/apt/sources.list.d/security.sources -o Dir::Etc::sourceparts=/dev/null policy keel-wordpress keel-nodejs-24 | grep -E '^keel|Candidate'
keel-wordpress:
  Candidate: 0.1.0
[exit 0]
== run the service (as the timer does)
$ systemctl start keel-appliance-packages.service
[exit 0]
$ systemctl show keel-appliance-packages.service -p Result -p ExecMainStatus
Result=success
ExecMainStatus=0
[exit 0]
$ journalctl -u keel-appliance-packages.service --no-pager -o cat --since -5min
Starting keel-appliance-packages.service - Install the package of each Keel appliance manifest...
keel-core: installed already
keel-web: installed already
Hit:1 http://security.debian.org/debian-security trixie-security InRelease
Hit:2 https://archive.keellinux.org trixie-security InRelease
Reading package lists...
keel-lnmp: no candidate
keel-wordpress: no candidate
keel-appliance-packages.service: Deactivated successfully.
Finished keel-appliance-packages.service - Install the package of each Keel appliance manifest.
Starting keel-appliance-packages.service - Install the package of each Keel appliance manifest...
keel-core: installed already
keel-web: installed already
Ign:1 file:/srv/pa-repo ./ InRelease
Ign:2 file:/srv/pa-repo ./ Release
Get:3 file:/srv/pa-repo ./ Packages
Hit:3 file:/srv/pa-repo ./ Packages
Hit:4 http://security.debian.org/debian-security trixie-security InRelease
Err:5 file:/srv/pa-repo ./ Translation-en
  File not found - /srv/pa-repo/./en.xz (2: No such file or directory)
Err:5 file:/srv/pa-repo ./ Translation-en
  File not found - /srv/pa-repo/./en.bz2 (2: No such file or directory)
Err:5 file:/srv/pa-repo ./ Translation-en
  File not found - /srv/pa-repo/./en.lzma (2: No such file or directory)
Err:5 file:/srv/pa-repo ./ Translation-en
  File not found - /srv/pa-repo/./en.gz (2: No such file or directory)
Err:5 file:/srv/pa-repo ./ Translation-en
  File not found - /srv/pa-repo/./en.lz4 (2: No such file or directory)
Err:5 file:/srv/pa-repo ./ Translation-en
  File not found - /srv/pa-repo/./en.zst (2: No such file or directory)
Ign:5 file:/srv/pa-repo ./ Translation-en
Hit:6 https://archive.keellinux.org trixie-security InRelease
Reading package lists...
keel-lnmp: no candidate
Reading package lists...
Building dependency tree...
Reading state information...
The following NEW packages will be installed:
  keel-wordpress
0 upgraded, 1 newly installed, 0 to remove and 8 not upgraded.
Need to get 0 B/28.1 kB of archives.
After this operation, 134 kB of additional disk space will be used.
Get:1 file:/srv/pa-repo ./ keel-wordpress 0.1.0 [28.1 kB]
Download complete and in download only mode
Reading package lists...
Building dependency tree...
Reading state information...
The following NEW packages will be installed:
  keel-wordpress
0 upgraded, 1 newly installed, 0 to remove and 8 not upgraded.
Need to get 0 B/28.1 kB of archives.
After this operation, 134 kB of additional disk space will be used.
Get:1 file:/srv/pa-repo ./ keel-wordpress 0.1.0 [28.1 kB]
[master a160fee] saving uncommitted changes in /etc prior to apt run
 1 file changed, 6 insertions(+)
Selecting previously unselected package keel-wordpress.
(Reading database ... (Reading database ... 27837 files and directories currently installed.)
Preparing to unpack ..././keel-wordpress_0.1.0_all.deb ...
keel-wordpress: copied /etc/nginx/keel-default.d/60-keel-wordpress.conf of the image to /var/backups/keel-wordpress/etc/nginx/keel-default.d/60-keel-wordpress.conf before it becomes a link
keel-wordpress: copied /etc/nginx/keel-front.d/60-keel-wordpress.conf of the image to /var/backups/keel-wordpress/etc/nginx/keel-front.d/60-keel-wordpress.conf before it becomes a link
keel-wordpress: copied /etc/nginx/keel-static.d/60-keel-wordpress.conf of the image to /var/backups/keel-wordpress/etc/nginx/keel-static.d/60-keel-wordpress.conf before it becomes a link
keel-wordpress: copied /etc/coreruleset/plugins/keel-wordpress-before.conf of the image to /var/backups/keel-wordpress/etc/coreruleset/plugins/keel-wordpress-before.conf before it becomes a link
keel-wordpress: copied /etc/cron.d/wordpress-cron of the image to /var/backups/keel-wordpress/etc/cron.d/wordpress-cron before it becomes a link
Unpacking keel-wordpress (0.1.0) ...
Setting up keel-wordpress (0.1.0) ...
keel-wordpress: moved /usr/local/bin/keel-wp, a copy of an older image that no package owns, to /var/backups/keel-wordpress/usr/local/bin/keel-wp
keel-wordpress: moved /usr/local/bin/turnkey-wp, a copy of an older image that no package owns, to /var/backups/keel-wordpress/usr/local/bin/turnkey-wp
keel-wordpress: moved /usr/local/sbin/keel-wordpress-update, a copy of an older image that no package owns, to /var/backups/keel-wordpress/usr/local/sbin/keel-wordpress-update
keel-wordpress: moved /usr/local/sbin/turnkey-wordpress-update, a copy of an older image that no package owns, to /var/backups/keel-wordpress/usr/local/sbin/turnkey-wordpress-update
keel-wordpress: /var/www/wordpress/wp-content/mu-plugins/keel-core-update.php is a link to /usr/share/keel-wordpress/mu-plugins/keel-core-update.php
keel-wordpress: /var/www/wordpress/wp-content/mu-plugins/keel-replica.php is a link to /usr/share/keel-wordpress/mu-plugins/keel-replica.php
Created symlink '/etc/systemd/system/paths.target.wants/keel-wordpress-update.path' -> '/usr/lib/systemd/system/keel-wordpress-update.path'.
Created symlink '/etc/systemd/system/timers.target.wants/keel-wordpress-update-minor.timer' -> '/usr/lib/systemd/system/keel-wordpress-update-minor.timer'.
Created symlink '/etc/systemd/system/timers.target.wants/keel-wordpress-update-follow.timer' -> '/usr/lib/systemd/system/keel-wordpress-update-follow.timer'.
keel-wordpress-update: set up; the units are enabled: keel-wordpress-update.path keel-wordpress-update-minor.timer keel-wordpress-update-follow.timer
coraza: nothing to recheck (disabled)
Processing triggers for man-db (2.13.1-1) ...
[master 39f6784] committing changes in /etc made by "apt-get -q -y --no-remove --no-install-recommends install -o Dir::Etc::sourcelist=/etc/apt/sources.list.d/security.sources -o Dir::Etc::sourceparts=/dev/null -o DPkg::Lock::Timeout=900 -o DPkg::Options::=--force-confdef -o DPkg::Options::=--force-confold keel-wordpress=0.1.0"
 9 files changed, 9 insertions(+), 260 deletions(-)
 mode change 100644 => 120000 coreruleset/plugins/keel-wordpress-before.conf
 mode change 100644 => 120000 cron.d/wordpress-cron
 mode change 100644 => 120000 nginx/keel-default.d/60-keel-wordpress.conf
 mode change 100644 => 120000 nginx/keel-front.d/60-keel-wordpress.conf
 mode change 100644 => 120000 nginx/keel-static.d/60-keel-wordpress.conf
 create mode 120000 systemd/system/paths.target.wants/keel-wordpress-update.path
 create mode 120000 systemd/system/timers.target.wants/keel-wordpress-update-follow.timer
 create mode 120000 systemd/system/timers.target.wants/keel-wordpress-update-minor.timer
keel-wordpress: installed 0.1.0
keel-appliance-packages.service: Deactivated successfully.
Finished keel-appliance-packages.service - Install the package of each Keel appliance manifest.
keel-appliance-packages.service: Consumed 10.483s CPU time, 203.4M memory peak.
[exit 0]
== dpkg change by the run
$ diff /root/pa-3-before /root/pa-4-after
89a90
> keel-wordpress 0.1.0 ii 
[exit 1]
== second run
$ systemctl start keel-appliance-packages.service
[exit 0]
$ journalctl -u keel-appliance-packages.service --no-pager -o cat --since -1min
keel-wordpress-update: set up; the units are enabled: keel-wordpress-update.path keel-wordpress-update-minor.timer keel-wordpress-update-follow.timer
coraza: nothing to recheck (disabled)
Processing triggers for man-db (2.13.1-1) ...
[master 39f6784] committing changes in /etc made by "apt-get -q -y --no-remove --no-install-recommends install -o Dir::Etc::sourcelist=/etc/apt/sources.list.d/security.sources -o Dir::Etc::sourceparts=/dev/null -o DPkg::Lock::Timeout=900 -o DPkg::Options::=--force-confdef -o DPkg::Options::=--force-confold keel-wordpress=0.1.0"
 9 files changed, 9 insertions(+), 260 deletions(-)
 mode change 100644 => 120000 coreruleset/plugins/keel-wordpress-before.conf
 mode change 100644 => 120000 cron.d/wordpress-cron
 mode change 100644 => 120000 nginx/keel-default.d/60-keel-wordpress.conf
 mode change 100644 => 120000 nginx/keel-front.d/60-keel-wordpress.conf
 mode change 100644 => 120000 nginx/keel-static.d/60-keel-wordpress.conf
 create mode 120000 systemd/system/paths.target.wants/keel-wordpress-update.path
 create mode 120000 systemd/system/timers.target.wants/keel-wordpress-update-follow.timer
 create mode 120000 systemd/system/timers.target.wants/keel-wordpress-update-minor.timer
keel-wordpress: installed 0.1.0
keel-appliance-packages.service: Deactivated successfully.
Finished keel-appliance-packages.service - Install the package of each Keel appliance manifest.
keel-appliance-packages.service: Consumed 10.483s CPU time, 203.4M memory peak.
Starting keel-appliance-packages.service - Install the package of each Keel appliance manifest...
keel-core: installed already
keel-web: installed already
keel-wordpress: installed already
Ign:1 file:/srv/pa-repo ./ InRelease
Ign:2 file:/srv/pa-repo ./ Release
Get:3 file:/srv/pa-repo ./ Packages
Hit:3 file:/srv/pa-repo ./ Packages
Err:4 file:/srv/pa-repo ./ Translation-en
  File not found - /srv/pa-repo/./en.xz (2: No such file or directory)
Err:4 file:/srv/pa-repo ./ Translation-en
  File not found - /srv/pa-repo/./en.bz2 (2: No such file or directory)
Err:4 file:/srv/pa-repo ./ Translation-en
  File not found - /srv/pa-repo/./en.lzma (2: No such file or directory)
Err:4 file:/srv/pa-repo ./ Translation-en
  File not found - /srv/pa-repo/./en.gz (2: No such file or directory)
Err:4 file:/srv/pa-repo ./ Translation-en
  File not found - /srv/pa-repo/./en.lz4 (2: No such file or directory)
Err:4 file:/srv/pa-repo ./ Translation-en
  File not found - /srv/pa-repo/./en.zst (2: No such file or directory)
Ign:4 file:/srv/pa-repo ./ Translation-en
Hit:5 http://security.debian.org/debian-security trixie-security InRelease
Hit:6 https://archive.keellinux.org trixie-security InRelease
Reading package lists...
keel-lnmp: no candidate
keel-appliance-packages.service: Deactivated successfully.
Finished keel-appliance-packages.service - Install the package of each Keel appliance manifest.
[exit 0]
== remove the test source
$ cp -p /root/pa-security.sources.orig /etc/apt/sources.list.d/security.sources
[exit 0]
$ cmp /root/pa-security.sources.orig /etc/apt/sources.list.d/security.sources
[exit 0]
$ rm -rf /srv/pa-repo /root/pa-security.sources.orig
[exit 0]
$ bash -c rm -fv /var/lib/apt/lists/_srv_pa-repo_*
removed '/var/lib/apt/lists/_srv_pa-repo_._Packages'
[exit 0]
$ apt-get -q update
Hit:1 http://deb.debian.org/debian trixie InRelease
Hit:2 http://deb.debian.org/debian trixie-updates InRelease
Hit:3 http://security.debian.org/debian-security trixie-security InRelease
Hit:4 https://archive.keellinux.org trixie InRelease
Hit:5 https://archive.keellinux.org trixie-security InRelease
Reading package lists...
[exit 0]
$ bash -c ls /var/lib/apt/lists | grep -c _Packages
7
[exit 0]
$ bash -c LC_ALL=C apt-cache policy keel-wordpress | grep -E 'Installed|Candidate'
  Installed: 0.1.0
  Candidate: 0.1.0
[exit 0]
$ systemctl is-system-running
running
[exit 0]
$ systemctl --failed --no-legend
[exit 0]
$ bash -c curl -sk -o /dev/null -w '%{http_code}\n' https://127.0.0.1/
200
[exit 0]
```
