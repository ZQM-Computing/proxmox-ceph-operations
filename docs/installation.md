# Installation and host prerequisites

## Scope and safety

This repository contains read-only health/report scripts and operational runbooks. It is not a Proxmox or Ceph installer. Do not run installation, upgrade, OSD replacement, storage mutation, or cluster configuration steps from this guide. The runbooks that change cluster/storage state require separate explicit approval, preflight, and recovery review.

## Required tools

Run scripts only on an already provisioned, authorized Proxmox VE/Ceph node with the matching vendor CLI tools installed:

- Bash.
- `ceph` CLI for `scripts/ceph_health_check.sh`.
- Proxmox VE tools `pvecm`, `qm`, `pct`, and `pvesm` for `scripts/pve_node_report.sh`.
- A directory of existing vzdump archives for `scripts/backup_freshness.sh`.

Proxmox VE includes its supported command-line tools in the installed platform. Follow the official [Proxmox VE documentation](https://pve.proxmox.com/pve-docs/) for the exact installed release. Use Ceph CLI tooling supplied by the matching Proxmox/Ceph integration; do not install an arbitrary Ceph client over the host's managed packages.

Verify tool availability without changing cluster state:

```bash
bash --version
ceph --version
pvecm --version
qm help
pct help
pvesm help
```

Some commands may require root or cluster permissions to return useful data; do not elevate automatically. Run with the least privilege that supports the read-only report.

## Read-only scripts

```bash
bash scripts/ceph_health_check.sh
bash scripts/pve_node_report.sh
bash scripts/backup_freshness.sh /path/to/backup/directory
```

The backup script reads the supplied directory; it does not query PBS APIs or reconcile missing guests. Review script source and output before use.

**Status: prerequisites and read-only checks documented; this guide does not install or modify Proxmox/Ceph hosts.**
