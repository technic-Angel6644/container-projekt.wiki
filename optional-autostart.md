# Optional Autostart

Linux Mint already includes systemd. This helper only registers the project as a user service:

```bash
./scripts/install-systemd.sh
```

The generated service uses the actual clone path.

For rootless Podman startup before login, optionally run:

```bash
sudo loginctl enable-linger "$USER"
```

Check the service:

```bash
systemctl --user status containerprojekt.service
```
