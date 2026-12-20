# Troubleshooting

## Inspect what Kiri is doing

Increase verbosity with `-v` or `-vv`:

```sh
kiri -vv launch survival
```

Preview the exact Java command, JVM arguments, environment, and classpath without starting the game (access tokens are redacted):

```sh
kiri launch survival --dry-run
```

## Network errors or playing offline

Launch using only already-downloaded files:

```sh
kiri launch survival --offline
```

If an account refresh fails due to a network error during a normal launch, Kiri falls back to an offline session for that account name automatically.

## Wrong or missing Java version

Override the Java executable for a single instance:

```sh
kiri instance edit survival java /path/to/bin/java
```

Switch back to Mojang's managed runtime:

```sh
kiri instance edit survival java default
```

## Mod installation fails on a Vanilla instance

Modrinth mods require a loader (`fabric`, `forge`, `quilt`, or `neoforge`). Switch loaders in place (keeping your worlds):

```sh
kiri instance edit my-instance loader fabric
```

## Custom theme fails to load or looks wrong

- Check that the file is valid JSON in `<data_dir>/themes/` and does not start with `_` or `.`.
- Compare keys against `<data_dir>/themes/_example.json` (see [Themes](Themes)).
- Fall back to the default theme with `kiri theme default`.

## Resetting global config

If `config.json` fails to parse or contains an invalid `defaultUsername` (must be 1–16 ASCII alphanumeric or `_` characters), fix or remove `<data_dir>/config.json`.

## Reporting bugs

Open an issue at [vesper-mc/kiri/issues](https://github.com/vesper-mc/kiri/issues) and include:

- `kiri --version`
- Operating system and architecture
- The command you ran and output with `-vv` (or `--dry-run` for launch issues)
