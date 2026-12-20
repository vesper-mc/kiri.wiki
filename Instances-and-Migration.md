# Instances and Migration

Each instance stores its own `.minecraft` directory, `instance.json` metadata, and `mods.json` manifest while sharing downloaded game jars, libraries, assets, and Java runtimes across all instances.

## Instance naming rules

Instance names must be non-empty, cannot start with `.`, and may only contain ASCII letters, digits, `-`, `_`, and `.`.

## Creating and managing instances

```sh
# Vanilla instance (latest release if version is omitted)
kiri instance add vanilla 1.21.4

# Modded instances (omit loader-version for default recommended/stable)
kiri instance add survival 1.21.4 fabric
kiri instance add forge-pack 1.20.1 forge
kiri instance add quilt-pack 1.21.4 quilt
kiri instance add neo-pack 1.21.4 neoforge

# Pin a specific loader version
kiri instance add survival-pinned 1.21.4 fabric 0.16.10

# Inspect, list, duplicate, remove
kiri instance list
kiri instance edit survival
kiri instance duplicate survival survival-copy
kiri instance remove survival-copy --yes
```

Kiri installs the game and loader **before** writing the registry entry, so a failed install never leaves a broken instance behind.

## Configuring instance settings

View all current settings:

```sh
kiri instance edit survival
```

Common tweaks:

```sh
# Max heap size in MiB
kiri instance edit survival memory 4096

# Custom Java executable
kiri instance edit survival java /usr/lib/jvm/java-21/bin/java

# Extra JVM args (replaces existing)
kiri instance edit survival jvm-args -XX:+UseG1GC -XX:+ParallelRefProcEnabled

# Window size (or `auto` / `default`)
kiri instance edit survival resolution 1920 1080

# Wrapper command before Java (e.g. gamemoderun, mangohud)
kiri instance edit survival wrapper gamemoderun

# Environment variables (merges with existing; use `unset <key>` or `default` to clear)
kiri instance edit survival env MESA_GL_VERSION_OVERRIDE=4.6
kiri instance edit survival env unset MESA_GL_VERSION_OVERRIDE

# Quick Play into a world, server, or Realm
kiri instance edit survival quick-play singleplayer "My World"
kiri instance edit survival quick-play multiplayer play.example.com
kiri instance edit survival quick-play realms 123456
kiri instance edit survival quick-play-path ./quickplay.json

# Demo mode
kiri instance edit survival demo on
```

Reset any setting back to its default with `default`, e.g.:

```sh
kiri instance edit survival memory default
kiri instance edit survival jvm-args default
kiri instance edit survival env default
```

## Exporting and importing instances

Package an entire instance into a `.zip` archive (useful for moving machines or full backups):

```sh
kiri instance export survival
kiri instance export survival ./survival-backup.zip
kiri instance import ./survival-backup.zip
kiri instance import ./survival-backup.zip survival-restored
```

If you omit the output path, `export` writes `<instance>.zip`. If you omit the name on `import`, Kiri derives a sanitized name from the zip filename.

For sharing modpacks without bundling worlds or every jar, see `.mrpack` export/import in [Mods and Modpacks](Mods-and-Modpacks).

## Switching version or loader in place

For quick changes without mod migration planning:

```sh
kiri instance edit survival version 1.21.5
kiri instance edit survival loader quilt
kiri instance edit survival loader vanilla
```

Your worlds and saves remain untouched.

## Migrating with mod compatibility planning

`instance migrate` inspects your installed Modrinth mods, plans upgrades and new dependencies, identifies incompatible mods and orphaned dependencies, and leaves unmanaged jars untouched.

Always preview first with `--dry-run`:

```sh
kiri instance migrate survival 1.21.5 fabric --dry-run
```

Migrate in place with automatic world & config backups:

```sh
kiri instance migrate survival 1.21.5 fabric --backup
```

Clone into a brand-new instance instead of touching the original:

```sh
kiri instance migrate survival 1.21.5 neoforge --to survival-neo
```

By default, incompatible mods are **disabled** (renamed to `.disabled`). Pass `--remove-incompatible` to delete them instead:

```sh
kiri instance migrate survival 1.21.5 fabric --backup --remove-incompatible
```

Omitting the loader keeps the instance's current loader (or Vanilla if unmodded).
