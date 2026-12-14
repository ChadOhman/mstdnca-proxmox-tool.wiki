# Architecture

## Overview

The tool is a Flask application using the app factory pattern. It runs as a single-worker gunicorn process with gevent for WebSocket support.

```
Flask Web UI (:5000)
├── Dashboard ─── Update overview across datacenter
├── Hosts ─────── Proxmox node management + guest discovery
├── Guests ────── VM/CT list with update status
├── Terminal ──── Browser-based SSH (xterm.js + WebSocket)
├── Network ───── UniFi device/client visibility
├── Services ──── Service monitoring and management
├── Apps ─────── Mastodon/Ghost/PeerTube/Elk/Jitsi upgrades
├── Credentials ─ Encrypted SSH key/password storage
├── Schedules ─── Maintenance windows for auto-updates
├── Security ──── 4-tier RBAC with tag-based filtering
├── Prometheus ── Metrics endpoint + exporter management
└── Settings ──── System configuration

Background Services (APScheduler)
├── Update scanner ─── Periodic APT check across all guests
├── Discovery ──────── Auto-discover guests from Proxmox hosts
├── Service checker ── Periodic service health checks
├── Release checker ── Poll GitHub for new app releases
├── Auto-updater ───── Apply updates during maintenance windows
├── Auto-upgrader ──── Upgrade apps when new releases found
├── Audit purge ────── Clean old audit log entries (moderation entries kept longer)
├── Moderation check ─ PeerTube ↔ Mastodon email cross-check
├── Moderation watch ─ Watched posts, new signups, silent logins, auto-welcome
└── UniFi poller ───── Poll UniFi controller for traffic events
```

## App Factory

`app.py::create_app()` initializes the application:

1. Load configuration from `config.py` and environment variables
2. Initialize SQLAlchemy database and run schema migrations
3. Configure Flask-Login with user loader
4. Register 21+ Flask blueprints with URL prefixes
5. Start APScheduler background jobs
6. Set up authentication middleware (Cloudflare Access + local network bypass)
7. Configure CSRF origin checking
8. Add security headers to all responses
9. Apply ProxyFix for reverse proxy support

## Single-Worker Constraint

**This is a critical architectural requirement.**

The collaboration system (`core/collaboration.py`) uses in-process state for:
- **CollaborationHub** — Presence tracking and SSE event fan-out
- **TerminalSessionRegistry** — Active terminal session tracking
- **CursorHub** — Real-time cursor co-presence

These use Python dicts and threading locks that are not shared across processes. The application **must** run with:
- `gunicorn --workers 1` or `--worker-class gthread`
- Never use `--workers 2` or higher

A warning is logged at startup if `WEB_CONCURRENCY > 1`. Multi-worker deployments will silently break collaboration features, terminal sharing, and presence tracking.

In-memory job tracking for update jobs, Proxmox tasks, and application upgrades also relies on single-worker operation.

## Database

### Engine

SQLite via SQLAlchemy. The database file is stored at `/var/lib/lambnet/lambnet.db` by default (configurable via `DATABASE_URL`).

### Schema Migrations

Since `db.create_all()` only creates new tables and doesn't alter existing ones, schema migrations are handled by `_migrate_schema()` in `app.py`. This function runs at startup and uses `ALTER TABLE ADD COLUMN` statements for new columns added over time.

There are 25+ migrations covering fields like:
- Guest fields (MAC address, power state, reboot required, backup settings, connection method)
- User fields (timezone, display name, created_via, role_id FK)
- Service fields (metric snapshots, exporter instances)
- Role migration from legacy boolean columns to FK-based permissions
- Audit log nullable user_id (for pre-auth events)
- UniFi log entries

### Models

