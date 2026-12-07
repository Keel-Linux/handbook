# 0102: All base applications go to the stable channel

Date: 2026-12-07
Status: **accepted, 2026-12-07 (mandate from the maintainer).** The
maintainer gave the mandate in chat on 2026-12-07. He delegated each
technical decision of the program to the project. This note records the
mandate, the fixed list of applications, the earlier answers that the
mandate replaces, and the rules that do not change.

## What was asked

The maintainer gave this mandate on 2026-12-07:

- Each base application has an LXC image and an ISO.
- Each base application is tested in its production form.
- Each base application is published in the stable channel.
- The project decides the technical points itself and does not stop to
  ask him.

The text above is a summary of the chat, not a quotation.

## What is true today

Read on 2026-12-07 in the channel pointers, the Proxmox index, the
repositories and the decision notes:

- The stable channel (`layers/stable`, release 2026-12-03 rev 1) has 11
  images: Core, Web, LNMP, LNPP, MariaDB, PostgreSQL, Redis, Laravel,
  WordPress, Odoo, ntfy. The Proxmox index has the same 11 images.
- The testing channel (`layers/testing`, release 2026-12-04 rev 1) has
  the 11 images and Nextcloud and NodeBB.
- 11 applications of the list below have no image.
- No application meets the product level of 0095 today. The update
  pipeline of 0096 is not built. No layer has its file of upgrade checks
  (0090). The upgrade test runs by hand.
