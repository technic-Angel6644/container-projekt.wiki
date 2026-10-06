# Backup and Tests

These steps are optional but recommended.

## Backup

```bash
./scripts/backup.sh
```

The script briefly stops the services, backs up all nine volumes, `.env`, the image lock and Portainer certificates, and then starts the services again.

Backups are written below `backups/`. Copy important backups to another device.

## Restore Check

```bash
python3 scripts/check-restore.py backups/<timestamp>
```

This uses temporary volumes. It does not overwrite the running volumes.

## Persistence Test

```bash
python3 scripts/acceptance.py before
./scripts/compose.sh up -d --force-recreate
python3 scripts/acceptance.py after
```

The test creates and checks data in Nextcloud, MediaWiki and GitLab. Results are stored in `test-artifacts/`.
