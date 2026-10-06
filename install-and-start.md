# Install and Start

## Requirements

- Linux Mint or another Linux system
- Git
- OpenSSL
- Podman with Podman Compose, or Docker with Docker Compose

Python 3 is only needed for the optional tests.

Example for Linux Mint with Podman:

```bash
sudo apt update
sudo apt install git openssl python3 podman podman-compose
systemctl --user enable --now podman.socket
```

## Install

```bash
git clone git@github.com:technic-Angel6644/container-projekt.git
cd containerprojekt
```

## Optional Manual Configuration

Generate the local environment file once:

```bash
./scripts/init-env.sh
```

Before starting the containers for the first time, edit `.env` in the project directory if you want to choose your own values:

```bash
nano .env
```

You can set the `*_PASSWORD` values, hostname, IP address and published ports there. Do not put personal passwords in `.env.example`. Never commit or share `.env`.

Changing a password in `.env` after an application has already been installed does not automatically change its existing user password.

## Start

```bash
./scripts/init-env.sh
./scripts/compose.sh config --quiet
./scripts/compose.sh up -d --build
./scripts/configure-nextcloud.sh
./scripts/configure-gitlab.sh
./scripts/compose.sh ps
```

`init-env.sh` creates `.env`, passwords, the Portainer certificate and its data volume. It does not replace an existing `.env`.

GitLab can need several minutes for its first start.

## Check

```bash
./scripts/compose.sh ps
./scripts/compose.sh logs --tail=100
```
