# Command Reference

Every command works both directly (`kiri <command>`) and inside the interactive shell (`<command>`).

In the tables below, `<value>` is required, `[value]` is optional, and `...` means you can give more than one. Put values that contain spaces in quotes. Instance names ignore upper and lower case.

Add `--help` or `-h` to any command to see its usage, or run `kiri help <command>`.

## Global flags

These flags work with direct commands, not inside the shell.

| Flag | Description |
| --- | --- |
| `-v`, `--verbose` | Show debug messages; repeat it for more detail |
| `-vv` | Same as passing `-v` twice |
| `-V`, `--version` | Print the version and exit |

## Discovery

| Command | Description |
| --- | --- |
| `versions [release \| snapshot \| all]` | List Minecraft versions (`release` by default) |
| `loaders <fabric \| forge \| quilt \| neoforge> <version>` | List loader versions for a Minecraft version |

## Launching

| Command | Description |
| --- | --- |
| `run <version> [flags...]` | Launch a version, creating a vanilla instance named after it if there is none |
| `launch <instance> [flags...]` | Launch an existing instance |

`run`, `loaders`, and `instance add` need a Minecraft version. Without one, they stop and list the latest versions.

### Launch flags

Launch flags override the instance's settings for one launch.

| Flag | Description |
| --- | --- |
| `--dry-run` | Print the full launch command instead of running it, with the access token hidden |
| `--offline` | Launch from local files without network access |
| `--demo` | Launch in demo mode |
| `--no-demo` | Turn demo mode off |
| `--resolution <width> <height>` | Set the window size |
| `--resolution auto` | Use Minecraft's default window size |
| `--singleplayer <world>` | Load straight into a world, given by its folder name |
| `--multiplayer <address>` | Connect straight to a server |
| `--realms <id>` | Join a Realm by ID |
| `--quick-play-path <path>` | Where Minecraft writes its Quick Play history (JSON) |

Use only one of `--singleplayer`, `--multiplayer`, and `--realms`, and only one of `--demo` and `--no-demo`.

## Instances

| Command | Description |
| --- | --- |
| `instance [list]` | List instances |
| `instance add <name> <version> [fabric \| forge \| quilt \| neoforge [loader-version]]` | Create an instance (vanilla if you leave out the loader) |
| `instance edit <instance>` | Show the settings of an instance |
| `instance edit <instance> <setting> <value>` | Change a setting (see below) |
| `instance migrate <instance> <version> [vanilla \| fabric \| forge \| quilt \| neoforge [loader-version]] [flags...]` | Move an instance and its mods to another Minecraft version or loader |
| `instance duplicate <source> <name>` | Copy an instance with its settings, mods, and worlds |
| `instance export <instance> [output]` | Export an instance to a zip file (`<instance>.zip` by default) |
| `instance import <file> [name]` | Import an instance from a zip file |
| `instance import-from <official \| prism>` | List the instances found in another launcher |
| `instance import-from <official \| prism> <instance> [name]` | Copy an instance from another launcher |
| `instance open <instance>` | Print the game directory and open it in the file manager |
| `instance remove <instance> [--yes]` | Remove an instance, including its worlds; world backups are kept |
| `instance clear [--yes]` | Remove every instance |

### Instance settings

| Setting | Values |
| --- | --- |
| `name` | `<name>` |
| `description` | `<text...>` or `default` (removes it) |
| `version` | `<version>` |
| `loader` | `vanilla` or `<fabric \| forge \| quilt \| neoforge> [loader-version]` |
| `memory` | `<mib>` or `default` |
| `java` | `<path>` or `default` |
| `jvm-args` | `<args...>` (replaces the current ones) or `default` |
| `resolution` | `<width> <height>`, `auto`, or `default` |
| `demo` | `on`, `off`, or `default` |
| `quick-play` | `singleplayer <world>`, `multiplayer <address>`, `realms <id>`, or `default` |
| `quick-play-path` | `<path>` or `default` |
| `wrapper` | `<command...>` (replaces the current one) or `default` |
| `env` | `<KEY=VALUE...>` (added to the current ones), `unset <key>`, or `default` (removes all) |

### Migrate flags

| Flag | Description |
| --- | --- |
| `--dry-run` | Show what would happen to your mods without changing anything |
| `--backup` | Back up all worlds and the config before migrating |
| `--to <name>` | Migrate a copy and leave the original unchanged |
| `--remove-incompatible` | Remove incompatible mods instead of disabling them |

## Mods and packs

`mod`, `resourcepack`, and `shader` share the same commands:

| Command | Description |
| --- | --- |
| `mod search <query...>` | Search Modrinth |
| `mod list <instance>` | List what is installed |
| `mod install <instance> <project> [version]` | Install a Modrinth project by slug or ID; mods bring their required dependencies |
| `mod add <instance> <file...>` | Add files from your computer (`.jar` for mods, `.zip` for packs) |
| `mod update <instance> [project]` | Update everything, or one project |
| `mod enable <instance> <target>` | Enable a disabled mod or pack |
| `mod disable <instance> <target>` | Disable a mod or pack without removing it |
| `mod remove <instance> <target>` | Remove a mod or pack |

