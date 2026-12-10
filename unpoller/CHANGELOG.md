# Changelog

## unpoller 5.12.0_3 - 2026-12-10

- Add `unifi_api_key` and `unifi_password` options, so the UniFi credentials
  can live in Home Assistant's `secrets.yaml` (`!secret <name>`) instead of in
  `env_vars`. The add-on logs a warning when `env_vars` still sets either one.
  See the documentation.

## unpoller 5.12.0_2 - 2026-12-08

- Read the config file from the add-on's own config folder
  (`/addon_configs/<id>_unpoller/`) instead of mapping all of Home Assistant's
  config. The default `dynamic_configuration_path` is now `/config/up.conf`.
  - If you use a config file, move `up.conf` from `/config/addons/unpoller/` to
    `/addon_configs/<id>_unpoller/` before updating. See the documentation.

## unpoller 5.12.0_1 - 2026-12-07

- Re-release 5.12.0-r1 under a version that Home Assistant offers as an
  update. It read the `-r1` suffix as a pre-release, older than 5.12.0

## unpoller 5.12.0-r1 - 2026-12-07

- Pull a prebuilt image from GitHub Container Registry instead of building
  locally. unpoller itself is unchanged

## unpoller 5.12.0 - 2026-12-03

- Update ghcr.io/unpoller/unpoller to v5.12.0
  - Support _FILE suffix on env vars for Docker Secrets
  - Add skip_integration option for Integration/v1 opt-out (inputunifi)
  - Read Protect devices with the login session when no API key is set (inputunifi)
  - Honor the scheme in the OTel HTTP url (otelunifi)
  - Update unifi module to v6.6.5

## unpoller 5.10.2 - 2026-11-26

- Update ghcr.io/unpoller/unpoller to v5.10.2
  - Fix exporting UDM WiFi radio and VAP metrics without stat.ap (promunifi)
  - Pin dependencies

## unpoller 5.10.1 - 2026-11-23

- Update ghcr.io/unpoller/unpoller to v5.10.1
  - Update Go to 1.27.4 and refresh modules
  - CI maintenance (pin GitHub Actions, switch to Renovate)

## unpoller 5.10.0 - 2026-11-22

- Update ghcr.io/unpoller/unpoller to v5.10.0
  - Add TLS, client certificates and basic auth via exporter-toolkit web config (promunifi)

## unpoller 5.9.6 - 2026-11-20

- Update ghcr.io/unpoller/unpoller to v5.9.6
  - Bump dependencies (all group, 5 updates)

## unpoller 5.9.5 - 2026-11-11

- Update ghcr.io/unpoller/unpoller to v5.9.5
  - Export PDU outlet relay_state and cycle_enabled (promunifi)
  - Bump dependencies

## unpoller 5.9.1 - 2026-11-02

- Update ghcr.io/unpoller/unpoller to v5.9.1
  - Do not apply slot-specific data plans to other SIMs
  - Export U5G APN, cellular addressing and data-plan metrics
  - Export UAP uplink parent, mesh RSSI/signal and PHY rates (promunifi)
  - Use released UniFi library v6.6.1

## unpoller 5.9.0 - 2026-10-31

- Update ghcr.io/unpoller/unpoller to v5.9.0
  - Expose UniFi OS console update availability (prometheus)
  - Keep configured scrapes independent of optional metrics (inputunifi)
  - Use released UniFi library v6.6.0

## unpoller 5.8.3 - 2026-10-28

- Update ghcr.io/unpoller/unpoller to v5.8.3
  - Read the upgradable key for switch firmware updates (datadogunifi)
  - Bump docker/login-action

## unpoller 5.5.1 - 2026-10-11

- Update ghcr.io/unpoller/unpoller to v5.5.1
  - Keep uplink and speedtest metrics when stat is missing
  - Bump github.com/unpoller/unifi/v6 to v6.3.1

## unpoller 5.5.0 - 2026-10-02

