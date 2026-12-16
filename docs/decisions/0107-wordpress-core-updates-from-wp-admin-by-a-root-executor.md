# 0107: WordPress core updates from wp-admin, done by a root executor

Date: 2026-12-16
Status: **accepted, 2026-12-16, by delegated authority** (0102). The
maintainer gave the direction. The coordinator of the program decided
the design. The code is `keel-wordpress` revision 19.0-28.

## What was asked

On a real node of the maintainer (2026-12-16), wp-admin offered
"Update to 7.2". The button downloaded the release and then failed:
"The update cannot be installed because some files could not be
copied". The maintainer said that a lay user has no SSH. The panel must
update WordPress.

## What is true today

Read in `keel-wordpress` (master `b4e0c8b`) and on a node of the
published image 19.0-26.

- The core of WordPress (all files except `wp-content`) and
  `wp-config.php` are owned by root. The web user (`www-data`) writes
  only `wp-content/uploads`, `cache`, `upgrade`, `upgrade-temp-backup`,
  `plugins`, `themes` and `languages`. This is the ownership boundary of
  the appliance. Thus the core upgrader of WordPress, which runs as the
  web user, cannot work.
- `wp-config.php` sets `AUTOMATIC_UPDATER_DISABLED`. This stops all
  automatic updates of WordPress: the core, the plugins, the themes and
  the translations.
- `keel-wordpress-update` ran `wp --allow-root core update`. This loads
  WordPress as root, with every plugin. A plugin is code that the web
  user can write. Thus a malicious plugin ran its code as root at the
  next update.
- `wp core update` of wp-cli does not update the core translations. It
  upgrades the database only through an HTTP request to the site
  itself, which Anubis and Coraza can stop.
- A core update made the directory `wp-content/upgrade-temp-backup`
  root owned. After that, every plugin update of wp-admin failed.
- On a cloud pair, only `wp-content/uploads`, `themes`, `plugins` and
  `languages` replicate (Syncthing), and the database replicates. The
  core files do not replicate.
- A node gets the files of the appliance only from its image. No Debian
  package carries them. `wp-config.php` is written at the first boot
  only.
- The ntfy notice of 0085 has no method yet. `keel notify` sends only
  the alerts of the monitor section.

## Decision

1. **A request, not a power.** The must-use plugin `keel-core-update.php`
   replaces the core upgrader of WordPress on `update-core.php`. The
   Update button checks the capability `update_core` and the nonce of
   WordPress. Then it writes one file,
   `/var/lib/keel-wordpress/requests/core-update.json`. The file holds
   four fields: the action `core-update`, the version, the user and the
   time. The directory is `0730 root:www-data`: the web user can create
   a file there, but cannot read the directory. The plugin runs no
   command.
2. **One root executor.** `keel-wordpress-update.path` starts
   `keel-wordpress-update.service`. The service runs
   `keel-wordpress-update --request` as root. The executor reads the
   request without following a link and removes it. It refuses a
   request that does not have exactly the four fields. It accepts only
   the latest release or the latest release of the installed branch,
   from `https://api.wordpress.org/core/stable-check/1.0/`. It never
   accepts an older version. It accepts one request in 10 minutes.
