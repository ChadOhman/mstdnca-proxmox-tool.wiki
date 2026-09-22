# Moderation

The **Moderation** page gives an instance's moderation team one place to work reports, look up and act on accounts, watch suspicious accounts, welcome new people, and see who did what. It talks to Mastodon through its Admin REST API and, for the few things that API cannot do, runs Mastodon's own tooling over SSH on the Mastodon app guest.

The page has three tabs: **PeerTube**, **Mastodon**, and **Activity log**.

## Access

| Who | What they can do |
|-----|------------------|
| Any role with `can_moderate` | Use every operational card: lookup, reports, pending approvals, domain blocks, watches, alerts, welcome and reporter DMs, post actions, activity log |
| Admin tier (level 3+) | Everything above, plus the configuration cards (API URLs and tokens, PeerTube auto-ban, watch settings, welcome and reporter-notice templates) |
| `can_moderate_staff` | Act on accounts that hold a Mastodon role (Owner, Admin, Moderator, or any custom role) |
| `can_maintain_mastodon_accounts` | Disable 2FA, reset passwords, confirm or change email |

The builtin **Moderator** role has `can_moderate` only. It sees the Dashboard and the Moderation page and nothing else. Grant the two extra flags on **Security > Roles** if your moderators need them. See [User Management](User-Management) for the full permission matrix.

Like Mastodon's own moderator role, moderators see account emails and IP addresses in the lookup, reports and pending-approval cards.

## Setup

### Mastodon Admin API

On the Mastodon tab, an admin fills in the **Mastodon Admin API** card:

| Field | Description |
|-------|-------------|
| Instance URL | e.g. `https://mstdn.ca` (no trailing slash) |
| Admin Access Token | From an application created under *Preferences → Development* while signed in as an admin, with scopes `read:accounts admin:read admin:write` |

