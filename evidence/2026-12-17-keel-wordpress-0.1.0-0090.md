# Upgrade test (decision 0090) of keel-wordpress 0.1.0, and its operator journey (2026-12-17)

Date: 2026-12-17, 17:50 to 19:23 UTC. Agent R-W (helper of agent R) ran
the tests. Agent R wrote this file from the run outputs, because R-W did
not write it. No secret is in this file.

## Result

PASS. keel-wordpress 0.1.0 went to `trixie` by apt#173 (merge 4e96576).

## What was tested

- The package: keel-wordpress 0.1.0 from `trixie-testing` (apt#170),
  sha256 `13ba448b10ab2c1785d5a0084356baf0cbdf9a4dd45739a851fdcb22130fda9c`.
  The `trixie-testing` index was read through an InRelease with a good
  signature.
- The image: the published WordPress 19.0-26 of `stable` 2026-12-08. Its
  `.sha512` is the same as the mirror's, on both test VMs.
- The harness: the 0090 harness of agent N (`k0090`), the runner of
  Keel-Linux/.github at 5662a76, the contract of keel-wordpress at
  9d543b8. Work folder: `repos/round-2026-12-17/wp0090`.
- Stages: A first boot, B `apt-get upgrade` from the archive, C install of
  the candidate (keel-wordpress 0.1.0), E the attended `keel spec apply`, F
  a reboot. At each stage: the contract checks, the upgrade checks, failed
  units, `keel diff`, the firewall check and an outside probe.

## Single nodes

| CT | Site | Mode | Stages A to F | Journey |
| --- | --- | --- | --- | --- |
| 9590 | BR1 | simple, CrowdSec, Coraza and Anubis on | PASS: contract 16 of 16 at each stage, upgrade checks 1 of 1, stage C 0 failures, stage E 0 changes and no drift | PASS, 57 of 57 |
| 9595 | BR2 | simple, CrowdSec, Coraza and Anubis on | PASS | PASS, 57 of 57 |
| 9591 | BR2 | `cloud_simple`, alone (0090 preseed) | PASS | 49 of 57: the 8 failures are the `keel diff` legs. A lone `cloud_simple` primary shows the same drift (role standalone, paused folders) at A and at F, before and after the package. It comes from the harness, not from the package. |

The journey mails went through a test relay on each site. The secret
scan of the three nodes found 0 hits.

## Pair across the sites

`cloud_simple`: primary CT 9592 on BR1, replica CT 9593 on BR2. netem on
the replica (250 ms, 25 ms, 1 % loss), applied again after the reboot.
keel-commission made the pair: PASS. The first try failed at the console
(the mode screen took Simple), the second try is the one here.

At each stage the primary wrote a post and an upload, and the replica had
both after 25 s. At F:

- replica: IO and SQL threads Yes, 0 s behind, WordPress 7.1.4, the front
  answers 200 and shows the replica notice, `keel diff` no drift, 0 failed
  units;
- primary: WordPress 7.1.4, the front answers 200, `keel diff` no drift,
  0 failed units;
- upgrade checks: 1 pass, 0 fail.

## Clean-up

CTs 9590, 9591, 9595 and the relays 9598, 9599 were destroyed by R-W. CTs
9592 and 9593 were destroyed by agent R on 2026-12-18.
