# Worlds and Game Files

Kiri can manage what's inside an instance, so you rarely need to open its game folder.

> Close the game before you change an instance's worlds, servers, options, or mods. Minecraft can overwrite the changes, and editing a world while it's open can damage it.

## Worlds

```sh
kiri world list survival
```

The list shows each world's folder name, then the name you see in the game. `world` commands accept either one. If several worlds share an in-game name, use the folder name.

### Import and export

```sh
# From a zip file or a folder
kiri world import survival ./skyblock.zip
kiri world import survival ./skyblock.zip "Skyblock 2"

# To a zip file (<world>.zip by default)
kiri world export survival "My World"
kiri world export survival "My World" ./my-world.zip
```

A zip file must contain exactly one world. `world export` never overwrites an existing file.

### Copy, rename, and remove

```sh
# Copy to another instance, optionally under a new name
kiri world copy survival "My World" creative
kiri world copy survival "My World" creative "Test World"

# Change the name shown in the game
kiri world rename survival "My World" "Old World"

# Delete a world (asks first)
kiri world remove survival "Old World"
```

Renaming changes only the in-game name. The folder keeps its name, so existing backups still belong to the world. Deleting a world keeps its [backups](Backups).

To add datapacks to a world, see [Mods and Modpacks](Mods-and-Modpacks#datapacks).

## Servers

Manage the list in Minecraft's multiplayer menu:

```sh
kiri server list survival
kiri server add survival "Friends" play.example.com
kiri server remove survival "Friends"
```

## Game options

Read and change the settings Minecraft keeps in `options.txt`:

```sh
kiri options list survival
kiri options list survival renderDistance
kiri options set survival renderDistance 12
```

Kiri writes the value as you type it and doesn't check whether Minecraft accepts it.

### Defaults for new instances

Set up your key binds and video settings once, then use them for every instance you create with `kiri instance add` or `kiri run`:

```sh
kiri options save-default survival
```

To go back to Minecraft's own defaults:

```sh
kiri options clear-default
```

To copy settings into an instance that already exists, use a [config backup](Backups#config-backups).

## Mod configs

```sh
kiri config list survival
kiri config edit survival sodium-options.json
```

`config edit` opens the file in the editor from `$VISUAL` or `$EDITOR`. If neither is set, it uses `vi`, or Notepad on Windows.

## Logs and crash reports

```sh
# Print the newest log or crash report
kiri log view survival
kiri crash view survival

# Pick an older one
kiri log list survival
kiri log view survival 2026-12-20-1.log.gz

# Copy one out, for example to attach it to a bug report
kiri log export survival latest.log ./survival.log
```

Kiri unpacks compressed `.gz` logs when it shows them.

## Screenshots

```sh
kiri screenshot list survival
kiri screenshot view survival
kiri screenshot export survival 2026-12-20_21.15.03.png ~/Pictures
```

`screenshot view` opens the newest screenshot, or the one you name, in your image viewer. `export` takes a file or folder and never overwrites an existing file.

## The game folder

For anything else, open the game folder in your file manager:

```sh
kiri instance open survival
```

This also prints the path.
