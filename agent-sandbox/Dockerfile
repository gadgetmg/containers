# vim: set ts=1 sw=1 et:
FROM nixos/nix:2.36.1

RUN printf 'nix:x:1000:1000::/home/nix:/bin/sh\n' >> /etc/passwd \
 && printf 'nix:x:1000:\n' >> /etc/group \
 && printf 'nix:!:19000:0:99999:7:::\n' >> /etc/shadow \
 && mkdir -p /home/nix \
 && chown -R nix:nix /home/nix /nix

USER nix

ENV \
 MANPATH=/home/nix/.nix-profile/share/man:/nix/var/nix/profiles/default/share/man \
 NIX_PATH=/nix/var/nix/profiles/per-user/home/nix/channels:/home/nix/.nix-defexpr/channels \
 PATH=/home/nix/.nix-profile/bin:/nix/var/nix/profiles/default/bin:/nix/var/nix/profiles/default/sbin \
 _=/home/nix/.nix-profile/bin/env

RUN mkdir -p ~/.config/nix \
 && echo "experimental-features = nix-command flakes" >> ~/.config/nix/nix.conf

RUN mkdir -p ~/.cache/nix-index \
 && curl -L https://github.com/nix-community/nix-index-database/releases/latest/download/index-x86_64-linux -o ~/.cache/nix-index/files

RUN nix profile add nixpkgs#comma

WORKDIR /home/nix

CMD ["sleep", "infinity"]
