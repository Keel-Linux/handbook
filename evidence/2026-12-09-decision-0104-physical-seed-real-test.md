# Evidence: the physical seed of a MariaDB replica (decision 0104)

Date: 2026-12-09, 14:40 to 16:20. Sites: the BR1 test VM and the BR2
test VM, nested Proxmox VE. The time zone is UTC. No package went to an
APT suite.

No secret is in this file. The passwords, the keys and the password
hashes of the test are not shown. The addresses of the test VMs and of
the test containers are not shown.

## Verdict

**PASS** for the 4 tests of "What makes it accepted" in decision 0104,
with the keel branch `feat/0104-physical-seed` on keel 0.23.165:

1. A Nextcloud replica on BR2 seeded by the physical copy of its holder
   on BR1 behind the design link: 51 s, against 20.6 min for the
   client dump on the same pair. The replica has the holder's tables
   and GTID history, keeps its own accounts, and applies a new write.
   At the first moment it takes a client, no account but `mysql`
   writes through read_only.
2. A holder with keel 0.23.165, which does not know the request: the
   replica takes the client dump, and the dump seeds it (15.2 min).
3. A member outside the pair: unit tests only (see below); the real
   check is in the integrated gate of keel 0.23.166 and later.
4. The start of the server on the copy refused: the old data directory
   is back, the server runs on it, read only and locked, and it
   replicates again.

The real test found one defect, which is fixed in the branch and in
this test: after the copy, `admin` had READ_ONLY ADMIN on the replica
again (see "The lock after the copy").

## The machines

- The holder: CT 9560 on the BR1 test VM. The replica: CT 9561 on the
  BR2 test VM. Template: Nextcloud 19.0-13 (build c of the 2026-12-08
  round), mode cloud_simple, made by `keel-commission --keep`.
- keel 0.23.165 from trixie, then the branch on both nodes (the
  replica runs it from a copy; the holder from its package directory).
- MariaDB 11.8.9 and mariadb-backup 11.8.9 on both nodes (the template
  has 11.8.6; mariadb-backup in trixie is 11.8.9 only, so the server
  was upgraded first).
- netem on the replica's interface, from the holder's address: 250 ms,
  25 ms jitter, 1 % loss (the design link of decision 0050).
- The disk of BR2, measured in CT 9561: 20 writes of 4 KiB with
  `oflag=dsync` in 2.54 s before the test (127 ms for each fsync) and in
  4.34 s after it (217 ms); 256 MiB written with `oflag=direct` in
  1.01 s (265 MB/s). The disk is slow for fsyncs, not for bytes: this
  is the cost the copy avoids.
- Host pressure was recorded every 10 s on both VMs. On BR2 during the
  physical seeds, I/O "some" avg10 was 2 % to 35 %; the swap and the
  two starts are the peaks.

## 1. The physical seed (the first pairing, then three reseeds)

The first pairing on keel 0.23.165 used the client dump: 15:07:02 to
15:27:39, 20.6 min in two attempts. The commission stopped with
keel-init KC_STUCK, as before decision 0104.

Then the branch reseeded the paired replica (as `keel database follow`
does, under the replication lock). The steps of the reseed at 16:00
(the final code):

| Step | Time |
|---|---|
| the copy on the holder (mariadb-backup, zstd) | 7 s |
| the pull of the copy, 1160989 bytes, at 250 ms | 9 s |
| the unpack and the prepare | 4 s |
| the swap and the closed start | 6 s |
| the accounts, the history, replication, the lock, the open start | 15 s |
| total | 51 s |

The two earlier reseeds took 36.7 s (before the lock fix) and 50.0 s.

After the reseed:

- `gtid_binlog_state` of the replica is
  `0-<replica id>-642,0-<holder id>-901`, the same domains and the same
  sequence for the replica's own server id as before the seed: the
  history of keel#202 is carried. `gtid_slave_pos` is the holder's.
- 139 tables in the `nextcloud` schema, as on the holder.
- The replica keeps its own accounts: the `admin` and `root` grants and
  the `repl` account for the holder are as before the seed. The copy
  adds the holder's `repl` account for the replica and the `PROXY`
  grant of `root`; nothing else changes.
