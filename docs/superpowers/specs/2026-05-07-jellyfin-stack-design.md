# Jellyfin Home Server Stack — Design Spec

**Date:** 2026-05-07
**Status:** Approved

---

## Overview

A self-hosted media server stack for macOS (Intel and Apple Silicon), managed entirely via Docker Compose. The stack automates TV and movie acquisition, routes all download traffic through a VPN, and serves media through Jellyfin with hardware-accelerated transcoding.

---

## Services

| Service | Image | Port (host) | Purpose |
|---|---|---|---|
| Jellyfin | `jellyfin/jellyfin:latest` | 8096 | Media server and web UI |
| Sonarr | `lscr.io/linuxserver/sonarr:latest` | 8989 | Automated TV show acquisition |
| Radarr | `lscr.io/linuxserver/radarr:latest` | 7878 | Automated movie acquisition |
| Prowlarr | `lscr.io/linuxserver/prowlarr:latest` | 9696 | Indexer aggregator (syncs to Sonarr + Radarr) |
| Gluetun | `qmcgaw/gluetun:latest` | 8080 (qBit proxy) | VPN client — kill-switch gateway for qBittorrent |
| qBittorrent | `lscr.io/linuxserver/qbittorrent:latest` | via Gluetun | Torrent download client |

---

## Repository Structure

```
jellyfin-stack/
├── docker-compose.yml        # all 6 services
├── .env.example              # committed template with all variables
├── .env                      # local config — gitignored
├── config/                   # bind-mounted service configs — gitignored
│   ├── jellyfin/
│   ├── sonarr/
│   ├── radarr/
│   ├── prowlarr/
│   ├── qbittorrent/
│   └── gluetun/              # WireGuard/OpenVPN config files if required by provider
└── docs/
    └── setup.md              # quickstart guide
```

---

## Networking

All services share a single Docker bridge network (`jellyfin-net`).

qBittorrent uses `network_mode: service:gluetun`, placing it entirely inside Gluetun's network namespace. This enforces a kill-switch: if Gluetun stops, qBittorrent loses all internet access. All torrent traffic exits through the VPN.

Port 8080 (qBittorrent WebUI) is declared on the **Gluetun** container, not qBittorrent. Sonarr and Radarr reach qBittorrent via `gluetun:8080` on `jellyfin-net`.

```
Internet
   │
Gluetun (VPN tunnel)
   └── qBittorrent (network_mode: service:gluetun)

jellyfin-net (LAN only)
   ├── Jellyfin      :8096
   ├── Sonarr        :8989  → gluetun:8080 (qBittorrent), prowlarr:9696
   ├── Radarr        :7878  → gluetun:8080 (qBittorrent), prowlarr:9696
   ├── Prowlarr      :9696  → Sonarr + Radarr APIs
   └── Gluetun       :8080  (exposes qBittorrent WebUI)
```

Gluetun requires `cap_add: NET_ADMIN` and `/dev/net/tun` device access, both supported by Docker Desktop on macOS.

---

## Environment Variables (`.env`)

```bash
# Storage — point at internal drive, external drive, or NAS mount
MEDIA_DIR=/path/to/media
DOWNLOADS_DIR=/path/to/downloads
CONFIG_DIR=./config

# macOS user identity — prevents permission issues on bind mounts
# Find with: id -u and id -g
PUID=501
PGID=20

# Timezone
TZ=America/New_York

# VPN credentials — provider-specific, see https://github.com/qdm12/gluetun/wiki
VPN_SERVICE_PROVIDER=mullvad       # e.g. mullvad, nordvpn, protonvpn, windscribe
VPN_TYPE=wireguard                 # wireguard or openvpn
WIREGUARD_PRIVATE_KEY=             # from your VPN provider dashboard
WIREGUARD_ADDRESSES=               # e.g. 10.64.0.2/32
SERVER_COUNTRIES=                  # e.g. Switzerland
```

---

## Volume Layout

Sonarr and Radarr are mounted to **both** `DOWNLOADS_DIR` and `MEDIA_DIR` so they can use hardlinks when moving completed downloads into the library — no disk duplication.

```
MEDIA_DIR/
├── movies/        # Radarr moves completed downloads here
└── tv/            # Sonarr moves completed downloads here

DOWNLOADS_DIR/
├── complete/      # qBittorrent finished downloads
└── incomplete/    # qBittorrent in-progress downloads
```

---

## Hardware Acceleration

VideoToolbox is used on all macOS hardware (Intel with AMD/Intel GPU, and Apple Silicon). It is a macOS system framework abstracted by Docker Desktop — no device passthrough or Compose-level config required.

**Activation:** After first launch, go to Jellyfin Dashboard → Playback → Transcoding → select `VideoToolbox`.

No architecture-specific Compose overrides are needed. One `docker-compose.yml` works on all macOS machines.

---

## Service Connections (Post-Launch Setup)

After `docker compose up -d`, configure each service:

1. **Prowlarr** (`localhost:9696`) — add indexers, then add Sonarr and Radarr as applications (Prowlarr will push indexer configs to both automatically)
2. **Sonarr** (`localhost:8989`) — add qBittorrent as download client using host `gluetun`, port `8080`
3. **Radarr** (`localhost:7878`) — same as Sonarr for qBittorrent
4. **Jellyfin** (`localhost:8096`) — add media libraries pointing to the movies and tv directories inside the mounted `MEDIA_DIR`, enable VideoToolbox transcoding

---

## What Is Not Included

- **Reverse proxy** — not included; all services accessible by port on LAN. Can be added later (Caddy recommended) without changes to this stack.
- **Usenet** — torrent-only stack via qBittorrent. SABnzbd can be added later as a second download client.
- **Remote access** — no external exposure. Tailscale or a reverse proxy can be layered on later.
- **Overseerr/Jellyseerr** — request management UI not included; easy to add as a 7th service if desired.
