# 0006. The NFS export admits only the Kubernetes nodes' network, and root on a node is nobody on the share

- Status: Accepted
- Date: 2026-12-24
- Decider: TJ, 2026-12-24, choosing "Node network" over a list of node addresses, and "Drop insecure and no_root_squash" over changing the client list alone, for #77
- Issues and PRs: #77
- Cited in code as: `roles/install_nfs_server/defaults/main.yml`
- Guide: [`CLAUDE.md`](../../CLAUDE.md), Rules, "`install_nfs_server` exports `/mnt/DataPool`"

## Context

The export was `/mnt/DataPool  *(rw,no_root_squash,async,no_subtree_check,insecure)`. Any host that could reach the server could mount the pool, root on that host was root on every file in it, and the request could come from a program that was not root.

The only clients are pods in the stable Kubernetes cluster. The kubelet on a node mounts the share for a pod, so the server sees the node's address, never the pod's.

## Decision

`install_nfs_server_exports` is `/mnt/DataPool  192.168.40.0/24(rw,async,no_subtree_check)`.

- `192.168.40.0/24` is the network the Talos nodes are on. It holds only the nodes, their VIPs and the LoadBalancer addresses.
- Without `no_root_squash`, the server treats root on a client as `nobody` (65534).
- Without `insecure`, a request has to come from a port below 1024, which only root on the client can open.

## Evidence

- 2026-12-24, zimmertr/Kubernetes-Manifests on `main` at `8f704695`: three enabled apps mount the share, all from `earth.sol.milkyway`. `media/jellyfin` mounts seven directories under `/mnt/DataPool`, `media/sonarr` mounts two, and `media/rutorrent` mounts `/mnt/DataPool/` itself. None has a node selector, so each can run on any worker.
- 2026-12-24, the same commit: sonarr and rutorrent set `PUID` and `PGID` to `65534`. Jellyfin sets no user, so its container runs as root.
- 2026-12-24, zimmertr/TJs-Kubernetes-Service on `main` at `4c17146`, `vars/stable.tfvars`: the network is `192.168.40.0/24` and the nodes are `.11` to `.13`, `.21` to `.23` and `.31`.
- No dated measurement on the server. It was unavailable on 2026-12-24, so the owners of the files under `/mnt/DataPool` were not read and no mount was tried with the new export.

## Alternatives rejected

- The four workers' addresses: tightest, but a new or renumbered worker loses its mounts until this repo changes and the playbook runs again.
- All seven nodes' addresses: the same upkeep, to cover control planes, which Talos keeps apps off unless told otherwise.
- Keeping `no_root_squash` and `insecure`: nothing could break, and root on any node would stay root on the pool.

## Consequences

The test cluster's nodes are on the same network, so they can mount the share too.

Jellyfin now reads the share as `nobody`. If the files are not readable by `nobody`, it loses its libraries, and rutorrent or sonarr fail the same way on files `65534` cannot write. The fix is on the server: give those files to `65534`. Putting `no_root_squash` back is the fallback.

`Restart NFS Server` runs when `/etc/exports` changes, which interrupts the mounts for a moment. They are `hard` mounts, so the clients wait and carry on.
