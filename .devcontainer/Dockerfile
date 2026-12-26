ARG IMAGE_REGISTRY_PHP
ARG IMAGE_TAG_PHP
FROM $IMAGE_REGISTRY_PHP:$IMAGE_TAG_PHP

ARG USER=code
ARG GROUP=code
ARG USER_UID=1000
ARG USER_GID=$USER_UID
ARG WORKSPACE_PATH=/workspace

RUN apt-get update \
    && apt-get install --assume-yes --no-install-recommends \
        openssh-client \
        sudo \
    && apt-get autoremove --assume-yes \
    && apt-get clean --assume-yes \
    && rm -rf /var/lib/apt/lists/*

# The base image already contains the user, fixuid and its config
RUN groupmod --gid "$USER_GID" "$GROUP" \
    && usermod --uid "$USER_UID" --gid "$USER_GID" "$USER" \
    && mkdir -p \
        "$WORKSPACE_PATH" \
        "/home/$USER/.vscode-server/extensions" \
        "/home/$USER/.composer" \
    && chown -R "$USER_UID":"$USER_GID" \
        "$WORKSPACE_PATH" \
        "/home/$USER/.vscode-server" \
        "/home/$USER/.composer" \
    && echo "$USER" ALL=\(root\) NOPASSWD:ALL > "/etc/sudoers.d/$USER" \
    && chmod 0440 "/etc/sudoers.d/$USER"

WORKDIR $WORKSPACE_PATH

ENV PATH=$PATH:${WORKSPACE_PATH}/vendor/bin
