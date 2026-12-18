# media-stack

Jellyfin, Sonarr, Radarr, Prowlarr and Byparr run with Podman Compose.
qBittorrent is a Flatpak on the host.

## Setup

Create `.env` next to `compose.yaml`:

```bash
TZ=America/Sao_Paulo
HOST_IP=192.168.7.11
MEDIA_ROOT=/path/to/media
CONFIG_ROOT=/path/to/media-stack/config
UI_BIND=0.0.0.0
BYPARR_BIND=127.0.0.1
JELLYFIN_PORT=8096
BROWSER_LOCALE=pt-BR
BROWSER_TIMEZONE=America/Sao_Paulo
```

`HOST_IP` is the host's LAN address. Containers use it to reach qBittorrent
through `host.containers.internal` (mapped via `extra_hosts`) and as the
AdGuard upstream DNS server. Explicit DNS is required because rootless
Podman's `aardvark-dns` cannot forward to the host's `127.0.0.53`
systemd-resolved stub; `1.1.1.1` is the fallback.

Start the stack:

```bash
podman-compose up -d
```

## Access

On the host:

- Jellyfin: http://localhost:8096
- Sonarr: http://localhost:8989
- Radarr: http://localhost:7878
- Prowlarr: http://localhost:9696
- Byparr: http://localhost:8191/docs
- qBittorrent: http://localhost:8080

With `UI_BIND=0.0.0.0`, Jellyfin, Sonarr, Radarr, Prowlarr and qBittorrent are
reachable from the LAN at `http://<HOST_IP>:<port>`. Set `UI_BIND=127.0.0.1`
to keep them local. Byparr stays on loopback via `BYPARR_BIND`; it has no
authentication.

UFW is active with a default-deny incoming policy. Allow the LAN subnet to
reach the exposed ports (Jellyfin 8096/udp 7359 and DNS 53 are already allowed):

```bash
sudo ufw allow from 192.168.7.0/24 to any port 8080 proto tcp   # qBittorrent
sudo ufw allow from 192.168.7.0/24 to any port 8989 proto tcp   # Sonarr
sudo ufw allow from 192.168.7.0/24 to any port 7878 proto tcp   # Radarr
sudo ufw allow from 192.168.7.0/24 to any port 9696 proto tcp   # Prowlarr
```

## Container addresses

Use service names, not `localhost`:

- Prowlarr to Sonarr: `http://sonarr:8989`
- Prowlarr to Radarr: `http://radarr:7878`
- Prowlarr to Byparr: `http://byparr:8191`
- Sonarr/Radarr to qBittorrent: `host.containers.internal:8080`
