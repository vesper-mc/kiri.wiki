# Backups

Kiri supports both **per-instance world backups** and **shared config backups** stored under `<data_dir>/backups/`.

Backup names must be non-empty, cannot start with `.`, and may only contain ASCII letters, digits, `-`, `_`, and `.`.

## World backups

Back up a world save from `.minecraft/saves/<world>`:

```sh
kiri backup world create survival "My World"
kiri backup world create survival "My World" before-nether
```

List backups for an instance (optionally filtered to one world):

```sh
kiri backup world list survival
kiri backup world list survival "My World"
```

Restore a backup (asks for confirmation if the world already exists; skip with `--yes`):

```sh
kiri backup world restore survival "My World" before-nether
kiri backup world restore survival "My World" before-nether --yes
```

Remove a backup:

```sh
kiri backup world remove survival "My World" before-nether
kiri backup world remove survival "My World" before-nether --yes
```

## Config backups

Config backups are stored in a shared pool (`<data_dir>/backups/configs/`) so you can back up settings from one instance and restore them into another.

Each config backup captures (when present):

- `options.txt`
- `optionsof.txt`
- `optionsshaders.txt`
- `servers.dat`
- `config/`
- `defaultconfigs/`

Create, list, restore, and remove:

```sh
# Create a config backup from an instance
kiri backup config create survival
kiri backup config create survival base-keybinds

# List all shared config backups
kiri backup config list

# Restore into any instance (prompts if existing files will be overwritten; skip with --yes)
kiri backup config restore base-keybinds new-pack
kiri backup config restore base-keybinds new-pack --yes

# Remove a config backup
kiri backup config remove base-keybinds --yes
```

## Automatic backups during migration

Pass `--backup` to `kiri instance migrate` to snapshot all worlds and configs before upgrading:

```sh
kiri instance migrate survival 1.21.5 fabric --backup
```

See [Instances and Migration](Instances-and-Migration).
