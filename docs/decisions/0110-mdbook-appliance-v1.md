# 0110: Keel MdBook, a documentation site that builds from a git repository

Date: 2026-12-16
Status: **accepted, 2026-12-16, by delegated authority** (0102). The
maintainer asked for the appliance and gave its principle. The
coordinator of the program decided the design. The code is the
repository `Keel-Linux/keel-mdbook`, revision 19.0-1. Nothing in this
note is released.

## What was asked

The maintainer needs a documentation site now. On 2026-12-16 he asked
for an appliance that serves an mdBook. He gave this principle:

> The documentation lives on the git server. The appliance only builds
> and serves the site.

So nobody edits a page on the appliance. The book repository does not
exist yet. It will be on git.pop.coop (Forgejo). The installer asks for
it, as it asks for the domain name.

## What is true today

- Debian 13 has `mdbook` 0.4.48+ds-2. Its HTML output names `book.js`
  and `fonts/fonts.css`, but the binary does not write them. The Debian
  patch `remove-excluded.patch` removes `book.js` from the build and
  also the override of `theme/book.js`. Without `book.js`, the theme
  switch, the sidebar toggle and the copy button do not work, and each
  page has two requests that get 404. The real test is on CT 9750
  (BR1): with the file from the Debian source tarball, a browser finds
  0 console errors and 0 failed requests, and the search, the 5 themes
  and the highlight of code work.
- The Debian output fetches nothing from the internet. MathJax is off in
  the Debian build. The output has no font of its own, so the browser
  uses its own fonts.
- keel 0.23.173 renders `app.options` only for the first boot (the
  inithooks conf). After the first boot no step of keel reads them, and
  `keel diff` does not compare them.
- Keel Web replicates `/var/www/keel-default` in the cloud modes. A
  site of the appliance there would be replicated state.
- On Incus with kernel 6.1, `DynamicUser` fails and `PrivateNetwork`
  has no effect (agent U, 2026-12-16). So no Keel unit uses
  `DynamicUser`. `PrivateNetwork` also logs two AppArmor denials on the
  host at each start, so no unit of keel-mdbook uses it from 19.0-3:
  an IP deny list and `AF_UNIX` as the only address family keep the
  build and the webhook off the network on every host (evidence of
  2026-12-16, Test 7).

## Decision

1. **The appliance.** `keel-mdbook` is a layer on Keel Web. The site is
   static files that Nginx serves. It has no database. The modes are
   `[simple]` in v1. The cloud modes of keel form a database pair, and
   this appliance has no database. TLS, ACME, Coraza, Anubis and CrowdSec
   come from the chain, and the spec turns them on or off as on any
   appliance of Web (0106).
2. **The source.** The spec gives the repository:

   | Key | Default | What it is |
   | --- | --- | --- |
   | `app.options.book_repo` | empty | `https://...` or `git@host:owner/repo.git` or `ssh://...`. Empty: the appliance serves its sample book |
   | `app.options.book_branch` | `main` | the branch that the site follows |
   | `app.options.book_dir` | `.` | the directory of `book.toml` in the repository |
   | `app.options.book_interval` | `15min` | `manual`, `5min`, `15min`, `1h`, `6h` or `daily` |
   | `app.options.book_seed` | `false` | push the sample book to an empty repository, one time |

   The installer asks the URL (it can stay empty), the branch, the
   interval, and for an SSH URL whether to seed. A headless first boot
   reads the same keys.
3. **The deploy key.** The first boot makes an ed25519 key. For an SSH
   URL the installer shows the public key with the steps for Forgejo:
   Repository, Settings, Deploy keys, Add deploy key. Tick "Enable
   write access" only to seed. Then "Test access" tries the repository
   again, and "Continue" finishes the first boot. The confconsole screen
   "Book source" shows the key later. An HTTPS URL of a public
   repository needs no key.
4. **The repository is the only copy of the book.** The appliance keeps
   no work of a person. Each fetch takes the branch again and replaces
   the work tree. The appliance never commits. So a lost node loses
   nothing, and the node needs no backup of the content. The only
   write to the repository is the seed: one time, only when the
   operator asked for it, only when the repository has no ref at all,
   and never with force.
