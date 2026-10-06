# Troubleshooting

## Show Status and Logs

```bash
./scripts/compose.sh ps
./scripts/compose.sh logs --tail=200
```

## Validate Configuration

```bash
./scripts/compose.sh config --quiet
```

## Podman Socket Is Missing

```bash
systemctl --user enable --now podman.socket
```

## A Port Is Already in Use

Check ports `8080`, `8085`, `8088`, `2222` and `9443`:

```bash
ss -ltn
```

Stop the other program or change the matching port in `compose.yaml`.

## Host Name Does Not Work

Use the IP from `.env`, or fix `HOST_NAME` and local DNS or `/etc/hosts`.

## GitLab Is Not Ready

The first start can take several minutes:

```bash
./scripts/compose.sh logs -f gitlab
```

## Portainer Certificate Warning

The generated certificate is self-signed. Trust it locally only after checking that it belongs to this installation.
