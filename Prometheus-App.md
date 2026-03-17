# Prometheus Application Management

The tool provides install, upgrade, and configuration management for [Prometheus](https://prometheus.io/) monitoring. Navigate to **Applications > Prometheus** to access all features.

This page covers Prometheus **application management** (install, upgrade, scrape config). For the tool's own built-in metrics endpoint, see [[Prometheus]].

All operations require the `can_update` permission.

## Configuration

| Field | Description |
|-------|-------------|
| **Prometheus Guest** | The VM/CT running Prometheus |
| **Prometheus URL** | URL of the Prometheus web UI |
| **Retention Days** | Data retention period (default: 365 days) |
| **MCAT Metrics URL** | URL for the tool's own metrics endpoint (for self-monitoring) |
| **Auth Token** | Optional Bearer token for scrape targets requiring authentication |
| **Current Version** | Installed version (auto-detected) |
| **Protection Type** | `Snapshot` or `Backup` |
| **Backup Storage** | Proxmox storage target |
| **Backup Mode** | `Snapshot`, `Suspend`, or `Stop` |
| **Auto-Upgrade** | Automatically upgrade on new releases |

## Capabilities

### Fresh Install

Installs Prometheus from the official GitHub release binaries:
1. Detects system architecture (amd64 or arm64)
2. Downloads the matching release archive from GitHub
3. Extracts binaries to `/usr/local/bin/`
4. Creates the `prometheus` system user
5. Sets up data directory at `/var/lib/prometheus/`
6. Writes initial `prometheus.yml` configuration
7. Creates and enables the systemd service
8. Configures firewall (port 9090)

### Upgrade

1. **Protection** -- Snapshot or backup the Prometheus guest
2. **Download** -- Fetches the new release binary from GitHub
3. **Stop service** -- Stops Prometheus
4. **Replace binaries** -- Installs new `prometheus` and `promtool`
5. **Start service** -- Restarts Prometheus
6. **Verify** -- Confirms service is running and responding

### Scrape Configuration

The tool automatically generates and updates `prometheus.yml` scrape targets based on:
- Guests with Prometheus exporters installed (node_exporter, IPMI exporter)
- Jitsi Videobridge JVB REST API (when Prometheus scraping is enabled on the Jitsi page)
- The tool's own metrics endpoint (self-monitoring)
- Unpoller metrics endpoint (when installed)

### Exporter Management

Install and manage Prometheus exporters on monitored guests:

| Exporter | Description | Default Port |
|----------|-------------|:------------:|
| **node_exporter** | System metrics (CPU, memory, disk, network) | 9100 |
| **IPMI exporter** | Hardware sensor metrics via IPMI | 9290 |

## Pre-flight Checks

- Prometheus guest configured with valid IP
- SSH connectivity
- Prometheus service status
- Current version detection

## Version Detection

Reads the Prometheus version via `prometheus --version` on the guest.

## Release Checking

Polls the Prometheus GitHub repository for new releases.
