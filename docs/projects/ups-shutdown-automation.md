# Project: UPS Shutdown Automation

## What & Why

This project documents the CyberPower PR1500LCDRT2U UPS integration on the Proxmox host at `192.168.1.40` and the Synology NAS client at `192.168.1.6`.

The goal was to make Proxmox act as the NUT server, expose only the LAN-facing UPS service, and automatically shut down the Synology NAS before the host powers off during a critical battery event.

## Architecture

```mermaid
flowchart LR
    UPS[CyberPower PR1500LCDRT2U]
    PVE[Proxmox host\n192.168.1.40]
    NUT[NUT server + upsmon]
    NAS[Synology NAS\n192.168.1.6]
    GUESTS[Proxmox guests\nCTs and VMs]

    UPS -->|USB HID| PVE
    PVE --> NUT
    NUT -->|UPS status| NAS
    NUT -->|reverse shutdown order| GUESTS
```

## What Was Set Up

1. Installed NUT packages on the Proxmox host.
2. Configured the host as a NUT server and monitor.
3. Bound the server to the Proxmox LAN IP only.
4. Added a udev rule so the USB HID device could be accessed by the NUT driver.
5. Verified the UPS through `upsc`.
6. Prepared the Synology NAS to use the Proxmox host as its UPS server.

## Important Commands

```bash
apt-get update
apt-get install -y nut

lsusb
nut-scanner -U

systemctl restart nut-driver@cyberpower.service
systemctl restart nut-server.service
systemctl restart nut-monitor.service

udevadm control --reload-rules
udevadm trigger --subsystem-match=usb --action=change
udevadm trigger --subsystem-match=hidraw --action=change

upsc cyberpower@localhost
upsc cyberpower@192.168.1.40
```

## Important Config Changes

### NUT server and monitor

```conf
# /etc/nut/nut.conf
MODE=netserver

# /etc/nut/upsd.conf
LISTEN 192.168.1.40 3493

# /etc/nut/upsmon.conf
MONITOR cyberpower@192.168.1.40 1 monuser secret primary
NOTIFYCMD /usr/local/sbin/nut-synology-shutdown
NOTIFYFLAG LOWBATT EXEC
NOTIFYFLAG FSD EXEC
NOTIFYFLAG ONLINE EXEC
```

### UPS definition

```conf
# /etc/nut/ups.conf
[cyberpower]
  driver = usbhid-ups
  port = auto
  desc = "CyberPower PR1500LCDRT2U"
```

### Udev access rule

The UPS was detected as vendor `0764` and product `0601`. The USB bus node alone was not enough for the driver, so the hidraw node also needed access.

```udev
# /etc/udev/rules.d/61-nut-cyberpower-hidraw.rules
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="0764", ATTRS{idProduct}=="0601", GROUP="nut", MODE="0660"
```

## About the Driver Fix

The USB device was visible, but `usbhid-ups` would not connect until the hidraw node was also accessible. After the udev rule was applied and both USB and hidraw subsystems were retriggered, the driver connected successfully and `upsd` began serving live data.

## Shutdown Flow

1. `upsmon` watches the UPS state on the Proxmox host.
2. If the UPS reaches `LOWBATT` or `FSD`, the notify command runs `/usr/local/sbin/nut-synology-shutdown`.
3. The hook uses SSH key-based access as `pinerolly05` on `192.168.1.6`.
4. The Synology account must have passwordless sudo for the shutdown command.
5. A lock file at `/run/nut/nut-synology-shutdown.sent` prevents repeated shutdown calls during the same outage.
6. When power returns and `ONLINE` fires, the lock file is cleared so the next outage can trigger again.

## Synology Requirements

```sudoers
pinerolly05 ALL=(root) NOPASSWD: /usr/syno/sbin/synopoweroff, /sbin/poweroff, /sbin/shutdown
```

## Proxmox Guest Order

Guest startup is configured so higher-level services come up after the base layer, and shutdown happens in reverse order during host power-off.

### Applied Startup Policy

```bash
pct set 102 -startup 'order=1,up=20,down=60'
pct set 105 -startup 'order=2,up=20,down=60'
pct set 500 -startup 'order=3,up=20,down=60'
qm set 106 -startup 'order=4,up=20,down=60'
qm set 104 -startup 'order=5,up=20,down=60'
pct set 303 -startup 'order=6,up=20,down=60'
pct set 100 -startup 'order=8,up=20,down=60'
qm set 101 -startup 'order=9,up=20,down=60'
```

### Resulting Order

1. CT 102 - Tailscale-lxc
2. CT 105 - adguardDNS
3. CT 500 - npm-lxc
4. VM 106 - SwagProxy-Docker
5. VM 104 - DockerVM
6. CT 303 - MosquitoBroker
7. CT 100 - trilium-studio
8. VM 101 - HomeAssistantVM

## Verification

The important checks were:

```bash
upsc cyberpower@localhost
upsc cyberpower@192.168.1.40
sudo -u nut ssh -i /etc/nut/keys/id_proxmox_nas -o BatchMode=yes -o IdentitiesOnly=yes -l pinerolly05 192.168.1.6 'sudo -n -l'
rm -f /run/nut/nut-synology-shutdown.sent
sudo -u nut env NOTIFYTYPE=LOWBATT DRY_RUN=1 /usr/local/sbin/nut-synology-shutdown
```

Expected dry-run result: `dry-run-ok`.

## Notes

This is the exact control chain used in the lab: NUT runs on Proxmox, `upsmon` triggers the shutdown hook on critical events, the hook shuts down the Synology NAS first, and Proxmox then handles the local host and guests in reverse startup order.