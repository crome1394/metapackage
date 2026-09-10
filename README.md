# crome-desktop-meta

Personal CachyOS/Arch metapackage for a Hyprland desktop: portals, Hyprland utilities, apps, CLI tools, monitoring, and YubiKey support.

The package ships no files. Installing it pulls in the listed dependencies through pacman.

## Install

On CachyOS or Arch:

```bash
git clone https://github.com/crome1394/metapackage.git
cd metapackage
makepkg -si
```

`makepkg -si` builds the empty package and installs it, which installs every package in `depends`.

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

It does not configure Hyprland, portals, PAM U2F, or systemd user units. It only installs packages.
