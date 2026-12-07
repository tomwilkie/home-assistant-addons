FROM ghcr.io/astral-sh/uv:0.13.13 AS uv
FROM ghcr.io/home-assistant/base:3.24-2026.11.1

# renovate: datasource=python-version depName=python
ARG PYTHON_VERSION=3.15.2

ENV VIRTUAL_ENV=/opt/venv \
    PATH=/opt/venv/bin:$PATH

# The servers share one venv. Its full dependency tree is locked in
# requirements/unifi-mcp.txt, compiled from requirements/unifi-mcp.in; Renovate
# updates both. uv is only mounted for this step, so it stays out of the image.
RUN --mount=from=uv,source=/uv,target=/usr/local/bin/uv \
    --mount=source=requirements/unifi-mcp.txt,target=/tmp/requirements.txt \
    export UV_PYTHON_INSTALL_DIR=/opt/python UV_NO_CACHE=1 UV_EXTRA_INDEX_URL='' PIP_EXTRA_INDEX_URL='' \
 && uv venv --python "${PYTHON_VERSION}" "${VIRTUAL_ENV}" \
 && uv pip sync /tmp/requirements.txt

COPY rootfs /
