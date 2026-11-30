# Zigbee2MQTT MCP

Runs the [Zigbee2MQTT MCP](https://github.com/alexpfau/zigbee2mqtt-mcp) server,
which lets an MCP client such as Claude administer your Zigbee mesh: health
reports, weak links, firmware updates, pairing, binding and device options. It
talks to Zigbee2MQTT through your MQTT broker.

Upstream only speaks MCP over stdio, so the add-on runs a
[fork](https://github.com/tomwilkie/zigbee2mqtt-mcp/tree/http-transport) that
adds an HTTP transport and Bearer token authentication. The add-on publishes no
ports: the server is only reachable from the
Home Assistant network, by other apps such as Cloudflared. For remote access,
put it behind a tunnel or an authenticating proxy, for example a Cloudflare MCP
server portal.

## Before you start

You need Zigbee2MQTT 2.x and the MQTT broker it uses. If that broker is the
Mosquitto app, the add-on finds it and logs in by itself, and you can leave the
`mqtt_*` options empty.

## Options

| Option | Description |
|--------|-------------|
| `mqtt_url` | Optional. Broker address, for example `mqtt://192.168.1.10:1883`. Leave empty to use Home Assistant's broker |
| `mqtt_username` / `mqtt_password` | Optional. Broker login, used only with `mqtt_url` |
| `base_topic` | Zigbee2MQTT's `mqtt.base_topic` (default `zigbee2mqtt`) |
| `write_mode` | `off`, `safe` (default) or `full`. See below |
| `log_level` | `silent`, `error` (default), `warn`, `info` or `debug` |
| `http_auth_token` | Optional. When set, every request must send `Authorization: Bearer <token>`, for example a token from `openssl rand -hex 32` |
| `env_vars` | Extra `KEY=VALUE` settings from the upstream README, for example `Z2M_STALE_HOURS=48`. These apply to the fork's settings too |

## Write modes

| Mode | Tools |
|------|-------|
| `off` | Read-only tools |
| `safe` | Read tools plus pairing, options, rename, binding, reporting, groups and device state |
| `full` | Everything, including device removal, firmware flashing, Touchlink and bridge restart |

`safe` can change the state of any device on the mesh, including locks, valves
and sirens, and can open the network for pairing. Use `off` if that matters.
Firmware updates in `full` can't be undone and a failed one can brick a device.

## Endpoint

The server listens at `http://<hostname>:3000/mcp`. `<hostname>` is the
add-on's hostname shown on its Info page, for example
`39e0dbb4-zigbee2mqtt-mcp`.

The server rejects requests for any other `Host` header. To reach it under
another name, add it with `env_vars`, for example
`Z2M_HTTP_ALLOWED_HOSTS=zigbee.internal`.

Requests are stateless: there are no sessions, and every client shares the
add-on's one connection to the broker.
