# Jellyfin Home Server Stack Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stand up a six-service self-hosted media stack (Jellyfin, Sonarr, Radarr, Prowlarr, qBittorrent, Gluetun) on macOS via a single Docker Compose file with all torrent traffic routed through a VPN kill-switch.

**Architecture:** All services run on a shared Docker bridge network (`jellyfin-net`). qBittorrent shares Gluetun's network namespace (`network_mode: service:gluetun`), enforcing a VPN kill-switch — if the VPN drops, qBittorrent loses internet access. All paths (media, downloads, config) are driven by a `.env` file so the stack is portable across machines and storage configurations.

**Tech Stack:** Docker Desktop (macOS), Docker Compose v2, qmcgaw/gluetun, lscr.io/linuxserver images (Sonarr, Radarr, Prowlarr, qBittorrent, Jellyfin), WireGuard VPN.

> **Note on Jellyfin image:** This plan uses `lscr.io/linuxserver/jellyfin:latest` instead of `jellyfin/jellyfin:latest` (spec). Reason: consistent PUID/PGID permission handling across all six services. Behavior is identical from a user perspective.

---

## File Map

| File | Action | Responsibility |
|---|---|---|
| `.env.example` | Create | All environment variable templates with documentation |
| `.env` | Create (gitignored) | Machine-specific values copied from `.env.example` |
| `docker-compose.yml` | Create | All 6 services, network, volume mounts |
| `docs/setup.md` | Create | Quickstart guide: prereqs → first launch → service config |

---

### Task 1: Create `.env.example`

**Files:**
- Create: `.env.example`

- [ ] **Step 1: Write `.env.example`**

```bash
# .env.example — copy to .env and fill in your values

# ── Storage ──────────────────────────────────────────────────────────────────
# Point these at wherever your media and downloads live.
# Examples: ~/Media, /Volumes/MyDrive/Media, /opt/media
MEDIA_DIR=/path/to/media
DOWNLOADS_DIR=/path/to/downloads

# Service config directories (bind-mounted). Relative paths are fine.
CONFIG_DIR=./config

# ── Identity ──────────────────────────────────────────────────────────────────
# Match your macOS user to avoid permission issues on bind-mounted volumes.
# Find your values: run `id -u` (PUID) and `id -g` (PGID) in Terminal.
PUID=501
PGID=20

# ── Timezone ──────────────────────────────────────────────────────────────────
# Full list: https://en.wikipedia.org/wiki/List_of_tz_database_time_zones
TZ=America/New_York

# ── VPN (Gluetun) ─────────────────────────────────────────────────────────────
# Provider docs: https://github.com/qdm12/gluetun-wiki/tree/main/setup/providers
# Supported: mullvad, nordvpn, protonvpn, windscribe, expressvpn, and more.
VPN_SERVICE_PROVIDER=mullvad
VPN_TYPE=wireguard

# WireGuard credentials — from your VPN provider's dashboard.
WIREGUARD_PRIVATE_KEY=
WIREGUARD_ADDRESSES=

# Server selection — leave blank to use provider default.
SERVER_COUNTRIES=
```

- [ ] **Step 2: Commit `.env.example`**

```bash
git add .env.example
git commit -m "feat: add .env.example with all stack variables"
```

---

### Task 2: Create `.env` from `.env.example`

**Files:**
- Create: `.env` (gitignored)

- [ ] **Step 1: Copy the template**

```bash
cp .env.example .env
```

- [ ] **Step 2: Fill in your values**

Open `.env` and set:
- `MEDIA_DIR` — absolute path where your media library lives (create it if needed, e.g. `mkdir -p ~/Media/movies ~/Media/tv`)
- `DOWNLOADS_DIR` — absolute path for downloads (e.g. `mkdir -p ~/Downloads/complete ~/Downloads/incomplete`)
- `PUID` — output of `id -u` in Terminal
- `PGID` — output of `id -g` in Terminal
- `TZ` — your timezone string (e.g. `America/Los_Angeles`)
- `VPN_SERVICE_PROVIDER` — your VPN provider slug (e.g. `mullvad`)
- `WIREGUARD_PRIVATE_KEY` — from your VPN provider dashboard
- `WIREGUARD_ADDRESSES` — from your VPN provider dashboard (e.g. `10.64.0.2/32`)
- `SERVER_COUNTRIES` — optional filter (e.g. `Switzerland`)

- [ ] **Step 3: Verify `.env` is gitignored**

