# Elk

The tool provides install and upgrade automation for [Elk](https://elk.zone/), a modern Mastodon web client. Navigate to **Applications > Elk** to access all features.

All operations require the `can_update` permission.

## Configuration

| Field | Description |
|-------|-------------|
| **Elk Guest** | The VM/CT running Elk |
| **Elk User** | System user running Elk (default: `elk`) |
| **Install Directory** | Path to Elk installation (default: `/opt/elk`) |
| **Elk URL** | Public URL of the Elk instance |
| **Instance URL** | Mastodon instance URL that Elk connects to |
| **Deploy Method** | `docker` or `bare-metal` |
| **Current Version** | Installed version |
| **Protection Type** | `Snapshot` or `Backup` |
| **Backup Storage** | Proxmox storage target |
| **Backup Mode** | `Snapshot`, `Suspend`, or `Stop` |
| **Auto-Upgrade** | Automatically upgrade on new releases |

## Deploy Methods

### Docker
- Pulls the latest Docker image
- Restarts the Docker container

### Bare-Metal
- Git pull from the Elk repository
- Installs dependencies (`pnpm install`)
- Builds the application (`pnpm build`)
- Restarts the service

## Capabilities

- **Fresh Install** -- Install Elk from scratch on a prepared guest
- **Upgrade** -- Upgrade an existing installation to the latest version
- **Version Detection** -- Auto-detect the installed version

## Pre-flight Checks

- Elk guest configured with valid IP
- SSH connectivity
- Installation directory exists
- Deploy method validated (docker or bare-metal)
- Service status check

## Release Checking

Polls the Elk GitHub repository for new releases.
