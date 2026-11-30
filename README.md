# Home Assistant add-ons

A Home Assistant add-on repository. Add it in **Settings → Add-ons → Add-on
Store → ⋮ → Repositories** with:

```
https://github.com/tomwilkie/home-assistant-addons
```

## Add-ons

### [UnPoller](./unpoller)

[UnPoller](https://github.com/unpoller/unpoller) exports UniFi controller
metrics for Prometheus or InfluxDB. Copied from
[bluemaex/home-assistant-addons](https://github.com/bluemaex/home-assistant-addons/tree/main/unpoller)
(MIT) to track newer unpoller releases.

Home Assistant builds this add-on locally from its Dockerfile; there is no
prebuilt image.

### [Homebridge](./homebridge)

[Homebridge](https://github.com/homebridge/homebridge) exposes non-HomeKit
devices to Apple Home through plugins. Home Assistant pulls the official
[homebridge/homebridge](https://hub.docker.com/r/homebridge/homebridge) image.
Based on
[tronikos/home-assistant-addons](https://github.com/tronikos/home-assistant-addons/tree/main/homebridge).

### [Prusa Connect](./prusa-connect)

[Prusa Connect](https://github.com/prusa3d/prusa-connect) is Prusa's
self-hosted server for 3D printers: the printers connect to it on your own
network, and you use them from its web app and API. Prusa publishes no
container image, so Home Assistant builds this add-on locally from the release
binary on GitHub.

### [UniFi MCP](./unifi_mcp)

[UniFi MCP](https://github.com/sirkirby/unifi-mcp) servers in one container,
listening on the Home Assistant network only, so Claude can reach UniFi
Network, Protect, Access and more through a tunnel. Home Assistant builds this add-on locally from its Dockerfile.

### [Zigbee2MQTT MCP](./zigbee2mqtt_mcp)

[Zigbee2MQTT MCP](https://github.com/alexpfau/zigbee2mqtt-mcp) server,
listening on the Home Assistant network only, so Claude can administer your
Zigbee mesh through a tunnel: health reports, firmware updates, pairing and
binding. Home Assistant builds this add-on locally from a
[fork](https://github.com/tomwilkie/zigbee2mqtt-mcp/tree/http-transport) that
adds an HTTP transport.