```bash
git status
```

Expected: `.env` does NOT appear in untracked files. If it does, check `.gitignore` contains `.env`.

---

### Task 3: Create `docker-compose.yml`

**Files:**
- Create: `docker-compose.yml`

- [ ] **Step 1: Write `docker-compose.yml`**

```yaml
networks:
  jellyfin-net:
    driver: bridge

services:

  # ── VPN gateway ────────────────────────────────────────────────────────────
  # All qBittorrent traffic routes through this container.
  # Port 8080 is declared here (not on qbittorrent) because qbittorrent
  # shares this container's network namespace.
  gluetun:
    image: qmcgaw/gluetun:latest
    container_name: gluetun
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun:/dev/net/tun
    ports:
      - 8080:8080
    environment:
      - VPN_SERVICE_PROVIDER=${VPN_SERVICE_PROVIDER}
      - VPN_TYPE=${VPN_TYPE}
      - WIREGUARD_PRIVATE_KEY=${WIREGUARD_PRIVATE_KEY}
      - WIREGUARD_ADDRESSES=${WIREGUARD_ADDRESSES}
      - SERVER_COUNTRIES=${SERVER_COUNTRIES}
    volumes:
      - ${CONFIG_DIR}/gluetun:/gluetun
    networks:
      - jellyfin-net
    restart: unless-stopped

  # ── Torrent client (runs inside Gluetun's network namespace) ───────────────
  # network_mode: service:gluetun means this container has NO independent
  # network — all traffic goes through Gluetun. Kill-switch is enforced.
  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    container_name: qbittorrent
    network_mode: service:gluetun
    environment:
      - PUID=${PUID}
      - PGID=${PGID}
      - TZ=${TZ}
      - WEBUI_PORT=8080
    volumes:
      - ${CONFIG_DIR}/qbittorrent:/config
      - ${DOWNLOADS_DIR}:/downloads
    depends_on:
      gluetun:
        condition: service_healthy
    restart: unless-stopped

  # ── Indexer aggregator ─────────────────────────────────────────────────────
  # Manages torrent indexers and pushes them to Sonarr + Radarr automatically.
  prowlarr:
    image: lscr.io/linuxserver/prowlarr:latest
    container_name: prowlarr
    environment:
      - PUID=${PUID}
      - PGID=${PGID}
      - TZ=${TZ}
    volumes:
      - ${CONFIG_DIR}/prowlarr:/config
    ports:
      - 9696:9696
    networks:
      - jellyfin-net
    restart: unless-stopped

  # ── TV automation ──────────────────────────────────────────────────────────
  # Mounted to both DOWNLOADS_DIR and MEDIA_DIR to enable hardlinks —
  # completed downloads are moved to the library with no disk duplication.
  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    environment:
      - PUID=${PUID}
      - PGID=${PGID}
      - TZ=${TZ}
    volumes:
      - ${CONFIG_DIR}/sonarr:/config
      - ${MEDIA_DIR}:/media
      - ${DOWNLOADS_DIR}:/downloads
    ports:
      - 8989:8989
    networks:
      - jellyfin-net
    restart: unless-stopped

  # ── Movie automation ───────────────────────────────────────────────────────
  radarr:
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr
    environment:
      - PUID=${PUID}
      - PGID=${PGID}
      - TZ=${TZ}
    volumes:
      - ${CONFIG_DIR}/radarr:/config
      - ${MEDIA_DIR}:/media
      - ${DOWNLOADS_DIR}:/downloads
    ports:
      - 7878:7878
    networks:
      - jellyfin-net
    restart: unless-stopped

  # ── Media server ───────────────────────────────────────────────────────────
  # Hardware transcoding (VideoToolbox) is enabled post-launch in the UI:
  # Dashboard → Playback → Transcoding → VideoToolbox.
  # No device passthrough needed — Docker Desktop exposes VideoToolbox
  # automatically on all macOS hardware (Intel + Apple Silicon).
  jellyfin:
    image: lscr.io/linuxserver/jellyfin:latest
    container_name: jellyfin
    environment:
      - PUID=${PUID}
      - PGID=${PGID}
      - TZ=${TZ}
    volumes:
      - ${CONFIG_DIR}/jellyfin:/config
      - ${MEDIA_DIR}:/media
    ports:
      - 8096:8096
    networks:
      - jellyfin-net
    restart: unless-stopped
```

- [ ] **Step 2: Commit `docker-compose.yml`**

