# Bootstrap-Proxmox

An Ansible playbook, `prepare_proxmox.yml`, that applies one role per concern to TJ's Proxmox server. The README lists the roles and how to run them.

This repo took a trimmed set of the files a new project starts with (zimmertr/yggdrasil record 0038). When a change here makes a decision, write its record; when it needs `CONTRIBUTING.md` or a `docs/` page, add it in the same PR. Records are in `docs/architectural-decision-records/`, in the format of yggdrasil's `0000-template.md`. `docs/DEVELOPMENT.md` says how to run ansible-lint and Molecule in Docker.

## Rules

- Never run the playbook against the server without TJ's okay. Work in a fresh clone in the session's scratchpad, never in TJ's checkout, and never push to main.
- The README is TJ's: keep it accurate and in his voice, and never restructure it. A new role gets a row in its table.
- No secrets in the repo. `install_postfix` reads `SMTP_PASSWORD` from the environment.
- `install_fancontrol_tool` downloads from zimmertr/Supermicro-X10-Fancontrol's `main`.
- `configure_smartd` owns `/etc/smartd.conf`: the schedule is its default and the address is `admin_email`, never a hand edit on the server (record 0001).
- A run tells TJ something in one of two ways: a `debug` under `post_tasks` in `prepare_proxmox.yml`, or a task that fails. Never a `debug` inside a role (record 0002).
- A value two roles need lives once, under `proxmox_servers.vars` in `inventory.yml` (record 0003).
- Roles that configure something for a pool come after `import_zfs_pool` in `prepare_proxmox.yml` (record 0004).
- `install_nfs_server` exports `/mnt/DataPool` to the Kubernetes nodes' network only, without `no_root_squash` or `insecure`. Never widen it to `*` (record 0006).
- ansible-lint and Molecule check the playbook from `.github/workflows/ansible.yml`, in the image `compose.yml` pins. Skip no lint rule, and never stub a command or special-case a role for the test: one that can't run in a container is skipped, with its reason in `molecule/default/converge.yml` (record 0005).
- The rest of CI is zimmertr/yggdrasil's `pr-title`, `lint` and `scorecard` modules, pinned by commit SHA with the version beside it. Renovate bumps the pin, and a patch or minor merges itself. The PR title is `type(scope): summary`.

## Issues

File issues with the `create-issue` skill from zimmertr/ai-config. The skill reads the four things below from this section.

- **The reader**: TJ, who runs the server and knows Proxmox and Ansible.
- **The gates**: `PR Title / PR Title`, the five `Lint /` checks, `Ansible / ansible-lint` and `Ansible / molecule` pass; the README stays accurate.
- **The constraints**: never run the playbook or any command against the server without TJ's okay; no secret values in the repo or in logs.
- **The areas**: `ansible` (the playbook, roles, inventory), `ci` (the workflows), `security`.
