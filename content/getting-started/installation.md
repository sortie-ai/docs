---
title: Installation
description: Install Sortie on macOS, Linux, or Windows. Supports install script, Homebrew, Go install, Docker, and manual binary downloads.
author: Sortie AI
date: 2026-03-26
weight: 10
---
Install Sortie with any of the methods below, then [verify the installation](#verify-the-installation).

## Upgrade an existing installation

{{< callout type="warning" >}}
Before you run an upgrade command, stop every running Sortie, including services and `sortie --once` jobs, and [copy the database](/guides/turn-on-sign-in/#copy-the-database). Once a newer release has opened the database, an older one can refuse to start on it, and the copy is your way back.
{{< /callout >}}

Then upgrade the way you installed, and start Sortie again. Check the [changelog](/changelog/) for anything the release removes, because a workflow that still names it can fail at start. Sign-in stays off on an upgraded installation until you turn it on. [How to Turn On Sign-In](/guides/turn-on-sign-in/) covers the whole upgrade from 1.33.0, including the way back.

## Install Script (macOS and Linux)

The recommended method for macOS and Linux. The script detects your OS and
architecture, downloads the correct binary, verifies its checksum, and places
it on your `PATH`.

```bash
curl -sSL https://get.sortie-ai.com/install.sh | sh
```

By default the binary is installed to `/usr/local/bin` when running as root,
or `~/.local/bin` otherwise. If the install directory is not already on your
`PATH`, the script prints the exact command to add it.

Re-running the script is safe. When the requested release is already installed
in the target directory, the script says so and exits without downloading
anything; pass `--force` to reinstall it anyway.

### Script Options

Most options are available as a flag and as an environment variable; the flag
wins when both are set. To pass flags through the pipe, add `sh -s --`:

```bash
curl -sSL https://get.sortie-ai.com/install.sh | sh -s -- --help
```

| Flag | Variable | Effect |
|---|---|---|
| `-v`, `--version <version>` | `SORTIE_VERSION` | Pin a specific release (e.g. `1.34.0`). Without it, the latest release is used. |
| `-d`, `--install-dir <dir>` | `SORTIE_INSTALL_DIR` | Override the install directory. |
| `--no-verify` | `SORTIE_NO_VERIFY=1` | Skip SHA-256 checksum verification (not recommended). |
| `-b`, `--binary <path>` | None | Install a binary already on disk instead of downloading one. |
| `-f`, `--force` | None | Reinstall even when that release is already in the target directory. |
| `-h`, `--help` | None | Print the option list and exit. |

For example, install a specific version to a custom directory:

```bash
curl -sSL https://get.sortie-ai.com/install.sh | sh -s -- \
  --version 1.34.0 --install-dir /opt/bin
```

The same thing with environment variables, which is the only form available
when you cannot pass arguments:

```bash
curl -sSL https://get.sortie-ai.com/install.sh |
  SORTIE_VERSION=1.34.0 SORTIE_INSTALL_DIR=/opt/bin sh
```

### GitHub Actions

On a GitHub Actions runner the script appends the install directory to
`$GITHUB_PATH`, so `sortie` is on the `PATH` of every later step without any
extra wiring:

```yaml
- run: curl -sSL https://get.sortie-ai.com/install.sh | sh
- run: sortie --version
```

To run a coding agent on a task from a workflow event, use the Sortie GitHub
Action. See [Run Sortie in GitHub Actions](/guides/run-sortie-in-github-actions/).

## Install Script (Windows)

The recommended method for Windows. The script detects your architecture,
downloads the correct binary, verifies its checksum, installs `sortie.exe`, and
adds the install directory to your user `PATH`. It runs on Windows PowerShell
5.1 (the default on Windows 10 and 11) and on PowerShell 7+.

Run the one-liner in a PowerShell prompt:

```powershell
irm 'https://get.sortie-ai.com/install.ps1' | iex
```

By default the binary is installed to `%LOCALAPPDATA%\Programs\sortie`, a
per-user location that needs no administrator rights. The script adds that
directory to your user `PATH`; restart any open shell sessions for the change
to take effect.

### Script Options

Set these as environment variables before running the one-liner:

| Variable | Effect |
|---|---|
| `SORTIE_VERSION` | Pin a specific release (e.g. `1.34.0`). Without it, the latest release is used. |
| `SORTIE_INSTALL_DIR` | Override the install directory. |
| `SORTIE_NO_VERIFY` | Set to `1` to skip SHA-256 checksum verification (not recommended). |

For example, install a specific version to a custom directory:

```powershell
$env:SORTIE_VERSION = '1.34.0'
$env:SORTIE_INSTALL_DIR = 'C:\tools\sortie'
irm 'https://get.sortie-ai.com/install.ps1' | iex
```

## Homebrew (macOS and Linux)

If you use Homebrew, install Sortie from the official tap as a cask:

```bash
brew install --cask sortie-ai/tap/sortie
```

The cask carries native binaries for macOS and Linux, on both Intel/x86_64 and
Apple Silicon/ARM64. The tap is added automatically on first install. To
upgrade to a new release:

```bash
brew upgrade sortie
```

Linux support for casks that ship binaries requires Homebrew 4.5.0 or newer
(latest recommended); macOS has no such floor.

If you installed an earlier version through the Homebrew *formula*
(`brew install sortie-ai/tap/sortie`, without `--cask`), recent Homebrew
migrates you to the cask automatically on `brew update`. If it does not, switch
manually:

```bash
brew remove sortie
brew install --cask sortie-ai/tap/sortie
```

## Docker

The Docker image is `ghcr.io/sortie-ai/sortie`. To run it, follow [How to use Sortie in Docker](/guides/use-sortie-in-docker/).

## Download from GitHub Releases

To install by hand, download a release archive from GitHub.

{{% steps %}}

### Determine your platform

| OS | Architecture | Asset name |
|---|---|---|
| Linux | x86_64 | `sortie_VERSION_linux_amd64.tar.gz` |
| Linux | ARM64 | `sortie_VERSION_linux_arm64.tar.gz` |
| macOS | Intel | `sortie_VERSION_darwin_amd64.tar.gz` |
| macOS | Apple Silicon | `sortie_VERSION_darwin_arm64.tar.gz` |
| Windows | x86_64 | `sortie_VERSION_windows_amd64.zip` |
| Windows | ARM64 | `sortie_VERSION_windows_arm64.zip` |

### Download the archive

Go to the [Releases page](https://github.com/sortie-ai/sortie/releases) and download the asset for your platform and the `checksums.txt` file of the same release.

### Verify the checksum (recommended)

**Linux:**

```bash
sha256sum -c checksums.txt --ignore-missing
```

**macOS:**

```bash
shasum -a 256 -c checksums.txt --ignore-missing
```

**Windows (PowerShell):**

```powershell
(Get-FileHash sortie_VERSION_windows_amd64.zip -Algorithm SHA256).Hash
```

Compare the output with the matching line in `checksums.txt`.

### Extract the archive

**macOS / Linux:**

```bash
tar -xzf sortie_VERSION_linux_amd64.tar.gz
```

**Windows (PowerShell):**

```powershell
Expand-Archive sortie_VERSION_windows_amd64.zip -DestinationPath .
```

The `sortie.exe` inside each Windows archive is signed; see the [Code signing policy](/code-signing-policy/).

### Move the binary to your PATH

**macOS / Linux:**

```bash
sudo install -m 755 sortie /usr/local/bin/sortie
```

**Windows:**

Move `sortie.exe` to a directory on your `PATH`, or add its current location
to `PATH` through **Settings > System > About > Advanced system settings >
Environment Variables**.

{{% /steps %}}

## Go Install

With Go 1.26.12 or later, you can install from source:

```bash
go install github.com/sortie-ai/sortie/cmd/sortie@latest
```

The binary is placed in `$GOPATH/bin` (or `$HOME/go/bin` by default). Make
sure that directory is on your `PATH`.

To pin a version:

```bash
go install github.com/sortie-ai/sortie/cmd/sortie@v1.34.0
```

## Build from Source

For development or when you need a custom build. Requires
[Git](https://git-scm.com/), [Go](https://go.dev/dl/) 1.26.12 or later, and `make`.

{{% steps %}}

### Clone the repository

```bash
git clone https://github.com/sortie-ai/sortie.git
cd sortie
```

### Compile the binary

```bash
make build
```

This produces a `sortie` binary in the repository root.

### Move the binary to your PATH

```bash
sudo install -m 755 sortie /usr/local/bin/sortie
```

{{% /steps %}}

## Verify the Installation

Confirm Sortie is installed and on your `PATH`:

```bash
sortie --version
```

You should see output like:

```
sortie 1.x.x (commit: xxxxxxx, built: yyyy-mm-ddThh:mm:ssZ, go1.26.x, linux/amd64)
```

A binary from `go install` reports `dev` as the version and `unknown` as the commit and build date.

## Troubleshooting

**Homebrew install fails or the tap looks stale**: Update Homebrew first, then
retry the cask install:

```bash
brew update
brew install --cask sortie-ai/tap/sortie
```

**`command not found: sortie`**: The install directory is not on your `PATH`.
Add it to your shell configuration file (`~/.bashrc`, `~/.zshrc`, or
`~/.config/fish/config.fish`) and reload your shell:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

**`sortie` is not recognized (Windows)**: The install script updates your user
`PATH`, but open shells keep their old environment until you restart them. Close
and reopen PowerShell, then run `sortie --version` again. To check that the
install directory is on your user `PATH`:

```powershell
[Environment]::GetEnvironmentVariable('Path', 'User')
```

**`sortie --version` reports a different version than the one just installed**:
Another copy of sortie sits earlier on your `PATH`, usually left by an earlier
install as root or by the Homebrew cask. The install script detects this and
names the conflicting path. Remove that file, or put the install directory
earlier on your `PATH`.

**Checksum mismatch**: The download may have been corrupted or tampered with.
Delete the file and download again. If the problem persists, open an
[issue](https://github.com/sortie-ai/sortie/issues).

**Permission denied during install**: Either run the install command with
`sudo`, or choose a directory you own (e.g. `~/.local/bin`).

## Next steps

- [Quick start](/getting-started/quick-start/): run Sortie end-to-end against local issues, with no coding agent to install
- [Set up sign-in](/guides/set-up-sign-in/): create the administrator of a new installation before you use the dashboard or API
