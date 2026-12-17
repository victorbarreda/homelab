# Hardware and installation

## Hardware

| Component | Detail |
|---|---|
| Machine | Lenovo ThinkCentre M710s SFF |
| CPU | Intel Core i5-7400, 4 cores |
| Memory | 16 GB DDR4 |
| Disk | Seagate BarraCuda 2 TB |

## Testing before installing

The CPU socket had a slightly bent pin, which can cause missing memory or random errors. Before installing anything I:

1. Checked in the BIOS that all 16 GB, the CPU and the disk were detected.
2. Ran Memtest86+ for more than two full passes, with no errors.

## Installing Proxmox VE

1. Verified the SHA-256 checksum of the ISO against the published value:

   ```powershell
   Get-FileHash .\proxmox-ve_9.3-1.iso
   ```

2. Wrote it to a USB drive with Rufus, in DD mode.
3. Enabled Intel VT-x in the BIOS.
4. Installed on the 2 TB disk with ext4 and a static address.

## After installing

Without a subscription, the enterprise repositories are not available. I disabled them, added the `no-subscription` repository and updated the system:

```bash
apt update
apt full-upgrade
```
