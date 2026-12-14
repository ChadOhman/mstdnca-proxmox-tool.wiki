# Configuration

After [Installation](Installation), configure the tool through the web UI. Most settings are under **Settings** (super admin only).

## Adding Proxmox Hosts

Navigate to **Hosts > Add Host** to connect your Proxmox infrastructure.

### Host Types

| Type | Description |
|------|-------------|
| **PVE** (Proxmox VE) | Virtual machine and container hypervisor |
| **PBS** (Proxmox Backup Server) | Backup storage and management |

### Connection Settings

| Field | Description |
|-------|-------------|
| Name | Display name for the host |
| Hostname | IP address or DNS name of the Proxmox node |
| Port | API port (default: 8006) |
| Auth Type | `token` (recommended) or `password` |
| API Token ID | Format: `user@realm!tokenname` (for token auth) |
| API Token Secret | The token value (encrypted at rest) |
| Username | e.g. `root@pam` (for password auth) |
| Password | Encrypted at rest (for password auth) |
| Verify SSL | Whether to validate the Proxmox SSL certificate |
| SSH Credential | Optional SSH credential for host-level APT updates |

### Setup Steps

1. Click **Add Host** and fill in the connection details
2. Click **Test Connection** to verify API access
3. Save the host
4. Click **Discover Guests** to automatically import all VMs and CTs

API token authentication is recommended over password auth for security. Create a token in Proxmox under Datacenter > Permissions > API Tokens.

## Credentials

