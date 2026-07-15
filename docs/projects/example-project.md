# Project: Proxmox Virtualization Cluster

<!-- Rename this file to match your actual project, e.g. pihole-setup.md -->

## What & Why

<!-- What did you build, and what problem does it solve? -->
Set up a Proxmox VE host to consolidate multiple services (DNS, VPN, media server,
monitoring) that were previously running on separate physical machines, into VMs
and LXC containers on one box. Goal was to reduce power draw and practice
virtualization/orchestration skills used in real IT environments.

## Architecture

<!-- Diagram or simple description of how components connect -->
```
Internet
   │
Router (10.0.0.1)
   │
Proxmox Host (10.0.0.10)
   ├── VM: pfSense (firewall)
   ├── LXC: Pi-hole (DNS)
   ├── LXC: WireGuard (VPN)
   └── VM: Ubuntu Server (Docker host — media, monitoring)
```

## Setup Steps

1. Installed Proxmox VE on bare metal via USB installer
2. Configured networking — bridged `vmbr0` for LAN, isolated VLAN for IoT devices
3. Created LXC containers for lightweight services (Pi-hole, WireGuard)
4. Created a VM for Docker-based services needing more isolation
5. Set up scheduled backups to a separate NAS target

## Problems I Ran Into

<!-- This is the most valuable section — be specific and honest -->
- **Network bridge misconfiguration** caused VMs to lose internet access after
  reboot. Root cause: `vmbr0` wasn't set to auto-start. Fixed by enabling
  `auto vmbr0` in `/etc/network/interfaces`.
- **LXC container clock drift** broke DNS resolution intermittently. Fixed by
  installing `chrony` and syncing to an NTP pool inside each container.

## What I'd Do Differently

<!-- Shows reflection/growth — recruiters like this -->
- Would use Ansible from the start instead of manually configuring each
  container — took 3x longer doing it by hand.
- Would separate management traffic onto its own VLAN from day one instead of
  retrofitting it later.

## Configs

See [configs/](https://github.com/pinerolly/homelab/tree/main/configs) for sanitized config files referenced in this project.
