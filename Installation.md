# Installation

Kiri is distributed as prebuilt release archives for Linux, macOS, and Windows, or you can build it from source with Cargo.

> **Early release:** Kiri `v0.1.0` is tested on Linux. macOS and Windows support is experimental.

## Prebuilt binaries

Download the archive for your platform from the [Releases](https://github.com/vesper-mc/kiri/releases) page:

| Platform | Target | Archive |
| --- | --- | --- |
| Linux (x86_64) | `x86_64-unknown-linux-gnu` | `.tar.gz` |
| Windows (x86_64) | `x86_64-pc-windows-msvc` | `.zip` |
| macOS (Intel) | `x86_64-apple-darwin` | `.tar.gz` |
| macOS (Apple Silicon) | `aarch64-apple-darwin` | `.tar.gz` |

Each archive ships with a matching `.sha256` checksum file.

### Verify checksum

Linux:

```sh
sha256sum -c kiri-v0.1.0-x86_64-unknown-linux-gnu.tar.gz.sha256
```

macOS:

```sh
shasum -a 256 -c kiri-v0.1.0-aarch64-apple-darwin.tar.gz.sha256
```

Windows (PowerShell):

```powershell
Get-FileHash kiri-v0.1.0-x86_64-pc-windows-msvc.zip -Algorithm SHA256
```

Extract the archive and place the `kiri` (or `kiri.exe`) binary in a directory on your `PATH`.

## Build from source

Requires [Rust](https://rustup.rs/) **1.100+**.

```sh
git clone https://github.com/vesper-mc/kiri.git
cd kiri
cargo install --path crates/cli
```

Cargo installs `kiri` into:

- **Linux / macOS:** `~/.cargo/bin`
- **Windows:** `%USERPROFILE%\.cargo\bin`

Ensure that directory is on your `PATH`.

## Verify

```sh
kiri --version
```

## Java requirement

Kiri downloads and manages Mojang's required Java runtimes automatically when launching Minecraft. To use your own Java binary for a specific instance, set it with `kiri instance edit <instance> java <path>`. See [Instances and Migration](Instances-and-Migration).
