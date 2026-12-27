# Maintainer: Maxime Gauduin <alucryd@archlinux.org>

pkgname=gala
pkgver=9.0.0
pkgrel=2
pkgdesc='The Pantheon Window Manager'
arch=(x86_64)
url=https://github.com/elementary/gala
license=(GPL-3.0-only)
groups=(pantheon)
depends=(
  at-spi2-core
  cairo
  dconf
  gdk-pixbuf2
  glib2
  glibc
  glycin
  gnome-desktop-4
  granite7
  graphene
  gtk4
  json-glib
  libgee
  libibus
  mutter
  pango
  sqlite
  wayland
)
makedepends=(
  git
  meson
  vala
)
provides=(libgala.so)
source=(
  git+https://github.com/elementary/gala.git#tag=${pkgver}
  gala-fix-logout-crash.patch
)
b2sums=('6806ef31291c066c95dc45e771fd34a0729e42cb13229f5cbf848ecb18a50bf6a2cd1bafe18ea0e3147cd6ce9730c79a09347c8ec1390919062ef9359914c176'
        '729e40a23fe7b81411c217882457465b8b3a88a605e7584d56c6244bbf887ac456edaa8bcf05a2b2a0a4170025c7cf9f2273df1acdbf33b141993ffe2e1d29a4')

prepare() {
  cd gala

  # Fix crash when closing with active modal dialogs
  # https://github.com/elementary/gala/pull/2973
  git apply -3 ../gala-fix-logout-crash.patch
}

build() {
  artix-meson gala build -Dsystemd=false
  meson compile -C build
}

package() {
  meson install -C build --destdir "${pkgdir}"
}
