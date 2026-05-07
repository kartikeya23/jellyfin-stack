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

**1. Change qBittorrent default password**
Login with `admin` / `adminadmin` → Tools → Options → Web UI → change password.

**2. Connect Prowlarr to Sonarr and Radarr**

In Prowlarr → Settings → Apps, add both apps:

| App | Server URL | API Key location |
|---|---|---|
| Sonarr | `http://sonarr:8989` | Sonarr → Settings → General → API Key |
| Radarr | `http://radarr:7878` | Radarr → Settings → General → API Key |

Set Prowlarr Server to `http://prowlarr:9696` for both. Click Test → Save. Prowlarr will automatically sync indexers to both apps.

**3. Add indexers in Prowlarr**

Prowlarr → Indexers → `+` → search for and add indexers. Reliable public ones:
- **YTS** — movies
- **EZTV** — TV shows
- **The Pirate Bay** — broad coverage

Some indexers may be blocked by your ISP. If an indexer fails the Test with an SSL/connection error, try a different one — it's an ISP block, not a config issue. Prowlarr syncs working indexers to Sonarr and Radarr automatically.

**4. Add qBittorrent as download client in Sonarr and Radarr**

In each app: Settings → Download Clients → `+` → qBittorrent:
- Host: `gluetun` (not `localhost` — the port is exposed via the Gluetun container)
- Port: `8080`
- Username/Password: your qBittorrent credentials

**5. Add media libraries in Jellyfin**

Jellyfin → Dashboard → Libraries → Add Media Library. Use these container-internal paths (not your host paths):

| Library | Content type | Folder |
|---|---|---|
| Movies | Movies | `/media/movies` |
| TV Shows | Shows | `/media/tv` |

These map to `$MEDIA_DIR/movies` and `$MEDIA_DIR/tv` on your Mac.

**6. Enable VideoToolbox in Jellyfin**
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

**Gluetun healthcheck fails with i/o timeout (free VPN account):** Gluetun may be selecting paid servers that reject your credentials. `FREE_ONLY=on` is pre-configured in `docker-compose.yml` for this — if you removed it, add it back under Gluetun's `environment`.

**Permission errors on config/media dirs:** Verify `PUID`/`PGID` in `.env` match your macOS user. Run `id -u` and `id -g` to confirm.

**Sonarr/Radarr can't connect to qBittorrent:** Use host `gluetun` (not `localhost` or `qbittorrent`) — qBittorrent's port is exposed via the Gluetun container.

**Prowlarr can't reach Sonarr/Radarr:** Use container names as hostnames (`http://sonarr:8989`, `http://radarr:7878`) — these resolve on the `jellyfin-net` Docker bridge.

**Prowlarr indexer SSL/connection error:** Your ISP is blocking that indexer's domain — not a config issue. Try a different indexer. Prowlarr has explicit DNS (`1.1.1.1`, `8.8.8.8`) pre-configured to avoid Docker's internal DNS failures.

**Jellyfin "invalid media path" error:** The subdirectories must exist on your Mac before Jellyfin can add them. Run `mkdir -p $MEDIA_DIR/movies $MEDIA_DIR/tv` (substituting your actual `MEDIA_DIR` path), then retry.
