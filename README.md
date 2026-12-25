## 👋 Welcome to archlinux 🚀

Arch Linux base image running systemd.

## Image details

- Base image: `ghcr.io/dockersrc/archlinux:base` (built from
  `Dockerfile.base`, which is separate from the main `Dockerfile`)
- Image: `casjaysdev/archlinux:latest`
- Entrypoint: `/usr/sbin/init` (systemd), stop signal `SIGRTMIN+3`
- Healthcheck: `/usr/local/bin/healthcheck --process systemd`
- Ports: none declared
- Packages: `systemd bash-completion git curl wget sudo unzip base-devel
  mailx postfix python python-pip ca-certificates jq`
- AUR: the build adds an `aur` user with sudo rights and installs `yay`
- `pkmgr update|install|remove|clean` wraps `pacman`

## Install my system scripts

```shell
 sudo bash -c "$(curl -q -LSsf "https://github.com/systemmgr/installer/raw/main/install.sh")"
 sudo systemmgr --config && sudo systemmgr install scripts
```

## Automatic install/update

```shell
dockermgr update os archlinux
```

## Install and run container

```shell
mkdir -p "/var/lib/srv/root/docker/casjaysdev/archlinux/latest"
git clone "https://github.com/dockermgr/archlinux" "$HOME/.local/share/CasjaysDev/dockermgr/archlinux"
cp -Rfva "$HOME/.local/share/CasjaysDev/dockermgr/archlinux/rootfs/." "/var/lib/srv/root/docker/casjaysdev/archlinux/latest/"
docker run -d \
--restart always \
--privileged \
--name casjaysdev-archlinux-latest \
--hostname archlinux \
-e TZ=${TIMEZONE:-America/New_York} \
-v "/var/lib/srv/root/docker/casjaysdev/archlinux/latest/data:/data:z" \
-v "/var/lib/srv/root/docker/casjaysdev/archlinux/latest/config:/config:z" \
casjaysdev/archlinux:latest
```

## via docker-compose

```yaml
services:
  archlinux:
    image: casjaysdev/archlinux
    container_name: casjaysdev-archlinux-latest
    hostname: archlinux
    privileged: true
    environment:
      - TZ=America/New_York
    volumes:
      - "/var/lib/srv/root/docker/casjaysdev/archlinux/latest/data:/data:z"
      - "/var/lib/srv/root/docker/casjaysdev/archlinux/latest/config:/config:z"
    restart: always
```

## Environment variables

The container starts systemd, so `/usr/local/bin/entrypoint.sh` does not
run at start and its settings are not applied to systemd services.

### Healthcheck

| Variable | Default | Meaning |
|---|---|---|
| `HEALTHCHECK_URL` | empty | HTTP(S) URLs that must answer |
| `HEALTHCHECK_HTTP_STATUS` | `2,3` | accepted status prefixes |
| `HEALTHCHECK_HOST` | `127.0.0.1` | host for port checks |
| `HEALTHCHECK_PORT` | empty | TCP ports that must accept |
| `HEALTHCHECK_FILE` | empty | files that must exist |
| `HEALTHCHECK_FILE_MAX_AGE` | empty | maximum file age in seconds |
| `HEALTHCHECK_TIMEOUT` | `5` | network timeout in seconds |
| `HEALTHCHECK_VERBOSE` | empty | any value prints progress |

`HEALTHCHECK_PROCESS` has no effect: the `--process systemd` flag wins.

### When you run entrypoint.sh yourself

For example `docker exec <name> /usr/local/bin/entrypoint.sh backup`.
Such a run also performs the entrypoint's setup, which can rewrite
`/etc/timezone`, `/etc/hosts` and `/etc/resolv.conf`.

| Variable | Default | Meaning |
|---|---|---|
| `TZ` | `America/New_York` | time zone to apply |
| `CUSTOM_DNS` | empty | `yes` keeps your `/etc/resolv.conf` |
| `BACKUP_DIR` | `/data/backups` | where `backup` writes |
| `BACKUP_MAX_DAYS` | `7` | days passed to `backup` |
| `DEBUGGER` | empty | `on` traces the scripts |
| `DEBUGGER_OPTIONS` | empty | extra `set` flags |

### Set by the image

`TZ` and `TIMEZONE` (`America/New_York`), `LANG` (`en_US.UTF-8`),
`TERM` (`xterm-256color`), `SHELL` (`/bin/bash`), `USER` (`root`),
`PATH`, `ENV`, `CONTAINER_NAME` (`archlinux`), `HOSTNAME`,
`DISTRO_VERSION` (`latest`), `WWW_ROOT_DIR`, `PHP_SERVER`,
`PHP_VERSION`, `NODE_VERSION`, `NODE_MANAGER`, and the empty `PORT` and
`ENV_PORTS`.

## Get source files

```shell
dockermgr download src os archlinux
```

## Build container

```shell
git clone "https://github.com/dockersrc/archlinux" "$HOME/Projects/github/dockersrc/archlinux"
cd "$HOME/Projects/github/dockersrc/archlinux" && buildx all
```

The `PACMAN_ARM_MIRRORS` build argument lists the Arch Linux ARM mirrors
tried first on aarch64. Set it empty to keep the base image mirror list.

## Authors

🤖 casjay: [Github](https://github.com/casjay) 🤖
⛵ casjaysdev: [Github](https://github.com/dockersrc) [Docker](https://hub.docker.com/u/casjaysdev) ⛵
