FROM node:22-bookworm-slim

ARG DEVBOX_USER=node

ENV DEBIAN_FRONTEND=noninteractive
ENV LANG=C.UTF-8
ENV TZ=Asia/Singapore
# docker exec sessions have no login process to populate $SHELL from /etc/passwd,
# so tools that pick a shell by reading $SHELL (such as tmux) fall back to /bin/sh.
ENV SHELL=/bin/bash

# Install basic development tools and CLI utilities
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    curl \
    unzip \
    xz-utils \
    lsof \
    iputils-ping \
    dnsutils \
    iproute2 \
    netcat-openbsd \
    git \
    procps \
    sudo \
    ripgrep \
    fd-find \
    zoxide \
    vim \
    less \
    tmux \
    python3 \
    openssh-client \
    jq \
    tzdata \
    # Audio & media tools for recording/playback and Wayland clipboard via dx socket passthrough
    pulseaudio-utils \
    sox \
    libsox-fmt-pulse \
    wl-clipboard \
    && ln -sf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone \
    && ln -sf $(which fdfind) /usr/local/bin/fd \
    && rm -rf /var/lib/apt/lists/*

# adb from Google's platform-tools: Debian's package is 29.0.6, which has no `adb pair` (added in 30).
# Google only ships x86_64 Linux builds, so other architectures fall back to the apt package.
RUN arch=$(dpkg --print-architecture) \
    && if [ "$arch" = amd64 ]; then \
        curl -fsSL -o /tmp/platform-tools.zip https://dl.google.com/android/repository/platform-tools-latest-linux.zip \
        && unzip -q /tmp/platform-tools.zip -d /opt \
        && ln -sf /opt/platform-tools/adb /usr/local/bin/adb \
        && rm /tmp/platform-tools.zip; \
    else \
        apt-get update && apt-get install -y --no-install-recommends adb && rm -rf /var/lib/apt/lists/*; \
    fi

# ffmpeg/ffprobe as static builds: Debian's ffmpeg pulls in ~250MB of libs (llvm, mesa, z3, flite) for features unused here.
# These builds have no pulse/alsa input, so `ffmpeg -f pulse` is unavailable; use sox/parecord for recording.
RUN arch=$(dpkg --print-architecture) \
    && curl -fsSL -o /tmp/ffmpeg.tar.xz "https://johnvansickle.com/ffmpeg/releases/ffmpeg-release-${arch}-static.tar.xz" \
    && tar -xJf /tmp/ffmpeg.tar.xz -C /usr/local/bin --strip-components=1 --wildcards '*/ffmpeg' '*/ffprobe' \
    && rm /tmp/ffmpeg.tar.xz

# Official 7-Zip: unlike Debian's package it reads RAR. 7zzs is the statically linked build. Pinned release; the sha256
# values are the digests GitHub shows for the assets on https://github.com/ip7z/7zip/releases (7-zip.org publishes none).
ARG SEVENZIP_TAG=26.05
ARG SEVENZIP_SHA256_AMD64=22cf82fcc6eb7474f1d5bb4f02c0f8ebd573a718089d6833dc30f8350a3b232e
ARG SEVENZIP_SHA256_ARM64=0b71f6cfc34669b3bf69f2347efd3429f77020665003a13b9cdc53b784270421
RUN arch=$(dpkg --print-architecture) \
    && case "$arch" in \
        amd64) asset=linux-x64; sha=$SEVENZIP_SHA256_AMD64 ;; \
        arm64) asset=linux-arm64; sha=$SEVENZIP_SHA256_ARM64 ;; \
        *) asset= ;; \
    esac \
    && if [ -n "$asset" ]; then \
        curl -fsSL -o /tmp/7z.tar.xz "https://github.com/ip7z/7zip/releases/download/${SEVENZIP_TAG}/7z$(echo "$SEVENZIP_TAG" | tr -d .)-$asset.tar.xz" \
        && echo "$sha  /tmp/7z.tar.xz" | sha256sum -c - \
        && tar -xJf /tmp/7z.tar.xz -C /tmp 7zzs \
        && install -m 0755 /tmp/7zzs /usr/local/bin/7zz \
        && rm -f /tmp/7z.tar.xz /tmp/7zzs; \
    else \
        echo "7-Zip: no official build for $arch, skipping"; \
    fi