Manage SSH credentials under **Security > Credentials** (requires `can_manage_credentials`, which only Super Admin has by default). A role with `can_manage_tag_credentials` gets its own, narrower Credentials page instead; see [Self-Service Credentials](#self-service-credentials).

### Credential Types

| Type | Description |
|------|-------------|
| **Password** | SSH password authentication |
| **SSH Key** | Private key authentication (RSA, Ed25519, ECDSA) |

### Fields

| Field | Description |
|-------|-------------|
| Name | Display name for the credential |
| Username | SSH username (default: `root`) |
| Auth Type | `password` or `key` |
| Password / Private Key | Encrypted with Fernet before storage |
| Sudo Password | Optional, for non-root SSH users (encrypted) |
| Default | Mark as the default credential for guests without a specific credential assigned |
| Limit to tags | Optional. Restricts where the credential can be used and who can pick it; see [Limiting a Credential to Tags](#limiting-a-credential-to-tags) |

Credentials are encrypted using Fernet symmetric encryption. The encryption key is stored at `/etc/lambnet/secret.key` with `0600` permissions.

### Limiting a Credential to Tags

Tick one or more tags under **Limit to tags** when adding or editing a credential. The **Limited To** column on the Credentials tab shows the result ("Any guest" when no tag is ticked).

| Question | With tags | Without tags |
|----------|-----------|--------------|
| **Where can it be used?** | Only on guests and hosts carrying one of its tags | On any guest or host |
| **Who can pick it for a guest?** | Admin-tier roles, and users who hold one of its tags | Admin-tier roles only |
| **Can it be the default?** | No | Yes |

Why it matters: when the tool connects with a password credential, it sends that password to the guest. Someone with root on their own guest could attach another group's credential to it and read the password. Tag limits stop that: a user below admin tier is only offered, and can only assign, credentials that share a tag with them.

- **Recommended setup for a separate group:** create a key-based credential for the group, tick the group's tag, and give the group's users that tag
- **The limit holds at connection time.** If a guest loses the tag, or the credential's tags change, the credential stays assigned but is no longer used on that guest. The guest falls back to the default credential (or to none). The guest page says "assigned but not used", and the Credentials tab lists such guests under **Used By**
- **Picking one is refused with a reason** when the guest does not carry the tag, for example "Credential 'pixelfed-key' is limited to guests tagged pixelfed."
- **An unrelated edit never drops a credential.** Saving a guest keeps the credential it already has, even if the person saving could not have picked it
- **Deleting a tag** removes it from credentials too. A credential that loses its last tag is no longer limited: it can be used on any guest again, and only admin-tier roles can assign it. Check the **Limited To** column before deleting a tag
- **The default credential cannot be limited**, because it is used on every guest that has no credential of its own. If people outside your team have root on any guest, keep the default key-based or leave it unset

### Self-Service Credentials

Give a role **Manage Credentials for Own Tags** (`can_manage_tag_credentials`, under **Security > Roles**) to let its users manage credentials for their own tags without a Super Admin. It is off by default for every role except Super Admin.

Users in such a role get a **Credentials** link in the navigation. On that page they can:

| Action | Rule |
|--------|------|
| **Add** a credential | It must be limited to at least one tag, and only tags the user holds are offered |
| **Edit** or **delete** a credential | Only when *all* of its tags are tags the user holds |

They cannot see or change a credential shared with a tag they do not hold, a credential without tags, the default credential, or a saved root password. They cannot set the default credential, and no stored password or key is ever shown back to them.

Super Admins are unaffected and keep managing every credential under **Security > Credentials**.

### Saved Root Passwords

A stored credential is write-only: once saved, its password or key is never shown again. The one exception is a **saved root password**, which the tool creates when a container is made with **Save the root password in this tool** ticked (see [Guests — Saved Root Password](Guests#saved-root-password)).

- It is listed as `root@<name> (CT <vmid>)` with a "saved root password" badge, and the **Used By** column names the guest it belongs to
- **Reveal** shows the password for one minute; each reveal is audit-logged as `credential_reveal`
- It cannot be made the default credential and is not offered when assigning an SSH credential to a guest or host
- Editing it to hold an SSH key turns it into an ordinary, write-only credential
- Admins without `can_manage_credentials` reveal it from the guest's detail page instead

### Credential Resolution Order

When connecting to a guest (SSH terminal or scanning):
1. **Per-guest credential** — If a specific credential is assigned to the guest and its tag limit, if any, allows that guest
2. **Default credential** — The credential marked as default
3. **Ad-hoc credentials** — Entered at connection time (terminal only, stored encrypted in session)

## Scan Settings

Under **Settings > Scan Settings**, configure automated scanning intervals.

| Setting | Default | Description |
|---------|---------|-------------|
| Scan Interval | 6 hours | How often to scan all guests for APT updates |
| Discovery Interval | 4 hours | How often to auto-discover guests from Proxmox hosts |
| Service Check Interval | 5 hours | How often to check service health on guests |

Scans connect to each enabled guest via SSH, run `apt-get update` and check for available packages. Security updates are flagged as critical. Packages that require a reboot (kernel, systemd, libc, etc.) are marked accordingly.

## Maintenance Windows

Under **Schedules**, create maintenance windows for automated updates.

### Creating a Window

| Field | Description |
|-------|-------------|
| Name | Display name (e.g., "Sunday Night Maintenance") |
| Day of Week | Specific day or "Daily" |
| Start Time | Window start (HH:MM, 24-hour format) |
| End Time | Window end (HH:MM) |
| Update Type | `upgrade` (safe) or `dist-upgrade` (includes held-back packages) |

### Using Maintenance Windows

1. Create one or more maintenance windows under **Schedules**
2. On each guest's detail page, assign a maintenance window
3. Enable **Auto-Update** on the guest
4. Updates will be applied automatically during the assigned window

## Discord Notifications

Under **Settings > Discord**, configure webhook notifications.

### Setup

1. Create a Discord webhook in your server (Server Settings > Integrations > Webhooks)
2. Paste the webhook URL in Settings
3. Toggle which events trigger notifications

### Notification Events

| Event | Description |
|-------|-------------|
| Updates Available | When new APT updates are discovered |
| Security Updates Only | Only notify for critical/security packages |
| Upgrade Started | When an application upgrade begins |
| Upgrade Result | When an application upgrade completes (success/failure) |
| App Update Available | When a new version of the tool itself is available |

### Moderation Discord channel

Moderation alerts use a **separate webhook**, so they can go to your moderators' channel instead of the server-admin one. Configure it in the **Moderation Discord channel** card under the main Discord settings: paste a webhook URL, tick **Enabled**, and use **Send test**.

| Event | Description |
|-------|-------------|
| Watched account posted | A watched Mastodon account published a post |
| New local account | A new account signed up |
| Silent logins | Daily summary of accounts that log in but never post |

If the moderation channel is off or unset, these alerts are dropped. They never fall back to the admin webhook. The rest of the moderation setup lives on the [Moderation](Moderation) page.

## UniFi Controller

Under **Settings > UniFi Controller**, connect to your Ubiquiti UniFi network controller.

| Field | Description |
|-------|-------------|
| Controller URL | e.g., `https://10.0.4.1` |
| Username | UniFi controller username |
| Password | Encrypted at rest |
| Site Name | UniFi site (default: `default`) |
| UDM / UniFi OS | Check if running on UDM, UDM Pro, or UniFi OS Console |
| Subnet Filter | Optional, e.g., `10.0.4.0/24` to limit displayed devices |
| Log Polling Interval | How often to poll for traffic events |
| Log Retention | How many days to keep traffic log entries |

### GeoIP Database

Upload a MaxMind GeoLite2-City database (`.mmdb` file) under Settings to enable country/city enrichment for firewall traffic logs.

See [UniFi Integration](UniFi-Integration) for full details.


## AI Assistant

Under **Settings > AI Assistant** (super admin), connect the chat sidebar to the Claude API.

| Field | Description |
|-------|-------------|
| Enable AI Assistant | Master switch; when off every chat request is refused |
| API key | Anthropic API key (`sk-ant-...`), encrypted at rest |
| Model | Claude Sonnet 5 (default), Claude Opus 5 or Claude Haiku 4.5 |
| Max tokens | Longest reply the model may produce (default 16000) |
| Daily request limit | Per-user cap on chat requests per rolling 24 hours (default 100) |

**Test Connection** sends a one-token request with the saved key. Users also need the `can_use_ai` permission. See [AI Assistant](AI-Assistant) for the tools the assistant can use and how actions are confirmed.

## Application Settings

Each managed application (Mastodon, Ghost, PeerTube, Elk, Jitsi, Jibri, Prometheus, Unpoller) stores its configuration as key-value pairs in the Settings table. These are managed through each application's dedicated page under **Applications**, not from the global Settings page.

For details on configuring each application, see:
- [[Application Upgrades]] -- Mastodon, Ghost, PeerTube, Elk overview
- [[Jitsi Meet]] -- Full Jitsi Meet configuration, Cloudflare Zero Trust, Secure Domain
- [[Jibri]] -- Jibri recording/streaming setup, SMB storage, RTMP configuration

## Backup Defaults

Under **Settings > Backup Defaults**, configure default backup settings that apply when creating backups for guests.

### Per-Tag Overrides

You can set different backup defaults for each tag. When creating a backup, the tool resolves settings in this order:
1. **Per-guest override** — Settings on the guest's detail page
2. **Per-tag default** — Settings for the guest's first matching tag
3. **Global default** — The base defaults configured in Settings

| Setting | Options |
|---------|---------|
| Storage | Any PBS or PVE backup storage available on the host |
| Mode | `snapshot`, `suspend`, or `stop` |
| Compression | `zstd`, `lzo`, `gzip`, or `none` |

## Environment Variables

These environment variables can be set in the systemd service file or shell environment:

| Variable | Default | Description |
|----------|---------|-------------|
| `FLASK_SECRET_KEY` | From file | Flask session secret (or use `FLASK_SECRET_KEY_FILE`) |
| `FLASK_SECRET_KEY_FILE` | `/etc/lambnet/flask_secret` | Path to Flask secret file |
| `DATABASE_URL` | `sqlite:///var/lib/lambnet/lambnet.db` | SQLAlchemy database URI |
| `LAMBNET_DATA_DIR` | `/var/lib/lambnet` | Data directory for database and backups |
| `LAMBNET_SECRET_KEY` | `/etc/lambnet/secret.key` | Path to Fernet encryption key |
| `FLASK_DEBUG` | `0` | Enable debug mode (0 or 1) |
| `SESSION_COOKIE_SECURE` | `1` | Require HTTPS for session cookies (set to `0` for HTTP) |
| `SCAN_INTERVAL_HOURS` | `6` | Default scan interval in hours |
| `WEB_CONCURRENCY` | `1` | Number of gunicorn workers (**must be 1**, see [Architecture](Architecture)) |