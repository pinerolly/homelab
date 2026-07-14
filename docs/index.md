# 🏠 My Homelab

Documentation of my home lab / local network — projects, configs, and architecture.

This site tracks what I've built, how it works, and what I learned doing it.

## Overview

<!-- 2-3 sentences: what is this lab for? -->
This is my personal homelab where I experiment with self-hosted services, networking,
virtualization, and automation. I use it to build hands-on experience with the same
tools and concepts used in production environments.

Recent documented work includes NUT-based UPS monitoring on Proxmox, Synology remote shutdown automation, and explicit guest startup/shutdown ordering so the host powers down in a predictable sequence.

## Hardware

| Device | Role | Specs |
|---|---|---|
| e.g. Dell OptiPlex 7040 | Proxmox host | i5-6500, 32GB RAM, 512GB SSD |
| e.g. Raspberry Pi 4 | Pi-hole / DNS | 4GB RAM |
| e.g. TP-Link ER605 | Router | — |

## Start here

- [Architecture](architecture.md) — how everything fits together
- [Projects](projects/index.md) — individual writeups per project
- [Troubleshooting Log](troubleshooting.md) — real problems + real fixes

## Recent Project

- [UPS Shutdown Automation](projects/ups-shutdown-automation.md) — Proxmox NUT server with Synology shutdown hook and ordered guest shutdown behavior

## Contact

If you want to ask about this homelab setup, email me at [pinerolly05@gmail.com](mailto:pinerolly05@gmail.com).

!!! note "Security"
    All configs shown in this site are sanitized — real IPs, domains, and
    credentials are replaced with placeholders before anything is committed.
