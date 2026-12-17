# Evidence: keel#463, the mail relay with send_as loops on a refused recipient

Date: 2026-12-17. Agent G3. Fix: keel PR 464 (keel 0.23.178, stacked on
keel PR 462).

## The defect

keel 0.23.176 and 0.23.177 write, for a relay with `send_as`:

- `sender_canonical_maps = regexp:/etc/postfix/keel_sender_canonical`
  with one line, `/^.+$/ SEND_AS`, for `sender_canonical_classes =
  envelope_sender`;
- `notify_classes = bounce, resource, software`.

When the relay refuses a recipient, Postfix makes a bounce. The bounce
leaves with the sender `SEND_AS`, not with the null sender. When the
relay also refuses `SEND_AS` as a recipient, each failed bounce makes a
new bounce. The postmaster copy of each bounce goes to root and on to
`security.alerts` through the same relay, and adds more messages.

## Root cause, found on the real node

The first fix kept `double-bounce` and `MAILER-DAEMON` (identity
captures) and removed `bounce` from `notify_classes` with a relay. The
real test showed that the loop stayed: each sender non-delivery notice
still had `from=<sender@relay.test>`. `cleanup -v` showed why:

```
dict_regexp_lookup: /etc/postfix/keel_sender_canonical: ""
maps_find: sender_canonical_maps: regexp:/etc/postfix/keel_sender_canonical(0,lock|fold_fix|utf8_request): "" = sender@relay.test
mail_addr_map: "" -> 0: sender@relay.test
```

Postfix looks up the null sender of a bounce in its quoted form `""`,
and `/^.+$/` matches it. The fix maps `""` to itself.

## The fix

```
# keel: written by keel spec apply from the mail section (0092)
/^("")$/ ${1}
/^(double-bounce(@.*)?)$/ ${1}
/^(mailer-daemon(@.*)?)$/ ${1}
/^.+$/ SEND_AS
```

A canonical table has no `DUNNO` (an access table result): each line
maps the address to itself with a capture. The `From:` header table gets
`/^From:(.*[^-a-z0-9._])?(double-bounce|mailer-daemon)@/ DUNNO` first
(`DUNNO` is valid in a header table). With a relay, `notify_classes =
resource, software`. With `relay: skip`, `bounce, resource, software`
stays. Unit tests in tests/test_mail.py were written first and failed
before the change.

## The real test

BR2 test VM (keel-pve-br2). Load of the VM 9 to 13 from the gate lab of
agent G3; BR1 was not used.

```
714e65c8be6a13cc63719ea8759b8244a9d99bf3eaf14b2786d3f4f88960b0db  debian-13-keel-web_19.0-17_amd64.tar.zst
1a5e43d088b430a1fca0531a2283ae2949ff0b40d383d0836d4a309e192b3244  debian-13-standard_13.6-1_amd64.tar.zst
a5fb6eab6cf53886402468a811f46f30690bcdba4a6afd4c5fb94fa1e8c16252  keel_0.23.178_all.deb   (keel PR 464 head ddfa429, local build)
3070ba664b6a1e685e7359eee860f924e6c7b0ae425f1301b4e8f6bc5614f998  confconsole_2.2.3+keel34_all.deb   (confconsole PR 54 head fc1154c)
```

- CT 9577, the relay: Debian 13 with Postfix. It relays for its LAN and
  accepts only recipients of `journey.test` (`check_recipient_access`
  with `/@journey\.test$/ OK`, then `reject`, which answers `554 5.7.1
  ... Recipient address rejected: Access denied`).
- CT 9578, the node: keel-web 19.0-17, simple mode, `security.alerts:
  admin@example.org`, upgraded from `trixie` (keel 0.23.177, confconsole
  keel33). Mail section: `relay: {host: 10.218.88.134, port: 25, tls:
  may, send_as: sender@relay.test}`.

The probe (`loop.sh`): delete the queue, send one message to `root`
(alias to `admin@example.org`, which the relay refuses), count the queue
each 5 s for 150 s, and stop Postfix when the queue passes 200.

### Before: keel 0.23.177

```
notify_classes: bounce, resource, software
sender table: /^.+$/ sender@relay.test
postmap -q double-bounce@g3-mail-node.example.org: sender@relay.test
postmap -q MAILER-DAEMON@g3-mail-node.example.org: sender@relay.test
STOPPED: queue 297 at +41 s
queue max 297; smtp lines: 293; bounce lines: 547
```

The loop is reproduced: 297 messages in 41 seconds from one notice.

### After: keel 0.23.178 (PR 464)

