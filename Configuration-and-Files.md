# Configuration and Files

## Data directory

Kiri keeps everything in one directory:

- **Linux:** `~/.local/share/kiri/` (or `$XDG_DATA_HOME/kiri/`)
- **macOS:** `~/Library/Application Support/kiri/`
- **Windows:** `%APPDATA%\kiri\data\`

To use another directory, set the `KIRI_DATA_DIR` environment variable or `dataDir` in [`config.json`](#configjson).

## Directory layout

```text
<data_dir>/
├── config.json          # Optional settings
├── options.txt          # Optional game options for new instances
├── theme.json           # Active theme
├── history              # Shell history
├── .accounts            # Saved accounts (encrypted)
├── login.json           # Active account
├── cache/               # Cached manifests and temporary downloads
├── themes/              # Custom themes and _example.json
├── versions/            # Minecraft versions
├── loaders/             # Mod loader profiles and installers
├── libraries/           # Libraries for Minecraft and mod loaders
├── assets/              # Sounds, textures, and other assets
├── runtimes/            # Mojang Java runtimes
├── store/               # Downloaded mods and packs, shared by all instances
├── backups/
│   ├── worlds/          # World backups, by instance ID
│   └── configs/         # Config backups
└── instances/
    └── <id>/
        ├── instance.json        # Name, version, loader, and settings
        ├── mods.json            # Mods installed by Kiri
        ├── resourcepacks.json   # Resource packs installed by Kiri
        ├── shaderpacks.json     # Shaders installed by Kiri
        └── .minecraft/          # Game directory
```

Instance folders are named after a random ID, not the instance. Instances created with `v0.1.0` keep their old folder names. To find the folder of an instance, run `kiri instance open <instance>`.

Where the file system allows it, mods and packs in an instance are hard links to files in `store/`. Replace these files instead of editing them in place, or the change also affects other instances. To delete stored files that no instance uses, run `kiri clean`.

## `config.json`

Create `config.json` in the data directory to change Kiri's defaults. Every field is optional:

```json
{
  "defaultUsername": "Player",
  "defaultMemoryMib": 4096,
  "dataDir": "/path/to/data"
}
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `defaultUsername` | string | `"Player"` | Name for offline play without an account: 1–16 letters (A–Z), digits, or `_` |
| `defaultMemoryMib` | integer | unset | Maximum memory in MiB for instances without their own `memory` setting |
| `dataDir` | string | unset | Another directory to keep Kiri's data in |

Kiri reads `config.json` from the default data directory, or from `KIRI_DATA_DIR` if it's set. If that file contains `dataDir`, everything else is stored there.

## Environment variables

| Variable | Description |
| --- | --- |
| `KIRI_DATA_DIR` | Use another data directory |
| `KIRI_MICROSOFT_CLIENT_ID` | Use your own client ID for `kiri account add` |
| `VISUAL`, `EDITOR` | Editor for `kiri config edit`; `VISUAL` wins if both are set |
| `JAVA_HOME`, `PATH` | Searched for Java when Mojang's runtime isn't available |
| `RUST_LOG` | Log filter for debugging; overrides `-v` |
| `COLUMNS` | Width of the progress bar if Kiri can't detect the terminal size |
