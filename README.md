# Jellyfin Stack

Opinionated macOS Docker media stack for Jellyfin, Sonarr, Radarr, Prowlarr, qBittorrent, and Gluetun VPN.

## Overview

This repository defines a self-hosted media automation stack using `docker compose`.

Key goals:
- Keep media traffic private by routing torrents through a VPN container (`gluetun`)
- Automate TV and movie downloads with Sonarr and Radarr
- Aggregate indexers with Prowlarr
- Serve media with Jellyfin
- Use bind-mounted config and media folders for persistence

## Services

- `gluetun`: VPN gateway and network namespace provider
- `qbittorrent`: torrent client running inside the Gluetun network namespace
- `prowlarr`: indexer manager and torrent aggregator
- `sonarr`: TV automation and download management
- `radarr`: movie automation and download management
- `jellyfin`: media server for playback and library management

## Architecture

- All services share the `jellyfin-net` user-defined Docker network except `qbittorrent`.
- `qbittorrent` uses `network_mode: service:gluetun`, so all torrent traffic is forced through the VPN container.
- `prowlarr`, `sonarr`, `radarr`, and `jellyfin` communicate over the Docker bridge network.
- Media and downloads are mounted as host directories to avoid duplication and preserve files between restarts.

## Prerequisites

- Docker Desktop for macOS installed and running
- VPN subscription with WireGuard or OpenVPN support
- Local folders for media and downloads

## Quick start

1. Copy the example environment file:

```bash
cp .env.example .env
```

2. Edit `.env` and set values for:
- `MEDIA_DIR`
- `DOWNLOADS_DIR`
- `CONFIG_DIR` (default: `./config`)
- `PUID` / `PGID`
- `TZ`
- VPN credentials for your provider

3. Create host directories:

```bash
mkdir -p "$MEDIA_DIR" "$DOWNLOADS_DIR"
```

4. Launch the stack:

```bash
docker compose up -d
```

5. Confirm the VPN is healthy before relying on torrent traffic.

## Service URLs

- Jellyfin: `http://localhost:8096`
- Sonarr: `http://localhost:8989`
- Radarr: `http://localhost:7878`
- Prowlarr: `http://localhost:9696`
- qBittorrent: `http://localhost:8080`

## Environment configuration

The `.env.example` file includes the variables used by `docker-compose.yml`.

Important variables:

- `MEDIA_DIR`: host path for media library
- `DOWNLOADS_DIR`: host path for completed downloads
- `CONFIG_DIR`: host path for application config
- `PUID`, `PGID`: macOS UID/GID for volume permissions
- `TZ`: timezone
- `VPN_SERVICE_PROVIDER`, `VPN_TYPE`: provider and protocol for Gluetun
- `WIREGUARD_PRIVATE_KEY`, `WIREGUARD_ADDRESSES`: WireGuard values
- `OPENVPN_USER`, `OPENVPN_PASSWORD`: OpenVPN credentials
- `SERVER_COUNTRIES`: optional VPN server country selection

## Notes

- The stack is optimized for macOS. VideoToolBox hardware transcoding is available without explicit GPU passthrough on Docker Desktop.
- `qBittorrent` is intentionally isolated from the regular Docker network and does not expose its internal network directly.
- Prowlarr, Sonarr, and Radarr should use Docker service hostnames for internal communication when configured inside the same network.

## Common commands

```bash
# Start containers
 docker compose up -d

# Stop and remove containers
 docker compose down

# View logs for a service
 docker compose logs -f sonarr

# Pull latest images and restart
 docker compose pull && docker compose up -d
```

## Recommended next steps

- Change the default qBittorrent Web UI password
- Add indexers in Prowlarr
- Configure qBittorrent as the download client in Sonarr and Radarr
- Add Jellyfin libraries using `/media` paths mapped from your host

## Troubleshooting

- If qBittorrent fails, verify `gluetun` is healthy and VPN credentials are correct.
- If permission errors occur, confirm `PUID`/`PGID` match your macOS user account.
- If containers cannot reach each other, ensure the `jellyfin-net` network is active and services use the correct internal hostnames.

## Documentation

See `docs/setup.md` for a more detailed setup guide, VPN options, and useful troubleshooting tips.

## License

This project is licensed under the MIT License. See `LICENSE` for details.
