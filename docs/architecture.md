# Architecture

High-level overview of how everything in the homelab fits together.

## Network Layout

| Segment | VLAN | Purpose |
|---|---|---|
| Management | 10 | Access to Proxmox, switches, router admin |
| Servers | 20 | VMs / LXCs running services |
| IoT | 30 | Smart home devices, isolated from main LAN |
| Guest | 40 | Guest wifi, no access to internal network |

## Core Services

| Service | Host | Purpose |
|---|---|---|
| Proxmox | bare metal | Hypervisor for all VMs/LXCs |
| Pi-hole | LXC | Network-wide DNS + ad blocking |
| WireGuard | LXC | Remote VPN access into the lab |
| pfSense/OPNsense | VM | Firewall / routing |

## Diagram

```mermaid
flowchart LR
	Internet[Internet]
	Router[Router / Firewall]
	Proxmox[Proxmox Host]
	PiHole[Pi-hole LXC]
	WireGuard[WireGuard LXC]
	Services[Service VMs and LXCs]
	IoT[IoT VLAN]
	Guest[Guest VLAN]

	Internet --> Router
	Router --> Proxmox
	Proxmox --> PiHole
	Proxmox --> WireGuard
	Proxmox --> Services
	Router --> IoT
	Router --> Guest
```

For exported PNG/SVG diagrams, see [Diagrams](diagrams/README.md).

<!-- Update this section as your lab grows -->
