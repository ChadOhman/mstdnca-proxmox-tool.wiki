# AI Assistant

A chat sidebar, available on every page, that answers questions about your infrastructure and carries out routine actions on request. It is powered by the Claude API and works through a fixed set of **tools**: the model can only see and do what the tools expose, every tool enforces the same permission the equivalent page enforces, and anything that changes state has to be confirmed by you before it runs.

Open it with the robot button in the bottom-right corner of any page. Press **Enter** to send (Shift+Enter for a new line). The chat-session menu in the sidebar header lists earlier conversations and lets you start a new one or delete old ones.

## Enabling it

Under **Settings > AI Assistant** (super admin):

| Field | Description |
|-------|-------------|
| Enable AI Assistant | Master switch. When off, the sidebar button is still visible but every request is refused. |
| API key | An Anthropic API key (`sk-ant-...`). Encrypted at rest; the field shows *Configured* once one is stored. |
| Model | Claude Sonnet 5 (default), Claude Opus 5 or Claude Haiku 4.5. A previously saved model that is no longer offered is kept selected and labelled *legacy*. |
| Max tokens | Longest reply the model may produce (default 16000). |
| Daily request limit | Per-user cap on chat requests in any rolling 24 hours (default 100). |

**Test Connection** sends a one-token request with the saved key and reports the model that answered.

Users additionally need the `can_use_ai` permission on their role (Super Admin and Admin have it by default; see [User Management](User-Management)).

## What it knows

The model receives a system prompt describing the tool, the current user and their permissions, and the page they are on. When the sidebar is opened from a guest's detail page, that guest's identity, IP, power state, host, pending updates, services and tags are included so questions like "why is this one red?" work without naming it.

Everything else comes from tools, called live during the conversation. Each tool call and its result are shown as a collapsible block under the reply, so you can see exactly what was looked up.

Guests carry two identifiers in the tool's answers: the tool's own guest ID (used by the tools) and the Proxmox VMID (what "CT 103" refers to). The assistant is told to resolve names through `list_guests` first.

## Tools

The assistant is only offered the tools its user is allowed to use. A tool with no permission listed is available to anyone with `can_use_ai`, subject to the same tag-based guest scoping as the web pages.

### Guests

| Tool | Permission | What it does |
|------|------------|--------------|
| `list_guests` | — | Every VM and CT the user may see, with power state, update counts, lock and tags. |
| `get_guest_details` | — | One guest with its pending packages and monitored services. |
| `get_guest_updates` | — | Pending packages for a guest with severity and reboot requirement. |
| `get_guest_resource_usage` | — | **Live** CPU %, memory, disk, swap (containers), uptime and network totals from Proxmox. |
| `get_guest_performance_history` | — | Average and peak CPU and memory over the last hour, day, week, month or year, and when memory peaked. |
| `control_guest_power` | `can_manage_guests` | Start, graceful shutdown, hard stop or reboot. The preview reports the current power state and any lock. |
| `list_snapshots` | — | A guest's snapshots and whether its storage supports them. |
| `manage_snapshot` | `can_manage_guests` | Create, delete or roll back a snapshot. Delete and rollback are flagged as irreversible. |
| `list_backups` | — | Backup archives with size, age, protection and verification state, the guest's effective backup defaults, and the backup-capable storages on its node. |
| `manage_backup` | `can_manage_guests` | Create, delete, restore, protect or unprotect a backup. Restore replaces the guest and additionally requires the guest's exact name in `confirm_name`, as the web form does. |

### Services and audit

| Tool | Permission | What it does |
|------|------------|--------------|
| `list_services` | `can_view_services` | Monitored services across accessible guests with their status. |
| `control_service` | `can_view_services` + `can_edit_services` | Start, stop or restart a monitored service. |
| `list_audit_logs` | `can_view_audit_log` | Recent audit entries, filterable by action, resource type and age. |

### Hosts

