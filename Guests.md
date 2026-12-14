# Guests

Guests are the VMs and containers managed by the tool. They can be discovered automatically from Proxmox, [created from the tool](#creating-guests), or added manually.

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
- Assigned credential, maintenance window, auto-update toggle. The credential dropdown lists only credentials that can be used on this guest and that you may pick (see [Configuration — Limiting a Credential to Tags](Configuration#limiting-a-credential-to-tags))
- For a container created with a saved root password, a **Root password** row with a **Reveal** button (admins only; see [Saved Root Password](#saved-root-password))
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

1. Assign a [Configuration#maintenance-windows](maintenance window) to the guest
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

## Creating Guests

**Guests > Create VM / CT** provisions a new container or virtual machine on a Proxmox VE host and adds it to the guest list once Proxmox has finished. The button is shown to users with the `can_create_guests` permission.

### What You Can Create

| Type | What you get |
|------|--------------|
| **Container (CT)** | A container built from a template already downloaded to the node, ready to boot. Root disk, CPU, memory and swap, bridge with optional VLAN, DHCP or a static IPv4 address with gateway, unprivileged with nesting enabled by default (both can be unticked). Optionally a root password and SSH public keys. |
| **Virtual Machine (VM)** | An empty VM with an optional installer ISO attached; install the operating system from the Proxmox console. VirtIO SCSI disk and VirtIO network by default. Choosing UEFI adds an EFI disk, and a TPM 2.0 device can be added for Windows 11; Windows OS types get SATA and e1000 hardware the installer can see without VirtIO drivers. |

Defaults are 512 MiB memory and an 8 GiB disk for a container, and 2048 MiB and 32 GiB for a VM. The form lists only what the selected host's node actually has: its storages, container templates, ISOs and bridges. Templates and ISOs are not downloaded by the tool; add them in Proxmox first.

### Steps

1. Go to **Guests > Create VM / CT**
2. Pick the host, then **Container** or **Virtual Machine**
3. Set the name and VMID (the next free VMID is suggested)
4. Choose the template or ISO, the storage, and the CPU, memory and disk sizes
5. Choose the bridge, optional VLAN, and DHCP or a static address such as `10.0.0.50/24` with its gateway
6. For a container, set root access: a root password, SSH public keys, or both. If you set a password, choose whether the tool keeps it (see [Saved Root Password](#saved-root-password))
7. Under **In this tool**, pick tags and optionally an SSH credential for the new guest. A credential shown as "— *tag* only" needs the guest to get that tag
8. Choose whether to start the guest when it is created and whether to start it at boot, then create

The guest is created on the selected host's own node. A progress page shows the live Proxmox task log; when the task finishes, the guest is added to the guest list with its VMID, tags, IP address (if static) and MAC address, and the page links straight to it. A failed or cancelled task adds nothing.

### Tags and Credentials

- Tags picked on the form are set in Proxmox as well, so they survive the next **Discover Guests**
- A user below admin tier must pick at least one of their own tags, because tags are what let them see the guest afterwards (see [User Management](User-Management#tags))
- For a container, **Authorize that credential's public key for root** adds the public half of the chosen key-based SSH credential to root's `authorized_keys`, so the tool can scan and open a terminal on the new container straight away

- A credential limited to tags is only accepted if the new guest gets one of those tags, and a user below admin tier is only offered credentials that share a tag with them. **Use default** with **Authorize** ticked needs a key-based default credential to exist (see [Configuration — Limiting a Credential to Tags](Configuration#limiting-a-credential-to-tags))

### Saved Root Password

When you set a root password for a new container, **Save the root password in this tool** is ticked by default. The tool then keeps the password, encrypted, so that an admin can look it up later. Untick the box and the tool forgets the password as soon as it has been sent to Proxmox.

| Question | Answer |
|----------|--------|
| **What is saved?** | The root password of a container, as it was set at creation. Nothing is saved for a VM: a VM is installed from an ISO, so the tool never sees a password for it. |
| **Who can look it up?** | Users at admin tier (Admin and Super Admin) who can see the guest. They get a **Root password** row with a **Reveal** button on the guest's detail page. The user who created the container cannot look it up unless they are an admin. |
| **Where else is it?** | Under **Security > Credentials**, listed as `root@<name> (CT <vmid>)` with a "saved root password" badge and its own **Reveal** button. That tab is for Super Admins (it needs `can_manage_credentials`). |
| **What does Reveal do?** | It fetches the password when you click, shows it for one minute with **Copy** and **Hide** buttons, then hides it again. The password is not in the page until you click. |
| **Is it logged?** | Yes. Every reveal is audit-logged as `credential_reveal` with the user, the guest and the time. The password itself is never written to the audit log. |

Things to know:

- **It is not an SSH credential.** The tool does not use it to scan the guest or open a terminal, it is not offered in any credential dropdown, and it cannot be made the default credential. Many container templates do not let root log in over SSH with a password, so expect to use it at the Proxmox console
- **It is the password set at creation.** If root's password is later changed inside the container, the saved copy is not updated. A Super Admin can replace or delete it under **Security > Credentials**
- **A failed creation saves nothing.** If Proxmox reports that the creation task failed or was cancelled, the saved password is removed again
- **Removing the guest keeps the password.** If the guest is deleted from the tool, the saved password stays under **Security > Credentials**, marked "No guest in this tool", until a Super Admin deletes it. If a new guest is later created on the same VMID, the old guest's saved password is removed

### Permissions Required

| Who | Needs |
|-----|-------|
| The user | `can_create_guests`. Super Admin and Admin have it by default; Operator, Viewer and Moderator do not. It can be turned on for a custom role under **Security > Roles** |
| The Proxmox API user or token | `VM.Allocate`, `Datastore.AllocateSpace`, `Datastore.Audit` and `SDN.Use`, plus `Sys.Audit` to list the node's bridges |

If the API user lacks these, the create is refused and the page says the Proxmox API user is not allowed to create guests. A read-only token can discover guests but cannot create them.

### Validation

The form is checked before anything is sent to Proxmox, and a rejected form keeps what you entered (except passwords):

- The VMID must be free in the cluster
- A static address needs its prefix length and must be a host address, not the network or broadcast address
- The root password and its confirmation must match
- SSH public keys must be valid public keys, one per line

Creating a guest is audit-logged as `guest_create`; the entry records whether a root password was saved, never the password.

## Adding Standalone Guests

To add a guest not managed by Proxmox:

1. Go to **Guests > Add Guest**
2. Enter the guest name, type (VM or CT), and IP address
3. Assign a credential for SSH access
4. Optionally assign tags, maintenance window, and other settings
5. Save

Standalone guests support all features except Proxmox-specific ones (power actions, snapshots, backups, replication).