# Daily Use

Run all commands inside the project directory.

```bash
# Status
./scripts/compose.sh ps

# Start
./scripts/compose.sh start

# Stop
./scripts/compose.sh stop

# Restart one service
./scripts/compose.sh restart nextcloud

# Recent logs
./scripts/compose.sh logs --tail=100

# Follow logs
./scripts/compose.sh logs -f
```

Do not use this during normal operation:

```bash
./scripts/compose.sh down -v
```

The `-v` option deletes project volumes and their data.