- No document had the term "base applications" with a list. The sources
  did not agree (brief section 8, tracker#20, tracker#46, the site). This
  note fixes the list.

## Why (brief section 10)

1. **Why a rule is necessary.** Earlier answers keep some applications in
   the testing channel or in a proposed note. The mandate needs one
   recorded list and one recorded set of gates. Without them, each agent
   and each session uses a different list.
2. **Whether it can be made to work.** It can. 11 applications are in
   stable already. The gates (0075, 0090, 0095, 0101) exist as rules. The
   missing parts are code and tests, and the project can do them. Only a
   few acts stay with the maintainer: money, keys, statements to people
   outside, production changes and deletions that cannot be undone.
3. **Why this is better.** The real customers of the data centre get
   each application with the same promise. The gates stay the same, thus
   the stable channel keeps its quality while it grows.

## Decision

### 1. The list of base applications

The list has 24 entries. It does not change in this program. A new entry
needs a new note.

| # | Application | Repository | Decision note |
| --- | --- | --- | --- |
| 1 | Keel Core | `keel-core` | 0023 to 0029 |
| 2 | Keel Web | `keel-web` | 0030 |
| 3 | Keel LNMP | `keel-lnmp` | 0059 |
| 4 | Keel LNPP | `keel-lnpp` | 0059 |
| 5 | Keel MariaDB | `keel-mariadb` | 0013, 0031 |
| 6 | Keel PostgreSQL | `keel-postgresql` | 0054, 0101 |
| 7 | Keel Redis | `keel-redis` | 0033 |
| 8 | Keel Laravel | `keel-laravel` | none |
| 9 | Keel WordPress | `keel-wordpress` | 0034 |
| 10 | Keel Odoo | `keel-odoo` | 0093 |
| 11 | Keel ntfy | `keel-ntfy` | 0063 |
| 12 | Keel Nextcloud | `keel-nextcloud` | 0062, 0087 |
| 13 | Keel NodeBB | `keel-nodebb` | 0082, 0083 |
| 14 | Keel DNS (PowerDNS) | `pdns`, image repository to make | 0045 |
| 15 | Keel OJS | `ojs`, image repository to make | 0084 |
| 16 | Keel Loops | `keel-loops` | 0086 |
| 17 | Keel Pixelfed | `keel-pixelfed` | 0088 |
| 18 | Keel Ghost | `keel-ghost` | 0064 |
| 19 | Keel Mastodon | repository to make | 0035, 0065 |
| 20 | Keel ejabberd | `keel-ejabberd` | 0066 |
| 21 | Keel SimpleX | repository to make | 0067 |
| 22 | Keel Vaultwarden | `keel-vaultwarden` | 0074 |
| 23 | Keel LNMN (stack) | `keel-lnmn` | 0091 |
| 24 | Keel LNPN (stack) | `keel-lnpn` | 0091 |

Rows 1 to 11 are in stable today. Rows 12 and 13 are in testing. Rows 14
to 24 have no published image. The other entries of the site and of the
brief (Moodle, CoTURN, Tayga and others) are not in this program. They
stay at the laboratory level of 0095.

### 2. What "in stable" means for each application

An application of the list is done when all of these are true:

1. One build gives its LXC image and its ISO (0052).
2. Each installation mode that the image offers passed the commissioning
   of 0075 on BR1 and on BR2, for the exact files that go out.
3. The failure campaign of section 5 passed for each mode that has a
   pair.
4. It meets the product level of 0095: its third-party software is in
   the update pipeline of 0096, and its layer has its file of upgrade
   checks and is on the list of 0090 item 2.
5. The release that holds it is signed and published in the stable
   channel and in the Proxmox index.

An image offers only the modes that pass. A mode that is not built or
that does not pass is not offered and is not on the page of the
application. Redis and ntfy offer the simple mode only today. This rule
also applies to NodeBB.

### 3. The earlier answers that the mandate replaces

The mandate replaces these recorded answers. Each other part of the named
notes stays.

1. **Loops, 0086 (decided point 1 of 2026-11-12).** That point kept
   `keel-loops` in the testing channel until upstream has a stable
   release. Now Loops goes to stable when it passes the gates of this
   note. The project pins one upstream release tag, records the upstream
   state in the image page, and follows upstream with the daily watch of
   section 6.
2. **Keel DNS, 0045 section G.** Section G started Keel DNS at the
   laboratory level, testing channel first. Now Keel DNS goes to stable
   when items 1 to 4 of section G pass. Item 5, the migration of one real
   name server, belongs to the cutover of that name server (section 4).
   A cutover is an act of the maintainer.
3. **Pixelfed, 0088.** The work was parked on 2026-11-12, with 7
   questions for the maintainer. The project now answers questions 1 to
   5 and 7 itself and records each answer in 0088. Question 6 is about
   the contact with upstream. It stays with the maintainer, because it is
   a statement to people outside (section 7).
4. **Ghost 0064, Mastodon 0065, ejabberd 0066, SimpleX 0067.** These
   notes are proposed, with open points for the maintainer. The project
   now decides each open point itself. It records each decision and its
   reason in the note, under "Decided by the project" with the date. The
   note then goes to accepted.
5. **Vaultwarden, 0074.** The note is decided. The project decides its
   remaining points itself, as in item 4. One example is the Rust
   toolchain of the build against 0096 section 4.
6. **Nextcloud, the precondition of 2026-11-25.** The maintainer asked
   for the facts of the real source server before stable: the Nextcloud
   version, the apps, the size and the server-side encryption. These
   facts now belong to the cutover of that customer (section 4). The
   failure campaign of the same precondition stays (section 5).
7. **0095, open point 2.** That point said that the maintainer decides
   which notes become parked. For the notes of the list, the project now
   decides.
8. **0095 section 1, "the stable catalogue grows slowly".** For the 24
   entries of section 1, the mandate sets the catalogue. For each other
   application, 0095 section 1 stays.
9. **0091, question 6.** It waited on the first commissioning of LNMN.
   The project decides it, as in item 4.

Each decision that the project takes under this section follows the
conservative choice: the option with the least power, the fewest new
parts and the smallest security surface. Each decision goes into its
note before the build that depends on it.

### 4. The facts of a real source server belong to the cutover

The facts of the real source server of a customer belong to the cutover
of that customer. They do not belong to the image. Examples: the version
of the application on the old server, its plugins, its size, its
encryption, the old name server and its zones. An image goes to stable
on its own tests. The cutover of a customer then reads the facts of the
source server, tests the migration path with them, and records its own
evidence. A production cutover stays an act of the maintainer.

### 5. What does not change

The mandate changes the list and the promise. It does not change a gate:

1. **0075.** No image goes out before its commissioning passes on BR1 and
   BR2, for the exact files that go out. A testing pre-release is not an
   exception.
2. **0090.** No core package goes to `trixie` before the upgrade test
   passes on one node of each published application. Each new
   application joins the list of 0090 item 2 when it goes to stable.
3. **0095.** The product level stays as 0095 section 1 says. Section 6 of
   this note builds a first part of 0096. It does not replace the rest of
   the 0096 work list. An image goes to stable only when 0095 item 1 is
   true for the third-party software in it.
4. **The failure campaign on 3 zones (0101 section 7).** Each mode that
   has a pair passes a failure campaign on the simulated 3 zones: 2 zones
   on BR1, 1 zone on BR2, a netem class per destination with the
   profiles of 0101 section 7. The campaign stops each service of the
   pair, cuts the network, moves the pair, removes the power of a whole
   zone, fills the disk, and does an upgrade, a backup and a restore.
   Each run writes an evidence file (0053).
5. **Zero loss of acknowledged writes.** A write that the application
   acknowledged is never lost in a failure of the campaign. A loss is a
   failure of the gate, not a known limit.
6. **CI green.** No merge on a red check (0053). No retry hides a real
   failure.
7. **No release that does not fully work.** No release goes out, a
   testing pre-release included, unless each function that it ships
   works.

The security rules of 0073 and the closed node of 0097 also stay.

### 6. Wave 0: the checks that each application needs

These items come before the first new application goes to stable. Each
item is an issue, a pull request with its test first, and a merge on
green CI.

1. **The file of upgrade checks (0090).** One format, defined once,
   beside the commissioning contract of 0075. Each published application
   gets its file: the 11 stable images, Nextcloud and NodeBB. Each new
   application gets its file before it goes to stable.
2. **The daily upstream watch (first part of 0096).** A daily job looks,
   for each application, at the upstream software in the image and at
   the Debian security archive. If a newer version exists, the job opens
   one issue. It opens no second issue for the same version. A failed
   look fails the job. It never reads as "no new version". The job runs
   in `Keel-Linux/apt` on a CI runner, not on the build host. This is a
   change of place against 0096 layer 1 item 1, and it adds the upstream
   software of each application to the scope of 0096 section 1 for the
   watch only.
3. **The ISO install that can hang at the reboot** (tkl-installer#8,
   .github#71). Fix the cause, not only the time limit of the runner.
4. **The CI tests that fail under load** (keel#352). Fix the timing in
   the tests. A retry that hides a real failure is not a fix.

### 7. What stays with the maintainer

The project does not do these acts without the maintainer:

1. Money. Example: the tie-breaker outside BR1 and BR2 of 0101 point 3.
   The tests simulate it. Production needs it.
2. Signing keys and their custody.
3. Statements to people outside: upstream projects, Debian, forums.
4. A production cutover of a customer (section 4).
5. A deletion that cannot be undone.

The program does not report to the maintainer before it is done, except
for these acts.

### 8. Order of the work

The order is in waves. The ledger of the program holds the state of each
application.

1. Wave 0: the checks of section 6.
2. Wave 1: Nextcloud and NodeBB from testing to stable.
3. Wave 2: the prototypes that exist: LNMN, LNPN, OJS, Loops, Pixelfed.
4. Wave 3: Keel DNS, with the work list of 0101.
5. Wave 4: the new applications: Vaultwarden, SimpleX, ejabberd, Ghost,
   Mastodon.

The build host and the 2 test VMs limit the speed. One image round and
one commissioning queue run at a time.

## What this amends

- **0086**: decided point 1 (testing channel only) is replaced by
  section 3 item 1.
- **0045**: section G, the laboratory start and item 5, is replaced by
  section 3 item 2.
- **0088**: the parked state ends. The project answers questions 1 to 5
  and 7.
- **0064, 0065, 0066, 0067, 0074, 0091**: the project decides the open
  points (section 3).
- **0095**: open point 2 and the slow catalogue of section 1 do not
  apply to the 24 entries of section 1. The product level does not
  change.
- **0096**: section 6 item 2 adds a daily watch of the upstream software
  of each application, as a CI job in `Keel-Linux/apt`. The rest of 0096
  stays.

## Open points

1. The tie-breaker outside BR1 and BR2 (0101 point 3) needs money. It is
   a question for the maintainer, for production only.
2. The work list of 0096 for the packages that Keel builds (`anubis`,
   `libcoraza`, `libnginx-mod-http-coraza`, `coreruleset`, `syncthing`,
   `keel-nodejs`) is not built. Each image on Keel Web holds some of
   these packages. Thus 0095 item 1 needs this work before a new image
   goes to stable. It is part of this program.

## Related notes

It applies 0052, 0053, 0073, 0075, 0090, 0095, 0096, 0097 and 0101.
