# Keel MdBook 19.0-1 and 19.0-3: the real tests of decision 0110

Date: 2026-12-16 and 2026-12-17. The time zone is UTC.

The tests that decision 0110 ("What makes it accepted") asks for, of the
appliance keel-mdbook (Keel-Linux/keel-mdbook). No secret is in this
file: the webhook secret, the deploy keys and the private repository are
not shown. Output is trimmed.

## Result

**PASS** for the source of keel-mdbook master (the commit is in "For the
release round"), with the 4 defects below fixed. This file is not a
commissioning record. The image 19.0-1 is not released, and the
commissioning of decision 0075 (LXC and ISO, BR1 and BR2) is a step of
the release round of the coordinator. That round builds 19.0-3 on a new
core and web chain from trixie.

The tests of 2026-12-17 ran on the template 19.0-1 (build of master
`2d63700`, sha256 `512c544c...d309f296`), upgraded by apt to the trixie
packages after the integrated gate (keel 0.23.177, confconsole
2.2.3+keel33, inithooks 2.3.6+keel44, anubis 1.27.0-0+keel5), with the
files of the fixes copied in. They did not run on a 19.0-3 image.

| Part | Result |
| --- | --- |
| The installer of decision 0106, headless first boot | PASS: the full instance description, every overlay written, CrowdSec, Coraza and Anubis on, `app.options` kept |
| Seed of an empty private repository, refusal on a repository with a commit | PASS |
| Webhook with all overlays on | FAIL on 19.0-1 (Coraza 403), PASS after keel-mdbook#2 |
| Search index behind Anubis | FAIL on 19.0-1 (no challenge), PASS after keel-mdbook#2 |
| A broken commit keeps the last good site, with all overlays on | PASS |
| Overlays off and on by one word of the spec, `keel spec apply --system`, `keel diff`, `keel-mdbook diff` | PASS on Proxmox VE and on Incus |
| Debian 12 Incus host (kernel 6.1), the options of the maintainer's node, and a default container | PASS: every unit runs, static users, 0 failed, first boot on `/dev/console`; 0 AppArmor denials after keel-mdbook#4 (4 for each push before) |

## Where the tests ran

- Prototype: CT 9750 on the BR1 test VM, from the template
  `debian-13-keel-web_19.0-17`, with mdbook and git from Debian and the
  overlay of the branch copied in. It answered the design questions
  before the image existed.
- The image: the mdbook layer on the core and web layers of release
  2026-12-08 (pool `stable-10`, with `mdbook 0.4.48+ds-2` added to it,
  one line), release directory 2026-12-17 on the build host.
- The tests of 2026-12-17: CT 9751 on the BR1 test VM (Proxmox VE 9.2),
  and VM 9760 on the BR1 test VM as the Incus host (see Test 7).
- A browser: Chromium 1248 with Playwright on the workstation, through
  an SSH tunnel to the node (`bookcheck.js`: every page of the table of
  contents, the search, the theme menu, the sidebar, the console, the
  requests).

## A defect of the Debian package of mdbook

Debian's mdbook 0.4.48+ds-2 writes pages that name `book.js` and
`fonts/fonts.css`, but it writes neither file (the Debian patch
`remove-excluded.patch` removes the JavaScript of the theme). Without
`book.js` the theme menu and the sidebar button do nothing: the browser
check failed at "#navy not visible". The layer ships `book.js` of the
Debian source of mdbook 0.4.48+ds-2 (sha256 `ed82849d...e349c`) and an
empty `fonts.css`; each build adds them when the output names them and
does not have them. With them the browser check passes. A report to
Debian is an outside statement: it is for the maintainer.

## Test 1: a public book and a private repository

- Public, HTTPS, no key: `https://github.com/rust-lang/api-guidelines`
  (branch master), headless first boot: fetch ok, build ok in 1 s,
  `BOOKCHECK PASS` (all pages 200, `print.html` 200, the search finds
  "naming" in 32 places, the theme changes to navy, the sidebar closes
  and opens, 0 console errors, 0 failed requests, 0 requests to another
  host). `https://github.com/rust-embedded/book` (the book of the
  preseed of the contract): fresh first boot, `BOOKCHECK PASS`.
- Private, SSH, deploy key: a private repository made for the test under
  Keel-Linux on git.pop.coop (deleted after). The node's public key went
  in as a deploy key; `keel-mdbook test-access` said `ACCESS OK`; the
  book built and served.

## Test 2: the seed of an empty repository

- The empty private repository, a deploy key with write access,
  `book_seed=true`: the node pushed the sample book as the first commit
  (author "Keel MdBook", commit message "The sample book of Keel
  MdBook"), fetched it and built it. Forgejo shows that one commit.
- A repository that has a commit is never written (2026-12-17, CT 9751):
  the marker file of the seed removed, `book_seed` still true, a new
  fetch: "no new commit", no push, the marker not made again; Forgejo
  still shows the one commit. With `book_branch=other` (a branch that is
  not there, in a repository with a commit): "the repository has no
  branch other", no push, the last good site served.

## Test 3: the interval and the webhook

- The timer: `keel-mdbook set book_interval=1h` wrote the drop-in
  (`OnUnitActiveSec=1h`, `RandomizedDelaySec=6min`); `manual` disabled
  the timer; `15min` enabled it again; `keel-mdbook diff` said "no
  drift" after each.
- A Forgejo webhook (type forgejo, push events, the secret of the node)
  on the private repository: a push from the workstation built and
  served the new commit in 1 s (journal: hook 202, fetch, build).
- On the node: GET 405; a query string 400; a wrong signature 403 and no
  fetch; no signature 403; the Forgejo signature 202; the GitHub
  signature (`X-Hub-Signature-256`) 202. From another host: 6 answers,
  then 429 (10 a minute, burst 5). The loopback (Monit) is not counted.

## Test 4: a broken commit keeps the last good site

Each of these commits, pushed to the private repository, left the last
good release served (HTTP 200), and `keel-mdbook check` said why (exit 1,
the Monit check alerts):

- a `book.toml` with `[preprocessor.evil] command = "sh -c id"`: refused,
  nothing ran;
- an `output.html.redirect` key with `../`: refused;
- a chapter in `SUMMARY.md` that is not there: mdbook failed;
- a chapter `../x/esc.md` (mdbook writes it outside its output): the
  build failed with "the book wrote outside its output", and the file was
  removed;
- symbolic links to the deploy key and to `/etc/passwd`: git wrote them
  as plain files that hold the link text; the pages show no key;
- `{{#include /etc/hostname}}`, `{{#include ../../../../etc/os-release}}`
  and `{{#include ../../repo.git/config}}`: the pages are empty there
  (the build unit sees an empty /etc and /var).

The next good commit built and was served each time.

## Test 5: the sandbox of the units

A drop-in replaced the program of each unit with a probe (the unit kept
all its other lines). On Proxmox VE LXC (unprivileged, CT 9750):

| Unit | deploy key | webhook secret | spec | /etc/passwd | network | writes |
| --- | --- | --- | --- | --- | --- | --- |
| keel-mdbook-build (_mdbook) | no | no | no | no | closed (IPv4 and IPv6) | site only |
| keel-mdbook-hook (_mdbookhook) | no | yes | no | yes | closed | hook only |
| keel-mdbook-fetch (_mdbookgit) | yes | no | no | yes | open | git only |

The build has no network on every host because of `IPAddressDeny=any`
and `RestrictAddressFamilies=AF_UNIX`. On a Debian 12 Incus host,
`PrivateNetwork=yes` gave no namespace (the namespace of the unit was the
namespace of PID 1), and an `AF_INET` or `AF_INET6` socket still failed
with EAFNOSUPPORT (Test 7).

## Test 6: the installer, the overlays and the webhook (Proxmox VE)

CT 9751, from the template 19.0-1. The first boot was held
(`RUN_FIRSTBOOT=false` before the first start), `apt-get full-upgrade`
installed keel 0.23.177, confconsole 2.2.3+keel33, inithooks
2.3.6+keel44 and anubis 1.27.0-0+keel5 from `trixie` (the testing suite
is off), and then the first boot ran with no person at the console. So
the first boot is the one a 19.0-3 image has. The preseed declared the
mode and the book (the private repository by SSH, `book_seed: true`)
and no overlay.

The installer (confconsole keel33, `keelmode.py`): `unattended` and
`completed` write the appliance and every overlay that the description
leaves out. `is_question` offers CrowdSec, Coraza and Anubis where the
column of the manifest is `disabled`, and `unanswered` turns them on
with nobody to ask. `with_mode` copies the whole description, so
`app.options` stays. The mdbook manifest has `modes: [simple]` and no
overlay column of its own, so the three are offered. Result in
`/etc/keel/instance.yaml`: all 9 overlays of the chain, `crowdsec`,
`coraza` and `anubis` enabled, the `book_*` options as given.
`anubis@keel`, `crowdsec` and `crowdsec-firewall-bouncer` active, the
site `default-anubis`. The only drift of `keel diff` was the preseed's
IPv6 method (`auto`, the CT has `dhcp`); with the spec changed to `dhcp`,
`keel diff` exit 0.

The interactive path (a person answers "Turn on CrowdSec?" and so on)
did not run here: it is part of the lxc-interactive pass of the round.

Seed and webhook, all overlays on:

- The deploy key (write) on the empty repository, `keel-mdbook
  test-access`: "ACCESS OK: the repository is empty". `build-now`: the
  node pushed the sample book (commit `1ee7bcd7`), fetched and built it.
- A Forgejo webhook (type forgejo, push, HTTP to the CT): a push gave
  202 and the new site in 2 s.
- From another host: GET 405, a wrong signature 403 (5 times), then 429
  (the rate). No CrowdSec decision after 20 bad requests.
- A browser (`Mozilla` user agent) gets the Anubis challenge, GPTBot the
  deny page, the static files of the release come with no challenge.
- Coraza: `?id=1' OR 1=1--` and `?q=<script>...` answer 403.

**Defect 1 (keel-mdbook#2).** A commit message with `<script>alert(1)
</script>` and `SELECT ... OR '1'='1'`: Forgejo got 403 from Coraza (the
Core Rule Set reads the JSON body), and the site changed only at the
next pull of the timer. Fix: rule 10120 in
`/etc/coreruleset/plugins/keel-mdbook-before.conf` does not read the
body of a POST to `/keel-mdbook/hook` (the path compared whole after
`t:normalisePath`). After the fix, the same commit message: 202, the
site follows. A query attack on the same path still gets 403.

**Defect 2 (keel-mdbook#2).** With Anubis on, GPTBot got
`/searchindex.js` (the text of every page) with no challenge: the
static location of the keel-web front serves each `.js` file of the
release. Fix: an exact location in `keel-front.d` sends it to Anubis.
After the fix: GPTBot gets the deny page, a browser gets the challenge,
the loopback with no browser user agent gets 200. The browser check
through the challenge: every page 200, the search finds "webhook" in 3
pages (the index came through Anubis with its cookie), the theme
changes to navy, the sidebar closes. Two lines are most likely from the
challenge page and not from the book, which names its own icon: a
request for `/favicon.ico` (404) and the `blob:` URL of the worker of
Anubis. Without Anubis (Test 1) the check had neither.

The Nginx test of `conf.d/main` needed the map of
`conf.d/keel-anubis.conf` for the new route: without it, `nginx -t`
said `unknown "keel_anubis_connection" variable` (measured on the CT).
It is in keel-mdbook#2.

**Defect 3 (keel-mdbook#2, LOW).** A refused fetch said only "and the
repository exists.", the last line of git. It now names the `fatal:`,
`error:` and "denied" lines, at most two.

Two broken commits with all overlays on: a `book.toml` with a
preprocessor that has a command, and a `SUMMARY.md` with a chapter that
is not there (the same commit also had a chapter path with `../`, which
mdbook did not reach; Test 4 has it alone). Each failed, the last good
release stayed (200), and `keel-mdbook check` gave exit 1 with the
reason. No file `/tmp/pwned`.

The overlays off and then on, by one word each in the spec:

| Step | `keel spec apply --system` | `keel diff` | `keel-mdbook diff` / `check` | Units |
| --- | --- | --- | --- | --- |
| all three disabled | 15 changes, 0 failed | exit 0 | 0 / 0 | anubis, crowdsec inactive; site `keel-default` |
| webhook with the overlays off | | | | 202, site follows |
| all three enabled | 11 changes, 0 failed | exit 0 | 0 / 0 | all active; site `default-anubis` |

The two checks of the new operator journey file (keel-mdbook#3,
`tests/journey.yaml`, decision 0109) passed on this node. Without rule
10120 the hook check fails (negative control).

## Test 7: a Debian 12 Incus host

The Incus host of agent U (VM 9681) was destroyed at the end of its
work, so a new one was made the same way: VM 9760 on the BR1 test VM,
Debian 12.15 generic cloud image (sha512 checked), kernel
6.1.0-58-amd64, Incus 7.7 of Zabbly, a btrfs pool. The template 19.0-1
went in as a split image (sha256 `512c544c...` checked on the host).

Control first: in a container with `security.nesting=true`,
`security.idmap.isolated=true` and `raw.lxc: lxc.tty.max=2` (the options
of the maintainer's node), `systemd-run -p DynamicUser=yes /bin/true`
fails with 217/USER, and the host logs `apparmor="DENIED"
operation="file_lock" family="unix" sock_type="dgram"`. So this host
has the condition of the maintainer's node.

Two containers, each held before the first boot, upgraded by apt to the
trixie packages, then the first boot with no person (the public book
`rust-embedded/book`, no overlay in the preseed):

| | k2-mb-maint (the options above) | k2-mb-default (no option, no `raw.lxc`) |
| --- | --- | --- |
| first boot | done, `RUN_FIRSTBOOT=false` | done on `/dev/console` (no `/dev/tty1`; the drop-in of inithooks keel44, `TTYPath=/dev/console`) |
| systemd | running, 0 failed | running, 0 failed |
| units | fetch `_mdbookgit`, build `_mdbook`, hook `_mdbookhook`, `anubis@keel` `_anubis`, all `DynamicUser=no` | the same |
| overlays (0106) | the three on, active | the three on, active |
| the book | fetch ok, build ok, `/`, `/print.html` 200, `keel-mdbook check` 0 | the same |
| `keel diff`, `keel-mdbook diff` | 0, 0 | 0, 0 |
| console | `/dev/tty1` is there, inithooks `TTYPath=/dev/tty1`, `incus console --show-log` shows the login prompt | `incus console --show-log` shows the confconsole screen of the book |

The overlays off and on (one word, apply, diff) on k2-mb-maint: 11
changes and 0 failed each way, `keel diff` exit 0, `keel-mdbook diff`
and `check` 0, 0 AppArmor denials.

**Defect 4 (keel-mdbook#4).** Each start of the build unit and of the
webhook unit logged two AppArmor denials on the host (`operation=
"file_lock"`, `comm="(l-mdbook)"`): 4 lines for each push.
`PrivateNetwork=yes` gives no namespace on this host and makes these
lines. With `PrivateNetwork` removed (`IPAddressDeny=any` and
`RestrictAddressFamilies=AF_UNIX` stay): an `AF_INET` and an `AF_INET6`
socket fail with EAFNOSUPPORT on Incus and on Proxmox VE, the webhook
and the build work, and the host logs 0 denials.

With the files of keel-mdbook#2 and #4 on both containers: a restart, a
signed hostile push, a build, the journey checks `hook` and `search`
pass on both, and the host logs 0 AppArmor denials.

The contract of the commissioning (`tests/commission.yaml` of master)
with the three overlays on, on both containers: the 5 command proofs
exit 0, the 7 URLs give the status the contract wants (with
`/.nojekyll` 404 and port 12321 200), the forbidden paths are not
there, and the 6 services are active. The proof of the root password
was not run (the password is the runner's). `zz-check` of master on the
tree of CT 9751 fails only on the files that each node makes at its
first boot, as it must on a node and not on an image. The layer build
itself is the round's: it did not run with these changes.

For the lxc-interactive and vm-iso passes: confconsole keel33 shows
"Turn on CrowdSec?", "Turn on Coraza?" and "Turn on Anubis?" when a
person is at the console. They are not in `questions:` of the contract.
The runner sends Enter to a screen that is not a question of the
contract (`lib/commission/console.sh`), so it takes Yes, the default.

## For the release round

- Build keel-mdbook master `86789c89` (merge of #4): changelog 19.0-3. It has the
  fixes of keel-mdbook#2 and #4 and the journey file of #3.
- Build it on a new core and web chain from trixie (keel 0.23.177,
  inithooks keel44, confconsole keel33 or later), with `mdbook
  0.4.48+ds-2` in the pool.
- `conf/appliances` needs the line `mdbook web` (apt pull request 163,
  open for the round).
- The commissioning of decision 0075: `tests/commission.yaml` (simple
  mode only: lxc-interactive, lxc-preseed, vm-iso on BR1 and BR2), and
  the journey stage of decision 0109 with `tests/journey.yaml`.

## Security review

A security review (a separate agent, read-only) of the code before the
merge found no critical defect. Its findings were fixed in the pull
request and reviewed again: the size of a tree is checked before git
writes it; `LimitFSIZE=1G`; `git gc` after each fetch; the build unit
sees an empty /etc, /var, /run and /sys; a write of the book outside its
output fails the build; root writes no file through a path that another
user can change; the webhook compares bytes and has no token mode.

## Open items

- Debian: mdbook 0.4.48+ds-2 names `book.js` and `fonts/fonts.css` and
  does not ship them. A report to Debian is an outside statement for the
  maintainer. A draft of the report is ready for him.
- keel#459: keel applies `app.options` only at the first boot. Until
  then `keel-mdbook apply` and `keel-mdbook diff` do it for this
  appliance.
- The front of keel-web serves each `.js` file of a release with no
  challenge. An application that puts its text in a `.js` file must add
  an exact Anubis location, as keel-mdbook#2 does.
- The installer offers Anubis to every appliance whose column says
  `disabled`; a manifest cannot say "never offer it" (see keel-opencloud
  issue 12). keel-mdbook works with the three on, so it needs no such
  key.
