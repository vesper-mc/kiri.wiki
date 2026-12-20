# Mods and Modpacks

Kiri integrates directly with Modrinth for searching, installing, updating, enabling/disabling, and removing mods, as well as importing and exporting `.mrpack` modpacks.

> Mods require a modded instance (Fabric, Forge, Quilt, or NeoForge). Installing Modrinth mods into a Vanilla instance is rejected.

## Managing mods

### Search

```sh
kiri mod search sodium
kiri mod search performance lighting
```

Returns up to 20 matches with slug, title, download count, and description.

### Install

```sh
kiri mod install survival sodium
```

Pass an optional version ID or version number to pin a release:

```sh
kiri mod install survival sodium mc1.21.4-0.6.5-fabric
```

Required dependencies are installed automatically and tracked in the instance's `mods.json`.

### List

```sh
kiri mod list survival
```

Shows both **managed** mods (installed through Kiri) and **unmanaged** jars (dropped manually into `.minecraft/mods/`), along with `dependency` and `disabled` tags.

### Update

Update every installed mod or a single mod:

```sh
kiri mod update survival
kiri mod update survival sodium
```

Mods without a compatible newer version are skipped and reported.

### Enable and disable

Toggle any managed or unmanaged mod by slug, project ID, or jar filename without deleting it:

```sh
kiri mod disable survival sodium
kiri mod enable survival sodium
```

Disabling renames the jar to append `.disabled`; enabling removes the suffix.

### Remove

```sh
kiri mod remove survival sodium
```

## Managing modpacks (`.mrpack`)

### Search Modrinth modpacks

```sh
kiri modpack search fabulously optimized
```

### Install directly from Modrinth

```sh
kiri modpack install fabulously-optimized
kiri modpack install fabulously-optimized fo-instance
```

Kiri downloads the archive, installs the matching Minecraft version and mod loader automatically, creates the instance, and fetches all modpack files and overrides.

### Import a local `.mrpack`

```sh
kiri modpack import ./pack.mrpack
kiri modpack import ./pack.mrpack my-pack
```

If no instance name is provided, Kiri sanitizes the pack's name from `modrinth.index.json`. If the import fails, the partially created instance is cleaned up automatically.

### Export an instance as `.mrpack`

```sh
kiri modpack export survival
kiri modpack export survival ./survival.mrpack
```

If no output path is specified, Kiri writes `<instance>.mrpack`.
