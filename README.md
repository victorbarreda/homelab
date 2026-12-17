# Homelab

A home server built on a repurposed office PC, running Proxmox VE. I use it to learn virtualisation, networking and Linux administration with services that are actually used at home.

![Proxmox VE](https://img.shields.io/badge/Proxmox_VE-9.3-E57000?logo=proxmox&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-13-A81D33?logo=debian&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-VPN-242424?logo=tailscale&logoColor=white)
![AdGuard Home](https://img.shields.io/badge/AdGuard_Home-DNS-68BC71?logo=adguard&logoColor=white)

**Author:** Víctor Barreda, second-year student of ASIXc (network systems administration, cybersecurity track) at Institut Tecnològic Barcelona

## At a glance

| Area | What I used |
|---|---|
| Virtualisation | Proxmox VE, unprivileged LXC containers |
| Linux | Debian 13, systemd, cron, tmux |
| Networking | Static addressing, DNS, VPN, subnet routing, double NAT, CGNAT |
| Services | AdGuard Home, Tailscale, Minecraft Java server with Forge |
| Security | Two-factor authentication, VPN access, least privilege |

## Architecture

```mermaid
flowchart TD
    I[Internet] --> R[ISP router]
    R --> PC[Main PC]
    R --> M[Mesh Wi-Fi in access point mode]
    M --> P[Proxmox VE host]
    P --> A[LXC 100: AdGuard Home]
    P --> G[LXC 101: Minecraft server]
    V[My devices away from home] -. Tailscale VPN .-> P
```

| Host | Role | Address | Resources |
|---|---|---|---|
| `pve` | Hypervisor and VPN subnet router | `192.168.1.10` | i5-7400, 16 GB RAM, 2 TB disk |
| `adguard` | DNS filtering | `192.168.1.11` | 1 core, 512 MB RAM, 8 GB disk |
| `minecraft` | Game server | `192.168.1.12` | 4 cores, 8 GB RAM, 20 GB disk |

## Problems I solved

| Problem | Root cause |
|---|---|
| The server could not reach the router | The mesh Wi-Fi was routing its own subnet (double NAT) |
| Port forwarding was not an option | The ISP appears to use CGNAT |
| Proxmox reported no KVM support | Intel VT-x was disabled in the BIOS |
| The wake-up alarm would fire an hour late | The hardware clock was stored in UTC |

The full diagnosis of each one is in [Troubleshooting](docs/troubleshooting.md).

## Documentation

- [Hardware and installation](docs/installation.md)
- [Networking and remote access](docs/networking.md)
- [Services](docs/services.md)
- [Automation](docs/automation.md)
- [Security](docs/security.md)
- [Troubleshooting](docs/troubleshooting.md)

## Repository layout

```text
homelab/
├── README.md
├── configs/
│   ├── cron/nightly-shutdown
│   ├── minecraft/server.properties.example
│   └── systemd/minecraft.service
└── docs/
```

## Roadmap

- [ ] Scheduled container backups, with a copy outside the server
- [ ] Minecraft mods, with performance measured before and after
- [ ] M.2 SSD for the system and the containers
- [ ] Monitoring and alerts
- [ ] Second node and a Proxmox cluster
