# vim: set ts=4 sw=4 et:
FROM nixos/nix:2.36.1@sha256:c6d705b3a31501522d4492c4c136d785618a593ea0f30a6be1cbf3e5d8e0fc90

RUN printf 'nix:x:1000:1000::/root:/bin/sh\n' >> /etc/passwd && \
    printf 'nix:x:1000:\n' >> /etc/group && \
    printf 'nix:!:19000:0:99999:7:::\n' >> /etc/shadow && \
    mkdir -p /root && \
    chown -R nix:nix /nix /root

RUN mkdir -p /var/cache/nix-index && \
    curl -L https://github.com/nix-community/nix-index-database/releases/latest/download/index-x86_64-linux -o /var/cache/nix-index/files

COPY comma-picker /usr/local/bin/comma-picker
RUN chmod +x /usr/local/bin/comma-picker

USER nix

ENV MANPATH=/root/.nix-profile/share/man:/nix/var/nix/profiles/default/share/man \
    TZDIR=/root/.nix-profile/share/zoneinfo \
    NIX_PATH=/nix/var/nix/profiles/per-user/root/channels:/root/.nix-defexpr/channels \
    NIX_INDEX_DATABASE=/var/cache/nix-index \
    COMMA_PICKER=/usr/local/bin/comma-picker \
    PATH=/root/.nix-profile/bin:/nix/var/nix/profiles/default/bin:/nix/var/nix/profiles/default/sbin \
    _=/root/.nix-profile/bin/env

RUN mkdir -p ~/.config/nix && \
    echo "experimental-features = nix-command flakes" >> ~/.config/nix/nix.conf

RUN nix profile add \
    nixpkgs#bzip2 \
    nixpkgs#comma \
    nixpkgs#diffutils \
    nixpkgs#fd \
    nixpkgs#file \
    nixpkgs#gawk \
    nixpkgs#gcc \
    nixpkgs#gh \
    nixpkgs#gnumake \
    nixpkgs#gnused \
    nixpkgs#jq \
    nixpkgs#nodejs \
    nixpkgs#patch \
    nixpkgs#pkg-config \
    nixpkgs#procps \
    nixpkgs#python3 \
    nixpkgs#ripgrep \
    nixpkgs#shellcheck \
    nixpkgs#sqlite \
    nixpkgs#tmux \
    nixpkgs#tree \
    nixpkgs#tzdata^out \
    nixpkgs#unzip \
    nixpkgs#uv \
    nixpkgs#xz \
    nixpkgs#yq \
    nixpkgs#zip

WORKDIR /root

CMD ["sleep", "infinity"]