Click **Test Connection**. On success the card shows **Linked account**: the Mastodon account the token belongs to. Mastodon records every action MCAT takes against that account, so MCAT keeps its own [activity log](#activity-log) of which MCAT user did what.

Test Connection also reads the instance's status character limit (`/api/v2/instance`), which every DM template and counter uses instead of a fixed 500.

### Mastodon app guest (for SSH-backed actions)

Post actions and account maintenance run on the Mastodon server. They use the same guest as the Mastodon upgrade job, set under **Applications → Mastodon**, and that guest's SSH credential (or the default credential). Each action boots Rails, so expect 15–30 seconds.

### Discord

Moderation alerts go to their own webhook, separate from server events. See [Configuration → Moderation Discord channel](Configuration#moderation-discord-channel).

## Reports

The **Reports** card lists open reports (toggle **Show resolved** for closed ones).

- **Report number** links to the report's page in the Mastodon admin UI.
- **Act on posts…** deletes or marks sensitive the posts attached to the report. Pick posts with the checkboxes, choose **Delete** or **Mark as sensitive**, add an optional note, and optionally email the author. MCAT runs Mastodon's own report action on the server, so Mastodon creates the strike, emails a local author, and resolves the report exactly as its web UI would. Shown only on reports that carry posts. Needs the Mastodon app guest.
- **Act on account…** warns, forces sensitive media, freezes login, limits or suspends the reported account. Linking the action to the report resolves it.
- **Resolve** / **Reopen** change the report's state.
- **Notify reporter…** sends the reporter a DM from the welcome-bot account. See [Reporter notices](#reporter-notices).

A green **Reporter notified** badge shows when a reporter has been told.

### Remote accounts

When the reported account lives on another server:

- The email notification and the warning note never reach them (they have no local user), so the modal disables the email switch.
- Suspending removes only this instance's copy of the account.
- Reports **forwarded** from another Mastodon server are signed by that server's instance actor (e.g. `mastodon.internal@remote.example`), not a person, so reporter DMs are opt-in for remote reporters.

## Account lookup

Search modes:

| Mode | Matching |
|------|----------|
| Handle | Exact: `username` or `username@remote.domain` |
| Email | Beginning of the address |
| IP / CIDR | A single address or a range, e.g. `203.0.113.0/24` |
| Display name | Beginning of the name |

The account panel shows avatar, bio and profile fields, badges (bot, locked, role, state), email and confirmation state, follower / following / post counts, last post, locale, invite request, and **login history** (IP and date). Tabs below list **Reports about** the account, **Reports by** it, **Recent posts**, and **Same IP** accounts.

### Actions

| Action | Notes |
|--------|-------|
| Take action… | Warn only, force sensitive media, freeze login, limit (silence), suspend |
| Unsuspend / Remove limit / Unfreeze / Clear sensitive | Lift an earlier action |
| Watch | Add to [watched accounts](#watched-accounts-and-alerts) (local accounts) |
| Send welcome | Send the [welcome DM](#welcome-messages) (local accounts, bot configured) |
| Disable 2FA | Clears the authenticator app, backup codes and security keys |
| Reset password | Generates a random password shown **once** in the modal. Existing sessions stay signed in, so tell the user to change it immediately |
| Confirm email | Marks the current address confirmed without sending a confirmation email |
| Change email | Sets a new address; optionally mark it confirmed, otherwise Mastodon emails a confirmation link |
| Delete account… | Admin only, suspended accounts only. Type the handle to confirm. Mastodon reserves the username and email |

The four maintenance actions (2FA, password, email) apply to local accounts only, need `can_maintain_mastodon_accounts`, and run `tootctl accounts modify` on the Mastodon app guest. Passwords are never stored, logged or audited.

### Staff protection

Accounts holding a Mastodon role are protected. Without `can_moderate_staff`, the action buttons are disabled with a hint and the server refuses the request (logged as *account action refused*). Lifting an action is never blocked.

## Watched accounts and alerts

Moderators can **watch** a suspicious local account, with a reason and an optional expiry. A background poll checks watched accounts for new posts and raises an alert for each one.

The **Alerts** card collects three kinds:

| Kind | Raised when |
|------|-------------|
| Watched post | A watched account posts |
| New account | A new local account appears (the first poll only records a starting point, so nobody is flooded) |
| Silent login | An account older than the minimum age has never posted but logged in recently. Checked once a day, alerted once per account |

Filter by kind, acknowledge one or all, or watch an account straight from an alert. Handles link to the profile and to the Mastodon admin page. The **New local accounts** card lists recent signups with their post count and last login.

Alerts appear as in-app notifications for anyone with `can_moderate` (never for other roles) and in the moderation Discord channel.

Only posts visible to the admin token's account are detected: public and unlisted posts, plus followers-only posts if that account follows the author.

### Watch settings (admin)

| Setting | Default | Range | Description |
|---------|---------|-------|-------------|
| Enable alerts | Off | | Master switch for the poll |
| Poll interval | 5 min | 1–1440 min | How often the poll runs; applied without a restart |
| Auto-watch new accounts | 0 (off) | 0–90 days | Watch every new account for this many days |
| Silent login: last login within | 7 days | 1–90 | |
| Silent login: account older than | 14 days | 0–365 | |
| Silent login: scan accounts created within | 90 days | 7–365 | |
| Activity log retention | 365 days | 30–3650 | See [Activity log](#activity-log) |

### Rate limits

Mastodon allows 300 API requests per 5 minutes per token, shared with moderators clicking around. The poll reads Mastodon's rate-limit headers and stops early to keep a reserve of 60 requests. After a `429` it backs off until the reset time, and if two runs in a row come up short it doubles its own interval (up to 6×) until a clean run. The watched-accounts card shows the last run's budget and a warning when a run was cut short. If you see that warning often, watch fewer accounts or raise the interval.

## Welcome messages

A **bot account** can DM new local accounts a welcome note: watch the local timeline, follow interesting people and hashtags, read the About page, add a bio and avatar.

Set it up in the **Welcome message** card (admin):

1. Create a bot account on your instance and an access token with scope `write:statuses`.
2. Paste the token and click **Test bot token**.
3. Edit the template. Variables: `{username}`, `{display_name}`, `{acct}`. The `@mention` is added automatically.
4. Turn on **Automatically welcome new accounts** if you want it automatic.

Automatic welcomes are off by default, cover only accounts discovered after the first poll (nothing is sent retroactively), and send at most 20 per run. **Send welcome** on an account sends one by hand; sending twice asks for confirmation.

## Reporter notices

After acting on a report, **Notify reporter…** opens a preview of a DM from the welcome-bot account, filled from an admin-editable template. The moderator can edit it before sending. The default text thanks the reporter and says the report was reviewed and acted on, without disclosing the action taken.

Template variables: `{username}`, `{display_name}`, `{acct}`, `{report_id}`.

- The option is pre-ticked in the action modal for local reporters not yet notified, and opt-in for remote reporters.
- Each report records when its reporter was notified. Sending again asks for confirmation.
- The target account is never messaged.

## Pending approvals and domain blocks

**Pending Approvals** lists signups waiting for approval (when your instance requires it), with approve and reject.

**Domain Blocks** lists, adds and removes instance-wide blocks: limit (silence), suspend, or flags only, with reject media / reject reports / obfuscate options and public and private comments.

## PeerTube cross-check

The **PeerTube** tab matches PeerTube users against Mastodon account emails, read directly from the Mastodon database over SSH. PeerTube users with no matching Mastodon email are listed as unmatched. Admins choose between report-only mode and auto-ban, and set the check interval (default 24 hours). Auto-ban refuses to run if the Mastodon email list comes back empty.

## Activity log

The **Activity log** tab lists every moderation action taken through MCAT with the **MCAT user** who took it, since Mastodon attributes all of them to the admin token's account. It's visible to everyone with `can_moderate`.

- Filter by kind (Accounts, Reports, Watch & welcome, Domain blocks, PeerTube, Config), by actor, or by free text.
- Report and account entries link to the Mastodon admin pages.
- IP addresses are shown only to admins. Passwords, tokens and emails are never shown.
- Moderation entries are kept for the **Activity log retention** period (default 365 days); other audit entries are purged after 90 days.

Everything also appears in the full **Security > Audit Log**.

## Dashboard

Users with `can_moderate` see a **Moderation** card on the dashboard: open reports, pending approvals, unacknowledged alerts, watched accounts, and the most recent alerts. For admins it sits below the infrastructure tiles; for moderators it's the whole dashboard.

## Troubleshooting

See [Troubleshooting → Moderation](Troubleshooting#moderation).
