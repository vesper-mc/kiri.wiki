# Mods and Modpacks

Kiri installs mods, resource packs, shaders, datapacks, and modpacks from [Modrinth](https://modrinth.com) or from files on your computer.

## Mods

Mods need an instance with a loader (Fabric, Forge, Quilt, or NeoForge). To add one to a vanilla instance, run `kiri instance edit <instance> loader <loader>`.

### Search and install

```sh
kiri mod search sodium
kiri mod install survival sodium
```

Search shows up to 20 results with their slug, title, downloads, and description. Pass the slug or the project ID to `install`.

Kiri picks the newest release that fits the instance's Minecraft version and loader, and falls back to a beta or alpha if there is no release. It also installs required dependencies. To choose a version yourself, add its version number or ID:

```sh
kiri mod install survival sodium mc1.21.4-0.6.5-fabric
```

### Add local files

```sh
kiri mod add survival ./my-mod.jar
kiri mod add survival ./first.jar ./second.jar
```

Kiri looks each file up on Modrinth. If it's known there, it gets updates like any other mod. If not, it's added as a `local` file, which Kiri can't update. `mod add` doesn't install dependencies.

### List

```sh
kiri mod list survival
```

The list shows each mod's slug, version, and filename, and marks these:

- `dependency` — installed because another mod needs it
- `disabled` — turned off
- `local` — added from a file that Modrinth doesn't know
- `unmanaged` — found in the `mods` folder but not installed by Kiri

### Update

```sh
kiri mod update survival
kiri mod update survival sodium
```

Kiri skips local files and mods without a version for the instance, and tells you which. Unmanaged mods are never updated. To manage one, pass its file to `kiri mod add`.

### Disable, enable, and remove

```sh
kiri mod disable survival sodium
kiri mod enable survival sodium
kiri mod remove survival sodium
```

These work for every mod, including unmanaged ones. Use the slug, project ID, or filename. A disabled mod stays in the `mods` folder with `.disabled` added to its filename, and stays disabled when you update it.

## Resource packs and shaders

`resourcepack` and `shader` have the same commands as `mod`, and also work with vanilla instances:

```sh
kiri resourcepack search faithful
kiri resourcepack install survival faithful-32x
kiri resourcepack add survival ./my-pack.zip

kiri shader install survival complementary-reimagined
kiri shader update survival
```

Kiri puts the files in place, but you still select the pack or shader in the game. Shaders also need a mod that can load them, such as Iris.

## Datapacks

Datapacks belong to a world, so give the world after the instance:

```sh
kiri datapack search terralith
kiri datapack install survival "My World" terralith
kiri datapack list survival "My World"
kiri datapack remove survival "My World" terralith
```

`add`, `update`, `enable`, and `disable` take the world in the same place.

## Free up disk space

Kiri stores each downloaded mod and pack once and shares it between instances. Files stay on disk after you remove them from an instance. To delete those that no instance uses:

```sh
kiri clean
```

## Modpacks

### Install from Modrinth

```sh
kiri modpack search fabulously optimized
kiri modpack install fabulously-optimized
kiri modpack install fabulously-optimized fo-instance
```

Kiri creates a new instance with the right Minecraft version and loader, then downloads the modpack's files.

### Import a `.mrpack` file

```sh
kiri modpack import ./pack.mrpack
kiri modpack import ./pack.mrpack my-pack
```

Without a name, the instance is named after the modpack. If the import fails, Kiri removes the unfinished instance.

Mods from a modpack are unmanaged, so `kiri mod update` doesn't change them.

### Export a `.mrpack` file

```sh
kiri modpack export survival
kiri modpack export survival ./survival.mrpack
```

Mods from Modrinth are saved as download links. Everything else, such as configs, packs, and local, unmanaged, or disabled mods, is copied into the file. Worlds, logs, crash reports, and screenshots are left out.

To move a complete instance including its worlds, use [`instance export`](Instances-and-Migration#exporting-and-importing) instead.
