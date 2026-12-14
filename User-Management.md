# User Management

Manage users, roles, and tags under **Security** (requires `can_manage_users` permission). Role and tag management requires super admin.

## Roles

The tool uses a 4-tier level hierarchy (1–4). A role's level decides who can manage whom; what it can do is set by its permission flags.

### Built-in Roles

| Role | Level | Description |
|------|-------|-------------|
| **Super Admin** | 4 | Full access to all features including settings, credentials, and system configuration |
| **Admin** | 3 | Manage guests, hosts, users, services, schedules, and apply updates |
| **Operator** | 2 | SSH into assigned guests, scan and apply updates on assigned guests, view hosts |
| **Viewer** | 1 | Read-only access to dashboard and assigned guests |
| **Moderator** | 2 | Dashboard and the [Moderation](Moderation) page only; no guests, hosts, terminal or settings |

### Permission Flags

Each role has 22 granular permission flags:

| Permission | Label | Super Admin | Admin | Operator | Viewer | Moderator |
|------------|-------|:-----------:|:-----:|:--------:|:------:|:---------:|
| `can_ssh` | SSH Terminal Access | Yes | Yes | Yes | No | No |
| `can_update` | Apply Updates | Yes | Yes | Yes | No | No |
| `can_manage_users` | Manage Users | Yes | Yes | No | No | No |
| `can_manage_settings` | Manage Settings | Yes | No | No | No | No |
| `can_manage_credentials` | Manage Credentials | Yes | No | No | No | No |
| `can_view_hosts` | View Host Statistics | Yes | Yes | Yes | No | No |
| `can_manage_hosts` | Manage Hosts | Yes | Yes | No | No | No |
| `can_manage_guests` | Manage Guests | Yes | Yes | No | No | No |
| `can_restart_unifi` | Restart UniFi Devices | Yes | Yes | No | No | No |
| `can_view_audit_log` | View Audit Log | Yes | Yes | No | No | No |
| `can_view_services` | View Services | Yes | Yes | No | No | No |
| `can_edit_services` | Edit Services | Yes | Yes | No | No | No |
| `can_view_unifi` | View Network (UniFi) | Yes | Yes | No | No | No |
| `can_view_ipmi` | View IPMI (Hardware Health) | Yes | Yes | Yes | No | No |
| `can_manage_ipmi` | Manage IPMI (Power Control) | Yes | Yes | No | No | No |
| `can_moderate` | Moderate Applications | Yes | Yes | No | No | Yes |
| `can_use_ai` | Use AI Assistant | Yes | Yes | No | No | No |
| `can_view_guests` | View Guests & Update History | Yes | Yes | Yes | Yes | No |
| `can_moderate_staff` | Act on Mastodon staff accounts | Yes | Yes | No | No | No |
| `can_maintain_mastodon_accounts` | Mastodon account maintenance (2FA, password, email) | Yes | Yes | No | No | No |
| `can_create_guests` | Create Guests (new VMs & containers) | Yes | Yes | No | No | No |
| `can_manage_tag_credentials` | Manage Credentials for Own Tags | Yes | No | No | No | No |

Super admins always have all permissions regardless of the role's flag settings.

**AI flag.** `can_use_ai` opens the [AI Assistant](AI-Assistant) sidebar; which tools the assistant may use is then decided by the user's other flags (for example `can_manage_guests` for power, snapshot and backup actions, `can_view_unifi` for network lookups), and guest scoping by tag applies exactly as on the pages.

