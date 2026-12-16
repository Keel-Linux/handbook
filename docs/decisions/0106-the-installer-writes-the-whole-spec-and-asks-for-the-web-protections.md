# 0106: The installer writes the whole spec, and asks for CrowdSec, Coraza and Anubis in every mode

Date: 2026-12-16
Status: **accepted by the coordinator, 2026-12-16**. The coordinator
gave the decisions of "Decision" below as final and delegated the
design of the upgrade path. The real tests of "What makes it accepted"
go in `evidence/2026-12-16-decision-0106-installer-spec-real-test.md`.
The code is keel pull request 451 (0.23.175) and confconsole pull
requests 50 and 52 (2.2.3+keel31).

## What was asked

On 2026-12-16 the maintainer used a real WordPress container in the
simple mode (keel 0.23.173, keel-core 0.1.5, keel-web 0.4.5). He asked
for two things:

1. `/etc/keel/instance.yaml`, as the installer writes it, is complete.
   It names `appliance.name` and every overlay of the chain, with its
   state. Then an operator changes one word and runs `keel spec apply
   --system` to turn an overlay on or off. On his node the spec had
   neither section. `overlays` without `appliance` is an error, so he
   had to find the list with `keel inspect`.
2. In every mode, the simple mode too, the installer asks whether to
   turn on Coraza, CrowdSec and Anubis. The spec records the answer,
   `enabled` or `disabled`. This applies to every appliance, because
   every appliance is built on Core and most on Web.

The coordinator then found 3 more faults on the same node:

3. The first boot ran `[10keel-system] apply --system-only` on a spec
   with no appliance. It said "4 changes, 0 failed", but it converged
   no overlay, no Monit file and no firewall. `keel diff` said "no
   successful apply is recorded", and Webmin listened on 0.0.0.0:12321.
4. After the operator added the 2 sections, `keel spec apply --system
   --dry-run` refused `overlays.syncthing` as not declared. `keel diff`
   only warned about the same overlay.
5. Then the real apply refused: `secrets.root_password:
   /etc/keel/secrets/root_password: secret file not found`. The preseed
   had given these files to the first boot, and they were gone. The
   dry run had not checked them. So a person could not apply the spec
   of such a node again.

## What was found

The test is on CT 9660 (BR1), from the published image
`debian-13-keel-wordpress_19.0-26` (sha256 `5213b211`, keel 0.23.165,
confconsole 2.2.3+keel29). Its preseed declares `installation.mode:
simple` and no `appliance`.

- The mode step of the first boot (`75keel-role`, `keelfirstboot.py
  mode`) skips a spec that declares `installation.mode`. So nothing
  writes `appliance` or `overlays` on a preseeded node. The interactive
  first boot writes both: the commissioning of 2026-12-08 shows it.
- With no appliance, keel converges no overlay, no Monit file and no
  firewall. `derived.firewall` says "no appliance manifest is
  resolved".
- With the 2 sections added by hand, the dry run stops on
  `overlays.syncthing` (`filesync.undeclared_problem`), which refuses
  in every mode. Keel#224 needs that refusal on a pair only.
- With `syncthing` added too, the dry run plans the first enforce of
  rule B (decision 0097). It closes 12321 of Webmin on 0.0.0.0 and [::],
  and SSH on IPv4 (decision 0098, answer 6). The real apply says these
  lines at the firewall step, after the other steps acted.
- `apply --system` runs the conf phase too. The conf phase reads every
  secret file, also after the first boot, when the last hook of
  inithooks has emptied the conf. The dry run reads no secret file.

## The candidates

**A. `ask` in the manifests.** Core gets `crowdsec: {simple: ask}`, and
Web gets `coraza` and `anubis` the same. keel refuses `ask` for an
overlay whose manifest declares no `screen` (the rule in
`keel.manifest.resolve`), and none of the 3 overlay manifests declares
one. So keel-overlay-crowdsec, keel-overlay-coraza and
keel-overlay-anubis change too, with versioned dependencies. An upgrade
that installs the new Core manifest before them leaves the chain
unresolved on every node. And keel gives no default for `ask`: a spec
that names the appliance and leaves out one of these overlays becomes
an error after the upgrade, where it takes `disabled` today. To keep
the state, keel must read each overlay on the machine at each apply.

