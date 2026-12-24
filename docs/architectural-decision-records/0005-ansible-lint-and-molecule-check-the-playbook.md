# 0005. ansible-lint and Molecule check the playbook on every pull request, from this repo's own workflow

- Status: Accepted
- Date: 2026-12-23
- Decider: TJ, 2026-12-23, choosing "Lint and Molecule" for #71, and then choosing to run ansible-lint here after asking "Why are we adding ansible-lint to yggdrasil?"
- Issues and PRs: #71, #79
- Cited in code as: decision record 0005, in `compose.yml` and `.github/workflows/ansible.yml`
- Guide: [`CLAUDE.md`](../../CLAUDE.md), Rules, "ansible-lint and Molecule check the playbook"

## Context

Nothing in CI ran any Ansible. On 2026-12-23 a run against the server failed because a task notified `restart pve web services` and the handler was named `Restart pve web services`. `ansible-playbook --syntax-check` and ansible-lint both accept that. Only running the role finds it.

## Decision

- `.github/workflows/ansible.yml` has two jobs. `ansible-lint` lints every YAML file with no rule skipped. `molecule` runs the playbook in a Debian 13 container with systemd, then runs it again and fails if anything changed.
- Both run in one image, `community-ansible-dev-tools`, pinned once in `compose.yml`. Molecule starts the Debian container with the podman inside that image.
- Molecule runs `prepare_proxmox.yml` itself, and skips by tag the roles that can't run in a container. A new role is therefore tested unless someone lists it.
- `prepare.yml` installs only what a Proxmox server already has. No command is stubbed, and no role has a branch for the test.

| Role | In Molecule | Why |
| --- | --- | --- |
| `install_fancontrol_tool` | Yes | The script runs but finds no IPMI device |
| `install_postfix` | Yes | |
| `install_sanoid` | Yes | |
| `install_unattended_upgrades` | Yes | |
| `configure_zed` | Yes | systemd skips `zed` itself, because the ZFS module is not loaded |
| `configure_smartd` | Yes | systemd skips `smartmontools` itself, because its unit refuses to run in a container |
| `disable_enterprise_repository` | No | Needs Proxmox's `proxmoxlib.js`, `pveproxy` and `pvedaemon` |
| `install_base_packages` | No | `sensors-detect` needs the mainboard's i2c devices |
| `configure_cluster` | No | Needs `pvecm` |
| `import_zfs_pool` | No | Needs the ZFS module, real pools and `pvesm` |
| `install_nfs_server` | No | Needs the kernel's NFS server |

## Evidence

All on 2026-12-23. The role results are from the Debian 13 container, with each role run by its tag:

- The six roles marked Yes passed, and a second run of each changed nothing.
- `disable_enterprise_repository` failed with "Path /usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js does not exist !".
- `install_base_packages` failed in its handler: `sensors-detect --auto` exited 255 with "No i2c device files found."
- `configure_cluster` failed with "No such file or directory: b'pvecm'".
- `import_zfs_pool` was not run past its first command. Run by hand, `zpool list` failed with "The ZFS modules cannot be auto-loaded."
- `install_nfs_server` failed in its handler: "Unable to start service nfs-server: A dependency job for nfs-server.service failed", after the mount of the `nfsd` filesystem failed.
- With `configure_smartd`'s `notify` misspelled as `restart smartd`, ansible-lint and Molecule's syntax check passed, and the `molecule` run failed with "The requested handler 'restart smartd' was not found in either the main handlers list nor in the listening handlers list".
- The `molecule` job took 2 minutes 9 seconds on GitHub's `ubuntu-latest`, and `ansible-lint` took 32 seconds. The same Molecule run took 7 minutes 18 seconds on Docker Desktop on an Apple silicon Mac.

## Alternatives rejected

- An ansible-lint job in yggdrasil's lint module: about 31 repos call that module and only this one has Ansible, so the others would each pull a 555 MB image to lint nothing. It was built as https://github.com/zimmertr/yggdrasil/pull/181 and closed unmerged.
- ansible-lint alone: it does not catch the misspelled handler that started this.
- Stubbing `pvecm`, `zpool` and the rest to cover every role: the test would then check the stubs.
- Giving the tool image the host's Docker socket: the image has no Docker client, and the socket is root on the host.

## Consequences

The role whose handler broke the run, `disable_enterprise_repository`, is one Molecule can't run, so the same mistake there would still only show on the server. The same goes for the other four that are skipped. The test also needs the network: Debian's mirrors, Ansible Galaxy, and `raw.githubusercontent.com` for the fancontrol script, so an outage there fails the job.
