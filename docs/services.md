# Services

Each service runs in its own unprivileged Debian 13 LXC container. Containers share the host kernel, so they use far less memory than full virtual machines, which matters on a 16 GB host.

## AdGuard Home

Blocks ads and trackers at DNS level.

To check that it is filtering, query a known ad domain. A blocked domain resolves to `0.0.0.0`:

```powershell
nslookup doubleclick.net 192.168.1.11
```

DNS filtering cannot block ads served from the same domain as the content, such as those on YouTube.

## Minecraft server

| Setting | Value |
|---|---|
| Version | Minecraft Java 1.18.2 |
| Mod loader | Forge 40.3.0 |
| Runtime | Java 17 (Eclipse Temurin) |
| Heap | 6 GB, inside an 8 GB container |

It runs as a dedicated `minecraft` user with no admin rights, managed by systemd: [minecraft.service](../configs/systemd/minecraft.service).

The server needs an interactive console, so the service starts it inside a tmux session:

```bash
su - minecraft
tmux attach -t mc
```

To leave the console without stopping the server, press `Ctrl+B` and then `D`.

When the service stops, it sends the `stop` command and waits, so the world is saved first.

The main settings are in [server.properties.example](../configs/minecraft/server.properties.example). View and simulation distance are reduced because Minecraft depends mostly on single-core performance.