| Tool | Permission | What it does |
|------|------------|--------------|
| `get_host_status` | `can_view_hosts` | Every PVE/PBS host with **live** CPU, load, memory, swap, root filesystem, uptime and version, plus each PVE storage pool (usage, active) or PBS datastore (usage, backup groups). Unreachable hosts are reported offline. |
| `get_host_updates` | `can_view_hosts` | Pending apt packages on the node itself, queried live with severity; falls back to the last scheduled scan if the host is unreachable. Also reports a running or finished apply job. |
| `manage_host_updates` | `can_manage_hosts` | `refresh` runs apt-get update (no confirmation needed); `apply` runs the same SSH dist-upgrade job as the host page; `cancel` stops a running job. |
| `get_ipmi_status` | `can_view_ipmi` | BMC hardware status: physical power state, health and failing subsystems, model/serial/BIOS, temperatures, fans, power supplies, power draw, optionally the System Event Log. |
| `control_ipmi_power` | `can_manage_ipmi` | Physical power on, graceful shutdown, off, reset or cycle through the BMC. The preview reads the current power state and warns that off/reset/cycle take every guest on the host down. Below admin tier it only works on hosts carrying one of the user's tags ([host tags](Hosts#host-tags)), and is refused at the preview step otherwise. |

### Network (UniFi)

Read-only, and scoped exactly like the [UniFi Integration](UniFi-Integration) pages: the subnet filter and the user's tag-linked network restriction apply.

| Tool | Permission | What it does |
|------|------------|--------------|
| `list_unifi_devices` | `can_view_unifi` | Access points, switches and gateways with state, model, firmware, uptime, CPU/memory/temperature, client count, uplink and radio utilisation. |
| `list_unifi_clients` | `can_view_unifi` | Clients with IP, MAC, network, wired/wireless, the AP or switch (and port) they are on, SSID, signal, last seen and flags. Searchable by hostname, IP, MAC, network, SSID or vendor; can include clients seen in the last 30 days. A client whose MAC belongs to a VM/CT here is linked to that guest. |
| `get_unifi_health` | `can_view_unifi` | Site health per subsystem, WAN IP, ISP, latency, uptime and last speedtest, configured networks/VLANs and SSIDs. |

## Confirmation of actions

Every tool that changes something (`control_service`, `control_guest_power`, `manage_snapshot`, `manage_backup`, `manage_host_updates apply`, `control_ipmi_power`) is **two-phase**, enforced on the server rather than by the prompt:

1. The assistant's first call returns a *confirmation required* preview and does nothing. The preview names the target and, where relevant, its current state and a warning (a lock, a hard power-off, an irreversible delete or rollback).
2. The assistant relays that preview to you and waits. Only after you approve does it call the tool again with `confirm: true`, which performs the action.

The assistant is instructed never to confirm on its own and never to chain several actions on one approval. A backup restore also requires you to have typed the guest's exact name. Each executed action is audited under the same action name the web UI uses, with `via: ai_assistant` in the details, so the [audit log](User-Management#audit-logging) shows what the assistant did on whose behalf.

Errors from Proxmox, a BMC or the UniFi controller are reported to the assistant as a fixed message; the detail goes to the server log.

## Limits

- The daily request limit is per user over a rolling 24 hours; exceeding it returns *Daily request limit exceeded* until requests age out.
- One conversation runs at most five tool rounds before the assistant must answer.
- The chat panel renders headings, bold, italics, inline code, code blocks and bullet lists. It does not render tables, and the assistant is told to use bullets instead.
- Chat sessions and usage (input/output tokens per request) are stored per user. Deleting a session removes its messages.

## Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| *AI assistant is not enabled* | Turn it on under Settings > AI Assistant. |
| *AI client not configured* | No API key is stored, or the stored key could not be decrypted (secret key rotated). Re-enter the key. |
| *AI assistant access denied* | The user's role lacks `can_use_ai`. |
| The assistant says a tool is not available | The user's role lacks that tool's permission (see the tables above); the tool is simply not offered. |
| *NetworkError when attempting to fetch resource* on send (Firefox) | Fixed on main after v0.2.1 (PR #199): pressing Enter used to submit the form natively in Firefox, reloading the page mid-request. Update the tool. |
| Replies stop with *The AI assistant encountered an internal error* | Check the service log for `Chat stream error`; usually an API-side failure or a tool that raised. |

## See also

- [Configuration](Configuration#ai-assistant) for the settings
- [User Management](User-Management) for the permission flags
- [Guests](Guests), [Hosts](Hosts), [UniFi Integration](UniFi-Integration) for the pages the tools mirror
