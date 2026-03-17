# Troubleshooting

## Common Issues

### Service Won't Start

**Symptom:** `systemctl status lambnet-update-manager` shows failed or inactive.

**Steps:**
1. Check the service logs:
   ```bash
   journalctl -u lambnet-update-manager --since "10 minutes ago"
   ```
2. Common causes:
   - **Port in use:** Another process is using port 5000. Check with `ss -tlnp | grep 5000`
   - **Missing dependencies:** Run `source /opt/lambnet/venv/bin/activate && pip install -r requirements.txt`
   - **Permission error on key files:** Verify `/etc/lambnet/secret.key` and `/etc/lambnet/flask_secret` exist and are readable by root
   - **Database corruption:** Check `/var/lib/lambnet/lambnet.db` exists and is valid

### WebSocket Connection Fails (SSH Terminal)

**Symptom:** Terminal page loads but SSH connection doesn't establish, or shows "Connection failed."

**Steps:**
1. **Reverse proxy config:** Ensure WebSocket upgrade headers are configured:
   ```nginx
   proxy_http_version 1.1;
   proxy_set_header Upgrade $http_upgrade;
   proxy_set_header Connection "upgrade";
   ```
2. **Timeout:** Ensure `proxy_read_timeout` is at least 1800s (30 minutes)
3. **Cloudflare:** If using Cloudflare Tunnel, WebSocket support is enabled by default. If using Cloudflare proxy (orange cloud), ensure WebSocket is enabled in the Cloudflare dashboard
4. **Direct test:** Try accessing the tool directly on port 5000 (bypassing proxy) to isolate the issue

### Session Lost on Every Request

**Symptom:** User gets logged out or redirected to login on every page load.

**Causes:**
- **SESSION_COOKIE_SECURE mismatch:** If accessing via HTTP but `SESSION_COOKIE_SECURE=1`, cookies won't be sent. Set `SESSION_COOKIE_SECURE=0` in the systemd service for HTTP access
- **Reverse proxy not forwarding headers:** Ensure `X-Forwarded-Proto` is set so the tool knows whether the client is using HTTPS
- **Flask secret changed:** If `/etc/lambnet/flask_secret` was regenerated, all existing sessions are invalidated

### Collaboration Not Working

**Symptom:** Online users aren't shown, terminal sessions can't be followed, presence updates don't appear.

**Cause:** Multi-worker deployment. The collaboration system uses in-process state and requires a single worker.

**Fix:** Ensure gunicorn is running with `--workers 1`. Check:
```bash
ps aux | grep gunicorn
```
If you see multiple worker processes, update the systemd service to use `--workers 1`.

### Guest Discovery Fails

**Symptom:** "Discover Guests" returns no guests or shows an error.

**Steps:**
1. **Test connection first:** On the host detail page, click "Test Connection" to verify API access
2. **API token permissions:** Ensure the token has `PVEAudit` role or equivalent read access
3. **Hostname resolution:** Verify the Proxmox hostname/IP is reachable from the tool's container:
   ```bash
   curl -k https://<proxmox-host>:8006/api2/json/version
   ```
4. **SSL verification:** If using self-signed certs, set "Verify SSL" to off on the host

### SSH Connection Fails

**Symptom:** Terminal shows "Connection failed" or times out.

**Steps:**
1. **Verify IP:** Check the guest has a valid IP address on its detail page
2. **Test SSH manually:** From the tool's container:
   ```bash
   ssh <username>@<guest-ip>
   ```
3. **Credential check:** Ensure the correct credential is assigned (per-guest or default)
4. **Key type:** If using SSH key auth, verify the key format (RSA, Ed25519, or ECDSA)
5. **Firewall:** Ensure port 22 is open on the guest
6. **IP resolution:** If the stored IP is wrong, try:
   - Updating the IP manually on the guest detail page
   - Re-running discovery to refresh IPs from Proxmox
   - Checking if UniFi MAC lookup is available

### Cloudflare Access Validation Fails

**Symptom:** Users can't log in through Cloudflare Access, or see JWT validation errors.

**Steps:**
1. **Team domain:** Verify the team domain matches your Cloudflare Zero Trust account
2. **AUD tag:** Verify the Application Audience tag matches the CF Access application
3. **Clock skew:** JWT validation is time-sensitive. Ensure the tool's system clock is accurate:
   ```bash
   timedatectl
   ```
4. **JWKS cache:** The tool caches Cloudflare's public keys for 1 hour. If you rotated keys, wait for the cache to expire or restart the service
5. **Cookie name:** CF Access uses `CF_Authorization` cookie. Verify it's being sent in requests

### Updates Not Applying

**Symptom:** Auto-updates are enabled but packages aren't being installed.

