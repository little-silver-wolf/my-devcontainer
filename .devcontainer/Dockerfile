FROM mcr.microsoft.com/devcontainers/javascript-node:4-24-trixie

RUN npm install -g @openai/codex

USER node
RUN curl -fsSL https://github.com/SaladDay/cc-switch-cli/releases/latest/download/install.sh | bash

USER root
ENV PATH="/home/node/.local/bin:${PATH}"
