# Application Upgrades

The tool automates upgrades for several self-hosted applications. Each has a dedicated page with configuration, version checking, pre-flight validation, and one-click upgrade execution.

All upgrade operations require the `can_update` permission.

## Supported Applications

| Application | Description |
|-------------|-------------|
| **Mastodon** (glitch-soc) | Federated social media server |
| **Ghost** | Publishing and CMS platform |
| **PeerTube** | Federated video hosting |
| **Elk** | Mastodon web client |
| **[[Jitsi Meet]]** | Video conferencing (install, upgrade, Cloudflare Zero Trust, Secure Domain) |
| **[[Jibri]]** | Recording & RTMP streaming for Jitsi Meet conferences |
| **[[Prometheus App|Prometheus-App]]** | Prometheus monitoring server install and management |
| **[[Unpoller]]** | UniFi Prometheus exporter |

## Common Workflow

Each application upgrade follows the same general pattern:

1. **Configure** — Select the guest(s) running the application, set version info, and configure options
2. **Check for Updates** — Query GitHub releases (or npm for Ghost) for new versions
3. **Pre-flight Checks** — Validate SSH connectivity, disk space, service health, and other prerequisites
4. **Upgrade** — Execute the upgrade sequence as a background job with streaming output
5. **Notifications** — Discord notifications are sent when an upgrade starts and when it completes (success or failure)

### Protection Gating

Before upgrading, the tool can create a Proxmox snapshot or backup of the application guest(s) as a safety measure. This is configurable per-application with options:
- **Snapshot** — Quick Proxmox snapshot (default)
- **Backup** — Full Proxmox backup
- **Skip** — No protection (not recommended)

### Auto-Upgrades

Each application can be configured to upgrade automatically when a new release is detected. The background scheduler checks for new releases periodically and triggers the upgrade sequence if enabled.

## Mastodon (glitch-soc)

See the dedicated **[[Mastodon]]** page for full documentation.

Navigate to **Mastodon** to configure and upgrade your Mastodon instance.

### Configuration

| Field | Description |
|-------|-------------|
| Mastodon App Guest | The VM/CT running Puma and Sidekiq |
| Second App Guest | Optional second application server |
| PostgreSQL Guest | The VM/CT running your database |
| PGBouncer Host/Port | Normal DB connection via PGBouncer |
| Direct DB Host/Port | Direct PostgreSQL connection (used during migrations) |
| Current Version | Your installed Mastodon version |
| DB Version | PostgreSQL version (auto-detected) |
| Protection Type | Snapshot, backup, or skip |
| Auto-Upgrade | Enable automatic upgrades on new releases |

### Upgrade Sequence

The Mastodon upgrade performs these steps:

1. **Create snapshots** of both app and database guests via Proxmox API
2. **Stop services** — Puma and Sidekiq
3. **`git stash`** to save local customizations
4. **Swap `.env.production`** — Change DB_HOST/DB_PORT from PGBouncer to direct PostgreSQL
5. **`git pull`** to fetch the latest glitch-soc code
6. **`git stash pop`** to restore local customizations
7. **`bundle install`** and **`yarn install`** — Install dependencies
8. **Pre-deployment migrations** — `RAILS_ENV=production bundle exec rails db:migrate`
9. **Asset precompilation** — `RAILS_ENV=production bundle exec rails assets:precompile`
10. **Restart services** — Reload Puma and Sidekiq
11. **Cache clear** and **post-deployment migrations**
12. **Restore `.env.production`** — Switch back to PGBouncer
13. **Final service restart**

### Version Detection

Click **Detect Versions** to automatically detect the currently installed Mastodon version and PostgreSQL version via SSH.

## Ghost

See the dedicated **[[Ghost]]** page for full documentation.

Navigate to **Ghost** to manage your Ghost CMS instance.

### Configuration

