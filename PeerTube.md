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

Install PeerTube from scratch on a prepared guest. The installer handles downloading the release archive, setting up the directory structure, configuring the systemd service, and database initialization.

### Upgrade

1. **Protection** -- Snapshot or backup the PeerTube and DB guests
2. **Download new version** -- Fetches the release archive from GitHub
3. **Extract and link** -- Extracts to versioned directory, updates symlinks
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
