# Evidence: the mail relay of a node, the sender and the TLS (decision 0092, amendment 2026-12-16)

Date: 2026-12-16, 15:20 to 15:50. Site: the BR1 test VM, nested Proxmox
VE. The time zone is UTC.

No secret is in this file. The passwords of the test relay are not
shown. The addresses of the test VM and of the test containers are not
shown.

## Verdict

**PASS** for keel 0.23.176 and confconsole 2.2.3+keel31, the packages
built from keel pull request 454 and confconsole pull request 51.

| Part | Result |
| --- | --- |
| The defects of the real node, shown again with the old screen | Shown: port 465 deferred each message; port 587 refused the sender of the application |
| The mechanism (envelope rewrite, From rewrite, recipients kept) | **PASS**, 6 cases; `smtp_generic_maps` refused: it also changes the recipients |
| Upgrade of a node that the old screen set to port 465 | **PASS**: keel adopts the relay at upgrade, the password is kept, the waiting message goes out |
| The new screen, a login that can send only as itself, port 587 | **PASS**: send_as set; WordPress password reset delivered |
| The new screen, a login that can send as the domain of the application, port 465 | **PASS**: no rewrite; WordPress password reset delivered with its own sender |
| A relay with no STARTTLS | **PASS**: the screen saves nothing and sends no password; keel holds the message and sends no AUTH |
| `keel mail test`, `keel mail check`, `keel mail flush` | **PASS** |
| `keel diff` | **PASS**: no drift after a save; a change by hand is drift, and apply corrects it |
| The recipient on the wire | **PASS**: unchanged with the sender rewrite; the `smtp_generic_maps` quick fix of the field changed it, and keel removes that map |

## The test setup

- CT 9710 and CT 9712: the image `keel-wordpress` 19.0-26 of stable
  2026-12-08 (keel 0.23.165, confconsole 2.2.3+keel29). The domain of
  the application is `m-wp-a.example.org` and `m-wp-b.example.org`.
