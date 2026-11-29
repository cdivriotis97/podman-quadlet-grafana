# Grafana with Podman Quadlet

Ansible role that runs Grafana as a **rootless** Podman container managed by systemd, through a
[Quadlet](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html) `.container` unit.

Write-up: https://wiki.cdivriotis97.eu/guides/linux/podman-quadlet/

## What it does

- installs Podman and enables **lingering** (the service starts at boot, even without a login);
- writes `~/.config/containers/systemd/grafana.container` and starts `grafana.service`;
- keeps the data in `~/data/grafana` (kept by the cleanup, on purpose);
- enables `podman-auto-update.timer`: new images are pulled daily, with automatic rollback if the container fails to start;
- opens port 3000/tcp in firewalld, if firewalld is running.

## Usage

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook grafana.yaml --ask-become-pass                   # deploy, then open http://<host>:3000
ansible-playbook grafana.yaml --tags cleanup --ask-become-pass    # remove (data is kept)
```

**Admin password**: by default Grafana starts with `admin` / `admin` and asks for a new password at the first login. To set it up front (stored as a Podman secret, never written to a file):

```bash
ansible-playbook grafana.yaml --ask-become-pass -e grafana_admin_password='...'
```

Settings (image tag, port, data path, timezone...) are in `roles/grafana/defaults/main.yaml`,
and can be overridden with `-e`, e.g. `-e grafana_port=8080`.

## Day-to-day

```bash
systemctl --user status grafana        # state
journalctl --user -u grafana -f        # logs
podman auto-update --dry-run        # is a newer image available?
/usr/libexec/podman/quadlet -dryrun -user   # check the generated unit
```

## License

[GPL-2.0](https://opensource.org/license/GPL-2.0)
