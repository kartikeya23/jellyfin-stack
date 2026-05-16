# Troubleshooting Guide

## Gluetun (VPN)

### Healthcheck fails with i/o timeout

**Symptoms:** `docker compose logs gluetun` shows repeated `i/o timeout` errors; MTU reverts from ~1300 to 1320 repeatedly.

**Root cause:** For free-tier VPN accounts, Gluetun is selecting paid servers that reject your credentials. The tunnel connects silently but traffic is dropped, causing DNS timeouts.

**Solution:**
1. Ensure `FREE_ONLY=on` is set in `docker-compose.yml` under Gluetun's `environment` section.
2. Restart Gluetun: `docker compose restart gluetun`
3. Verify: `docker compose logs gluetun | grep -i "healthy\|up"`

If still failing, try a different WireGuard config — download a fresh one from your VPN provider's dashboard.

### VPN not routing through qBittorrent

**Symptoms:** `docker exec qbittorrent curl -s https://ipinfo.io/ip` returns your home ISP IP instead of a VPN IP.

**Root cause:** qBittorrent's `network_mode: service:gluetun` failed because Gluetun is unhealthy.

**Solution:**
1. Fix Gluetun first (see above).
2. Once Gluetun is healthy, restart qBittorrent: `docker compose restart qbittorrent`
3. Re-check: `docker exec qbittorrent curl -s https://ipinfo.io/ip`

---

## qBittorrent

### Downloads stall at 0 B/s or slow to a halt

**Symptoms:** Torrent shows peers but download speed stays at 0 or rapidly drops to 0; torrent hangs indefinitely.

**Root cause (most common):** Free VPN accounts don't support port forwarding. Without it, peers can't initiate connections to you — you can only connect outbound, severely limiting availability.

**Solution:**
- **If using free tier (ProtonVPN Free, Mullvad free):** This is a limitation of free plans. Either:
  - Switch to a paid VPN plan with port forwarding
  - Try high-seeded torrents (have many seeders)
  - Accept slower speeds (outbound-only connections)
- **If using paid VPN:** Upgrade to the VPN's paid plan and enable port forwarding in the VPN provider's dashboard. Restart qBittorrent after enabling.

**Secondary checks:**
1. Verify Gluetun is healthy: `docker inspect gluetun --format '{{.State.Health.Status}}'` — should return `healthy`.
2. Check qBittorrent connection settings: Web UI → Tools → Options → Connection → set "Listening Port" to a high number (e.g., 51234) and enable UPnP/NAT-PMP if available.
3. Verify torrent has peers: Web UI → right-click torrent → "Peers" tab. If 0 peers, the torrent is dead or uses a blocked tracker.
4. Check Prowlarr indexer health: Ensure indexers in Prowlarr are working (see Prowlarr section below).

### qBittorrent won't start

**Symptoms:** `docker compose logs qbittorrent` shows errors or container exits immediately.

**Root cause:** qBittorrent requires Gluetun to be healthy (dependency: `condition: service_healthy`).

**Solution:**
1. Check Gluetun: `docker compose logs gluetun`
2. Fix Gluetun (see Gluetun section above).
3. Restart qBittorrent: `docker compose restart qbittorrent`

### Cannot log in to Web UI (default credentials not working)

**Symptoms:** Login to `http://localhost:8080` fails with default `admin` / `adminadmin`.

**Root cause:** Already logged in or credentials were changed.

**Solution:**
- If you changed the password: Use your new credentials.
- If you forgot the password: Delete the config directory and recreate: 
  ```bash
  docker compose down
  rm -rf config/qbittorrent
  docker compose up -d
  ```
  Then log in with `admin` / `adminadmin` and immediately change the password.

---

## Prowlarr (Indexer Aggregator)

### Indexer shows SSL/connection error (e.g., "The SSL connection could not be established")

**Symptoms:** Adding an indexer or testing it fails with SSL or connection error, even though the indexer is popular.

**Root cause (DNS issue):** Docker's internal DNS failing to resolve the indexer domain. Prowlarr is explicitly configured with `dns: [1.1.1.1, 8.8.8.8]` to prevent this, but some indexers may still be unreachable.

**Root cause (ISP block):** ISP is blocking that indexer's domain. Common in India and other regions.

**Solution:**
1. Try a different indexer — if others work, the first one is ISP-blocked. Switch to a different one (see list below).
2. If all indexers fail: Check if Prowlarr container is running: `docker compose ps prowlarr`
3. Restart Prowlarr: `docker compose restart prowlarr`
4. Check logs: `docker compose logs prowlarr | grep -i "error\|ssl"`

**Indexer recommendations (most reliable):**
- **YTS** — movies (very reliable)
- **EZTV** — TV shows (very reliable)
- **The Pirate Bay** — broad coverage (may be ISP-blocked)
- **1337x** — may be ISP-blocked in India

If all major indexers fail but only for Prowlarr, verify DNS is correct: `docker exec prowlarr cat /etc/resolv.conf` — should show `1.1.1.1` and `8.8.8.8`.

### Sonarr/Radarr can't connect to Prowlarr

**Symptoms:** Sonarr/Radarr shows "Unable to communicate with Prowlarr" when testing connection.

**Root cause:** Incorrect server URL in Sonarr/Radarr settings.

**Solution:**
In Sonarr → Settings → Apps → Prowlarr: Set "Prowlarr Server" to `http://prowlarr:9696` (use container name, not localhost).

