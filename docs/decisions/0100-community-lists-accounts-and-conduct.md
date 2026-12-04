# 0100: The community talks on mailing lists, and git.pop.coop accounts are approved by hand

Date: 2026-12-04
Status: **proposed.** The maintainer gave the direction on 2026-12-04
(see "What was asked"). The details in "Decision" are recommendations
for his review. Nothing is built. The lists do not run yet (section 4).

Sources, read on 2026-12-04: decisions 0006, 0056 (with its amendment),
0083, 0092, 0094, 0096 and 0098; the sign-up page of git.pop.coop; the
Forgejo configuration cheat sheet (`[service]` section) at
<https://forgejo.org/docs/latest/admin/config-cheat-sheet/>; the Forgejo
feature request for confidential issues (codeberg.org forgejo/forgejo
issue 13716, closed as a duplicate of 142, 4944 and 12817); the Debian
13 packages `mailman3`, `mailman3-web`, `hyperkitty` and `postorius`;
the Debian Code of Conduct at <https://www.debian.org/code_of_conduct>.

## What was asked

The maintainer decided this on 2026-12-04:

1. The community talks in a forum that works by email, as Debian does:
   Mailman 3 lists, with HyperKitty as the web front end. A person
   reads and posts in HyperKitty or by email.
2. No proprietary platform: no GitHub Discussions, no Discord, no
   Slack. The GitHub copy of the organization stays a push mirror.
3. Anybody can contribute. To get an account on git.pop.coop, a person
   sends a request, and the project approves it by hand.
4. pop.coop is the sponsor of the project and hosts git.pop.coop.
5. Mailman 3 does not run yet. It depends on the Mailman 3 image and
   on inbound mail. The note must say this dependency and the order.

## What is true today

### 1. Accounts on git.pop.coop

- git.pop.coop runs Forgejo 14.0.2 (0056). The organization
  `Keel-Linux` on it is the source of truth.
- The sign-up page answers "Registration is disabled. Please contact
  your site administrator." Thus `[service] DISABLE_REGISTRATION` is
  `true` today. Only an administrator of the instance can make an
  account.
- The instance belongs to the sponsor. A setting in `[service]` applies
  to every organization and every user on the instance, not only to
  `Keel-Linux`.
- No public page says how to ask for an account.

### 2. The Forgejo settings that can do a hand approval

From the configuration cheat sheet, section `[service]`:

| Setting | Default | What it does |
| --- | --- | --- |
| `DISABLE_REGISTRATION` | `false` | Turns the sign-up form off. "Only admin can create accounts for users" |
| `REGISTER_MANUAL_CONFIRM` | `false` | A new account stays inactive until an administrator activates it. "Requires REGISTER_EMAIL_CONFIRM to be disabled" |
| `REGISTER_EMAIL_CONFIRM` | `false` | A new account must confirm its email address before it is active |
| `ENABLE_CAPTCHA` | `false` | A captcha on the sign-up form |
| `DEFAULT_ALLOW_CREATE_ORGANIZATION` | `true` | A new user can make organizations |

`REGISTER_MANUAL_CONFIRM` needs an open sign-up form
(`DISABLE_REGISTRATION = false`) and email confirmation off. Thus each
automated sign-up on the internet becomes an inactive account in the
list of the administrator, with an address that nobody checked.

### 3. Confidential issues

Forgejo has no confidential issue. The request for it (issue 13716)
was closed as a duplicate of three open requests. An issue in a public
repository on git.pop.coop is public. A private repository shows its
issues to each member who can read it, and the reporter must have an
account.

### 4. The lists

- Debian 13 ships Mailman 3 (`mailman3` 3.3.10), its web suite
  (`mailman3-web`), HyperKitty (`hyperkitty` 1.3.12) and Postorius
  (`postorius` 1.3.13). The package naming rule of the project says
  that upstream software keeps its name (section 7 of 0096 and the
  rule of 2026-11-16). Thus a Keel image uses these packages.
- The maintainer put Mailman 3 on the list of applications for a Keel
  image on 2026-11-18, as a comment on tracker#20. Nothing is built.
