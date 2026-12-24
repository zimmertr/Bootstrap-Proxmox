# 0005. ansible-lint and Molecule check the playbook on every pull request, from this repo's own workflow

- Status: Accepted
- Date: 2026-12-23
- Decider: TJ, 2026-12-23, choosing "Lint and Molecule" for #71, and then choosing to run ansible-lint here after asking "Why are we adding ansible-lint to yggdrasil?", and "Try it now in pull 79" for covering `disable_enterprise_repository`
- Issues and PRs: #71, #79
- Cited in code as: decision record 0005, in `compose.yml` and `.github/workflows/ansible.yml`
- Guide: [`CLAUDE.md`](../../CLAUDE.md), Rules, "ansible-lint and Molecule check the playbook"

## Context

Nothing in CI ran any Ansible. On 2026-12-23 a run against the server failed because a task notified `restart pve web services` and the handler was named `Restart pve web services`. `ansible-playbook --syntax-check` and ansible-lint both accept that. Only running the role finds it.

## Decision

- `.github/workflows/ansible.yml` has two jobs. `ansible-lint` lints every YAML file with no rule skipped. `molecule` runs the playbook in a Debian 13 container with systemd, then runs it again and fails if anything changed.
- Both run in one image, `community-ansible-dev-tools`, pinned once in `compose.yml`. Molecule starts the Debian container with the podman inside that image.
- Molecule runs `prepare_proxmox.yml` itself, and skips by tag the roles that can't run in a container. A new role is therefore tested unless someone lists it.
- `prepare.yml` installs only what a Proxmox server already has, including `pve-manager` from Proxmox's own repo. No command is stubbed, and no role has a branch for the test.

| Role | In Molecule | Why |
| --- | --- | --- |
| `install_fancontrol_tool` | Yes | The script runs but finds no IPMI device |
| `install_postfix` | Yes | |
| `install_sanoid` | Yes | |
| `install_unattended_upgrades` | Yes | |
| `configure_zed` | Yes | systemd skips `zed` itself, because the ZFS module is not loaded |
| `configure_smartd` | Yes | systemd skips `smartmontools` itself, because its unit refuses to run in a container |
| `disable_enterprise_repository` | Yes | |
| `configure_cluster` | Yes | |
| `install_base_packages` | No | `sensors-detect` needs the mainboard's i2c devices |
| `import_zfs_pool` | No | Needs the ZFS module and real pools |
| `install_nfs_server` | No | Starts the NFS server in the kernel the container shares with the machine running the test, so it depends on that machine |

## Evidence

All on 2026-12-23. "Locally" is Docker Desktop on an Apple silicon Mac, and Proxmox publishes its packages for both amd64 and arm64.

- The eight roles marked Yes passed, and the second run changed nothing, both locally and on GitHub's `ubuntu-latest`.
- Locally, after the run, `pve-cluster`, `corosync`, `pveproxy` and `pvedaemon` were active, the web UI answered on port 8006, and `pvecm status` showed a one-node cluster with quorum.
- `install_base_packages` failed in its handler: `sensors-detect --auto` exited 255 with "No i2c device files found."
- `import_zfs_pool` failed at `zpool list` with "The ZFS modules cannot be auto-loaded."
- `install_nfs_server` failed in a container without `SYS_ADMIN`, because the `nfsd` filesystem could not be mounted. With `SYS_ADMIN`, which `/etc/pve` needs, it passed locally. It has not been tried on GitHub's runner.
- The original mistake, `restart pve web services` in `disable_enterprise_repository`, failed the `molecule` run with "The requested handler 'restart pve web services' was not found in either the main handlers list nor in the listening handlers list". The same misspelling in `configure_smartd` failed it too, after ansible-lint and Molecule's syntax check had passed.
- The Proxmox packages took the download in `prepare.yml` from 14 MB to 266 MB, and the `molecule` job on GitHub from 2 minutes 9 seconds to 4 minutes 19 seconds. Locally the whole test took 2 minutes 42 seconds. `ansible-lint` takes about 35 seconds.

## Alternatives rejected

- An ansible-lint job in yggdrasil's lint module: about 31 repos call that module and only this one has Ansible, so the others would each pull a 555 MB image to lint nothing. It was built as https://github.com/zimmertr/yggdrasil/pull/181 and closed unmerged.
- ansible-lint alone: it does not catch the misspelled handler that started this.
- Stubbing `zpool` and the rest to cover every role: the test would then check the stubs.
- Leaving Proxmox's packages out, for a job half as long: it would skip `disable_enterprise_repository`, the role whose handler broke the run.
- Giving the tool image the host's Docker socket: the image has no Docker client, and the socket is root on the host.

## Consequences

A mistake in one of the three skipped roles still only shows on the server. The Proxmox packages are whatever its repo holds that day, so a new release can fail the job with no change here, which is also a warning before the server gets it. The test needs the network: Debian's and Proxmox's repos, Ansible Galaxy, and `raw.githubusercontent.com` for the fancontrol script, so an outage there fails the job.