| Model | Table | Description |
|-------|-------|-------------|
| `Role` | `roles` | 5 built-in + custom roles with 22 permission flags |
| `User` | `users` | User accounts with role FK and tag associations |
| `Tag` | `tags` | Color-coded tags for access control |
| `TagUnifiNetwork` | `tag_unifi_networks` | Links tags to UniFi network names |
| `ProxmoxHost` | `proxmox_hosts` | PVE/PBS host connections |
| `Credential` | `credentials` | Encrypted SSH credentials and saved container root passwords; tag limits in `credential_tags` |
| `MaintenanceWindow` | `maintenance_windows` | Scheduled update windows |
| `Guest` | `guests` | VMs and containers |
| `UpdatePackage` | `update_packages` | Pending APT packages per guest |
| `ScanResult` | `scan_results` | Scan history per guest |
| `GuestService` | `guest_services` | Detected services per guest |
| `ServiceMetricSnapshot` | `service_metric_snapshots` | Time-series service metrics |
| `ExporterInstance` | `exporter_instances` | Prometheus exporters per guest |
| `Setting` | `settings` | Key-value configuration store |
| `AuditLog` | `audit_logs` | Action audit trail |
| `UnifiLogEntry` | `unifi_log_entries` | Network traffic log entries |

### Association Tables

- `user_tags` — Many-to-many: users to tags
- `guest_tags` — Many-to-many: guests to tags
- `host_tags` — Many-to-many: Proxmox hosts to tags (scopes IPMI power control)

### Key Indexes

- `guests(proxmox_host_id, vmid)` — Fast lookup during discovery
- `guests(status)` — Dashboard filtering
- `update_packages(guest_id, status)` — Package queries
- `audit_logs(timestamp)` — Log pagination
- `service_metric_snapshots(service_id, captured_at)` — Time-series prune queries

## Authentication Middleware

Authentication is checked on every request via `@app.before_request`:

1. **Static files and health check** — Skip authentication
2. **Local network bypass** — Check if client IP is in trusted subnets → auto-login as admin
3. **Cloudflare Access** — Validate `CF_Authorization` JWT → match/create user
4. **Session** — Check Flask-Login session for authenticated user
5. **Login page** — Allow unauthenticated access to login routes

See [Authentication](Authentication) for full details.

## Background Jobs

APScheduler runs these jobs in the background:

| Job | Default Interval | Description |
|-----|:----------------:|-------------|
| Update scan | 6 hours | Scan all guests for APT updates |
| Guest discovery | 4 hours | Discover guests from Proxmox hosts |
| Service health check | 5 hours | Check service status on all guests |
| Mastodon release check | Daily | Poll GitHub for new Mastodon releases |
| Ghost release check | Daily | Poll GitHub/npm for new Ghost releases |
| PeerTube release check | Daily | Poll GitHub for new PeerTube releases |
| Elk release check | Daily | Poll GitHub for new Elk releases |
| Jitsi release check | Daily | Poll for new Jitsi releases |
| Auto-update | Hourly | Apply APT updates during maintenance windows |
| Auto-upgrade | On release detection | Upgrade apps when new versions found |
| Audit log purge | Daily | Remove audit entries older than retention period |
| UniFi event poll | Configurable | Fetch traffic events from UniFi controller |
| UniFi log cleanup | Daily | Remove traffic logs older than retention period |
| Prometheus collection | 60 seconds | Collect metrics from Proxmox API |

All intervals are configurable via the Settings page.

## Credential Encryption

Credentials (SSH passwords, private keys, API tokens) are encrypted using Fernet symmetric encryption from the `cryptography` library.

- **Key location:** `/etc/lambnet/secret.key` (permissions `0600`)
- **Algorithm:** Fernet (AES-128-CBC with HMAC-SHA256)
- **Thread safety:** The Fernet instance is cached at module level with double-checked locking
- **Encrypt:** `credential_store.encrypt(plaintext) → base64 ciphertext`
- **Decrypt:** `credential_store.decrypt(ciphertext) → plaintext`
- **Tag limits:** `Guest.credential` and `ProxmoxHost.ssh_credential` are properties that return the assigned credential only when its tags allow that guest or host (`Credential.usable_on`); the raw links are `assigned_credential` and `assigned_ssh_credential`. `core/credential_scope.py` decides who may pick a credential on a form and who may add, edit or delete one
- **Read-back:** stored values are never returned to the browser, except a credential marked `revealable` (a saved container root password, linked from `guests.root_credential_id`). `core/root_passwords.py` is the only code that reveals one, and each reveal is audit-logged

