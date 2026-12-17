# Networking and remote access

## One flat network

The ISP router handles DHCP and routing. The mesh Wi-Fi works only as an access point, so every device is in `192.168.1.0/24`. The server and the containers use static addresses.

## Remote access with Tailscale

The ISP appears to use CGNAT, so a self-hosted WireGuard server would not be reachable over IPv4. Tailscale is built on WireGuard and works without opening ports.

The Proxmox host acts as a subnet router. It advertises two single addresses, not the whole home network:

```bash
echo "net.ipv4.ip_forward = 1" > /etc/sysctl.d/99-tailscale.conf
sysctl -p /etc/sysctl.d/99-tailscale.conf
tailscale set --advertise-routes=192.168.1.11/32,192.168.1.12/32
```

`--advertise-routes` replaces the previous list, so every route has to be included each time.

The host keeps its own DNS settings, so it does not depend on a container that runs on itself:

```bash
tailscale set --accept-dns=false
```

## DNS

| Device | How it uses AdGuard Home |
|---|---|
| Main PC | Static DNS server |
| Phone | Through Tailscale, at home and away |

Cloudflare (`1.1.1.1`) is the secondary DNS server. The trade-off is deliberate: some ads may get through, but the devices keep working when the server is off.
