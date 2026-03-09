# Installation

## Option 1: Automated CT Creation

Run this on any Proxmox host to create a ready-to-use LXC container:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/ChadOhman/mstdnca-proxmox-tool/main/create-ct.sh)" -- \
  --hostname lambnet \
  --storage local-lvm \
  --memory 1024 \
  --disk 8 \
  --cores 2 \
  --bridge vmbr0 \
  --ip dhcp
```

### With a Static IP

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/ChadOhman/mstdnca-proxmox-tool/main/create-ct.sh)" -- \
  --hostname lambnet \
  --ip 10.0.0.100/24 \
  --gateway 10.0.0.1
```

### With Cloudflare Tunnel Support

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/ChadOhman/mstdnca-proxmox-tool/main/create-ct.sh)" -- \
  --hostname lambnet \
  --ip dhcp \
  --cloudflared
```

### CT Creation Options

| Flag | Default | Description |
|------|---------|-------------|
| `--ctid <ID>` | Next available | Proxmox CT ID |
| `--hostname <NAME>` | `lambnet` | CT hostname |
| `--storage <STORE>` | `local-lvm` | Storage for CT rootfs |
| `--template <PATH>` | Auto-download Debian 12 | CT template path |
| `--memory <MB>` | `1024` | Memory allocation |
| `--disk <GB>` | `8` | Disk size |
| `--cores <N>` | `2` | CPU cores |
| `--bridge <BRIDGE>` | `vmbr0` | Network bridge |
| `--ip <IP/CIDR>` | `dhcp` | Static IP or `dhcp` |
| `--gateway <GW>` | — | Gateway (required for static IP) |
| `--password <PASS>` | Random | CT root password |
| `--version <TAG>` | `main` | Install a specific version tag |
| `--cloudflared` | Off | Also install cloudflared |

## Option 2: Manual Setup

Create a Debian 12 or Ubuntu 22.04+ CT in Proxmox, then inside the CT:

```bash
apt-get update && apt-get install -y git
git clone https://github.com/ChadOhman/mstdnca-proxmox-tool.git /tmp/lambnet
cd /tmp/lambnet && bash setup.sh
```

### What setup.sh Does

The setup script performs these steps:

1. **Install system dependencies** — Python 3, pip, venv, git, curl
2. **Clone the repository** to `/opt/lambnet` (or update if already present)
3. **Create Python virtual environment** and install dependencies
4. **Create data directories** — `/var/lib/lambnet` (database/backups) and `/etc/lambnet` (encryption keys)
5. **Generate encryption keys** — Fernet key for credential encryption and Flask session secret
6. **Initialize database** — Creates SQLite database with schema and default admin user
7. **Create systemd service** — `lambnet-update-manager.service` with gunicorn (gevent worker, single process)
8. **Install cloudflared** (optional, with `--cloudflared` flag)

### Setup Script Options

| Flag | Description |
|------|-------------|
| `--version <TAG>` | Checkout a specific version tag (default: main branch) |
| `--cloudflared` | Also install cloudflared for Cloudflare Zero Trust tunnel |

## First Login

Once deployed, open `http://<CT-IP>:5000` in your browser.

- **Username:** `admin`
- **Password:** `admin`

**Change the default password immediately** via the user dropdown menu > Change Password.

## Next Steps

1. **[Configuration](Configuration)** — Add Proxmox hosts, credentials, and configure scanning
2. **[Authentication](Authentication)** — Set up Cloudflare Zero Trust or local network bypass
3. **[User Management](User-Management)** — Create additional users and configure roles

## Updating

See [Deployment — Self-Updating](Deployment#self-updating) for instructions on updating to the latest version.