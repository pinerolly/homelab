# Project: Tailscale + Home Assistant Remote Access

## What and Why

This project documents how I connected Home Assistant to Tailscale for secure remote access without exposing Home Assistant directly to the public internet.

Goals:

1. Access Home Assistant from anywhere through my private Tailscale network.
2. Configure proxy settings correctly so Home Assistant works behind Tailscale.
3. Optionally advertise routes and exit-node capabilities for trusted devices.

## Architecture

```mermaid
flowchart LR
    U[Remote User Device] -->|Tailscale| TS[Tailscale Network]
    TS --> HA[Home Assistant Host]
    HA --> LAN[Local LAN Devices]
```

## Prerequisites

1. Home Assistant instance running and accessible locally.
2. Tailscale account ready.
3. Access to Home Assistant add-ons/apps and configuration editor.

## What Was Set Up

1. Installed the Tailscale app/plugin in Home Assistant.
2. Installed File Editor app/plugin to manage configuration files.
3. Started required services.
4. Logged in to Tailscale and attached the Home Assistant machine.
5. Opened the Tailscale Web UI from Home Assistant.
6. Updated Home Assistant proxy settings.
7. Restarted Home Assistant.
8. Applied advanced Tailscale options for route advertisement.
9. Verified logs and tested remote access.

## Important Home Assistant Config

```yaml
http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 127.0.0.1
```

## Tailscale Notes

1. Exit node can be enabled if you want traffic tunneled through this machine.
2. DNS settings should be reviewed in the Tailscale admin console.
3. Route advertisement allows trusted Tailscale peers to reach local LAN resources.

## Verification Checklist

1. Tailscale status shows the device connected.
2. Home Assistant restarts successfully after config change.
3. Tailscale logs show normal startup without auth errors.
4. Access URL from Tailscale opens Home Assistant remotely.
5. Authorized devices can reach expected local services, if route advertisement is enabled.

## Security Notes

1. Only allow trusted users and devices into the Tailscale network.
2. Keep Home Assistant and Tailscale updated.
3. Do not publish internal IPs, tokens, or credentials in public docs.

## Result

Remote access to Home Assistant now works through Tailscale with a private-network approach, plus optional LAN reachability for approved devices.

## Next Improvements

1. Add sanitized screenshots to this page for each major step.
2. Add a troubleshooting section for login and proxy errors.
3. Add rollback steps for quick recovery if connectivity breaks.