---

## Sonarr & Radarr (Automation)

### Cannot add show/movie — "invalid media path" error

**Symptoms:** Adding a show/movie fails with "invalid media path" or similar error.

**Root cause:** Root folder doesn't exist on the host or inside the container.

**Solution:**
1. Verify the root folder exists inside the container: `docker exec sonarr ls -la /media/tv` (for TV) or `docker exec radarr ls -la /media/movies` (for movies).
2. If the directory doesn't exist, create it on your Mac:
   ```bash
   mkdir -p ~/Movies/movies ~/Movies/tv
   # (or wherever your MEDIA_DIR points)
   ```
3. If using a different path, verify it's set correctly in `.env` and `docker-compose.yml`.
4. Restart the service: `docker compose restart sonarr radarr`
5. Try adding again.

### Cannot download — "No download clients available"

**Symptoms:** Sonarr/Radarr shows "No download clients available" when searching.

**Root cause:** Download client not configured or misconfigured.

**Solution:**
1. In Sonarr/Radarr → Settings → Download Clients, verify qBittorrent is added:
   - Host: `gluetun` (not `localhost` or `qbittorrent`)
   - Port: `8080`
   - Username/Password: qBittorrent Web UI credentials
2. Click "Test" — should show "Successfully connected to qBittorrent".
3. If test fails, restart qBittorrent: `docker compose restart qbittorrent`
4. Re-test.

### Shows/movies aren't being picked up automatically

**Symptoms:** Sonarr/Radarr isn't automatically searching for or downloading new episodes/movies.

**Root cause:** Prowlarr not connected or indexers not synced.

**Solution:**
1. Verify Prowlarr is connected in Sonarr/Radarr:
   - Sonarr → Settings → Apps → check "Prowlarr" exists and shows ✓
   - Radarr → Settings → Apps → check "Prowlarr" exists and shows ✓
2. If not, add it: Settings → Apps → `+` → Prowlarr
   - Prowlarr URL: `http://prowlarr:9696`
   - Sonarr/Radarr Server: `http://sonarr:8989` or `http://radarr:7878`
3. In Prowlarr → Indexers, verify at least one indexer is added (see Prowlarr section).
4. Restart Prowlarr: `docker compose restart prowlarr`

---

## Jellyfin (Media Server)

### "Invalid media path" when adding library

**Symptoms:** Adding a library in Jellyfin fails or shows "invalid media path".

**Root cause:** The subdirectory doesn't exist on the host, or the container path doesn't map correctly.

**Solution:**
1. Create the subdirectories on your Mac:
   ```bash
   mkdir -p ~/Movies/movies ~/Movies/tv
   # (substituting your actual MEDIA_DIR)
   ```
2. In Jellyfin, add library with container-internal paths (not your Mac paths):
   - Movies library: `/media/movies` (content type: Movies)
   - TV Shows library: `/media/tv` (content type: Shows)
3. Click "Add Library" — should succeed.

### Playback is stuttering or slow

**Symptoms:** Video playback is choppy, buffering, or unwatchable.

**Root cause (hardware transcoding not enabled):** Jellyfin is software-transcoding instead of using VideoToolbox (hardware acceleration).

**Solution:**
1. Jellyfin → Dashboard → Playback → Transcoding
2. "Hardware acceleration": Set to `Video Toolbox`
3. Save — playback should improve immediately.

**If still slow:**
1. Check network: Verify Jellyfin client and host are on the same network (or check bandwidth if remote).
2. Check bitrate: Lower the streaming bitrate in the Jellyfin client settings.

### Library shows empty or missing media

**Symptoms:** Media folder exists and has files, but Jellyfin library is empty.

**Root cause:** Files not yet scanned, or permissions prevent access.

**Solution:**
1. Force rescan: Jellyfin → Dashboard → Libraries → [library] → Refresh
2. Check logs: `docker compose logs jellyfin | grep -i "error\|permission"`
3. If permission errors, verify `PUID`/`PGID` in `.env` match your Mac user:
   ```bash
   id -u  # should match PUID
   id -g  # should match PGID
   ```
4. If changed, update `.env`, then restart: `docker compose down && docker compose up -d`

---

## General Docker Issues

### "Cannot connect to Docker daemon"

**Symptoms:** `docker compose` commands fail with "Cannot connect to Docker daemon".

**Solution:**
1. Start Docker Desktop (if on Mac).
2. Wait 10-15 seconds for it to initialize.
3. Retry: `docker compose ps`

### Ports already in use

**Symptoms:** `docker compose up` fails with "port is already allocated".

**Root cause:** Another service (or previous container) is using that port.

**Solution:**
1. Find what's using the port: `lsof -i :8096` (example for Jellyfin port)
2. Either kill it or change the port mapping in `docker-compose.yml` (e.g., `8097:8096`).
3. Retry: `docker compose up -d`

### Container keeps restarting

**Symptoms:** `docker compose ps` shows container with status "Restarting".

**Root cause:** Application crashed or service dependency failed.

**Solution:**
1. Check logs: `docker compose logs <service-name>`
2. Look for errors in the output.
3. Common causes:
   - **qBittorrent:** Gluetun not healthy (fix Gluetun first).
   - **Sonarr/Radarr:** Permission errors on config/media directories (fix permissions).
   - **All services:** Insufficient disk space — check: `df -h`