5. **Fetch and build are two units and two users.**
   - `keel-mdbook-fetch.service` runs as `_mdbookgit`. It reads the deploy
     key, and it has the network. git has no hooks, no submodules, and the
     protocols `https` and `ssh` only. A symbolic link of the repository
     becomes a plain file.
   - `keel-mdbook-build.service` runs as `_mdbook`. It cannot read the
     key or the webhook secret, and it has no network. A `book.toml`
     that names a preprocessor or a renderer with a command is refused,
     because that command would run on the node. Memory, time and size
     have limits.
   - Both are static system users. No unit uses `DynamicUser`.
6. **The publication.** The build writes a new release directory, and
   then a symbolic link `current` moves to it in one step. If a build
   fails, the last good site stays, and the failure goes to a status
   file, the journal and a Monit check, which alerts through the alert
   path of the node. The last 3 releases stay on the disk.
7. **When it builds.** A timer runs the fetch at the interval of the
   spec, with a random delay. The fetch asks `git ls-remote` first, and
   it builds only for a new commit or after a failed build. `manual`
   turns the timer off. Then only the webhook and "Build now" build.
8. **The webhook.** `POST /keel-mdbook/hook` takes a request of Forgejo,
   Gitea or GitHub with the HMAC SHA-256 signature of the body, made
   with the secret `webhook_secret` of the manifest. A request is only
   a trigger: the hook reads no value from it, and a query string is
   refused. Nginx limits the rate. The receiver is a socket unit of its
   own user, which can read the secret and nothing else. It writes a
   spool file, and a path unit starts the fetch, so many requests make
   one build. Anubis does not challenge this path.
9. **The sample book.** With no repository, the node builds and serves a
   short Keel book. Its first page says how to connect a repository and
   how a push updates the site. The usage screen says the same. No page
   of the site shows the webhook secret.
10. **The spec and the drift.** `keel-mdbook apply` reads `app.options`
    of `/etc/keel/instance.yaml` and writes the source file and the
    timer. The confconsole screen writes the spec and then runs the
    same command. `keel-mdbook diff` says what differs, and a Monit
    check of the manifest runs it and alerts. `keel diff` does not see
    this drift in v1, because keel has no step for the options of an
    appliance after the first boot (keel issue). The book.js of the
    Debian package is a defect to report to Debian.

## Not in v1

- The cloud modes. Two nodes that build the same branch need no pair,
  but keel has no cloud mode without a database. A later note decides
  it.
- A package `keel-mdbook` (0109, not accepted yet). The files are at the
  paths of a package, so the move is small.
- Git LFS, submodules, preprocessors and renderers other than those in
  mdBook.
- Edits on the node, and a second repository on one node.

## What makes it accepted

The commissioning of 0075 on BR1 and BR2, LXC and ISO, in the simple
mode, and these real tests, in `evidence/2026-12-16-mdbook-appliance-v1.md`:

1. A public book on GitHub over HTTPS, and a private repository on
   git.pop.coop over SSH with a deploy key: every page answers 200, and
   a browser finds the search, the themes and no request to the
   internet.
2. An empty private repository with a write key and `book_seed: true`
   gets the sample book as its first commit. A repository that has a
   commit is never written.
3. A push builds within the interval. A Forgejo webhook builds at once.
   A wrong signature gets 403 and builds nothing.
4. A commit that breaks the book keeps the last good site, and the
   status and Monit say so. The next good commit builds.
5. From the build unit, the deploy key and the secret cannot be read
   and no socket to the internet opens, on Proxmox LXC and on Incus.
6. Coraza and Anubis turn on and off by one word of the spec and `keel
   spec apply --system`, and `keel diff` is clean after.

## References

- 0030 and 0079 (Keel Web), 0041 (the manifest), 0075 (commissioning),
  0076 (the mode screens), 0077 (the application page), 0102 (the base
  applications), 0106 (the installer writes the whole spec), 0109 (the
  package of an application, proposed).
