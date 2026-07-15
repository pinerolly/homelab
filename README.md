# 🏠 My Homelab

Documentation of my home lab / local network — projects, configs, and architecture.
This repo exists to track what I've built, how it works, and what I learned doing it.

## 📡 Overview

<!-- 2-3 sentences: what is this lab for? Learning? Self-hosting? Career prep? -->
This is my personal homelab where I experiment with self-hosted services, networking,
virtualization, and automation. I use it to build hands-on experience with the same
tools and concepts used in production environments.

## 🖥️ Hardware

| Device | Role | Specs |
|---|---|---|
| e.g. Dell OptiPlex 7040 | Proxmox host | i5-6500, 32GB RAM, 512GB SSD |
| e.g. Raspberry Pi 4 | Pi-hole / DNS | 4GB RAM |
| e.g. TP-Link ER605 | Router | — |

## 🗺️ Network Diagram

<!-- Drop an image here once you export one from Excalidraw / draw.io -->
![Network Diagram](docs/diagrams/network-overview.png)

## 🧩 Projects

| Project | Description | Status |
|---|---|---|
| [Proxmox Cluster](docs/projects/example-project.md) | Virtualization host running multiple VMs/LXCs | ✅ Done |
| [Tailscale + Home Assistant Remote Access](docs/projects/tailscale-home-assistant-remote-access.md) | Private remote access to Home Assistant through Tailscale with proxy and route advertisement setup | ✅ Done |
| Pi-hole DNS | Network-wide ad blocking + local DNS | ✅ Done |
| WireGuard VPN | Remote access into the homelab | 🚧 In progress |

> Each project has its own writeup in `docs/projects/` — architecture, setup steps,
> problems hit, and what I'd change next time.

## 📚 Docs Index

- [Architecture](docs/architecture.md) — how everything fits together
- [Troubleshooting Log](docs/troubleshooting.md) — real problems + real fixes
- `configs/` — sanitized config files (no real IPs, passwords, or keys)

## Contact

If you want to ask about this homelab setup, email me at [pinerolly05@gmail.com](mailto:pinerolly05@gmail.com).

## 🔒 A note on security

All configs in this repo are sanitized — real IPs, domains, and credentials are
replaced with placeholders (`10.0.X.X`, `yourdomain.local`, etc.) before committing.

## 🛠️ Tools Used

<!-- List the tech stack, e.g.: -->
- Proxmox VE
- Docker / Docker Compose
- Pi-hole
- WireGuard
- pfSense / OPNsense
- Ansible

---
*Built and documented by [Your Name]. Feel free to open an issue if you spot something
wrong or want to ask how something was set up.*