A `<target>` is a slug, project ID, or filename.

`datapack` works the same way, but datapacks belong to a world, so every command except `search` takes the world after the instance:

```sh
kiri datapack install <instance> <world> <project> [version]
```

| Command | Description |
| --- | --- |
| `clean` | Delete downloaded mod and pack files that no instance uses |

## Modpacks

| Command | Description |
| --- | --- |
| `modpack search <query...>` | Search modpacks on Modrinth |
| `modpack install <modpack> [name]` | Install a Modrinth modpack by slug or ID into a new instance |
| `modpack import <file> [name]` | Import a local `.mrpack` file into a new instance |
| `modpack export <instance> [output]` | Export an instance as a `.mrpack` file (`<instance>.mrpack` by default) |

## Worlds

| Command | Description |
| --- | --- |
| `world list <instance>` | List worlds by folder name and in-game name |
| `world import <instance> <source> [name]` | Add a world from a zip file or folder |
| `world export <instance> <world> [output]` | Save a world as a zip file (`<world>.zip` by default) |
| `world copy <instance> <world> <target> [name]` | Copy a world to another instance, or within the same one |
| `world rename <instance> <world> <name>` | Change a world's in-game name |
| `world remove <instance> <world> [--yes]` | Delete a world; its backups are kept |

## Servers, options, and configs

| Command | Description |
| --- | --- |
| `server list <instance>` | List the servers in the multiplayer menu |
| `server add <instance> <name> <address>` | Add a server (`host` or `host:port`) |
| `server remove <instance> <name>` | Remove a server |
| `options list <instance> [key]` | Show all game options, or one |
| `options set <instance> <key> <value>` | Change a game option |
| `options save-default <instance>` | Start new instances with this instance's options |
| `options clear-default` | Start new instances with Minecraft's own defaults again |
| `config list <instance>` | List the mod config files |
| `config edit <instance> <file>` | Open a mod config file in your editor |

## Logs, crash reports, and screenshots

`log`, `crash`, and `screenshot` share the same commands:

| Command | Description |
| --- | --- |
| `log list <instance>` | List files, newest first |
| `log view <instance> [file]` | Show the newest file, or the one you name |
| `log export <instance> <file> [output]` | Copy a file out of the instance |

`log view` and `crash view` print to the terminal. `screenshot view` opens your image viewer.

## Backups

| Command | Description |
| --- | --- |
| `backup world create <instance> <world> [name]` | Back up a world |
| `backup world list <instance> [world]` | List the world backups of an instance, or of one world |
| `backup world restore <instance> <world> <backup> [--yes]` | Restore a world backup |
| `backup world remove <instance> <world> <backup> [--yes]` | Remove a world backup |
| `backup world removed` | List world backups left by removed instances |
| `backup world adopt <removed> <instance>` | Move the world backups of a removed instance to another instance |
| `backup config [list]` | List config backups |
| `backup config create <instance> [name]` | Back up the options and mod configs of an instance |
| `backup config restore <backup> <instance> [--yes]` | Restore a config backup into an instance |
| `backup config remove <backup> [--yes]` | Remove a config backup |

## Accounts and login

| Command | Description |
| --- | --- |
| `account [list]` | List saved accounts |
| `account add` | Sign in with a Microsoft account and save it |
| `account refresh [account]` | Refresh one Microsoft account, or all of them |
| `account remove <account>` | Remove a saved account |
| `account clear [--yes]` | Remove every saved account |
| `login` | Show the active account |
| `login <account>` | Switch to a saved account |
| `login offline` | Log out and play offline |

## Themes and shell

| Command | Description |
| --- | --- |
| `theme` | Show the active theme |
| `theme list` | List built-in and custom themes |
| `theme <name>` | Switch to a theme and remember it |
| `help [command]` | Show all commands, or the help of one |
| `clear` | Clear the screen |
| `exit` | Leave the shell |

## Confirmations

Commands that take `--yes` (or `-y`) ask before they delete or overwrite something. In scripts, where nobody can answer, pass `--yes` or the command stops with an error.

## Aliases

| Command | Aliases |
| --- | --- |
| `versions` | `ver` |
| `run` | `r` |
| `launch` | `play` |
| `instance` | `inst`, `i` |
| `world` | `worlds` |
| `backup` | `bak` |
| `mod` | `mods`, `m` |
| `resourcepack` | `resourcepacks`, `rp` |
| `shader` | `shaders`, `shaderpack` |
| `datapack` | `datapacks`, `dp` |
| `modpack` | `pack`, `mp` |
| `server` | `servers` |
| `options` | `option`, `opt` |
| `config` | `configs` |
| `log` | `logs` |
| `crash` | `crashes` |
| `screenshot` | `screenshots` |
| `account` | `acc` |
| `help` | `?` |
| `clear` | `cls` |
| `exit` | `quit`, `q` |

Most subcommands have short forms too, such as `ls` for `list` and `rm` for `remove`. The `--help` page of a command lists them.
