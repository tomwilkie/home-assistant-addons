FROM ghcr.io/astral-sh/uv:0.13.15 AS uv
FROM ghcr.io/home-assistant/base:3.24-2026.11.1

# renovate: datasource=python-version depName=python
ARG PYTHON_VERSION=3.15.3

ENV VIRTUAL_ENV=/opt/venv \
    PATH=/opt/venv/bin:$PATH

# The servers share one venv. Its full dependency tree is locked, with hashes, in
# requirements/unifi-mcp.txt, compiled from requirements/unifi-mcp.in; Renovate
# updates both. uv is only mounted for this step, so it stays out of the image.
#
# Only wheels are allowed, except for convertertools, which has no musl wheel for
# this Python version. Its build tools are locked in the same way, in
# requirements/convertertools-build.txt. They are installed first and used
# without build isolation, so that uv doesn't download unpinned ones, and the
# second sync removes them.
RUN --mount=from=uv,source=/uv,target=/usr/local/bin/uv \
    --mount=source=requirements,target=/tmp/requirements \
    export PYTHONDONTWRITEBYTECODE=1 UV_PYTHON_INSTALL_DIR=/opt/python UV_NO_CACHE=1 UV_EXTRA_INDEX_URL='' PIP_EXTRA_INDEX_URL='' \
 && uv venv --python "${PYTHON_VERSION}" "${VIRTUAL_ENV}" \
 && uv pip sync --require-hashes --only-binary :all: /tmp/requirements/convertertools-build.txt \
 && uv pip sync --require-hashes --only-binary :all: --no-binary convertertools \
      --no-build-isolation /tmp/requirements/unifi-mcp.txt \
 && uv pip check

COPY rootfs /
