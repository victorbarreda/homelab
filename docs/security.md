# Security

## Measures in place

- **Two-factor authentication:** the Proxmox administrator account requires a TOTP code.
- **No open ports:** nothing is forwarded on the router.
- **Minimal routes:** the VPN exposes two addresses, not the whole home network.
- **Unprivileged containers:** root inside a container is not root on the host.
- **Dedicated user:** the game server does not run as root.
- **Allowlist:** only listed players can join the game server.
- **Remote console disabled:** RCON is off.

## Known gaps

- There are no automatic backups yet. This is the next item on the roadmap.
- All data is on a single disk.
- Daily administration still uses `root`. The plan is a separate account with fewer permissions.

## What is not in this repository

Passwords, keys, public addresses, VPN network names and the real allowlist are left out on purpose.
