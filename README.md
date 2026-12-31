# Home Assistant add-ons

[![CI](https://github.com/tomwilkie/home-assistant-addons/actions/workflows/ci.yml/badge.svg)](https://github.com/tomwilkie/home-assistant-addons/actions/workflows/ci.yml)

A Home Assistant add-on repository. Add it in **Settings → Add-ons → Add-on
Store → ⋮ → Repositories** with:

```
https://github.com/tomwilkie/home-assistant-addons
```

Or use this button:

[![Add this repository to my Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Ftomwilkie%2Fhome-assistant-addons)

## Add-ons

### [UnPoller](./unpoller)

[![Show UnPoller on my Home Assistant](https://my.home-assistant.io/badges/supervisor_app.svg)](https://my.home-assistant.io/redirect/supervisor_app/?app=39e0dbb4_unpoller&repository_url=https%3A%2F%2Fgithub.com%2Ftomwilkie%2Fhome-assistant-addons)

[UnPoller](https://github.com/unpoller/unpoller) exports UniFi controller
metrics for Prometheus or InfluxDB. Copied from
[bluemaex/home-assistant-addons](https://github.com/bluemaex/home-assistant-addons/tree/main/unpoller)
(MIT) to track newer unpoller releases.

Home Assistant pulls a prebuilt image, which CI builds from the Dockerfile and
publishes to GitHub Container Registry.

### [Homebridge](./homebridge)

[![Show Homebridge on my Home Assistant](https://my.home-assistant.io/badges/supervisor_app.svg)](https://my.home-assistant.io/redirect/supervisor_app/?app=39e0dbb4_homebridge&repository_url=https%3A%2F%2Fgithub.com%2Ftomwilkie%2Fhome-assistant-addons)

[Homebridge](https://github.com/homebridge/homebridge) exposes non-HomeKit
devices to Apple Home through plugins. Home Assistant pulls the official
[homebridge/homebridge](https://hub.docker.com/r/homebridge/homebridge) image.
Based on
[tronikos/home-assistant-addons](https://github.com/tronikos/home-assistant-addons/tree/main/homebridge).

### [Prusa Connect](./prusa-connect)

[![Show Prusa Connect on my Home Assistant](https://my.home-assistant.io/badges/supervisor_app.svg)](https://my.home-assistant.io/redirect/supervisor_app/?app=39e0dbb4_prusa-connect&repository_url=https%3A%2F%2Fgithub.com%2Ftomwilkie%2Fhome-assistant-addons)

[Prusa Connect](https://github.com/prusa3d/prusa-connect) is Prusa's
self-hosted server for 3D printers: the printers connect to it on your own
network, and you use them from its web app and API. Prusa publishes no
container image, so CI builds one from the release binary on GitHub and
publishes it to GitHub Container Registry for Home Assistant to pull.

### [UniFi MCP](./unifi_mcp)

[![Show UniFi MCP on my Home Assistant](https://my.home-assistant.io/badges/supervisor_app.svg)](https://my.home-assistant.io/redirect/supervisor_app/?app=39e0dbb4_unifi_mcp&repository_url=https%3A%2F%2Fgithub.com%2Ftomwilkie%2Fhome-assistant-addons)

[UniFi MCP](https://github.com/sirkirby/unifi-mcp) servers in one container,
listening on the Home Assistant network only, so Claude can reach UniFi
Network, Protect, Access and more through a tunnel. Home Assistant pulls a prebuilt image, which CI builds from the Dockerfile and publishes to GitHub Container Registry.

### [agentgateway](./agentgateway)

[![Show agentgateway on my Home Assistant](https://my.home-assistant.io/badges/supervisor_app.svg)](https://my.home-assistant.io/redirect/supervisor_app/?app=39e0dbb4_agentgateway&repository_url=https%3A%2F%2Fgithub.com%2Ftomwilkie%2Fhome-assistant-addons)

[agentgateway](https://github.com/agentgateway/agentgateway) puts LLM
providers, MCP servers and agents behind one address, with a UI in the Home
Assistant sidebar. Home Assistant pulls a prebuilt image, which CI builds from
the release binary on GitHub and publishes to GitHub Container Registry.
