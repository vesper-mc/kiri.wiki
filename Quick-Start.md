# Quick Start

Kiri works both as an **interactive shell** and as a **direct CLI** for scripts and one-liners.

## Interactive shell

Run `kiri` with no arguments:

```sh
kiri
```

Inside the shell you get live command suggestions, tab completion, inline history hints, and themed output. Type `help` for an overview, `help <command>` for details, or `exit` to quit.

### Shell shortcuts

| Key | Action |
| --- | --- |
| `Tab` | Complete or cycle through the suggestion menu |
| `Shift+Tab` | Previous item in suggestion menu |
| `Enter` | Accept selected completion (or run command if no menu is open) |
| `Esc` | Close suggestion menu |
| `Up` / `Down` | Browse history (or navigate suggestion menu) |
| `Right` | Accept full inline history hint (at end of line) |
| `Ctrl+Right` / `Alt+Right` | Accept first word of inline history hint (or jump word right) |
| `Left` / `Right` | Move cursor |
| `Ctrl+Left` / `Alt+Left` | Jump word left |
| `Home` / `Ctrl+A` | Jump to start of line |
| `End` / `Ctrl+E` | Jump to end of line |
| `Ctrl+W` / `Ctrl+Backspace` / `Alt+Backspace` | Delete word backward |
| `Ctrl+Delete` / `Alt+Delete` | Delete word forward |
| `Ctrl+U` | Clear to start of line |
| `Ctrl+K` | Clear to end of line |
| `Ctrl+L` | Clear screen |
| `Ctrl+C` | Cancel current input (or active sign-in / launch prompt) |
| `Ctrl+D` | Exit shell (when line is empty) or delete character forward |

## Direct commands

Launch a vanilla version right away (creates an instance named after the version if needed):

```sh
kiri run 1.21.4
```

Create a Fabric instance, install Sodium (with dependencies), and launch:

```sh
kiri instance add survival 1.21.4 fabric
kiri mod install survival sodium
kiri launch survival
```

Launch without touching the network:

```sh
kiri launch survival --offline
```

Inspect the exact Java command without starting Minecraft:

```sh
kiri launch survival --dry-run
```

Quickly jump into a world or server:

```sh
kiri launch survival --singleplayer "My World"
kiri launch survival --multiplayer play.example.com
```

Back up a world:

```sh
kiri backup world create survival "My World"
```

Sign in with Microsoft or stay offline:

```sh
kiri account add
kiri login offline
```

## Next steps

- [Instances and Migration](Instances-and-Migration) — edit JVM args, memory, Java, loaders, or migrate between versions.
- [Mods and Modpacks](Mods-and-Modpacks) — manage Modrinth mods and `.mrpack` packs.
- [Command Reference](Command-Reference) — every command and flag in one place.
