# Authentication

The tool supports three authentication layers, evaluated in priority order. The first layer that matches handles authentication for the request.

## Authentication Layers

### 1. Local Network Bypass (Highest Priority)

When enabled, requests from trusted subnets are automatically authenticated as the admin user without requiring login.

| Setting | Default | Description |
|---------|---------|-------------|
| Enabled | Yes | Toggle local network bypass |
| Trusted Subnets | `10.0.0.0/8` | Comma-separated CIDR ranges |

**IP detection order:** The real client IP is determined by checking (in order):
1. `CF-Connecting-IP` header (from Cloudflare)
2. `X-Real-IP` header (from reverse proxy)
3. `X-Forwarded-For` header (first entry)
4. Direct `remote_addr`

Forwarded headers are only trusted when the immediate connection comes from a private or loopback IP address.

Configure under **Security > Access Settings > Local Network Bypass** or **Settings > Local Network Access**.

### 2. Cloudflare Access (Middle Priority)

Validates Cloudflare Access JWT tokens for SSO authentication via Cloudflare Zero Trust.

#### Setup

1. Create a Cloudflare Tunnel pointing to `http://<tool-IP>:5000` (or use an existing one)
2. In the **Zero Trust Dashboard**, go to Access > Applications and create a Self-Hosted application for your hostname
3. Copy the **Application Audience (AUD)** tag
4. In the tool, go to **Security > Access Settings > Cloudflare Zero Trust**:
   - Enter your **Team Domain** (e.g., `myteam.cloudflareaccess.com`)
   - Enter the **Application Audience (AUD)** tag
   - Enable Cloudflare Access

#### Options

| Setting | Description |
|---------|-------------|
| Team Domain | Your Cloudflare Access team domain |
| Application Audience (AUD) | The AUD tag from your CF Access application |
| Auto-provision Users | Automatically create accounts for new CF Access users (assigned viewer role with no tags) |
| Use as Sole Authentication | Disable local login entirely — all users must authenticate through CF Access |

#### How It Works

- On each request, the tool checks for a `CF_Authorization` cookie
- The JWT is validated against Cloudflare's JWKS endpoint (public keys cached for 1 hour)
- The email claim from the JWT is matched to a local user account
- If auto-provisioning is enabled and no matching user exists, one is created with the viewer role

### 3. Local Login (Lowest Priority)

Standard username/password authentication with session cookies.

#### Security Features

| Feature | Details |
|---------|---------|
| Rate Limiting | 10 failed login attempts per 5-minute window triggers a lockout |
| Password Minimum | 8 characters |
| Session Fixation Prevention | Session is regenerated on successful login |
| Session Cookies | `HttpOnly`, `SameSite=Lax`, `Secure` (when not in debug mode) |

## CSRF Protection

All state-changing requests (`POST`, `PUT`, `PATCH`, `DELETE`) are checked for same-origin via the `Origin` and `Referer` headers. Requests from a different origin are rejected with a 403 error.

## Security Headers

The following security headers are set on all responses:

| Header | Value |
|--------|-------|
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `DENY` |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` |
| `Content-Security-Policy` | Allows CDN resources (Bootstrap, htmx, xterm.js) |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |

## Reverse Proxy (ProxyFix)

The tool uses Werkzeug's `ProxyFix` middleware configured to trust one layer of reverse proxy headers (`X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host`, `X-Forwarded-Prefix`). This ensures correct client IP detection and HTTPS awareness behind nginx, Cloudflare, or other proxies.

## Cloudflare Tunnel Setup

### Using an Existing Tunnel

If you already have `cloudflared` running on another machine:

1. Open **Cloudflare Zero Trust Dashboard > Networks > Tunnels**
2. Select your existing tunnel and click **Configure**
3. Add a **Public Hostname** entry pointing to `http://<tool-CT-IP>:5000`
4. Go to **Access > Applications**, create an application for the hostname
5. Copy the **Application Audience (AUD)** tag
6. In the tool, configure CF Access as described above

### Creating a New Tunnel

1. Install cloudflared: `bash setup.sh --cloudflared` (or manually install)
2. Authenticate: `cloudflared tunnel login`
3. Create tunnel: `cloudflared tunnel create lambnet`
4. Configure `/etc/cloudflared/config.yml`:

```yaml
tunnel: <TUNNEL-ID>
credentials-file: /root/.cloudflared/<TUNNEL-ID>.json
ingress:
  - hostname: lambnet.yourdomain.com
    service: http://localhost:5000
  - service: http_status:404
```

5. Route DNS: `cloudflared tunnel route dns lambnet lambnet.yourdomain.com`
6. Install as service: `cloudflared service install`
7. Start: `systemctl start cloudflared`
8. Create an Access Application in the Zero Trust dashboard and configure in the tool