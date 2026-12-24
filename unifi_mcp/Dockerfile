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
      --no-build-isolation /tmp/requirements/unifi-mcp.txt

# orjson is left out on purpose: meteorjson, a patched fork, replaces it (see
# requirements/unifi-mcp.in). Fail the build if uv pip check reports anything
# except aiounifi and uiprotect missing an orjson that the fork, based on 3.13.0,
# stands in for, or if "import orjson" loads anything else. If one of them starts
# to need a later orjson, this fails too: check whether the fork can go.
RUN --mount=from=uv,source=/uv,target=/usr/local/bin/uv \
    { uv pip check > /tmp/check 2>&1 || true; } \
 && cat /tmp/check \
 && grep -q 'requires .orjson' /tmp/check \
 && [ "$(grep -cvE '^(Using Python .*|Checked [0-9]+ packages .*|Found [0-9]+ incompatibilit(y|ies)|The package .(aiounifi|uiprotect). requires .orjson(>=?3\.([0-9]|1[0-2])(\.[0-9]+)?|>=3\.13(\.0)?)., but it.s not installed)$' /tmp/check)" = 0 ] \
 && rm /tmp/check \
 && python -Bc 'import orjson, meteorjson; assert orjson is meteorjson, orjson'

COPY rootfs /
