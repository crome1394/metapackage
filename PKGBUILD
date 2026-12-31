# Maintainer: crome1394 <crome@betacaeli.com>
pkgname=crome-desktop-meta
pkgver=2.0.0
pkgrel=1
pkgdesc="Metapackage for a Hyprland + Quickshell desktop, applications, CLI utilities, development tools, and YubiKey support"
arch=(any)
url="https://github.com/crome1394/metapackage"
license=('MIT')
options=('!debug')

# Left to the CachyOS installer: kernels, NVIDIA drivers, audio, Bluetooth,
# printing, NetworkManager. Listed here only when something below relies on it.
#
# List only what you use yourself. What an app needs comes with it, and stops
# coming when the app no longer needs it.
depends=(
  # Portals
  xdg-desktop-portal-hyprland
  xdg-desktop-portal-gtk
  xdg-terminal-exec
  xdg-user-dirs

  # Hyprland
  hyprland
  hypridle
  hyprlock
  hyprpicker
  hyprpm
  hyprpolkitagent
  hyprsunset
  greetd
  gnome-keyring

  # Quickshell bar: launcher, notifications, OSD, clipboard, capture, wallpaper
  quickshell
  qt6-svg
  awww
  cliphist
  ddcutil
  gpu-screen-recorder
  grim
  jq
  libnotify
  playerctl
  slurp
  socat
  tesseract
  tesseract-data-eng
  wl-clipboard
  zenity

  # Theming and fonts
  qt6ct
  kvantum
  inter-font
  noto-fonts-emoji
  ttf-meslo-nerd
  ttf-nerd-fonts-symbols
  ttf-opensans

  # Terminals and files
  kitty
  alacritty
  ark
  cosmic-monitor
  cosmic-text-editor
  cosmic-viewer
  ffmpegthumbnailer
  gvfs
  gvfs-afc
  gvfs-gphoto2
  gvfs-mtp
  gvfs-smb

  # Browsers and communication
  brave-origin-bin
  librewolf
  telegram-desktop
  thunderbird

  # Media
  audacious
  calibre
  emby-theater
  handbrake
  mediainfo-gui
  mkvtoolnix-gui
  mpv
  qbittorrent
  vlc
  vlc-plugins-all
  yt-dlp

  # Desktop utilities
  baobab
  eyedropper
  font-manager
  gnome-disk-utility
  gparted
  mission-center
  nm-connection-editor
  profile-sync-daemon
  simple-scan
  speedcrunch

  # Gaming (Steam and the rest: CachyOS Hello)
  protonup-qt

  # Remote access and network
  bind
  kdeconnect
  localsend
  nmap
  openbsd-netcat
  remmina
  rsync
  tailscale
  tigervnc
  wayvnc

  # Backup and restore (NAS over NFS)
  nfs-utils
  restic

  # Package management and AppImages
  cachy-update
  flatpak
  # (fuse2: LM Studio's AppImage and `restic mount` still need it; the rest use fuse3)
  fuse2
  paru
  shelly-flatpak-backend

  # CLI
  7zip
  atuin
  bat
  dua-cli
  fastfetch
  fd
  fzf
  glow
  nano-syntax-highlighting
  neovim
  pfetch-rs
  ripgrep
  starship
  unrar
  unzip
  zoxide

  # Monitoring
  grafana-alloy
  htop
  nvtop
  prometheus-node-exporter
  smartmontools
  sysstat

  # Development: general
  base-devel
  ccache
  git
  git-filter-repo
  github-cli
  python
  python-pip
  shellcheck
  vscodium

  # Development: Rust and native builds
  # (clang: bindgen; cmake: aws-lc-sys)
  rustup
  clang
  cmake
  lld
  desktop-file-utils
  gtk4
  gtk4-layer-shell
  gtksourceview5
  gst-plugins-good
  dcraw
  librsvg

  # Development: Android (the SDK itself is installed separately)
  jdk21-openjdk

  # Development: script checks and VM testing
  libisoburn
  nodejs
  qemu-desktop

  # Local AI, dictation
  ggml-cuda
  ollama-cuda
  whisper-cpp
  wtype

  # System76 Thelio
  system76-power

  # YubiKey / FIDO
  libfido2
  pam-u2f
  pcsc-tools
  yubikey-manager
)

# AUR packages: makepkg can't install these as dependencies. See README.
optdepends=(
  'google-chrome: email and Google services (AUR)'
  'system76-io-dkms: Thelio fan control (AUR)'
)

package() {
  :
}
