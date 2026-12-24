# 0004. The pools are imported before the roles that configure something for them

- Status: Accepted
- Date: 2026-12-23
- Decider: TJ, 2026-12-23, choosing "Also reorder the roles" over only starting the scrub timers, for #74
- Issues and PRs: #74, #78
- Cited in code as: none
- Guide: [`CLAUDE.md`](../../CLAUDE.md), Rules, "Roles that configure something for a pool"

## Context

`import_zfs_pool` ran last. On a server that is already set up the order makes no difference, but on a new one the snapshot schedule, the scrub timers and the NFS export were all set up for pools that had not been imported yet.

## Decision

`prepare_proxmox.yml` runs `configure_cluster` and then `import_zfs_pool` before `install_sanoid`, `configure_zed` and `install_nfs_server`. The two keep the order they had with each other.

## Evidence

- 2026-12-23, `prepare_proxmox.yml` on `main` at `48ba1a5`: `configure_zed` ran seventh and `import_zfs_pool` eleventh.
- No dated measurement of the new order on a new server. It has only been run where the pools were already imported.

## Alternatives rejected

- Leaving the order and only adding `state: started` to the scrub timers: it fixes the timers and leaves the rest configured ahead of the pools.
- Moving `import_zfs_pool` alone: it would then run before `configure_cluster`, an order that has never been run.

## Consequences

The order is unproven on a new install until the next rebuild. A new role that reads `zfs_pools` belongs after `import_zfs_pool`.
