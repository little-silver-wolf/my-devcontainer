FROM mcr.microsoft.com/devcontainers/javascript-node:4-24-trixie

RUN npm install -g @openai/codex

USER node
RUN curl -fsSL https://github.com/SaladDay/cc-switch-cli/releases/latest/download/install.sh | bash

USER root
ENV PATH="/home/node/.local/bin:${PATH}"

RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tmux \
    && rm -rf /var/lib/apt/lists/*

COPY .devcontainer/.tmux.conf /home/node/.tmux.conf
RUN chown node:node /home/node/.tmux.conf
