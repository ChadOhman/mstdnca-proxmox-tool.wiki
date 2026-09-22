# Mastodon (glitch-soc)

> Moderation tools (reports, account lookup, alerts, DMs) are documented on [Moderation](Moderation). This page covers installation and upgrades.

The tool provides full upgrade automation for [Mastodon](https://joinmastodon.org/) (glitch-soc fork) instances. Navigate to **Applications > Mastodon** to access all features.

All operations require the `can_update` permission.

## Configuration

| Field | Description |
|-------|-------------|
| **Mastodon App Guest** | The VM/CT running Puma (web) and Sidekiq (background jobs) |
| **Second App Guest** | Optional second application server (for multi-server deployments) |
| **PostgreSQL Guest** | The VM/CT running your Mastodon database |
| **Mastodon User** | System user running Mastodon (default: `mastodon`) |
| **App Directory** | Path to Mastodon installation (default: `/home/mastodon/live`) |
| **Git Branch** | Branch to track (default: `main`) |
| **Database Name** | PostgreSQL database name (default: `mastodon_production`) |
| **PGBouncer Host/Port** | Normal database connection via PGBouncer |
| **Direct DB Host/Port** | Direct PostgreSQL connection (used during migrations) |
| **Current Version** | Installed version (auto-detected or manually set) |
| **Protection Type** | `Snapshot` or `Backup` (vzdump) |
| **Backup Storage** | Proxmox storage target for vzdump backups |
| **Backup Mode** | `Snapshot` (live), `Suspend`, or `Stop` |
| **Auto-Upgrade** | Automatically upgrade on new releases |

## Upgrade Sequence

The Mastodon upgrade performs these steps:

1. **Environment compliance check** -- Verifies Ruby and Node.js meet the target version requirements before touching anything
2. **Protection** -- Snapshot or backup all guests (app, optional second app, database)
3. **pg_dump backup** -- Creates a SQL dump of the Mastodon database on the DB guest
4. **git stash** -- Saves local customizations
5. **Swap .env.production** -- Changes DB_HOST/DB_PORT from PGBouncer to direct PostgreSQL (required for migrations)
6. **git pull** -- Fetches the latest glitch-soc code from the configured branch
7. **git stash pop** -- Restores local customizations
8. **bundle install** -- Installs Ruby gem dependencies
9. **yarn install** -- Installs JavaScript dependencies
10. **Pre-deployment migrations** -- `RAILS_ENV=production bundle exec rails db:migrate`
11. **Asset precompilation** -- `RAILS_ENV=production bundle exec rails assets:precompile`
12. **Restart services** -- Reloads Puma and restarts Sidekiq
13. **Post-deployment migrations** -- Runs any remaining migration tasks
14. **Cache clear** -- Clears Rails cache
15. **Restore .env.production** -- Switches back to PGBouncer connection
16. **Final service restart** -- Ensures all services are using the restored config

If a **second app guest** is configured, steps 4-16 are repeated on it after the primary.

## Pre-flight Checks

- Configuration validation (all guests configured, hosts/ports set)
- Proxmox guest status (all running, snapshot support)
- SSH connectivity to app and DB guests
- Git repository status (no unmerged files)
- Ruby and Node.js version compliance
- Service status (Puma, Sidekiq running)
- Current version detection

## Version Detection

Click **Detect Versions** to automatically detect:
- Mastodon version via `git describe` on the app guest
- PostgreSQL version via SSH on the DB guest

## Release Checking

The tool polls the configured GitHub repository (default: glitch-soc) for new releases. When a newer version is found, `mastodon_update_available` is set and a Discord notification is sent.

## Multi-Server Support

For high-availability deployments with multiple application servers:
- Configure the **Second App Guest** field
- Both servers are snapshotted/backed up before upgrade
- The upgrade runs on the primary first, then the secondary
- Both servers are restarted after all steps complete

## Special Handling

### PGBouncer Swap
Migrations require a direct PostgreSQL connection (PGBouncer does not support advisory locks). The tool automatically swaps the `.env.production` file before migrations and restores it after.

### Unmerged File Detection
If the git repo has merge conflicts, the upgrade aborts before any changes are made. The log output shows the conflicted files and instructions for manual resolution.

### git stash/pop
Local customizations (patches, theme changes) are preserved across upgrades via git stash.

### Services Managed

The upgrade restarts these Mastodon services:
- `mastodon-web.service` (Puma web server, port 3000)
- `mastodon-sidekiq*.service` (background job processors)
- `mastodon-streaming.service` (WebSocket streaming API)

### Environment Compliance
Before taking any snapshots or making changes, the tool checks that Ruby and Node.js versions on the server meet the requirements of the target Mastodon version. This prevents failed upgrades due to runtime version mismatches.