3. **The steps of an update.**
   1. Download the release as root into a directory that only root can
      write (`wp core download`). Verify it there against the checksums
      of WordPress (`wp core verify-checksums`). The site still runs.
   2. Put the site in maintenance mode (`.maintenance`, with a time
      ahead: WordPress ignores one that is 10 minutes old). The
      maintenance mode stops web requests only, so the executor also
      holds the cron job of WordPress: the cron job does not start while
      `/var/lib/keel-wordpress/cron-hold` exists, it runs with a shared
      lock that the executor takes exclusive, and the must-use plugin
      refuses wp-cron and `wp cron event run`. Then the executor waits
      until no wp-cli process of the web user runs.
   3. Take a checksum of the database (`CHECKSUM TABLE` of every
      table). Save the database (`mysqldump`) and every core file
      (`tar`).
   4. Replace the core with the release. Do not touch `wp-content` and
      `wp-config.php`.
   5. Put the ownership boundary back. Reload PHP-FPM.
   6. As the web user: `wp core update-db`, then
      `wp core verify-checksums` on the site.
   7. As the web user: `wp language core update`. A failure here is a
      warning only.
   8. Record the version in the option `keel_core_version`.
   Before step 6 the executor compares the checksum of the database
   with the one of step 3, and after `update-db` it takes a new one.
   What the executor puts back:
   - A step from 1 to 3 fails: nothing was changed. The state is
     `stopped`.
   - Step 4 or 5 fails, or the database changed before step 6: only the
     core files. The database was not changed by the executor. The
     state is `restored`.
   - `update-db` fails: the saved database and core files. The state is
     `restored`.
   - The verification after `update-db` fails and the checksum did not
     change since `update-db`: the saved database and core files. The
     state is `restored`.
   - The verification fails and the checksum changed (or could not be
     read): something else wrote, and the saved database would lose
     it. The executor puts nothing back. The state is `held`: the site
     stays in maintenance, the cron job stays held, and the timers and
     the button do nothing. Over SSH the administrator runs
     `keel-wordpress-update --held-restore` (put the saved copy back,
     the write is lost) or `--held-keep` (keep the site as it is).
   A run stopped by the time limit of the unit (90 minutes) or a
   signal after the copy is `held` too; before the copy it changes
   nothing (`stopped`). wp-cli as the web user reads no configuration
   file, package or `wp-cli.yml` that the web user can write.
   For systemd, a `restored` run of the units ends with success (the
   status, wp-admin and the mail say what happened), so a failed unit
   does not stay. Over SSH it ends with an error.
4. **Root runs no code that the web user can write.** As root, wp-cli
   runs only `core download` and `core verify-checksums`. These two
   commands run before WordPress loads. They run with an empty
   environment, with no configuration file (`WP_CLI_CONFIG_PATH=/dev/null`)
   and from a directory that only root can write. Every command that
   loads WordPress runs as the web user, in a session of its own, with
   no standard input, an empty environment, without the lock, and for
   15 minutes at most.
5. **The ownership boundary.** Root gives the core and the rest of
   `wp-content` to root with `chown -h`, and sets the modes. It does not
   go into the directories of the web user: `chmod` follows a link that
   the web user can put there. It makes these directories only.
6. **Status in wp-admin.** The executor writes
   `/var/lib/keel-wordpress/status.json` (`0640 root:www-data`): the state
   (`running`, `done`, `stopped`, `restored`, `failed`, `refused`), the two
   versions, the source, a message and the last 30 lines of the log. The
   Dashboard and the Updates page show it to administrators.
7. **Maintenance and security releases are automatic.**
   `keel-wordpress-update-minor.timer` runs once a day, at a random time
   in 6 hours. It installs the latest release of the installed branch
   through the same executor. A new major version is installed only by
   the button or over SSH. The executor tells syslog and the mailbox of
   root. The ntfy notice comes when 0085 has its method.
8. **WordPress keeps the other updates.** `wp-config.php` no longer sets
   `AUTOMATIC_UPDATER_DISABLED`. `WP_AUTO_UPDATE_CORE` stays `false`, and
   the plugin also returns false for `auto_update_core`. The automatic
   update of each plugin and theme is the switch of wp-admin (off until
   the administrator turns it on). The automatic update of translations
   is on, the default of WordPress.
9. **Pairs.** The executor updates only the primary: the node that keel
   does not call a replica and whose database takes writes (the rule of
   `wordpress-cron`). On a replica, a request is refused with a message
   that says to update the primary. `keel-wordpress-update-follow.timer`
   runs every 10 minutes. On a replica, it reads `keel_core_version` from
   the replicated database as root, with the client of the database and
   not through WordPress. The replica installs that release only when it
   is newer than its own, not insecure, and the latest release or the
   newest release of its branch. It changes only files: the database
   comes from the primary.
