# 0104: A MariaDB replica is seeded by a physical copy that the holder makes

Date: 2026-12-09
Status: **accepted, 2026-12-09**, on the evidence
`evidence/2026-12-09-decision-0104-physical-seed-real-test.md`: the 4
tests of "What makes it accepted" pass; test 3 on real nodes is in
the integrated gate of keel 0.23.166 and later. The coordinator asked for this
note before the members' channel gets a new request, and delegated its
acceptance on the evidence (the rule of 2026-12-07). The code is keel
pull request 436 (0.23.171); nothing of it is released yet.

## What was asked

On 2026-12-09 the cloud_simple commissioning of Nextcloud failed. The
first pairing of its replica took 19 minutes, with no line on the
console of the first boot. The runner's apply gave up on the sync lock
after 600 s, and the commissioning took the node for stuck. The
measurements on the containers of that run (read only, with the
permission of the agent of the round) and on a bench:

| Step | Where | Measured |
| --- | --- | --- |
| `mariadb-dump` of the primary, as the seed runs it | from the replica on BR2 to the primary on BR1, 253 ms round trip | 503.7 s for 549 KB (139 tables) |
| the same dump | on the primary itself | 0.61 s |
| statements that the dump sends | bench, MariaDB 11.8.9 | 12 for each table; 8 with `--skip-triggers` |
| one fsync of 4 KiB | the replica's disk on BR2, 6 commissioning runs on the host | 219 ms (IO pressure 50 to 64 %) |
| the load of a 139-table dump | the replica, 12:13:25 to 12:23:04 | 580 s |
| InnoDB fsyncs of that load | bench | 1417; 1281 with `innodb_flush_log_at_trx_commit = 2`; 1278 with the doublewrite buffer off too |
| the load of the same dump | bench, a normal disk | 6 to 8 s |
| the load of the same dump | bench, 200 ms added to each fsync | 654 s |
| a physical copy (`mariadb-backup`) of the same data: extract and prepare, then the server's start | bench, 200 ms added to each fsync | 30.5 s, then 3.3 s |
| the stream of that physical copy | bench | 56 MB, 389 KB with zstd |

The two costs have different causes:

1. **The dump costs round trips, not bytes.** `mariadb-dump` sends its
   statements one after the other, about 12 for each table, and each
   waits for its answer. At 250 ms that is about 3.6 s for each table:
   WordPress (12 tables) about 45 s, Nextcloud (139 tables) about 8.5
   minutes. Every MariaDB application with many tables has this cost
   (OJS next). The PostgreSQL seed is not affected: pg_basebackup sends
   one stream.
2. **The load costs fsyncs.** Each table is DDL with about nine fsyncs,
   whatever the flush settings. On a normal disk that is seconds. On a
   busy disk at about 200 ms for each fsync it is about 10 minutes. A
   slow disk at backup hours is infrastructure (the rule of
   2026-11-10), so the busy host alone does not justify a change. The
   round trips do: they are the design link of 0050, on any disk.

The question for this note: how a replica gets its first copy without a
cost per table across the link, with the least new power.

## The candidates

| | A. The client dump, trimmed | B. A logical dump that the holder makes | C. A physical copy that the holder makes |
| --- | --- | --- | --- |
| What | as now, with `--skip-triggers` when the primary has no trigger | the holder runs `mariadb-dump` locally; the replica pulls the file and loads it | the holder runs `mariadb-backup --backup --stream=mbstream`; the replica pulls it, extracts, prepares and starts on it |
| The dump at 250 ms, 139 tables | about 340 s (8 statements per table) | about 1 s, then one transfer (a few KB to MB with zstd) | a few seconds, then one transfer (389 KB with zstd here) |
| The load on a disk at 200 ms per fsync | about 650 s | about 650 s | about 34 s |
| The load on a normal disk | 6 to 8 s | 6 to 8 s | a few seconds |
| Within the 600 s of a waiting apply, slow disk | no | no | yes |
| New power | none | a request on the members' channel that makes the holder run a root client, and a pull of its file | the same request and pull; the `mariadb-backup` and `zstd` packages on every MariaDB node; the replica's data directory replaced while its server is stopped |

