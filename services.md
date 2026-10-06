# Services

## Nextcloud

- Web port: `8080`
- Files and settings: `nextcloud_data`
- Database: `nextcloud_db`
- Redis is used for cache and locking

## MediaWiki

- Web port: `8085`
- Database: `mediawiki_db`
- Uploads: `mediawiki_images`
- Generated settings: `mediawiki_config`
- Anonymous reading and editing are blocked

## GitLab CE

- Web port: `8088`
- SSH port: `2222`
- Configuration: `gitlab_config`
- Logs: `gitlab_logs`
- Repositories and application data: `gitlab_data`

`configure-gitlab.sh` disables public registration and makes new projects private.

## Portainer

- HTTPS port: `9443`
- Data: external volume `portainer_data`
- Uses the local container API socket
- Uses a self-signed certificate created during initialization

Database and Redis ports are not exposed to the host.