- CT 9711: the test relay, on the core image 19.0-18. Postfix 3.10 with
  Dovecot 2.4 SASL and a self-signed certificate.
  `smtpd_sender_login_maps` with `reject_sender_login_mismatch` copies
  the rule of the real relay ("You are not allowed to send from this
  address"). Ports: 587 with STARTTLS that is necessary, 465 with TLS
  from the start, and 2587 with AUTH and no TLS (only for the test of a
  relay with no TLS).
- Two logins on the relay: `sender@relay.test` can send only as itself.
  `domainuser@relay.test` can also send as the domains of the two
  WordPress nodes.
- No real authenticated relay on 465 and 587 was available to the test.
  The test relay copies the three rules of the real relay that failed:
  TLS from the start on 465, AUTH only after TLS, and the sender bound
  to the login.

## 1. The defects, shown with the old screen (CT 9710 and CT 9712)

The shipped `mail_relay.sh` of confconsole keel29 set the relay.

- Port 465: `smtp_tls_security_level = may` and no
  `smtp_tls_wrappermode`. Postfix logged `SMTPS wrappermode (TCP port
  465) requires setting "smtp_tls_wrappermode = yes", and
  "smtp_tls_security_level = encrypt" (or stronger)`. The message waited
  5 minutes for the greeting, then `status=deferred (conversation ...
  timed out while receiving the initial server greeting)`.
- Port 587: the relay answered `553 5.7.1
  <wordpress@m-wp-a.example.org>: Sender address rejected: not owned by
  user sender@relay.test`. The message bounced.
- `myhostname` was the short host name (`m-wp-b`). Mail of root left as
  `root@m-wp-b`, with no domain.

## 2. The mechanism, set by hand (CT 9710)

Relay on 587, `encrypt`, `sender_canonical_maps` (regexp) with
`sender_canonical_classes = envelope_sender`, `smtp_header_checks` with
`REPLACE` on From:, `myhostname = m-wp-a.example.org`.

- P1: `"Word Press" <wordpress@...>`, a Reply-To and a Cc. Result:
  `From: "Word Press (wordpress@m-wp-a.example.org)"
  <sender@relay.test>`. Reply-To, To and Cc not changed. Return-Path
  `sender@relay.test`.
- P2: `WordPress <wordpress@...>`. Result: `"WordPress (wordpress@...)"
  <sender@relay.test>`. Two recipients, each delivered as addressed.
- P3: an address alone. Result: `"wordpress@..." <sender@relay.test>`.
- P4: a name in RFC 2047 encoding. Result: the encoded name, then
  `"(wordpress@...)" <sender@relay.test>`.
- P5: no From:. Result: `From: www-data <sender@relay.test>`.
- P6: `sendmail root`. root is local, the alias sends it to the admin
  address, and that message goes to the relay: `status=sent`.
- G1: `smtp_generic_maps` with `/^.+$/` changed the To: header to
  `sender@relay.test`. Thus generic maps cannot do the rewrite.

## 3. Upgrade of a node that the old screen set (CT 9712)

Before: the old screen set port 465 (section 1). One message of
WordPress waited.

`dpkg -i keel_0.23.176_all.deb`. The postinst ran `keel mail adopt`:

```
mail adopt: tls encrypt, which does not check the certificate of the relay; save the Mail Relay screen to choose verify
mail.relay: write /etc/postfix/keel_relay_passwd with the login of the relay (mode 0600): done
mail.relay: postmap /etc/postfix/keel_relay_passwd ...: done
mail.relay: write /etc/postfix/keel_sender_canonical: senders become sender@relay.test (mode 0644): done
mail.relay: write /etc/postfix/keel_from_header: senders become sender@relay.test (mode 0644): done
mail.relay: write /etc/postfix/main.cf: myhostname, notify_classes, sender_canonical_classes, sender_canonical_maps, smtp_header_checks, smtp_sasl_password_maps, smtp_sasl_tls_security_options, smtp_tls_security_level, smtp_tls_wrappermode (mode 0644): done
mail.relay: reload postfix ...: done
mail.relay: remove /etc/postfix/sasl_passwd: done
mail.relay: remove /etc/postfix/sasl_passwd.db: done
```

After: `smtp_tls_wrappermode = yes`, `smtp_tls_security_level =
encrypt`, `myhostname = m-wp-b.example.org`. The password table and its
`.db` have mode 0600. The relay accepted the login with the old
password: the password was kept.

`keel mail test` went out on 465: `status=sent`. The relay logged
`sasl_username=sender@relay.test`.

The test found one defect, fixed in the same pull request: the message
that waited before the upgrade kept its old envelope sender, and
`postqueue -f` alone does not run the rewrite again. Now `keel mail
flush` runs `postsuper -r ALL` first, and `keel mail adopt` runs the
flush after it converges. With the fix, the waiting message went out:
`From: "WordPress (wordpress@m-wp-b.example.org)" <sender@relay.test>`,
`status=sent`. It arrived one time in the relay inbox.

The test found a second defect, also fixed: the message held by the old
465 setting stayed in the `active` and `incoming` queues, which `keel
mail check` did not count. Now each queue counts.

## 4. The new screen (CT 9712, keel 0.23.176, confconsole keel31)

The screen ran on the node with its real code: the real login to the
relay, the real keel commands and the real files. A short script gave
the answers of the dialogs.

### B1: port 587, the login `sender@relay.test`

```
The relay refuses wordpress@m-wp-b.example.org. Each message leaves as sender@relay.test; the old address stays in the name of the sender, and Reply-To stays.
The relay took the test message.
... relay=...:587, ... status=sent (250 2.0.0 Ok: queued as ...)
```

The spec after the save (the password is a file reference; the file has
mode 0600):

```yaml
mail:
  relay:
    host: (the test relay)
    port: 587
    user: sender@relay.test
    password:
      file: /etc/keel/secrets/mail_relay_password
    tls: encrypt
    send_as: sender@relay.test
```

A WordPress password reset (`wp-login.php?action=lostpassword`, HTTP
302 to `checkemail=confirm`) arrived in the relay inbox:

```
From: "WordPress (wordpress@m-wp-b.example.org)" <sender@relay.test>
Subject: [WordPress] Password Reset
```

### B2: port 465, the login `domainuser@relay.test`

```
The relay accepts wordpress@m-wp-b.example.org, so each application sends with its own address.
The relay took the test message.
... relay=...:465, ... status=sent
```

The spec has no `send_as`. Apply removed the two rewrite tables. A
WordPress password reset arrived with its own sender:

```
From: WordPress <wordpress@m-wp-b.example.org>
Subject: [WordPress] Password Reset
```

### B3: a relay with no STARTTLS (port 2587)

```
Nothing was saved.

SMTPNotSupportedError: the relay offers no STARTTLS, so the password would go in clear text; nothing was sent
```

The spec did not change.

## 5. A relay that drops STARTTLS, after the save (CT 9712)

The spec was changed to port 2587 (AUTH with no TLS) and applied, to
copy a relay or a network that removes STARTTLS.

```
... relay=...:2587, ... dsn=4.7.4, status=deferred (TLS is required, but was not offered by host ...)
rc=1
Error: mail queue: 1 message(s) waiting for 0 minutes or more; the oldest for 0 minutes: TLS is required, but was not offered by host ...
rc=1
```

The relay logged only `ehlo=1 quit=1`: no AUTH, so no password went
out. After the port was set back and `keel mail flush` ran, the queue
was empty.

## 6. keel diff

After a save, each `mail.relay` field is `same`, and the password file
is `not compared`. After `postconf -e smtp_tls_security_level=may` by
hand:

```
mail.relay.tls drift encrypt may
```

`keel spec apply --system-only` wrote `smtp_tls_security_level` back to
`encrypt`.

## 7. The recipient on the wire (CT 9712)

The test relay writes the `RCPT TO` that it received into
`X-Original-To`. That header shows the recipient on the wire, which the
log of the node does not show.

With `send_as` (sender rewrite on), a message to `person@example.org`
with a Cc to `other@relay.test`:

```
X-Original-To: other@relay.test
X-Original-To: person@example.org
From: "WordPress (wordpress@m-wp-b.example.org)" <sender@relay.test>
```

The quick fix of the field, `smtp_generic_maps = regexp:` with `/.*/
sender@relay.test`, set by hand. The log of the node showed
`to=<person@example.org> ... status=sent`, but the relay got:

```
X-Original-To: sender@relay.test
To: sender@relay.test
```

After the install of keel 0.23.176 and an apply:

```
mail.relay: write /etc/postfix/main.cf: smtp_generic_maps (mode 0644): done
X-Original-To: person@example.org
To: person@example.org
```

## 8. Upgrade test (decision 0090) on the 12 images of stable 2026-12-08

Date: 2026-12-16, 16:48 to 18:16. The harness of the 0090 test of keel
0.23.173 (G2), on CTs 9713 to 9718 of the BR1 test VM, 3 nodes at a time.

The candidate set: keel 0.23.176 built from keel pull request 454 at
`3bfeddd` (SHA-256 `5dfcac51...1bf8`) and confconsole 2.2.3+keel31 built
from confconsole pull request 51 at `e22d29f` (SHA-256 `21aab439...a5a1a`).
Stages: A as made, B `apt-get upgrade` from trixie (keel 0.23.173), C the
candidate set only, E an attended `keel spec apply --system`, F after a
reboot.

| Image | Contract checks at A, B, C, E, F | Upgrade checks | Failed units |
| --- | --- | --- | --- |
| core 19.0-17 | 11 pass | pass | 0 |
| web 19.0-17 | 15 pass | pass | 0 |
| lnmp 19.0-10 | 21 pass | pass | 0 |
| lnpp 19.0-13 | 16 pass | pass | 0 |
| laravel 19.0-11 | 24 pass | pass | 0 |
| ntfy 19.0-10 | 28 pass | pass | 0 |
| mariadb 19.0-15 | 14 pass | pass | 0 |
| postgresql 19.0-13 | 11 pass | pass | 0 |
| redis 19.0-16 | 18 pass | pass | 0 |
| wordpress 19.0-26 | 15 pass, 1 fail | pass | 0 |
| odoo 19.0-22 | 20 pass | pass | 0 |
| nodebb 19.0-12 | 21 pass | pass | 0 |

The WordPress fail is `proof2.db.mysql` at each stage, A included. It
is the same in the 0090 test of keel 0.23.173: the check logs in as
`admin` with the secret of the database user. It is not a result of
this change.

On the WordPress node, the old screen set port 465 before stage C, and
one message waited (`smtp_tls_security_level = may`, no wrappermode,
`myhostname = ut-wp`). After stage C (the install of the candidate set,
no apply):

```
smtp_tls_security_level = encrypt
smtp_tls_wrappermode = yes
smtp_sasl_password_maps = hash:/etc/postfix/keel_relay_passwd
sender_canonical_maps = regexp:/etc/postfix/keel_sender_canonical
myhostname = ut-wp.example.org
-rw------- keel_relay_passwd, keel_relay_passwd.db; sasl_passwd removed
Mail queue is empty
9B82840141: to=<test@relay.test>, relay=...:465, delay=97, ... status=sent
mail test exit=0
mail check exit=0
```

The message that waited went out after the upgrade, with the password
that the old screen wrote.

This test is not the integrated gate of keel. keel goes to an APT suite
only after that gate (rule of 2026-12-09).

## Not tested here

- A real authenticated relay on the internet: none was available.
- The alert by ntfy of a message that waits: `keel mail check` is the
  Monit program check and `keel notify` sends its line (unit tests);
  the push to a phone was not done in this test.
- `tls: verify` with a certificate of a public authority: the test
  relay has a self-signed certificate, so the test used `encrypt`.

## Remarks

- The first save on the WordPress 19.0-26 node also converged
  `database.server` and restarted MariaDB. This is the first full apply
  on that image, not a part of the mail change.
