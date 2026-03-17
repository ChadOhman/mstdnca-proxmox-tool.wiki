# PeerTube

The tool provides install and upgrade automation for [PeerTube](https://joinpeertube.org/) federated video hosting. Navigate to **Applications > PeerTube** to access all features.

All operations require the `can_update` permission.

## Configuration

| Field | Description |
|-------|-------------|
| **PeerTube Guest** | The VM/CT running PeerTube |
| **PostgreSQL Guest** | The VM/CT running the PeerTube database |
| **PeerTube User** | System user running PeerTube (default: `peertube`) |
| **Database Name** | PostgreSQL database name (default: `peertube`) |
| **Install Directory** | Path to PeerTube (default: `/var/www/peertube`) |
| **PeerTube URL** | Public URL of the PeerTube instance |
| **DB Host** | PostgreSQL host for PeerTube |
| **DB Password** | PostgreSQL password (encrypted at rest with Fernet) |
| **Current Version** | Installed version (auto-detected) |
| **Protection Type** | `Snapshot` or `Backup` |
| **Backup Storage** | Proxmox storage target |
| **Backup Mode** | `Snapshot`, `Suspend`, or `Stop` |
| **Auto-Upgrade** | Automatically upgrade on new releases |

## Capabilities

### Fresh Install

Install PeerTube from scratch on a prepared guest:

1. **System packages** -- Installs curl, ffmpeg, python3, unzip, redis-server
2. **Node.js** -- Installs via NodeSource if missing (version 18.x)
3. **Yarn** -- Installs if missing
4. **PostgreSQL setup** -- On the DB guest: creates user, database, and extensions (`pg_trgm`, `unaccent`)
5. **System user** -- Creates `peertube` user with no login shell
6. **Directory structure** -- Creates `/var/www/peertube/{versions,storage,config}`
7. **Download & extract** -- Latest release ZIP from GitHub into versioned directory
8. **Dependencies** -- `npm install --legacy-peer-deps`
9. **Configuration** -- Generates `production.yaml` with database, Redis, storage, and webserver settings
10. **TCP tuning** -- Applies kernel parameters optimized for video streaming
11. **Systemd service** -- Creates and enables `peertube.service`
12. **Start & verify** -- Starts PeerTube and confirms service is running

### Upgrade

1. **Protection** -- Snapshot or backup the PeerTube and DB guests
2. **Download new version** -- Fetches the release archive from GitHub
3. **Extract and link** -- Extracts to versioned directory, updates `peertube-latest` symlink
4. **Install dependencies** -- `yarn install --production`
5. **Restart PeerTube** -- Restarts the systemd service
6. **Verify** -- Confirms service is running

## Pre-flight Checks

- PeerTube and DB guests configured with valid IPs
- SSH connectivity to both guests
- PeerTube installation directory exists
- PeerTube service status
- Database connectivity

## Version Detection

Reads the installed version from `package.json` in the PeerTube installation directory.

## Release Checking

Polls the PeerTube GitHub repository for new releases. Supports semantic version comparison including pre-release tags.

## Security

The DB password is encrypted using Fernet before storage. It is never logged or exposed in the UI.
