# UniFi MCP

Runs the [UniFi MCP](https://github.com/sirkirby/unifi-mcp) servers in one
container, supervised by s6-overlay. The add-on publishes no ports: the servers
are only reachable from the Home Assistant network, by other apps such as
Cloudflared. For remote access, put them behind a tunnel or an authenticating
proxy, for example a Cloudflare MCP server portal.

## Before you start

Create a local admin account on your UniFi console for the add-on. Ubiquiti
SSO accounts and accounts with MFA do not work.

## Options

| Option | Description |
|--------|-------------|
| `unifi_host` | Console address, for example `192.168.1.1` |
| `unifi_username` / `unifi_password` | Local console login, shared by Network, Protect, Access and InnerSpace |
| `unifi_verify_ssl` | Verify the console's TLS certificate |
| `network`, `protect` | Enable each server (on by default) |
| `access` | Enable the Access server (off by default) |
| `sitemanager` | Enable the Site Manager server; needs `sitemanager_api_key`. That key reads every console on your UI account |
| `drive` | Enable the Drive server; needs `drive_host`, `drive_username` and `drive_password` for the NAS |
| `innerspace` | Enable the InnerSpace server (floor plans) |
| `http_auth_token` | Optional. When set, every request must send `Authorization: Bearer <token>`. At least 32 characters, for example from `openssl rand -hex 32` |
| `env_vars` | Extra `KEY=VALUE` settings passed to every process, for example `UNIFI_NETWORK_SITE=default` |

## Endpoints

Each enabled server listens on its own port, at
`http://<hostname>:<port>/mcp`. `<hostname>` is the add-on's hostname shown on
its Info page, for example `39e0dbb4-unifi-mcp`.

| Server | Port |
|--------|------|
| Network | 3000 |
| Protect | 3001 |
| Access | 3002 |
| Site Manager | 3003 |
| Drive | 3004 |
| InnerSpace | 3005 |

The servers reject requests for any other `Host` header. To reach them under
another name, add it with `env_vars`, for example
`UNIFI_MCP_ALLOWED_HOSTS=unifi.internal`.
