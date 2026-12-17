# Evidence: the upgrade case of the manifest key `refuses:` (keel 0.23.178)

Date: 2026-12-17. Agent G3. Issues: keel-opencloud#12. Pull requests:
keel#462 (keel 0.23.178), confconsole#54 (2.2.3+keel34),
keel-opencloud#13 (`refuses: [anubis, coraza]`).

## The question

An appliance manifest can now refuse an overlay of its base chain
(`refuses:`). A node can run that overlay when its appliance gains the
key, by a new layer or a new package of the appliance. What does keel do
on that node? The node must not break without a message, and a later
apply must not be refused with no way out.

## The decision

Keel does not rewrite a line that a person wrote. The least power that
keeps the node safe is a refusal that names the line to change.

1. The spec declares the refused overlay `enabled`. `keel spec validate`,
   `keel spec apply` and `keel diff` exit 3 and change nothing. The
   services keep their state. The message names the line to change:
   `overlays.anubis: enabled, but opencloud refuses anubis (its manifest,
   refuses:): write disabled: change overlays.anubis to disabled in this
   file, then run keel spec apply --system`.
2. The spec does not declare the overlay. It takes `disabled`, the state
   of the manifest. Each command that reads the spec gives a warning that
   names the refusal, and the next `apply --system` stops the overlay.
3. `keel spec complete` writes a refused overlay that the spec does not
   declare as `disabled`, also when its units run. It does not change a
   line that the spec has.
4. A preseed that declares a refused overlay `enabled` keeps that line.
   confconsole keel34 does not change it, and keel refuses the spec at
   the first boot with the alert of a refused first boot.

keel docs/spec.md, section "An overlay the appliance refuses", has the
rules. While a spec is refused, `keel-certificate.service` requests no
certificate and `keel mesh sync` adds no member. The firewall does not
change.

How a running node gets the new manifest: the manifest of OpenCloud is a
file of the image layer (`overlay/usr/share/keel/appliances/opencloud.yaml`
in keel-opencloud), not of a package. An apt upgrade does not change it.
A node gets `refuses:` only from a new image, or later from a package of
the appliance (handbook note 0109). The test below puts the file in place
by hand, the same file that keel-opencloud#13 puts in the image.

## Reviews

Two independent reviews (security and code) read the raw diffs of
keel#462 and confconsole#54. Result: 0 CRITICAL, 0 HIGH. The MEDIUM
findings were the upgrade case (this file), `keel spec complete` that
wrote `enabled` for a running refused overlay (fixed: item 3), and the
`Breaks` relation (keel 0.23.178 and confconsole keel34 go into a suite
in one apt pull request). LOW findings fixed: the warning text said that
the chain "gained" the overlay, wording in docs/manifest.md, two test
changes with no effect in confconsole.

## The real test

Site BR2 (keel-pve-br2), two containers from the published OpenCloud
19.0-7 template (testing release 2026-12-11).

```
0f11518cdd97db7e9a920508615615a47e11641908a49083d16793f2939ed11f  debian-13-keel-opencloud_19.0-7_amd64.tar.zst
7df317cb773215beb8a776d401a3cd440bac606edca96ad05d730773a47be521  keel_0.23.178_all.deb   (keel#462 head 397ee1e, local build)
3070ba664b6a1e685e7359eee860f924e6c7b0ae425f1301b4e8f6bc5614f998  confconsole_2.2.3+keel34_all.deb   (confconsole#54 head fc1154c, local build)
4819798a07ef9b0ae370c70a96c6bb7d1d836541786557f15d6b84cf03d3cb4a  /usr/share/keel/appliances/opencloud.yaml   (keel-opencloud#13)
```

- CT 9575 (U1): the preseed declares `anubis: enabled` and `coraza:
  enabled`. This is the state of a node that the headless installer of
  decision 0106 made before keel34.
- CT 9576 (U2): the preseed does not declare `anubis` and `coraza`.

Steps on each node: first boot; `apt-get upgrade` from `trixie` (keel
0.23.177, confconsole keel33, inithooks keel44, anubis 1.29.0-0+keel1);
the two candidate packages; the new manifest; the checks.

### Stage B, after the upgrade from trixie

