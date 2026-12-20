# Accounts and Offline Mode

Kiri supports Microsoft account sign-in via the OAuth device-code flow as well as full offline play.

## Microsoft accounts

Add a Microsoft account:

```sh
kiri account add
```

Kiri prints a verification URL and short code in stderr and waits for you to complete sign-in in your browser. Press `Ctrl+C` to cancel.

### Custom client ID

To use your own Microsoft/Azure application client ID instead of the default one, set `KIRI_MICROSOFT_CLIENT_ID`:

```sh
KIRI_MICROSOFT_CLIENT_ID=your-client-id kiri account add
```

### Manage saved accounts

```sh
# List saved accounts
kiri account list

# Refresh saved Microsoft login(s) (all Microsoft accounts when omitted)
kiri account refresh
kiri account refresh Steve

# Remove one account (also logs out if it was active)
kiri account remove Steve --yes

# Remove every saved account
kiri account clear --yes
```

## Switching accounts and offline mode

```sh
# Show current login state
kiri login

# Switch to a saved account
kiri login Steve

# Log out and play offline
kiri login offline
```

When playing offline without an active account, Kiri uses `defaultUsername` from `config.json` (defaults to `Player`). See [Configuration and Files](Configuration-and-Files).

## `--offline` and `--dry-run` behavior

- `kiri launch <instance> --offline` returns an offline session for the active account's username (or `defaultUsername` / `Player`) and avoids hitting the network.
- `kiri launch <instance> --dry-run` skips token refresh and prints `<hidden>` in place of the access token.
- If a saved account fails to refresh due to a network/HTTP error during a normal launch, Kiri logs a warning and falls back to an offline session for that username.

> **Early release note:** Microsoft sign-in uses the documented device-code flow, and live production sign-in testing is still ongoing in `v0.1.0`. If you hit an issue, please report it in the [issue tracker](https://github.com/vesper-mc/kiri/issues).
