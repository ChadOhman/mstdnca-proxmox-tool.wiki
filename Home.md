# Mastdon Canada Management Tool

A datacenter-wide administration tool for Proxmox environments. Runs as an LXC container and provides a web interface for managing APT updates, services, SSH terminals, UniFi network devices, and application upgrades across all your Proxmox hosts, VMs, and CTs.

## Features

- **Datacenter-wide update scanning** — Scan all hosts, VMs, and CTs for available APT updates with severity detection
- **Web SSH terminal** — Browser-based SSH sessions with real-time collaboration and session sharing
- **Service monitoring** — Track and manage PostgreSQL, Redis, Sidekiq, Jitsi, Prometheus, and more
- **Application upgrade automation** — One-click upgrades for Mastodon (glitch-soc), Ghost, PeerTube, Elk, and Jitsi Meet
- **Jibri recording & streaming** — OBS-like recording and RTMP live streaming for Jitsi Meet with SMB storage
- **UniFi network visibility** — View devices and clients, traffic logs with GeoIP enrichment, device restart
- **Prometheus integration** — Built-in metrics endpoint and exporter installation management
- **Scheduled scans & auto-updates** — Configurable scan intervals and maintenance windows
- **4-tier role-based access control** — Super Admin, Admin, Operator, and Viewer roles with tag-based guest filtering
- **Encrypted credential storage** — SSH passwords and keys encrypted at rest with Fernet
- **Cloudflare Zero Trust** — Optional SSO authentication via Cloudflare Access
- **Local network bypass** — Trusted subnets skip authentication for seamless LAN access
- **Discord notifications** — Webhook alerts for updates, upgrades, and security events
- **Real-time collaboration** — See who's online, share terminal sessions, cursor co-presence
- **Self-updating** — Check for and apply updates from the web UI

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Backend | Python 3.13, Flask 3.1, SQLAlchemy, APScheduler |
| Frontend | Bootstrap 5.3.3 (dark theme), htmx 2.0.4, xterm.js |
| Database | SQLite |
| Connections | proxmoxer (Proxmox API), paramiko (SSH), UniFi Controller API |
| Security | Fernet encryption, PyJWT (Cloudflare Access), 4-tier RBAC |
| Production | gunicorn with gevent worker |

## System Requirements

- **OS:** Debian 12 or Ubuntu 22.04+ (LXC container or VM)
- **Python:** 3.11+
- **Resources:** 1 GB RAM, 8 GB disk, 2 CPU cores (minimum)

## Quick Start

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/ChadOhman/mstdnca-proxmox-tool/main/create-ct.sh)" -- \
  --hostname lambnet \
  --storage local-lvm \
  --ip dhcp
```

See [Installation](Installation) for detailed setup instructions.

## Documentation

| Page | Description |
|------|-------------|
| [Installation](Installation) | Automated and manual setup, first login |
| [Configuration](Configuration) | Proxmox hosts, credentials, scans, notifications, UniFi |
| [Authentication](Authentication) | Login, Cloudflare Zero Trust, local network bypass |
| [User Management](User-Management) | Roles, permissions, tags, access control |
| [Guests](Guests) | VM/CT management, scanning, updates, snapshots, backups |
| [Hosts](Hosts) | Proxmox host management, discovery, host updates |
| [SSH Terminal](SSH-Terminal) | Web terminal, session sharing, collaboration |
| [Services](Services) | Service monitoring, PostgreSQL, Redis, Sidekiq management |
| [Application Upgrades](Application-Upgrades) | Mastodon, Ghost, PeerTube, Elk, Jitsi upgrades |
| [Jitsi Meet](Jitsi-Meet) | Jitsi install, upgrade, Cloudflare Zero Trust, Secure Domain |
| [Jibri](Jibri) | Recording & RTMP streaming for Jitsi Meet |
| [Mastodon](Mastodon) | Mastodon (glitch-soc) upgrade automation |
| [Ghost](Ghost) | Ghost CMS upgrade automation |
| [PeerTube](PeerTube) | PeerTube install and upgrade automation |
| [Elk](Elk) | Elk Mastodon web client management |
| [Prometheus App](Prometheus-App) | Prometheus install, upgrade, scrape config |
| [Unpoller](Unpoller) | UniFi Prometheus exporter management |
| [UniFi Integration](UniFi-Integration) | Network devices, clients, traffic logs, GeoIP |
| [Prometheus](Prometheus) | Metrics endpoint, exporter management |
| [API Reference](API-Reference) | REST API endpoints |
| [Architecture](Architecture) | System design, database, background jobs |
| [Development](Development) | Testing, linting, CI, code patterns |
| [Deployment](Deployment) | Production setup, systemd, reverse proxy, self-updating |
| [Troubleshooting](Troubleshooting) | Common issues and diagnostic commands |

## License

GNU General Public License v3.0