Copied from [bluemaex/home-assistant-addons](https://github.com/bluemaex/home-assistant-addons/tree/main/unpoller)
to pick up unpoller v5 ahead of bluemaex/home-assistant-addons#612.

- Update ghcr.io/unpoller/unpoller to v5.5.0 (adds U5G Max / UMBB metrics)
- Drop the prebuilt `image`, so Home Assistant builds the add-on locally

## unpoller 5.0.2 - 2026-09-04

### Changes

#### ⬆️ Dependency updates

- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v3.5.0 @[renovate[bot]](https://github.com/apps/renovate) (#584)

## unpoller 5.0.1 - 2026-08-18

### Changes

#### ⬆️ Dependency updates

- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v3.3.4 @[renovate[bot]](https://github.com/apps/renovate) (#573)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v3.4.1 @[renovate[bot]](https://github.com/apps/renovate) (#580)

## unpoller 5.0.0 - 2026-06-25

### Changes

#### ⬆️ Dependency updates

- ⏫ Update HomeAssistant Add-on base image to v3.24 @[renovate[bot]](https://github.com/apps/renovate) (#552)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v3 @[renovate[bot]](https://github.com/apps/renovate) (#559)

## unpoller 4.0.1 - 2026-04-09

### Changes

#### ⬆️ Dependency updates

- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.24.0 @[renovate[bot]](https://github.com/apps/renovate) (#478)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.25.0 @[renovate[bot]](https://github.com/apps/renovate) (#479)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.27.0 @[renovate[bot]](https://github.com/apps/renovate) (#481)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.28.0 @[renovate[bot]](https://github.com/apps/renovate) (#482)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.29.0 @[renovate[bot]](https://github.com/apps/renovate) (#484)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.30.0 @[renovate[bot]](https://github.com/apps/renovate) (#487)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.32.0 @[renovate[bot]](https://github.com/apps/renovate) (#489)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.33.0 @[renovate[bot]](https://github.com/apps/renovate) (#492)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.34.0 @[renovate[bot]](https://github.com/apps/renovate) (#500)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.35.0 @[renovate[bot]](https://github.com/apps/renovate) (#514)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.38.0 @[renovate[bot]](https://github.com/apps/renovate) (#517)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.39.0 @[renovate[bot]](https://github.com/apps/renovate) (#525)

## unpoller 4.0.0 - 2026-01-24

### Changes

#### 🚨 Breaking changes

- Remove unsupported architectures and codenotary @bluemaex (#477)

#### ⬆️ Dependency updates

- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.15.4 @[renovate[bot]](https://github.com/apps/renovate) (#427)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.21.0 @[renovate[bot]](https://github.com/apps/renovate) (#466)
- ⏫ Update HomeAssistant Add-on base image to v3.23 @[renovate[bot]](https://github.com/apps/renovate) (#468)

## unpoller 3.0.13 - 2025-06-21

### Changes

#### ⬆️ Dependency updates

- ⏫ Update HomeAssistant Add-on base image to v3.21 @[renovate[bot]](https://github.com/apps/renovate) (#316)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.12.0 @[renovate[bot]](https://github.com/apps/renovate) (#328)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.14.0 @[renovate[bot]](https://github.com/apps/renovate) (#335)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.14.1 @[renovate[bot]](https://github.com/apps/renovate) (#339)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.15.3 @[renovate[bot]](https://github.com/apps/renovate) (#377)
- ⏫ Update HomeAssistant Add-on base image to v3.22 @[renovate[bot]](https://github.com/apps/renovate) (#397)

## unpoller 3.0.12 - 2024-10-13

### Changes

#### ⬆️ Dependency updates

- ⏫ Update HomeAssistant Add-on base image to v3.20 @renovate (#216)

## unpoller 3.0.11 - 2024-05-16

### Changes

#### ⬆️ Dependency updates

- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.11.0 @renovate (#179)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.11.1 @renovate (#185)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.11.2 @renovate (#196)

## unpoller 3.0.10 - 2024-03-10

### Changes

#### ⬆️ Dependency updates

- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.10.0 @renovate (#168)

## unpoller 3.0.9 - 2023-12-31

### Changes

#### ⬆️ Dependency updates

- ⏫ Update HomeAssistant Add-on base image to v3.19 @renovate (#141)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.9.5 @renovate (#147)

## unpoller 3.0.8 - 2023-11-16

### Changes

#### ⬆️ Dependency updates

- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.9.4 @renovate (#129)

## unpoller 3.0.7 - 2023-10-14

### Changes

#### ⬆️ Dependency updates

- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.8.3 @renovate (#104)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.9.0 @renovate (#106)
- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.9.2 @renovate (#107)

## unpoller 3.0.6 - 2023-08-07

### Changes

- Fixed issue with CI: Github Artifact looses permissions on files, thus image isn't able to start

## unpoller 3.0.5 - 2023-08-07

### Changes

#### 🚀 Enhancements

- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.8.1 @renovate (#89)

#### ⬆️ Dependency updates

- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.8.1 @renovate (#89)

## unpoller - 2023-07-31

### What’s changed

### 🚀 Enhancements

- remove labels that can be autogenerated @bluemaex (#84)

### ⬆️ Dependency updates

- ⏫ Update ghcr.io/unpoller/unpoller Docker tag to v2.7.20

## 2.7.15

- Initial Release