A alone does not meet the target: 340 s of dump stays a cost per table.
B removes the round trips but keeps the load on a slow disk at about 10
minutes, so a waiting apply still needs the lock change of keel 0.23.169.
C removes both. B and C need the same new request; C adds two packages and a
swap of the data directory, which the PostgreSQL seed already does
(keel.system.dbpgseed: the copy goes to a sibling directory, the old one
is kept aside, and a failure puts it back).

## Decision

### 1. The copy: C, a physical copy that the holder makes

The replica's first copy, and every reseed of keel (keel#387, keel#417),
is a physical copy of the holder, made on the holder by `mariadb-backup`
11.8 from Debian 13, streamed with zstd, extracted on the replica into a
sibling of its data directory, prepared there, and swapped in while the
replica's server is stopped, as dbpgseed does it. The client dump stays
as the fallback (item 5).

### 2. The trigger and the transport: the members' channel, nothing new to listen

No new port and no new listener. The replica sends a request "seed this
VIP" on the members' channel. The root side of the holder answers it only
when all of these are true:

- the sender is the other member of the pair record of that VIP (signed
  by both members), checked as keel.mesh.vipserve checks a VIP message;
- this node holds the VIP now: its role file says it is the primary of
  that VIP, and its own claim is the newest it knows (keel.mesh.vipnode);
  a node that is fenced, released or in doubt (keel#195) refuses;
- no other copy for that VIP is in work on this node.

The holder then makes the copy into a directory of mode 0700 under
`/var/lib/keel/database`, which only root reaches (a name under
`/var/tmp` could be made first by any local user, with a copy of
theirs), after it checks that its own disk
has room for it. The replica pulls it in pieces with the same request,
two pieces in flight (the channel's 2 slots for each source). Each piece
names the copy and its own offset, and the replica checks the SHA-256 of
the whole copy before it extracts it. The holder removes the copy when
the replica says it has it, or one hour after the last piece it gave. A
member outside the pair gets a refusal and no byte. A node that is not
the holder, or cannot make a copy, answers "no" with its reason as a
normal answer and not as a refusal: the members' channel blocks a source
after 5 refusals in a minute (keel.mesh.listener), and a seed must never
block the pair's claims and releases.

The size of a piece is set by measurement. Each exchange on the
members' channel is a new TCP connection, so TCP slow start costs every
piece again. On a bench (one network namespace, 125 ms ± 10 ms each
way, MTU 1420), with two pieces in flight:

| Piece | No loss | 0.5 % loss |
| --- | --- | --- |
| 32 KiB (an answer of about 58 KB, in the bridge's present limit of 64 KiB) | about 60 KiB/s of copy | about 60 KiB/s |
| 256 KiB (an answer of about 480 KB, in the channel's MAX_BODY of 512 KiB) | about 285 KiB/s | about 200 KiB/s |
| one TCP stream, for comparison | 8.1 MiB/s | 195 KiB/s |

The pieces are 256 KiB, and the bridge between the listener and the root
side (keel.mesh.bridge, decision 0048) takes messages up to 768 KiB in
place of 64 KiB. Nothing else of the channel changes. With pieces of
256 KiB, a copy of 1 GB with zstd takes about 1 to 1.4 hours, and the
6 hours of a seed's wait (dbseed.SEED_WAIT) cover about 4 GB. A copy that
the holder states as larger than that gets the client dump (item 5).
One stream is about 30 times faster on a clean link. It needs the root
side to give the listener a file descriptor of the copy, which is a
change to the listener's sandbox of 0048. That is a later note, made
only when a real database needs it.

### 3. What replaces each guarantee of the logical seed

| Guarantee of the logical seed | With the physical copy |
| --- | --- |
| The `mysql` and `sys` schemas are not copied; the primary's accounts are aligned, and the replica keeps its own | The copy holds the holder's `mysql` schema. Before the swap the replica reads its own accounts; after the server starts on the copy, and before replication starts, it gives them back with the binary log off, so that the result is the dump's: an account the copy lacks is created as the replica had it, an account both hold keeps the replica's authentication (each node makes its own application password), and the server's own accounts (root, mysql, the replication account) keep the replica's grants too, which holds the lock of keel.system.dbreadonly for root as the replica recorded it. Other accounts, such as admin, get the holder's grants with READ_ONLY ADMIN, and read_only does not stop them. So the server starts closed on the copy (skip-networking, its socket in a directory of mode 0700 owned by mysql, no socket unit): keel gives the accounts back, starts the history and replication, takes READ_ONLY ADMIN again (dbreadonly.lock), and only then starts the server open. The real test found this: without it, admin kept READ_ONLY ADMIN for 9 minutes and more. The client dump's alignment has the same window; keel#435. A holder with roles or grants to PUBLIC is refused before anything changes, as the dump refuses it |
| The binary log history of the copy (keel#202) | `mariadb_backup_binlog_info` names the GTID state of the copy. As now: `RESET MASTER`, the history, `gtid_slave_pos`, then replication |
| The dump of the replica's first-boot schemas is kept | Unchanged: it is made before anything is changed |
| The room on the replica's disk | The holder states the size of the copy in its first answer; the replica refuses when its disk has less than twice that size, before it changes anything |
| A failure leaves the machine as it was until the drop | Until the swap, nothing of the replica changes. A failure in the swap, or after it until replication starts, puts the old data directory back and starts the server on it (dbpgseed's pattern); a swap cut short between its two moves is put back at the next seed |
| The seed runs under the lock of the replication | Unchanged |

### 4. The packages

`mariadb-backup` (the same version as the server) and `zstd` go into the
MariaDB layer of each image, from Debian 13. Images that are already
published get them with their next rebuild. keel recommends them and
does not depend on them: without them, the seed takes the dump.

### 5. The fallback

A holder that refuses the request as malformed (an older keel), or
answers that it cannot make a copy (no `mariadb-backup` or `zstd`, no
room, not the holder now, or a `mariadb-backup` of another version than
its running server, as after a partial upgrade: the server 11.8.6 and
the tool 11.8.9), a holder whose server is of another version than the
replica's, or a replica whose own `mariadb-backup` and server differ, a copy larger than 4 GiB (about 6 hours at
200 KiB/s, the seed's wait), or any failure before the swap, gets the client dump of today. A seed
says which path it took, and why. The dump with `--skip-triggers` when
the primary has no trigger (8 statements for each table in place of 12)
is not part of this decision: it needs the triggers read again after the
dump, and the physical copy removes the cost it would cut.

### 6. What a seed says

The lines of keel 0.23.169 stay. They name each step of the physical
path: the request, the copy on the holder, the pull with its bytes,
the check, the extract, the prepare, the swap and the start.

## What makes it accepted

1. A real test by hand on a pair behind the design link (250 ms, loss),
   the replica on BR2: the first pairing of a Nextcloud replica by C, its
   time for each step, the replica's tables and GTID position against
   the holder's, and replication that applies a new write. The disk of
   BR2 measured at the same time (sequential write and fsync), because
   the copy writes about 56 MB for a small database. An evidence file.
2. The same pairing with a holder that does not answer the request: the
   fallback seeds the replica.
3. A member outside the pair sends the request: refused, no file made.
   The unit tests show it; the integrated gate of keel 0.23.166 and
   later shows it on real nodes (a third node of a cloud_advanced pair
   asks the holder: refused, no file, and the pair's claims are not
   blocked).
4. The swap is broken once (the server's start refused): the old data
   directory is back and the replica is as it was.

Each real test counts in the limit of 3 real tests at once.

## What this note does not change

The PostgreSQL seed. The rule that a node is reseeded only by the
operator's `--destroy-local-database` or by the cases of keel#387 and
keel#417. The `mysql` schema of a cloud_simple first boot, which the
first-boot dump keeps.
