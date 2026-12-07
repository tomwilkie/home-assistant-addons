# Changelog

## prusa-connect 0.1.0-beta.1_1 - 2026-12-07

- Re-release 0.1.0-beta.1-r1 under a version that Home Assistant offers as an
  update. It read the `-r1` suffix as no newer than 0.1.0-beta.1

## prusa-connect 0.1.0-beta.1-r1 - 2026-12-07

- Pull a prebuilt image from GitHub Container Registry instead of building
  locally. Prusa Connect itself is unchanged

## prusa-connect 0.1.0-beta.1 - 2026-11-17

Initial release.

- Use prusa3d/prusa-connect v0.1.0-beta.1, the first public beta
  - Built locally from the release binary, checked against SHA256SUMS
  - Server's own updater switched off on first start; Home Assistant updates
    the add-on
