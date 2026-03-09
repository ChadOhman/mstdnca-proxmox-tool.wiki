# SSH Terminal

The tool provides a browser-based SSH terminal powered by xterm.js and WebSocket connections via Flask-Sock.

## Accessing the Terminal

1. Navigate to **Terminal** to see a list of guests you can connect to
2. Click a guest to open an SSH session
3. Or use the **Terminal** button on any guest's detail page

### Permissions

SSH terminal access requires the `can_ssh` permission flag on your role.

## Connection

### IP Resolution

When connecting to a guest, the tool resolves the target IP in this order:

1. **Stored IP address** — The IP saved on the guest record
2. **Proxmox API lookup** — Queries the Proxmox API for guest network interfaces
3. **UniFi MAC lookup** — If the guest has a MAC address, looks up the IP from the UniFi controller

### Credential Resolution

Credentials are resolved in this order:

1. **Per-guest credential** — A specific credential assigned to the guest
2. **Default credential** — The credential marked as default in credential management
3. **Ad-hoc credentials** — Entered at connection time via a form on the terminal page

Ad-hoc credentials are encrypted and stored in your session for the duration of the browser session. They are never persisted to the database.

### Supported Key Types

For SSH key authentication:
- RSA
- Ed25519
- ECDSA

### Sudo Support

If the SSH credential has a sudo password configured and the user is not `root`, the tool automatically sends the sudo password when a `sudo` prompt is detected.

## Terminal Features

| Feature | Details |
|---------|---------|
| Terminal emulator | xterm.js with 256-color support |
| Default size | 120 columns x 40 rows |
| Auto-resize | Terminal resizes dynamically when the browser window changes |
| Idle timeout | 30 minutes (1800 seconds) — session auto-closes after inactivity |
| Popout mode | Open the terminal in a standalone window (no navbar) |

## Session Sharing & Collaboration

Terminal sessions support real-time collaboration where multiple users can view the same session.

### How It Works

1. When you connect to a guest, a **terminal session** is registered in the session registry
2. Other users can see active sessions on the Terminal page
3. Clicking **Follow** opens a read-only view of the session

### Follow Mode

- Followers see the terminal output in real-time
- Followers **cannot** type or send commands — it is read-only
- A 100KB ring buffer stores recent terminal output so followers joining mid-session can catch up
- The session owner sees a list of followers

### Session Lifecycle

- Sessions are tracked in-process (requires single-worker deployment — see [Architecture](Architecture))
- When the session owner disconnects, the session is removed from the registry
- All followers are disconnected when the session ends

## Snapshot Gating

If snapshot gating is enabled (see [Guests — Snapshot Gating](Guests#snapshot-gating)), non-admin users may be prompted to create a snapshot before connecting via SSH. This provides a safety net in case terminal commands cause issues.

## Audit Logging

Terminal connections and disconnections are logged in the audit log with:
- The guest connected to
- Session ID
- Connection duration (on disconnect)
- IP address of the user

## Tag Filtering

The terminal guest list respects tag-based access control:
- Non-admin users only see guests that share their assigned tags
- The tag filter dropdown is available for quick filtering