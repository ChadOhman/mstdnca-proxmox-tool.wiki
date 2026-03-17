# Development

## Dev Setup

### Prerequisites

- Python 3.11+
- pip and venv

### Install

```bash
git clone https://github.com/ChadOhman/mstdnca-proxmox-tool.git
cd mstdnca-proxmox-tool
make install-dev
```

This installs all production and development dependencies including pytest, pytest-cov, coverage, and pre-commit.

### Environment Variables

Set these for local development:

```bash
export FLASK_SECRET_KEY=dev-secret
export DATABASE_URL="sqlite:////tmp/lambnet-dev.db"
export LAMBNET_DATA_DIR=/tmp/lambnet-dev
export FLASK_DEBUG=1
```

### Running Locally

```bash
flask run --port 5000
```

Or with gunicorn (closer to production):

```bash
gunicorn --worker-class gevent --bind 0.0.0.0:5000 --workers 1 --timeout 120 "app:create_app()"
```

## Testing

### Full Test Suite

```bash
make test
```

This runs all 1200+ tests with coverage reporting. The suite uses in-memory SQLite and completes in under a minute.

### Single Test File

```bash
FLASK_SECRET_KEY=dev-secret DATABASE_URL="sqlite:////tmp/lambnet-dev-test.db" LAMBNET_DATA_DIR=/tmp/lambnet-dev \
  pytest tests/test_auth.py -v
```

### Single Test

```bash
FLASK_SECRET_KEY=dev-secret DATABASE_URL="sqlite:////tmp/lambnet-dev-test.db" LAMBNET_DATA_DIR=/tmp/lambnet-dev \
  pytest tests/test_auth.py::TestLogin::test_valid_login -v
```

### Test Infrastructure

| Component | Details |
|-----------|---------|
| Framework | pytest |
| Database | In-memory SQLite (session-scoped) |
| App Fixture | Session-scoped via `tests/conftest.py` |
| Auth Fixture | `auth_client` provides a pre-authenticated admin client |
| Credential Store | Redirected to a temp file — tests never touch `/etc/lambnet` |
| Coverage Threshold | 40% in CI, 18% locally |

### What's Not Tested

The following modules are omitted from coverage as they require real infrastructure:
- `core/scanner.py` — Requires SSH/QEMU agent access
- `clients/proxmox_api.py` — Requires Proxmox API
- `clients/pbs_client.py` — Requires PBS API
- `clients/unifi_client.py` — Requires UniFi controller
- `clients/unifi_geoip.py` — Requires GeoIP database
- `apps/mastodon.py`, `apps/ghost.py` — Require live application guests

## Linting

### Ruff

```bash
make lint          # Check only
ruff check . --fix # Auto-fix
```

### Configuration

| Setting | Value |
|---------|-------|
| Line length | 120 |
| Target version | Python 3.10 |
| Rules | E (pycodestyle), F (pyflakes), W (warnings), B (bugbear), S (bandit/security) |

### Exceptions

| File | Rule | Reason |
|------|------|--------|
| `routes/terminal.py` | S602 | `shell=True` required for SSH PTY |
| `tests/**/*.py` | S101 | `assert` statements are standard in tests |

### SQLAlchemy Note

`== True` comparisons are intentional in SQLAlchemy filter expressions (E712 is ignored). This is required by SQLAlchemy's filter syntax — `filter(Model.flag == True)` is not the same as `filter(Model.flag)`.

## Security Scanning

```bash
make security
```

This runs:
- **bandit** — Python security linter (static analysis for common vulnerabilities)
- **pip-audit** — Checks installed packages for known vulnerabilities

## Pre-commit Hooks

The project uses pre-commit hooks configured in `.pre-commit-config.yaml`:

1. **ruff** — Lint check with auto-fix on staged files
2. **pytest** — Run tests with `-x -q` (fail fast, quiet output)

Install hooks:

```bash
pre-commit install
```

Hooks run automatically on every `git commit`. Both must pass for the commit to proceed.

## CI/CD

GitHub Actions CI (`.github/workflows/ci.yml`) runs on every push and PR:

| Check | Details |
|-------|---------|
| pytest | Full test suite with `--cov --cov-fail-under=40` |
| html-validate | Static template accessibility linting |
| security | Bandit static analysis + pip-audit dependency scan |
| shellcheck | Shell script linting for `scripts/` |

### CI Coverage

The CI enforces a minimum 40% code coverage threshold. The local Makefile uses 18% for faster iteration.

## Code Patterns

### Permission Gate

Every blueprint uses `@bp.before_request` with `@login_required` and permission checks:

```python
@bp.before_request
@login_required
def check_permission():
    if not current_user.can_manage_guests:
        flash("Permission denied.", "danger")
        return redirect(url_for("dashboard.index"))
```

### Audit Logging

All significant actions are audit-logged:

```python
from auth.audit import log_action

log_action("update", "guest", resource_id=guest.id, resource_name=guest.name,
           details={"packages": count})
db.session.commit()
```

`log_action()` handles anonymous users (nullable `user_id`) for pre-auth events like failed logins.

### Settings Cache

Settings are cached per-request to avoid repeated DB queries:

```python
from models import Setting

value = Setting.get("scan_interval_hours", "6")
Setting.set("scan_interval_hours", "12")  # Invalidates cache
```

### Confirmation Modals

All destructive actions use accessible Bootstrap modals instead of browser `confirm()`:

```html
<form method="post" data-confirm="Are you sure you want to delete this guest?">
    <button type="submit">Delete</button>
</form>
```

JavaScript in `base.html` intercepts form submission and shows the `#confirmModal`.

### Import Conventions

```python
# Core modules at root
from models import db, Guest, Tag
from config import BASE_DIR

# Package imports
from auth.audit import log_action
from auth.credential_store import encrypt, decrypt
from clients.ssh_client import SSHClient
from clients.proxmox_api import get_proxmox_client
from core.scanner import scan_guest
from core.collaboration import hub
from apps.mastodon import check_mastodon_release
from apps.utils import _log_cmd_output, _validate_shell_param
```

## All Checks

Run everything at once:

```bash
make all  # lint → security → test
```