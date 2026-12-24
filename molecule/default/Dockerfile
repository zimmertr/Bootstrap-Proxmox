# The Debian release Proxmox VE 9 is built on, with what Ansible needs to manage
# it: Python, and systemd as PID 1, because the roles start and restart units.
# Not the slim image: that one drops /usr/share/doc, and pve-manager fails to
# install without a file it keeps there.
FROM mirror.gcr.io/library/debian:13@sha256:db311a288aef4e4e0a3c2c1de9a948150774c7a16ac449fc117c899faff8902c

RUN apt-get update \
  && apt-get install --yes --no-install-recommends python3 systemd-sysv \
  && rm -rf /var/lib/apt/lists/*

CMD ["/sbin/init"]
