# Unofficial Home Assistant add-ons: agentgateway

agentgateway (<https://github.com/agentgateway/agentgateway>), a proxy for LLM
providers, MCP servers and agents, bundled as a Home Assistant add-on. Its UI
opens in the Home Assistant sidebar, behind your Home Assistant login.

Home Assistant pulls a prebuilt image. CI builds it from the release binary on
GitHub, checked against the release's SHA-256 checksum.

## Installation

1. In Home Assistant, go to **Settings → Add-ons → Add-on Store**.
1. Add this repository by URL
   (`https://github.com/tomwilkie/home-assistant-addons`).
1. Open the "agentgateway" add-on and click **Install**.
1. Read the [documentation](DOCS.md).

This project is not affiliated with agentgateway, which is distributed under
the [Apache License 2.0](https://github.com/agentgateway/agentgateway/blob/main/LICENSE).