```bash
git add docker-compose.yml
git commit -m "feat: add docker-compose.yml with all six services"
```

---

### Task 4: Validate Compose Syntax

**Files:**
- Read: `docker-compose.yml`

- [ ] **Step 1: Run syntax validation**

```bash
docker compose config
```

Expected: Full rendered YAML printed with no errors. All `${VARIABLE}` placeholders should be substituted with values from your `.env`.

If you see `variable is not set` warnings for VPN credentials you haven't filled in yet, that is expected — the stack will still validate. An actual error looks like `yaml: line N: ...` or `services must be a mapping`.

- [ ] **Step 2: Check all six services are present in the output**

```bash
docker compose config --services
```

Expected output (order may vary):
```
gluetun
jellyfin
prowlarr
qbittorrent
radarr
sonarr
```

---

### Task 5: Smoke Test — Gluetun (VPN)

**Files:**
- Read: `.env` (ensure VPN credentials are set before this task)

- [ ] **Step 1: Bring up Gluetun only**

```bash
docker compose up -d gluetun
```

Expected: `Container gluetun  Started`

- [ ] **Step 2: Watch logs until VPN connects**

```bash
docker compose logs -f gluetun
```

Expected lines (exact wording varies by provider):
```
INFO [vpn] Wireguard is up
INFO [healthcheck] healthy
```

If you see `FATAL` or repeated `ERROR` lines, check your `.env` VPN credentials. Press `Ctrl+C` to stop following logs.

- [ ] **Step 3: Verify the healthcheck passes**

```bash
docker inspect gluetun --format '{{.State.Health.Status}}'
```

Expected: `healthy`

If it returns `starting`, wait 10 seconds and retry. If it returns `unhealthy`, run `docker compose logs gluetun` and check credential errors.

---

### Task 6: Smoke Test — qBittorrent

- [ ] **Step 1: Bring up qBittorrent**

```bash
docker compose up -d qbittorrent
```

Expected: `Container qbittorrent  Started`

qBittorrent will only start after Gluetun's healthcheck passes (`depends_on: condition: service_healthy`).

- [ ] **Step 2: Verify qBittorrent WebUI is accessible**

Open `http://localhost:8080` in a browser.

Expected: qBittorrent WebUI login page. Default credentials are `admin` / `adminadmin`. Change the password immediately after logging in (Tools → Options → Web UI → Authentication).

- [ ] **Step 3: Verify traffic is routed through the VPN**

In the qBittorrent WebUI, the web interface is accessible, confirming the port is correctly exposed via Gluetun's network namespace.

To confirm the VPN IP from inside qBittorrent's network:

```bash
docker exec qbittorrent curl -s https://ipinfo.io/ip
```

Expected: an IP address belonging to your VPN provider, not your home ISP IP. Compare with your home IP at `curl -s https://ipinfo.io/ip` run directly in Terminal.

---

### Task 7: Smoke Test — Prowlarr, Sonarr, Radarr

- [ ] **Step 1: Bring up the arr services**

```bash
docker compose up -d prowlarr sonarr radarr
```

Expected:
```
Container prowlarr  Started
Container sonarr    Started
Container radarr    Started
```

- [ ] **Step 2: Verify each WebUI loads**

Open each URL in a browser:

| Service | URL | Expected |
|---|---|---|
| Prowlarr | `http://localhost:9696` | Dashboard or setup wizard |
| Sonarr | `http://localhost:8989` | Dashboard or setup wizard |
| Radarr | `http://localhost:7878` | Dashboard or setup wizard |

All three should load without errors. First launch shows a setup wizard — skip it for now, full configuration is in Task 9.

- [ ] **Step 3: Check logs for errors**

```bash
docker compose logs prowlarr sonarr radarr
```

Expected: startup messages ending with service-ready lines. No `ERROR` or `FATAL` lines. Volume permission errors would show as `Access to the path '/config' is denied` — if seen, verify `PUID`/`PGID` in `.env` match your macOS user (`id -u` / `id -g`).

---

### Task 8: Smoke Test — Jellyfin

- [ ] **Step 1: Bring up Jellyfin**

```bash
docker compose up -d jellyfin
```

Expected: `Container jellyfin  Started`

- [ ] **Step 2: Verify Jellyfin WebUI loads**

Open `http://localhost:8096` in a browser.

Expected: Jellyfin setup wizard (first run). Complete the initial setup:
1. Choose display language → Next
2. Create an admin username and password → Next
3. **Skip** adding media libraries for now (click "I'll do it later") → Next
4. Skip metadata language preferences → Next
5. Finish

