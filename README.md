<div align="center">

# 🏠 Self-Hosted Homelab Stack

A **modular Docker Compose stack** for media, photos, files, passwords and monitoring. Start with the core, then enable only the modules you need.

[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![LinuxServer.io](https://img.shields.io/badge/LinuxServer.io-images-2B2B2B?logo=linux&logoColor=white)](https://docs.linuxserver.io/)
[![Modular](https://img.shields.io/badge/modules-opt--in-4CAF50)](https://docs.docker.com/compose/profiles/)
[![YAML](https://img.shields.io/badge/config-YAML-CB171E?logo=yaml&logoColor=white)](https://yaml.org/)

</div>

---

## ✨ Why this stack is modular

Paths, credentials and module selection are not hard-coded to a particular machine or disk layout. The stack is split into a small always-on **core** and optional **modules** enabled with [Docker Compose profiles](https://docs.docker.com/compose/profiles/).

- Want just movies and TV? Run the core.
- Want music too? Add `--profile music`.
- Need photos, files or a password vault? Add those profiles.
- Don't want automatic updates or remote access? Leave those modules off.

Most services share one Docker bridge network, while Tailscale uses host networking so it can expose the host to your tailnet. Every path and secret is configurable through environment variables, so you decide where data lives.

> [!WARNING]
> This variant has **no VPN container**. qBittorrent and slskd connect directly to the internet, so torrent/Soulseek traffic and your public IP are visible to peers and your ISP. Add a VPN tunnel if that matters to you.

> [!NOTE]
> **Tested deployment:** this stack is tested on a **Tailscale tailnet**, with services reached over plain **HTTP inside the tailnet** (Tailscale encrypts traffic in transit). **HTTPS is used only for Vaultwarden**, because Bitwarden clients require it — for example with Tailscale HTTPS / `tailscale serve`. If you expose any service outside the tailnet, add TLS for that service too.

---

## 📦 Modules at a glance

| Module | Profile | Services | Storage variables |
|---|---|---|---|
| **Movies & TV** | *always on* | qBittorrent, Prowlarr, Sonarr, Radarr, Bazarr, Jellyfin, Jellyseerr | `DATA_ROOT`, `CONFIG_ROOT` |
| **Music** | `music` | Lidarr, slskd, Soularr, Navidrome, Aurral | `MUSIC_ROOT`, `CONFIG_ROOT` |
| **Photos** | `photos` | Immich server, Immich machine learning, Valkey, Postgres | `UPLOAD_LOCATION`, `DB_DATA_LOCATION` |
| **Files** | `files` | Nextcloud | `NEXTCLOUD_ROOT` |
| **Passwords** | `passwords` | Vaultwarden | `VAULTWARDEN_ROOT` |
| **Operations** | `ops` | Glances, Homarr, Portainer | `CONFIG_ROOT`, named volumes |
| **Auto-updates** | `updates` | Watchtower | — |
| **Remote access** | `networking` | Tailscale | `CONFIG_ROOT` |

### What each component does

| Component | Short explanation |
|---|---|
| **qBittorrent** | BitTorrent download client with a web UI; writes downloads into `DATA_ROOT`. |
| **slskd** | Modern Soulseek client and web UI; downloads music into `MUSIC_ROOT`. |
| **Soularr** | Bridge that watches Lidarr's wanted list and sends missing albums to slskd. |
| **Prowlarr** | Central indexer manager that syncs indexers to Sonarr, Radarr and Lidarr. |
| **Sonarr** | TV show library manager: monitors, downloads, renames and imports episodes. |
| **Radarr** | Movie library manager: monitors, downloads, renames and imports films. |
| **Lidarr** | Music library manager for albums and artists. |
| **Bazarr** | Subtitle manager for Sonarr and Radarr libraries. |
| **Jellyfin** | Free media server that streams movies, TV and music to your devices. |
| **Navidrome** | Lightweight music server with a web UI and Subsonic-compatible API. |
| **Jellyseerr** | Request portal where users ask for movies/TV; forwards to Sonarr/Radarr. |
| **Aurral** | Lidarr companion for music discovery and automated releases. |
| **Immich server** | Self-hosted photo/video backup and browsing server. |
| **Immich ML** | Machine-learning worker for Immich (smart search, faces, OCR). |
| **Valkey** | Redis-compatible in-memory cache used by Immich. |
| **Postgres** | Database for Immich's library metadata. |
| **Nextcloud** | Self-hosted file sync, sharing and collaboration platform. |
| **Vaultwarden** | Lightweight, Bitwarden-compatible password manager server. |
| **Glances** | Real-time system and container monitoring dashboard. |
| **Homarr** | Customisable dashboard that links to all your services. |
| **Portainer** | Web UI for managing Docker containers, images and volumes. |
| **Watchtower** | Periodically pulls new images and restarts updated containers. |
| **Tailscale** | WireGuard-based mesh VPN; joins the host to your private tailnet. |

Foundation pieces:

| Component | Short explanation |
|---|---|
| **`media_network`** | Shared Docker bridge network; most containers reach each other by service name. |
| **`portainer_data`** | Named volume that persists Portainer's own configuration. |
| **`model-cache`** | Named volume that caches downloaded Immich machine-learning models. |

### Port map

| Service | Port(s) | Purpose |
|---|---:|---|
| qBittorrent | `8080`, `6881` TCP/UDP | Web UI, torrent traffic |
| slskd | `5030`, `5031`, `50300` | Web UI, Soulseek, P2P |
| Soularr | `8265` | Web UI |
| Prowlarr | `9696` | Indexer manager |
| Sonarr | `8989` | TV management |
| Radarr | `7878` | Movie management |
| Lidarr | `8686` | Music management |
| Bazarr | `6767` | Subtitles |
| Jellyfin | `8096` | Media streaming |
| Navidrome | `4533` | Music streaming |
| Jellyseerr | `5055` | Media requests |
| Aurral | `3001` | Music discovery |
| Immich | `2283` | Photo library |
| Nextcloud | `8443` | Files |
| Vaultwarden | `3939` | Passwords |
| Glances | `61208` | Monitoring |
| Homarr | `7575` | Dashboard |
| Portainer | `9000`, `9443` | Container management |
| Tailscale | host network | Private mesh VPN |

All host ports bind to **all interfaces** by default. See [Security](#-security).

---

## 🚀 Quick start

### 1. Prerequisites

- Linux host with [Docker Engine](https://docs.docker.com/engine/install/) and the [Compose v2 plugin](https://docs.docker.com/compose/install/linux/)
- At least one data disk (more if you want separate movie/TV and music storage)
- Your user ID and group ID (`id -u`, `id -g`)

```bash
docker --version
docker compose version
```

### 2. Get the files

```bash
git clone <this-repository-url> homelab
cd homelab
cp env.example .env
```

Edit `.env` and set at minimum:

- `DATA_ROOT`, `MUSIC_ROOT`, `CONFIG_ROOT`
- `PUID`, `PGID`, `TZ`
- Credentials for the modules you plan to run

Generate secrets with:

```bash
openssl rand -hex 32
```

### 3. Choose where data lives

You are not locked into any drive layout. Choose one of these patterns, or adapt them to your environment:

<details open>
<summary><strong>One disk — simplest</strong></summary>

```dotenv
DATA_ROOT=/mnt/storage
MUSIC_ROOT=/mnt/storage
CONFIG_ROOT=/srv
```

```text
/mnt/storage/
├── torrents/{movies,tv,music,incomplete}/
├── media/{movies,tv,music}/
└── ...
/srv/                 # app configs
```

Everything is on one filesystem, so hardlinks work everywhere.
</details>

<details>
<summary><strong>Two disks — movies/TV and music separated</strong></summary>

```dotenv
DATA_ROOT=/mnt/media
MUSIC_ROOT=/mnt/music
CONFIG_ROOT=/srv
```

```text
/mnt/media/
├── torrents/{movies,tv,incomplete}/
└── media/{movies,tv}/

/mnt/music/
├── torrents/{music,incomplete}/
└── media/music/
```

Each download client and its *arr app stays within the same filesystem.
</details>

<details>
<summary><strong>SSD for configs, bulk storage for media</strong></summary>

```dotenv
DATA_ROOT=/mnt/bulk/media
MUSIC_ROOT=/mnt/bulk/music
CONFIG_ROOT=/opt/homelab/config
```

Keep app databases on the SSD for responsiveness and bulk media on larger disks.
</details>

> [!IMPORTANT]
> Hardlinks only work **within one filesystem**. For each pair — qBittorrent↔Radarr/Sonarr, and slskd↔Lidarr — the download client and the *arr app must mount the same root at the same internal path. This compose file already does that; just keep `torrents/` and `media/` on the same disk within each root.

Photos, files and passwords use separate variables:

```dotenv
UPLOAD_LOCATION=/mnt/photos/immich/library
DB_DATA_LOCATION=/srv/immich-postgres
NEXTCLOUD_ROOT=/mnt/files/nextcloud
VAULTWARDEN_ROOT=/mnt/vault/vaultwarden
```

### 4. Create the folders

Adapt the paths to your `.env`:

```bash
# Movies + TV
sudo mkdir -p /mnt/media/torrents/{movies,tv,incomplete}
sudo mkdir -p /mnt/media/media/{movies,tv}

# Music
sudo mkdir -p /mnt/music/torrents/{music,incomplete}
sudo mkdir -p /mnt/music/media/music

# Optional modules
sudo mkdir -p /mnt/photos/immich/library /srv/immich-postgres
sudo mkdir -p /mnt/files/nextcloud /mnt/vault/vaultwarden

# Match PUID/PGID from .env (only for directories dedicated to this stack)
sudo chown -R 1000:1000 /mnt/media /mnt/music /mnt/photos /mnt/vault /srv

# Nextcloud's official image runs as www-data (UID 33)
sudo chown -R 33:33 /mnt/files
```

Confirm hardlink compatibility:

```bash
df -h /mnt/media/torrents /mnt/media/media   # same filesystem?
df -h /mnt/music/torrents /mnt/music/media   # same filesystem?
```

### 5. Start the stack

Core only (movies & TV):

```bash
docker compose up -d
```

Core plus selected modules:

```bash
docker compose --profile music --profile photos up -d
```

Everything:

```bash
docker compose \
  --profile music --profile photos --profile files \
  --profile passwords --profile ops --profile updates \
  --profile networking up -d
```

Check status:

```bash
docker compose ps
```

> [!TIP]
> To enable modules for every command without typing `--profile`, add them to `.env`:
> ```dotenv
> COMPOSE_PROFILES=music,photos,updates
> ```

### 6. First-run checklist

- [ ] qBittorrent: read the temporary password from `docker compose logs qbittorrent`, then change it
- [ ] Prowlarr: add indexers and connect Sonarr/Radarr
- [ ] Sonarr/Radarr: add root folders and the qBittorrent download client
- [ ] Jellyfin: create the admin account and add libraries
- [ ] Jellyseerr: sign in with Jellyfin and link Sonarr/Radarr
- [ ] Optional modules: follow the module sections below

---

## 🧩 Module setup guides

### Movies & TV (core)

Services: **qBittorrent → Prowlarr → Sonarr/Radarr → Bazarr → Jellyfin → Jellyseerr**

qBittorrent, Sonarr, Radarr and Bazarr see `DATA_ROOT` as `/data`. Jellyfin sees `${DATA_ROOT}/media` as `/data/media`, plus the music library read-only under `/data/media/music`.

1. **qBittorrent** — open `:8080`. Get the temporary password:
   ```bash
   docker compose logs qbittorrent | grep -i password
   ```
   Set save paths to `/data/torrents/movies`, `/data/torrents/tv` and `/data/torrents/incomplete`.
2. **Prowlarr** — open `:9696`, add indexers, then *Settings → Apps* → add Sonarr and Radarr.
3. **Sonarr** — root folder `/data/media/tv`; download client qBittorrent at `http://qbittorrent:8080`.
4. **Radarr** — root folder `/data/media/movies`; same download client.
5. **Bazarr** — open `:6767`, connect Sonarr and Radarr, choose languages/providers.
6. **Jellyfin** — add libraries at `/data/media/movies` and `/data/media/tv`.
7. **Jellyseerr** — connect to Jellyfin, then add Sonarr/Radarr under settings.

> Keep `DATA_ROOT` as a single filesystem so imports become hardlinks instead of copies.

### Music (`--profile music`)

Services: **Lidarr, slskd, Soularr, Navidrome, Aurral**

Lidarr and Aurral mount `MUSIC_ROOT` at `/data`. slskd mounts the music download folders plus the library read-only, and Navidrome mounts `${MUSIC_ROOT}/media/music` read-only as `/music`.

1. Set in `.env`:
   ```dotenv
   SOULSEEK_USERNAME=...
   SOULSEEK_PASSWORD=...
   SLSKD_API_KEY=...        # openssl rand -hex 32
   LIDARR_API_KEY=...       # from Lidarr → Settings → General
   LASTFM_API_KEY=...       # https://www.last.fm/api/account/create
   ```
2. **Lidarr** (`:8686`) — root folder `/data/media/music`; add slskd as a download client.
3. **slskd** (`:5030`) — log in with your Soulseek account. It shares `${MUSIC_ROOT}/media/music` read-only and downloads to `${MUSIC_ROOT}/torrents/music`.
4. **Soularr** (`:8265`) — configure Lidarr + slskd connection details in the Soularr folder under `CONFIG_ROOT`. The web UI has no authentication and can reveal API keys, so keep it on your LAN/tailnet and never expose it publicly.
5. **Navidrome** (`:4533`) — create the admin account on first launch; it scans `/music`.
6. **Aurral** (`:3001`) — uses the Lidarr and Last.fm keys; it is pinned to `2.10.0` and excluded from Watchtower.

### Photos (`--profile photos`)

Services: **Immich server, Immich machine learning, Valkey, Postgres**

1. Set in `.env`:
   ```dotenv
   IMMICH_VERSION=release
   UPLOAD_LOCATION=/mnt/photos/immich/library
   DB_DATA_LOCATION=/srv/immich-postgres
   DB_USERNAME=immich
   DB_PASSWORD=a-strong-password
   DB_DATABASE_NAME=immich
   ```
2. Create the folders and start the profile.
3. Open `:2283` and complete Immich onboarding.
4. Read [Immich release notes](https://github.com/immich-app/immich/releases) before major upgrades — database migrations can be version-specific.

### Files (`--profile files`)

Service: **Nextcloud**

1. Set `NEXTCLOUD_ROOT` to the data directory.
2. Start the profile and open `:8443`.
3. Create the admin account during setup.

This is the single-container Nextcloud image (SQLite-backed). The official image runs as `www-data` (UID 33), not as `PUID`/`PGID`; if the volume is not writable, run `sudo chown -R 33:33 "$NEXTCLOUD_ROOT"`. For multi-user or larger deployments, consider adding a dedicated database and Redis following the [Nextcloud Docker documentation](https://github.com/nextcloud/docker).

> [!TIP]
> Nextcloud cannot skip major versions. Pin the image to a major tag (for example `nextcloud:35`) if you want to control upgrades instead of following `latest`.

### Passwords (`--profile passwords`)

Service: **Vaultwarden**

1. Set:
   ```dotenv
   VAULTWARDEN_ROOT=/mnt/vault/vaultwarden
   VAULTWARDEN_DOMAIN=https://vault.example.com
   ```
2. Put Vaultwarden behind HTTPS. The Bitwarden clients require TLS.
3. Create the account on first launch, then disable new sign-ups.

See the [Vaultwarden wiki](https://github.com/dani-garcia/vaultwarden/wiki) for SMTP, backups and admin settings.

### Operations (`--profile ops`)

- **Glances** (`:61208`) — host and container monitoring.
- **Homarr** (`:7575`) — dashboard; requires `HOMARR_SECRET_ENCRYPTION_KEY`.
- **Portainer** (`:9000`, `:9443`) — container management.

All three are administrative interfaces. Do not expose them directly to the internet.

### Auto-updates (`--profile updates`)

**Watchtower** checks daily at 04:00 (`WATCHTOWER_SCHEDULE`), removes old images and includes stopped containers.

- Aurral is pinned and labelled to opt out.
- Immich may need manual upgrades for database migrations.
- Most images track `latest`. Pin explicit tags in `docker-compose.yml` if you need reproducible upgrades.
- Manual update instead (include the same profiles you use):
  ```bash
  docker compose --profile music --profile photos pull
  docker compose --profile music --profile photos up -d
  docker image prune -f
  ```

### Remote access (`--profile networking`)

**Tailscale** uses `network_mode: host` and joins the Docker host to your tailnet. No router port forwarding is needed.

In the tested deployment, services are browsed over **HTTP on the tailnet**, and **Tailscale HTTPS is enabled only for Vaultwarden** (Bitwarden clients require TLS). Other services can keep using HTTP inside the tailnet; add a reverse proxy if you need HTTPS everywhere.

1. Create an auth key at <https://login.tailscale.com/admin/settings/keys>.
2. Set `TAILSCALE_AUTHKEY` and `TAILSCALE_HOSTNAME`.
3. Start the profile, then install the Tailscale client on your devices.
4. Access services by the machine's tailnet name, for example `http://homeserver:8096`.

This configuration does **not** advertise a subnet route. Add that yourself if you need to reach other LAN devices.

---

## ⚙️ Configuration reference

| Variable | Module | Purpose |
|---|---|---|
| `DATA_ROOT` | core | Movies/TV downloads + library |
| `MUSIC_ROOT` | music | Music downloads + library |
| `CONFIG_ROOT` | all | App configs and databases |
| `PUID`, `PGID` | most services | File ownership |
| `TZ` | most | Container timezone |
| `SOULSEEK_USERNAME`, `SOULSEEK_PASSWORD` | music | Soulseek account |
| `SLSKD_API_KEY` | music | slskd API authentication |
| `LIDARR_API_KEY` | music | Aurral → Lidarr access |
| `LASTFM_API_KEY` | music | Aurral metadata/discovery |
| `ND_LASTFM_APIKEY`, `ND_LASTFM_SECRET` | music | Optional Navidrome scrobbling |
| `HOMARR_SECRET_ENCRYPTION_KEY` | ops | Encrypts Homarr secrets |
| `TAILSCALE_AUTHKEY`, `TAILSCALE_HOSTNAME` | networking | Tailnet join + machine name |
| `WATCHTOWER_SCHEDULE` | updates | Update cron |
| `UPLOAD_LOCATION` | photos | Immich photo/video library |
| `DB_DATA_LOCATION` | photos | Immich Postgres data |
| `DB_USERNAME`, `DB_PASSWORD`, `DB_DATABASE_NAME` | photos | Immich database |
| `IMMICH_VERSION` | photos | Immich image tag |
| `NEXTCLOUD_ROOT` | files | Nextcloud data |
| `VAULTWARDEN_ROOT` | passwords | Vaultwarden data |
| `VAULTWARDEN_DOMAIN` | passwords | Public HTTPS URL |

---

## 🧰 Common commands

```bash
# Core only (no profiles enabled)
docker compose up -d

# Core + music + auto-updates
docker compose --profile music --profile updates up -d

# Enable modules permanently for this shell
export COMPOSE_PROFILES=music,photos,updates

# Stop only the music services (core keeps running)
docker compose --profile music stop lidarr slskd soularr navidrome aurral

# Remove only the music containers
docker compose --profile music rm -sf lidarr slskd soularr navidrome aurral

# Stop and remove everything you started (include every enabled profile)
docker compose \
  --profile music --profile photos --profile files \
  --profile passwords --profile ops --profile updates \
  --profile networking down

# Status, logs, validation
docker compose ps
docker compose logs -f --tail=100 <service>
docker compose config
```

> `docker compose down` only covers the core plus the profiles active on that command. To stop or remove a single module, name its services explicitly as shown above; to tear down the whole stack, include every profile you enabled.

---

## 🔐 Security

- **No VPN for downloads.** Add a VPN container/tunnel if your torrent or Soulseek traffic must be hidden.
- **All published ports bind to `0.0.0.0`.** On an untrusted network, bind them to `127.0.0.1` and use a reverse proxy, or firewall them to LAN/VPN only.
- **Never expose Portainer, qBittorrent, Soularr or the *arr apps directly.** They are admin interfaces or lack authentication.
- **Vaultwarden requires HTTPS.** Use Tailscale HTTPS (`tailscale serve`) or terminate TLS with [Caddy](https://caddyserver.com/docs/) / [Traefik](https://doc.traefik.io/traefik/).
- **Tailscale is optional** but strongly recommended over opening router ports.
- **Keep `.env` private.** It is ignored by Git; never force-add it.

---

## 💾 Backups

Back up at least:

| What | Where |
|---|---|
| App configs and databases | `CONFIG_ROOT` (`/srv` in the examples) |
| Immich library + database | `UPLOAD_LOCATION`, `DB_DATA_LOCATION` |
| Nextcloud files | `NEXTCLOUD_ROOT` |
| Vaultwarden vault | `VAULTWARDEN_ROOT` |

Bulk media can usually be re-downloaded; configs and vault data cannot. Test restores.

---

## 🩺 Troubleshooting

<details>
<summary><strong>Imports copy instead of hardlink</strong></summary>

The download client and *arr app must share the same root and filesystem. Check:

```bash
df -h /path/to/torrents /path/to/media
stat -c '%d %i %n' /path/to/torrents/file /path/to/media/file
```

Same device (`%d`) and inode (`%i`) means the hardlink worked.
</details>

<details>
<summary><strong>Permission denied</strong></summary>

Set `PUID`/`PGID` to the owner of your data and fix ownership:

```bash
id
sudo chown -R <uid>:<gid> /your/data /your/config
```

Nextcloud is the exception: its official image runs as `www-data` (UID 33), so use `sudo chown -R 33:33 "$NEXTCLOUD_ROOT"` for that module.
</details>

<details>
<summary><strong>Port already in use</strong></summary>

```bash
sudo ss -tulpn | grep ':8080'
```

Change the **host** side of the port mapping in `docker-compose.yml`.
</details>

<details>
<summary><strong>A profile is not starting</strong></summary>

Profiles must be active on the command line or via `COMPOSE_PROFILES`:

```bash
docker compose --profile music ps
docker compose --profile music up -d
```
</details>

<details>
<summary><strong>Immich database fails to start</strong></summary>

Ensure `DB_DATA_LOCATION` exists and is writable, then check logs:

```bash
docker compose --profile photos logs database
docker compose --profile photos logs immich-server
```
</details>

<details>
<summary><strong>Watchtower reports an API version error</strong></summary>

`DOCKER_API_VERSION=1.55` is pinned in `docker-compose.yml` for hosts that need it. If your Docker daemon uses a different API version, adjust or remove that variable, then recreate the container:

```bash
docker compose --profile updates up -d watchtower
```
</details>

<details>
<summary><strong>Tailscale does not connect</strong></summary>

The container needs `/dev/net/tun` and `NET_ADMIN`/`NET_RAW` (already configured). Verify the auth key is valid:

```bash
docker compose --profile networking logs tailscale
```
</details>

---

## 📚 Upstream projects & documentation

### Core

- [Docker Compose](https://docs.docker.com/compose/) · [Profiles](https://docs.docker.com/compose/profiles/) · [Docker Engine](https://docs.docker.com/engine/install/)
- [LinuxServer.io images](https://docs.linuxserver.io/)

### Movies & TV

- [qBittorrent](https://www.qbittorrent.org/) · [LinuxServer.io image](https://docs.linuxserver.io/images/docker-qbittorrent/)
- [Prowlarr](https://prowlarr.com/) · [LinuxServer.io image](https://docs.linuxserver.io/images/docker-prowlarr/)
- [Sonarr](https://sonarr.tv/) · [LinuxServer.io image](https://docs.linuxserver.io/images/docker-sonarr/)
- [Radarr](https://radarr.video/) · [LinuxServer.io image](https://docs.linuxserver.io/images/docker-radarr/)
- [Bazarr](https://github.com/morpheus65535/bazarr) · [LinuxServer.io image](https://docs.linuxserver.io/images/docker-bazarr/)
- [Jellyfin](https://jellyfin.org/docs/) · [LinuxServer.io image](https://docs.linuxserver.io/images/docker-jellyfin/)
- [Jellyseerr](https://docs.seerr.dev/) · [GitHub](https://github.com/fallenbagel/jellyseerr)

### Music

- [Lidarr](https://lidarr.audio/) · [LinuxServer.io image](https://docs.linuxserver.io/images/docker-lidarr/)
- [slskd](https://slskd.org/) · [GitHub](https://github.com/slskd/slskd)
- [Soularr](https://github.com/mrusse/soularr)
- [Soulseek](https://www.slsknet.org/)
- [Navidrome](https://www.navidrome.org/docs/)
- [Aurral](https://github.com/lklynet/aurral)
- [Last.fm API](https://www.last.fm/api)

### Photos, files & passwords

- [Immich](https://docs.immich.app/) · [Releases](https://github.com/immich-app/immich/releases)
- [Nextcloud](https://docs.nextcloud.com/) · [Docker image](https://github.com/nextcloud/docker)
- [Vaultwarden](https://github.com/dani-garcia/vaultwarden/wiki)

### Operations

- [Glances](https://glances.readthedocs.io/)
- [Homarr](https://homarr.dev/docs/)
- [Portainer](https://docs.portainer.io/)
- [Watchtower (maintained fork)](https://github.com/nicholas-fedor/watchtower)
- [Tailscale](https://tailscale.com/kb/)
- [Caddy](https://caddyserver.com/docs/) · [Traefik](https://doc.traefik.io/traefik/)

---

<div align="center">

Choose your modules, configure the paths, and start the stack. 🐳

</div>