**Guest creation flag.** `can_create_guests` opens **Guests > Create VM / CT** (see [Guests](Guests#creating-guests)). Existing admin-tier roles were given it automatically when the feature was added. A user below admin tier who has it must put at least one of their own tags on the guest they create.

**Credential flags.** `can_manage_credentials` manages every SSH credential and can reveal saved root passwords; keep it for Super Admins. `can_manage_tag_credentials` is the self-service form: its users add credentials limited to tags they hold, and edit or delete only credentials whose tags are all theirs (see [Configuration](Configuration#self-service-credentials)). No existing role was given it when it was added.

**IPMI power and host tags.** `can_manage_ipmi` says a role may use the physical power switch; below admin tier, [host tags](Hosts#host-tags) decide which hosts it applies to.

**Moderation flags.** `can_moderate` opens the [Moderation](Moderation) page; configuring it (API URLs, tokens, templates, watch settings) additionally needs the admin tier. `can_moderate_staff` is required to act on Mastodon accounts that hold a Mastodon role, and `can_maintain_mastodon_accounts` unlocks disabling 2FA, resetting passwords and changing emails. `can_view_guests` gates the Guests and Update History pages and the dashboard's infrastructure cards.

**Admin-tier gates.** A few features aren't behind a flag. They require the role's **level** to be 3 or higher (Admin, Super Admin, or a custom role with the *admin* base tier), whatever the role's flags are:

| Feature | Where | Why it's admin-tier |
|---------|-------|---------------------|
| Mastodon **Follow for all** (mass-follow, default `@announcements`) | [Mastodon](Mastodon#mass-follow-follow-for-all) page | Changes the follows of every local account. `can_update` alone (e.g. Operator) is not enough |
| Mastodon **Active users** list and CSV export | [Mastodon](Mastodon#active-users) / Applications card | Shows every active user's email address |
| [Moderation](Moderation) configuration (API URLs, tokens, templates, watch settings) | Moderation page | Holds API tokens and instance-wide settings |

### Custom Roles

Super admins can create custom roles under **Security > Roles**:

1. Click **Add Role**
2. Enter a name and display name
3. Select a **base tier** (viewer, operator, or admin) — this sets the role's level
4. Toggle individual permission flags as needed
5. Save

Custom roles can be deleted; built-in roles cannot.

## Tags

Tags control which guests non-admin users can access, and which hosts they can power on and off. Guest tags sync with Proxmox guest tags; host tags live only in this tool.

### How Tags Work

- Tags are created under **Security > Tags** with a name and hex color (`#RRGGBB`)
- Tags are assigned to **users**, **guests** and **hosts**
- A user can only see and manage guests that share at least one of their assigned tags
- **Admin-tier roles** (Super Admin, Admin, or a custom role with the *admin* base tier) see all guests regardless of tags
- **Untagged guests** are only accessible to admin-tier roles
- A user with `can_manage_ipmi` can only power hosts that share at least one of their assigned tags; admin-tier roles can power any host, and **untagged hosts** are admin-tier only (see [Hosts](Hosts#host-tags))
- An SSH **credential** can be limited to tags: it is then only used on guests and hosts with one of them, and a user below admin tier can only pick a credential that shares a tag with them (see [Configuration](Configuration#limiting-a-credential-to-tags))
- Tags do not restrict *viewing* hosts or their hardware health

### Tag-Based Access Control Example

| User | Tags | Can Access |
|------|------|-----------|
| alice (operator) | `production`, `web` | Guests tagged with `production` or `web` |
| bob (operator) | `staging` | Guests tagged with `staging` |
| carol (super_admin) | (any) | All guests |
| dave (custom role with `can_manage_ipmi`) | `rack-a` | Power control on hosts tagged `rack-a` only |
| erin (custom role with `can_manage_tag_credentials`) | `pixelfed` | Guests tagged `pixelfed`, and her own Credentials page for credentials limited to `pixelfed` |

### UniFi Network Mapping

Tags can be linked to UniFi network names under **Security > Tags > Networks**. This filters UniFi clients and devices by the user's assigned tags, so users only see network devices on their permitted networks.

## User Management

### Creating Users

1. Go to **Security > Users > Add User**
2. Enter username and password (minimum 8 characters)
3. Select a role
4. Assign tags (for non-admin users)
5. Save

Users created via Cloudflare Access auto-provisioning start as viewers with no tags.

### Editing Users

- Users can only edit other users with a **lower role level**
- Super admins can edit anyone
- You cannot edit your own role (prevents accidental self-demotion)
- You cannot delete yourself

### User Fields

| Field | Description |
|-------|-------------|
| Username | Unique login name |
| Display Name | Optional friendly name shown in the UI |
| Password | Minimum 8 characters |
| Role | Determines permission level |
| Tags | Controls guest access and host power control (for non-admin users) |
| Active | Deactivated users cannot log in |
| Timezone | IANA timezone for displaying timestamps (e.g., `America/Toronto`) |

## Audit Logging

All significant user actions are logged and visible under **Security > Audit Log** (requires `can_view_audit_log` permission).

Logged events include:
- Login, logout, and failed login attempts
- User, role, and tag creation/modification/deletion
- Guest operations (create, add, edit, delete, power actions, snapshots, backups)
- Host discovery, connection tests, tag changes and IPMI power actions
- Service management (start, stop, restart)
- Settings changes
- SSH connections and disconnections
- Credential management, including each reveal of a saved root password (`credential_reveal`)
- Application upgrade operations
- Moderation actions (account actions, report handling, watches, DMs, post actions, maintenance)

Each audit entry records the user, action, resource type, resource ID/name, details (JSON), IP address, and UTC timestamp.

Moderation entries are also shown to moderators on the Moderation page's [Activity log](Moderation#activity-log) and are kept longer (default 365 days) than other entries (90 days).

Audit logs support anonymous entries (nullable `user_id`) for pre-authentication events like failed login attempts.