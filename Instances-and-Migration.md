# Instances and Migration

Each instance has its own settings, mods, worlds, and configs. Game files, libraries, assets, and Java runtimes are stored once and shared by all instances.

## Creating and managing instances

```sh
# Vanilla
kiri instance add vanilla 1.21.4

# With a mod loader
kiri instance add survival 1.21.4 fabric
kiri instance add forge-pack 1.20.1 forge
kiri instance add quilt-pack 1.21.4 quilt
kiri instance add neo-pack 1.21.4 neoforge

# With a specific loader version
kiri instance add survival-pinned 1.21.4 fabric 0.16.10

# List, show settings, duplicate, open the game folder, remove
kiri instance list
kiri instance edit survival
kiri instance duplicate survival survival-copy
kiri instance open survival
kiri instance remove survival-copy
```

Without a loader version, Kiri uses the recommended or latest stable one. To see what's available, run `kiri versions` and `kiri loaders fabric 1.21.4`.

Kiri downloads the game and loader before it creates the instance, so a failed download never leaves a broken instance behind.

Removing an instance deletes its worlds but keeps its world backups. See [Backups](Backups#backups-of-removed-instances).

### Names

Names can contain spaces and special characters. They can't be empty, start or end with a space, or contain control characters. Upper and lower case don't matter, so `Survival` and `survival` are the same instance.

Put names with spaces in quotes:

```sh
kiri instance add "My Survival World" 1.21.4 fabric
kiri launch "My Survival World"
```

Rename or describe an instance at any time. Worlds and backups stay with it:

```sh
kiri instance edit survival name "Survival 2026"
kiri instance edit "Survival 2026" description Main world with friends
```

## Configuring an instance

Show the current settings:

```sh
kiri instance edit survival
```

Common changes:

```sh
# Maximum memory in MiB
kiri instance edit survival memory 4096

# Your own Java
kiri instance edit survival java /usr/lib/jvm/java-21/bin/java

# Extra JVM arguments (replaces the current ones)
kiri instance edit survival jvm-args -XX:+UseG1GC -XX:+ParallelRefProcEnabled

# Window size
kiri instance edit survival resolution 1920 1080

# A command that runs Java, such as gamemoderun or mangohud
kiri instance edit survival wrapper gamemoderun

# Environment variables (added to the current ones)
kiri instance edit survival env MESA_GL_VERSION_OVERRIDE=4.6
kiri instance edit survival env unset MESA_GL_VERSION_OVERRIDE

# Always start in a world, on a server, or in a Realm
kiri instance edit survival quick-play singleplayer "My World"
kiri instance edit survival quick-play multiplayer play.example.com
kiri instance edit survival quick-play realms 123456

# Demo mode
kiri instance edit survival demo on
```

`quick-play singleplayer` needs the world's folder name, which `kiri world list survival` shows in the first column.

Use `default` to reset a setting:

```sh
kiri instance edit survival memory default
kiri instance edit survival env default
```

The [Command Reference](Command-Reference#instance-settings) lists every setting. For the settings inside Minecraft, see [Game options](Worlds-and-Game-Files#game-options).

## Exporting and importing

Save a complete instance as a zip file, for example to move it to another computer:

```sh
kiri instance export survival
kiri instance export survival ./survival-backup.zip
```

Import it again, optionally under another name:

```sh
kiri instance import ./survival-backup.zip
kiri instance import ./survival-backup.zip survival-restored
```

Without a name, the instance is named after the zip file.

To share a modpack without your worlds, use [`modpack export`](Mods-and-Modpacks#export-a-mrpack-file) instead.

## Importing from another launcher

Kiri can copy instances from the official Minecraft launcher and from Prism Launcher, including its Flatpak version:

```sh
# See what Kiri finds
kiri instance import-from official
kiri instance import-from prism

# Copy one, optionally under another name
kiri instance import-from prism "My Pack"
kiri instance import-from prism "My Pack" survival
```

Kiri copies the game folder with its worlds, mods, and configs, and keeps the Minecraft version, loader, memory limit, and JVM arguments. The original isn't changed. Accounts aren't copied, so [sign in](Accounts-and-Offline-Mode) separately.

Imported mods are unmanaged at first, so `kiri mod update` skips them. To manage one, pass its file to [`kiri mod add`](Mods-and-Modpacks#add-local-files).

## Changing the version or loader

There are two ways, and both keep your worlds:

- `instance edit` changes only the version or loader and leaves your mods alone. Use it for instances without mods.
- `instance migrate` also moves your mods to matching versions. Use it for modded instances.

### Without touching mods

```sh
kiri instance edit survival version 1.21.5
kiri instance edit survival loader quilt
kiri instance edit survival loader vanilla
```

### With your mods

Preview the changes first:

```sh
kiri instance migrate survival 1.21.5 --dry-run
```

The report shows which mods will be upgraded, which stay the same, which new dependencies are needed, and which mods have no matching version.

Then migrate, with a backup of all worlds and configs:

```sh
kiri instance migrate survival 1.21.5 --backup
```

Or migrate a copy and leave the original as it is:

```sh
kiri instance migrate survival 1.21.5 neoforge --to survival-neo
```

Without a loader, the instance keeps its current one, in the default version for the new Minecraft version.

What happens to your mods:

- **Mods from Modrinth** are upgraded, along with their dependencies.
- **Incompatible mods** are disabled. Pass `--remove-incompatible` to remove them instead.
- **Dependencies that nothing needs any more** are removed.
- **Local and unmanaged mods** are left as they are, so check them yourself.

`migrate` handles only mods. Update the rest afterwards with `kiri resourcepack update`, `kiri shader update`, and `kiri datapack update`.
