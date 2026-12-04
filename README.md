# Debian KDE Setup

[![lint](https://github.com/GLAJK/debian/actions/workflows/lint.yml/badge.svg)](https://github.com/GLAJK/debian/actions/workflows/lint.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Interactive scripts that turn a fresh Debian netinstall into a lean KDE Plasma desktop tuned for AMD hardware. Every optional choice is a prompt, every system file is backed up before it is touched, and every step can be re-run safely.

## Features

- **Minimal by design** - installs the Plasma essentials you actually need, with an option to skip recommended packages entirely.
- **AMD ready** - microcode, GPU firmware, Mesa, Vulkan and VA-API, with optional 32-bit (Steam) and OpenCL support.
- **Handles `non-free-firmware`** - detects when the firmware repository component is missing and offers to enable it, leaving third-party repositories untouched.
- **Wi-Fi works out of the box** - hands networking from `ifupdown` to NetworkManager so the Plasma network applet is not stuck on "unmanaged".
- **Safe to re-run** - idempotent steps, timestamped backups (`*.bak.<date>`), and a clear message when something is unavailable instead of a half-finished install.

## Requirements

- Debian 13 (Trixie), installed from the **netinst** image with only *standard system utilities* selected (no desktop environment). Tested on Debian 13 with an AMD CPU and GPU. Debian 12 should work but is untested, and some optional packages such as `eza` and `fastfetch` are not available there.
- An AMD CPU and/or GPU.
- A working internet connection.

## Quick start

```bash
sudo apt update && sudo apt install -y git
git clone https://github.com/GLAJK/debian.git
cd debian
sudo ./install.sh
sudo reboot
```

`install.sh` runs the steps below in order and asks before each one. To accept every default without questions:

```bash
sudo ./install.sh --defaults
```

## Steps

Each script also works on its own: `sudo ./scripts/<name>.sh`.

| Script | What it does |
| --- | --- |
| `01-amd-drivers.sh` | Installs AMD microcode, GPU firmware, Mesa, Vulkan and VA-API. Offers to enable `non-free-firmware`, i386 multiarch, OpenCL and the Xorg driver. |
| `02-kde-minimal.sh` | Installs Plasma, SDDM, Konsole and Dolphin plus the pieces a usable desktop needs (network, audio, power, screens). Offers to remove Discover, KHelpCenter, Plasma Welcome and KDE Connect. |
| `03-network-manager.sh` | Comments out the primary interface in `/etc/network/interfaces` and sets `managed=true` for NetworkManager. Takes effect after a reboot. |
| `04-kde-optional-apps.sh` | Optional KDE apps: Ark, Filelight, ISO Image Writer, Kate, Dragon Player, Elisa, Gwenview, Okular, Partition Manager, System Monitor, Spectacle. |
| `05-apps.sh` | Base utilities (git, curl, unzip, fontconfig) and optional tools: kitty, eza, bat, fastfetch, zram-tools. |
| `06-fonts.sh` | Installs JetBrainsMono Nerd Font for your user. Run it **without** sudo (the installer does this for you). |

## After installing

```bash
vulkaninfo --summary   # Vulkan sees your GPU
vainfo                 # VA-API hardware video decoding
systemctl get-default  # graphical.target
```

Matching shell, terminal and system configuration lives in the [dotfiles](https://github.com/GLAJK/dotfiles) repository.

## Notes

- Package installs use `apt-get`. Packages missing from your Debian release are skipped with a warning rather than aborting the whole run (for example, `eza` and `fastfetch` are not packaged before Debian 13).
- Prompts use the default answer when no terminal is attached or `--defaults` is passed, so unattended runs never remove software.
- The scripts target Debian itself. Derivatives will run with a warning but are not supported.

## Development

All scripts are linted with [ShellCheck](https://www.shellcheck.net/) in CI:

```bash
shellcheck -x install.sh lib/*.sh scripts/*.sh
```

Shared helpers (logging, prompts, apt wrappers) live in `lib/common.sh`.

## License

[MIT](LICENSE)