- A new write on the holder (a new table and a row) is on the replica
  3 s later. `Slave_IO_Running` and `Slave_SQL_Running` are `Yes`, 0 s
  behind.

A switchover was not done: the history above is the part of keel#202
that the seed changes.

## The lock after the copy

The copy has the holder's grants. On the replica `dbreadonly.lock`
takes READ_ONLY ADMIN from `admin@localhost`, `admin@::1`,
`admin@127.0.0.1` and `root@localhost`. After the first reseed
(15:43:35), the replica gave back `root` its own grants, but `admin`
had the holder's `ALL PRIVILEGES`, with READ_ONLY ADMIN. At 15:52,
9 minutes later, it still had them: no follow ran in that time. In
that window `admin` writes through read_only, and the pair diverges.
The client dump has the same window (its account alignment gives the
primary's grants); this is keel#435.

The fix in the branch: the server starts closed on the copy
(`skip-networking`, its socket in `/run/keel-database-seed`, a
directory of mode 0700 owned by mysql, and no socket unit). keel gives
back the accounts, starts the history and replication, and takes
READ_ONLY ADMIN again through that socket. Only then does it start the
server open.

A probe in the replica tried a client every 50 ms on TCP 127.0.0.1 and
on the usual socket, and at each change asked which accounts hold
READ_ONLY ADMIN:

    16:00:16.756 tcp/socket down down
    16:00:37.005 tcp/socket up up
    16:00:37.005 bypass: 'mysql'@'localhost'

The reseed at 15:55 gave the same result (closed 15:55:56.878 to
15:56:17.767, then `mysql@localhost` only).

The copy did not bring `mariadb_upgrade_info`. At the first open start,
debian-start then checked each table on the read-only server and logged
50 `Corrupt` lines for the views of `sys`. The branch now carries the
replica's own file into the copy: 0 such lines at 16:00. At the closed
start, debian-start cannot connect and logs `FATAL ERROR: Upgrade
failed`; this line is expected, and the open start that follows checks
nothing.

The dump path now takes READ_ONLY ADMIN again at once after the
alignment, before replication starts. A client that connects between
the two statements still keeps it; keel#435 is to start the server
closed there too.

## 2. A holder that does not know the request

The holder's keel was put back to 0.23.165 and its members' services
restarted. The reseed:

    16:02:50 the copy on the holder starts
    16:02:51 the copy on the holder failed in 1 s
    16:02:51 no physical copy of the holder (... refused: malformed VIP
             message: not a signed VIP message); the client dump is used
    16:02:59 the dump of the primary starts
    16:11:20 the dump of the primary done in 501 s, 539 KiB written
    16:11:29 the load of the copy starts
    16:17:47 the load of the copy done in 378 s
    seed result: None in 909.2 s

After it: 139 tables, `read_only = 1`, and replication runs. The
replica was 534 s behind at first (the writes during the dump) and
caught up by 16:18:27; a new write on the holder was then on the
replica. Only `mysql@localhost` held READ_ONLY ADMIN after the seed:
the dump path's new lock after the alignment works. During the load,
another keel run said each 30 s that it waited for the lock of the
replication, with the step and its time (keel 0.23.169).

The older listener counts the request as one refusal (its limit is 5 in
60 s); the replica asks once.

## 3. A member outside the pair

No third member was in the test. The unit tests of `vipserve.copied` (tests/test_system_dbcopy.py, `TestTheAnswer`)
refuse a sender that is not the other member of the pair record, and a
holder that is fenced, released, in doubt or not primary; no file is
made. A host without the mesh keys is refused before that, as item 2
shows for an unknown message.

## 4. A swap that breaks

A systemd drop-in made the start of `mariadb.service` fail while the
closed options file exists. The reseed at 16:01:23:

    the swap of the data directory failed in 7 s
    the server did not start on the copy: systemctl exited 1 ...;
    the old data directory is back and the server started on it

After it: one data directory (`/var/lib/mysql`, no `.keel-copy` or
`.keel-aside`), no closed options file, the server active,
`read_only = 1`, `gtid_slave_pos` as before the seed, only
`mysql@localhost` holds READ_ONLY ADMIN, and replication runs again
(`Slave_IO_Running` `Yes` a few seconds after the start). The drop-in
was then removed.

## Clean-up

CT 9560 and CT 9561 were destroyed after the test.
