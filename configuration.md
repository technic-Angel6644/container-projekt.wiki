# Configuration

## `.env`

`.env` contains the active configuration and passwords. It is created by:

```bash
./scripts/init-env.sh
```

Important values:

| Variable | Purpose |
|---|---|
| `HOST_NAME` | Name used in service URLs |
| `HOST_IP` | Trusted host IP |
| `*_PASSWORD` | Admin and database passwords |
| `PODMAN_SOCKET` | Podman or Docker API socket used by Portainer |
| `PORTAINER_CERTS` | Local Portainer certificate directory |

If the detected name or IP is wrong, edit `.env` before the first start.

Never commit `.env`.

## Passwords and Secrets

`init-env.sh` replaces every `CHANGE_ME` value with a random password and saves it in `.env` in the project directory. This includes:

- Nextcloud administrator and database passwords
- MediaWiki administrator and database passwords
- GitLab root password

`.env` uses file mode `600`, is excluded from Git and is included in protected backups so the databases can be restored.

List password variable names without showing their values:

```bash
awk -F= '/PASSWORD/ { print $1 }' .env
```

`grep PASSWORD .env` displays the real passwords. Do not include that output in screenshots, logs or messages.

The Portainer administrator password is different. It is created in the Portainer web interface and stored in the `portainer_data` volume. The Portainer TLS private key is stored under `credentials/portainer/`.

Never commit `.env` or `credentials/`.

## `.env.example`

This is the safe template. `AUTO` values are replaced during initialization.

## `images.lock.env`

This pins exact container image versions. Compose uses it automatically when it exists.

Optional image update:

```bash
./scripts/pull-images.sh
./scripts/pin-images.sh
```
