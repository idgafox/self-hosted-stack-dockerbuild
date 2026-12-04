<div align="center">

# 🏠 Self-Hosted Media & Homelab Stack

A single **Docker Compose** stack for automated media collection, streaming, photos, files, passwords, dashboards and remote access.

[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![LinuxServer.io](https://img.shields.io/badge/LinuxServer.io-images-2B2B2B?logo=linux&logoColor=white)](https://docs.linuxserver.io/)
[![YAML](https://img.shields.io/badge/config-YAML-CB171E?logo=yaml&logoColor=white)](https://yaml.org/)
[![Self-Hosted](https://img.shields.io/badge/self--hosted-yes-4CAF50)](https://selfhosted.show/)

</div>

---

## 📖 Overview

This repository describes a complete, self-hosted homelab built around **Docker Compose**:

- 🎬 **Movies & TV** — Radarr / Sonarr / Prowlarr / Bazarr / qBittorrent
- 🎵 **Music** — Lidarr / Navidrome / slskd / Soularr / Aurral
- 📺 **Streaming** — Jellyfin, with Jellyseerr for requests
- ☁️ **Photos & files** — Immich and Nextcloud
- 🔐 **Passwords** — Vaultwarden
- 📊 **Operations** — Homarr, Portainer, Glances
- 🌐 **Remote access** — Tailscale (no port forwarding)
- ♻️ **Automatic updates** — Watchtower

> [!WARNING]
> This variant runs **without a VPN**. qBittorrent and slskd connect directly through the Docker bridge network, so torrent/Soulseek traffic (and your public IP) is visible to peers and your ISP. If that matters to you, put those two containers behind a VPN (for example Gluetun) before using them.

> [!NOTE]
> All values in `env.example` are placeholders. Copy it to `.env` and fill in your own secrets. The real `.env` is ignored by Git.

---

## 🧭 Table of Contents

- [Service catalog](#-service-catalog)
- [Architecture](#-architecture)
- [Storage & hardlinks](#-storage--hardlinks)
- [Quick start](#-quick-start)
- [Configuration reference](#-configuration-reference)
- [Recommended setup order](#-recommended-setup-order)
- [Remote access & security](#-remote-access--security)
- [Updates](#-updates)
- [Maintenance](#-maintenance)
- [Troubleshooting](#-troubleshooting)
- [Upstream projects & documentation](#-upstream-projects--documentation)

---

## 📦 Service Catalog

All host ports are published on every interface by default. See [Remote access & security](#-remote-access--security) before exposing them.

### Download clients

| Service | Role | Host port(s) | Upstream |
|---|---|---:|---|
| **qBittorrent** | Torrent client | `8080` Web UI, `6881` TCP/UDP | [LinuxServer.io docs](https://docs.linuxserver.io/images/docker-qbittorrent/) · [qBittorrent](https://www.qbittorrent.org/) |
| **slskd** | Soulseek client + web UI | `5030`, `5031`, `50300` | [slskd docs](https://slskd.org/) · [GitHub](https://github.com/slskd/slskd) |
| **Soularr** | Bridges Lidarr wanted-list to slskd | `8265` | [GitHub](https://github.com/mrusse08/soularr) |

### Indexers & automation

| Service | Role | Host port | Upstream |
|---|---|---:|---|
| **Prowlarr** | Indexer manager for the *arr apps | `9696` | [LinuxServer.io docs](https://docs.linuxserver.io/images/docker-prowlarr/) |
| **Sonarr** | TV collection manager | `8989` | [LinuxServer.io docs](https://docs.linuxserver.io/images/docker-sonarr/) · [sonarr.tv](https://sonarr.tv/) |
| **Radarr** | Movie collection manager | `7878` | [LinuxServer.io docs](https://docs.linuxserver.io/images/docker-radarr/) · [radarr.video](https://radarr.video/) |
| **Lidarr** | Music collection manager | `8686` | [LinuxServer.io docs](https://docs.linuxserver.io/images/docker-lidarr/) · [lidarr.audio](https://lidarr.audio/) |
| **Bazarr** | Subtitle manager | `6767` | [LinuxServer.io docs](https://docs.linuxserver.io/images/docker-bazarr/) · [GitHub](https://github.com/morpheus65535/bazarr) |

### Media & requests

| Service | Role | Host port | Upstream |
|---|---|---:|---|
| **Jellyfin** | Media server | `8096` | [Jellyfin docs](https://jellyfin.org/docs/) · [LinuxServer.io](https://docs.linuxserver.io/images/docker-jellyfin/) |
| **Navidrome** | Music streaming server | `4533` | [Navidrome docs](https://www.navidrome.org/docs/) |
| **Jellyseerr** | Request front-end for Jellyfin | `5055` | [Jellyseerr docs](https://docs.jellyseerr.dev/) · [GitHub](https://github.com/fallenbagel/jellyseerr) |
| **Aurral** | Lidarr companion / music discovery | `3001` | [GitHub](https://github.com/lklynet/aurral) |

### Photos, files & passwords

| Service | Role | Host port | Upstream |
|---|---|---:|---|
| **Immich** | Self-hosted photo/video library | `2283` | [Immich docs](https://immich.app/docs/) |
| **Nextcloud** | Files, sync & collaboration | `8443` | [Nextcloud docs](https://docs.nextcloud.com/) |
| **Vaultwarden** | Bitwarden-compatible password vault | `3939` | [Vaultwarden wiki](https://github.com/dani-garcia/vaultwarden/wiki) |

### Management & networking

| Service | Role | Host port | Upstream |
|---|---|---:|---|
| **Homarr** | Dashboard | `7575` | [Homarr docs](https://homarr.dev/docs/) |
| **Portainer** | Container management UI | `9000`, `9443` | [Portainer docs](https://docs.portainer.io/) |
| **Glances** | System & container monitoring | `61208` | [Glances docs](https://glances.readthedocs.io/) |
| **Tailscale** | Private mesh VPN | host network | [Tailscale docs](https://tailscale.com/kb/) |
| **Watchtower** | Automatic container updates | — | [nickfedor/watchtower](https://github.com/nickfedor/watchtower) |

---

## 🗺 Architecture

```text
                       ┌──────────────────────────────┐
                       │  LAN / Tailscale / browser   │
                       └──────────────┬───────────────┘
                                      │
        ┌─────────────────────────────┼─────────────────────────────┐
        │                             │                             │
   ┌────▼─────┐                 ┌─────▼──────┐                ┌─────▼──────┐
   │ Jellyfin │                 │  Nextcloud │                │ Vaultwarden│
   │ 8096     │                 │  8443      │                │  3939      │
   └────┬─────┘                 └────────────┘                └────────────┘
        │
   ┌────▼─────────┐   ┌─────────────┐   ┌──────────────┐
   │ Jellyseerr   │──▶│ Sonarr /    │──▶│ Prowlarr     │
   │ 5055         │   │ Radarr      │   │ 9696         │
   └──────────────┘   └──────┬──────┘   └──────────────┘
                             │
                      ┌──────▼───────┐
                      │ qBittorrent  │
                      │ 8080 / 6881  │
                      └──────┬───────┘
                             │ hardlinks
                      ┌──────▼───────┐
                      │ /hdd/media   │
                      └──────────────┘

   Music path:
   Lidarr ──▶ slskd / Soularr ──▶ /hdd2/media/music ──▶ Navidrome
```

There is one Docker bridge network, `media_network`. Containers resolve each other by service name (for example `http://lidarr:8686`). Tailscale uses host networking so it can provide remote access to the host and its published ports.

---

## 💾 Storage & Hardlinks

Hardlinks only work **within the same filesystem**. That is why movies/TV and music are split into separate roots, and why each download client and its matching *arr app mount the same root at the same internal path.

### Movies & TV — `DATA_ROOT` (default `/hdd`)

```text
/hdd/
├── torrents/
│   ├── movies/          # qBittorrent movie downloads
│   ├── tv/              # qBittorrent TV downloads
│   └── incomplete/      # qBittorrent incomplete downloads
└── media/
    ├── movies/          # Radarr root folder (+ Bazarr subtitles)
    └── tv/              # Sonarr root folder (+ Bazarr subtitles)
```

`qBittorrent`, `Radarr`, `Sonarr`, `Bazarr` and `Jellyfin` all see `/hdd` as `/data`.

### Music — `MUSIC_ROOT` (default `/hdd2`)

```text
/hdd2/
├── torrents/
│   ├── music/           # slskd / Soularr / qBittorrent music downloads
│   └── incomplete/
└── media/
    └── music/           # Lidarr root folder
```

`Lidarr`, `slskd`, `Soularr` and `Navidrome` all see `/hdd2` as `/data` (Navidrome additionally mounts `media/music` read-only as `/music`).

### Configs & app data — `CONFIG_ROOT` (default `/srv`)

Small, latency-sensitive application state lives here, for example:

```text
/srv/
├── qbittorrent/  sonarr/  radarr/  lidarr/  bazarr/
├── prowlarr/     slskd/   soularr/ navidrome/
├── jellyfin/     jellyseerr/
├── homarr/       tailscale/  aurral/
├── immich-postgres/
└── ...
```

### Everything else — `/hdd3` in the example

The example layout reserves a third disk for Immich, Nextcloud and Vaultwarden:

```text
/hdd3/
├── immich/library/
├── nextcloud/data/
└── vaultwarden/data/
```

Adjust `UPLOAD_LOCATION`, `DB_DATA_LOCATION`, `NEXTCLOUD_ROOT` and `VAULTWARDEN_ROOT` in `.env` to match your disks.

---

## 🚀 Quick Start

### 1. Prerequisites

- A Linux host with [Docker Engine](https://docs.docker.com/engine/install/) and the [Compose v2 plugin](https://docs.docker.com/compose/install/linux/)
- At least one data disk, ideally separate disks for movies/TV and music
- `PUID` / `PGID` of the user that should own downloaded files (`id`)

```bash
docker --version
docker compose version
```

### 2. Clone and configure

```bash
git clone <this-repository-url> self-hosted-stack
cd self-hosted-stack

cp env.example .env
$EDITOR .env
```

At minimum, set:

- `DATA_ROOT`, `MUSIC_ROOT`, `CONFIG_ROOT`
- `PUID`, `PGID`, `TZ`
- `SOULSEEK_USERNAME`, `SOULSEEK_PASSWORD`, `SLSKD_API_KEY`
- `LIDARR_API_KEY`, `LASTFM_API_KEY`
- `HOMARR_SECRET_ENCRYPTION_KEY`
- `TAILSCALE_AUTHKEY`, `TAILSCALE_HOSTNAME`
- Immich: `UPLOAD_LOCATION`, `DB_DATA_LOCATION`, `DB_PASSWORD`
- `VAULTWARDEN_DOMAIN`

Generate random secrets with:

```bash
openssl rand -hex 32
```

### 3. Create the data layout

```bash
sudo mkdir -p \
  /hdd/torrents/{movies,tv,incomplete} \
  /hdd/media/{movies,tv} \
  /hdd2/torrents/{music,incomplete} \
  /hdd2/media/music \
  /hdd3/immich/library \
  /hdd3/nextcloud/data \
  /hdd3/vaultwarden/data \
  /srv/immich-postgres

# Match PUID/PGID from .env (example: 1000:1000)
sudo chown -R 1000:1000 /hdd /hdd2 /hdd3 /srv
```

> [!TIP]
> Verify that `torrents/` and `media/` live on the same device before relying on hardlinks:
> ```bash
> df -h /hdd/torrents /hdd/media
> df -h /hdd2/torrents /hdd2/media
> ```
> The `Filesystem` column must match within each pair.

### 4. Start the stack

```bash
docker compose pull
docker compose up -d
docker compose ps
```

Then open the services on your host, for example:

- Jellyfin — <http://localhost:8096>
- qBittorrent — <http://localhost:8080>
- Sonarr — <http://localhost:8989>
- Radarr — <http://localhost:7878>

> [!IMPORTANT]
> LinuxServer.io images generate a temporary qBittorrent password on first start. Read it with:
> ```bash
> docker compose logs qbittorrent | grep -i password
> ```
> Change it immediately in the Web UI.

---

## ⚙️ Configuration Reference

| Variable | Used by | Purpose |
|---|---|---|
| `DATA_ROOT` | qBittorrent, Sonarr, Radarr, Bazarr, Jellyfin | Movies/TV data root |
| `MUSIC_ROOT` | Lidarr, slskd, Soularr, Navidrome | Music data root |
| `CONFIG_ROOT` | All stateful services | App config/database root |
| `PUID`, `PGID` | LinuxServer.io images, Soularr, Navidrome | File ownership |
| `TZ` | Most services | Container timezone |
| `SOULSEEK_USERNAME`, `SOULSEEK_PASSWORD` | slskd | Soulseek account |
| `SLSKD_API_KEY` | slskd, Soularr | API authentication |
| `LIDARR_API_KEY` | Aurral | Lidarr API access |
| `LASTFM_API_KEY` | Aurral | Last.fm metadata/discovery |
| `HOMARR_SECRET_ENCRYPTION_KEY` | Homarr | Encrypts stored dashboard secrets |
| `TAILSCALE_AUTHKEY` | Tailscale | Joins the host to your tailnet |
| `TAILSCALE_HOSTNAME` | Tailscale | Machine name inside the tailnet |
| `WATCHTOWER_SCHEDULE` | Watchtower | Update cron (default daily 04:00) |
| `UPLOAD_LOCATION` | Immich server | Photo/video library |
| `DB_DATA_LOCATION` | Immich Postgres | Database files |
| `DB_USERNAME`, `DB_PASSWORD`, `DB_DATABASE_NAME` | Immich | Postgres credentials |
| `IMMICH_VERSION` | Immich | Image tag (`release` by default) |
| `NEXTCLOUD_ROOT` | Nextcloud | Data directory |
| `ND_LASTFM_APIKEY`, `ND_LASTFM_SECRET` | Navidrome | Optional Last.fm scrobbling |
| `VAULTWARDEN_ROOT` | Vaultwarden | Vault data |
| `VAULTWARDEN_DOMAIN` | Vaultwarden | Public HTTPS URL |

---

## 🧩 Recommended Setup Order

1. **qBittorrent** — set the default save paths to `/data/torrents/movies`, `/data/torrents/tv` and `/data/torrents/incomplete`.
2. **Prowlarr** — add indexers, then connect Sonarr, Radarr and Lidarr under *Settings → Apps*.
3. **Sonarr / Radarr** — add root folders `/data/media/tv` and `/data/media/movies`; add qBittorrent as a download client.
4. **Lidarr** — add root folder `/data/media/music`; add slskd (and/or qBittorrent) as a download client.
5. **Bazarr** — connect Sonarr and Radarr; choose subtitle languages and providers.
6. **Jellyfin** — add libraries pointing at `/data/media/movies`, `/data/media/tv` and `/data/media/music`.
7. **Jellyseerr** — sign in with Jellyfin, then connect Sonarr and Radarr.
8. **Navidrome** — point it at the music library, then create the admin account on first launch.
9. **slskd / Soularr** — log in to slskd, then configure Soularr in `/srv/soularr`.
10. **Aurral** — provide the Lidarr and Last.fm API keys; it shares the music root.
11. **Immich** — open `:2283` and follow the onboarding wizard.
12. **Nextcloud** — open `:8443` and create the admin account.
13. **Vaultwarden** — put it behind HTTPS, create the account, then close registration.
14. **Homarr / Portainer / Glances** — add widgets and monitoring.

> [!TIP]
> Configure apps **before** exposing them to the internet. Most *arr apps have no built-in authentication.

---

## 🔐 Remote Access & Security

- **Tailscale** runs with `network_mode: host` so the host joins your tailnet directly. Install the Tailscale client on your phone/laptop and use the machine's tailnet name instead of opening router ports.
- **No inbound port forwarding is required** for Tailscale access.
- **All published ports bind to `0.0.0.0`.** On a trusted LAN that is convenient; on an untrusted network, bind them to `127.0.0.1` and front them with a reverse proxy, or firewall them to your LAN/VPN only.
- **Never expose Portainer, qBittorrent or the *arr apps directly.** They are administrative interfaces.
- **Vaultwarden requires HTTPS.** Set `VAULTWARDEN_DOMAIN` to the exact public URL and terminate TLS in a reverse proxy such as [Caddy](https://caddyserver.com/docs/) or [Traefik](https://doc.traefik.io/traefik/).
- **Keep `.env` secret.** It is listed in `.gitignore`; do not force-add it.
- **No VPN for torrents/Soulseek.** Add one if your threat model requires it.

---

## 🔄 Updates

[Watchtower](https://github.com/nickfedor/watchtower) checks for new images daily at **04:00** (`WATCHTOWER_SCHEDULE`), removes old images, and includes stopped containers.

- **Aurral** is pinned to `2.10.0` and labelled `com.centurylinklabs.watchtower.enable=false`, so it is updated manually.
- **Immich** can require database migrations. Read the [release notes](https://github.com/immich-app/immich/releases) before jumping major versions.
- Manual update of the whole stack:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

To pause automatic updates temporarily:

```bash
docker compose stop watchtower
```

---

## 🛠 Maintenance

```bash
# Status and health
docker compose ps
docker compose logs -f --tail=100 <service>

# Restart one service
docker compose restart <service>

# Recreate one service after editing compose/.env
docker compose up -d <service>

# Validate the compose file
docker compose config

# Disk usage
docker system df
```

Back up at least:

- `CONFIG_ROOT` (`/srv`) — all app databases and settings
- `UPLOAD_LOCATION` and `DB_DATA_LOCATION` — Immich
- `NEXTCLOUD_ROOT` — Nextcloud files
- `VAULTWARDEN_ROOT` — password vault (**back this up securely**)

---

## 🩺 Troubleshooting

<details>
<summary><strong>Imports are copying instead of hardlinking</strong></summary>

The download client and the *arr app must see the same filesystem and the same path. Confirm both mounts use the same root (`DATA_ROOT` for movies/TV, `MUSIC_ROOT` for music) and that the folders are on the same device:

```bash
df -h /hdd/torrents /hdd/media
df -h /hdd2/torrents /hdd2/media
```

Check inodes after an import:

```bash
stat -c '%d %i %n' /hdd/torrents/movies/<file> /hdd/media/movies/<file>
```

Same device (`%d`) and same inode (`%i`) means the hardlink worked.
</details>

<details>
<summary><strong>Permission denied / files owned by the wrong user</strong></summary>

Set `PUID` and `PGID` in `.env` to the owner of your data directories:

```bash
id
sudo chown -R <uid>:<gid> /hdd /hdd2 /hdd3 /srv
```
</details>

<details>
<summary><strong>A port is already in use</strong></summary>

Find the conflict and change the **host** side of the mapping in `docker-compose.yml`:

```bash
sudo ss -tulpn | grep ':8080'
```
</details>

<details>
<summary><strong>Prowlarr cannot reach some indexers</strong></summary>

Prowlarr disables IPv6 inside the container via:

```yaml
sysctls:
  - net.ipv6.conf.all.disable_ipv6=1
```

Remove that block if your environment requires IPv6.
</details>

<details>
<summary><strong>Immich database will not start</strong></summary>

Check the logs and ensure `DB_DATA_LOCATION` is writable and on persistent storage:

```bash
docker compose logs database
docker compose logs immich-server
```
</details>

<details>
<summary><strong>Tailscale does not come up</strong></summary>

The container needs `/dev/net/tun` and `NET_ADMIN`/`NET_RAW` (already configured). Verify the auth key is valid and not expired, then check:

```bash
docker compose logs tailscale
```
</details>

---

## 📚 Upstream Projects & Documentation

### Core

- [Docker Compose documentation](https://docs.docker.com/compose/)
- [Docker Engine installation](https://docs.docker.com/engine/install/)
- [LinuxServer.io image documentation](https://docs.linuxserver.io/)
- [YAML specification](https://yaml.org/spec/)

### Downloads

- [qBittorrent](https://www.qbittorrent.org/) · [LinuxServer.io image](https://docs.linuxserver.io/images/docker-qbittorrent/)
- [slskd](https://slskd.org/) · [slskd on GitHub](https://github.com/slskd/slskd)
- [Soularr](https://github.com/mrusse08/soularr)
- [Soulseek network](https://www.slsknet.org/)

### Indexers & automation

- [Prowlarr](https://prowlarr.com/) · [LinuxServer.io image](https://docs.linuxserver.io/images/docker-prowlarr/)
- [Sonarr](https://sonarr.tv/) · [LinuxServer.io image](https://docs.linuxserver.io/images/docker-sonarr/)
- [Radarr](https://radarr.video/) · [LinuxServer.io image](https://docs.linuxserver.io/images/docker-radarr/)
- [Lidarr](https://lidarr.audio/) · [LinuxServer.io image](https://docs.linuxserver.io/images/docker-lidarr/)
- [Bazarr](https://github.com/morpheus65535/bazarr) · [LinuxServer.io image](https://docs.linuxserver.io/images/docker-bazarr/)

### Media

- [Jellyfin](https://jellyfin.org/docs/) · [LinuxServer.io image](https://docs.linuxserver.io/images/docker-jellyfin/)
- [Navidrome](https://www.navidrome.org/docs/)
- [Jellyseerr](https://docs.jellyseerr.dev/) · [GitHub](https://github.com/fallenbagel/jellyseerr)
- [Aurral](https://github.com/lklynet/aurral)
- [Last.fm API](https://www.last.fm/api)

### Photos, files & passwords

- [Immich](https://immich.app/docs/)
- [Nextcloud](https://docs.nextcloud.com/)
- [Vaultwarden wiki](https://github.com/dani-garcia/vaultwarden/wiki)

### Operations

- [Homarr](https://homarr.dev/docs/)
- [Portainer](https://docs.portainer.io/)
- [Glances](https://glances.readthedocs.io/)
- [Tailscale](https://tailscale.com/kb/)
- [Watchtower (nickfedor fork)](https://github.com/nickfedor/watchtower)
- [Caddy](https://caddyserver.com/docs/) · [Traefik](https://doc.traefik.io/traefik/)

---

<div align="center">

Built with 🐳 Docker Compose · Configure carefully, back up often.

</div>
