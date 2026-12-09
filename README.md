# FunOS Mint Desktop Customization

Linux Mint-inspired desktop artwork and configuration for **FunOS running JWM**.

This project provides a collection of wallpapers, icons, mouse cursors, GTK themes, window decorations, and desktop configuration files that give FunOS a Linux Mint-inspired appearance.

> **Important:** This package customizes the appearance of FunOS. It does not install Linux Mint, Cinnamon, or replace JWM with another desktop environment.

## Download

Download the latest package from the [GitHub Releases](https://github.com/funos-linux/funos-mint/releases) page.

**[Download the latest `funos-mint.tar.xz`](https://github.com/funos-linux/funos-mint/releases/latest/download/funos-mint.tar.xz)**

The archive is distributed as a GitHub Release asset rather than being committed to this repository.

## What's included

The `funos-mint.tar.xz` archive contains three main directories:

- **`artwork/`** – Linux Mint-inspired wallpapers, Mint-Y icons, mouse cursor themes, the Mint-Y-Aqua GTK theme, and window decoration images.
- **`config/`** – Customized configuration files for JWM, GTK, Dunst, LibFM, LXTerminal, Nitrogen, mouse cursors, and the LightDM GTK+ Greeter.
- **`licenses/`** – License, credit, and attribution information for the included artwork and other resources.

The package includes a customized JWM configuration that uses `~/.config/jwm/jwmrc`. FunOS's original `~/.jwmrc` configuration is left in place.

## Requirements

- A FunOS installation using JWM.
- An internet connection to download the package and install Dunst.
- The `tar` utility to extract the archive.
- Administrator privileges for installing system-wide artwork and the LightDM greeter configuration.

Dunst is available from the Ubuntu repositories and must be installed separately:

```bash
sudo apt update
sudo apt install dunst
```

## Installation

1. Download `funos-mint.tar.xz` from the [latest release](https://github.com/funos-linux/funos-mint/releases/latest).
2. Extract the archive into your Downloads directory:

   ```bash
   tar -xJf ~/Downloads/funos-mint.tar.xz -C ~/Downloads
   ```

   The archive extracts the `funos-mint/` directory into `~/Downloads/`.

3. Back up the existing configuration files before replacing them.
4. Follow the manual installation instructions in the [FunOS tutorial: How to Make FunOS Look Like Linux Mint](https://funos.org/make-funos-look-like-linux-mint/).

The tutorial also explains how to restore the original configuration. Follow its instructions carefully, and do not skip the backup step.

## Restoring the original FunOS configuration

The tutorial includes a separate restoration procedure for returning to the original FunOS configuration. It restores backed-up user configuration files and system-wide artwork, and explains how to restore the LightDM GTK+ Greeter configuration and optionally remove Dunst.

Keep your backups until you have confirmed that the original desktop has been restored successfully.

## Releases and checksums

Each release should include:

- `funos-mint.tar.xz` – the customization package.
- `SHA256SUMS` – the SHA-256 checksum for the archive.

To generate the checksum before publishing a release, run:

```bash
sha256sum funos-mint.tar.xz > SHA256SUMS
```

After downloading both files into the same directory, verify the archive with:

```bash
sha256sum -c SHA256SUMS
```

See [all releases](https://github.com/funos-linux/funos-mint/releases) for version information and release notes.

## Licenses and attribution

This package contains third-party artwork, themes, icons, and other resources. The relevant license and attribution information is provided in the `licenses/` directory inside the archive.

Please review those files before redistributing or modifying the included materials. The presence of a license file in this repository does not mean that every asset is covered by the same license; each component remains subject to its applicable license and terms.

## Issues and feedback

For problems specific to this customization package, please [open an issue](https://github.com/funos-linux/funos-mint/issues) and include the FunOS release you are using, a description of the problem, and any relevant error messages.

For general FunOS questions and support, visit the [FunOS website](https://funos.org/).

## Disclaimer

This is an independent community customization project. It is not affiliated with, endorsed by, or sponsored by the Linux Mint project. Linux Mint and related names and marks belong to their respective owners.