## Settings System

Application settings are stored as key-value pairs in the `settings` table.

- **Read:** `Setting.get(key, default)` — Cached per-request via Flask's `g._settings_cache`
- **Write:** `Setting.set(key, value)` — Writes to DB and invalidates the cache
- **No cold-start penalty:** Settings are loaded lazily on first access per request

## Collaboration System

Real-time collaboration uses Server-Sent Events (SSE) for presence and activity updates.

### Components

| Component | Description |
|-----------|-------------|
| `CollaborationHub` | Tracks online users, broadcasts presence events via SSE |
| `TerminalSessionRegistry` | Tracks active SSH sessions for sharing |
| `CursorHub` | Tracks cursor positions for co-presence display |

### Presence Tracking

- Clients send heartbeat POSTs to `/api/collab/presence` every 30-60 seconds
- Presence timeout: 90 seconds of inactivity marks a user as offline
- Events are broadcast to all connected SSE clients

### Terminal Sharing

- Active SSH sessions are registered with a session ID
- Other users can follow (read-only) via a separate WebSocket connection
- A 100KB ring buffer stores recent output for late-joining followers

## AI Assistant

`routes/ai_chat.py` streams a chat turn as server-sent events over a POST to `/ai/chat`. Each turn runs up to five rounds: the Claude client (`clients/claude_client.py`) streams text and tool calls, `core/ai_tools.py` executes each tool exactly once and returns its JSON result, and the round's assistant content is replayed verbatim for the next call. Tools are plain functions in a registry keyed by name with a `required_permission`; `get_tools_for_user` offers a user only the tools they may call and `execute_tool` re-checks before running. State-changing tools implement a two-phase confirm (preview without `confirm`, execute with it) so the guard is server-side. Chat sessions, messages and per-request token usage live in `AIChatSession`, `AIChatMessage` and `AIUsageLog`. See [AI Assistant](AI-Assistant).

## Directory Structure

```
(root)
├── app.py                  # Flask app factory
├── config.py               # Configuration
├── models.py               # SQLAlchemy models
├── auth/                   # Authentication & security
│   ├── audit.py            # Audit logging
│   ├── cloudflare_access.py # CF Access JWT validation
│   ├── local_network.py    # Local network auto-login
│   └── credential_store.py # Fernet encryption
├── clients/                # External service clients
│   ├── ssh_client.py       # SSH wrapper (paramiko)
│   ├── proxmox_api.py      # Proxmox VE API
│   ├── pbs_client.py       # Proxmox Backup Server API
│   ├── unifi_client.py     # UniFi controller API
│   ├── claude_client.py    # Claude API (streaming, tool use)
│   └── unifi_geoip.py      # GeoIP lookup
├── core/                   # Business logic
│   ├── scanner.py          # Guest/package scanning
│   ├── scheduler.py        # APScheduler jobs
│   ├── guest_create.py     # Validation and Proxmox parameters for new CTs/VMs
│   ├── collaboration.py    # Presence, terminal sharing
│   ├── ai_tools.py         # AI assistant tool registry (permission-gated handlers)
│   ├── ai_context.py       # AI assistant system prompt and page context
│   └── notifier.py         # Webhook notifications
├── apps/                   # Application upgrade automation
│   ├── utils.py            # Shared helpers
│   ├── mastodon.py         # Mastodon upgrades
│   ├── ghost.py            # Ghost upgrades
│   ├── peertube.py         # PeerTube upgrades
│   ├── elk.py              # Elk upgrades
│   └── jitsi.py            # Jitsi upgrades
├── routes/                 # Flask blueprints (one per feature)
├── templates/              # Jinja2 templates
├── static/                 # CSS
├── scripts/                # Shell scripts (setup, update, create-ct)
└── tests/                  # Test suite
```