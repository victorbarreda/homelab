# Troubleshooting

## The server could not reach the router

**Symptom.** After installing Proxmox, the web interface did not load. From the server, `ping 192.168.1.1` returned `Destination Host Unreachable`.

**Diagnosis.**

1. `ip a` showed the network card `UP` and the right address on the bridge, so the cable and the configuration were fine.
2. The server was connected to a mesh Wi-Fi node, while my PC was connected to the router.
3. A phone on the mesh Wi-Fi had an address in `192.168.68.0/24`, not in `192.168.1.0/24`.

**Cause.** The mesh system was in router mode, with its own subnet behind the ISP router (double NAT).

**Fix.** I switched the mesh system to access point mode. Every device is now in the same network.

## Port forwarding was not an option

**Symptom.** I wanted to reach home with WireGuard and needed to know if the router had a public address.

**Diagnosis.** `tracert -d -h 3 8.8.8.8` showed private addresses (`10.x` and `172.16.x`) right after my router.

**Cause.** This points to CGNAT, where several customers share one public address.

**Fix.** I used Tailscale, which does not need open ports.

## Proxmox reported no KVM support

**Symptom.** The installer warned: `No support for hardware-accelerated KVM virtualization detected`.

**Cause.** The CPU supports it, but Intel VT-x was disabled in the BIOS.

**Fix.** I enabled it in the BIOS and restarted the installation.

## The wake-up alarm would fire an hour late

**Symptom.** The BIOS alarm was set to 09:00, but `timedatectl` showed `RTC in local TZ: no`.

**Cause.** Linux stores the hardware clock in UTC by default, and the BIOS alarm uses that clock. In winter, 09:00 UTC is 10:00 in Spain.

**Fix.** I stored the hardware clock in local time:

```bash
timedatectl set-local-rtc 1
```

This is not the usual recommendation, because daylight saving changes are harder to handle. Here it is acceptable, since the BIOS alarm is what matters.

## The Minecraft service failed with status 217/USER

**Symptom.** `systemctl status minecraft` showed `Failed to determine user credentials`.

**Cause.** I had created the service on the Proxmox host, not in the container, and the `minecraft` user only exists in the container.

**Fix.** I removed it from the host and created it in the container, which I entered with:

```bash
pct enter 101
```

**Lesson.** Check the prompt before running a command: `root@pve` is the host and `root@minecraft` is the container.
