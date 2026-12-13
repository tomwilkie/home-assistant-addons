# Home Assistant add-ons

[![CI](https://github.com/tomwilkie/home-assistant-addons/actions/workflows/ci.yml/badge.svg)](https://github.com/tomwilkie/home-assistant-addons/actions/workflows/ci.yml)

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

Home Assistant pulls a prebuilt image, which CI builds from the Dockerfile and
publishes to GitHub Container Registry.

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
container image, so CI builds one from the release binary on GitHub and
publishes it to GitHub Container Registry for Home Assistant to pull.

### [UniFi MCP](./unifi_mcp)

[UniFi MCP](https://github.com/sirkirby/unifi-mcp) servers in one container,
listening on the Home Assistant network only, so Claude can reach UniFi
Network, Protect, Access and more through a tunnel. Home Assistant pulls a prebuilt image, which CI builds from the Dockerfile and publishes to GitHub Container Registry.
