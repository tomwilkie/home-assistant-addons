# Changelog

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
