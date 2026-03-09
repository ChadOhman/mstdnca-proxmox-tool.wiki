# Prometheus

The tool provides built-in Prometheus integration with a metrics endpoint for scraping and management of Prometheus exporters on your guests.

## Metrics Endpoint

The tool exposes a Prometheus-compatible metrics endpoint at `/metrics` in standard text exposition format.

### Authentication

The metrics endpoint supports optional authentication:

| Method | Description |
|--------|-------------|
| Bearer Token | `Authorization: Bearer <token>` header |
| Query Parameter | `?token=<token>` in the URL |
| No Auth | If no token is configured, the endpoint is open |

Configure the metrics token under **Settings > Prometheus**.

### Scrape Configuration

Add this to your Prometheus `prometheus.yml`:

```yaml
scrape_configs:
  - job_name: 'lambnet'
    scrape_interval: 60s
    static_configs:
      - targets: ['<tool-ip>:5000']
    metrics_path: '/metrics'
    # If token auth is configured:
    # bearer_token: '<your-token>'
```

### Available Metrics

The metrics endpoint exports:

**Host Metrics** (from Proxmox API)
- CPU usage, memory usage, swap usage per host
- Storage pool usage per host
- Host uptime

**Guest Metrics** (from Proxmox API)
- CPU and memory usage per guest
- Disk usage per guest
- Power state

**Update Metrics**
- Total pending updates per guest
- Security/critical update counts
- Reboot-required status
- Last scan timestamp

**Service Metrics**
- Service status (running/stopped/failed) per guest
- Service-specific metrics (PostgreSQL connections, cache ratio, etc.)

**Application Metrics**
- Installed versions for managed applications (Mastodon, Ghost, PeerTube, Elk, Jitsi)

## Exporter Management

The tool can install and manage Prometheus exporters on your guests.

### Supported Exporters

| Exporter | Default Port | Description |
|----------|:------------:|-------------|
| Node Exporter | 9100 | System metrics (CPU, memory, disk, network) |
| MySQL Exporter | 9104 | MySQL/MariaDB database metrics |
| PostgreSQL Exporter | 9187 | PostgreSQL database metrics |
| Redis Exporter | 9121 | Redis server metrics |

### Installing an Exporter

1. Navigate to a guest's detail page or the Prometheus overview page
2. Click **Add Exporter**
3. Select the exporter type and configure the port
4. The tool connects via SSH and installs the exporter as a systemd service

### Exporter Lifecycle

Each exporter instance is tracked with:

| Field | Description |
|-------|-------------|
| Type | Exporter type (node, mysql, postgres, redis) |
| Port | Port the exporter listens on |
| Version | Installed version |
| Status | `pending`, `installed`, `running`, `stopped`, `failed` |
| Config | JSON configuration blob (database credentials, etc.) |

### Managing Exporters

- **View status** — See installed exporters and their health
- **Upgrade** — Update to the latest exporter version
- **Uninstall** — Remove the exporter and its systemd service

## Prometheus Server Management

The tool can also install and manage a Prometheus server on one of your guests:

1. Navigate to the **Prometheus** overview page
2. Select a guest to run Prometheus on
3. Click **Install Prometheus**
4. The tool installs Prometheus via SSH and configures it with targets for your infrastructure

### Target Configuration

The tool can automatically generate Prometheus scrape targets based on:
- Installed exporters across all guests
- The tool's own `/metrics` endpoint
- Any custom targets you define