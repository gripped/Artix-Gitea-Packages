# Maintainer: Bruno Pagani <archange@archlinux.org>
# Contributor: Eli Schwartz <eschwartz@archlinux.org>
# Contributor: Alexandre Filgueira <alexfilgueira@cinnarch.com>
# Contributor: Adam Hani Schakaki <adam@schakaki.net>
# Contributor: Ner0

pkgname=muffin
pkgver=6.8.6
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
b2sums=('180b915dad0eaccc92efb00a9f09dafd184a77faf8ae2750cd15d2dfce566dccd2b20a2f7a00877f11f7df092edd7f177865905e905ef24652c0319281870492'
        'dd631406237397be00b1a2d6f7c169be4dadf2644f1319a629225b85f1913f204516ee8c2166008c13ae168f98acfebf6db6d15c5130a6f0479fa457b77373e4')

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
