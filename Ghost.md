# Ghost

The tool provides upgrade automation for [Ghost](https://ghost.org/) CMS instances. Navigate to **Applications > Ghost** to access all features.

All operations require the `can_update` permission.

## Configuration

| Field | Description |
|-------|-------------|
| **Ghost Guest** | The VM/CT running Ghost |
| **Ghost User** | System user running Ghost (default: `ghost_user`) |
| **Install Directory** | Path to Ghost installation (default: `/opt/ghost`) |
| **Current Version** | Installed version (auto-detected) |
| **Protection Type** | `Snapshot` or `Backup` |
| **Backup Storage** | Proxmox storage target |
| **Backup Mode** | `Snapshot`, `Suspend`, or `Stop` |
| **Auto-Upgrade** | Automatically upgrade on new releases |

## Upgrade Sequence

1. **Protection** -- Snapshot or backup the Ghost guest
2. **Stop Ghost** -- `ghost stop` via the Ghost CLI
3. **Run upgrade** -- `ghost update` via the Ghost CLI (as the configured user)
4. **Start Ghost** -- `ghost start`
5. **Verify** -- Confirm Ghost service is running and healthy

### Automatic Remediation

Before running the upgrade, the tool automatically:
- **Fixes file permissions** -- Ensures directory/file ownership and modes are correct (Ghost CLI is strict about permissions)
- **Updates Ghost CLI** -- Runs `npm install -g ghost-cli@latest` to prevent non-TTY prompt issues
- **Configures sudoers** -- Writes a NOPASSWD sudoers entry for `systemctl` commands so Ghost CLI can restart the service without interactive prompts

## Pre-flight Checks

- Ghost guest configured with valid IP
- SSH connectivity established
- Ghost installation directory exists on the guest
- Ghost CLI available and responsive
- Node.js available (Ghost requires Node.js)
- Ghost service status (running/stopped)

## Version Detection

Three detection methods are tried in order:
1. **`.ghost-cli` metadata file** -- Reads `active-version` from the JSON config file (no Node.js required)
2. **`ghost version`** -- Runs the Ghost CLI command
3. **`package.json`** -- Reads version from `current/package.json` via Python

If the configured directory does not exist, the tool scans common paths (`/var`, `/home`, `/opt`, `/srv`) for `.ghost-cli` files to help locate the installation.

## Release Checking

Polls the Ghost GitHub repository for new releases. Compares against the installed version using semantic versioning.
