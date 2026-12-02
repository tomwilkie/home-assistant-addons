# The add-on runs a fork of zigbee2mqtt-mcp that adds an HTTP transport and
# Bearer token authentication; upstream only speaks MCP over stdio. The fork
# publishes no npm package or container image, so the add-on builds it from
# source at a pinned commit. The fork's package-lock.json locks its
# dependencies.
#
# It keeps the Home Assistant base image for bashio and s6-overlay, and takes
# Node.js from the official image. Keep the Alpine release in the Node.js tag
# the same as the base image's.
FROM node:26.14.0-alpine3.24 AS build

# renovate: datasource=git-refs depName=https://github.com/tomwilkie/zigbee2mqtt-mcp branch=http-transport
ARG ZIGBEE2MQTT_MCP_COMMIT=c2d29ca569c5f6eda23fce8ac3f88735a848fda0

SHELL ["/bin/ash", "-o", "pipefail", "-c"]
WORKDIR /opt/zigbee2mqtt-mcp
RUN wget -q -O - "https://github.com/tomwilkie/zigbee2mqtt-mcp/archive/${ZIGBEE2MQTT_MCP_COMMIT}.tar.gz" \
      | tar -xz --strip-components=1 \
 && npm ci --ignore-scripts --no-audit --no-fund \
 && npm run build \
 && npm prune --omit=dev --ignore-scripts --no-audit --no-fund

FROM ghcr.io/home-assistant/base:3.24-2026.11.1

COPY --from=build /usr/local/bin/node /usr/local/bin/node
COPY --from=build /opt/zigbee2mqtt-mcp/package.json /opt/zigbee2mqtt-mcp/package.json
COPY --from=build /opt/zigbee2mqtt-mcp/dist /opt/zigbee2mqtt-mcp/dist
COPY --from=build /opt/zigbee2mqtt-mcp/node_modules /opt/zigbee2mqtt-mcp/node_modules

COPY rootfs /

LABEL \
  org.opencontainers.image.title="Home Assistant Unofficial Add-on: Zigbee2MQTT MCP" \
  org.opencontainers.image.source="https://github.com/tomwilkie/home-assistant-addons/tree/main/zigbee2mqtt_mcp" \
  org.opencontainers.image.documentation="https://github.com/tomwilkie/home-assistant-addons/blob/main/zigbee2mqtt_mcp/DOCS.md"
