# API Reference

The tool provides two sets of API endpoints:

- **Internal API** (`/api`) — Used by the web UI via HTMX and JavaScript. Session-based auth.
- **Mobile API v1** (`/api/v1`) — REST API for the iOS/Android mobile app. JWT token auth. See [[Mobile API]] for full documentation.

## Internal API Authentication

All `/api` endpoints require authentication via one of:

- **Session cookie** — Obtained by logging in via the web UI (`/login`)
- **Cloudflare Access JWT** — `CF_Authorization` cookie set by Cloudflare Zero Trust
- **Local network bypass** — Requests from trusted subnets are auto-authenticated (see [Authentication](Authentication))

Unauthenticated requests are redirected to the login page (HTML endpoints) or receive a `401` / `302` response (JSON endpoints). Additionally, each endpoint enforces its own permission requirements as noted below.

## Scanning

### Scan Single Guest

```
POST /api/scan/<guest_id>
```

Triggers an APT update scan for a single guest. Runs synchronously and redirects back to the guest detail page.

**Permission:** `can_update`

### Scan All Guests

```
POST /api/scan-all
```

Triggers a background scan of all enabled guests. Only accessible to super admins.

**Permission:** Super admin only

## Update Jobs

### Apply Updates

```
POST /api/apply/<guest_id>
```

Starts a background update job for the guest. Accepts an optional `dist_upgrade` form parameter (truthy value triggers `dist-upgrade` instead of `upgrade`).

**Permission:** `can_update`

**Response:** Redirects to the progress page.

### Update Progress (SSE)

```
GET /api/apply/<guest_id>/progress
```

Returns a server-sent events (SSE) stream with real-time update output.

**Event format:**
```
data: {"log": "...", "running": true, "success": null}
```

### Update Status

```
GET /api/apply/<guest_id>/status
```

Returns the current status of an update job as JSON.

**Response:**
```json
{
  "running": false,
  "success": true,
  "cancelled": false,
  "reboot_required": true,
  "log": "Reading package lists...\n...",
  "started_at": "2026-03-09T12:00:00+00:00"
}
```

### Cancel Update

```
POST /api/apply/<guest_id>/cancel
```

Requests cancellation of a running update job.

**Permission:** `can_update`

## Proxmox Task Jobs

### Task Progress (SSE)

```
GET /api/task/<guest_id>/<job_type>/progress
```

SSE stream for Proxmox task progress (e.g., snapshot creation, backup). The `job_type` identifies the operation.

### Task Status

```
GET /api/task/<guest_id>/<job_type>/status
```

JSON status of a Proxmox task job.

**Response:**
```json
{
  "running": false,
  "success": true,
  "log": "...",
  "label": "Creating snapshot",
  "started_at": "2026-03-09T12:00:00+00:00"
}
```

### Cancel Task

```
POST /api/task/<guest_id>/<job_type>/cancel
```

Request cancellation of a running Proxmox task.

## RRD Graph Data

### Guest RRD

```
GET /api/guests/<guest_id>/rrd
```

Returns Proxmox RRD (round-robin database) graph data for a guest. Used to render CPU, memory, disk, and network charts.

**Query Parameters:**
- `timeframe` — RRD timeframe (e.g., `hour`, `day`, `week`, `month`, `year`)

**Response:** JSON array of data points with timestamps and metric values.

### Host RRD

```
GET /api/hosts/<host_id>/rrd
```

Returns RRD graph data for a Proxmox host node.

**Query Parameters:**
- `timeframe` — RRD timeframe
- `node` — Optional node name (for multi-node hosts)

## Dashboard Statistics

### Host Stats

```
GET /api/dashboard/host-stats
```

Returns aggregated host statistics for the dashboard.

**Response:** HTML fragment (for HTMX) with host count, total CPU/memory, and per-host status.

### Guest Stats

```
GET /api/dashboard/guest-stats
```

Returns aggregated guest statistics for the dashboard, respecting tag-based access control.

**Response:** HTML fragment with update counts, power states, and service health.

### Host Guest Stats

```
GET /api/hosts/<host_id>/guest-stats
```

Returns guest statistics for a specific host.

## UniFi Stats

### Guest UniFi Stats

```
GET /api/guests/<guest_id>/unifi-stats
```

Returns UniFi client information for a guest (matched by MAC address).

**Response:** JSON with client details (IP, signal, network, etc.) or empty if no match.

## Collaboration

### Presence Stream (SSE)

```
GET /api/collab/stream
```

Server-sent events stream for real-time collaboration updates. Events include:

| Event | Description |
|-------|-------------|
| `presence` | User online/offline status changes |
| `activity` | User navigation and page changes |
| `terminal` | Terminal session started/ended |

### Presence Heartbeat

```
POST /api/collab/presence
```

Send a heartbeat to indicate the current user is active.

**Form Parameters:**
- `page` — Current page identifier (e.g., `guests:42`)

The collaboration system uses a 90-second presence timeout. Clients should send heartbeats every 30-60 seconds.

### Terminal Sessions

```
GET /api/collab/terminal-sessions
```

Returns a list of active terminal sessions.

**Response:**
```json
[
  {
    "session_id": "abc123",
    "guest_id": 42,
    "guest_name": "web-server",
    "user": "admin",
    "started_at": "2026-03-09T12:00:00+00:00"
  }
]
```

### Cursor Update

```
GET /api/collab/cursor?x=<x>&y=<y>&page=<page>
```

Update the current user's cursor position for co-presence display.

### Get Cursors

```
GET /api/collab/cursors?page=<page>
```

Get all active cursor positions for a specific page.

**Response:** JSON object mapping user IDs to cursor positions.

## Health Check

```
GET /health
```

Simple health check endpoint that verifies database connectivity.

**Response:**
- `200 OK` with `{"status": "healthy"}` if the database is accessible
- `500` if the database connection fails

## Prometheus Metrics

```
GET /metrics
```

Prometheus text exposition format metrics endpoint. See [[Prometheus]] for details.