- Decision 0092 says that Postfix on a Keel node listens on the
  loopback only. A node cannot receive mail from the internet. A
  mailing list must receive mail.

### 5. Other channels today

- The amendment of 0056 turned issues and pull requests on again on
  GitHub, with a bridge (`keel-bridge`) that copies issues and pull
  requests to git.pop.coop.
- The site links a thread on the Proxmox forum.
- The project has no code of conduct and no security policy file.

## Why (brief section 10)

1. **Why a change is necessary.** A person who wants to help has no
   written path today: no channel to ask a question, no way to get an
   account, no private path for a security report and no rule of
   conduct. The site cannot invite testers without these paths.
2. **Whether it can be made to work.** Each part exists: Forgejo makes
   an account from the administration page or with `forgejo admin user
   create`, Debian 13 has the Mailman 3 suite, and the Debian Code of
   Conduct is a public text. The one part that needs work is inbound
   mail, and section 4 gives its order.
3. **Whether it is the least power option.** Registration stays
   disabled, as it is today. The project changes no setting of the
   instance of the sponsor. The lists use Debian packages. The project
   writes no code of conduct of its own.

## Decision

### 1. The channels

1. **Mailing lists are the forum.** Mailman 3 with HyperKitty as the
   web front end and Postorius for the settings of a subscriber. A
   person reads and posts on the web or by email. The archives are
   public.
2. Three lists are proposed:

   | List | For | Who posts |
   | --- | --- | --- |
   | `keel-announce` | Releases and security advisories | The maintainer only. Moderated |
   | `keel-users` | Questions, help, reports of tests | Each subscriber |
   | `keel-devel` | Development, design and the review of notes | Each subscriber |

3. **Issues on git.pop.coop** are for defects and work items, in the
   repository of the component.
4. **No proprietary platform.** No GitHub Discussions, no Discord, no
   Slack, no chat platform that the project does not host.
5. **GitHub stays a mirror.** This note adds no community function on
   GitHub. The site names git.pop.coop as the place for issues and
   pull requests. The issue and pull request bridge of the amendment of
   0056 is a separate question (question 5).

### 2. An account on git.pop.coop

1. **The setting.** `[service] DISABLE_REGISTRATION = true` stays, as
   it is today. Nothing in `app.ini` changes. An administrator of the
   instance makes each account by hand.
2. **Why not `REGISTER_MANUAL_CONFIRM`.** It opens the sign-up form of
   the whole instance of the sponsor. It needs email confirmation off,
   so an address is never checked. Each automated sign-up becomes an
   inactive account that an administrator must look at.
3. **The request.** A person sends an email to the request address
   (question 1) with:
   - the user name that the person wants;
   - the email address for the account;
   - one or two sentences about the work: a test, a defect, a package,
     a translation, a page.
4. **The approval.** The maintainer, or a person that he names, reads
   the request and makes the account, by the administration page or
   with `forgejo admin user create --username NAME --email ADDRESS
   --random-password --must-change-password`. The person sets a password
   with "Forgot password" on the sign-in page. This needs mail from
   git.pop.coop (question 2). A request with no reason, or from a bulk
   address, gets no account.
5. **What a new account can do.** Open issues, comment, fork and open
   pull requests in the public repositories of `Keel-Linux`. Write
   access to a repository of the organization stays a separate act of
   the maintainer.
6. **When the lists run**, the request can also come as a post to
   `keel-users`. The approval stays the same.

### 3. A security report

