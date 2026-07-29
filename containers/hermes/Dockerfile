# syntax=docker/dockerfile:1.7

ARG HERMES_IMAGE=nousresearch/hermes-agent:latest
FROM ${HERMES_IMAGE}

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /usr/local/bin/

USER root

ENV DEBIAN_FRONTEND=noninteractive \
    OBSIDIAN_VAULTS_DIR=/workspace/obsidian-vaults \
    PIPX_HOME=/opt/pipx \
    PIPX_BIN_DIR=/usr/local/bin

RUN set -eux; \
    if ! command -v apt-get >/dev/null 2>&1; then \
      echo "This Dockerfile expects a Debian or Ubuntu based Hermes image with apt-get available." >&2; \
      exit 1; \
    fi; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
      bash \
      ca-certificates \
      curl \
      ffmpeg \
      gnupg \
      nano \
      neovim \
      pipx \
      python3 \
      python3-pip \
      python3-venv; \
    install -d -m 0755 /usr/share/keyrings; \
    curl -fsSL https://downloads.1password.com/linux/keys/1password.asc -o /tmp/1password.asc; \
    gpg --dearmor -o /usr/share/keyrings/1password-archive-keyring.gpg /tmp/1password.asc; \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/1password-archive-keyring.gpg] https://downloads.1password.com/linux/debian/$(dpkg --print-architecture) stable main" > /etc/apt/sources.list.d/1password.list; \
    apt-get update; \
    apt-get install -y --no-install-recommends 1password-cli; \
    pipx install --pip-args='--no-cache-dir' obsidian-cli; \
    pipx install --pip-args='--no-cache-dir' openai-whisper; \
    install -d -m 0775 /workspace/obsidian-vaults; \
    rm -rf /var/lib/apt/lists/* /tmp/1password.asc

WORKDIR /opt/hermes

RUN set -eux; \
    uv sync --extra teams --inexact; \
    uv pip install --python .venv/bin/python \
      aiohttp \
      botbuilder-core \
      botbuilder-integration-aiohttp \
      botframework-connector; \
    .venv/bin/python -c "import aiohttp, botbuilder.core, botbuilder.integration.aiohttp, botframework.connector"; \
    .venv/bin/python -c "from hermes_cli._early_recovery import _probe_broken_packages; broken = _probe_broken_packages(); assert not broken, f'broken recovery imports: {broken}'"; \
    rm -f .lazy-refresh-incomplete

WORKDIR /workspace
