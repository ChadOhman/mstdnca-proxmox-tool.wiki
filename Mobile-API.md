# Mobile API

REST API at `/api/v1/` for the iOS/Android mobile app. All endpoints return JSON. Authentication uses JWT bearer tokens.

## Authentication

The mobile API uses JWT tokens instead of session cookies. Two token types are issued on login:

| Token | Lifetime | Purpose |
|-------|----------|---------|
| Access token | 15 minutes | Sent with every API request via `Authorization: Bearer <token>` |
| Refresh token | 30 days | Used to obtain new access tokens without re-entering credentials |

Tokens are signed with HS256. The mobile API bypasses Cloudflare Access and local network bypass — authentication is exclusively via JWT.

### Rate Limiting

The login and refresh endpoints are rate-limited to **5 failed attempts per IP per 5-minute window**. Exceeding this returns `429 Too Many Requests`.

## Response Format

### Success

```json
{
  "data": { ... }
}
```

Paginated endpoints include a `meta` object:

```json
{
  "data": [ ... ],
  "meta": {
    "page": 1,
    "per_page": 50,
    "total": 123
  }
}
```

### Error

```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Invalid username or password."
  }
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `BAD_REQUEST` | 400 | Missing or invalid request parameters |
| `UNAUTHORIZED` | 401 | Invalid credentials or inactive account |
| `TOKEN_EXPIRED` | 401 | Access or refresh token has expired |
| `INVALID_TOKEN` | 401 | Token signature invalid or wrong token type |
| `TOKEN_REVOKED` | 401 | Refresh token has been revoked (logged out) |
| `FORBIDDEN` | 403 | Authenticated but lacking required permission |
| `NOT_FOUND` | 404 | Resource does not exist |
| `RATE_LIMITED` | 429 | Too many failed login attempts |
| `POWER_FAILED` | 500 | Proxmox power action failed |

---

## Auth Endpoints

These endpoints do not require a bearer token.

### Login

```
POST /api/v1/auth/login
```

Authenticate with username and password. Returns JWT tokens.

**Request:**
```json
{
  "username": "admin",
  "password": "your-password"
}
```

**Response (200):**
```json
{
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
    "user": {
      "id": 1,
      "username": "admin",
      "display_name": "Admin User",
      "role": "super_admin",
      "timezone": "America/Toronto"
    }
  }
}
```

**Errors:** `400` (missing fields), `401` (bad credentials or disabled account), `429` (rate limited)

### Refresh Access Token

```
POST /api/v1/auth/refresh
```

Exchange a valid refresh token for a new access token. Call this when a `TOKEN_EXPIRED` error is returned from a protected endpoint.

**Request:**
```json
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Response (200):**
```json
{
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIs..."
  }
}
```

**Errors:** `400` (missing field), `401` (expired, invalid, revoked, or wrong token type)

### Logout

```
POST /api/v1/auth/logout
```

Revoke a refresh token. Always returns success, even if the token is already expired or invalid.

