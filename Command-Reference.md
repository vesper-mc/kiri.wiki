# Command Reference

Every command below works both directly (`kiri <command>`) and inside the interactive shell (`<command>`).

## Global flags

| Flag | Description |
| --- | --- |
| `-v`, `--verbose` | Increase log verbosity (repeatable) |
| `-vv` | Increase log verbosity by two levels |
| `-V`, `--version` | Print version and exit |

## Discovery

| Command | Description |
| --- | --- |
| `versions [release \| snapshot \| all]` | List available Minecraft versions (defaults to `release`) |
| `loaders <fabric \| forge \| quilt \| neoforge> [version]` | List available loader versions for a Minecraft version |

## Launching

| Command | Description |
| --- | --- |
| `run [version] [flags...]` | Launch a version, creating an instance named after it if none exists |
| `launch <instance> [flags...]` | Launch an existing instance |

### Launch flags

| Flag | Description |
| --- | --- |
| `--dry-run` | Print the full launch command instead of running it (redacts access token) |
| `--offline` | Launch using local files without network access |
| `--demo` | Launch in demo mode |
| `--no-demo` | Disable demo mode |
| `--resolution <width> <height>` | Set window size (positive integers) |
| `--resolution auto` | Use Minecraft's default window size |
| `--singleplayer <world>` | Load directly into a singleplayer world |
| `--multiplayer <address>` | Connect directly to a multiplayer server |
| `--realms <id>` | Join a Realm by ID |
| `--quick-play-path <path>` | Path for the Quick Play history JSON |

`--demo` and `--no-demo` are mutually exclusive. `--singleplayer`, `--multiplayer`, and `--realms` are mutually exclusive.

## Instances

| Command | Description |
| --- | --- |
| `instance [list]` | List instances |
| `instance add <name> [version [vanilla \| fabric \| forge \| quilt \| neoforge [loader-version]]]` | Create an instance (defaults to latest release / Vanilla when omitted) |
| `instance edit <instance>` | Show all settings of an instance |
| `instance edit <instance> <setting> <value>` | Update a setting (see below) |
| `instance migrate <instance> <version> [vanilla \| fabric \| forge \| quilt \| neoforge [loader-version]] [flags...]` | Migrate to another Minecraft version and/or loader |
| `instance duplicate <source> <name>` | Copy an instance, including settings, mods, and worlds |
| `instance export <instance> [output]` | Export an instance to a `.zip` archive (defaults to `<instance>.zip`) |
| `instance import <file> [name]` | Import an instance from a `.zip` archive |
| `instance remove <instance> [--yes]` | Remove an instance |
| `instance clear [--yes]` | Remove every instance |

### Instance edit settings

| Setting | Values |
| --- | --- |
| `version` | `<version>` |
| `loader` | `vanilla` or `<fabric \| forge \| quilt \| neoforge> [loader-version]` |
| `memory` | `<mib>` or `default` |
| `java` | `<path>` or `default` |
| `jvm-args` | `<args...>` (replaces existing) or `default` |
| `resolution` | `<width> <height>`, `auto`, or `default` |
| `demo` | `on`, `off`, or `default` |
| `quick-play` | `singleplayer <world>`, `multiplayer <address>`, `realms <id>`, or `default` |
| `quick-play-path` | `<path>` or `default` |
| `wrapper` | `<command...>` (replaces existing) or `default` |
| `env` | `<KEY=VALUE...>` (merges), `unset <key>`, or `default` (clears all) |

### Migrate flags

| Flag | Description |
| --- | --- |
| `--to <name>` | Duplicate and migrate into a new instance instead of modifying in place |
| `--dry-run` | Show the mod compatibility report without making changes |
| `--backup` | Back up all worlds and configs before migrating |
| `--remove-incompatible` | Remove incompatible mods instead of disabling them |

## Mods

| Command | Description |
| --- | --- |
| `mod search <query...>` | Search mods on Modrinth |
| `mod list <instance>` | List managed and unmanaged mods (shows `dependency` / `disabled` tags) |
| `mod install <instance> <mod> [version]` | Install a Modrinth mod by slug or ID (with dependencies) |
| `mod update <instance> [mod]` | Update all installed mods or a single mod |
| `mod enable <instance> <mod>` | Enable a disabled mod (slug, project ID, or jar filename) |
| `mod disable <instance> <mod>` | Disable an enabled mod (renames jar to `.disabled`) |
| `mod remove <instance> <mod>` | Remove a managed mod |

## Modpacks

| Command | Description |
| --- | --- |
| `modpack import <file> [name]` | Import a local `.mrpack` archive into a new instance |
| `modpack export <instance> [output]` | Export an instance as a `.mrpack` archive (defaults to `<instance>.mrpack`) |
| `modpack search <query...>` | Search modpacks on Modrinth |
| `modpack install <modpack> [name]` | Download and install a Modrinth modpack by slug or ID |

## Backups

| Command | Description |
| --- | --- |
| `backup world create <instance> <world> [name]` | Back up a world save |
| `backup world list <instance> [world]` | List world backups for an instance (optionally filtered by world) |
| `backup world restore <instance> <world> <backup> [--yes]` | Restore a world backup |
| `backup world remove <instance> <world> <backup> [--yes]` | Remove a world backup |
| `backup config [list]` | List shared config backups |
| `backup config create <instance> [name]` | Back up options and mod configs from an instance |
| `backup config restore <backup> <instance> [--yes]` | Restore a config backup into an instance |
| `backup config remove <backup> [--yes]` | Remove a config backup |

## Accounts and login

| Command | Description |
| --- | --- |
| `account [list]` | List saved accounts |
| `account add` | Sign in with a Microsoft account (device-code flow) |
| `account refresh [account]` | Refresh one or all saved Microsoft accounts |
| `account remove <account> [--yes]` | Remove a saved account |
| `account clear [--yes]` | Remove every saved account |
| `login` | Show the active account (or offline status) |
| `login <account>` | Switch active account |
| `login offline` | Log out and play offline |

## Shell and themes

| Command | Description |
| --- | --- |
| `theme` | Show the active theme |
| `theme list` | List bundled and custom themes (with color swatches in a TTY) |
| `theme <name>` | Switch and persist the active theme |
| `help [command]` | Show help overview or help for a specific command |
| `clear` | Clear the terminal screen |
| `exit` | Exit the interactive shell |
