# Troubleshooting

## See what Kiri is doing

Add `-v` for debug messages, or `-vv` for everything:

```sh
kiri -vv launch survival
```

Print the full Java command without starting the game. The access token is hidden:

```sh
kiri launch survival --dry-run
```

## The game crashes or doesn't start

Read the newest crash report or log:

```sh
kiri crash view survival
kiri log view survival
```

If a mod might be the cause, disable it and try again:

```sh
kiri mod disable survival <mod>
```

## Network errors or playing offline

Launch from files that are already downloaded:

```sh
kiri launch survival --offline
```

If Kiri says something is not installed locally, launch once without `--offline` to download it.

## The game starts offline although I added an account

Adding an account doesn't switch to it. Check which account is active, then switch:

```sh
kiri login
kiri login <account>
```

Kiri also starts the game offline, with a warning, when it can't reach the sign-in servers.

## Wrong or missing Java version

Choose the Java binary for an instance:

```sh
kiri instance edit survival java /path/to/bin/java
```

Go back to the Mojang runtime that Kiri manages:

```sh
kiri instance edit survival java default
```

## Mods can't be installed in a vanilla instance

Mods need a loader (`fabric`, `forge`, `quilt`, or `neoforge`). Add one, which keeps your worlds:

```sh
kiri instance edit survival loader fabric
```

## A mod isn't updated

`kiri mod update` skips mods that Kiri didn't install, such as those from a modpack or another launcher. `kiri mod list` marks them as `unmanaged`. Pass the file to `kiri mod add` to manage it. See [Mods and Modpacks](Mods-and-Modpacks#update).

## A world backup can't be found

World backups are filed under the world's folder name, not its in-game name. Look up the folder name, then use it:

```sh
kiri world list survival
kiri backup world list survival <folder>
```

If you removed the instance, see [Backups of removed instances](Backups#backups-of-removed-instances).

## "cannot read instance"

The `instance.json` of that instance is damaged. Your other instances keep working. The message shows the folder name in `<data_dir>/instances/` and the reason. The worlds are still in that folder, under `.minecraft/saves/`, and you can add them to another instance with `kiri world import`.

## A custom theme doesn't load or looks wrong

- Check that the file is valid JSON, is in `<data_dir>/themes/`, and doesn't start with `_` or `.`.
- Compare its fields with `_example.json` in the same folder. See [Themes](Themes).
- Go back to the default theme with `kiri theme default`.

## "could not load config.json"

Kiri doesn't start if `config.json` isn't valid JSON or its `defaultUsername` isn't allowed. Fix the file, or delete it to use the defaults. See [Configuration and Files](Configuration-and-Files#configjson).

## Reporting bugs

Open an issue at [vesper-mc/kiri/issues](https://github.com/vesper-mc/kiri/issues) and include:

- `kiri --version`
- Your operating system and architecture
- The command you ran and its output with `-v`
- For crashes, the output of `kiri crash view <instance>` or `kiri log view <instance>`
