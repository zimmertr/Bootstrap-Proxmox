# The Debian release Proxmox VE 9 is built on, with what Ansible needs to manage
# it: Python, and systemd as PID 1, because the roles start and restart units.
FROM mirror.gcr.io/library/debian:13-slim@sha256:faa19aad47c2bab02ff384beff2e98af8a452d6a089015a639b502e123d48979

RUN apt-get update \
  && apt-get install --yes --no-install-recommends python3 systemd-sysv \
  && rm -rf /var/lib/apt/lists/*

CMD ["/sbin/init"]
