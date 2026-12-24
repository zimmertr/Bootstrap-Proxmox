# 0003. A value more than one role needs is defined once, in `inventory.yml`

- Status: Accepted
- Date: 2026-12-23
- Decider: TJ, 2026-12-23, choosing "inventory.yml" over a `group_vars` file and over keeping the copies, for #72
- Issues and PRs: #72, #78
- Cited in code as: none
- Guide: [`CLAUDE.md`](../../CLAUDE.md), Rules, "A value two roles need lives once"

## Context

The ZFS pool names were written in three roles, the address the server mails in three, and the hostname in the inventory and again in a role. Renaming a pool meant finding every copy. `configure_zed` and `import_zfs_pool` also used the name `zpool_list` for two different things, which only worked because of the order the roles ran in.

## Decision

- `admin_email` and `zfs_pools` are set under `proxmox_servers.vars` in `inventory.yml`, beside the SSH key and user.
- A role that needs the address keeps its own variable and points it at `admin_email`. A role that needs the pools reads `zfs_pools`.
- `sanoid.conf` is a template built from `zfs_pools`.
- `install_postfix_hostname` is `inventory_hostname`.

## Evidence

- 2026-12-23, on `main` at `48ba1a5`: `DataPool` and `FlashPool` appeared in `configure_zed`, `import_zfs_pool` and `install_sanoid`, and the address in `configure_zed`, `install_unattended_upgrades` and `configure_smartd`.
- 2026-12-23, in a `debian:trixie` container: the rendered `sanoid.conf` is identical to the file it replaced.

## Alternatives rejected

- A `group_vars/proxmox_servers.yml` file: one more file to find, for a single host group.
- Keeping the copies and only renaming the clashing variable: the smallest change, and the copies stay.

## Consequences

A role no longer runs from its own defaults alone: it needs the inventory. `install_nfs_server_exports` in `install_nfs_server` still names `/mnt/DataPool` itself, because the export is under review in #77. Nothing checks for a new copy but review.
