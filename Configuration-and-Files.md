# Configuration and Files

## Data directory

By default, Kiri uses the OS standard data directory:

- **Linux:** `~/.local/share/kiri/` (or `$XDG_DATA_HOME/kiri/`)
- **macOS:** `~/Library/Application Support/kiri/`
- **Windows:** `%APPDATA%\kiri\`

Override it with the `KIRI_DATA_DIR` environment variable.

## Directory layout

```text
<data_dir>/
├── config.json          # Optional global config
├── theme.json           # Active CLI theme
├── history              # Interactive shell history
├── .accounts            # Saved accounts (encrypted)
├── login.json           # Currently selected account
├── cache/               # Cached manifests and temporary downloads
├── themes/              # Custom JSON themes (+ auto-generated _example.json)
├── versions/            # Shared vanilla version jars, JSON, and natives
├── libraries/           # Shared Maven libraries (vanilla & loaders)
├── assets/              # Shared asset indexes, objects, and virtual legacy assets
├── runtimes/            # Shared Mojang Java runtimes
├── backups/
│   ├── worlds/          # Per-instance world backups
│   └── configs/         # Shared config backups
└── instances/
    └── <name>/
        ├── instance.json
        ├── mods.json
        └── .minecraft/
            ├── mods/
            ├── saves/
            └── resources/
```

## `config.json`

`config.json` is optional. All fields use `camelCase`:

```json
{
  "defaultUsername": "Player",
  "defaultMemoryMib": 4096,
  "dataDir": "/path/to/data"
}
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `defaultUsername` | string | `"Player"` | Offline username used when not logged into an account (1–16 ASCII alphanumeric or `_` characters) |
| `defaultMemoryMib` | integer | unset | Default max heap size in MiB |
| `dataDir` | string | OS default | Configured data directory path |

## Environment variables

| Variable | Description |
| --- | --- |
| `KIRI_DATA_DIR` | Override the root data directory |
| `KIRI_MICROSOFT_CLIENT_ID` | Override the OAuth client ID used by `kiri account add` |
| `JAVA_HOME` | Inspected when discovering local Java installations |
| `PATH` | Inspected when discovering local Java installations |
| `COLUMNS` | Terminal width hint for the download progress bar (default `80`) |
