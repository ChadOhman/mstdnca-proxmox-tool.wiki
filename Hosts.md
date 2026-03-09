# Hosts

Hosts are your Proxmox VE and Proxmox Backup Server nodes. The tool connects to them via API to discover and manage guests.

## Host Types

| Type | Description | Features |
|------|-------------|----------|
| **PVE** (Proxmox VE) | Hypervisor running VMs and containers | Guest discovery, node status, storage, snapshots, backups, power actions |
| **PBS** (Proxmox Backup Server) | Backup storage server | Datastore status, backup management |

## Adding a Host

1. Navigate to **Hosts > Add Host**
2. Fill in the connection details (see [Configuration](Configuration#adding-proxmox-hosts))
3. Click **Test Connection** to verify API access
4. Save the host
5. Click **Discover Guests** to import all VMs and CTs

### Permissions Required

| Action | Permission |
|--------|-----------|
| View hosts | `can_view_hosts` |
| Add/edit/delete hosts | `can_manage_hosts` |
| Discover guests | Super admin only |

## Host Detail Page

Click a host to view its detail page:

### PVE Hosts

- **Node Status** — CPU, memory, swap, uptime, kernel version
- **Storage** — All storage pools with usage, type, and status
- **Guests** — List of all VMs and CTs on this node with power state and update status

### PBS Hosts

- **Datastore Status** — All datastores with usage, total size, and backup counts

## Guest Discovery

Discovery connects to the Proxmox API and imports all guests.

### Per-Host Discovery

Click **Discover Guests** on a host's detail page to discover guests from that host only.

### All-Host Discovery

Click **Discover All** on the hosts list page to discover guests from all connected hosts at once. This is a super admin operation.

### What Discovery Does

1. Queries the Proxmox API for all VMs and CTs across all nodes
2. Creates or updates guest records with:
   - Name, VMID, guest type (VM/CT)
   - MAC address (from network configuration)
   - Tags (synced from Proxmox, supports `;` and `,` separators)
   - Power state
3. Detects VMID reuse (type changes) and clears stale data
4. Checks replication status for each guest

### Automatic Discovery

A background job runs discovery at a configurable interval (default: 4 hours). See [Configuration](Configuration#scan-settings).

## Host APT Updates

For PVE hosts with an SSH credential assigned, you can check and apply APT updates on the host itself (not just its guests).

### Checking for Updates

1. Navigate to the host detail page
2. Click **Check Updates** to run `apt-get update` and list available packages
3. Packages are displayed with name, current version, and available version

### Applying Updates

1. Click **Apply Updates** after checking
2. The update runs as a background SSH job with streaming output
3. Progress is displayed in real-time in the browser
4. Jobs can be cancelled while running

### SSH Credential

To use host-level APT operations, assign an SSH credential to the host:
1. On the host detail page, select an SSH credential from the dropdown
2. The credential must have access to the host (typically `root` with a password or SSH key)

See [Configuration — Credentials](Configuration#credentials) for credential setup.