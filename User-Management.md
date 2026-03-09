# User Management

Manage users, roles, and tags under **Security** (requires `can_manage_users` permission). Role and tag management requires super admin.

## Roles

The tool uses a 4-tier role hierarchy. Higher-level roles inherit all capabilities of lower levels.

### Built-in Roles

| Role | Level | Description |
|------|-------|-------------|
| **Super Admin** | 4 | Full access to all features including settings, credentials, and system configuration |
| **Admin** | 3 | Manage guests, hosts, users, services, schedules, and apply updates |
| **Operator** | 2 | SSH into assigned guests, scan and apply updates on assigned guests, view hosts |
| **Viewer** | 1 | Read-only access to dashboard and assigned guests |

### Permission Flags

Each role has 13 granular permission flags:

| Permission | Label | Super Admin | Admin | Operator | Viewer |
|------------|-------|:-----------:|:-----:|:--------:|:------:|
| `can_ssh` | SSH Terminal Access | Yes | Yes | Yes | No |
| `can_update` | Apply Updates | Yes | Yes | Yes | No |
| `can_manage_users` | Manage Users | Yes | Yes | No | No |
| `can_manage_settings` | Manage Settings | Yes | No | No | No |
| `can_manage_credentials` | Manage Credentials | Yes | No | No | No |
| `can_view_hosts` | View Host Statistics | Yes | Yes | Yes | No |
| `can_manage_hosts` | Manage Hosts | Yes | Yes | No | No |
| `can_manage_guests` | Manage Guests | Yes | Yes | No | No |
| `can_restart_unifi` | Restart UniFi Devices | Yes | Yes | No | No |
| `can_view_audit_log` | View Audit Log | Yes | Yes | No | No |
| `can_view_services` | View Services | Yes | Yes | No | No |
| `can_edit_services` | Edit Services | Yes | Yes | No | No |
| `can_view_unifi` | View Network (UniFi) | Yes | Yes | No | No |

Super admins always have all permissions regardless of the role's flag settings.

### Custom Roles

Super admins can create custom roles under **Security > Roles**:

1. Click **Add Role**
2. Enter a name and display name
3. Select a **base tier** (viewer, operator, or admin) — this sets the role's level
4. Toggle individual permission flags as needed
5. Save

Custom roles can be deleted; built-in roles cannot.

## Tags

Tags control which guests non-admin users can access. They sync with Proxmox guest tags.

### How Tags Work

- Tags are created under **Security > Tags** with a name and hex color (`#RRGGBB`)
- Tags are assigned to both **users** and **guests**
- A user can only see and manage guests that share at least one of their assigned tags
- **Super admins** see all guests regardless of tags
- **Untagged guests** are only accessible to super admins

### Tag-Based Access Control Example

| User | Tags | Can Access |
|------|------|-----------|
| alice (operator) | `production`, `web` | Guests tagged with `production` or `web` |
| bob (operator) | `staging` | Guests tagged with `staging` |
| carol (super_admin) | (any) | All guests |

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
| Tags | Controls guest access (for non-admin users) |
| Active | Deactivated users cannot log in |
| Timezone | IANA timezone for displaying timestamps (e.g., `America/Toronto`) |

## Audit Logging

All significant user actions are logged and visible under **Security > Audit Log** (requires `can_view_audit_log` permission).

Logged events include:
- Login, logout, and failed login attempts
- User, role, and tag creation/modification/deletion
- Guest operations (add, edit, delete, power actions, snapshots, backups)
- Host discovery and connection tests
- Service management (start, stop, restart)
- Settings changes
- SSH connections and disconnections
- Credential management
- Application upgrade operations

Each audit entry records the user, action, resource type, resource ID/name, details (JSON), IP address, and UTC timestamp.

Audit logs support anonymous entries (nullable `user_id`) for pre-authentication events like failed login attempts.