# Maintainer: Bruno Pagani <archange@archlinux.org>
# Contributor: Eli Schwartz <eschwartz@archlinux.org>
# Contributor: Alexandre Filgueira <alexfilgueira@cinnarch.com>
# Contributor: Adam Hani Schakaki <adam@schakaki.net>
# Contributor: Ner0

pkgname=muffin
pkgver=6.8.9
pkgrel=1
pkgdesc='Cinnamon window manager based on Mutter'
arch=(x86_64)
url='https://github.com/linuxmint/muffin'
license=(GPL-2.0-or-later)
depends=(
  at-spi2-core
  cairo
  cinnamon-desktop
  cinnamon-settings-daemon
  dconf
  fontconfig
  fribidi
  gdk-pixbuf2
  glib2
  glibc
  graphene
  gtk3
  json-glib
  libcanberra
  libdrm
  libgcc
  libglvnd
  libgudev
  libice
  libinput
  libpipewire
  libsm
  libwacom
  libx11
  libxau
  libxcb
  libxcomposite
  libxcursor
  libxdamage
  libxext
  libxfixes
  libxi
  libxinerama
  libxkbcommon
  libxkbcommon-x11
  libxkbfile
  libxrandr
  libxtst
  mesa
  pango
  pipewire
  python
  startup-notification
  systemd-libs
  wayland
  xenity
  xorg-xwayland
)
makedepends=(
  egl-wayland
  git
  glib2-devel
  gobject-introspection
  meson
  wayland-protocols
)
source=(
  "git+https://github.com/linuxmint/muffin.git#tag=$pkgver"
  muffin-menu-icon.patch
)
b2sums=('a8c9addcbddca8bbfdc5993f39dc6af64d9b46fc10a74e92fc9a839dea0038cc2246fca1a2f801950d09597a4993fd29d05ac6bb4488603cd62bc5cf3ad172ba'
        '2c9cdbbcf01d81cc0b6aaf5d819512fec18fb53f70622ef2cb0ff404480a4af46b57bd9fc7ad26b897d0600e9ada32f685344b96c172fbdf88a952a842732e21')

prepare() {
  cd $pkgname

  # Use window icon for the menu button if available
  git apply -3 ../muffin-menu-icon.patch
}

build() {
  artix-meson $pkgname build \
    -D egl_device=true \
    -D wayland_eglstream=true
  meson compile -C build
}

package() {
  meson install -C build --destdir="$pkgdir"
}
