# Decision 0106: the real tests of the installer spec

Date: 2026-12-16
Agent: S. Note: `docs/decisions/0106-the-installer-writes-the-whole-spec-and-asks-for-the-web-protections.md`.

## What was tested

| Package | Version | sha256 | Source |
| --- | --- | --- | --- |
| keel | 0.23.174 (the build of keel pull request 451 before its rebase; it merged as 0.23.175) | `e6554fc4e2d1…` | commit 4518e3f, tree equal to its merge then |
| confconsole | 2.2.3+keel30 | `3b3d6ab6ce7c…` | master f65f618 (pull request 50), built on the build host |
| confconsole | 2.2.3+keel31 | `0148639e91bc…` (local build of the pull request head) | pull request 52, e8af555 |

The test nodes take the published image `debian-13-keel-wordpress_19.0-26`
(stable 2026-12-08, sha256 `5213b211…`: keel 0.23.165, confconsole
2.2.3+keel29). The image is not rebuilt. A fresh node is made with
`inithooks.service` masked, the packages above go in with `apt-get install`
of the local files, then the mask is removed and the container restarts, so
the first boot runs on the new packages.

The preseed of every node is the maintainer's case: `installation.mode:
simple` (tests 4 and 5, 6), `hub.api_key`, secret files, and no `appliance`
and no `overlays`. Tests 1 to 3 have no mode in the preseed.

Sites: BR1 test VM (`keel-pve-br1`) and BR2 (`keel-pve-br2`). CTs 9661 to
9664 on BR1, 9670 on BR2. The logs are in agent S's harness,
`repos/agentS/rt/logs/`.

## Results

| # | Test | Node | Result |
| --- | --- | --- | --- |
| 1 | Fresh simple WordPress, the 3 questions answered Yes | 9661 BR1 | PASS |
| 2 | The same, the 3 answered No | 9662 BR1 | PASS |
| 3 | One word of the spec changed (`coraza: enabled`), then apply | 9662 BR1 | PASS |
| 4 | Headless first boot (preseed with the mode and `hub.api_key`) | 9663 BR1, 9670 BR2 | FAIL on 2.2.3+keel30, PASS on 2.2.3+keel31 |
| 5 | Upgrade of an existing node (no appliance in its spec) | 9664 BR1 | PASS |
| 6 | On that node: secret files removed, `keel spec complete`, dry run, apply | 9664 BR1 | PASS |
| 7 | Decision 0090 upgrade test on the 12 stable images and OpenCloud | 14 CTs, BR1 | PASS |

### 1. Yes to the 3 questions (9661)

The mode step ran as keel-init runs it (`_TURNKEY_INIT=1 keelfirstboot.py
mode`) on a terminal of 40 by 120, driven by a script that chooses Simple
and answers each question. The screens came in this order: the mode menu,
"Turn on CrowdSec?", "Turn on Coraza?", "Turn on Anubis?". The spec then
names `appliance.name: wordpress` and the 9 overlays of the chain, with
`crowdsec`, `coraza` and `anubis` enabled, and `firewall.state: enforce`.

- `crowdsec`, `crowdsec-firewall-bouncer`, `nginx`, `anubis@keel`: active.
  `cscli bouncers list`: the firewall bouncer is validated. The tables
  `ip crowdsec`, `ip6 crowdsec6` and `inet keel` are loaded.
- `keel diff`: exit 0, "16 same, 0 drift".
- WordPress through Nginx, Coraza and Anubis:

  | Request | Status |
  | --- | --- |
  | `GET /?q=<script>alert(1)</script>` | 403 (Coraza) |
  | `GET /keel-health?keel-waf-probe=<script>…` | 403 |
  | `GET /` as a browser | 200, the Anubis challenge |
  | login as admin | 302 to /wp-admin/ |
  | the block editor page | 200, with its REST nonce |
  | save a draft (REST JSON) | 201 |
  | update and publish | 200; read back: the content is saved |
  | delete, as the block editor sends it (POST with `X-HTTP-Method-Override: DELETE`) | 200, deleted; read back: 404 |

- Monit: active, `monit -t` "Control file syntax OK". The preseed says
  `monitor.enabled: false`, so the node has the system checks only.

A raw HTTP `DELETE` gets 403 from Coraza (404 with Coraza off, on 9662).
The block editor does not send it: `wp.apiFetch` sends POST with the method
override. This is the behaviour of Coraza in the cloud modes too.

### 2. No to the 3 questions (9662)

The spec has `crowdsec`, `coraza` and `anubis` disabled. Their units are
disabled and inactive. `keel diff`: exit 0, no drift. The XSS probe gets
200 and there is no challenge, as expected with the 3 off. The block editor
save, update and delete pass.

### 3. One overlay turned on by the spec (9662)

`overlays.coraza: disabled` changed to `enabled` in
`/etc/keel/instance.yaml`, then `keel spec apply --system`: exit 0, "3
change(s), 0 failed" (the coraza state hook, its record). `keel diff`: exit
0, no drift. The XSS probe and `keel-waf-probe` now get 403. The block
editor save, update and delete still pass.

### 4. Headless first boot (9663 BR1, 9670 BR2)

With confconsole 2.2.3+keel30, both nodes finished the first boot with
no `appliance` and no `overlays`, as the maintainer's node did. The journal
said `keelfirstboot mode: hub.api_key is declared`: an older rule skipped
the mode step of a preseed that declares the Keel Cloud key, before the new
completion could run. The fix is confconsole pull request 52 (2.2.3+keel31):
a declared mode is never skipped, and the hub key or `HUB_APIKEY=SKIP` only
means that nobody is asked.

With 2.2.3+keel31, on new containers, both nodes say in the journal:
"installation.mode is declared (simple): the appliance and the overlays the
spec left out are written (crowdsec enabled, coraza enabled, anubis
enabled, nobody to ask): keel apply: exit 0". The spec names the appliance
and the 9 overlays. On 9663: the 4 units are active, the firewall is in
enforce (Webmin 12321 closed), `keel diff` exit 0 with no drift, and the
WordPress checks of test 1 give the same results.

### 5. Upgrade of an existing node (9664)

9664 is made from the published image with the maintainer's preseed and
the packages of the image (keel 0.23.165, confconsole 2.2.3+keel29). Its
first boot ended with no appliance in the spec. Before and after `apt-get
install` of keel and confconsole 2.2.3+keel30:

| Fact | Result |
| --- | --- |
| nft ruleset | same |
| listening sockets (`ss -lntu`) | same (14) |
| sha256 of the spec | same |
| unit files | one new: `keel-database-fallback.service`, enabled and inactive; keel 0.23.166 and later install it, and the 0090 test of 0.23.173 shows the same line |
| failed units | 0 before, 0 after |
| `keel diff` | exit 0, no drift; the new line `appliance: not declared (warning: …)` |

Then confconsole 2.2.3+keel30 to 2.2.3+keel31 on the same node: the nft
ruleset, sockets, spec and unit files are the same.

### 6. The existing node is completed by a person (9664)

1. `rm` of the 3 secret files that the preseed gave the first boot.
2. `keel spec complete --dry-run`: 10 lines, nothing written (the sha256
   of the spec is the same). The states: `nginx` enabled and `installer`
   enabled; `etcd`, `crowdsec`, `vip`, `anubis` and `syncthing` disabled
   (from systemd); `wireguard` and `coraza` disabled (the default of the
   mode: they run no unit).
3. `keel spec complete`: the 2 sections are added at the end of the file,
   the copy is `instance.yaml.before-complete`, both mode 0600.
4. `keel spec apply --system --dry-run`: exit 0. Its second line:
   "before any change: the firewall closes these public ports for the
   first time …: tcp 22 on IPv4 …; udp 0.0.0.0:12321 …; tcp 0.0.0.0:12321
   …; tcp [::]:12321 of webmin.service". Its first line: the first boot is
   over, no secret of `secrets` is read.
5. `keel spec apply --system`: exit 0, the same 2 lines before any change,
   "11 change(s), 0 failed". The secret files were not needed.
6. After: unit files the same as before the apply (no overlay changed
   state), sockets the same, the firewall in enforce with public tcp 80
   and 443 and SSH on IPv6. `keel diff`: exit 0, no drift.

Before this change, the same steps failed at step 4 on
`overlays.syncthing` and at step 5 on the secret files (agent S, CT 9660,
the same day).

## 7. Decision 0090

The harness of the 0.23.173 test (`repos/evidence-0090-0.23.173`),
copied to `repos/agentS/0090-0.23.174`. Its logs and per-node summary
are there (`logs/`, `tmp/report.txt`). Candidates: the keel build of pull
request 451 (`e6554fc4`) and confconsole 2.2.3+keel30 (`3b3d6ab6`), sha256
checked on every node. The images are the 12 of stable 2026-12-08; stage B
upgrades them from trixie (keel 0.23.173). OpenCloud is the testing image
19.0-7, with trixie-testing on as it ships.

| Stage | Result on the 13 images |
| --- | --- |
| C, the install alone | apt simulation: only the 2 candidates, 0 new, 0 removed; `dpkg --audit` empty; ruleset, sockets, spec sha256, files under /etc/keel, unit-file states and overlays the same; 0 failed units |
| C, `keel diff` | exit codes as in the 0.23.173 test (0, or 14 from the filesync drift that was there before); the warning "names no appliance" on 0 nodes, since every one of these specs names its appliance |
| E, an attended apply | exit 0, 0 failed, the same number of changes and the same diff exit as 0.23.173; the only changed line says that the first boot is over and no secret of `secrets` is read |
| F, after a reboot | `running`, 0 failed units; the firewall change across the reboot as in 0.23.173 |

The install restarts some units: 11 on 8 images, up to 16 on Odoo. The
0.23.173 test had 11 or 13. On the database images the extra restart is
`keel-database-fallback.service`, which keel 0.23.173 added during its
own test, so that test could not show it. No unit changed state.

The probe from outside 60 to 90 s after the reboot timed out on
different nodes in 2 runs (load of the test VM 17 to 75). The contract
checks 1 to 2 minutes later passed. This is the slow-host case, not a
defect of the candidates.

An extra node, WordPress simple with no appliance in its spec: the install
changed nothing; `keel diff` gave the new warning once, exit 0; `keel spec
complete --dry-run` proposed the appliance and the 9 overlays and wrote
nothing.

The forewarning printed 0 lines on these 14 nodes: their firewalls were in
enforce already. Test 6 shows it on a node that was not.

confconsole 2.2.3+keel31 changes only the skip rule of the first-boot mode
step. Its upgrade from 2.2.3+keel30 on CT 9664 changed no ruleset, socket,
spec or unit file (only a timer of the moment).

## Clean-up

Destroyed with `pct destroy --purge`: 9660 to 9664 (BR1), 9670 (BR2),
and the 14 CTs of the 0090 test (9665 to 9669, 9671 to 9679, BR1).
`pct list` shows no CT in 9660 to 9679 on either site.

## Publication

- confconsole 2.2.3+keel31 (`995622d0…`, built on the build host from
  master 40ca78a; its files are the same as the build tested here) went
  to trixie-testing in apt pull request 162. After the mirror push,
  `bin/verify-repo` from outside said: good signatures with the testing
  key, the sha256 of `Packages` matches `Release`, and the pool file has
  that sha256. The promotion to trixie is apt pull request 164. It waits until the
  integrated gate puts keel 0.23.175 or later in trixie, for 2 reasons:
  the 0090 run above used the keel build of pull request 451, not keel
  0.23.173; and keel-init names `keel spec complete`, which keel has from
  0.23.175. confconsole pull request 53 (2.2.3+keel32) raises the
  dependency to keel (>= 0.23.175), and it goes to trixie with that keel.
- keel is not published here. Pull request 451 merged as 0.23.175
  (991c8db); the integrated gate publishes keel.