**Steps:**
1. **Maintenance window:** Verify the guest has a maintenance window assigned and auto-update enabled
2. **Window timing:** Check the maintenance window's day/time matches the current time
3. **Scan first:** Ensure the guest has been scanned and has pending updates
4. **Credential:** Verify the SSH credential has sudo access (or is root)
5. **Job status:** Check **API > Tasks** for any failed or stuck update jobs

### Slow Dashboard

**Symptom:** Dashboard takes a long time to load.

**Causes:**
- Many guests with pending updates — the dashboard aggregates stats across all accessible guests
- Proxmox API latency — RRD data and host stats are fetched from the API
- Large audit log — if the audit log has millions of entries, purge may be needed

**Mitigations:**
- Ensure audit log purge is running (check Settings)
- Use tag filtering to reduce the number of guests displayed
- Check Proxmox API responsiveness directly


### Jitsi Services Not Starting After Upgrade

**Symptom:** One or more Jitsi services (JVB, Jicofo, Prosody) fail to start after upgrade.

**Steps:**
1. Check individual service logs:
   ```bash
   journalctl -u jitsi-videobridge2 -n 30
   journalctl -u jicofo -n 30
   journalctl -u prosody -n 30
   ```
2. Common causes:
   - **Lua version conflict:** Prosody 13.x requires Lua 5.2+. If lua5.1 is installed, remove it: `apt remove lua5.1 liblua5.1-0`
   - **Config syntax error:** Check Prosody config with `prosodyctl check config`
   - **Port conflict:** JVB needs port 10000/udp, coturn needs 5349/tcp
3. **Revert:** If the tool took a snapshot/backup before upgrading, revert via Proxmox

### Jibri Recording Fails

**Symptom:** Recording or streaming won't start from the Jibri management page.

**Steps:**
1. **Check Jibri is idle:** The status badge on the Jibri page should show "Idle" (green)
2. **Check service status:** SSH to the Jibri VM and run `systemctl status jibri`
3. **Check XMPP connection:** Verify Jibri can reach the Jitsi server on port 5222:
   ```bash
   nc -zv <jitsi-server-ip> 5222
   ```
4. **Check kernel module:** Verify `snd-aloop` is loaded: `lsmod | grep snd_aloop`
5. **Check Chrome:** Run `google-chrome --version` to verify Chrome is installed
6. **Check logs:** `journalctl -u jibri -f` for detailed error output
7. **Jitsi server configured?** Ensure you ran "Configure Jitsi Server" from the Jibri page after installation

## Diagnostic Commands

### Service Status

```bash
systemctl status lambnet-update-manager
```

### Application Logs

```bash
# Recent logs
journalctl -u lambnet-update-manager --since "1 hour ago"

# Follow live
journalctl -u lambnet-update-manager -f

# Filter for errors
journalctl -u lambnet-update-manager --since "1 hour ago" | grep -i error
```

### Database

```bash
# Check database file
ls -la /var/lib/lambnet/lambnet.db

# Database size
du -h /var/lib/lambnet/lambnet.db

# Check integrity
sqlite3 /var/lib/lambnet/lambnet.db "PRAGMA integrity_check;"

# Count records
sqlite3 /var/lib/lambnet/lambnet.db "SELECT COUNT(*) FROM guests; SELECT COUNT(*) FROM audit_logs;"
```

### Network

```bash
# Check tool is listening
ss -tlnp | grep 5000

# Test Proxmox API connectivity
curl -k https://<proxmox-host>:8006/api2/json/version

# Test SSH to a guest
ssh -o ConnectTimeout=5 root@<guest-ip> "echo ok"
```

### Key Files

```bash
# Verify encryption key exists and has correct permissions
ls -la /etc/lambnet/secret.key
# Should be: -rw------- root root

# Verify Flask secret exists
ls -la /etc/lambnet/flask_secret
```

## Known Limitations

| Limitation | Description |
|------------|-------------|
| Single worker only | Collaboration, terminal sharing, and in-memory job tracking require `--workers 1` |
| SQLite concurrency | SQLite handles one write at a time; heavy concurrent updates may queue |
| No HA support | Single-instance deployment only; no clustering or failover |
| CDN dependencies | Frontend loads Bootstrap, htmx, and xterm.js from CDNs — requires internet access |
| No API authentication | REST API endpoints use session cookies only — no API key support |
| Guest agent limitations | QEMU guest agent scanning is slower and less reliable than SSH |

## Getting Help

If you encounter an issue not covered here:

1. Check the application logs (`journalctl -u lambnet-update-manager`)
2. Search existing [GitHub Issues](https://github.com/ChadOhman/mstdnca-proxmox-tool/issues)
3. Open a new issue with:
   - Description of the problem
   - Steps to reproduce
   - Relevant log output
   - Tool version (`git -C /opt/lambnet log --oneline -1`)