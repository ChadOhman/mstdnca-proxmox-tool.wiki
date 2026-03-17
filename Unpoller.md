# Unpoller

The tool provides install and upgrade automation for [Unpoller](https://unpoller.com/) (formerly unifi-poller), a Prometheus exporter for UniFi network devices. Navigate to **Applications > Unpoller** to access all features.

All operations require the `can_update` permission.

## Configuration

| Field | Description |
|-------|-------------|
| **Unpoller Guest** | The VM/CT where Unpoller will run (can share with Prometheus) |
| **UniFi Site** | UniFi site name to monitor (default: `default`) |
| **Metric Prefix** | Prometheus metric prefix (default: `unpoller`) |
| **Listen Port** | HTTP port for metrics endpoint (default: `9130`) |
| **Current Version** | Installed version (auto-detected) |
| **Protection Type** | `Snapshot` or `Backup` |
| **Backup Storage** | Proxmox storage target |
| **Backup Mode** | `Snapshot`, `Suspend`, or `Stop` |
| **Auto-Upgrade** | Automatically upgrade on new releases |

## Capabilities

### Fresh Install

Installs Unpoller from the official GitHub release:
1. Downloads the release binary
2. Creates the `unpoller` system user
3. Writes `/etc/unpoller/up.conf` configuration
4. Creates and enables the systemd service
5. Configures UniFi controller connection (reads from the tool's UniFi settings)
6. Sets up Prometheus scrape target automatically

### Upgrade

1. **Protection** -- Snapshot or backup the guest
2. **Download** -- Fetches new binary from GitHub
3. **Stop service** -- Stops Unpoller
4. **Replace binary** -- Installs new version
5. **Start service** -- Restarts Unpoller
6. **Verify** -- Confirms metrics endpoint is responding

### UniFi Integration

Unpoller reads UniFi controller credentials from the tool's UniFi configuration (see [[Configuration#unifi-controller]]). It connects to the same controller and exports metrics for:
- **Devices** -- Access points, switches, gateways (uptime, load, temperature)
- **Clients** -- Connected clients per device, signal strength, throughput
- **Networks** -- VLAN traffic statistics

### Prometheus Integration

When installed, Unpoller is automatically added as a scrape target in the Prometheus configuration. Metrics are available at `http://{guest_ip}:{port}/metrics`.

### Reconfigure

Update UniFi controller credentials without reinstalling:
1. Regenerates `/etc/unpoller/up.conf` with updated credentials
2. Secures config permissions (`chmod 640`, `chown root:unpoller`)
3. Restarts the Unpoller service

## Pre-flight Checks

- Unpoller guest configured with valid IP
- SSH connectivity
- UniFi controller configured (required for Unpoller to function)
- Existing installation check

## Version Detection

Reads version via the Unpoller binary or API endpoint.

## Release Checking

Polls the Unpoller GitHub repository for new releases.
