# crome-desktop-meta

Personal CachyOS metapackage for a Hyprland + Quickshell desktop: apps, CLI tools, monitoring, development tools, local AI, System76 Thelio, and YubiKey support.

The package ships no files. Installing it pulls in the listed dependencies through pacman.

## Install

On CachyOS (some packages, such as `brave-origin-bin`, come from the CachyOS repos, so plain Arch won't resolve them all):

```bash
git clone https://github.com/crome1394/metapackage.git
cd metapackage
makepkg -si
```

`makepkg -si` builds the empty package and installs it, which installs every package in `depends`. Answer yes if pacman asks to replace `power-profiles-daemon` (conflicts with `system76-power`) or `rust` (conflicts with `rustup`).

### After installing

These can't be pacman dependencies:

```bash
# AUR: Chrome and the Thelio fan driver, which no repo carries
paru -S --needed google-chrome system76-io-dkms

# Flatpak
flatpak install flathub org.deluge_torrent.deluge com.warlordsoftwares.youtube-downloader-4ktube net.epson.epsonscan2 com.yubico.yubioath

# Rust toolchain
rustup default stable
```

Install by hand: Android SDK (`~/Android/Sdk`), Claude Code, opencode, Strata (file manager), and the AppImages in `~/Applications`.

## Upgrade

After changing the dependency list, bump `pkgver` or `pkgrel` in `PKGBUILD`, then:

```bash
git pull
makepkg -si
```

## Remove

Keep the apps, drop only the metapackage:

```bash
sudo pacman -R crome-desktop-meta
```

Remove the metapackage and any of its dependencies that nothing else needs:

```bash
sudo pacman -Rs crome-desktop-meta
```

## What this does not do

It does not configure Hyprland, portals, PAM U2F, or systemd units. It only installs packages. Kernels, NVIDIA drivers, audio, Bluetooth, and printing are left to the CachyOS installer.
