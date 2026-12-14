# Mastodon Canada Administration Tool

A datacenter-wide administration tool for Proxmox environments. Runs as an LXC container and provides a web interface for managing APT updates, services, SSH terminals, UniFi network devices, and application upgrades across all your Proxmox hosts, VMs, and CTs.

## Features

- **Datacenter-wide update scanning** — Scan all hosts, VMs, and CTs for available APT updates with severity detection
- **Web SSH terminal** — Browser-based SSH sessions with real-time collaboration and session sharing
- **Service monitoring** — Track and manage PostgreSQL, Redis, Sidekiq, Jitsi, Prometheus, and more
- **Application upgrade automation** — One-click upgrades for Mastodon (glitch-soc), Ghost, PeerTube, Elk, and Jitsi Meet
- **Jibri recording & streaming** — OBS-like recording and RTMP live streaming for Jitsi Meet with SMB storage
- **UniFi network visibility** — View devices and clients, traffic logs with GeoIP enrichment, device restart
- **Prometheus integration** — Built-in metrics endpoint and exporter installation management
- **Guest creation** — Create new containers and VMs on a Proxmox node from the tool, with a live task log
- **Scheduled scans & auto-updates** — Configurable scan intervals and maintenance windows
- **AI assistant** — Chat sidebar backed by the Claude API with permission-scoped tools: live guest and host resources, snapshots, backups, node updates, IPMI, UniFi lookups, and confirmed power/service actions
- **Mastodon & PeerTube moderation** — Reports with post and account actions, account lookup by handle/email/IP, watched-account alerts, welcome and reporter DMs, 2FA and password resets, and a moderator-visible activity log
- **Role-based access control** — Super Admin, Admin, Operator, Viewer and Moderator roles, 22 permission flags, tag-based guest filtering, and tag-scoped host power control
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
| Security | Fernet encryption, PyJWT (Cloudflare Access), role-based access control |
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
| [Moderation](Moderation) | Mastodon/PeerTube moderation: reports, lookup, alerts, DMs, activity log |
| [AI Assistant](AI-Assistant) | Chat sidebar, tool catalogue, permissions, two-phase confirmation |
| [Jitsi Meet](Jitsi-Meet) | Jitsi install, upgrade, Cloudflare Zero Trust, Secure Domain |
| [Jibri](Jibri) | Recording & RTMP streaming for Jitsi Meet |
| [UniFi Integration](UniFi-Integration) | Network devices, clients, traffic logs, GeoIP |
| [Prometheus](Prometheus) | Metrics endpoint, exporter management |
| [API Reference](API-Reference) | Internal REST API endpoints (web UI) |
| [Mobile API](Mobile-API) | Mobile app REST API (JWT auth, 13 endpoints) |
| [Architecture](Architecture) | System design, database, background jobs |
| [Development](Development) | Testing, linting, CI, code patterns |
| [Deployment](Deployment) | Production setup, systemd, reverse proxy, self-updating |
| [Troubleshooting](Troubleshooting) | Common issues and diagnostic commands |

## License

GNU General Public License v3.0