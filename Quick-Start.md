# Quick Start

Use Kiri as an **interactive shell**, or run **direct commands** from your terminal and scripts.

## Interactive shell

Run `kiri` with no arguments:

```sh
kiri
```

The shell suggests commands as you type, completes them with `Tab`, and hints at matching commands from your history. Type `help` for an overview, `help <command>` for details, or `exit` to quit.

### Shell shortcuts

| Key | Action |
| --- | --- |
| `Tab` | Complete, or move to the next item in the suggestion menu |
| `Shift+Tab` | Move to the previous item in the suggestion menu |
| `Enter` | Run the command, or accept the selected item if the menu is open |
| `Esc` | Close the suggestion menu |
| `Up` / `Down` | Browse history, or move through the suggestion menu |
| `Left` / `Right` | Move the cursor, or move through the suggestion menu |
| `Right` (at end of line) | Accept the whole history hint |
| `Ctrl+Right` / `Alt+Right` | Jump one word right, or accept the first word of the history hint at the end of the line |
| `Ctrl+Left` / `Alt+Left` | Jump one word left |
| `Home` / `Ctrl+A` | Jump to the start of the line |
| `End` / `Ctrl+E` | Jump to the end of the line |
| `Ctrl+W` / `Ctrl+Backspace` / `Alt+Backspace` | Delete the previous word |
| `Ctrl+Delete` / `Alt+Delete` | Delete the next word |
| `Ctrl+U` | Delete to the start of the line |
| `Ctrl+K` | Delete to the end of the line |
| `Ctrl+L` | Clear the screen |
| `Ctrl+C` | Discard the current line, or cancel the running command (this also stops a running game) |
| `Ctrl+D` | Exit the shell if the line is empty, otherwise delete the next character |

## Direct commands

Launch a Minecraft version right away. Kiri creates a vanilla instance named after the version if there isn't one yet:

```sh
kiri run 1.21.4
```

Create a Fabric instance, install Sodium and its dependencies, and launch it:

```sh
kiri instance add survival 1.21.4 fabric
kiri mod install survival sodium
kiri launch survival
```

Launch without touching the network:

```sh
kiri launch survival --offline
```

Print the full Java command without starting Minecraft:

```sh
kiri launch survival --dry-run
```

Jump straight into a world or server:

```sh
kiri launch survival --singleplayer "My World"
kiri launch survival --multiplayer play.example.com
```

Back up a world:

```sh
kiri backup world create survival "My World"
```

Sign in with Microsoft:

```sh
kiri account add
kiri login <account>
```

Bring over an instance from another launcher (without a name, this lists what Kiri found):

```sh
kiri instance import-from prism
kiri instance import-from prism "My Pack"
```

Put names that contain spaces in quotes. Tab completion in the shell does this for you.

## Next steps

- [Instances and Migration](Instances-and-Migration) — change memory, Java, and loaders, or move to another Minecraft version.
- [Mods and Modpacks](Mods-and-Modpacks) — install mods, resource packs, shaders, datapacks, and modpacks.
- [Worlds and Game Files](Worlds-and-Game-Files) — manage worlds, servers, options, logs, and screenshots.
- [Command Reference](Command-Reference) — every command and flag in one place.
