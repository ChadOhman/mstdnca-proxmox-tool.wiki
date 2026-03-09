# Guests

Guests are the VMs and containers managed by the tool. They can be discovered automatically from Proxmox or added manually.

## Guest Types

| Type | Description |
|------|-------------|
| **VM** (qemu) | Proxmox virtual machine |
| **CT** (lxc) | Proxmox LXC container |
| **Standalone** | Bare-metal servers or non-Proxmox guests (added manually with IP + credential) |

## Guest Discovery

Guests are discovered automatically from connected Proxmox hosts:

- **Automatic discovery** runs on a configurable interval (default: 4 hours)
- **Manual discovery** via Hosts > Discover Guests (single host) or Discover All
- Discovery imports guest name, VMID, type (VM/CT), MAC address, and tags from Proxmox
- Tags from Proxmox are synced (supports semicolon and comma separators)

### VMID Reuse Detection

If a VMID is reused (e.g., a guest was destroyed and a new one created with the same ID), the tool detects the type change and automatically clears stale scan data, services, and update packages from the old guest.

## Guest List

Navigate to **Guests** to see all managed guests. The list shows:

- Guest name, type (VM/CT badge), host, VMID
- Power state (running/stopped)
- Update status (up-to-date, updates available, security updates, error, never scanned)
- Reboot required indicator
- Replication indicator
- Tags

### Filtering

- **By tag** — Filter to guests with a specific tag, "My Tags" (your assigned tags), or "All Tags"
- **By status** — Filter by update status
- Tag filter is saved in your session for persistence across page loads

## Guest Detail Page

Click any guest to view its detail page with:

- IP address, connection method, power state
- Assigned credential, maintenance window, auto-update toggle
- Tags and backup defaults
- Pending updates with severity and reboot indicators
- Recent audit log entries

## Package Scanning

Scanning checks guests for available APT updates.

### How It Works

1. Connects to the guest via SSH (or QEMU guest agent for VMs without network)
2. Runs `apt-get update` to refresh package lists
3. Parses available upgrades and records each package with version info
4. Classifies severity: **critical** (security), **important**, or **normal**
5. Detects reboot-required packages (kernel, systemd, libc6, initramfs-tools, grub, etc.)

### Scan Triggers

- **Automatic** — Background scheduler runs every N hours (configurable)
- **Manual (single)** — Click "Scan" on a guest's detail page
- **Manual (all)** — "Scan All" button (super admin only)

### Connection Methods

| Method | Description |
|--------|-------------|
| `ssh` | Direct SSH connection using stored or default credential |
| `agent` | Proxmox QEMU guest agent (for VMs without network access) |
| `auto` | Try SSH first, fall back to QEMU agent |

## Applying Updates

Updates can be applied manually or automatically during maintenance windows.

### Manual Updates

1. Navigate to the guest's detail page
2. Click **Apply Updates**
3. Choose update type: `upgrade` (safe) or `dist-upgrade` (includes held-back packages)
4. The update runs as a background job with streaming output visible in the UI
5. After completion, the guest is re-scanned to verify the update

### Cancellation

Running update jobs can be cancelled from the guest detail page or the tasks list.

### Auto-Updates

1. Assign a [[Configuration#maintenance-windows|maintenance window]] to the guest
2. Enable **Auto-Update** on the guest
3. The scheduler will apply updates during the assigned window

### Reboot Detection

After applying updates, the tool checks if a reboot is required based on the packages that were updated. The reboot-required flag is displayed on the guest's card in the list view.

## Power Actions

For Proxmox-managed guests, power actions are available on the detail page:

| Action | Description |
|--------|-------------|
| **Start** | Power on the guest |
| **Stop** | Force stop (immediate) |
| **Shutdown** | Graceful shutdown via ACPI |
| **Reboot** | Graceful reboot |

Power actions require the `can_manage_guests` permission and are audit-logged.

## Snapshots

Manage Proxmox snapshots from the guest detail page.

| Action | Description |
|--------|-------------|
| **Create** | Create a snapshot with an optional description |
| **Delete** | Remove a snapshot |
| **Rollback** | Revert the guest to a snapshot's state |

### Snapshot Gating

An optional safety feature that requires non-admin users to have a recent snapshot before performing certain actions (SSH access, updates). This can be enabled globally under **Security > Access Settings > Snapshot Gating** or per-guest (`require_snapshot` setting: `inherit`, `yes`, or `no`).

## Backups

Manage Proxmox backups from the guest detail page.

| Action | Description |
|--------|-------------|
| **Create** | Create a backup with storage, mode, and compression options |
| **Delete** | Remove a backup |
| **Protect/Unprotect** | Toggle backup protection (prevents accidental deletion) |
| **Notes** | Add or edit notes on a backup |

### Backup Defaults Hierarchy

When creating a backup, settings are resolved in order:
1. **Per-guest** overrides (set on the guest detail page)
2. **Per-tag** defaults (set under Settings > Backup Defaults)
3. **Global** defaults (set under Settings > Backup Defaults)

## Replication

View and manage Proxmox replication jobs for guests:

- View current replication status and target node
- Create new replication jobs (specifying target node and schedule)
- Delete existing replication jobs

The replication target is displayed as an indicator on the guest list.

## UniFi Integration

For guests with a MAC address (discovered from Proxmox), UniFi client actions are available on the detail page:

| Action | Description |
|--------|-------------|
| **Reconnect** | Force the client to reconnect to the network |
| **Block** | Block the client from the network |
| **Unblock** | Unblock a previously blocked client |

## Adding Standalone Guests

To add a guest not managed by Proxmox:

1. Go to **Guests > Add Guest**
2. Enter the guest name, type (VM or CT), and IP address
3. Assign a credential for SSH access
4. Optionally assign tags, maintenance window, and other settings
5. Save

Standalone guests support all features except Proxmox-specific ones (power actions, snapshots, backups, replication).