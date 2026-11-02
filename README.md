<div align="center">

<img src="snap/gui/kopia.png" alt="Kopia logo" width="128" />

# Kopia

**Fast and secure backups**

[![kopia](https://snapcraft.io/kopia/badge.svg)](https://snapcraft.io/kopia)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Kopia](https://github.com/kopia/kopia), an encrypted, compressed and deduplicated backup tool with desktop, command-line and web interfaces.

</div>

---

## Getting Started

<a href="https://snapcraft.io/kopia"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install kopia
```

Open **Kopia** from your application menu or run `kopia`. The desktop starts its own local backup server and shares repository settings with the CLI.

For command-line backups:

```bash
kopia.cli repository create filesystem --path ~/kopia-repo
kopia.cli snapshot create ~/Documents
kopia.cli snapshot list
```

Cloud repositories work the same way, for example `kopia.cli repository create s3 --bucket <bucket> --access-key <key> --secret-access-key <secret>`. Run `kopia.cli repository create --help` for every storage type.

To use the web interface, run it in a terminal and open `http://127.0.0.1:51515`:

```bash
kopia.cli server start --insecure --without-password
```

It listens on localhost only. Stop it with `Ctrl+C`.

## Configure

Kopia keeps shared repository settings in `~/snap/kopia/common/.config/kopia`, desktop preferences under `~/snap/kopia/common/.config`, and the backup cache and logs in `~/snap/kopia/common/.cache/kopia`.

Enable **Launch At Startup** in the tray menu to start KopiaUI when you log in. Closing a window leaves backups running in the tray; choose **Quit** to stop them. Updates come from the Snap Store.

Some features need an interface that is not connected automatically:

| Feature | Command |
| --- | --- |
| Repositories or backup sources on USB drives (`/media`, `/mnt`) | `sudo snap connect kopia:removable-media` |
| SFTP repositories using keys and `known_hosts` in `~/.ssh` | `sudo snap connect kopia:ssh-keys` |
| Repository password stored in the desktop keyring (`--use-keyring`) | `sudo snap connect kopia:password-manager-service` |

For SFTP, pass the paths explicitly, for example `--keyfile ~/.ssh/id_ed25519 --known-hosts ~/.ssh/known_hosts`.

## Limitations

- `kopia.cli mount` is unavailable: FUSE and `davfs` mounts are not allowed under strict confinement. Browse and restore snapshots with `kopia.cli restore`, `kopia.cli snapshot list` or the web interface instead.
- Only your home directory and, once connected, removable media can be backed up. System directories such as `/etc` and hidden files directly under your home directory (for example `~/.bashrc`) are inaccessible.
  To snapshot your whole home directory without errors, exclude them first: `kopia.cli policy set ~ --add-ignore '/.*'`.
- Cloud credentials in `~/.aws`, `~/.config/gcloud` and similar hidden folders are not read; pass them with command-line flags or environment variables.
- The `rclone` storage type and `sftp --external` need host programs that the snap cannot run.
- Scheduled backups require KopiaUI or `kopia.cli server start` to remain running. No system service is installed.

## Build

```bash
git clone https://github.com/sidalit/kopia-snap.git
cd kopia-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/kopia-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/kopia/kopia/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/kopia-snap/blob/main/LICENSE).
