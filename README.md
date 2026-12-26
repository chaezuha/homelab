# Homelab
Personal homelab running 8 self-hosted services in Docker, accessible remotely via [Tailscale](https://tailscale.com/).

## Specs
| Component | Details |
|-----------|---------|
| CPU | AMD Ryzen 5 5600X (6c/12t) |
| GPU | AMD Radeon RX 6500 XT |
| RAM | 16 GB |
| Storage | 500 GB SSD |
| OS | Ubuntu 24.04 LTS |

## Services
| Service | Description |
|---------|-------------|
| [Homepage](https://gethomepage.dev/) | Dashboard for the homelab |
| [Jellyfin](https://jellyfin.org/) | Media server |
| [Minecraft](https://www.minecraft.net/) | Game servers |
| [Nextcloud](https://nextcloud.com/) | Self-hosted cloud storage and collaboration |
| [Pi-hole](https://pi-hole.net/) | Network-wide DNS filtering and ad blocking |
| [playit.gg](https://playit.gg/) | IP tunneling for game servers |
| [Syncthing](https://syncthing.net/) | Continuous file sync between machines |
| [Uptime Kuma](https://uptime.kuma.pet/) | Self-hosted uptime monitoring |

## Minecraft servers
Usually one server runs at a time, sometimes with a vanilla one alongside it.

| Folder | Contents |
|--------|----------|
| `minecraft/<name>/` | Current servers |
| `minecraft/templates/` | Starting points: `vanilla` (Paper) and `modded` (CurseForge) |
| `minecraft/archive/` | Compose files of servers I used to run. Worlds aren't in Git |

To start a new server:
```bash
cp -r minecraft/templates/modded minecraft/my-server
```

1. Edit the lines marked `CHANGE` in its `compose.yaml`.
2. For modded, add a `.env` with `CF_API_KEY`.
3. Run `docker compose up -d` in the new folder.

To archive one, run this on the server so the world moves with it:
```bash
cd minecraft && mkdir -p archive
(cd my-server && docker compose down) && git mv my-server archive/my-server
```

Most archived servers don't pin a version. Before starting one again, set `VERSION` or `CF_FILE_ID` to match its world, or it may upgrade.

## Scheduled jobs
Cron jobs on the host, mostly [rclone](https://rclone.org/) syncs to [Filen](https://filen.io/) cloud storage. The crontabs live in [`cron/`](cron/).

| Schedule | User | Job |
|----------|------|-----|
| Every 5 min | harley | Update the NextDNS linked IP |
| Every 5 min | root | Nextcloud `occ files:scan --all` |
| Every 6 h (:00) | harley | Filen `/Archive` → `/srv/filen-archive` (mounted read-only in Nextcloud) |
| Every 6 h (:30) | root | Nextcloud files → Filen `/Active` |
| Every 6 h (:45) | harley | Syncthing `documents` → Filen `/Syncthing` |

rclone logs are written to `~/logs/`.

To restore on a new machine, first create `cron/.env` with the NextDNS values (it isn't in Git):
```bash
cp cron/.env.example cron/.env
chmod 600 cron/.env
nano cron/.env
```

Then install both crontabs. This replaces any existing ones:
```bash
sudo crontab cron/root.crontab
crontab cron/harley.crontab
```
