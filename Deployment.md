# Deployment

## Production Setup

The [Installation](Installation) script (`setup.sh`) creates a production-ready deployment automatically. This page covers the details for manual configuration or troubleshooting.

## Systemd Service

The setup script creates `/etc/systemd/system/lambnet-update-manager.service`:

```ini
[Unit]
Description=Mastodon Canada Administration Tool
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/lambnet
Environment=LAMBNET_DATA_DIR=/var/lib/lambnet
Environment=LAMBNET_SECRET_KEY=/etc/lambnet/secret.key
Environment=FLASK_SECRET_KEY_FILE=/etc/lambnet/flask_secret
Environment=SESSION_COOKIE_SECURE=0
ExecStart=/opt/lambnet/venv/bin/gunicorn --worker-class gevent --bind 0.0.0.0:5000 --workers 1 --timeout 120 "app:create_app()"
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Service Commands

```bash
systemctl status lambnet-update-manager
systemctl restart lambnet-update-manager
systemctl stop lambnet-update-manager
journalctl -u lambnet-update-manager -f    # Follow logs
journalctl -u lambnet-update-manager --since "1 hour ago"
```

### Critical: Single Worker

The `--workers 1` setting is mandatory. See [Architecture](Architecture#single-worker-constraint) for details. Never increase the worker count.

## File Layout

| Path | Description |
|------|-------------|
| `/opt/lambnet/` | Application code and Python virtual environment |
| `/opt/lambnet/venv/` | Python venv with all dependencies |
| `/var/lib/lambnet/` | SQLite database and database backups |
| `/var/lib/lambnet/lambnet.db` | Main database file |
| `/etc/lambnet/` | Encryption keys (permissions: `0700`) |
| `/etc/lambnet/secret.key` | Fernet encryption key (permissions: `0600`) |
| `/etc/lambnet/flask_secret` | Flask session secret key (permissions: `0600`) |

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `LAMBNET_DATA_DIR` | `/var/lib/lambnet` | Data directory |
| `LAMBNET_SECRET_KEY` | `/etc/lambnet/secret.key` | Path to Fernet key |
| `FLASK_SECRET_KEY` | — | Flask secret (inline value) |
| `FLASK_SECRET_KEY_FILE` | `/etc/lambnet/flask_secret` | Flask secret (file path) |
| `DATABASE_URL` | `sqlite:///var/lib/lambnet/lambnet.db` | SQLAlchemy URI |
| `SESSION_COOKIE_SECURE` | `1` | Set to `0` if not using HTTPS |
| `FLASK_DEBUG` | `0` | Debug mode (never enable in production) |
| `WEB_CONCURRENCY` | `1` | Gunicorn workers (must be 1) |

## Reverse Proxy

For HTTPS termination, place nginx (or another proxy) in front of gunicorn.

### Nginx Configuration Example

```nginx
server {
    listen 443 ssl http2;
    server_name lambnet.example.com;

    ssl_certificate /etc/ssl/certs/lambnet.pem;
    ssl_certificate_key /etc/ssl/private/lambnet.key;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # WebSocket support for SSH terminal
    location /ws/ {
        proxy_pass http://127.0.0.1:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 1800s;  # Match terminal idle timeout
    }

    # SSE support for streaming updates
    location /api/ {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;       # Required for SSE
        proxy_read_timeout 1800s;  # Long-running SSE streams
    }
}
```

### Important Proxy Settings

| Setting | Reason |
|---------|--------|
| `proxy_http_version 1.1` + `Upgrade` headers | Required for WebSocket (SSH terminal) |
| `proxy_buffering off` | Required for SSE streams (update progress, collaboration) |
| `proxy_read_timeout 1800s` | Match the 30-minute terminal idle timeout |
| `X-Real-IP` / `X-Forwarded-For` | Required for correct client IP detection (rate limiting, audit logs) |
| `X-Forwarded-Proto` | Required for HTTPS detection (session cookie security) |

### Session Cookie Security

When using HTTPS via a reverse proxy:
- Set `SESSION_COOKIE_SECURE=1` in the systemd service (default)
- The tool reads `X-Forwarded-Proto` to detect HTTPS

When accessing directly via HTTP (no proxy):
- Set `SESSION_COOKIE_SECURE=0` to allow cookies over HTTP
- This is the default in the setup script for simplicity

## Self-Updating

### From the Web UI

1. Go to **Settings > Application**
2. Click **Check for Updates**
3. If a new version is available, click **Update Now**

### From the Command Line

```bash
bash /opt/lambnet/update.sh
```

### What the Update Does

1. Backs up the database (keeps the 10 most recent backups)
2. `git fetch --tags` and `git pull` (or checkout specific version)
3. `pip install -r requirements.txt` (update dependencies)
4. Restart the systemd service

### Auto-Update

Enable automatic updates under **Settings > Application > Auto-Update**. The tool will check for updates periodically and apply them automatically.

### Branch Tracking

By default, the tool tracks the `main` branch. For bleeding-edge deployments, you can configure it to track a different branch.

## Cloudflare Tunnel

If you installed with `--cloudflared`, set up the tunnel:

1. `cloudflared tunnel login`
2. `cloudflared tunnel create lambnet`
3. Create `/etc/cloudflared/config.yml`:

```yaml
tunnel: <TUNNEL-ID>
credentials-file: /root/.cloudflared/<TUNNEL-ID>.json
ingress:
  - hostname: lambnet.yourdomain.com
    service: http://localhost:5000
  - service: http_status:404
```

4. `cloudflared tunnel route dns lambnet lambnet.yourdomain.com`
5. `cloudflared service install`
6. `systemctl start cloudflared`

Then configure Cloudflare Access in the Zero Trust dashboard. See [Authentication](Authentication#cloudflare-access-middle-priority) for details.

## Backup Strategy

### Database Backups

- The update script automatically backs up the database before each update
- Backups are stored in `/var/lib/lambnet/` with timestamps
- The 10 most recent backups are retained

### Manual Backup

```bash
cp /var/lib/lambnet/lambnet.db /var/lib/lambnet/lambnet-$(date +%Y%m%d-%H%M%S).db
```

### Encryption Key Backup

**Critical:** Back up `/etc/lambnet/secret.key` separately. Without this key, all encrypted credentials (SSH passwords, API tokens) are unrecoverable.

```bash
cp /etc/lambnet/secret.key /path/to/secure/backup/
```

## Resource Requirements

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| RAM | 512 MB | 1 GB |
| Disk | 4 GB | 8 GB |
| CPU | 1 core | 2 cores |
| Network | Reachable from Proxmox hosts and managed guests | Low latency to Proxmox API |