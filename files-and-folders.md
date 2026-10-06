# Files and Folders

| Path | Purpose |
|---|---|
| `compose.yaml` | Defines all containers, networks, ports and volumes |
| `.env.example` | Portable configuration template |
| `.env` | Local secrets and settings; not tracked by Git |
| `images.lock.env` | Pinned container image digests |
| `mediawiki/Dockerfile` | Builds the custom MediaWiki image |
| `mediawiki/start.sh` | Installs or starts MediaWiki |
| `mediawiki/settings.php` | MediaWiki settings used by the image |
| `mediawiki/healthcheck.php` | MediaWiki health check |
| `mediawiki/uploads.conf` | Protects uploaded files |
| `mediawiki/Main-Page.wiki` | Initial main-page content |
| `mediawiki/internal-wiki-logo.svg` | Wiki logo |
| `scripts/` | Setup, operation, backup and test tools |
| `systemd/` | Template for optional automatic startup |
| `config/registry-anonymous.json` | Empty registry login file for public pulls |
| `Writerside/` | Project and system documentation |
| `backups/` | Local backups; not tracked by Git |
| `credentials/` | Generated TLS files; not tracked by Git |
| `test-artifacts/` | Acceptance-test output; not tracked by Git |
