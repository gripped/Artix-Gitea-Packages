# Maintainer: Maxime Gauduin <alucryd@archlinux.org>

pkgname=granite7
pkgver=7.9.0
pkgrel=1
pkgdesc='Library that extends GTK'
arch=(x86_64)
url=https://github.com/elementary/granite
license=(LGPL-3.0-or-later)
groups=(pantheon)
depends=(
  glib2
  glibc
  gsettings-desktop-schemas
  gtk4
  hicolor-icon-theme
  libgee
  pango
)
makedepends=(
  git
  gobject-introspection
  libshumate
  meson
  sassc
  vala
)
optdepends=('libshumate: for granite-7-demo')
provides=(libgranite-7.so)
source=(git+https://github.com/elementary/granite.git#tag=${pkgver})
b2sums=('326606357519681925645dc82e70533931ffdee64f8ef1b8bb98d6676816d6bb6fb6f3555bcd7dcae130242cb80985d6c23ae29cb68cb7d10bef9b5f01ef1010')

build() {
  artix-meson granite build
  ninja -C build
}

package() {
  DESTDIR="${pkgdir}" ninja -C build install
}
