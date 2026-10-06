# Scripts

## Main Scripts

| Script | Purpose |
|---|---|
| `init-env.sh` | Creates local configuration, passwords and certificate |
| `compose.sh` | Runs Podman Compose or Docker Compose with the correct environment |
| `configure-gitlab.sh` | Applies private GitLab defaults |
| `backup.sh` | Backs up all persistent volumes and configuration |

## Optional Scripts

| Script | Purpose |
|---|---|
| `pull-images.sh` | Downloads configured images |
| `pin-images.sh` | Saves exact image digests in `images.lock.env` |
| `acceptance.py` | Tests the three main applications and persistence |
| `check-restore.py` | Restores a backup into temporary volumes and checks it |
| `install-systemd.sh` | Enables optional automatic startup |
| `git-askpass.sh` | Supplies Git credentials only during the acceptance test |

The Python scripts are not needed to run the services.
