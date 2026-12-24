# Development

Two checks run on every pull request, both from `.github/workflows/ansible.yml`. You can run the same two on your own machine. They need Docker and nothing else, because both run in the image that `compose.yml` pins.

## Linting the Playbook

```sh
docker compose run --rm -T ansible-lint
```

No rule is skipped, so a finding is something to fix.

## Running the Roles

```sh
docker compose run --rm -T molecule
```

This starts a Debian 13 container running systemd, runs `prepare_proxmox.yml` against it, and then runs it again. It fails if a task fails, if a task notifies a handler that does not exist, or if the second run changes anything. It never connects to the real server: the container and its placeholder values are all in `molecule/default/`.

The `molecule` service is privileged, because it starts the Debian container inside itself with podman. Everything it made is removed when it exits.

To look around inside the Debian container after a run, open a shell in the tool image and run the steps yourself:

```sh
docker compose run --rm molecule bash
molecule converge
podman exec -it proxmox bash
```

## Adding a Role

A new role is tested as soon as it is in `prepare_proxmox.yml`. If it needs something a container can't have, add its tag to `skip-tags` in `molecule/default/molecule.yml` and its reason to `molecule/default/converge.yml`. Never add a stub or a test-only branch to get a role through.
