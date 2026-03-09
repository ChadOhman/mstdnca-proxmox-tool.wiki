# UniFi Integration

The tool integrates with Ubiquiti UniFi network controllers to provide visibility into network devices, clients, and traffic.

## Setup

Configure the UniFi controller under **Settings > UniFi Controller** (super admin only).

| Field | Description |
|-------|-------------|
| Controller URL | e.g., `https://10.0.4.1` or `https://unifi.local:8443` |
| Username | UniFi controller admin username |
| Password | Encrypted at rest with Fernet |
| Site Name | UniFi site (default: `default`) |
| UDM / UniFi OS | Check if running on UDM, UDM Pro, or UniFi OS Console; uncheck for standalone controller |
| Subnet Filter | Optional CIDR to filter displayed devices (e.g., `10.0.4.0/24`) |
| Log Polling Interval | How often to fetch traffic events from the controller |
| Log Retention | Number of days to keep traffic log entries |
| Enabled | Toggle UniFi integration on/off |

Click **Test Connection** to verify controller access before saving.

### Permissions

| Action | Permission |
|--------|-----------|
| View Network page | `can_view_unifi` |
| Restart devices | `can_restart_unifi` |

## Devices

The **Network** page shows all adopted UniFi network devices:

| Column | Description |
|--------|-------------|
| Name | Device name |
| Model | Hardware model |
| IP | Management IP address |
| MAC | MAC address |
| Status | Connected, disconnected, pending adoption |
| Uptime | Time since last reboot |
| Firmware | Current firmware version |

### Device Actions

- **Restart** — Reboot an individual device (requires `can_restart_unifi` permission, with confirmation dialog)

## Clients

View all active network clients:

| Column | Description |
|--------|-------------|
| Hostname | Client hostname or alias |
| IP | Assigned IP address |
| MAC | Client MAC address |
| Network | VLAN/network name |
| Type | Wired or wireless |
| Signal | WiFi signal strength (wireless clients only) |
| Uptime | Connection duration |

### Subnet Filtering

If a subnet filter is configured, only devices and clients within that subnet are displayed. This is useful for focusing on a specific VLAN or network segment.

## Traffic Logs

Navigate to **Network > Logs** to view traffic events from the UniFi controller.

### Log Types

| Type | Description |
|------|-------------|
| `firewall` | Firewall allow/block/drop events |
| `dhcp` | DHCP lease events |
| `wifi` | Wireless association/disassociation |
| `dns` | DNS query events |
| `system` | Controller system events |

### Log Fields

Each log entry contains:
- Timestamp
- Type and action (allow/block/drop)
- Direction (inbound/outbound/inter-VLAN/local)
- Source and destination IP:port
- Protocol
- Interface and rule ID
- MAC address
- Country and city (if GeoIP is configured)
- Human-readable summary

### Filtering

Traffic logs can be filtered by:
- Log type
- Action (allow/block/drop)
- Direction
- Time range
- Source or destination IP

Logs are paginated for performance.

## GeoIP Enrichment

Upload a MaxMind GeoLite2-City database to enrich traffic logs with geographic information.

### Setup

1. Download the GeoLite2-City database from [MaxMind](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data)
2. Go to **Settings > UniFi > GeoIP Database**
3. Upload the `.mmdb` file

Once configured, firewall log entries with external IP addresses will show country and city information.

## Tag-Based Network Access

Tags can be linked to UniFi network names for access control:

1. Go to **Security > Tags**
2. Click **Networks** on a tag
3. Select which UniFi network names this tag maps to
4. Users with that tag assigned will only see clients and devices on those networks

This allows operators to see network clients relevant to their infrastructure without exposing the entire network.

## Guest MAC Address Matching

When guests are discovered from Proxmox, their MAC addresses are captured. The tool uses these MACs to:
- Look up IP addresses from the UniFi controller when the guest's stored IP is unavailable
- Show UniFi client actions (reconnect, block, unblock) on the guest detail page
- Cross-reference network traffic with managed guests