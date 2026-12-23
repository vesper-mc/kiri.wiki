# Installation

Download a prebuilt binary for Linux or Windows, or build Kiri from source with Cargo.

> **Early release:** Kiri `v0.1.1` is tested on Linux. Windows and macOS support is experimental.

## Prebuilt binaries

Download the archive for your platform from the [Releases](https://github.com/vesper-mc/kiri/releases) page:

| Platform | Archive |
| --- | --- |
| Linux (x86_64) | `kiri-v0.1.1-x86_64-unknown-linux-gnu.tar.gz` |
| Windows (x86_64) | `kiri-v0.1.1-x86_64-pc-windows-msvc.zip` |

Releases after `v0.1.0` have no macOS binaries. On macOS, [build from source](#build-from-source).

### Verify the checksum

Each archive has a matching `.sha256` file. Download it to the same folder.

Linux:

```sh
sha256sum -c kiri-v0.1.1-x86_64-unknown-linux-gnu.tar.gz.sha256
```

Windows (PowerShell) — compare the printed hash with the one in the `.sha256` file:

```powershell
Get-FileHash kiri-v0.1.1-x86_64-pc-windows-msvc.zip -Algorithm SHA256
```

### Install the binary

Extract the archive and move `kiri` (`kiri.exe` on Windows) to a directory on your `PATH`.

## Build from source

Requires [Rust](https://rustup.rs/) **1.100 or newer**.

```sh
git clone https://github.com/vesper-mc/kiri.git
cd kiri
cargo install --path crates/cli
```

Cargo installs `kiri` into:

- **Linux / macOS:** `~/.cargo/bin`
- **Windows:** `%USERPROFILE%\.cargo\bin`

Make sure that directory is on your `PATH`.

## Check the installation

```sh
kiri --version
```

## Upgrading from v0.1.0

Replace the binary, or pull the latest source and run `cargo install --path crates/cli` again. Existing instances keep working under their current names.

## Java

You don't need to install Java. Kiri downloads the Mojang runtime that each Minecraft version needs. If Mojang has no runtime for your platform, Kiri looks for a system Java in `JAVA_HOME` and `PATH`.

To choose the Java binary for an instance yourself, run `kiri instance edit <instance> java <path>`. See [Instances and Migration](Instances-and-Migration#configuring-an-instance).