**Request:**
```json
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Response (200):**
```json
{
  "data": { "ok": true }
}
```

---

## Protected Endpoints

All endpoints below require a valid access token in the `Authorization` header:

```
Authorization: Bearer <access_token>
```

### User Profile

```
GET /api/v1/me
```

Returns the authenticated user's profile, role, permissions, and allowed tags.

**Response (200):**
```json
{
  "data": {
    "id": 1,
    "username": "admin",
    "display_name": "Admin User",
    "role": "super_admin",
    "role_display": "Super Admin",
    "timezone": "America/Toronto",
    "permissions": {
      "can_ssh": true,
      "can_update": true,
      "can_manage_users": true,
      "can_manage_settings": true,
      "can_manage_credentials": true,
      "can_view_hosts": true,
      "can_manage_hosts": true,
      "can_manage_guests": true,
      "can_restart_unifi": true,
      "can_view_audit_log": true,
      "can_view_services": true,
      "can_edit_services": true,
      "can_view_unifi": true,
      "can_view_ipmi": true,
      "can_manage_ipmi": true,
      "can_use_ai": true
    },
    "allowed_tags": [
      { "id": 1, "name": "production", "color": "#28a745" }
    ]
  }
}
```

---

## Dashboard

### Summary

```
GET /api/v1/dashboard/summary
```

Aggregated dashboard statistics. Respects the user's tag-based access control. Supports **ETag** for efficient polling — returns `304 Not Modified` when data hasn't changed.

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| `tag` | string | Optional. Filter by tag name. Use `__my_tags__` for the user's own tags. |

**Headers:**
- `If-None-Match: "<etag>"` — Returns `304` if the data hasn't changed since the last poll.

**Response (200):**
```json
{
  "data": {
    "total_hosts": 3,
    "total_guests": 42,
    "total_updates": 15,
    "security_updates": 3,
    "reboot_required": 2,
    "guests_running": 38,
    "guests_stopped": 4,
    "vms": 30,
    "containers": 12,
    "guests_up_to_date": 27,
    "guests_error": 1,
    "guests_never_scanned": 5,
    "auto_update_enabled": 10,
    "total_services": 25,
    "services_running": 23,
    "services_failed": 2
  }
}
```

**Response Headers:**
- `ETag: "<hash>"` — Use in subsequent `If-None-Match` requests.

### Alerts

```
GET /api/v1/dashboard/alerts
```

Actionable alerts across all guests the user can access. Designed as the data source for mobile push notification badges.

**Response (200):**
```json
{
  "data": {
    "security_updates": [
      { "guest_id": 5, "guest_name": "web-server", "count": 3 }
    ],
    "failed_services": [
      {
        "guest_id": 8,
        "guest_name": "db-server",
        "service": "postgresql",
        "unit_name": "postgresql.service"
      }
    ],
    "reboots_required": [
      { "guest_id": 5, "guest_name": "web-server" }
    ],
    "guests_with_errors": [
      { "guest_id": 12, "guest_name": "cache-01" }
    ]
  }
}
```

---

## Guests

### List Guests

```
GET /api/v1/guests
```

Paginated guest listing with filtering. Non-admin users only see guests that share tags with them. Sorted by name.

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | int | 1 | Page number |
| `per_page` | int | 50 | Items per page (max 100) |
| `tag` | string | | Filter by tag name |
| `status` | string | | Filter by update status: `up-to-date`, `updates-available`, `error`, `unknown` |
| `power_state` | string | | Filter by power state: `running`, `stopped`, `paused`, `unknown` |
| `search` | string | | Case-insensitive name search |

**Response (200):**
```json
{
  "data": [
    {
      "id": 1,
      "name": "web-server",
      "vmid": 100,
      "guest_type": "vm",
      "status": "updates-available",
      "power_state": "running",
      "ip_address": "10.0.1.10",
      "reboot_required": false,
      "auto_update": true,
      "last_scan": "2026-03-17T10:30:00",
      "pending_updates_count": 5,
      "security_updates_count": 1,
      "tags": [
        { "id": 1, "name": "production", "color": "#28a745" }
      ],
      "host": { "id": 1, "name": "pve-node-01" },
      "services": [
        { "name": "postgresql", "unit_name": "postgresql.service", "status": "running" }
      ]
    }
  ],
  "meta": { "page": 1, "per_page": 50, "total": 42 }
}
```

### Guest Detail

```
GET /api/v1/guests/<guest_id>
```

Full guest details including pending update packages.

**Permission:** User must have tag-based access to the guest. Returns `403` otherwise.

**Response (200):**
```json
{
  "data": {
    "id": 1,
    "name": "web-server",
    "vmid": 100,
    "guest_type": "vm",
    "status": "updates-available",
    "power_state": "running",
    "ip_address": "10.0.1.10",
    "reboot_required": true,
    "auto_update": false,
    "last_scan": "2026-03-17T10:30:00",
    "pending_updates_count": 3,
    "security_updates_count": 1,
    "tags": [ { "id": 1, "name": "production", "color": "#28a745" } ],
    "host": { "id": 1, "name": "pve-node-01" },
    "services": [
      { "name": "postgresql", "unit_name": "postgresql.service", "status": "running" }
    ],
    "updates": [
      {
        "package_name": "linux-image-6.1",
        "current_version": "6.1.0-18",
        "available_version": "6.1.0-20",
        "severity": "critical"
      },
      {
        "package_name": "curl",
        "current_version": "7.88.1-10",
        "available_version": "7.88.1-10+deb12u5",
        "severity": "normal"
      }
    ]
  }
}
```

**Errors:** `403` (no tag access), `404` (not found or disabled)

### Power Action

```
POST /api/v1/guests/<guest_id>/power
```

Execute a power action on a guest VM or container.

**Permission:** `can_manage_guests` + tag-based access to the guest.

**Request:**
```json
{
  "action": "start"
}
```

Valid actions: `start`, `shutdown`, `stop`, `reboot`

**Response (200):**
```json
{
  "data": {
    "ok": true,
    "message": "Start command sent."
  }
}
```

**Errors:** `400` (invalid action, not linked to host), `403` (insufficient permissions), `404` (not found), `500` (Proxmox API failure)

---

## Hosts

### List Hosts

```
GET /api/v1/hosts
```

List all Proxmox hosts with guest counts.

**Permission:** `can_view_hosts`

**Response (200):**
```json
{
  "data": [
    {
      "id": 1,
      "name": "pve-node-01",
      "hostname": "10.0.0.1",
      "port": 8006,
      "host_type": "pve",
      "tags": [{"id": 3, "name": "rack-a", "color": "#198754"}],
      "guest_count": 15
    },
    {
      "id": 2,
      "name": "pbs-backup",
      "hostname": "10.0.0.5",
      "port": 8007,
      "host_type": "pbs",
      "tags": [],
      "guest_count": 0
    }
  ]
}
```

### Host Detail

```
GET /api/v1/hosts/<host_id>
```

Host details with live stats from the Proxmox API (PVE hosts only).

**Permission:** `can_view_hosts`

**Response (200):**
```json
{
  "data": {
    "id": 1,
    "name": "pve-node-01",
    "hostname": "10.0.0.1",
    "port": 8006,
    "host_type": "pve",
    "tags": [{"id": 3, "name": "rack-a", "color": "#198754"}],
    "verify_ssl": false,
    "live_stats": {
      "cpu": 0.15,
      "maxcpu": 16,
      "mem": 17179869184,
      "maxmem": 34359738368,
      "uptime": 864000,
      "status": "online"
    }
  }
}
```

The `live_stats` field is omitted for PBS hosts or if the Proxmox API is unreachable. `tags` lists the host's [tags](Hosts#host-tags), which scope IPMI power control.

**Errors:** `403` (insufficient permissions), `404` (not found)

---

## Services

### List Services

```
GET /api/v1/services
```

All monitored services grouped by guest. Only includes guests the user has access to.

**Permission:** `can_view_services`

**Response (200):**
```json
{
  "data": [
    {
      "guest_id": 1,
      "guest_name": "web-server",
      "services": [
        {
          "id": 10,
          "name": "postgresql",
          "unit_name": "postgresql.service",
          "port": 5432,
          "status": "running",
          "last_checked": "2026-03-17T10:30:00"
        },
        {
          "id": 11,
          "name": "redis",
          "unit_name": "redis-server.service",
          "port": 6379,
          "status": "running",
          "last_checked": "2026-03-17T10:30:00"
        }
      ]
    }
  ]
}
```

Service `status` values: `running`, `stopped`, `failed`, `unknown`

---

## Push Webhooks

Register mobile devices to receive push notifications when alertable events occur. The server POSTs to the registered URL whenever a subscribed event is detected during scans. Notifications are only sent for guests the user has tag-based access to.

### Supported Events

| Event | Trigger |
|-------|---------|
| `security_update` | New critical/security APT updates discovered |
| `service_down` | A monitored service transitions to `failed` status |
| `reboot_required` | Guest flagged as needing a reboot |
| `guest_error` | Guest scan failed with an error |

### List Webhooks

```
GET /api/v1/push
```

Returns the authenticated user's webhook registrations. Device tokens are redacted.

**Response (200):**
```json
{
  "data": [
    {
      "id": 1,
      "url": "https://fcm.googleapis.com/v1/projects/my-app/messages:send",
      "device_token": "dGhpcyBp...",
      "platform": "ios",
      "events": ["security_update", "service_down"],
      "created_at": "2026-03-17T12:00:00"
    }
  ]
}
```

### Register Webhook

```
POST /api/v1/push/register
```

Register or update a device for push notifications. If a registration with the same `device_token` already exists for the user, it is updated (upsert).

**Request:**
```json
{
  "url": "https://fcm.googleapis.com/v1/projects/my-app/messages:send",
  "device_token": "device-push-token-from-apns-or-fcm",
  "platform": "ios",
  "events": ["security_update", "service_down", "reboot_required"]
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `url` | string | yes | Webhook endpoint URL (your push notification service) |
| `device_token` | string | yes | Device-specific push token from APNs or FCM |
| `platform` | string | yes | `ios` or `android` |
| `events` | array | yes | Non-empty list of event types to subscribe to |

**Response (201):**
```json
{
  "data": { "ok": true }
}
```

**Errors:** `400` (missing fields, invalid platform, invalid events)

### Webhook Payload

When an event occurs, the server POSTs the following JSON to each matching webhook URL:

```json
{
  "event": "service_down",
  "guest_id": 8,
  "guest_name": "db-server",
  "guest_type": "vm",
  "details": {
    "service": "postgresql",
    "unit": "postgresql.service"
  },
  "device_token": "device-push-token-from-apns-or-fcm"
}
```

The `details` object varies by event type:
- `security_update`: `{"count": 3}` — number of security updates
- `service_down`: `{"service": "postgresql", "unit": "postgresql.service"}`
- `reboot_required`: `{}` — empty
- `guest_error`: `{"error": "scan failed"}` — generic error description

### Delete Webhook

```
DELETE /api/v1/push/<webhook_id>
```

Unregister a push webhook. Users can only delete their own registrations.

**Response (200):**
```json
{
  "data": { "ok": true }
}
```

**Errors:** `403` (not your webhook), `404` (not found)

---

## Polling Strategy

Recommended polling intervals for the mobile app:

| Endpoint | Interval | Notes |
|----------|----------|-------|
| `/api/v1/dashboard/summary` | 30-60 seconds | Use `ETag`/`If-None-Match` to avoid re-downloading unchanged data |
| `/api/v1/dashboard/alerts` | 60-120 seconds | Drives badge counts and notification display |
| `/api/v1/guests` | On demand | Fetch when user navigates to guest list |
| `/api/v1/me` | On app launch | Cache locally, refresh on token refresh |

### ETag Usage

1. First request: `GET /api/v1/dashboard/summary` with `Authorization: Bearer <token>`
2. Response includes: `ETag: "a1b2c3d4e5f6"`
3. Subsequent request: add `If-None-Match: "a1b2c3d4e5f6"` header
4. If data unchanged: `304 Not Modified` (empty body, saves bandwidth)
5. If data changed: `200 OK` with new data and new `ETag`

### Token Refresh Flow

1. Access token expires (15 min) — API returns `401` with code `TOKEN_EXPIRED`
2. App calls `POST /api/v1/auth/refresh` with the refresh token
3. New access token returned — retry the original request
4. If refresh token is also expired (30 days) — redirect user to login

---

## Permissions Reference

| Endpoint | Method | Permission Required |
|----------|--------|-------------------|
| `/api/v1/auth/login` | POST | None |
| `/api/v1/auth/refresh` | POST | None |
| `/api/v1/auth/logout` | POST | None |
| `/api/v1/me` | GET | Any authenticated user |
| `/api/v1/dashboard/summary` | GET | Any authenticated user |
| `/api/v1/dashboard/alerts` | GET | Any authenticated user |
| `/api/v1/guests` | GET | Any authenticated user (tag-filtered) |
| `/api/v1/guests/<id>` | GET | Tag-based access to guest |
| `/api/v1/guests/<id>/power` | POST | `can_manage_guests` + tag access |
| `/api/v1/hosts` | GET | `can_view_hosts` |
| `/api/v1/hosts/<id>` | GET | `can_view_hosts` |
| `/api/v1/services` | GET | `can_view_services` |
| `/api/v1/push` | GET | Any authenticated user (own only) |
| `/api/v1/push/register` | POST | Any authenticated user |
| `/api/v1/push/<id>` | DELETE | Any authenticated user (own only) |
