# vim: set ts=4 sw=4 et:
FROM nixos/nix:2.36.1@sha256:c6d705b3a31501522d4492c4c136d785618a593ea0f30a6be1cbf3e5d8e0fc90

RUN printf 'nix:x:1000:1000::/home/nix:/bin/sh\n' >> /etc/passwd && \
    printf 'nix:x:1000:\n' >> /etc/group && \
    printf 'nix:!:19000:0:99999:7:::\n' >> /etc/shadow && \
    mkdir -p /home/nix && \
    chown -R nix:nix /home/nix /nix

USER nix

ENV MANPATH=/home/nix/.nix-profile/share/man:/nix/var/nix/profiles/default/share/man \
    TZDIR=/home/nix/.nix-profile/share/zoneinfo \
    NIX_PATH=/nix/var/nix/profiles/per-user/home/nix/channels:/home/nix/.nix-defexpr/channels \
    PATH=/home/nix/.nix-profile/bin:/nix/var/nix/profiles/default/bin:/nix/var/nix/profiles/default/sbin \
    _=/home/nix/.nix-profile/bin/env

RUN mkdir -p ~/.config/nix ~/.cache/nix-index && \
    echo "experimental-features = nix-command flakes" >> ~/.config/nix/nix.conf && \
    curl -L https://github.com/nix-community/nix-index-database/releases/latest/download/index-x86_64-linux -o ~/.cache/nix-index/files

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

WORKDIR /home/nix

CMD ["sleep", "infinity"]
