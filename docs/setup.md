# Jellyfin Stack — Setup Guide

Six-service self-hosted media stack: Jellyfin, Sonarr, Radarr, Prowlarr, qBittorrent, Gluetun (VPN).

## Prerequisites

- [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop/) installed and running
- A VPN subscription with WireGuard support (Mullvad, ProtonVPN, NordVPN, Windscribe, etc.)
- WireGuard credentials from your VPN provider's dashboard

## First-Time Setup

**1. Clone the repo and configure environment**

```bash
git clone <repo-url>
cd jellyfin-stack
cp .env.example .env
```

Open `.env` and fill in:
- `MEDIA_DIR` — where your media library lives (e.g. `~/Media`)
- `DOWNLOADS_DIR` — where downloads go (e.g. `~/Downloads/torrent`)
- `PUID` / `PGID` — your macOS user IDs (`id -u` and `id -g`)
- `TZ` — your timezone (e.g. `America/Los_Angeles`)
- VPN credentials from your provider dashboard

**2. Create media and download directories**

```bash
mkdir -p ~/Media/movies ~/Media/tv
mkdir -p ~/Downloads/complete ~/Downloads/incomplete
```

(Or wherever your `MEDIA_DIR` and `DOWNLOADS_DIR` point.)

**3. Start the stack**

```bash
docker compose up -d
```

**4. Verify VPN is connected**

```bash
docker compose logs gluetun | grep -i "healthy\|wireguard is up"
docker exec qbittorrent curl -s https://ipinfo.io/ip
```

The second command should return a VPN IP, not your home ISP IP.

## Service URLs

| Service | URL | First-run action |
|---|---|---|
| Jellyfin | http://localhost:8096 | Create admin account |
| Sonarr | http://localhost:8989 | Add download client (see below) |
| Radarr | http://localhost:7878 | Add download client (see below) |
| Prowlarr | http://localhost:9696 | Add indexers + connect to Sonarr/Radarr |
| qBittorrent | http://localhost:8080 | Change default password |

## Post-Launch Configuration

**Change qBittorrent default password**
Login with `admin` / `adminadmin` → Tools → Options → Web UI → change password.

**Connect Prowlarr to Sonarr and Radarr**
Prowlarr → Settings → Apps → add Sonarr (`http://sonarr:8989`) and Radarr (`http://radarr:7878`) using their API keys (found in each app under Settings → General).

**Add download client to Sonarr and Radarr**
In each app: Settings → Download Clients → qBittorrent → Host: `gluetun`, Port: `8080`.

**Enable VideoToolbox in Jellyfin**
Dashboard → Playback → Transcoding → Hardware acceleration: `Video Toolbox` → Save.

## Common Commands

```bash
# Start all services
docker compose up -d

# Stop all services
docker compose down

# View logs for a specific service
docker compose logs -f sonarr

# Pull latest images and restart
docker compose pull && docker compose up -d

# Check VPN status
docker inspect gluetun --format '{{.State.Health.Status}}'
```

## Troubleshooting

**qBittorrent won't start:** Gluetun must be healthy first. Check VPN credentials in `.env` and run `docker compose logs gluetun`.

**Permission errors on config/media dirs:** Verify `PUID`/`PGID` in `.env` match your macOS user. Run `id -u` and `id -g` to confirm.

**Sonarr/Radarr can't connect to qBittorrent:** Use host `gluetun` (not `localhost` or `qbittorrent`) — qBittorrent's port is exposed via the Gluetun container.

**Prowlarr can't reach Sonarr/Radarr:** Use container names as hostnames (`http://sonarr:8989`, `http://radarr:7878`) — these resolve on the `jellyfin-net` Docker bridge.
