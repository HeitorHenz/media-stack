# media-stack

Jellyfin, Sonarr, Radarr, Prowlarr and Byparr run with Podman Compose.
qBittorrent is a Flatpak on the host.

## Setup

Create `.env` next to `compose.yaml`:

```bash
TZ=America/Sao_Paulo
HOST_IP=192.168.1.10
MEDIA_ROOT=/path/to/media
CONFIG_ROOT=/path/to/media-stack/config
UI_BIND=127.0.0.1
JELLYFIN_PORT=8096
BROWSER_LOCALE=pt-BR
BROWSER_TIMEZONE=America/Sao_Paulo
```

`HOST_IP` is the host's LAN address. Containers use it to reach qBittorrent
through `host.containers.internal`.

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

Only Jellyfin and qBittorrent are exposed to the LAN. Set `UI_BIND=0.0.0.0` to
expose the others. Keep Byparr local; it has no authentication.

## Container addresses

Use service names, not `localhost`:

- Prowlarr to Sonarr: `http://sonarr:8989`
- Prowlarr to Radarr: `http://radarr:7878`
- Prowlarr to Byparr: `http://byparr:8191`
- Sonarr/Radarr to qBittorrent: `host.containers.internal:8080`
