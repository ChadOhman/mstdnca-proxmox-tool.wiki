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
| Tag a host | `can_manage_hosts` (see [Host Tags](#host-tags)) |
| Power a host on or off | `can_manage_ipmi`, limited by [host tags](#host-tags) below admin tier |
| Discover guests | Super admin only |

## Host Detail Page

Click a host to view its detail page:

### PVE Hosts

- **Node Status** — CPU, memory, swap, uptime, kernel version
- **Storage** — All storage pools with usage, type, and status
- **Guests** — List of all VMs and CTs on this node with power state and update status

### PBS Hosts

- **Datastore Status** — All datastores with usage, total size, and backup counts

## Host Tags

Hosts can carry the same tags as guests. Tags are created under **Security > Tags** (see [User Management](User-Management#tags)). Host tags live only in this tool: Proxmox nodes have no tags of their own, so nothing is synced to or from Proxmox and **Discover Guests** never changes them.

### Tagging a Host

1. Open the host's detail page
2. In the **Tags** card, tick the tags the host should carry
3. Click **Save Tags**

This needs `can_manage_hosts`. A user below admin tier can only change the tags of a host they are already scoped to, and cannot remove their own last tag from it, so tagging cannot be used to gain or lose access by accident. Changes are audit-logged as `host_tags_update` with the tags before and after.

### Filtering by Tag

- **Hosts** page: a tag dropdown next to the status filter, including **Untagged**. Each host card shows its tags; clicking one filters to it. The choice is remembered for your session
- **IPMI** page: a tag dropdown listing the tags carried by IPMI-enabled hosts

### Who Can Power a Host

Physical power control (power on, graceful shutdown, restart, force off) goes through the host's BMC from the **IPMI** page. It needs the `can_manage_ipmi` permission, and host tags decide which hosts that permission applies to:

| User | Can power |
|------|-----------|
| Super Admin, Admin, or a custom role with the *admin* base tier | Every host |
| A role below admin tier with `can_manage_ipmi` | Only hosts that share at least one of the user's tags |
| Anyone, on an **untagged** host | Admin tier only |

When power is withheld, the host's IPMI page shows why and names the tags required instead of the power buttons. The same rule applies to the [AI Assistant](AI-Assistant)'s `control_ipmi_power` tool.

Viewing is not restricted by tags: anyone with `can_view_hosts` sees every host, and anyone with `can_view_ipmi` sees every host's hardware health.

**Upgrading:** before host tags existed, `can_manage_ipmi` applied to every host. A custom role below admin tier that has it now has no power control until its hosts are tagged and its users hold a matching tag. The built-in roles are unaffected, because only Super Admin and Admin have `can_manage_ipmi` by default.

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
3. A credential limited to tags can only be assigned to a host carrying one of those [host tags](#host-tags), and is not used if the host later loses the tag

See [Configuration — Credentials](Configuration#credentials) for credential setup.