**B. The manifests stay `disabled`, and the installer has the list of
the questions.** The simple column stays `disabled`, which is the
default keel gives an upgraded node that does not name the overlay. The
installer asks for the 3 overlays where the column of the mode says
`disabled`, and writes the answer. With nobody to ask, it writes
`enabled`. keel and the manifests do not change for this part.

B is chosen. An upgrade changes no machine, because no manifest and no
keel rule changes. A spec that the installer writes always names the 3
overlays, so the default of the manifest never applies to a new node.
The cost: the list of the 3 overlays is in confconsole
(`keelmode.OFFERED`) and not in a manifest. A new overlay of this kind
needs a confconsole change.

## Decision

1. **The installer writes the whole spec, in every mode.** The mode
   step writes `appliance.name`, `installation.mode` and every overlay
   of the chain. A spec that declares `installation.mode` (a preseed)
   does not skip the step any more. The step writes `appliance.name` and
   every overlay that the spec leaves out, keeps what the spec declares,
   and applies. It writes no `firewall.state`: the preseed did not
   choose the mode on this screen. A spec that names the appliance and
   every overlay stays as it is. If the first boot left the step to
   keel-init (no terminal, or ESC), it writes a mark, and keel-init asks
   the same questions and writes the same sections. Without the mark
   (a node in use), keel-init changes nothing: it shows the mode and
   the commands of item 5.
