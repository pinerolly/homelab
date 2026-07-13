# Troubleshooting Log

Real problems hit in the homelab and how they were fixed. Keep entries short and
specific — this is one of the most credible parts of the whole repo.

## Template for a new entry

```
### [Date] — Short description of the problem

**Symptom:** What you observed
**Cause:** Root cause once found
**Fix:** What you actually did
**Notes:** Anything you'd flag for next time
```

## Example Entry

### 2026-06-02 — VMs lost internet access after Proxmox host reboot

**Symptom:** All VMs on `vmbr0` had no internet after a host reboot, LAN access
still worked.
**Cause:** `vmbr0` was not set to auto-start in `/etc/network/interfaces`.
**Fix:** Added `auto vmbr0` above the bridge config block, restarted networking.
**Notes:** Should have caught this at initial setup — always verify auto-start on
bridges before considering a network config "done."