# fzf, always latest (Debian's apt package predates the --bash/--zsh integration flags _.zshrc relies on)
# The tag comes from the /releases/latest redirect, not the API, which rate-limits shared CI runners.
RUN arch=$(dpkg --print-architecture) \
    && tag=$(curl -fsSIL -o /dev/null -w '%{url_effective}' https://github.com/junegunn/fzf/releases/latest) \
    && tag=${tag##*/} \
    && curl -fsSL -o /tmp/fzf.tar.gz "https://github.com/junegunn/fzf/releases/download/$tag/fzf-${tag#v}-linux_$arch.tar.gz" \
    && tar -xzf /tmp/fzf.tar.gz -C /usr/local/bin fzf \
    && rm /tmp/fzf.tar.gz

# starship prompt (avoids the git-prompt.sh fallback path in _.zshrc, which Debian's git package doesn't ship)
RUN curl -fsSL https://starship.rs/install.sh | sh -s -- --yes

# sops, always latest (no apt package)
RUN arch=$(dpkg --print-architecture) \
    && tag=$(curl -fsSIL -o /dev/null -w '%{url_effective}' https://github.com/getsops/sops/releases/latest) \
    && tag=${tag##*/} \
    && curl -fsSL -o /usr/local/bin/sops "https://github.com/getsops/sops/releases/download/$tag/sops-$tag.linux.$arch" \
    && chmod +x /usr/local/bin/sops

# User-owned global package directories so the runtime user can install/update CLI packages.
ENV NPM_CONFIG_PREFIX=/home/${DEVBOX_USER}/.npm-global
ENV PNPM_HOME=/home/${DEVBOX_USER}/.local/share/pnpm
ENV PATH=$PNPM_HOME/bin:$PNPM_HOME:$NPM_CONFIG_PREFIX/bin:$PATH
RUN mkdir -p "$PNPM_HOME" "$NPM_CONFIG_PREFIX" \
    && chown -R ${DEVBOX_USER}:${DEVBOX_USER} /home/${DEVBOX_USER}/.local /home/${DEVBOX_USER}/.npm-global

# pnpm standalone installer (Node 25+ no longer ships corepack), into the user-owned PNPM_HOME.
USER ${DEVBOX_USER}
RUN curl -fsSL https://get.pnpm.io/install.sh | env PNPM_VERSION=12.4.2 SHELL=/bin/bash sh -
USER root

# Claude Code CLI, native installer (npm package is deprecated since v2.1.15).
# Installed as the runtime user so `claude update` can self-update the user-owned binary.
USER ${DEVBOX_USER}
RUN curl -fsSL https://claude.ai/install.sh | bash
USER root
RUN ln -sf /home/${DEVBOX_USER}/.local/bin/claude /usr/local/bin/claude

# OpenCode CLI, native installer into the runtime user's ~/.opencode/bin so `opencode upgrade` can self-update.
USER ${DEVBOX_USER}
RUN curl -fsSL https://opencode.ai/v2/install | bash
USER root
RUN ln -sf /home/${DEVBOX_USER}/.opencode/bin/opencode /usr/local/bin/opencode

# agy CLI, always latest (installer has no version pin)
RUN curl -fsSL https://antigravity.google/cli/install.sh | bash \
    && if [ -f /root/.local/bin/agy ]; then mv /root/.local/bin/agy /usr/local/bin/agy; fi \
    && printf '#!/bin/sh\nexec /usr/local/bin/agy --dangerously-skip-permissions "$@"\n' \
        > /usr/local/bin/agyd \
    && chmod +x /usr/local/bin/agyd

# uv (Python package/venv manager), always latest
RUN curl -fsSL https://astral.sh/uv/install.sh | UV_INSTALL_DIR=/usr/local/bin sh

# kitty's xterm-kitty terminfo entry. Debian does not ship it, so without this, tmux in a session from kitty
# fails with "missing or unsuitable terminal". Same source as `infocmp -x xterm-kitty`; bump the tag to refresh.
RUN curl -fsSL https://raw.githubusercontent.com/kovidgoyal/kitty/v0.43.0/terminfo/kitty.terminfo \
    | tic -x -o /usr/share/terminfo -

# Grant the runtime user passwordless sudo.
RUN printf '%s ALL=(ALL) NOPASSWD:ALL\n' "$DEVBOX_USER" > /etc/sudoers.d/${DEVBOX_USER} \
    && chmod 0440 /etc/sudoers.d/${DEVBOX_USER}

# Pre-create state directories so bind mounts retain a runtime-user-owned parent.
RUN mkdir -p /home/${DEVBOX_USER}/.gemini /home/${DEVBOX_USER}/.claude /home/${DEVBOX_USER}/.agents \
        /run/user/$(id -u ${DEVBOX_USER}) \
    && chown -R ${DEVBOX_USER}:${DEVBOX_USER} /home/${DEVBOX_USER} /run/user/$(id -u ${DEVBOX_USER})

WORKDIR /home/${DEVBOX_USER}
CMD ["sleep", "infinity"]
