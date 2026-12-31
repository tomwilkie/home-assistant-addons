ARG BUILD_FROM=ghcr.io/home-assistant/base:3.24-2026.11.1
FROM ${BUILD_FROM}

# The upstream image runs as a user that can't write to the add-on's config
# folder, and has no shell to read the add-on's options with. Its binary needs
# glibc, so the add-on downloads the static one from the GitHub release and
# checks it against the release's checksum. The Supervisor passes BUILD_VERSION
# from config.yaml and BUILD_ARCH for the machine it builds on.
ARG BUILD_VERSION
ARG BUILD_ARCH

SHELL ["/bin/ash", "-o", "pipefail", "-c"]
WORKDIR /tmp
RUN set -eu; \
    [ -n "${BUILD_VERSION}" ] || { echo "BUILD_VERSION is required" >&2; exit 1; }; \
    case "${BUILD_ARCH}" in \
      aarch64) arch=arm64 ;; \
      amd64) arch=amd64 ;; \
      *) echo "Unsupported BUILD_ARCH: ${BUILD_ARCH}" >&2; exit 1 ;; \
    esac; \
    # An _<N> suffix marks an add-on-only release of the same upstream version.
    file="agentgateway-linux-${arch}"; \
    url="https://github.com/agentgateway/agentgateway/releases/download/v${BUILD_VERSION%_[0-9]*}/${file}"; \
    curl -fsSL -o "${file}" "${url}"; \
    sum=$(curl -fsSL "${url}.sha256" | cut -d ' ' -f 1); \
    echo "${sum}  ${file}" | sha256sum -c -; \
    install -m 0755 "${file}" /usr/local/bin/agentgateway; \
    rm -f "${file}"; \
    agentgateway --version

COPY rootfs /
WORKDIR /config

LABEL \
  org.opencontainers.image.title="Home Assistant Unofficial Add-on: agentgateway" \
  org.opencontainers.image.source="https://github.com/tomwilkie/home-assistant-addons/tree/main/agentgateway" \
  org.opencontainers.image.documentation="https://github.com/tomwilkie/home-assistant-addons/blob/main/agentgateway/DOCS.md"