10. **SSH.** `keel-wordpress-update [VERSION]` uses the same executor and
   the same rules.
11. **Existing nodes.** The image of revision 19.0-28 has all of this. An
    older node needs the new files and then `keel-wordpress-update
    --setup`. The setup makes the directories, installs the must-use
    plugins, removes `AUTOMATIC_UPDATER_DISABLED` from `wp-config.php`,
    puts the ownership boundary back and enables the units. The old
    command gave `wp-content/upgrade-temp-backup` to root, and then each
    plugin update of wp-admin fails; the setup (revision 19.0-29)
    removes what root owns there. The README of `keel-wordpress` gives
    the steps.
12. **The units** have no `DynamicUser` (a Keel rule). They run as root
    with `ProtectSystem=strict` and write only `/var/www`,
    `/var/lib/keel-wordpress`, the socket directory of MariaDB and the
    spool of Postfix. They also have `NoNewPrivileges`,
    `ProtectProc=invisible` and `SystemCallFilter=@system-service`.

## Threat model

- A malicious plugin runs as the web user. It can write the request
  file. Thus it can ask for the latest official release or the latest
  release of the installed branch. It cannot choose another version, a
  file, a URL or a command.
- It can put a link, a FIFO or a directory in place of the request. The
  executor does not follow it, refuses it and removes it.
- It can write a request at will. The executor accepts one in 10
  minutes. The user field of a request is not proof of a user.
- It can write any value into the option `keel_core_version`, and the
  value replicates. A replica takes only a newer release that is not
  insecure. Thus a plugin cannot move a replica back to an old release.
- It cannot read or change the status, the log, the saved copy or the
  work directory. They are owned by root.
- It can make `wp core update-db` fail, because that command loads the
  plugins as the web user. Then the executor puts the saved copy back.
  It can also write to the database during an update (the state is
  `held`) or keep a wp-cli process running (the update stops). These
  are a denial of the update, not a gain of rights, and no write is
  lost. Root gets a mail each time: many "restored" or "held" mails can
  show a malicious plugin.
- It cannot make root load its code. Root runs wp-cli only before
  WordPress loads, with no configuration file and from a root
  directory.
- It cannot make root change the mode or the owner of a file outside its
  directories through a link or a hard link: root does not walk its
  directories.
- Over SSH, its code cannot use the terminal of root, and the log that
  root sees has no control character.

## Consequences

- An administrator updates WordPress from wp-admin, with no SSH.
- A failed update leaves the old site, with its database.
- Plugin, theme and translation updates work as in WordPress.
- A node older than 19.0-28 keeps the old behaviour until an operator
  runs the setup, or until the node is made again from a new image.
- A Debian package for the files of the appliance would bring such
  changes to existing nodes by `apt`. That is a separate decision.

## Security review

A security review (2026-12-16) found a downgrade of the replica, a race
of `chmod` in the boundary, requests at will, a loop of the path unit on
a directory, the terminal of root, a dump made before maintenance, the
lock in a daemon and gaps in the units. All are fixed in 19.0-28 and
have tests. Not changed: the restore after a failed step that runs as
the web user (the design), and the restore of the dump with the client
of MariaDB 11.8.9, which has the sandbox mode.

A third pass found that the cron job of WordPress (wp-cli, as the web
user) is not stopped by the maintenance mode, so a restore could load
the copy over its writes. 19.0-30 holds the cron job and decides the
restore with checksums of the database (step 3 of the decision).

A writer that the checksums cannot tell apart: a write by another
process in the seconds while `update-db` itself runs. The web is in
maintenance and the cron job is held, so only a process that connects
to the database by itself can do this.

## Evidence

The real tests on the nodes are in `evidence/` of this handbook:
`2026-12-16-decision-0107-wordpress-core-update.md`.
