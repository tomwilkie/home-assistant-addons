# Changelog

## unifi_mcp 0.2.12 - 2026-12-31

- Update unifi-access-mcp from 0.15.1 to 0.16.1
- Update unifi-drive-mcp from 0.6.1 to 0.7.1
- Update unifi-innerspace-mcp from 0.5.1 to 0.6.1
- Update unifi-network-mcp from 0.62.1 to 0.64.1
- Update unifi-protect-mcp from 0.22.1 to 0.25.1
- Update unifi-sitemanager-mcp from 0.3.1 to 0.4.1

## unifi_mcp 0.2.11 - 2026-12-30

- Update av from 19.0.2 to 19.1.0
- Update cryptography from 50.0.2 to 51.0.1
- Update httpcore2 from 2.16.2 to 2.18.2
- Update httpx2 from 2.16.2 to 2.18.2
- Update idna from 3.20 to 3.22
- Update markdown-it-py from 4.3.0 to 4.4.0
- Update mcp from 2.3.0 to 2.4.1
- Update mcp-types from 2.3.0 to 2.4.1
- Update multidict from 7.2.1 to 7.3.0
- Update opentelemetry-api from 1.45.2 to 1.46.2
- Update platformdirs from 4.14.8 to 4.16.0
- Update pydantic-settings from 2.16.3 to 2.16.4
- Update pygments from 2.21.0 to 2.21.1
- Update pyotp from 2.12.1 to 2.12.5
- Update python-dotenv from 1.2.4 to 1.2.5
- Update python-multipart from 0.0.34 to 0.0.37
- Update pyyaml from 6.0.4 to 6.0.5
- Update rpds-py from 2026.9.1 to 2026.12.2
- Update sse-starlette from 3.7.1 to 4.0.3
- Update starlette from 1.10.0 to 1.11.2
- Update typer from 0.29.3 to 0.30.1
- Update unifi-core from 0.4.135 to 0.4.144
- Update unifi-mcp-shared from 0.7.1 to 0.7.4
- Update uvicorn from 0.54.0 to 0.58.0

## unifi_mcp 0.2.10 - 2026-12-25

- Update unifi-access-mcp from 0.13.1 to 0.15.1
- Update unifi-drive-mcp from 0.4.3 to 0.6.1
- Update unifi-innerspace-mcp from 0.4.0 to 0.5.1
- Update unifi-network-mcp from 0.60.4 to 0.62.1
- Update unifi-protect-mcp from 0.20.2 to 0.22.1
- Update unifi-sitemanager-mcp from 0.2.4 to 0.3.1
- Update unifi-core from 0.4.134 to 0.4.135
- Update unifi-mcp-shared from 0.6.59 to 0.7.1

## unifi_mcp 0.2.9 - 2026-12-25

- Update unifi-access-mcp from 0.10.1 to 0.13.1
- Update unifi-drive-mcp from 0.1.0 to 0.4.3
- Update unifi-innerspace-mcp from 0.1.1 to 0.4.0
- Update unifi-network-mcp from 0.50.3 to 0.60.4
- Update unifi-protect-mcp from 0.15.1 to 0.20.2
- Update unifi-sitemanager-mcp from 0.2.1 to 0.2.4
- Update unifi-core from 0.4.109 to 0.4.134
- Update unifi-mcp-shared from 0.6.50 to 0.6.59

## unifi_mcp 0.2.8 - 2026-12-24

- Replace orjson 3.13.0 with meteorjson 3.13.0, a patched fork, and
  meteorjson-orjson 0.1.0, which makes the servers load it. orjson has no fixed
  release for PYSEC-2026-4403, 4404, 4405 and 4406

## unifi_mcp 0.2.7 - 2026-12-23

- Check the hash of every Python package when the image is built, and pin the
  build tools of the one package that is built from source. No dependency
  versions change

## unifi_mcp 0.2.6 - 2026-12-11

- Update python from 3.15.2 to 3.15.3
- Update ghcr.io/astral-sh/uv from 0.13.13 to 0.13.15, which can install Python 3.15.3

## unifi_mcp 0.2.5 - 2026-12-07

- Pull a prebuilt image from GitHub Container Registry instead of building
  locally. The servers themselves are unchanged

## unifi_mcp 0.2.4 - 2026-12-07

- Install all the servers into one shared virtual environment, from a single
  lock file, and leave uv out of the image. No dependency versions change

## unifi_mcp 0.2.3 - 2026-12-04

- Update ghcr.io/astral-sh/uv from 0.13.12 to 0.13.13

## unifi_mcp 0.2.2 - 2026-12-02

- Update ghcr.io/astral-sh/uv from 0.13.11 to 0.13.12

## unifi_mcp 0.2.1 - 2026-12-01

- Update ghcr.io/astral-sh/uv from 0.13.10 to 0.13.11

## unifi_mcp 0.2.0 - 2026-11-29

- Remove the Cloud Relay and its `relay_*` options. The servers now listen on
  the Home Assistant network, for a tunnel such as Cloudflared to reach
- Add an optional `http_auth_token` option

## unifi_mcp 0.1.1 - 2026-11-28

- Update python from 3.13.18 to 3.15.2

## unifi_mcp 0.1.0 - 2026-11-26

- First release: Network 0.50.3, Protect 0.15.1, Access 0.10.1,
  Site Manager 0.2.1, Drive 0.1.0, InnerSpace 0.1.1 and relay 0.3.22
