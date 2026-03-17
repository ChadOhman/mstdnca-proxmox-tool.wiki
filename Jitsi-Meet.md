# Jitsi Meet

The Jitsi Meet application page provides full lifecycle management for a self-hosted Jitsi Meet video conferencing server. Navigate to **Applications > Jitsi Meet** to access all features.

All operations require the `can_update` permission.

## Configuration

| Field | Description |
|-------|-------------|
| **Jitsi Guest** | The VM/CT where Jitsi Meet is (or will be) installed |
| **Hostname** | Fully qualified domain name (e.g. `meet.example.com`). Must have a DNS A record pointing to the guest |
| **TLS Certificate** | `Let's Encrypt` (recommended), `Self-signed`, or `Custom` (bring your own) |
| **Let's Encrypt Email** | Required when using Let's Encrypt certificates |
| **URL** | Base URL for the Jitsi instance (auto-set to `https://{hostname}` on install) |
| **Current Version** | Installed Jitsi version (auto-detected or manually set) |
| **Auto-Upgrade** | Automatically upgrade when a new version is detected |
| **Protection Type** | `Snapshot` (instant, default) or `Backup` (vzdump, stored separately) |
| **Backup Storage** | Proxmox storage target for vzdump backups |
| **Backup Mode** | `Snapshot` (live), `Suspend`, or `Stop` |

## Installation

Click **Install Jitsi** to perform a full automated installation on the configured guest. The process takes 5-10 minutes.

### Install Sequence

1. **Protection** — Snapshot or backup the guest
2. **Lua 5.4** — Install and set as default (required by Prosody 13.x)
3. **Add Jitsi apt repository** — GPG key and stable repo
4. **Update apt cache**
5. **Preseed debconf** — Non-interactive hostname and certificate configuration
6. **Install `jitsi-meet` package** — Pulls in all dependencies (JVB, Jicofo, Prosody, nginx, coturn)
7. **Let's Encrypt certificate** — If selected, runs the automatic cert setup script
8. **UFW firewall** — Opens ports 80/tcp, 443/tcp, 10000/udp, 5349/tcp (if UFW is active)
9. **coturn TLS** — Configures TURN relay with TLS on port 5349
10. **Prosody TURN advertisement** — Adds external_services for TURNS/TURN relay
11. **JVB NAT harvester** — Configures ICE addresses if public IP is set
12. **Verify services** — Confirms jitsi-videobridge2, jicofo, and prosody are running
13. **Detect version** — Reads installed version from dpkg
14. **Enable JVB REST API** — Adds REST API config to jvb.conf for monitoring

### Pre-flight Checks

Before installing or upgrading, run a **Pre-flight Check** to validate:

- **Configuration** — Guest selected, hostname valid (FQDN format), certificate type valid, backup storage set (if using backup protection), values are shell-safe
- **Proxmox** — Guest exists, is running, supports snapshots (if using snapshot protection)
- **SSH** — Credential available, guest has IP, SSH connection works
- **OS** — Debian or Ubuntu detected
- **DNS** — Hostname resolves (informational warning if not)

## Upgrades

Click **Check for Updates** to query the Jitsi apt repository for newer versions. If an update is available, click **Upgrade** to perform a targeted apt upgrade.

### Upgrade Sequence

1. **Protection** — Snapshot or backup guest (skippable by super-admin)
2. **Update apt cache**
3. **Upgrade Jitsi packages** — `jitsi-meet`, `jitsi-videobridge2`, `jicofo`, `jitsi-meet-web`, `jitsi-meet-prosody`, `jitsi-meet-web-config`
4. **Restart services** — jitsi-videobridge2, jicofo, prosody
5. **Verify services** — Confirm all active
6. **Detect new version** — Update stored version

## Services Managed

| Service | Role | Port |
|---------|------|------|
| `jitsi-videobridge2` | WebRTC media bridge (audio/video relay) | 10000/udp |
| `jicofo` | Conference Focus (orchestration, XMPP) | — |
| `prosody` | XMPP server (signaling, auth, presence) | 5222/tcp |
| `coturn` | TURN/TURNS relay (media relay when UDP blocked) | 3478/udp, 5349/tcp |
| `nginx` | Web server (Jitsi web client) | 80/tcp, 443/tcp |

## TLS Certificates

### Let's Encrypt (Recommended)
- Automatic issuance and renewal via the Jitsi installer script
- Requires port 80 open for ACME challenges
- Stored at `/etc/letsencrypt/live/{hostname}/`

### Self-signed
- Generated automatically during install
- Stored at `/etc/jitsi/meet/{hostname}.crt` and `.key`
- Browsers will show a security warning

### Custom
- Provide your own certificates at `/etc/jitsi/meet/{hostname}.crt` and `.key`
- Must be in place before installation

## Cloudflare Zero Trust

Configure Jitsi to work behind a Cloudflare Tunnel. Navigate to the **Cloudflare Zero Trust** section on the Jitsi page.

### TCP-Only Mode

All media flows through TURN relay via the Cloudflare tunnel. Best compatibility but higher latency.

- Enables TCP transport in JVB on port 4443
- Disables P2P and forces WebSocket signaling
- Configures coturn TLS on port 5349
- Configures Prosody TURN/TURNS advertisement

### Hybrid Mode

HTTP traffic goes through the tunnel; direct UDP on port 10000 is used when possible. Requires a public IP.

- Configures NAT harvester with local and public IP addresses
- Configures coturn TLS and Prosody TURN advertisement
- Allows direct UDP media when the client can reach the public IP

### Requirements

- Jitsi must be installed first
- Hostname must be configured
- Hybrid mode requires a valid public IPv4 address

## Secure Domain

Restrict room creation to authenticated Prosody users while allowing anonymous guests to join existing rooms.

### How It Works

- **Authenticated users** create rooms using their Prosody credentials
- **Guest users** can join existing rooms without credentials via a separate anonymous VirtualHost (`guest.{hostname}`)
- Authentication uses Prosody's `internal_hashed` method

### Configuration

Toggle **Secure Domain** and click **Configure Secure Domain** to apply. The tool patches:

1. **Prosody** — Changes main VirtualHost to `internal_hashed` auth, adds guest VirtualHost with `jitsi-anonymous`
2. **Jitsi config.js** — Sets `anonymousdomain` to `guest.{hostname}`
3. **Jicofo** — Enables XMPP authentication with login URL

### User Management

When Secure Domain is enabled, manage Prosody users directly from the Jitsi page:

- **Add User** — Register a username and password (minimum 8 characters)
- **Remove User** — Delete a registered user
- **List Users** — View all registered usernames

Usernames must be 1-64 characters: letters, numbers, dots, hyphens, and underscores.

## Prometheus Integration

Enable **Prometheus Scraping** to expose Jitsi Videobridge metrics.

- Binds the JVB REST API to `0.0.0.0:8080` (or reverts to `127.0.0.1` when disabled)
- Regenerates Prometheus scrape configuration automatically
- Metrics available at `http://{guest_ip}:8080/colibri/stats`

## Version Detection

Click **Detect Versions** to read the installed `jitsi-meet` package version via SSH (`dpkg -s jitsi-meet`). Also checks the Jitsi apt repository for the latest available version.

## Auto-Upgrades

When enabled, the background scheduler periodically checks the Jitsi apt repository and triggers an automatic upgrade if a newer version is found. Discord notifications are sent when an upgrade starts and completes.
