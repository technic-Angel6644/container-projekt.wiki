# Container Project

This project runs Nextcloud, MediaWiki, GitLab and Portainer with Compose.

## Minimum Setup

Install Git, OpenSSL and either Podman Compose or Docker Compose. Then run:

```bash
git clone git@github.com:technic-Angel6644/container-projekt.git
cd container-projekt
./scripts/init-env.sh
./scripts/compose.sh up -d --build
./scripts/configure-gitlab.sh
```

Check the services:

```bash
./scripts/compose.sh ps
```

The host name and passwords are stored in `.env`.

| Service | Address |
|---|---|
| Nextcloud | `http://<HOST_NAME>:8080` |
| MediaWiki | `http://<HOST_NAME>:8085` |
| GitLab | `http://<HOST_NAME>:8088` |
| Portainer | `https://<HOST_NAME>:<PORTAINER_HTTPS_PORT>` |

## More Pages

- [Install and Start](install-and-start)
- [Daily Use](daily-use)
- [Configuration](configuration)
- [Services](services)
- [Scripts](scripts)
- [Files and Folders](files-and-folders)
- [Backup and Tests](backup-and-tests)
- [Optional Autostart](optional-autostart)
- [Troubleshooting](troubleshooting)
