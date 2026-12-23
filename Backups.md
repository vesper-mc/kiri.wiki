# Backups

Kiri has two kinds of backups:

- **World backups** belong to one instance.
- **Config backups** are shared, so you can restore them into any instance.

Both are zip files in `<data_dir>/backups/`. If you don't name a backup, Kiri uses the date and time (UTC), with the instance name in front for config backups.

Backup names can contain spaces, but must be valid filenames on every system. They can't contain `/ \ : * ? " < > |` or start or end with a dot or space.

## World backups

Back up a world, optionally with a name:

```sh
kiri backup world create survival "My World"
kiri backup world create survival "My World" before-nether
```

List the backups of an instance, or of one world:

```sh
kiri backup world list survival
kiri backup world list survival "My World"
```

Restore a backup. If the world still exists, Kiri asks before replacing it:

```sh
kiri backup world restore survival "My World" before-nether
```

Remove a backup:

```sh
kiri backup world remove survival "My World" before-nether
```

Backups are filed under the world's folder name, which can differ from its in-game name. If `list`, `restore`, or `remove` can't find a backup, use the folder name from `kiri world list <instance>`.

Pass `--yes` to skip the questions in scripts.

### Backups of removed instances

Removing an instance keeps its world backups. List them, then move them to another instance to use them again:

```sh
kiri backup world removed
kiri backup world adopt old-survival survival
kiri backup world restore survival "My World" before-nether
```

`adopt` takes the name the removed instance had and moves all of its world backups.

## Config backups

Use config backups to keep your settings safe or to copy them to another instance. Each one contains these files, if they exist:

- `options.txt`, `optionsof.txt`, and `optionsshaders.txt` — game, OptiFine, and shader options
- `servers.dat` — the multiplayer server list
- `config/` and `defaultconfigs/` — mod configs

Create, list, restore, and remove:

```sh
# Back up the config of an instance
kiri backup config create survival
kiri backup config create survival base-keybinds

# List all config backups
kiri backup config list

# Restore into any instance (asks before overwriting files)
kiri backup config restore base-keybinds new-pack

# Remove a config backup
kiri backup config remove base-keybinds
```

Restoring replaces files that are in the backup and leaves all others alone.

To start every new instance with the same options, see [Defaults for new instances](Worlds-and-Game-Files#defaults-for-new-instances).

## Backups before a migration

Pass `--backup` to `kiri instance migrate` to back up all worlds and the config first:

```sh
kiri instance migrate survival 1.21.5 --backup
```

See [Instances and Migration](Instances-and-Migration).