```
U1: spec: crowdsec:enabled coraza:enabled anubis:enabled
    anubis@keel: active  sites-enabled: default-anubis
    status.php followed: 301 redirects=5       (keel-opencloud#12, known)
U2: spec: crowdsec:enabled
    anubis@keel: inactive  sites-enabled: keel-default
    status.php followed: 200 redirects=0
both: failed units 0, system running
```

### Stage C, the candidate packages (manifest not changed yet)

```
dpkg -i keel_0.23.178_all.deb (alone): 1      (Breaks: confconsole (<< 2.2.3+keel34~))
apt-get install ./keel_0.23.178_all.deb ./confconsole_2.2.3+keel34_all.deb: 0
keel spec validate: ok; apply --system: 1 change(s), 0 failed
```

No change of state on either node.

### Stage D, the manifest with `refuses: [anubis, coraza]`

U1:

```
$ keel spec validate
Error: /etc/keel/instance.yaml: overlays.coraza: enabled, but opencloud refuses coraza (its manifest, refuses:): write disabled: change overlays.coraza to disabled in this file, then run keel spec apply --system
Error: /etc/keel/instance.yaml: overlays.anubis: enabled, but opencloud refuses anubis (its manifest, refuses:): write disabled: change overlays.anubis to disabled in this file, then run keel spec apply --system
validate=3
apply=3   (same two lines)
diff=3    (same two lines)
anubis@keel: active  sites-enabled: default-anubis  WAF probe 403
failed units: 0  system: running
```

After a reboot: the same state, 0 failed units, system running.
`keel spec complete --dry-run`: "nothing to complete" (both lines are
declared, so complete does not change them).

U2:

```
$ keel spec validate
/etc/keel/instance.yaml: ok (secret files checked)
Warning: /etc/keel/instance.yaml: overlays.coraza: not declared: opencloud refuses coraza (its manifest, refuses:), so apply turns it off; write coraza: disabled under overlays
Warning: /etc/keel/instance.yaml: overlays.anubis: not declared: opencloud refuses anubis (its manifest, refuses:), so apply turns it off; write anubis: disabled under overlays
apply --system: 0 change(s), 0 failed
$ keel spec complete --dry-run
/etc/keel/instance.yaml: overlays.coraza: disabled (opencloud refuses coraza, its manifest, refuses:; apply turns it off)
/etc/keel/instance.yaml: overlays.anubis: disabled (opencloud refuses anubis, its manifest, refuses:; apply turns it off)
dry run: nothing written
```

On OpenCloud 19.0-7 the default of Anubis in the simple mode was already
`disabled`, so U2 ran no refused overlay before the change. The case of
a running overlay that the spec does not declare cannot occur on
OpenCloud. The unit tests of keel#462 cover it
(`tests/test_manifest_refuses.py`).

### Stage E, the line changed on U1

```
$ diff instance.yaml.before-fix /etc/keel/instance.yaml
<   coraza: enabled
<   anubis: enabled
>   coraza: disabled
>   anubis: disabled
validate=0
overlays.anubis: stop anubis@keel.service: done
overlays.anubis: disable anubis@keel.service: done
overlays.coraza: run /usr/lib/keel/overlays/coraza/state: the overlay is disabled: done
apply --system: 7 change(s), 0 failed
anubis@keel: inactive  sites-enabled: keel-default
status.php followed: 200 redirects=0
WAF probe: 200 (Coraza off)
upgrade checks: login, app-token, write 201, read same, no-credential 401, delete 204: pass
WebDAV: MKCOL 201, PUT 50 MiB 201, GET 50 MiB same, MOVE 201, COPY 201, PROPFIND 207, DELETE 204, TUS OPTIONS 204
failed units: 0  system: running
```

`keel diff` exits 14 on both nodes. The only drift is
`network.interfaces.eth0.ipv6.method: drift (declared dhcp, observed
auto)`: the preseed says `dhcp` and the BR2 network gives SLAAC. This is
an artefact of the test preseed, not of the change.

## Result

PASS. A node with a refused overlay on does not change and does not
break. Each command names the line to change. After the change, one
apply turns the overlay off and the application works. The logs are in
the workspace of agent G3 (`repos/agentG3/upg/logs`). CTs 9575 and 9576
are destroyed after the test.
