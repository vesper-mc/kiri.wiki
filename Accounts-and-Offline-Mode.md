# Accounts and Offline Mode

Sign in with a Microsoft account, or play offline without one.

## Microsoft accounts

Add an account, then switch to it:

```sh
kiri account add
kiri login Steve
```

`account add` prints a link and a short code. Open the link in your browser and sign in while Kiri waits, or press `Ctrl+C` to cancel. Adding an account doesn't switch to it, so run `kiri login <account>` afterwards.

Kiri stores accounts encrypted, with a key tied to your computer. If you move your Kiri data to another computer, sign in again there.

### Custom client ID

To sign in through your own Microsoft (Entra) application, set `KIRI_MICROSOFT_CLIENT_ID`:

```sh
KIRI_MICROSOFT_CLIENT_ID=your-client-id kiri account add
```

### Manage saved accounts

```sh
# List saved accounts
kiri account list

# Refresh all Microsoft accounts, or one
kiri account refresh
kiri account refresh Steve

# Remove one account
kiri account remove Steve

# Remove every account (asks first)
kiri account clear
```

You rarely need `refresh`, because Kiri refreshes the active account when you launch. Removing the active account logs you out.

## Switching accounts and offline mode

```sh
# Show the active account
kiri login

# Switch to a saved account
kiri login Steve

# Log out and play offline
kiri login offline
```

Without an active account, you play as `Player`. To use another name, set `defaultUsername` in [`config.json`](Configuration-and-Files#configjson).

## How launching uses your account

- **Normal launch:** Kiri refreshes the account if needed. If the sign-in servers can't be reached, it shows a warning and starts the game offline with the same name.
- **`--offline`:** Kiri uses the active account's name but doesn't touch the network. The game files must already be downloaded, so launch once without the flag first.
- **`--dry-run`:** Kiri doesn't refresh the account, and prints `<hidden>` instead of the access token.

> **Early release:** Microsoft sign-in is still being tested in `v0.1.1`. If it doesn't work for you, please report it in the [issue tracker](https://github.com/vesper-mc/kiri/issues).