| Field | Description |
|-------|-------------|
| Ghost Guest | The VM/CT running Ghost |
| Ghost Install Directory | Path to the Ghost installation (default: `/var/www/ghost`) |
| Current Version | Your installed Ghost version (auto-detected) |
| Protection Type | Snapshot, backup, or skip |
| Auto-Upgrade | Enable automatic upgrades |

### Upgrade Process

1. Create protection (snapshot/backup) of the guest
2. Stop Ghost service
3. Run `ghost update` via the Ghost CLI
4. Restart Ghost service
5. Verify service health

## PeerTube

See the dedicated **[[PeerTube]]** page for full documentation.

Navigate to **PeerTube** to manage your PeerTube instance.

### Configuration

| Field | Description |
|-------|-------------|
| PeerTube Guest | The VM/CT running PeerTube |
| PeerTube User | System user running PeerTube (default: `peertube`) |
| Install Directory | Path to PeerTube installation |
| Current Version | Installed version (auto-detected) |
| DB Password | PostgreSQL password (encrypted at rest) |
| Protection Type | Snapshot, backup, or skip |
| Auto-Upgrade | Enable automatic upgrades |

### Capabilities

- **Upgrade** — Upgrade an existing PeerTube installation to the latest release
- **Fresh Install** — Install PeerTube from scratch on a prepared guest

## Elk

See the dedicated **[[Elk]]** page for full documentation.

Navigate to **Elk** to manage the Elk Mastodon web client.

### Configuration

| Field | Description |
|-------|-------------|
| Elk Guest | The VM/CT running Elk |
| Deploy Method | `docker` or `bare-metal` |
| Install Directory | Path to Elk installation |
| Current Version | Installed version |
| Protection Type | Snapshot, backup, or skip |
| Auto-Upgrade | Enable automatic upgrades |

## Jitsi Meet

Navigate to **Jitsi** for the most feature-rich upgrade automation. See the dedicated **[[Jitsi Meet]]** page for full documentation.

### Configuration

| Field | Description |
|-------|-------------|
| Jitsi Guest | The VM/CT running Jitsi Meet |
| Hostname | Fully qualified domain name for the Jitsi instance |
| TLS Certificate | Let's Encrypt, self-signed, or custom |
| Current Version | Installed version |
| Protection Type | Snapshot, backup, or skip |
| Auto-Upgrade | Enable automatic upgrades |

### Additional Jitsi Features

Beyond standard upgrades, the Jitsi page supports:

| Feature | Description |
|---------|-------------|
| **Cloudflare Zero Trust** | TCP-only or hybrid mode for Cloudflare Tunnel |
| **Secure Domain** | Authenticated room creation with anonymous guest access |
| **Prometheus Scraping** | JVB REST API metrics endpoint |
| **Certificate Management** | Self-signed, Let's Encrypt, or custom certificates |

## Jibri (Recording & Streaming)

Navigate to **Jibri** to manage recording and RTMP streaming for Jitsi Meet. See the dedicated **[[Jibri]]** page for full documentation.

Jibri runs on a **separate VM** (not LXC) and provides:
- On-demand conference recording with OBS-like start/stop controls
- RTMP live streaming to YouTube, Twitch, or custom endpoints
- Direct SMB/CIFS mount for recording storage
- Recording file management (list, download, delete)

## Shared Helpers

All upgrade modules use shared utilities from `apps/utils.py`:

| Helper | Description |
|--------|-------------|
| `_log_cmd_output` | Streams SSH command output to the job log in real-time |
| `_validate_shell_param` | Validates parameters against a regex allowlist to prevent command injection |
| `_version_gt` | Semantic version comparison (is version A newer than version B?) |

## Discord Notifications

When configured (see [Configuration — Discord Notifications](Configuration#discord-notifications)), upgrade events send Discord notifications:

- **Upgrade Started** — Notification when an upgrade begins
- **Upgrade Result** — Notification on completion with success/failure status and details