1. Forgejo has no confidential issue (section 3 of "What is true
   today"). Thus a security report goes to a private email address
   (question 1), not to an issue.
2. The report names the image or the package and its version, what a
   person can do, and the steps to do it again.
3. The maintainer answers the reporter (question 8 for the time). A
   fix follows the security path of 0073 and 0096: a fix goes first in
   the queue, and an advisory follows, as the advisory of 2026-11-23
   did.
4. The reporter can ask for the name of the reporter in the advisory,
   or for no name.
5. A `SECURITY.md` in the `.github` profile repository of the
   organization and a `security.txt` on keellinux.org give the same
   address, after the address exists.

### 4. The lists: what comes first

The lists depend on 4 steps, in this order:

1. **A decision note for inbound mail.** It amends 0092, which keeps
   Postfix on the loopback. It decides: TCP 25 open on the node of the
   lists, delivery from Postfix to Mailman by LMTP, SPF, DKIM and
   DMARC, a reverse DNS name, and a provider that does not block TCP 25.
2. **The Mailman 3 image** (tracker#20, the comment of 2026-11-18): a
   layer from the Debian 13 packages, with the first boot questions of
   0076.
3. **Commissioning** (0075) on two sites. With no pass, no image.
4. **The lists** on a Keel node of the project, with the three lists of
   section 1. Then the site removes "coming soon".

Until step 4, the channels are the issues on git.pop.coop and the
account request by email.

### 5. Code of conduct

1. The project uses the **Debian Code of Conduct** as it is, with a
   link, not a copy.
2. Why this text:
   - Keel is built on Debian, and the community works as Debian does,
     on mailing lists. The Debian text speaks of lists and of the
     archives of lists.
   - It is short: 6 rules that a person reads in 2 minutes.
   - The Debian project keeps it, so the project writes and keeps no
     text of its own.
   - It does not ask for a committee. A small project cannot staff one.
3. It applies on the lists, on git.pop.coop and on each other place
   where a person speaks for the project.
4. A report of conduct goes to the maintainer at the private address
   of section 3, or to a list moderator when the lists run.

### 6. Who decides

1. The maintainer decides the channels, the code of conduct and each
   change to this note.
2. The maintainer, or a person that he names, approves each account and
   gives each write access.
3. The maintainer reads each security report, or names a person who
   reads them.
4. The maintainer is a list owner. He names the list moderators.
5. pop.coop is the sponsor. It hosts git.pop.coop and the settings of
   the instance are its own. A change of a `[service]` setting is a
   decision of the sponsor, not of this note.

## Questions for the maintainer

1. **The addresses.** Which address takes account requests, and which
   takes security reports? Recommendation: `accounts@keellinux.org`
   and `security@keellinux.org`, two mailboxes that the maintainer
   reads. The site has placeholders until they exist. A check is
   necessary that mail to keellinux.org arrives.
2. **Mail from git.pop.coop.** Can git.pop.coop send mail, for "Forgot
   password"? If not, the administrator sends a first password by
   another channel. Recommendation: mail on, no password in an email.
3. **The list names.** `keel-announce`, `keel-users`, `keel-devel`?
   Recommendation: yes.
4. **The host name of the lists.** For example `lists.keellinux.org`.
   Recommendation: yes, decided in the inbound mail note.
5. **The GitHub bridge.** "The GitHub copy stays a push mirror only":
   does the issue and pull request bridge of the amendment of 0056
   stop? Recommendation: keep the bridge until the lists run, because
   it is the only path today for a person with no account. Then
   decide again.
6. **The OpenPGP key for security reports.** Does the address get a
   key? Recommendation: not now. A key is a question of key custody,
   which only the maintainer decides.
7. **The site text.** The site pull request in
   `keel-linux.github.io` names the sponsor and links the Debian Code
   of Conduct. Is the text right?
8. **The time to answer a security report.** Recommendation: a first
   answer within 7 days, written on the site.

## What this amends

- 0056: GitHub gets no community function. The bridge stays until
  question 5 is answered.
- 0092: not amended by this note. The inbound mail note of section 4
  amends it.

## Work list

1. The maintainer answers the questions.
2. The addresses exist and receive mail.
3. The site pull request merges with the answers.
4. `SECURITY.md` and `security.txt` (section 3).
5. The inbound mail note.
6. The Mailman 3 image, its commissioning, and the lists.

## Related notes

0006 (the organization), 0056 (git.pop.coop is the source), 0073 and
0096 (security updates), 0075 (commissioning), 0076 (first boot
screens), 0092 (mail), 0094 (Webmin retired), 0098 (administrator
access).
