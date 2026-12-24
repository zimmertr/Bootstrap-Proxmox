# 0002. Whatever a run has to tell TJ is printed at its end, or fails the run

- Status: Accepted
- Date: 2026-12-23
- Decider: TJ, 2026-12-23: "All print statements from Ansible must be returned at the end, so I see them, or otherwise exit the playbook. I will never review the entire play STDOUT in entirety after running it."
- Issues and PRs: #76, #78
- Cited in code as: record 0002, in `prepare_proxmox.yml`
- Guide: [`CLAUDE.md`](../../CLAUDE.md), Rules, "A run tells TJ something in one of two ways"

## Context

A run of the playbook prints a few hundred lines, and TJ reads the recap at the bottom. A message printed from inside a role scrolls past with everything else, so a notice that a reboot is pending, or that a patch stopped fitting, would go unread.

## Decision

- A message that TJ should read and that does not stop the run is a `debug` task under `post_tasks` in `prepare_proxmox.yml`. Those run after every role and handler, so they sit just above the recap. Each is tagged `always`, so a run limited to one role prints them too.
- A role that finds something wrong enough to stop does so with a task that fails, such as the `assert` in `configure_zed`.
- No role prints with `debug`. A role that has something to report registers a result, and a `post_tasks` entry reads it.

## Evidence

- 2026-12-23, the first version of the reboot notice sat in `install_base_packages`, in the middle of the output. TJ asked for it at the end, and #70 moved it to `post_tasks`.
- 2026-12-23, in a `debian:trixie` container: with the popup's code rewritten, the run printed the popup warning as its last task before the recap, and with the patch in place it printed nothing.

## Alternatives rejected

- A `debug` where the problem is found: it is the simplest to write, and nobody reads it.
- Failing the run for everything: a cosmetic problem, such as the subscription popup coming back, would stop every role after the first.
- A callback plugin that collects warnings: more to maintain than two `post_tasks` entries.

## Consequences

Nothing enforces this but review. When a role fails, `post_tasks` do not run, so a pending notice is not printed on that run; the failure is what TJ sees. A registered result is undefined when `--tags` skipped its role, so each `post_tasks` entry has to allow for that.