- [ ] **Step 3: Enable VideoToolbox hardware transcoding**

In the Jellyfin dashboard:
1. Navigate to **Dashboard** (top-right menu) → **Playback** → **Transcoding**
2. Set **Hardware acceleration** to `Video Toolbox`
3. Enable `Allow encoding in HEVC format` (optional but recommended)
4. Click **Save**

- [ ] **Step 4: Check logs for errors**

```bash
docker compose logs jellyfin
```

Expected: startup messages with no `ERROR` lines. The VideoToolbox setting is applied at runtime — no restart needed.

---

### Task 9: Configure Service Interconnections

This task wires the services together so they can communicate. All URLs used here are container-internal names on `jellyfin-net`.

- [ ] **Step 1: Add Sonarr and Radarr as applications in Prowlarr**

In Prowlarr (`http://localhost:9696`):
1. Go to **Settings** → **Apps**
2. Click **+** → **Sonarr**
   - Prowlarr Server: `http://prowlarr:9696`
   - Sonarr Server: `http://sonarr:8989`
   - API Key: copy from Sonarr → **Settings** → **General** → API Key
   - Click **Test** — should show green checkmark
   - Click **Save**
3. Click **+** → **Radarr**
   - Prowlarr Server: `http://prowlarr:9696`
   - Radarr Server: `http://radarr:7878`
   - API Key: copy from Radarr → **Settings** → **General** → API Key
   - Click **Test** → **Save**

- [ ] **Step 2: Add indexers in Prowlarr**

In Prowlarr (`http://localhost:9696`):
1. Go to **Indexers** → click **+**
2. Search for and add your preferred public indexers (e.g. `1337x`, `RARBG mirror`, `YTS`)
3. After adding indexers, Prowlarr automatically syncs them to Sonarr and Radarr via the app connections set up in Step 1 — no manual API key copying needed

- [ ] **Step 3: Add qBittorrent as download client in Sonarr**

In Sonarr (`http://localhost:8989`):
1. Go to **Settings** → **Download Clients** → click **+** → **qBittorrent**
2. Set:
   - Name: `qBittorrent`
   - Host: `gluetun`
   - Port: `8080`
   - Username: `admin`
   - Password: (the password you set in Task 6, Step 2)
3. Click **Test** — should show green checkmark
4. Click **Save**

- [ ] **Step 4: Add qBittorrent as download client in Radarr**

In Radarr (`http://localhost:7878`):
1. Go to **Settings** → **Download Clients** → click **+** → **qBittorrent**
2. Set:
   - Name: `qBittorrent`
   - Host: `gluetun`
   - Port: `8080`
   - Username: `admin`
   - Password: (same password as Step 3)
3. Click **Test** → **Save**

- [ ] **Step 5: Add media libraries to Jellyfin**

In Jellyfin (`http://localhost:8096`):
1. Go to **Dashboard** → **Libraries** → **Add Media Library**
2. Add Movies library:
   - Content type: `Movies`
   - Display name: `Movies`
   - Folder: click **+** → type `/media/movies` → click **OK**
   - Click **OK**
3. Add TV Shows library:
   - Content type: `Shows`
   - Display name: `TV`
   - Folder: click **+** → type `/media/tv` → click **OK**
   - Click **OK**
4. Jellyfin will scan both directories (empty for now — they will populate as Sonarr/Radarr download media)

---

### Task 10: Create `docs/setup.md`

**Files:**
- Create: `docs/setup.md`

- [ ] **Step 1: Write `docs/setup.md`**

````markdown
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
````

- [ ] **Step 2: Commit `docs/setup.md`**

```bash
git add docs/setup.md
git commit -m "docs: add setup quickstart guide"
```

---

### Task 11: Final Validation

- [ ] **Step 1: Confirm all services are running**

```bash
docker compose ps
```

Expected: all six services show `running` status. qBittorrent may show `running (healthy)` via Gluetun.

- [ ] **Step 2: Confirm no services are restarting**

```bash
docker compose ps
```

Check the `STATUS` column. No service should show `Restarting` — that indicates a crash loop. If any service is restarting, check its logs: `docker compose logs <service-name>`.

- [ ] **Step 3: Final commit**

```bash
git status
```

If any files are unstaged, add and commit them:

```bash
git add -A
git commit -m "chore: finalize jellyfin stack"
```
