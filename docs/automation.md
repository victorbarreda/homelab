# Automation

The server makes some noise at night, so it follows a schedule.

| Event | When | How |
|---|---|---|
| Shutdown | 22:30, Monday to Thursday | [cron job](../configs/cron/nightly-shutdown) on the host |
| Power on | 09:00, Monday to Friday | BIOS alarm |
| Power on after an outage | When power returns | BIOS option `After Power Loss` |
| Start the containers | When the host boots | Proxmox option `Start at boot` |
| Start Minecraft | When its container boots | systemd |

On Friday, Saturday and Sunday the server stays on overnight.

## Tests

- **Power loss:** I shut the host down cleanly, unplugged it and plugged it back in. It started on its own, with no monitor or keyboard connected.
- **Minecraft:** I rebooted the container, and the server came back without any manual step.
