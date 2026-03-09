# Services

The Services page provides monitoring and management for services running on your guests.

## Overview

Navigate to **Services** to see a dashboard of all detected services across your infrastructure, with status indicators and filtering options.

### Permissions

| Action | Permission |
|--------|-----------|
| View services | `can_view_services` |
| Manage services (start/stop/restart) | `can_edit_services` |

## Known Services

The tool recognizes and provides specialized management for these services:

| Service | Unit Name | Default Port |
|---------|-----------|:------------:|
| Elasticsearch | `elasticsearch.service` | 9200 |
| PostgreSQL | `postgresql.service` | 5432 |
| Redis | `redis-server.service` | 6379 |
| LibreTranslate | `libretranslate.service` | 5000 |
| Puma (Mastodon Web) | `mastodon-web.service` | 3000 |
| Sidekiq (Mastodon) | `mastodon-sidekiq*.service` | — |
| Jitsi Videobridge | `jitsi-videobridge2.service` | 8080 |
| Jicofo | `jicofo.service` | — |
| Prosody | `prosody.service` | — |
| Prometheus | `prometheus.service` | 9090 |

## Service Detection

Services are automatically detected during guest scanning:
1. The scanner connects via SSH and checks `systemctl` for known service units
2. Detected services are recorded with their status (running, stopped, failed, unknown)
3. Services can also be manually added to a guest

## Service Status

Services are checked periodically (configurable interval, default: 5 hours) and on-demand.

| Status | Description |
|--------|-------------|
| **Running** | Service is active and responding |
| **Stopped** | Service is not running |
| **Failed** | Service has failed (check logs) |
| **Unknown** | Status could not be determined |

## Service Control

For guests you have access to, you can:

| Action | Description |
|--------|-------------|
| **Start** | `systemctl start <unit>` |
| **Stop** | `systemctl stop <unit>` |
| **Restart** | `systemctl restart <unit>` |
| **View Logs** | Stream `journalctl` output for the service |
| **View Stats** | CPU and memory usage for the service process |

All service control actions are audit-logged.

## Filtering

The services list can be filtered by:
- **Service type** — Filter to a specific service (e.g., only PostgreSQL)
- **Guest** — Filter to services on a specific guest
- **Status** — Filter by running/stopped/failed
- **Host** — Filter to services on guests belonging to a specific Proxmox host

Tag-based access control applies — you only see services on guests you have access to.

## PostgreSQL Management

For guests running PostgreSQL, the tool provides detailed database management:

### Database Statistics

- **Connection count** — Total active connections
- **Cache hit ratio** — Buffer cache effectiveness percentage
- **Database sizes** — Size of each database on the instance
- **Active queries** — Currently running queries
- **Top queries** — Most frequently executed queries (if `pg_stat_statements` is available)

### Time-Series Metrics

PostgreSQL metrics are captured as time-series snapshots (`ServiceMetricSnapshot` model) for trend visualization. Snapshots include connection counts, cache ratios, and active query counts.

### Database Commands

Execute common PostgreSQL maintenance commands:
- Analyze tables
- Vacuum operations
- View table statistics

## Redis Management

For guests running Redis:

- **Info stats** — Server information, memory usage, connected clients
- **Memory details** — Used memory, peak memory, fragmentation ratio
- **Client list** — Connected clients and their state

## Sidekiq Management

For guests running Sidekiq (Mastodon job processor):

| Feature | Description |
|---------|-------------|
| **Queue inspection** | View all queues with job counts |
| **Dead jobs** | List failed jobs with error details |
| **Retry queue** | Jobs scheduled for retry |
| **Clear dead jobs** | Remove all dead jobs |
| **Retry dead jobs** | Re-enqueue all dead jobs |
| **Delete individual jobs** | Remove specific jobs from dead or retry queues |
| **Retry individual jobs** | Re-enqueue specific failed jobs |

## LibreTranslate Management

For guests running LibreTranslate:

| Feature | Description |
|---------|-------------|
| **Language packages** | View installed and available language packs |
| **Install packages** | Install additional language packs |
| **Update packages** | Update existing language packs to latest versions |
| **Configuration** | View and modify LibreTranslate settings |