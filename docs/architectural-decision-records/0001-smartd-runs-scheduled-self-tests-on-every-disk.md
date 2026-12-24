# 0001. smartd runs a short self-test on every disk each day and a long one each month

- Status: Accepted
- Date: 2026-12-23
- Decider: TJ, 2026-12-23, asked for the `configure_smartd` role while reviewing the server's SMART readings
- Issues and PRs: #70
- Cited in code as: none
- Guide: [`CLAUDE.md`](../../CLAUDE.md), Rules, "`configure_smartd` owns `/etc/smartd.conf`"

## Context

Proxmox ships smartd with Debian's stock `/etc/smartd.conf`, which watches each disk's health but never starts a self-test. Nothing else on the server started one either, so a disk was only read end to end by the monthly ZFS scrub, and the boot disk, which is not in a pool, was never checked at all.

## Decision

- The `configure_smartd` role writes `/etc/smartd.conf` from a template and restarts smartd when the file changes.
- One `DEVICESCAN` line covers every disk smartd finds, so a replaced or added disk needs no change here.
- A short test runs every day at 02:00, and a long test on the 15th at 05:00. Both are in `configure_smartd_test_schedule`.
- Mail goes to `configure_smartd_email_address` through Debian's `smartd-runner`, which is what the stock config uses.

## Evidence

- 2026-12-23, `smartctl` on the server: the newest self-test on each of the six hard disks was about 290 days old, and none was a long test.
- 2026-12-23, `smartctl` on the server: the boot disk reported 72 media and data integrity errors that nothing had mailed about.
- 2026-12-23, smartmontools' NEWS file: smartd schedules NVMe self-tests and checks an NVMe disk's media errors from 7.5 on, which is the version the server runs.
- 2026-12-23, `smartd -q onecheck` in a `debian:trixie` container: the generated line parses.

## Alternatives rejected

- A weekly long test: the six pool disks are 6 TB each and take most of a day, and the monthly scrub already reads every block of the pools.
- A long test at 03:00: `install_unattended_upgrades` may reboot the server at 04:00, and a reboot interrupts a running test.
- A line per disk: the list would go stale the first time a disk is swapped.
- Mail to `root`: `configure_zed` and `install_unattended_upgrades` already name the address, and this role does the same.

## Consequences

The role replaces the whole file, so a hand edit to `/etc/smartd.conf` is lost on the next run. No CI check runs the playbook, so only a run against the server shows that smartd accepted the file. The long test starts on all six pool disks at the same time, which slows the pool for that day.