```
apt-get install ./keel_0.23.178_all.deb ./confconsole_2.2.3+keel34_all.deb: 0
keel spec apply --system: mail.relay: write /etc/postfix/keel_sender_canonical: done
                          mail.relay: write /etc/postfix/main.cf: notify_classes: done
notify_classes: resource, software
postmap -q '""': ""
postmap -q double-bounce@g3-mail-node.example.org: double-bounce@g3-mail-node.example.org
postmap -q MAILER-DAEMON@g3-mail-node.example.org: MAILER-DAEMON@g3-mail-node.example.org
postmap -q root@g3-mail-node.example.org: sender@relay.test
queue max 0, now 0; smtp lines: 2; bounce lines: 1

637294001C: to=<admin@example.org>, orig_to=<root> ... status=bounced (554 5.7.1 <admin@example.org>: Recipient address rejected: Access denied)
637294001C: sender non-delivery notification: 205A14070E
205A14070E: from=<>, size=2792, nrcpt=1 (queue active)
205A14070E: to=<sender@relay.test> ... status=bounced (554 5.7.1 <sender@relay.test>: Recipient address rejected: Access denied)
```

One message, one bounce with the null sender, and Postfix discards the
failed bounce. The queue is empty. A message of an application still
leaves with the `send_as` sender:

```
D1B254024E: uid=0 from=<wordpress@g3-mail-node.example.org>
D1B254024E: from=<sender@relay.test> ...
D1B254024E: to=<admin@journey.test>, relay=10.218.88.134[10.218.88.134]:25 ... status=sent (250 2.0.0 Ok)
queue: 0; failed units: 0; keel diff: 0
```

### A node of 0.23.176 or 0.23.177

The tables of the old version change only at the next `keel spec apply
--system`. With the old table and `notify_classes` back in place, apply
wrote both again (3 changes, 0 failed) and `keel diff` was 0 after.
`keel diff` did not show the old table or the old `notify_classes` as
drift before the apply (it compares the mail section fields, not the
table text). So a running node with a relay and `send_as` keeps the loop
risk until a person runs apply.

## Result

PASS: no loop, one bounce, queue empty, no failed unit. Open: running
nodes get the fix only at their next apply, and `keel diff` does not see
the old tables. Logs: workspace of agent G3 (`repos/agentG3/mail463/logs`).
CTs 9577 and 9578 are destroyed.

## Addendum: the upgrade puts the fix in place (keel PR 464 head bc65ed8)

The review of PR 464 found that a running node keeps the old tables until
a person runs apply, and that `keel diff` does not see them. PR 464 now
adds `keel mail refresh` (the mail section alone, converged again) and
the postinst runs it on a node that has `/etc/postfix/keel_sender_canonical`.
The `From:` lines for the notices of Postfix now match the address only,
not a display name or a tag.

Real test, BR2, new CTs 9577 (relay, `10.218.88.137`) and 9578 (keel-web
19.0-17, upgraded from `trixie` to keel 0.23.177, then the mail section
with `send_as` and an apply):

```
4e303d4a5e4c225319d0a469f2596622ce64118112e0a0a9c4e4d4e1bb57c832  keel_0.23.178_all.deb   (head bc65ed8, local build)
-- 0.23.177 state
bounce, resource, software
/^.+$/ sender@relay.test
$ apt-get install ./keel_0.23.178_all.deb ./confconsole_2.2.3+keel34_all.deb
Setting up keel (0.23.178) ...
mail.relay: write /etc/postfix/keel_sender_canonical: senders become sender@relay.test (mode 0644): done
mail.relay: write /etc/postfix/keel_from_header: senders become sender@relay.test (mode 0644): done
mail.relay: write /etc/postfix/main.cf: notify_classes (mode 0644): done
mail.relay: reload postfix (systemctl try-reload-or-restart postfix.service): done
mail refresh: 4 change(s), 0 failed
-- after the upgrade only (no apply)
resource, software
/^("")$/ ${1}
/^(double-bounce(@.*)?)$/ ${1}
/^(mailer-daemon(@.*)?)$/ ${1}
/^.+$/ sender@relay.test
-- probe (one notice to root, refused by the relay)
queue max 0, now 0; smtp lines: 2; bounce lines: 1; bounce from=<>
failed: 0 diff: 0
```

PASS. The upgrade alone stops the loop. CTs 9577 and 9578 are destroyed.

Trade-off, written in keel docs/spec.md: the senders of Postfix itself
(`double-bounce`, `MAILER-DAEMON`) are not rewritten, so a relay that
accepts only the `send_as` sender refuses a notice of Postfix itself (a
full queue, a software error), and Postfix discards it. That is the
cost of the guard against a loop.