2. **The installer asks for CrowdSec, Coraza and Anubis.** In every mode
   where the column of the mode says `disabled` for one of them, the
   mode screen asks one yes or no for it. Today that is the simple
   mode. The cloud modes have them `enabled`, because the pair needs
   them, and ask nothing. Each question says in one line what the
   overlay does and in one line what it costs. Yes is the first answer.

   | Overlay | What it does | What it costs |
   | --- | --- | --- |
   | CrowdSec | It reads the logs and bans, in the firewall, the addresses that attack the node. The access network (decision 0098) and the mesh are never banned (keel#303, keel#330). | Some memory. An address that sends many bad requests is banned for some hours, also the address of a person. |
   | Coraza | A web application firewall in Nginx, with the OWASP Core Rule Set. | It can refuse an unusual request of the application. Each request takes a little longer. |
   | Anubis | The browser of a new visitor solves a short proof-of-work challenge before the first page. | A short wait at the first visit. A browser without JavaScript cannot pass. |

   ESC is not an answer. confconsole asks whether to quit, and then
   keel-init asks the question again.
3. **With nobody to ask, the 3 are on.** A first boot with no terminal
   (a spec given, cloud-init, the cidata of Proxmox, an inithooks
   preseed) writes `enabled` for each of the 3 overlays that the spec
   does not declare, applies, and says it in the journal. The `ask` of
   a manifest has no such answer: as before, it waits for keel-init.
4. **The manifests do not change.** keel-core and keel-web keep
   `disabled` in the simple column. keel keeps its rule: an overlay
   that a spec does not name takes the default of its manifest, and
   `ask` stays an error there. So an existing node gets no change of
   state from this decision.
5. **An existing node gets a warning and one command, not a change.**
   A node from before confconsole 2.2.3+keel30 can have a spec with no
   appliance. keel does not complete it by itself, and it does not
   begin enforcement on such a node by itself: an enforce that keel
   starts with no person can close SSH on IPv4 and Webmin. Instead:
   - `keel diff` shows an `appliance` line, `not declared`, with a
     warning. The line is not drift, so the exit code does not change.
   - `keel spec complete` writes `appliance.name` and each overlay that
     the spec leaves out, at the state that the machine has now
     (systemd, as `keel inspect` reads it). An overlay that runs no unit
     and was never applied takes the default of the mode, which is what
     the image installed. If the units of an overlay disagree (one
     enabled and one not), the command does not guess: it names the
     overlay, writes nothing, and the person declares it. The command
     adds the sections at the end of the file, keeps a copy beside it (`instance.yaml.before-complete`,
     mode 0600), and writes no `firewall` section. `--dry-run` writes
     nothing.
   - The person then runs `keel spec apply --system --dry-run`, reads
     it, and applies.
6. **The first close of a public port is said before any change.**
   When an apply moves the firewall to enforce for the first time, or
   closes SSH on IPv4 for the first time, it says each public port that
   it closes in one line, before its first action. The dry run says the
   same line. The line also names `firewall.allow` and `firewall.state:
   report`. A node that is in enforce already is not told again.
7. **After the first boot, `apply --system` reads no secret file.** The
   conf is for the first boot only. When `/etc/default/inithooks` says
   `RUN_FIRSTBOOT=false`, `apply --system` runs the system phase alone,
   as `--system-only` does, and says so in its first line. It reads no
   file of `secrets`. A populated conf is kept, so no file of `secrets`
   is read for it either. The system phase still reads the secret files
   of `database`, `hub`, `network` and `monitor`, so these are checked
   before any change. The dry run checks the secret files that the same
   run without `--dry-run` reads, and no others. So the dry run refuses
   what the apply refuses.
8. **A simple spec without `overlays.syncthing` is not refused.** No
   pair forms in the simple mode, so the default of the manifest is
   enough, with the warning that `keel diff` and `keel spec validate`
   give. The cloud modes still refuse it (keel#224).
9. **No mesh, VIP or administrator WireGuard question in simple.** The
   mesh (`wireguard`, wg0) and `vip` are not offered in the simple
   mode: one node has no mesh and nothing to fail over to. The
   WireGuard access of the administrators (decision 0098, keel-access)
   works in simple already, from confconsole, Instance, Admin access.
   The installer does not ask for it. Each enrolment needs the name of
   a computer, and it shows a command with a secret that works one
   time. That command must go to the plain terminal, never to a dialog
   box. This is not a small change, and the menu does it already.

## What makes it accepted

The real tests run on CTs 9660 to 9679 (the BR1 test VM, and BR2). The
fresh nodes take the published WordPress image of 2026-12-08 with
inithooks masked. The packages of this note go in from trixie-testing,
then the first boot runs.

1. A fresh simple WordPress, the 3 questions answered Yes. The spec
   names the appliance and every overlay. The block editor of WordPress
   saves and deletes a post behind Coraza. The probe
   `?keel-waf-probe=<script>` gets 403. A new visitor gets the Anubis
   challenge. `crowdsec` and `crowdsec-firewall-bouncer` are active.
   `keel diff` is clean, and the Monit checks pass.
2. The same with the 3 answered No: the spec says `disabled` for each,
   and `keel diff` is clean.
3. On the node of test 2, one word of the spec changes to `enabled`,
   then `keel spec apply --system` turns that overlay on, and `keel
   diff` is clean.
4. A headless first boot (preseed with `installation.mode: simple`, no
   terminal): the spec gets the appliance and the 3 overlays `enabled`,
   with no question.
5. An existing node of the published image (preseeded, no appliance in
   its spec) upgrades to the packages of this note. No overlay, unit,
   firewall table or listening port changes. `keel diff` shows the
   `appliance` warning.
6. On the node of test 5, the secret files of the preseed are removed.
   The person runs `keel spec complete`, then the dry run, then `keel
   spec apply --system`. The dry run and the apply say the same ports
   before any change. The apply succeeds with no secret file. No
   overlay changes state, and `keel diff` is clean after it.
7. The upgrade test of decision 0090 on the 12 stable images and
   OpenCloud passes before confconsole 2.2.3+keel31 goes to trixie.
   keel 0.23.175 goes there through the integrated gate.

## What this note does not change

- The `ask` of a manifest keeps its meaning: a question that only the
  installer puts, which never reaches a spec.
- Decision 0097 rule B and decision 0098 answer 6 do not change. This
  note only makes the plan say the first close earlier.
- The images are not rebuilt for this note. A new node gets the new
  confconsole from the next image round, or from the update at its
  first boot (95secupdates installs it only when it is a security
  update, so in practice from the next round).
